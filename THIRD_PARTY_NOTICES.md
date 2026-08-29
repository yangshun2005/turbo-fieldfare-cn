# 第三方软件与模型条款

TurboFieldfare 仓库源代码依据 [Apache License 2.0](LICENSE) 许可发布。该许可适用于 TurboFieldfare 自身的源代码和文档，但不会对模型权重或第三方包进行重新许可。

本文件记录了 2026-07-15 执行的依赖审查。此文件仅为归属辅助材料，不构成法律建议。任何分发编译产物的个人或组织，还必须保留该产物中所包含的确切依赖版本所要求的许可证和 NOTICE 材料。

## 模型权重

模型权重不包含在本仓库中。安装程序会下载
[`mlx-community/gemma-4-26b-a4b-it-4bit`](https://huggingface.co/mlx-community/gemma-4-26b-a4b-it-4bit)
的固定修订版本 `0d77464eeb233a2da68ebf9d7dc4edaac7db956d`，并在本地重新打包。其模型卡片将其描述为 Google Gemma 4 26B-A4B 指令检查点的 Apache-2.0 量化版本。Google 依据 [Apache License 2.0](https://ai.google.dev/gemma/apache_2) 发布 Gemma 4。

下载的权重仍属于受其来源条款约束的独立作品。请勿将权重作为 TurboFieldfare 发布版本的一部分进行再分发。

## Swift 包依赖图

下表涵盖了由已检入的 [`Package.resolved`](Package.resolved) 中 `swift package show-dependencies` 报告的全部依赖图。确切的修订版本已记录在该文件中。

| 包 | 版本 | 锁定检出中的许可证 |
| --- | --- | --- |
| [swift-transformers](https://github.com/huggingface/swift-transformers) | 1.3.3 | Apache-2.0 |
| [swift-jinja](https://github.com/huggingface/swift-jinja) | 2.3.6 | Apache-2.0 |
| [swift-huggingface](https://github.com/huggingface/swift-huggingface) | 0.9.0 | Apache-2.0 |
| [EventSource](https://github.com/mattt/EventSource) | 1.4.1 | MIT |
| [swift-nio](https://github.com/apple/swift-nio) | 2.101.3 | Apache-2.0；适用上游 NOTICE |
| [swift-atomics](https://github.com/apple/swift-atomics) | 1.3.0 | Apache-2.0（含运行时库例外） |
| [swift-collections](https://github.com/apple/swift-collections) | 1.5.1 | Apache-2.0（含运行时库例外） |
| [swift-system](https://github.com/apple/swift-system) | 1.6.4 | Apache-2.0（含运行时库例外） |
| [swift-crypto](https://github.com/apple/swift-crypto) | 4.5.0 | Apache-2.0；适用上游 NOTICE |
| [swift-asn1](https://github.com/apple/swift-asn1) | 1.7.0 | Apache-2.0；适用上游 NOTICE |
| [yyjson](https://github.com/ibireme/yyjson) | 0.12.0 | MIT |
| [SwiftMath](https://github.com/mgriebling/SwiftMath) | 修订版本 `1d2c908` | MIT；内置数学字体为 GUST 和 OFL 许可 |

在此解析的依赖图中未发现 copyleft 或自定义非商业许可证。依赖项的许可证文件仍具有最终权威性。对于二进制分发，请从 `Package.resolved` 中记录的确切修订版本中收集其许可证和 NOTICE 文件；请勿将此摘要视为该文件包的替代品。