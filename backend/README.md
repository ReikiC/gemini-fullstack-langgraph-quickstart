# LangGraph Agent Backend

A LangGraph-based AI agent backend built with FastAPI and powered by Google Gemini.

## Features

- LangGraph agent implementation
- FastAPI web server
- Google Gemini integration
- Real-time chat interface
- Docker containerization

## Installation

This project uses [uv](https://docs.astral.sh/uv/) for fast Python package management.

```bash
# Install dependencies
uv sync

# Run the development server
uv run langgraph dev
```

## Development

Run tests:
```bash
make test
```

Format code:
```bash
make format
```

Lint code:
```bash
make lint
```

## 当前 Agent

```
从 Agent 真实性看，当前系统是：

generate_query Agent
├─ 类型：真实 Agent ✓
├─ 工具：SearchQueryList（结构化输出）
├─ 能力：理解查询，分解问题
└─ 知识来源：LLM 的推理能力（合法）

web_research Agent
├─ 类型：模拟 Agent ✗
├─ 工具：无（只有 LLM）
├─ 能力：假装搜索，生成幻觉
└─ 知识来源：LLM 的训练数据（不可靠）

reflection Agent
├─ 类型：真实 Agent ✓
├─ 工具：Reflection（结构化输出）
├─ 能力：分析和判断
└─ 知识来源：对已有数据的推理（合法）

finalize_answer Agent
├─ 类型：真实 Agent ✓
├─ 工具：无（但只基于已有数据）
├─ 能力：综合和生成答案
└─ 知识来源：已验证的研究结果（合法）

系统的不一致性：
   ❌ 一个 Agent（web_research）在造假
   ✓ 其他三个 Agent 在真实工作
```