# 本地 OpenAI 兼容服务器

`TurboFieldfareServer` 为单个 Gemma 模型提供本地 Chat Completions API。它绑定到 `127.0.0.1`，无认证或 TLS。请勿通过代理或隧道暴露它。

## 启动服务器

首先，使用 Mac 应用或 `TurboFieldfareRepack` 安装模型。然后检查没有其他 TurboFieldfare 模型进程在运行：

```bash
pgrep -fl 'TurboFieldfareServer|TurboFieldfareMac|TurboFieldfareDecodeService|TurboFieldfareCLI|TurboFieldfarePackageTests|swiftpm-testing-helper|mlx_lm|mlx-lm'
```

如果命令打印出匹配项，请勿启动服务器。

```bash
swift build -c release --product TurboFieldfareServer
.build/release/TurboFieldfareServer \
  --model scratch/gemma4.gturbo \
  --port 8080 \
  --max-context 16384
```

服务器在打开端口之前加载模型。等待 `TurboFieldfareServer ready`，然后在客户端使用期间保持进程运行。

从另一个终端检查服务器：

```bash
curl --silent --show-error http://127.0.0.1:8080/health
curl --silent --show-error http://127.0.0.1:8080/v1/models
curl --silent --show-error http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "gemma-4-26b-a4b-it",
    "messages": [{"role": "user", "content": "Reply with exactly READY."}],
    "temperature": 0,
    "max_completion_tokens": 16
  }'
```

默认情况下，服务器运行一次生成，并允许最多四个额外的请求用于准备或排队。该限制在提示渲染和分词之前强制执行。使用 `--queue-limit` 更改它。按 Control-C 停止服务器。

## 运行时设置

服务器接受与 CLI 相同的运行时标志，具有相同的值和默认值。有关每个标志的作用，请参阅 [运行时控制](RUNTIME_CONTROLS.md)。

```bash
.build/release/TurboFieldfareServer \
  --model scratch/gemma4.gturbo \
  --expert-cache-slots 32 \
  --expert-cache-policy lru \
  --prefill on \
  --prefill-chunk-tokens 64 \
  --rdadvise bounded
```

不带这些标志时，服务器运行生产默认值：16 个专家缓存槽位、LFU 淘汰策略、分块预填充开启（128 token 块）、读取建议关闭。值在模型加载前验证，因此不支持的值会以用法文本退出，而不是在启动过程中途失败。分块预填充需要至少 16 个专家缓存槽位，因此 `--expert-cache-slots 8` 需要 `--prefill off`。

这些设置在进程生命周期内固定。更改它们需要重启服务器。

## 连接客户端

基础 URL 为 `http://127.0.0.1:8080/v1`。某些客户端库需要 API 密钥，但服务器会忽略它。

Python：

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="local")
response = client.chat.completions.create(
    model="gemma-4-26b-a4b-it",
    messages=[{"role": "user", "content": "Say hello in one sentence."}],
)
print(response.choices[0].message.content)
```

OpenCode：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "turbofieldfare": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "TurboFieldfare",
      "options": {
        "baseURL": "http://127.0.0.1:8080/v1",
        "apiKey": "local"
      },
      "models": {
        "gemma-4-26b-a4b-it": {
          "name": "Gemma 4 26B-A4B IT",
          "attachment": true,
          "modalities": {
            "input": ["text", "image"],
            "output": ["text"]
          },
          "limit": {
            "context": 16384,
            "output": 4096
          }
        }
      }
    }
  }
}
```

在 OpenCode 中选择 `turbofieldfare/gemma-4-26b-a4b-it`。

`attachment` 和 `modalities` 是使图像工作的关键。OpenCode 根据此配置决定模型是否接受图像，而不是根据 `/v1/models` 返回的 `capabilities` 字段，因此没有它们，OpenCode 会在发送任何内容之前以“此模型不支持图像输入”为由拒绝图像。然后图像通过 OpenCode 的 `read` 工具到达服务器，该工具将图像文件作为附件返回；请明确要求它读取文件。

Pi 使用其 `openai-completions` 适配器：

```json
{
  "providers": {
    "turbofieldfare": {
      "baseUrl": "http://127.0.0.1:8080/v1",
      "api": "openai-completions",
      "apiKey": "local",
      "compat": {
        "supportsReasoningEffort": false,
        "supportsStrictMode": false,
        "supportsUsageInStreaming": true
      },
      "models": [{
        "id": "gemma-4-26b-a4b-it",
        "name": "Gemma 4 26B-A4B IT",
        "reasoning": false,
        "input": ["text", "image"],
        "contextWindow": 16384,
        "maxTokens": 4096
      }]
    }
  }
}
```

