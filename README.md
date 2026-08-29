

> **[中文化] turbo-fieldfare**
>
> 此项目是 [drumih/turbo-fieldfare](https://github.com/drumih/turbo-fieldfare) 的中文翻译版本。
> - 原项目 Stars: 6483
> - 主语言: Swift
> - 许可证: Apache-2.0
> - 翻译日期: 2026-08-30
> - 原始 README: [README_en.md](README_en.md)
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


---

<p align="center">
  <img src="docs/assets/turbofieldfare-logo-rounded.png" alt="TurboFieldfare 标志：一只田鸫位于分段式缓存环内" width="280">
</p>

<h1 align="center">TurboFieldfare</h1>

<p align="center">
  <strong>约 2 GB 内存即可运行 Gemma 4 26B-A4B 推理</strong><br>
  专为任何 Apple Silicon Mac（包括 8 GB 内存机型）打造的自定义 Swift + Metal 运行时。
</p>

<p align="center">
  <img alt="Swift 6.2" src="https://img.shields.io/badge/Swift-6.2-F05138?logo=swift&logoColor=white">
  <img alt="Metal 4" src="https://img.shields.io/badge/Metal-4-5E5CE6">
  <img alt="macOS 26 或更高版本" src="https://img.shields.io/badge/macOS-26%2B-000000?logo=apple&logoColor=white">
  <a href="LICENSE"><img alt="Apache 2.0 许可证" src="https://img.shields.io/badge/License-Apache%202.0-2ea44f"></a>
</p>

<p align="center">
  <a href="#try-it">快速开始</a> ·
  <a href="docs/OPENAI_SERVER.md">本地服务器</a> ·
  <a href="docs/BENCHMARKS.md">基准测试</a> ·
  <a href="docs/COMMUNITY_BENCHMARKS.md">贡献结果</a> ·
  <a href="docs/SYSTEM_DESIGN.md">工作原理</a> ·
  <a href="docs/OPTIMIZATION_JOURNEY.md">实验</a> ·
  <a href="docs/IMPLEMENTATION_REFERENCES.md">参考资料</a>
</p>

![TurboFieldfare Mac 应用使用 Gemma 4 26B-A4B 生成文本](docs/assets/turbofieldfare-app.webp)

内存变贵了。所以我给一个 260 亿参数的模型分配了约 2 GB 的预算。

TurboFieldfare 运行指令微调版
**[Gemma 4 26B-A4B](https://ai.google.dev/gemma/docs/core/model_card_4)**，
而无需将整个 14.3 GB 的模型加载到内存中。它将共享的
1.35 GB 核心和 FP16 KV 缓存保留在内存中，然后仅从 SSD 流式加载每个 token 所需的专家。
这使得该模型能够在 8 GB 内存的 Mac 上运行。

运行时、流式安装器、CLI 和原生 Mac 应用均使用 Swift
和 Metal 编写。TurboFieldfare 是特定于模型的，而不是 MLX 或
llama.cpp 的封装。经过整理的[实验记录](docs/experiments/EXPERIMENT_INVENTORY.md)
总结了跨内核、缓存、I/O、预填充和解码的 103 项测量结果。

## 快速开始

```bash
git clone https://github.com/drumih/turbo-fieldfare.git
cd turbo-fieldfare
swift build -c release
.build/release/TurboFieldfareMac
```

首次运行时，Swift Package Manager 会下载并构建分词器所需的 Swift 包。
完整的发布构建包含前台 Mac 应用及其配套的解码服务可执行文件。

应用打开后，选择 **下载**，让 TurboFieldfare 获取并重新打包
固定的模型（约 15 GB）。准备就绪后，选择 **加载模型**，输入
提示词，然后按 **生成**。

## 概览

| 指标          | 值                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 模型           | Gemma 4 26B-A4B IT，总计 260 亿参数，每个 token 约激活 38.8 亿参数                                                   |
| 权重         | MLX 仿射 4-bit，组大小 64；8-bit 路由器；4-bit 共享和路由专家                                                |
| 内存      | 约 2 GB 权重和 4K KV 缓存                                                                                         |
| 存储         | 文本模型约 14.3 GB，可选图像包约 1.1 GB                                          |
| 硬件        | Apple Silicon Mac；8 GB 内存                                                                                            |
| 平台        | macOS 26、Metal 4、Swift 6.2                                                                                             |
| M2 实测解码 | [5.1-6.3 tok/s](docs/BENCHMARKS.md#m2-measured-decode)（8 GB M2 MacBook Air） |
| M5 实测解码 | [31-35 tok/s](docs/BENCHMARKS.md#m5-measured-decode)（24 GB M5 Pro） |
| 社区报告 | [此处](docs/COMMUNITY_BENCHMARKS.md#community-results) |

实测结果是一个参考点，而非性能上限。提示词
长度、生成长度、页缓存状态和硬件都会影响吞吐量。
请参阅其他 Mac 的[社区基准测试结果](docs/COMMUNITY_BENCHMARKS.md#community-results)，
或按照[社区基准测试指南](docs/COMMUNITY_BENCHMARKS.md)添加您自己的结果。

## 使用 TurboFieldfare

TurboFieldfare 提供原生 Mac 应用、命令行界面和一个
实验性的回环 OpenAI 兼容服务器。它们使用相同的 `.gturbo`
模型目录，但同一时间只能运行一个拥有模型的产品。

Swift 包公开了六个产品：

| 产品 | 用途 |
| --- | --- |
| `TurboFieldfare` | 包含运行时和 Metal 内核的 Swift 库 |
| `TurboFieldfareMac` | 用于安装和生成的原生 Mac 应用 |
| `TurboFieldfareDecodeService` | Mac 应用使用的单次本地模型和 Metal 所有者 |
| `TurboFieldfareCLI` | 命令行指令聊天和原始补全 |
| `TurboFieldfareServer` | 回环 OpenAI 兼容 Chat Completions 服务器 |
| `TurboFieldfareRepack` | 流式模型安装器和安装验证器 |

### 系统要求

- Apple Silicon Mac；验证目标机型为 8 GB M2 MacBook Air
- 搭载 Metal 4 的 macOS 26
- Xcode 26 和 Swift 6.2 或更高版本
- 足够的可用存储空间用于约 14.3 GB 的模型安装
- 首次安装模型时需要互联网连接

该包仅支持 arm64 架构。不支持旧版 macOS 和 Metal 版本。

### 向模型提问

Mac 应用将您输入的内容视为指令，并自动处理 Gemma 的聊天格式。
只需描述任务并包含模型所需的任何上下文即可。

生成默认使用温度 `0.2`、Top-K `64` 和 Top-P `0.95`。将温度
设置为 `0` 可获得确定性的贪心输出。模型仍可能
重复自身或给出错误答案，因此请检查重要结果。

应用和 CLI 支持用户和模型消息以及可选的系统指导；
它们不暴露或执行工具。回环服务器接受函数工具
声明，并返回模型生成的工具调用，由客户端授权
和执行。不支持音频和视频。

### 图像

通过视觉塔（vision tower）支持图像，该视觉塔作为文本模型旁边的
配套包安装。安装一次后，应用、CLI 和服务器均可
接受图像。没有它，它们会提示图像支持不可用，而文本运行时不受影响。
图像塔需要 M2 或更高版本的 Apple Silicon Mac；M1 上仍可进行纯文本推理。

[系统设计](docs/SYSTEM_DESIGN.md#images)介绍了视觉塔的运行方式以及
在 8 GB 机器上的开销。

### Mac 应用

克隆仓库，然后从其根目录运行应用：

```bash
swift build -c release
.build/release/TurboFieldfareMac
```

构建完整的包，以便应用及其配套的解码服务都可用。
从此检出目录启动时，应用会将模型存储在
`scratch/gemma4.gturbo` 中。

#### 安装模型

首次启动时，应用会检查可用存储空间并显示下载
和安装大小。选择 **下载** 开始。

安装器永远不会物化完整的源检查点。它从固定的 Hugging Face 版本流式传输所需的字节范围，并在到达时直接将其重新打包为 `.gturbo` 布局。这避免了磁盘上出现第二个完整检查点，并保持临时内存有界。

首次安装通过有界的 Hugging Face
范围请求传输约 15 GB 的数据。网络速度和 Hugging Face 响应时间各不相同，因此可能需要
一段时间。完成的 `.gturbo` 安装占用约 14.3 GB，
并且只有在其清单和文件哈希通过验证后才会被接受。
安装不会将模型加载到内存中。

#### 加载并生成

安装完成后：

1. 选择 **加载模型**。
2. 在输入框中输入提示词。
3. 选择 **生成**，或按 <kbd>Command</kbd>+<kbd>Return</kbd>。使用 **设置 > 发送消息方式** 选择 Return 或 Command-Return。
4. 发送另一条消息以继续对话，或选择 **新聊天** 重新开始。
5. 使用停止按钮或 <kbd>Escape</kbd> 提前结束生成。

状态栏显示生成进度、解码速度和内存使用情况。使用
右侧窗格配置采样、上下文长度、专家缓存槽位和
运行时选项。有关详细信息和默认值，请参阅[运行时控制](docs/RUNTIME_CONTROLS.md)。

### 命令行界面

CLI 使用现有的 `.gturbo` 安装。如果您通过 Mac 应用
安装了模型，它已经位于 `scratch/gemma4.gturbo`。
否则，请从命令行安装：

```bash
swift run -c release TurboFieldfareRepack \
  --output scratch/gemma4.gturbo \
  --overwrite
```

继续已取消或中断的下载：

```bash
swift run -c release TurboFieldfareRepack \
  --output scratch/gemma4.gturbo \
  --overwrite \
  --resume
```

删除已保存的下载状态：

```bash
swift run -c release TurboFieldfareRepack \
  --discard-partial \
  --output scratch/gemma4.gturbo
```

运行时仅接受包含最终 `manifest.json` 的完整 `.gturbo` 目录。

验证现有安装而不加载模型：

```bash
swift run -c release TurboFieldfareRepack \
  --verify-install \
  --input-gturbo scratch/gemma4.gturbo
```

#### 安装图像支持

配套包安装在文本模型旁边：

```bash
swift run -c release TurboFieldfareRepack \
  --vision-output scratch/gemma4.vision.gturbo \
  --text-model scratch/gemma4.gturbo
```

该包增加约 1.1 GB。使用 `--verify-vision-install` 验证，使用 `--remove-vision-install` 移除已安装的包，使用 `--discard-partial --vision-output <dir>` 丢弃已取消的下载。已取消的传输也可以使用 `--resume` 继续。Mac 应用从其 **图像支持** 部分安装相同的包。

#### 发送图像

```bash
swift run -c release TurboFieldfareCLI \
  --model scratch/gemma4.gturbo \
  --chat-prompt "这张图片里有什么？" \
  --image photo.jpg
```

`--image` 可重复使用，并且需要 `--chat-prompt`；它不能与 `--prompt` 或 `--messages-file` 组合使用。如果没有配套包，运行将停止并提示图像支持不可用。

多轮对话则将其图像携带在消息文件中，作为任何用户消息中的 `image_file` 部分；`--image` 仅涵盖单轮情况。任一方式都需要至少 16 个专家缓存槽位，因为图像提示词总是分块预填充。

#### 指令聊天

将聊天消息放入 JSON 数组，并通过 `--messages-file` 传递：

```json
[
  {"role": "user", "content": "解释为什么分块预填充可以减少首 token 延迟，同时保持内存有界。"}
]
```

```bash
swift run -c release TurboFieldfareCLI \
  --model scratch/gemma4.gturbo \
  --messages-file messages.json
```

这会以与 Mac 应用相同的方式格式化消息。CLI 响应限制
通过 `--max-new` 设置，默认为 1,024 个 token。Mac 应用可以
生成直到所选上下文窗口填满。

常见的生成选项包括 `--max-context`、`--temperature`、`--top-k`、
`--top-p`、`--repetition-penalty`、`--seed` 和可重复的 `--stop` 字符串。
运行时选项包括 `--expert-cache-slots`、`--expert-cache-policy`、
`--prefill`、`--prefill-chunk-tokens` 和 `--rdadvise`；省略的选项使用
[生产默认值](docs/RUNTIME_CONTROLS.md)。运行以下命令
获取完整选项列表：

```bash
swift run -c release TurboFieldfareCLI --help
```

生成的文本输出到标准输出。计时统计信息输出到标准错误；
在脚本中添加 `--quiet` 可抑制该页脚。

### 本地 OpenAI 兼容服务器

构建服务器并将其指向已安装的模型：

```bash
swift build -c release --product TurboFieldfareServer
.build/release/TurboFieldfareServer \
  --model scratch/gemma4.gturbo
```

它监听 `http://127.0.0.1:8080/v1`，支持 Chat Completions、
流式传输、函数工具和单前缀提示词复用。客户端必须
授权并执行每个工具调用。将服务器保持在回环地址；它没有
远程认证或 TLS。

请参阅[本地服务器](docs/OPENAI_SERVER.md)了解测试请求、Python 和
OpenCode 设置、提示词复用、工具处理以及支持的 API 子集。

## 测试与贡献

串行运行公开测试套件：

```bash
Scripts/test.sh
```

在开始模型运行之前，请关闭内存密集型应用并检查
`memory_pressure -Q`。如果报告可用内存很少，请推迟运行。一次
只运行一个 TurboFieldfare 应用、解码服务、CLI、服务器、测试或其他
本地模型进程。

要贡献可比较的性能结果，请遵循
[社区基准测试指南](docs/COMMUNITY_BENCHMARKS.md)。

## 推理引擎工作原理

在每个 transformer 层，Metal 使用常驻权重计算注意力和路由器。
CPU 使用路由器的 top-8 专家 ID 针对该层的 16 槽位 LFU 缓存进行规划，
然后通过有界的并行 `pread` 调用填充未命中，读取 Metal 可见缓冲区。
在这些读取运行期间，Metal 计算常驻的共享专家分支，然后组合共享和路由输出。

提示词预填充使用最多 128 个 token 的块，以便一个获取的专家可以服务
多行。生成过程逐 token 重复路由层循环。
安装器应用相同的有界内存规则：它将远程范围直接重新打包
为 `.gturbo`，而无需暂存完整的分片或张量。

有关 TurboFieldfare 的视频概述，请参阅 Better Stack 的
[Local AI On Apple Silicon uses 7X Less RAM](https://youtu.be/vHhephsP6vU)。

有关模型架构的可视化介绍，请参阅 Maarten Grootendorst 的
[A Visual Guide to Gemma 4](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-gemma-4)。

[系统设计](docs/SYSTEM_DESIGN.md)解释了 `.gturbo` 布局、内存
所有权、预填充、路由器交接、`cb1`/`io`/`cb2` 阶段、Metal 内核和
正确性不变量。

## 状态与范围

TurboFieldfare 目前包括：

- 远程流式重新打包为 `.gturbo` 模型格式
- 指令微调版 Gemma 4 26B-A4B，具有经过验证的聊天格式
- 4-bit MLX 仿射嵌入、注意力、共享专家和路由专家
  权重，以及 8-bit 路由器
- 用于量化 GEMV、注意力、MoE、归一化、
  RoPE、采样和生产融合的自定义 Metal 内核
- 基于 SSD 的路由专家流式传输，具有有界专家缓存
- 用于一次性提示词和新对话轮次的分块预填充，随后
  逐 token 生成
- FP16 KV 存储，为 25 个滑动窗口层提供有界循环存储
  并为 5 个全注意力层提供线性存储
- 精确的 split-K/V 解码注意力，具有独立的归一化 K 和 V 路径
- Swift 库、流式安装器、命令行界面、回环
  OpenAI 兼容服务器和原生 SwiftUI/AppKit Mac 应用，以及配套的
  本地解码服务
- 可选图像输入，来自单独安装的配套包：视觉
  塔在有界临时内存上运行，图像行在滑动窗口层内双向
  参与注意力，并且在视觉塔运行时释放路由专家

当前范围是在至少 8 GB 内存的 Apple Silicon Mac 上，从固定的 Gemma 4 26B-A4B 指令检查点进行文本输入，以及在 M2 或更高版本的 Mac 上进行图像输入。音频和视频不在范围内。

### 未来工作

- 构建 iPhone 和 iPad 应用，然后在移动硬件上测量推理速度和内存使用情况。
- 对更多 Apple Silicon Mac 进行基准测试，尤其是基础版 16 GB M4 Mac mini 和其他 8 GB 机型。

## 实验与技术文档

[塑造 TurboFieldfare 的实验](docs/OPTIMIZATION_JOURNEY.md)
解释了最大的成功、失败的有道理的想法，以及在更强验证下被推翻的早期结果。详细的
[实验记录](docs/experiments/EXPERIMENT_INVENTORY.md)保留了所有 103
条经过审核的条目作为可选证据。

有用的入口点：

- [本地 OpenAI 兼容服务器](docs/OPENAI_SERVER.md)
- [系统设计](docs/SYSTEM_DESIGN