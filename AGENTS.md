# TurboFieldfare

在 Apple Silicon 上使用 Swift 和 Metal 对 Gemma 4 26B-A4B 进行推理。

## 范围

此检出用于运行和报告现有行为。除非用户要求，否则不要编辑源代码、更改运行时默认值或开始优化工作。

## 布局和命令

`Sources/TurboFieldfareFormat/` 拥有仅依赖 Foundation 的 `.gturbo` v1 线缆协议。`Sources/TurboFieldfare/` 是运行时；`Sources/TurboFieldfareRepack/`、`Sources/TurboFieldfareCLI/`、`Sources/TurboFieldfareServer/` 和 `Sources/TurboFieldfareApp/` 包含安装程序、CLI、回环服务器和 Mac 应用。`Tests/` 包含有针对性的公开测试；`docs/` 包含设计、基准测试和实验笔记。

```bash
swift run -c release TurboFieldfareRepack --output scratch/gemma4.gturbo
swift run -c release TurboFieldfareRepack --output scratch/gemma4.gturbo --resume
swift build -c release
.build/release/TurboFieldfareMac
swift run -c release TurboFieldfareCLI \
  --model scratch/gemma4.gturbo \
  --prompt "The capital of France is" \
  --max-new 64
```

安装程序会流式下载固定的模型，而不会暂存完整的源检查点。仅在要求时设置 `HF_TOKEN`。下载大小约为 15 GB。取消操作会保留已验证的完整范围；使用 `--resume` 继续它们，或使用 `--discard-partial --output scratch/gemma4.gturbo` 删除它们。

## 本地服务器

请遵循 [服务器指南](docs/OPENAI_SERVER.md) 了解启动命令、健康检查、客户端设置、提示词复用、工具循环和支持的 API 行为。首先应用下面的模型进程检查；切勿启动第二个模型进程或终止现有进程。

将服务器保持在 `127.0.0.1` 上；它没有远程身份验证或 TLS，因此不要代理、隧道或暴露它。来自本地模型的工具调用永远不会绕过客户端的正常权限策略。在需要服务器时保持执行会话存活，并且只停止您启动的服务器。

## 测试规则

在模型运行之前，要求 macOS 26+、Swift 6.2+、足够的磁盘空间、可接受的 `memory_pressure -Q`、完整的 `scratch/gemma4.gturbo`，并且 `pgrep -fl 'TurboFieldfareServer|TurboFieldfareMac|TurboFieldfareDecodeService|TurboFieldfareCLI|TurboFieldfarePackageTests|swiftpm-testing-helper|mlx_lm|mlx-lm'` 没有进程。如果检查失败，请告知用户并停止；不要终止应用或删除、重新安装模型。

通过 `Scripts/test.sh` 运行包测试。一次只运行一个应用、CLI 或使用模型的测试。

对于性能结果，构建一次 release 版本，并严格遵循 [社区基准测试指南](docs/COMMUNITY_BENCHMARKS.md)。不要启用实验性控制或性能分析。

不要为了运行测试而下载完整的检查点、复制 `.gturbo` 模型、创建工作树或清除缓存。

报告提交哈希、硬件和内存、macOS、Swift 版本、确切命令、退出代码、完整的计时页脚或错误，以及每个协议偏差。将结果视为测量值，而不是性能上限。

## 应用控制

Mac 应用通过固定的 Gemma 4 IT 聊天格式发送提示词。它暴露了上下文长度、温度、Top-K、Top-P、专家缓存槽、预填充和 RDADVISE。默认值为温度 `0.2`、Top-K `64` 和 Top-P `0.95`。该应用保留一个内存中的对话，并在轮次之间复用其 FP16 KV 状态。HUD 显示生成速率、上下文使用情况、解码服务内存，以及悬停时的缓存令牌复用；上次运行还显示首令牌时间和 I/O。使用 **新建聊天** 清除记录、KV 谱系、仪表和保留的图像。重新加载或卸载会保留记录，但将其标记为在新模型上下文之外。使用其同级 `TurboFieldfareDecodeService` 构建应用；它永远不会加载第二个进程内模型。请参阅 [README](README.md) 和 [运行时控制](docs/RUNTIME_CONTROLS.md)。

## 图像

图像支持是一个可选的 `<name>.vision.gturbo` 配套包，位于文本模型旁边。没有它，文本运行时行为与之前完全相同。

```bash
swift run -c release TurboFieldfareRepack \
  --vision-output scratch/gemma4.vision.gturbo \
  --text-model scratch/gemma4.gturbo
```

无模型测试套件涵盖预处理、塔内核、配套格式、安装程序事务、提示词渲染和服务器入口。需要真实安装包的情况在缺少 `scratch/gemma4.gturbo` 及其配套包时会自行跳过，因此没有模型的检出仍然可以正常运行。

保持图像路径故障关闭。如果包缺失或无效，请说明图像支持不可用。切勿接受图像然后像未发送一样回答。