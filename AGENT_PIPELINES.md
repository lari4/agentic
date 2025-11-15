# Agent Pipelines Documentation

This document describes all agent workflow pipelines and execution patterns used in the Agentic application, including data flow, prompt sequences, and framework-specific implementations.

---

## Table of Contents

1. [Basic Tool Calling Pipeline (Single-Turn)](#1-basic-tool-calling-pipeline-single-turn)
2. [Iterative Tool Calling Pipeline (Multi-Turn)](#2-iterative-tool-calling-pipeline-multi-turn)
3. [Framework-Agnostic Tool Wrapper Pattern](#3-framework-agnostic-tool-wrapper-pattern)
4. [Gateway Request/Response Flow](#4-gateway-requestresponse-flow)
5. [MCP Integration Pattern](#5-mcp-integration-pattern)
6. [Tool Provider Pattern](#6-tool-provider-pattern)
7. [Agentic Tool Client Pattern](#7-agentic-tool-client-pattern)
8. [Origin Adapter Patterns](#8-origin-adapter-patterns)
9. [Schema Transformation & Validation](#9-schema-transformation--validation)
10. [Complete End-to-End Message Passing](#10-complete-end-to-end-message-passing)

---

## 1. Basic Tool Calling Pipeline (Single-Turn)

### Overview

The simplest agent pipeline where the AI framework automatically handles tool execution in a single operation. The developer provides tools and a prompt, and the framework manages the entire tool calling lifecycle internally.

### Frameworks

- Vercel AI SDK
- Firebase GenKit
- Mastra
- LlamaIndex

### Example Files

- `/examples/ts-sdks/ai-sdk/bin/weather.ts`
- `/examples/ts-sdks/genkit/bin/weather.ts`
- `/examples/ts-sdks/mastra/bin/weather.ts`
- `/examples/ts-sdks/llamaindex/bin/weather.ts`

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    BASIC TOOL CALLING PIPELINE                           │
└─────────────────────────────────────────────────────────────────────────┘

User Input
    │
    │  "What is the weather in San Francisco?"
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 1. Load Tools                                    │
│                                                  │
│ - Fetch tools from Agentic gateway             │
│ - Convert to framework format                  │
│ - Register with AI model                       │
└─────────────────────────────────────────────────┘
    │
    │  Tools: [getWeather]
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 2. Create Messages                              │
│                                                  │
│ System: "You are a helpful assistant.          │
│          Be as concise as possible."           │
│                                                  │
│ User: "What is the weather in                  │
│        San Francisco?"                         │
└─────────────────────────────────────────────────┘
    │
    │  Messages array with system + user prompts
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 3. AI Model Invocation (Framework Managed)     │
│                                                  │
│ - Framework sends messages to AI model         │
│ - Model decides if tool use is needed          │
│ - If yes, model generates tool call            │
└─────────────────────────────────────────────────┘
    │
    │  Model decision: Use tool "getWeather"
    │  Tool args: { location: "San Francisco" }
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 4. Automatic Tool Execution (Framework)        │
│                                                  │
│ - Framework intercepts tool call               │
│ - Validates arguments against schema           │
│ - Executes tool function                       │
│ - Captures result                              │
└─────────────────────────────────────────────────┘
    │
    │  Tool result: { temp: 72, conditions: "Sunny" }
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 5. Automatic Result Processing (Framework)     │
│                                                  │
│ - Framework appends tool result to messages    │
│ - Sends back to AI model automatically         │
│ - Model generates final response               │
└─────────────────────────────────────────────────┘
    │
    │  Final AI response with tool result incorporated
    │
    ▼
Final Output
    │
    │  "The weather in San Francisco is 72°F and sunny."
    │
    ▼
```

### Data Flow

#### Step 1: Load Tools
**Input**: Deployment identifier (e.g., `@agentic/weather`)
**Output**: Array of `AIFunction` objects
**Data Structure**:
```typescript
AIFunction {
  spec: {
    name: "getWeather",
    description: "Get current weather for a location",
    parameters: ZodSchema
  },
  execute: async (args) => { /* HTTP call to gateway */ }
}
```

#### Step 2: Create Messages
**Input**: User prompt string, system prompt string
**Output**: Messages array
**Data Structure**:
```typescript
[
  { role: 'system', content: 'You are a helpful assistant. Be as concise as possible.' },
  { role: 'user', content: 'What is the weather in San Francisco?' }
]
```

#### Step 3: AI Model Invocation
**Input**: Messages array + Tools array
**Output**: AI decision (text response OR tool call request)
**Model Decision**:
```typescript
{
  toolCalls: [{
    id: "call_123",
    type: "function",
    function: {
      name: "getWeather",
      arguments: '{"location":"San Francisco"}'
    }
  }]
}
```

#### Step 4: Tool Execution
**Input**: Tool name + parsed arguments
**Output**: Tool result
**Execution**:
```typescript
// Framework automatically calls:
await getWeather({ location: "San Francisco" })

// Returns:
{
  location: "San Francisco",
  temperature: 72,
  conditions: "Sunny",
  humidity: 65
}
```

#### Step 5: Result Processing
**Input**: Tool result
**Output**: Final AI response
**Framework Action**: Automatically appends to message history and recalls model:
```typescript
// Framework adds to messages:
{
  role: 'tool',
  content: JSON.stringify(toolResult),
  tool_call_id: "call_123"
}

// Model generates final response:
"The weather in San Francisco is 72°F and sunny."
```

### Framework-Specific Implementations

#### Vercel AI SDK
```typescript
import { generateText } from 'ai'
import { AgenticToolClient } from '@agentic/tool-client'

const tools = await AgenticToolClient.fromIdentifier('@agentic/weather')

const result = await generateText({
  model: anthropic('claude-3-5-sonnet-20241022'),
  system: 'You are a helpful assistant. Be as concise as possible.',
  prompt: 'What is the weather in San Francisco?',
  tools: tools.toAISDKTools(),
  maxSteps: 5
})

console.log(result.text)
```

**Key Feature**: `maxSteps` controls maximum tool call iterations

#### Firebase GenKit
```typescript
import { generate } from '@genkit-ai/ai'
import { AgenticToolClient } from '@agentic/tool-client'

const tools = await AgenticToolClient.fromIdentifier('@agentic/weather')

const result = await generate({
  model: anthropic('claude-3-5-sonnet-20241022'),
  system: 'You are a helpful assistant. Be as concise as possible.',
  prompt: 'What is the weather in San Francisco?',
  tools: tools.toGenKitTools(),
  config: { temperature: 0 }
})

console.log(result.text)
```

**Key Feature**: GenKit uses `config` object for model parameters

### Key Characteristics

- **Automatic Iteration**: Framework handles all tool calling iterations
- **Zero Manual Control**: Developer doesn't manage message loop
- **Simplified API**: Single function call returns final result
- **Implicit Message History**: Framework maintains conversation context internally
- **Error Handling**: Framework handles tool execution failures
- **Maximum Steps Control**: Prevents infinite loops with configurable limits

### Use Cases

- Simple one-off queries requiring single tool usage
- Prototyping and demos
- Applications where the framework's automatic behavior is sufficient
- Scenarios with trusted tools that don't need manual approval

---

