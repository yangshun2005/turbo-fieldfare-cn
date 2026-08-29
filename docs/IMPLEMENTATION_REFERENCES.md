# 实现参考

TurboFieldfare 构建于其他开发者和研究者的工作之上。以下是在 8 GB 内存约束下，对其 Gemma 4 实现、Metal 内核、核外运行时及实验产生实质性影响的资料来源。

行为细节至关重要的上游代码引用已固定到 2026-07-16 检查的提交版本。当项目主页仅用于提供更广泛的设计背景而非行级声明时，则保持分支级别。

## 模型与权重

- 官方 [Gemma 4 模型卡](https://ai.google.dev/gemma/docs/core/model_card_4) 定义了模型系列、26B A4B 混合专家（MoE）形态、混合注意力及预期能力。
- Hugging Face Transformers 为 [Gemma 4 数学](https://github.com/huggingface/transformers/blob/a8609bed2ad1593e7d756006525a10053d4d5bc6/src/transformers/models/gemma4/modular_gemma4.py)、[配置](https://github.com/huggingface/transformers/blob/a8609bed2ad1593e7d756006525a10053d4d5bc6/src/transformers/models/gemma4/configuration_gemma4.py) 和 [RoPE 工具](https://github.com/huggingface/transformers/blob/a8609bed2ad1593e7d756006525a10053d4d5bc6/src/transformers/modeling_rope_utils.py) 提供了可执行的解码器交叉验证。TurboFieldfare 使用它们来验证归一化、K/V 推导、路由、MoE 组合、层缩放及最终 logits。
- [MLX-LM Gemma 4](https://github.com/ml-explore/mlx-lm/blob/15b522f593b7ca5fbc0cac6f7572d40859d2d8fe/mlx_lm/models/gemma4_text.py) 和 [MLX-VLM Gemma 4](https://github.com/Blaizzy/mlx-vlm/blob/84f43753380355c0455a2bafb291d4b7cbcf81d1/mlx_vlm/models/gemma4/language.py) 提供了独立的实现检查。MLX-LM 还作为有界 logit 和质量参考。
- [`mlx-community/gemma-4-26b-a4b-it-4bit`](https://huggingface.co/mlx-community/gemma-4-26b-a4b-it-4bit)，固定于 [`0d77464e`](https://huggingface.co/mlx-community/gemma-4-26b-a4b-it-4bit/tree/0d77464eeb233a2da68ebf9d7dc4edaac7db956d)，是权重、配置、分词器及聊天模板附件的来源。重新打包器保留其 group-64 MLX 仿射值，而非重新量化。
- [Hugging Face swift-transformers](https://github.com/huggingface/swift-transformers) 是直接的分词器依赖。TurboFieldfare 在其周围添加了有界流式去分词化。

## Metal 与内核

- 固定的 [MLX Metal 内核](https://github.com/ml-explore/mlx/tree/4367c73b60541ddd5a266ce4644fd93d20223b6e/mlx/backend/metal/kernels) 是量化 QMV/QMM、RMSNorm、RoPE 和注意力几何结构的主要参考。标记的 [v0.32.0 向量 SDPA](https://github.com/ml-explore/mlx/blob/v0.32.0/mlx/backend/metal/kernels/sdpa_vector.h) 启发了 D512 单遍注意力变体。
- 固定的 [llama.cpp/ggml Metal](https://github.com/ggml-org/llama.cpp/tree/79bba02a6741de194912d370015866414faa83ad/ggml/src/ggml-metal) 为行 SIMD 量化矩阵向量乘、寄存器驻留解码、能力门控内核、内存映射及资源竞争提供了参考。
- [LeetCUDA](https://github.com/xlite-dev/LeetCUDA) 为每行 SIMD GEMV、打包加载、归约、在线 softmax 和 split-KV 注意力提供了可迁移的模式。

<a id="apple-metal"></a>
### Apple 平台契约

- Apple 的 [Metal 性能原语指南](https://developer.apple.com/download/files/Metal-Performance-Primitives-Programming-Guide.pdf) 和 [Metal 张量会话](https://developer.apple.com/videos/play/wwdc2026/330/) 定义了 `MTLTensor`、协作输入、`mpp::tensor_ops::matmul2d`、执行作用域、数据类型和对齐的平台契约。它们指导了分阶段仿射 MPP 预填充路径。

### Apple 着色器操作

- Apple 的 [内联 Metal 4 操作](https://developer.apple.com/documentation/metal/running-inline-ml-operations-in-a-shader-with-metal-4) 记录了在 Metal 4 实验中考虑的着色器局部张量和内联协作操作。

## 核外推理

- [`danveloper/flash-moe`](https://github.com/danveloper/flash-moe)、[`Anemll/flash-moe`](https://github.com/Anemll/flash-moe) 和 [SwiftLM](https://github.com/SharpAI/SwiftLM) 为 Apple Silicon 上基于 SSD 的 MoE、位置读取、可复用专家缓冲区、I/O 工作线程及 GPU 同步提供了参考。
- Apple 的 [LLM in a Flash](https://arxiv.org/abs/2312.11514) 围绕传输字节数、有效读取大小和闪存调度构建了核外问题框架。
- Apple 的 Darwin [`pread(2)`](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/pread.2.html)、[`mmap(2)`](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/mmap.2.html) 和 [`fcntl(2)`](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/fcntl.2.html) 记录了并发偏移读取、页对齐及诸如 `F_RDADVISE` 之类的文件建议 API。

## KV 缓存与注意力研究

- [FlashAttention](https://arxiv.org/abs/2205.14135)、[在线归一化器计算](https://arxiv.org/abs/1805.02867) 和 [Flash-Decoding](https://crfm.stanford.edu/2023/10/12/flashdecoding.html) 为 TurboFieldfare 的 split-KV 内核提供了分块注意力和关联在线 softmax 原理。
- 固定的 [vLLM 注意力算子](https://github.com/vllm-project/vllm/tree/530852f9591a822ff4065908778a58fa015f0e69/vllm/v1/attention/ops) 和 [vLLM Metal 内核 v2](https://github.com/vllm-project/vllm-metal/tree/11f1b453b74c60d113d67f9a5e7fda41500fd5b5/vllm_metal/metal/kernels_v2) 是变换和量化 KV 缓存、融合反量化及在线 softmax 归约的实现参考。
- [TurboQuant](https://arxiv.org/abs/2504.19874) 和 [Open-TQ-Metal](https://arxiv.org/abs/2604.16957) 为被否决的 K4/V4 KV 缓存实验提供了参考。