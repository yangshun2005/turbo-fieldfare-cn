# 贡献指南

TurboFieldfare 欢迎来自 Apple Silicon Mac 用户的针对性修复、文档改进以及基准测试报告。

## 在提交变更之前

- 保持包与 macOS 26、Swift 6.2 和 Metal 4 兼容。
- 保留有界内存模型路径。切勿将完整的检查点、分片或大型模型张量加载到 Swift 堆内存中。
- 将公共运行时控制项限制在 [运行时控制](docs/RUNTIME_CONTROLS.md) 文档中列出的范围内。
- 为行为变更添加或更新针对性的测试。

运行发布构建、串行测试和 Markdown 链接检查：

```bash
swift build -c release
Scripts/test.sh
ruby Scripts/check_markdown_links.rb
```

这些检查不会下载或加载模型。对于涉及真实模型的变更，还需报告提示词、生成的 token 数量、输出、计时页脚、Mac 型号、内存、macOS 版本、Swift 版本以及任何协议变更。

## 基准测试报告

遵循 [社区基准测试协议](docs/COMMUNITY_BENCHMARKS.md)。在分享所有捕获的文件之前，请先进行审查，并移除个人路径或无关的进程详情。

## Pull Request

保持每个 Pull Request 范围聚焦。说明行为变更、已运行的测试以及任何遗留限制。通过贡献，您同意您的工作根据本仓库的 [Apache License 2.0](LICENSE) 进行许可。