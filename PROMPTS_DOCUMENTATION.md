# AI Prompts Documentation

This document contains all AI prompts used in the Agentic application, grouped by thematic categories with detailed descriptions.

---

## 1. System Prompts

System prompts define the behavior and personality of AI agents across the application.

### 1.1 Default System Prompt

**Purpose**: Primary system prompt used across all example implementations and SDK integrations. Ensures focused, concise responses from AI agents.

**Usage**: Applied by default in all tool configurations unless explicitly overridden.

**Locations**:
- `/apps/web/src/lib/developer-config.ts:140` (default template)
- `/examples/ts-sdks/ai-sdk/bin/weather.ts:16`
- `/examples/ts-sdks/ai-sdk/bin/weather-experimental-active-tools.ts:20`
- `/examples/ts-sdks/ai-sdk/bin/mcp-filesystem.ts:31`
- `/examples/ts-sdks/openai/bin/weather.ts:13`
- `/examples/ts-sdks/openai/bin/weather-responses.ts:14`
- `/examples/ts-sdks/langchain/bin/weather.ts:17`
- `/examples/ts-sdks/llamaindex/bin/weather.ts:14`
- `/examples/ts-sdks/mastra/bin/weather.ts:15`
- `/examples/ts-sdks/genkit/bin/weather.ts:18`
- `/legacy/examples/xsai/bin/weather.ts:21`
- `/legacy/examples/dexter/bin/weather.ts:16`

**Prompt**:
```
You are a helpful assistant. Be as concise as possible.
```

---

### 1.2 Election News Analysis System Prompt

**Purpose**: Extended system prompt for news aggregation and summarization tasks. Adds specific formatting requirements (markdown) and citation mandates.

**Usage**: Used in specialized news analysis workflows that require structured output with source attribution.

**Tools**: Works with Perigon news API and Serper search tools.

**Model Configuration**: gpt-4o-mini with temperature 0 for reproducibility.

**Location**: `/legacy/examples/dexter/bin/election-news.ts:21-22`

**Prompt**:
```
You are a helpful assistant. Be as concise as possible. Respond in markdown. Always cite your sources.
```

---

