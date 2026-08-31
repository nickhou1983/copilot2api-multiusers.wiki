# copilot2api-multiusers

`copilot2api-multiusers` 是一个轻量级 Go 代理，将 GitHub Copilot 的模型能力转换为 OpenAI、Anthropic、Gemini 和 AmpCode 兼容 API。它适合在本地开发环境中，让现有 AI SDK、命令行工具和应用通过统一地址使用 GitHub Copilot。

> ⚠️ **警告：** 本项目仅面向本地开发。请勿将服务直接暴露到公网，否则可能泄露管理能力并消耗 GitHub Copilot 配额。

## 主要功能

| 功能 | 说明 |
| --- | --- |
| 多协议兼容 | 同时提供 OpenAI Chat Completions、Responses、Embeddings，Anthropic Messages，以及 Gemini Generate Content 兼容端点 |
| 多账号隔离 | 每个下游 API Key 映射到一个 GitHub 账号；凭据、模型缓存和用量统计相互独立 |
| 智能模型路由 | 根据上游模型能力，在 `/messages`、`/responses` 和 `/chat/completions` 之间选择最佳路径并进行格式转换 |
| 流式响应 | 支持 OpenAI、Anthropic 和 Gemini SSE；Anthropic 原生流提供空闲保活和卡死连接超时保护 |
| Web 管理界面 | 通过 `/admin/` 新增、认证、更新和删除账号，并管理 API Key、模型列表和统计数据 |
| 自动认证 | 支持 GitHub Device Flow，并可按账号选择 `exchange` 或 `direct` 认证模式 |
| 模型管理 | 缓存上游模型列表 5 分钟，支持在管理界面查看模型能力并手动刷新 |
| 用量监控 | 按账号和模型统计输入、输出、缓存命中、缓存写入和请求数，并提供 Copilot 配额查询 |
| AmpCode 兼容 | AI 推理请求通过 Copilot 执行，登录、线程和遥测等管理请求转发到 `ampcode.com` |

## 1. OpenAI、Anthropic 与 Gemini API 兼容

项目可以作为多种客户端的统一本地网关：

- **OpenAI**：支持 Chat Completions、Responses、Embeddings 和模型列表。
- **Anthropic**：支持 Messages、流式 Messages 和 Token 计数。
- **Gemini**：支持模型列表、内容生成、流式内容生成和 Token 估算。
- **AmpCode**：支持 OpenAI、Anthropic、Google provider 路由及 Amp CLI 所需的管理请求。

因此，OpenAI SDK、Claude Code、Codex、Gemini CLI 和 AmpCode 等工具只需修改 API Base URL，即可接入同一个服务。

默认监听地址为 `http://127.0.0.1:7777`。OpenAI 与 Codex 客户端通常将 Base URL 设为 `http://127.0.0.1:7777/v1`；Anthropic 和 Gemini 客户端使用不带 `/v1` 的默认地址。

## 2. 基于模型能力的智能路由

不同 GitHub Copilot 模型支持的上游端点并不完全相同。代理会读取模型能力，并自动选择可用路径：

- Anthropic 请求优先使用原生 `/v1/messages`。
- 不支持原生 Messages 时，自动转换到 `/responses` 或 `/chat/completions`。
- OpenAI Chat Completions 与 Responses 可在模型只支持另一端点时双向转换。
- Gemini 请求会转换为模型支持的 Chat Completions 或 Responses 请求，再转换回 Gemini 响应。

对于 Anthropic 原生请求，代理还支持模型别名、1M 上下文变体检测、`context_management`、`search_result`、Computer Use beta 头过滤，以及 `cache_control.scope` 兼容处理。

## 3. 多 GitHub 账号与 API Key 路由

服务始终以多账号模式运行。`accounts.json` 保存下游 API Key 与 GitHub 账号的一对一映射：

```json
{
  "accounts": [
    {
      "id": "alice",
      "api_key": "sk-alice-example",
      "token_dir": "alice",
      "auth_mode": "direct"
    }
  ]
}
```

客户端通过对应协议的标准方式选择账号：

| 协议 | API Key 位置 |
| --- | --- |
| OpenAI | `Authorization: Bearer <api_key>` |
| Anthropic | `x-api-key: <api_key>` |
| Gemini | `x-goog-api-key: <api_key>` 或 `?key=<api_key>` |

没有有效 API Key 的请求会返回 `401 Unauthorized`。每个账号使用独立的凭据目录、认证客户端和模型缓存，避免账号之间共享 Token 或路由状态。

## 4. Web 管理界面

访问 `http://127.0.0.1:7777/admin/` 可完成账号的日常维护：

