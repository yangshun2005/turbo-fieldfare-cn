# 客户端请求测试夹具

## OpenCode

于 2026-07-23 从 `opencode-ai@1.15.11` 捕获的已脱敏请求体。
该源码版本固定了 `ai` 6.0.168、
`@ai-sdk/openai-compatible` 2.0.41 和 `@ai-sdk/provider` 3.0.8。

- `opencode-1.15.11-initial.json`：11,521 字节的初始流式请求。
- `opencode-1.15.11-tool-result.json`：12,153 字节的后续请求，包含
  模拟服务器的助手 `read` 调用和 OpenCode 的工具结果。

## DeepSeek Harness

于 2026-08-21 从 `@deepseek-ai/dsh@0.1.1-rc.1`（无头模式，Node v24.19.0）捕获的已脱敏请求体，
通过日志代理驱动兼容性测试平台。dsh 的 LLM 层是
`@earendil-works/pi-ai`，基于 `openai-completions`。

- `dsh-0.1.1-rc.1-initial.json`：包含全部 25 个默认工具的初始流式代理请求。
  `workflow` 工具的 `args` 参数是一个裸的 `{type: object}` 节点，携带
  `additionalProperties` —— 这种 Schema 形态曾导致聊天模板渲染崩溃（PR 138）。
- `dsh-0.1.1-rc.1-tool-result.json`：后续请求，包含模拟服务器的
  助手 `bash` 调用和 dsh 的工具结果。

工作区路径已脱敏为 `/tmp/dsh-workspace`。

临时路径和调用 ID 均为确定性的且已脱敏。这些测试夹具
不包含任何凭据或用户仓库内容。