保持客户端上下文设置等于或低于服务器的 `--max-context`。

Pi 的 `input` 字段声明图像支持的方式与 OpenCode 的 `modalities` 相同。有了它，`pi -p @photo.png "What is in this image?"` 将图像作为 `image_url` 部分中的 base64 数据 URL 发送，这正是此服务器接受的格式；其 RPC 接口接受显式的 `images` 数组并产生相同的请求。

## 提示复用

单前缀 KV 复用默认开启。每次请求都发送完整的消息历史。当请求完全延续保留的对话时，服务器复用已验证的 KV 前缀，并在以下位置报告复用的 token 数量：

```text
usage.prompt_tokens_details.cached_tokens
```

服务器保留一个前缀。不同或不兼容的历史会替换它。使用 `--prompt-cache-mode off` 禁用复用。

## 工具调用

服务器可以返回 OpenAI 风格的函数调用，但无法授权或执行它们。客户端运行工具循环：

1. 在 `tools` 中发送函数 Schema。
2. 当 `finish_reason` 为 `"tool_calls"` 时，检查每个函数名称和 JSON 参数对象。在运行函数之前应用客户端的常规权限检查。
3. 追加助手消息，包括其未更改的 `tool_calls`。
4. 将每个结果追加为 `role: "tool"` 消息。其 `tool_call_id` 必须与它所解析的调用匹配。
5. 再次发送完整的历史和工具 Schema。

服务器仅接受函数工具。省略 `tool_choice` 或将其设置为 `auto` 以允许调用。将其设置为 `none` 以禁用它们。服务器不支持 `required`、命名工具选择或 `parallel_tool_calls: false`。

工具 Schema 需要在顶层具有非空对象和显式的 JSON Schema 类型。嵌套属性和项可以使用可空形式，包含一个具体类型加上 `null`，包括等效的双分支 `anyOf` 和不相交的 `oneOf` 形式。字符串常量联合也受支持。重叠的 `oneOf`、混合类型联合（如 `string | object`）和 `allOf` 返回 HTTP 400 并带有 `invalid_tool_schema`；服务器不会猜测模型应使用哪个分支。

## 支持的 API

端点：

- `GET /health`
- `GET /v1/models`
- `POST /v1/chat/completions`

Chat Completions 支持 JSON 和 Server-Sent Events 响应。设置 `"stream": true` 以进行流式传输。设置 `"stream_options": {"include_usage": true}` 以接收最终的用量块。

请求可以包含系统、开发者、用户、助手和工具消息。支持的选项包括 `temperature`、`top_p`、`top_k`、`repetition_penalty`、`seed`、`stop`、`max_tokens`、`max_completion_tokens` 和函数工具字段。

服务器支持一个模型和一个选择。它不支持 Responses API、旧版 Completions、嵌入、结构化输出、批处理、对数概率或远程模型切换。

上下文长度可以是 4K、8K、16K、32K 或 64K。默认值为 16K。更大的 FP16 KV 上下文使用更多内存。在 8 GB Mac 上，一次运行一个模型进程并监视内存压力。

对于长请求，stderr 报告请求生命周期为已准备、已排队、生成中、已完成或失败。它包括 token 计数和计时，但不包括提示文本、工具参数、标头或请求体。

## 图像

`messages[].content` 接受用户消息中的 `image_url` 部分。任何其他角色上的 `image_url` 返回 HTTP 400。URL 必须是数据 URL，并且 `detail` 必须不存在或设置为 `auto`。

图像字节在请求体到达时写入磁盘，因此大上传不会驻留在内存中。在解码任何像素之前，服务器会计算图像将占用的 token 数量，如果它们不适合上下文，则拒绝请求。超出限制的请求体和图像返回 HTTP 413。

`GET /v1/models` 在加载了有效的配套包时将 `capabilities` 报告为 `["text", "image"]`，否则报告为 `["text"]`。`GET /health` 在 `vision` 下报告相同的状态，分别为 `ready`、`missing`、`invalid` 或 `unsupported`。`unsupported` 表示图像塔无法在此 Mac 上运行；它需要 M2 或更新版本。文本请求仍然可用。

使用 `--vision-pack <dir>` 和 `--vision-residency on-demand|keep-ready` 选择包和驻留策略。