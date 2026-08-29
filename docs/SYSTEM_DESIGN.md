# 系统设计

TurboFieldfare 是一个在 Apple Silicon 上运行 Gemma 4 26B-A4B 的 Swift 和 Metal 运行时。文本安装包约为 14.3 GB，但目标机器只有 8 GB 内存。该运行时将共享权重和工作状态保留给 Metal 使用。它将路由专家存储在按层划分的文件中，并且只读取为当前 token 或预填充块选择的专家。

本文档涵盖了当前的 `production` 路径。[优化历程](OPTIMIZATION_JOURNEY.md) 涵盖了各项实验，包括失败以及我们后来撤销的更改。

预填充和解码是下文使用的两种执行模式。预填充在有限的块中处理已知的提示词 token；解码一次生成一个新 token。两者都使用相同的映射共享权重、FP16 KV 缓存和按层流式传输的专家缓存。

## 运行时为何采用这种形态

Gemma 4 的少数几个属性决定了系统设计的大部分内容：

- 该模型有 30 个 transformer 层：25 个滑动窗口注意力层和 5 个全注意力层。
- 每一层都有 128 个路由专家。路由器为每个 token 选择 8 个。
- 一个密集的共享专家与路由专家一起形成一个独立的分支。其输出直接相加，不带路由权重。
- 嵌入层和语言模型头共享相同的量化权重。
- 固定的指令检查点使用 MLX 仿射量化：打包的 4 位值，每组 64 个权重配一个 BF16 缩放因子和一个 BF16 偏置。路由器投影使用 8 位权重；共享专家和路由专家使用 4 位权重。

有关 Gemma 4 混合注意力和 MoE 结构的直观介绍，请参阅 [Gemma 4 可视化指南](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-gemma-4)。

生产环境的 FP16 KV 缓存使用两种布局。25 个滑动窗口层关注最近的 1,024 个 token，并将 K/V 存储在 1,152 行的环形缓冲区中。额外的 128 个物理行允许分块预填充写入。5 个全注意力层使用仅追加存储，并保留完整的上下文。

在全注意力层中，原始 K 投影同时提供原始 K 和 V 值。然后路径分开。K 接收按头缩放的归一化和 RoPE。V 接收单独的、无缩放的归一化，且不应用 RoPE，因此缓存分别存储 K 和 V。

运行时还必须匹配这些 Gemma 特定的细节：NeoX RoPE、注意力缩放因子 `1.0`、无路由器 logit softcap、并行的共享和路由 FFN、学习到的层标量，以及最终的 logit softcap `30.0`。

## 源权重与有界重打包

