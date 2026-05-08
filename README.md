# akong-llm

`akong` agent framework 的 **LLM provider 抽象层**。

8 仓拆分自 `akong-agent-harness` 的 `llm.py` (老板 5-9 拍 · 激进版 8 仓拆)。

## 内容

- `LLMClient` Protocol · sync `chat_completion(messages, tools)` → `ChatResponse`
- `OpenAICompatibleClient` · DashScope / DeepSeek / Qwen / 智谱 / vLLM 等 90% provider 走它
- `AnthropicClient` · claude-* 原生 (tool_use / tool_result block)
- `ChatResponse / ToolCall / Usage` · 统一 normalize 数据类
- `connect(provider=...)` · 工厂函数

## 依赖

- `openai` · OpenAI 兼容 SDK
- `anthropic` · Anthropic SDK
- 零内部依赖 (不依赖 akong-* 任何仓)

## 用法

```python
from akong_llm import connect, OpenAICompatibleClient, ChatResponse

client = connect(provider="openai-compatible", model="deepseek-v3.1", api_key="sk-xxx")
resp: ChatResponse = await client.chat_completion(
    messages=[{"role": "user", "content": "hi"}],
    tools=None,
)
print(resp.content)
```

## 设计

老板 5-8 砍 streaming · `chat_completion` sync 直返完整 `ChatResponse` · 不 yield · 不 SSE · 不 async generator。

## 安装

```bash
uv add "akong-llm @ git+https://github.com/yarnovo/akong-llm.git@main"
```

## 测试

```bash
uv sync --group dev
uv run pytest
```

## 上下游

- 上游: 无 (零内部依赖)
- 下游: `akong-runtime` · `akong-pickup` · 任何直调 LLM 的 agent 仓