- 新增账号并自动生成安全的 `sk-` API Key。
- 通过浏览器完成 GitHub Device Flow 授权。
- 轮换 API Key，修改 Token 目录或认证模式。
- 删除账号并实时更新运行中的路由，无需重启服务。
- 查看账号认证状态、Token 信息和上游 API 地址。
- 查看上游模型、上下文窗口、最大输出、支持端点等能力信息。
- 强制刷新模型列表，立即更新能力路由依据。
- 查看或重置账号与模型维度的 Token 用量统计。

可设置 `COPILOT2API_ADMIN_TOKEN` 保护管理界面。启用后，请通过 `X-Admin-Token` 请求头或 `admin_token` 查询参数提供管理 Token。

## 5. 两种上游认证模式

每个账号可独立选择认证模式：

| 模式 | 行为 | 适用场景 |
| --- | --- | --- |
| `exchange` | 使用 GitHub OAuth Token 换取短期 Copilot Token，并自动刷新 | 默认模式，兼容原有 VS Code Copilot Chat 风格请求 |
| `direct` | 直接使用 GitHub OAuth Token 访问 Copilot API，不进行短期 Token 交换 | OpenCode 风格接入及需要直接认证的场景 |

账号配置优先于全局环境变量 `COPILOT2API_AUTH_MODE`。两种模式都可通过管理界面启动 Device Flow。

## 6. 稳定的流式传输

OpenAI、Anthropic 和 Gemini 格式均支持 SSE 流式输出。针对长时间推理，Anthropic 原生流还提供：

- 默认每 15 秒空闲时注入一次标准 `ping` 事件，降低 NAT、CDN 或负载均衡器断开连接的概率。
- 默认在上游连续静默 600 秒后发送终止错误，释放卡死的连接。
- 发送 `X-Accel-Buffering: no`，避免 nginx 等反向代理缓冲 SSE。
- 客户端断开时及时取消上游读取。

保活与静默上限可分别通过 `COPILOT2API_SSE_KEEPALIVE_SECONDS` 和 `COPILOT2API_SSE_MAX_IDLE_SECONDS` 调整，设为 `0` 可关闭对应行为。

## 7. 用量、缓存与配额

- `/usage` 返回当前账号的 Copilot 计划、配额与重置时间等信息。
- 管理界面的 Stats 页按账号和模型展示输入、输出、缓存命中、缓存写入及请求数。
- 统计数据保存在 `<token-dir>/stats.json`，服务重启后仍然保留。
- 模型列表缓存 5 分钟，并使用并发去重避免重复请求上游。

> OpenAI Chat Completions 流式请求只有在客户端发送 `stream_options.include_usage` 时才能记录 Token 数量，但请求次数始终会被统计。

## API 端点总览

| 端点 | 方法 | 用途 |
| --- | --- | --- |
| `/v1/chat/completions` | POST | OpenAI Chat Completions |
| `/v1/responses` | POST | OpenAI Responses API |
| `/v1/embeddings` | POST | OpenAI Embeddings |
| `/v1/models` | GET | OpenAI 格式的模型列表 |
| `/v1/messages` | POST | Anthropic Messages |
| `/v1/messages/count_tokens` | POST | Anthropic Token 计数 |
| `/v1beta/models` | GET | Gemini 格式的模型列表 |
| `/v1beta/models/{model}:generateContent` | POST | Gemini 内容生成 |
| `/v1beta/models/{model}:streamGenerateContent` | POST | Gemini 流式内容生成 |
| `/v1beta/models/{model}:countTokens` | POST | Gemini Token 估算 |
| `/usage` | GET | Copilot 配额查询 |
| `/admin/` | GET | Web 管理界面 |
| `/amp/v1/*` | 多种 | AmpCode AI 请求 |
| `/api/provider/*` | 多种 | AmpCode provider 请求 |
| `/api/*` | 多种 | AmpCode 管理请求反向代理 |

## 请求链路

```mermaid
flowchart LR
    Client[AI 客户端或 SDK] --> Key[API Key 识别]
    Key --> Account[选择 GitHub 账号]
    Account --> Protocol{协议处理器}
    Protocol --> OpenAI[OpenAI]
    Protocol --> Anthropic[Anthropic]
    Protocol --> Gemini[Gemini]
    OpenAI --> Route[模型能力路由与格式转换]
    Anthropic --> Route
    Gemini --> Route
    Route --> Auth[账号独立认证与 Token]
    Auth --> Copilot[GitHub Copilot API]
    Copilot --> Stats[用量统计]
    Stats --> Client
```

## 快速开始与更多资料

- [中文 README：安装、配置和客户端示例](https://github.com/nickhou1983/copilot2api-multiusers/blob/main/README.zh-CN.md)
- [认证流程说明](https://github.com/nickhou1983/copilot2api-multiusers/blob/main/docs/auth-flow.zh-CN.md)
- [项目更新记录](https://github.com/nickhou1983/copilot2api-multiusers/blob/main/CHANGELOG.zh-CN.md)
- [源代码仓库](https://github.com/nickhou1983/copilot2api-multiusers)
