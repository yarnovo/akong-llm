# CONTRACTS · akong-llm

本仓上下游契约。改公开 API · 必同 PR 改本文件。

## 上游 (本仓依赖)

### LLM provider HTTP API

| Provider | endpoint | SDK |
|---|---|---|
| DashScope (阿里灵积) | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `openai` |
| DeepSeek | `https://api.deepseek.com/v1` | `openai` |
| 智谱 / 百川 / Qwen / vLLM 自部署 | 各自 base_url | `openai` |
| Anthropic | `https://api.anthropic.com` | `anthropic` |

### Python 包

- `openai==2.36.0`
- `anthropic>=0.40.0,<1.0.0`

## 下游 (依赖本仓)

### akong-runtime

| 用法 | 函数 |
|---|---|
| 跑 LLM 调用 | `LLMClient.chat_completion(messages, tools)` → `ChatResponse` |
| 工厂 | `connect(provider, model, api_key, base_url)` |

### akong-pickup

同 akong-runtime · 通过 LLMClient 接口调 LLM (实际通过 akong-runtime 间接依赖)。

### 各 agent 仓 (cast-agents 等)

直接 import `akong_llm` 拿 `OpenAICompatibleClient / AnthropicClient` 实例 · 注入 `runtime.run`。

## 公开 API surface

```python
from akong_llm import (
    LLMClient,
    OpenAICompatibleClient,
    AnthropicClient,
    ChatResponse,
    ToolCall,
    Usage,
    LLMError,
    connect,
)
```

`chat_completion` 接 OpenAI 风 messages (含 system/tool role + tool_calls 字段) · AnthropicClient 内部 normalize 到 Anthropic schema。

## 不在本仓负责

- session 持久化 (akong-session)
- tool 注册中心 (akong-tools)
- runtime 主循环 (akong-runtime)
- 凭证管理 (vault skill)