安装程序读取
[`mlx-community/gemma-4-26b-a4b-it-4bit`](https://huggingface.co/mlx-community/gemma-4-26b-a4b-it-4bit)
修订版本 `0d77464eeb233a2da68ebf9d7dc4edaac7db956d`。接受的源索引具有
SHA-256 `bf198c9f5ea6462addca1966e5dd669c407537a876e82cf06db9084c5c850b13`。
安装程序不会下载完整的 Hugging Face 快照，也不会将完整的 safetensors 分片写入磁盘。

相反，重打包器会：

1. 读取源索引和张量元数据；
2. 将版本化的检查点绑定到固定的源和规范的区间计划；
3. 请求有界的远程字节范围；
4. 通过 tile 大小的暂存区复制打包的值、缩放因子和偏置；
5. 在记录目标摘要之前，使每个完成的区间持久化；
6. 将常驻张量和路由专家直接写入其最终位置；
7. 省略视觉张量；以及
8. 在原子提升之前，在临时目录中写入并验证 `manifest.json` 和 `verified-install.json`。

重打包器更改了布局，但原样复制了量化值。它从不进行反量化和重新量化。在验证通过的安装中，最大的载荷和暂存堆各为 524,288 字节。完整的 15 GB 级源数据永远不会存在于 Swift 堆缓冲区中。

取消会暂停事务而不是删除它。恢复会重新验证每个已完成区间记录的目标摘要，并且只下载缺失或损坏的区间。一个建议锁会序列化目标路径的检查、安装、恢复、丢弃和提升操作。丢弃是显式的。

有关安装，请参阅[命令行说明](../README.md#command-line-interface)。[优化历程](OPTIMIZATION_JOURNEY.md#explicit-reads-made-expert-streaming-work)记录了当前的指令检查点验证。

## `.gturbo` 目录

安装树结构如下：

```text
gemma4.gturbo/
  manifest.json
  verified-install.json
  model_weights.bin
  tokenizer/
    config.json
    tokenizer.json
    tokenizer_config.json
    special_tokens_map.json        # 可选
    chat_template.jinja             # 可选的源侧车文件
    chat_template.json              # 可选的源侧车文件
  packed_experts/
    layout.json
    layer_00.bin
    ...
    layer_29.bin
```

`model_weights.bin` 包含嵌入/头、注意力投影、路由器、共享专家、归一化和标量参数。每个 `layer_XX.bin` 包含一个层的 128 个固定步长路由专家 blob。`layout.json` 描述了每个 blob 内的打包子区域。

专家步长是页面对齐的，每个子张量都有自己的偏移量。Metal 内核绑定现有缓冲区的子区域，而不是为每个张量创建一个缓冲区。

当前的生产 manifest 描述了模型的 group-64 仿射量化：4 位嵌入和注意力权重、8 位路由器，以及 4 位共享和路由专家。缺失或不兼容的量化元数据将被拒绝。

`manifest.json` 将安装标记为完成，并定义运行时可以加载的内容。它记录了架构、文件大小和 SHA-256 哈希。没有它，运行时会将安装视为不完整。`verified-install.json` 记录了哪些 manifest、目录和文件已被验证。

[`TurboFieldfareFormat`](../Sources/TurboFieldfareFormat) 定义了安装程序、验证器和运行时使用的 v1 JSON 文件和常驻索引。这保证了三个组件之间的解析和验证一致性。

模型路径本身可以是符号链接。TurboFieldfare 在模型打开时解析一次，然后拒绝模型目录内的任何符号链接。之后更改原始符号链接无法切换正在运行的模型下的文件。

默认情况下，TurboFieldfare 在加载时对 `manifest.json`、`model_weights.bin` 和 `packed_experts/layout.json` 进行哈希，然后在首次使用时对每个路由专家层文件进行哈希。可信收据策略是一个显式的替代方案。它仍然会对相同的三个公共文件进行哈希。对于大型层文件，它会检查收据绑定、manifest 元数据、布局和当前文件大小，而不是再次对完整文件进行哈希。

在两种模式下，运行时都会拒绝未知的格式标志、不兼容的架构值、缺失的层文件、无效的对齐以及失败的完整性检查。

## 资源划分

下表区分了三个不同的数字：文件大小、虚拟分配和实际使用的物理内存。公共模型文件约为 1.35 GB（十进制单位）。填充的槽页也会使用物理内存，macOS 可能会在其文件缓存中保留最近读取的专家数据的另一份副本。

常驻且可复用的应用自有资源：

| 资源 | 当前大小或容量 | 所有权和行为 |
| --- | ---: | --- |
| 公共模型文件 | 1,353,771,068 字节 | 由 Metal 缓冲区包装的只读文件映射。 |
| 4K 时的 FP16 KV 缓存 | 约 305 MiB | 应用自有。25 个滑动窗口层使用有界的 1,152 行环形缓冲区；5 个全注意力层使用按请求上下文大小调整的线性存储。 |
| 可复用的运行时暂存区 | 生产环境 128-token 预填充区域约 15.6 MiB，外加约 2 MiB 的分裂注意力暂存区和较小的解码缓冲区 | 应用自有，并在层或块之间复用。 |

流式专家资源：

| 资源 | 当前大小或容量 | 所有权和行为 |
| --- | ---: | --- |
| 路由专家槽 | 每个打开的层 16 个；每个槽一个页面对齐的 3,358,720 字节 blob | 应用自有缓冲区，以 2 MiB 对齐分配，并由 Metal 包装而无需另一次复制。打开所有 30 个层流式传输器会预留约 1.50 GiB 的槽容量；页面会随着读取填充而驻留。 |
| 路由专家文件 | 磁盘上 12,897,484,800 字节（12.01 GiB） | 三十个按层划分的文件。只有选定的 blob 进入显式槽；这些文件不会作为一个常驻池映射。 |
| macOS 统一文件缓存 | 动态 | 操作系统拥有的二次机会缓存。它可能使 `pread` 变得廉价，但它不是应用预算的保证部分。 |

每个打开的层有 16 个专家槽，但未触及的槽页不一定是常驻的。RSS 和物理占用空间取决于所使用的层和专家、文件缓存状态以及内存压力。因此，静态容量不能预测进程 RSS。

## 加载与所有权

加载器将 `model_weights.bin` 映射为只读，并将其对齐区域包装在 `MTLBuffer` 对象中，而无需将它们复制到 Swift 集合中。

路由专家文件是惰性打开的。每个打开的层拥有一个文件描述符和一组固定数量的、具有 2 MiB 对齐的槽缓冲区。每个槽被分配一次，通过 `makeBuffer(bytesNoCopy:)` 注册到 Metal，用 `pread` 填充，并一直复用，直到层流式传输器被释放。

专家缓存记录哪个专家占用哪个槽。生产环境使用最不经常使用（LFU）驱逐策略，并以最近使用情况作为决胜条件。命中会复用现有缓冲区。未命中会分配一个可驱逐的槽并启动有界读取。不同的未命中可以并行运行，但任何两个读取都不能同时写入同一个槽。

```mermaid
flowchart LR
    subgraph Disk[".gturbo on SSD"]
        MW["model_weights.bin\ncommon weights"]
        LF["30 layer files\n128 routed experts each"]
        MF["manifest + layout + tokenizer"]
    end

    subgraph Memory["Unified memory"]
        RB["read-only mapped\ncommon buffers"]
        EC["per-layer LFU slots\n16 expert blobs"]
        KV["FP16 KV ring"]
        WS["reusable scratch"]
    end

    subgraph GPU["Metal execution"]
        AT["attention + router"]
        SE["shared expert"]
        RE["routed MoE"]
        HD["tied 4-bit head"]
    end

    MF -->|validate| MW
    MF -->|validate lazily| LF
    MW -->|mmap, no heap copy| RB
    LF -->|bounded pread on miss| EC
    RB --> AT
    RB --> SE
    EC --> RE
    KV <--> AT
    WS <--> GPU
    AT --> SE
    AT --> RE
    SE --> HD
    RE --> HD

    classDef disk fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:1.5px;
    classDef memory fill:#DCFCE7,stroke:#16A34A,color:#052E16,stroke-width:1.5px;
    classDef compute fill:#FFEDD5,stroke:#EA580C,color:#431407,stroke-width:1.5px;
    classDef output fill:#F3E8FF,stroke:#9333EA,color:#3B0764,stroke-width:1.5px;
    class MF,MW,LF disk;
    class RB,KV,EC,WS memory;
    class AT,SE,RE compute;
    class HD output;

    style Disk fill:#EFF6FF,stroke:#93C5FD,color:#1E3A8A,stroke-width:2px
    style Memory fill:#F0FDF4,stroke:#86EFAC,color:#14532D,stroke-width:2px
    style GPU fill:#FFF7ED,stroke:#FDBA74,color:#7C2D12,stroke-width:2px
    linkStyle default stroke:#64748B,stroke-width:1.5px
```

## 指令框架

Mac 应用和 CLI `--messages-file` 模式使用固定的 Gemma 4 聊天格式。该应用包装一个用户提示。`--messages-file` 接受用户和助手消息，以及可选的引导性系统指令。助手消息使用 Gemma 的 `model` 角色渲染。独立的回环服务器使用固定的上游 Jinja 模板处理开发者消息、函数声明、助手工具调用和工具结果。

运行时在遇到 `<eos>`（token 1）、`<turn|>`（token 106）或 `<|tool_response>`（token 50）时停止生成。应用和 CLI 将第三个 token 视为防御性边界。服务器则解析完整的原生 `<|tool_call>` 块，然后返回 OpenAI 函数调用，并在输出格式错误时安全失败。CLI `--prompt` 绕过聊天框架，用于原始补全和可重现的比较。

## 预填充

生产配置文件一次最多处理 128 个提示词 token。执行保持层为主：它一次一层地移动每个有界的行组通过 transformer，而不会为整个提示词保留专家激活。

对于每个块和层，TurboFieldfare 会：

- 运行投影 GEMM/QMM 路径，其中行数可以摊销设置开销；
- 应用因果滑动窗口或全注意力，并写入 K/V 行；
- 计算块中所有行的路由器输出；
- 将 token/专家对分组为有界的路由 MoE 工作；
- 以最多八个为一组流式传输专家；
- 可能在当前 tile 的 GPU 工作仍在排队时获取下一个 tile，两个 tile 都适合 16 槽缓存；
- 在有排队的 GPU 工作仍拥有某个槽时，绝不重用该槽；以及
- 在层尾之前组合常驻的共享分支和路由分支。

符合条件的 4 位预填充投影使用分阶段的仿射 Metal 性能原语（MPP）。运行时将每个仿射量化权重 tile 解包到有界的 FP16 暂存区，然后将其传递给 MPP。分组的路由 MoE 重用其参数和激活暂存区。语言模型头仅为开始生成所需的最终提示词行运行。

## 解码

解码一次生成一个 token。在每一层中，第一个 Metal 命令缓冲区阶段 `cb1` 产生路由器的 top-8 结果。CPU 必须读取这些专家 ID，然后才能知道要访问哪些文件，从而在 `cb2` 之前产生 CPU 和 I/O 交接。

常驻路由器对层后注意力隐藏状态进行归一化和缩放，然后将其投影到 128 个专家分数：

```text
router_input = rmsnorm_no_scale(hidden)
scaled_input = router_input * router_scale / sqrt(hidden_size)
logits       = int8_affine(scaled_input)
top8         = highest_8(logits)
weights      = softmax(logits[top8]) * per_expert_scale[top8]
```

GPU 返回八个专家 ID 和八个 FP16 路由权重。这些 ID 驱动缓存命中、驱逐和文件读取计划。

实现将此交接标记为三个阶段：

| 阶段 | 工作 |
| --- | --- |
| `cb1` | Metal 运行输入归一化、Q/K/V 投影、RoPE 和 KV 写入、注意力、输出投影、注意力后设置和路由器。当 top-8 ID 准备好供 CPU 读回时完成。 |
| `io` | CPU 在层缓存中查找 top-8 专家，并仅使用 `pread` 填充缺失的槽。Metal 在 `cb1` 之后启动常驻的共享专家分支，以便与这些读取重叠。缓存命中的路由专家工作也可以提前开始。 |
| `cb2` | Metal 完成路由 top-8 分支，使用路由器权重对其进行缩减，将其与共享分支组合，并应用 FFN 后归一化、残差和层标量。 |

工作在这些阶段之间重叠。命令缓冲区流水线可以在 CPU 编码和排队下一层时延迟等待 `cb2`。诊断计数器也使用不同的时钟：`cb1` 和 `cb2` 记录 CPU 编码和提交开销，而 `io` 记录等待的读取时间。它们不是三个串行或可直接比较的持续时间。

```mermaid
flowchart TD
    H["hidden state"] --> C1["CB1: norm, QKV, RoPE, KV write,\nattention, O projection, router"]
    C1 --> R["CPU reads top-8 expert IDs"]
    R --> P["LFU plan: hits, misses, slot ownership"]
    P --> IO["parallel bounded pread for misses"]
    P -->|cache hits| M
    C1 --> S["resident shared expert"]
    IO --> M["persistent routed MoE"]
    S --> T["layer tail: combine + residual"]
    M --> T
    T --> N{"layer 30?"}
    N -->|no| H
    N -->|yes| O["tied 4-bit head, softcap,\nargmax or sampling"]
    O --> K["next token"]

    classDef compute fill:#FFEDD5,stroke:#EA580C,color:#431407,stroke-width:1.5px;
    classDef control fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:1.5px;
    classDef io fill:#DCFCE7,stroke:#16A34A,color:#052E16,stroke-width:1.5px;
    classDef output fill:#F3E8FF,stroke:#9333EA,color:#3B0764,stroke-width:1.5px;
    class H,C1,S,M,T compute;
    class R,P control;
    class IO io;
    class N,O,K output;
    linkStyle default stroke:#64748B,stroke-width:1.5px
```

缓存命中的路由工作可以在读取缺失专家的同时开始。缓存未命中的