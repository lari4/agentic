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

## 2. Iterative Tool Calling Pipeline (Multi-Turn)

### Overview

A manual message loop pattern where the developer has explicit control over each iteration of tool calling. Unlike the automatic pattern, this requires the developer to:
1. Call the AI model
2. Check if tools were requested
3. Execute tools manually
4. Append results to message history
5. Call the AI model again with updated messages
6. Repeat until the model returns a text response

This pattern provides maximum control and transparency over the agent's behavior.

### Frameworks

- OpenAI SDK (explicit manual control)
- Any framework when using the Responses API pattern

### Example Files

- `/examples/ts-sdks/openai/bin/weather.ts`
- `/examples/ts-sdks/openai/bin/weather-responses.ts`

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│              ITERATIVE TOOL CALLING PIPELINE (Multi-Turn)               │
└─────────────────────────────────────────────────────────────────────────┘

User Input
    │
    │  "What is the weather in San Francisco?"
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 1. Initialize Message History                   │
│                                                  │
│ messages = [                                    │
│   { role: 'system', content: systemPrompt },   │
│   { role: 'user', content: userPrompt }        │
│ ]                                               │
└─────────────────────────────────────────────────┘
    │
    │  Initial messages array
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 2. First AI Model Call                          │
│                                                  │
│ response = await client.chat.completions.create({│
│   model: "gpt-4o-mini",                         │
│   messages: messages,                           │
│   tools: toolDefinitions,                       │
│   temperature: 0                                │
│ })                                              │
└─────────────────────────────────────────────────┘
    │
    │  Model response with tool_calls
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 3. Check Response Type                          │
│                                                  │
│ if (response.choices[0].finish_reason ===      │
│     'tool_calls') {                            │
│   // Continue to tool execution               │
│ } else {                                       │
│   // Return final text response               │
│ }                                              │
└─────────────────────────────────────────────────┘
    │
    │  Has tool_calls → Continue
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 4. Append Assistant Message with Tool Calls    │
│                                                  │
│ messages.push({                                 │
│   role: 'assistant',                           │
│   content: null,                               │
│   tool_calls: response.tool_calls              │
│ })                                              │
└─────────────────────────────────────────────────┘
    │
    │  Messages: [system, user, assistant(tool_calls)]
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 5. Execute Each Tool Call Manually             │
│                                                  │
│ for (const toolCall of response.tool_calls) {  │
│   const args = JSON.parse(toolCall.arguments)  │
│   const result = await executeToolFunction(    │
│     toolCall.function.name,                    │
│     args                                       │
│   )                                            │
│                                                 │
│   messages.push({                              │
│     role: 'tool',                              │
│     tool_call_id: toolCall.id,                │
│     content: JSON.stringify(result)           │
│   })                                           │
│ }                                              │
└─────────────────────────────────────────────────┘
    │
    │  Messages: [system, user, assistant(tool_calls), tool(result)]
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 6. Second AI Model Call (with tool results)    │
│                                                  │
│ response = await client.chat.completions.create({│
│   model: "gpt-4o-mini",                         │
│   messages: messages, // Now includes tool results│
│   tools: toolDefinitions,                       │
│   temperature: 0                                │
│ })                                              │
└─────────────────────────────────────────────────┘
    │
    │  Model processes tool results
    │
    ▼
┌─────────────────────────────────────────────────┐
│ 7. Check if More Tools Needed                  │
│                                                  │
│ Loop back to step 3 if more tool_calls         │
│ Otherwise, extract final text response         │
└─────────────────────────────────────────────────┘
    │
    │  No more tool_calls → Extract text
    │
    ▼
Final Output
    │
    │  "The weather in San Francisco is 72°F and sunny."
    │
    ▼
```

### Data Flow

#### Step 1: Initialize Messages
**Input**: System prompt, user prompt
**Output**: Initial messages array
```typescript
const messages: Message[] = [
  {
    role: 'system',
    content: 'You are a helpful assistant. Be as concise as possible.'
  },
  {
    role: 'user',
    content: 'What is the weather in San Francisco?'
  }
]
```

#### Step 2: First AI Call
**Input**: Messages array + tool definitions
**Output**: AI response (potentially with tool_calls)
```typescript
const response = {
  id: 'chatcmpl-123',
  choices: [{
    index: 0,
    message: {
      role: 'assistant',
      content: null,
      tool_calls: [{
        id: 'call_abc123',
        type: 'function',
        function: {
          name: 'getWeather',
          arguments: '{"location":"San Francisco"}'
        }
      }]
    },
    finish_reason: 'tool_calls'
  }]
}
```

#### Step 3: Response Type Check
**Logic**: Determine next action based on `finish_reason`
```typescript
if (response.choices[0].finish_reason === 'tool_calls') {
  // Extract tool calls and execute
  const toolCalls = response.choices[0].message.tool_calls
} else if (response.choices[0].finish_reason === 'stop') {
  // Extract final text response
  return response.choices[0].message.content
}
```

#### Step 4: Append Assistant Message
**Action**: Add AI's tool call request to message history
```typescript
messages.push({
  role: 'assistant',
  content: null,
  tool_calls: response.choices[0].message.tool_calls
})
```

#### Step 5: Execute Tools
**Input**: Tool call requests
**Output**: Tool results appended to messages
```typescript
for (const toolCall of toolCalls) {
  // Parse arguments
  const args = JSON.parse(toolCall.function.arguments)
  // { location: "San Francisco" }

  // Execute tool
  const result = await tools[toolCall.function.name].execute(args)
  // { temperature: 72, conditions: "Sunny", humidity: 65 }

  // Append result to messages
  messages.push({
    role: 'tool',
    tool_call_id: toolCall.id,
    content: JSON.stringify(result)
  })
}
```

**Message History at this point**:
```typescript
[
  { role: 'system', content: 'You are a helpful assistant...' },
  { role: 'user', content: 'What is the weather in San Francisco?' },
  { role: 'assistant', tool_calls: [{ id: 'call_abc123', function: { name: 'getWeather', arguments: '...' } }] },
  { role: 'tool', tool_call_id: 'call_abc123', content: '{"temperature":72,"conditions":"Sunny",...}' }
]
```

#### Step 6: Second AI Call
**Input**: Messages array with tool results
**Output**: Final response (or more tool calls)
```typescript
const response2 = await client.chat.completions.create({
  model: 'gpt-4o-mini',
  messages: messages,
  tools: toolDefinitions,
  temperature: 0
})

// Response:
{
  choices: [{
    message: {
      role: 'assistant',
      content: 'The weather in San Francisco is 72°F and sunny.'
    },
    finish_reason: 'stop'
  }]
}
```

#### Step 7: Loop Control
**Logic**: Continue iteration if more tools needed
```typescript
while (true) {
  const response = await callAI(messages)

  if (response.choices[0].finish_reason === 'tool_calls') {
    // Execute tools and continue loop
    await executeToolsAndAppendResults(response.choices[0].message.tool_calls, messages)
  } else {
    // Return final response
    return response.choices[0].message.content
  }
}
```

### Framework-Specific Implementation

#### OpenAI SDK (Manual Loop)
```typescript
import OpenAI from 'openai'
import { Msg } from '@agentic/core'
import { AgenticToolClient } from '@agentic/tool-client'

const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY })
const tools = await AgenticToolClient.fromIdentifier('@agentic/weather')

// Initialize messages
const messages = [
  Msg.system('You are a helpful assistant. Be as concise as possible.'),
  Msg.user('What is the weather in San Francisco?')
]

// Manual iteration loop
let response = await client.chat.completions.create({
  model: 'gpt-4o-mini',
  messages,
  tools: tools.toOpenAITools(),
  temperature: 0
})

while (response.choices[0].finish_reason === 'tool_calls') {
  const message = response.choices[0].message

  // Append assistant's tool call request
  messages.push(Msg.assistant({ tool_calls: message.tool_calls }))

  // Execute each tool
  for (const toolCall of message.tool_calls) {
    const toolName = toolCall.function.name
    const toolArgs = JSON.parse(toolCall.function.arguments)

    // Find and execute the tool
    const tool = tools.find(t => t.spec.name === toolName)
    const result = await tool.execute(toolArgs)

    // Append tool result
    messages.push(Msg.toolResult({
      tool_call_id: toolCall.id,
      content: JSON.stringify(result)
    }))
  }

  // Call AI again with tool results
  response = await client.chat.completions.create({
    model: 'gpt-4o-mini',
    messages,
    tools: tools.toOpenAITools(),
    temperature: 0
  })
}

// Extract final response
console.log(response.choices[0].message.content)
```

### Message Type Helpers

The `/stdlib/core/src/message.ts` file provides helper functions for creating properly formatted messages:

```typescript
// System message
Msg.system(content: string)
// → { role: 'system', content: '...' }

// User message
Msg.user(content: string)
// → { role: 'user', content: '...' }

// Assistant message with text
Msg.assistant(content: string)
// → { role: 'assistant', content: '...' }

// Assistant message with tool calls
Msg.assistant({ tool_calls: ToolCall[] })
// → { role: 'assistant', content: null, tool_calls: [...] }

// Tool result
Msg.toolResult({ tool_call_id: string, content: string })
// → { role: 'tool', tool_call_id: '...', content: '...' }
```

### Key Characteristics

- **Manual Control**: Developer manages entire message loop
- **Explicit Iteration**: Each tool call iteration is visible and controllable
- **Transparent Message History**: Full conversation history is in developer's control
- **Custom Logic**: Can add logging, approval gates, error handling between steps
- **Tool Call Inspection**: Can inspect and modify tool calls before execution
- **Fine-grained Error Handling**: Handle tool execution failures at each step

### Use Cases

- Applications requiring human approval before tool execution
- Complex workflows with custom logic between tool calls
- Debugging and logging tool interactions
- Applications with custom rate limiting or cost control
- Scenarios requiring tool call modification or filtering
- Systems with custom error recovery logic

### Comparison: Automatic vs Manual

| Aspect | Automatic (Pipeline #1) | Manual (Pipeline #2) |
|--------|-------------------------|---------------------|
| **Code Complexity** | Low (single function call) | High (manual loop) |
| **Control** | Framework-managed | Full developer control |
| **Message History** | Implicit | Explicit |
| **Tool Execution** | Automatic | Manual |
| **Error Handling** | Framework default | Custom per-step |
| **Logging** | Limited | Full visibility |
| **Approval Gates** | Not possible | Easy to implement |
| **Use Case** | Simple automation | Complex workflows |

---

## 3. Framework-Agnostic Tool Wrapper Pattern

### Overview

This is not a runtime pipeline but rather an architectural pattern that enables the same tool definitions to work across multiple AI frameworks. The pattern provides a unified abstraction layer (`AIFunction`) that can be converted to framework-specific formats.

This allows developers to:
- Define tools once
- Use them with any supported AI framework (AI SDK, OpenAI, LangChain, GenKit, Mastra, LlamaIndex)
- Switch frameworks without rewriting tool code

### Core Abstraction

All tools conform to the `AIFunction` interface defined in `/stdlib/core/src/types.ts`:

```typescript
interface AIFunction<InputSchema = any, Output = any> {
  // Tool specification (name, description, parameters)
  spec: AIFunctionSpec

  // Execution logic
  execute: (input: InputSchema) => Promise<Output>

  // Parse and validate input
  parseInput?: (input: unknown) => InputSchema

  // Input schema (Zod or JSON Schema)
  inputSchema?: ZodSchema | JSONSchema
}
```

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│              FRAMEWORK-AGNOSTIC TOOL WRAPPER PATTERN                     │
└─────────────────────────────────────────────────────────────────────────┘

                          Tool Definition Layer
┌──────────────────────────────────────────────────────────────────────────┐
│                                                                          │
│  Tool (e.g., Weather API)                                               │
│  ┌────────────────────────────────────────────────────────────┐         │
│  │  const weatherTool: AIFunction = {                         │         │
│  │    spec: {                                                 │         │
│  │      name: "getWeather",                                   │         │
│  │      description: "Get current weather",                   │         │
│  │      parameters: z.object({ location: z.string() })        │         │
│  │    },                                                       │         │
│  │    execute: async (input) => { /* API call */ }           │         │
│  │  }                                                         │         │
│  └────────────────────────────────────────────────────────────┘         │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │  Universal AIFunction
                                    │
                    ┌───────────────┼───────────────┐
                    │               │               │
                    ▼               ▼               ▼
         ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
         │   AI SDK Adapter │ │ OpenAI Adapter   │ │LangChain Adapter│
         │                  │ │                  │ │                  │
         │  toAISDKTools()  │ │ toOpenAITools()  │ │toLangChainTools()│
         └──────────────────┘ └──────────────────┘ └──────────────────┘
                    │               │               │
                    │ Transform     │ Transform     │ Transform
                    │ Schema        │ Schema        │ Schema
                    │               │               │
                    ▼               ▼               ▼
         ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
         │   AI SDK Tool    │ │  OpenAI Tool     │ │ LangChain Tool   │
         │   Definition     │ │  Definition      │ │  Definition      │
         └──────────────────┘ └──────────────────┘ └──────────────────┘
                    │               │               │
                    │               │               │
                    ▼               ▼               ▼
         ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
         │ generateText()   │ │ chat.completions │ │ AgentExecutor    │
         │   (AI SDK)       │ │   (OpenAI)       │ │  (LangChain)     │
         └──────────────────┘ └──────────────────┘ └──────────────────┘
```

### Framework-Specific Transformations

#### 3.1 AI SDK Transformation

**Location**: `/stdlib/ai-sdk/src/ai-sdk.ts`

**Transformation**: Zod → Zod (pass-through), JSON Schema → `jsonSchema()`

```typescript
import { tool } from 'ai'

function toAISDKTool(aiFunction: AIFunction) {
  return tool({
    description: aiFunction.spec.description,
    parameters: aiFunction.inputSchema, // Zod schema passed directly
    execute: async (args) => {
      const result = await aiFunction.execute(args)
      return result
    }
  })
}
```

**Schema Handling**:
- Accepts Zod schemas directly
- Converts JSON Schema using `jsonSchema()` helper
- No additional transformation needed for Zod

**Usage Example**:
```typescript
import { generateText } from 'ai'

const tools = await AgenticToolClient.fromIdentifier('@agentic/weather')

const result = await generateText({
  tools: tools.toAISDKTools(), // Converts to AI SDK format
  // ... other params
})
```

---

#### 3.2 OpenAI Transformation

**Location**: `/examples/ts-sdks/openai/bin/weather.ts`

**Transformation**: Any schema → OpenAI function definition format

```typescript
function toOpenAITool(aiFunction: AIFunction) {
  return {
    type: 'function',
    function: {
      name: aiFunction.spec.name,
      description: aiFunction.spec.description,
      parameters: zodToJsonSchema(aiFunction.inputSchema) // Convert to JSON Schema
    }
  }
}
```

**Schema Handling**:
- Converts Zod to JSON Schema using `zodToJsonSchema()`
- OpenAI requires JSON Schema format for parameters
- Must include `type: 'function'` wrapper

**Usage Example**:
```typescript
import OpenAI from 'openai'

const tools = await AgenticToolClient.fromIdentifier('@agentic/weather')

const response = await client.chat.completions.create({
  tools: tools.toOpenAITools(), // Converts to OpenAI format
  // ... other params
})
```

---

#### 3.3 LangChain Transformation

**Location**: `/stdlib/langchain/src/langchain.ts`

**Transformation**: Any → Zod object, requires string output via `stringifyForModel()`

```typescript
import { DynamicStructuredTool } from '@langchain/core/tools'

function toLangChainTool(aiFunction: AIFunction) {
  return new DynamicStructuredTool({
    name: aiFunction.spec.name,
    description: aiFunction.spec.description,
    schema: ensureZodObject(aiFunction.inputSchema), // Must be Zod object
    func: async (args) => {
      const result = await aiFunction.execute(args)
      return stringifyForModel(result) // Must return string
    }
  })
}
```

**Schema Handling**:
- **Requires** Zod schema (no JSON Schema support)
- Schema must be Zod object type
- **Critical**: Tool function must return a string (LangChain requirement)
- Uses `stringifyForModel()` to convert results to string

**Usage Example**:
```typescript
import { ChatOpenAI } from '@langchain/openai'
import { AgentExecutor, createToolCallingAgent } from 'langchain/agents'

const tools = await AgenticToolClient.fromIdentifier('@agentic/weather')

const agent = await createToolCallingAgent({
  llm: new ChatOpenAI(),
  tools: tools.toLangChainTools(), // Converts to LangChain format
  prompt: promptTemplate
})
```

---

#### 3.4 GenKit Transformation

**Location**: `/stdlib/genkit/src/genkit.ts`

**Transformation**: Different keys for Zod (`inputSchema`) vs JSON (`inputJsonSchema`)

```typescript
import { defineTool } from '@genkit-ai/ai'

function toGenKitTool(aiFunction: AIFunction) {
  const toolConfig = {
    name: aiFunction.spec.name,
    description: aiFunction.spec.description,
    // Use different key based on schema type
    ...(isZodSchema(aiFunction.inputSchema)
      ? { inputSchema: aiFunction.inputSchema }
      : { inputJsonSchema: aiFunction.inputSchema }
    )
  }

  return defineTool(toolConfig, async (input) => {
    return await aiFunction.execute(input)
  })
}
```

**Schema Handling**:
- Supports both Zod and JSON Schema
- Uses `inputSchema` key for Zod
- Uses `inputJsonSchema` key for JSON Schema
- Detects schema type automatically

**Usage Example**:
```typescript
import { generate } from '@genkit-ai/ai'

const tools = await AgenticToolClient.fromIdentifier('@agentic/weather')

const result = await generate({
  tools: tools.toGenKitTools(), // Converts to GenKit format
  // ... other params
})
```

---

#### 3.5 Mastra Transformation

**Location**: `/stdlib/mastra/src/mastra.ts`

**Transformation**: Everything converted to Zod via `convertSchemaToZod()`

```typescript
import { createTool } from '@mastra/core'

function toMastraTool(aiFunction: AIFunction) {
  return createTool({
    id: aiFunction.spec.name,
    description: aiFunction.spec.description,
    inputSchema: convertSchemaToZod(aiFunction.inputSchema), // Always Zod
    execute: async (args) => {
      return await aiFunction.execute(args.context.input)
    }
  })
}
```

**Schema Handling**:
- **Always converts to Zod**
- Uses `convertSchemaToZod()` helper
- JSON Schema is converted to Zod before use
- Execution receives `{ context: { input: ... } }` structure

**Usage Example**:
```typescript
import { Agent } from '@mastra/core'

const tools = await AgenticToolClient.fromIdentifier('@agentic/weather')

const agent = new Agent({
  tools: tools.toMastraTools(), // Converts to Mastra format
  // ... other params
})
```

---

#### 3.6 LlamaIndex Transformation

**Location**: `/stdlib/llamaindex/src/llamaindex.ts`

**Transformation**: Uses `FunctionTool.from()` wrapper

```typescript
import { FunctionTool } from 'llamaindex'

function toLlamaIndexTool(aiFunction: AIFunction) {
  return FunctionTool.from(
    async (args: any) => {
      const result = await aiFunction.execute(args)
      return JSON.stringify(result) // LlamaIndex expects string
    },
    {
      name: aiFunction.spec.name,
      description: aiFunction.spec.description,
      parameters: zodToJsonSchema(aiFunction.inputSchema) // JSON Schema
    }
  )
}
```

**Schema Handling**:
- Converts Zod to JSON Schema
- Uses `FunctionTool.from()` factory
- Result must be stringified (similar to LangChain)

**Usage Example**:
```typescript
import { ReActAgent } from 'llamaindex'

const tools = await AgenticToolClient.fromIdentifier('@agentic/weather')

const agent = new ReActAgent({
  tools: tools.toLlamaIndexTools(), // Converts to LlamaIndex format
  // ... other params
})
```

---

### AIFunctionSet - Tool Collection Management

**Location**: `/stdlib/core/src/ai-function-set.ts`

A collection class that normalizes tool management across frameworks:

```typescript
class AIFunctionSet {
  private functions: AIFunction[]

  // Add tools
  add(...fns: AIFunction[]) { /* ... */ }

  // Filter tools
  pick(...names: string[]) { /* ... */ }
  omit(...names: string[]) { /* ... */ }

  // Convert to framework-specific formats
  toAISDKTools(): Record<string, Tool>
  toOpenAITools(): OpenAI.ChatCompletionTool[]
  toLangChainTools(): DynamicStructuredTool[]
  toGenKitTools(): any[]
  toMastraTools(): any[]
  toLlamaIndexTools(): FunctionTool[]
}
```

**Usage**:
```typescript
const tools = new AIFunctionSet()
  .add(weatherTool, searchTool, calculatorTool)
  .pick('weatherTool', 'searchTool') // Only use specific tools
  .omit('calculatorTool') // Exclude specific tools

// Use with any framework
const aiSdkTools = tools.toAISDKTools()
const openaiTools = tools.toOpenAITools()
const langchainTools = tools.toLangChainTools()
```

---

### Schema Transformation Summary

| Framework | Input Schema | Output Format | Special Requirements |
|-----------|-------------|---------------|---------------------|
| **AI SDK** | Zod or JSON Schema | Zod (preferred) | None |
| **OpenAI** | Any | JSON Schema | Must convert Zod to JSON |
| **LangChain** | **Only Zod** | Zod Object | **Must return string** |
| **GenKit** | Zod or JSON Schema | Uses different keys | Auto-detects type |
| **Mastra** | Any | **Always Zod** | Converts JSON to Zod |
| **LlamaIndex** | Any | JSON Schema | **Must stringify result** |

---

### Key Benefits

1. **Write Once, Use Everywhere**: Define tools once, use across all frameworks
2. **Type Safety**: Full TypeScript support with Zod schemas
3. **Validation**: Automatic input validation via Zod
4. **Flexibility**: Switch frameworks without rewriting tools
5. **Consistency**: Same tool behavior across all frameworks
6. **Maintainability**: Update tool logic in one place

---

### Example: Cross-Framework Tool

```typescript
// 1. Define tool once
const weatherTool: AIFunction = {
  spec: {
    name: 'getWeather',
    description: 'Get current weather for a location',
    parameters: z.object({
      location: z.string().describe('City name')
    })
  },
  execute: async ({ location }) => {
    const response = await fetch(`https://api.weather.com/${location}`)
    return await response.json()
  }
}

// 2. Use with AI SDK
import { generateText } from 'ai'
const aiSdkResult = await generateText({
  tools: { weather: weatherTool },
  // ...
})

// 3. Use with OpenAI
import OpenAI from 'openai'
const openaiResult = await client.chat.completions.create({
  tools: [toOpenAITool(weatherTool)],
  // ...
})

// 4. Use with LangChain
import { DynamicStructuredTool } from '@langchain/core/tools'
const langchainTool = toLangChainTool(weatherTool)
const agent = await createToolCallingAgent({
  tools: [langchainTool],
  // ...
})
```

Same tool, three different frameworks, zero code duplication.

---

## 4. Gateway Request/Response Flow

### Overview

The Gateway is a Cloudflare Worker that acts as a proxy between AI agents and origin services (MCP servers or OpenAPI endpoints). It handles:
- Request routing and transformation
- Authentication and rate limiting
- Caching and response optimization
- Usage tracking for billing
- Schema validation

This pipeline describes how requests flow through the gateway from client to origin and back.

### Location

- **Gateway Application**: `/apps/gateway/src/app.ts`
- **HTTP Edge Request**: `/apps/gateway/src/lib/resolve-http-edge-request.ts`
- **MCP Edge Request**: `/apps/gateway/src/lib/resolve-mcp-edge-request.ts`
- **Origin Tool Call**: `/apps/gateway/src/lib/resolve-origin-tool-call.ts`

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                  GATEWAY REQUEST/RESPONSE FLOW                          │
└─────────────────────────────────────────────────────────────────────────┘

AI Agent / User
    │
    │  HTTP POST to https://gateway.agentic.so/{deploymentId}/{toolName}
    │  Headers: { Authorization: "Bearer <token>" }
    │  Body: { location: "San Francisco" }
    │
    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 1: Resolve Edge Request                                            │
│                                                                          │
│ • Parse URL (extract deploymentId, toolName)                           │
│ • Detect mode: HTTP tool call vs MCP protocol                          │
│ • Route to appropriate handler                                         │
└─────────────────────────────────────────────────────────────────────────┘
    │
    │  Deployment ID: "abc123"
    │  Tool Name: "getWeather"
    │  Mode: HTTP
    │
    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 2: Resolve HTTP Request                                           │
│                                                                          │
│ • Fetch deployment from database                                       │
│ • Find tool definition in deployment config                            │
│ • Parse and validate request body against tool schema                  │
│ • Extract consumer credentials from headers                            │
│ • Authenticate consumer (if required)                                  │
└─────────────────────────────────────────────────────────────────────────┘
    │
    │  Deployment: { originAdapter: "openapi", tools: [...] }
    │  Tool: { name: "getWeather", schema: {...}, originOperation: "GET /weather" }
    │  Args: { location: "San Francisco" }
    │  Consumer: { id: "consumer123", team: {...} }
    │
    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 3: Execute Origin Tool Call                                       │
│                                                                          │
│ A. Pre-execution Checks:                                               │
│    • Check rate limits (per consumer, per deployment)                  │
│    • Check cache (if enabled for this tool)                            │
│    • Validate args against tool schema (strict mode)                   │
│                                                                          │
│ B. Origin Request Construction:                                        │
│    • Build origin-specific request format:                             │
│      - OpenAPI: HTTP request with path/query/body params              │
│      - MCP: JSON-RPC callTool request                                 │
│    • Add origin authentication (if configured)                         │
│    • Set timeouts and retry policies                                   │
│                                                                          │
│ C. Origin Execution:                                                    │
│    • Send request to origin server                                     │
│    • Handle errors and retries                                         │
│    • Parse response                                                     │
└─────────────────────────────────────────────────────────────────────────┘
    │
    │  Origin Response: { temperature: 72, conditions: "Sunny" }
    │
    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 4: Transform Response                                             │
│                                                                          │
│ • Convert origin response to standardized format                       │
│ • Apply response transformations (if configured)                       │
│ • Add metadata (execution time, cache status, etc.)                    │
│ • Validate response against expected schema                            │
└─────────────────────────────────────────────────────────────────────────┘
    │
    │  Transformed Response: {
    │    data: { temperature: 72, conditions: "Sunny" },
    │    metadata: { executionTime: 245, cached: false }
    │  }
    │
    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 5: Post-Process & Return                                          │
│                                                                          │
│ • Track usage for billing (log to analytics)                           │
│ • Update cache (if enabled)                                            │
│ • Add response headers:                                                 │
│   - X-RateLimit-Limit                                                  │
│   - X-RateLimit-Remaining                                              │
│   - Cache-Control                                                      │
│   - X-Agentic-Trace-Id                                                 │
│ • Return HTTP 200 with JSON body                                       │
└─────────────────────────────────────────────────────────────────────────┘
    │
    │  HTTP 200 OK
    │  Headers: {
    │    "X-RateLimit-Limit": "1000",
    │    "X-RateLimit-Remaining": "999",
    │    "Cache-Control": "max-age=3600"
    │  }
    │  Body: { temperature: 72, conditions: "Sunny" }
    │
    ▼
AI Agent / User
```

### Data Flow Details

#### Step 1: Resolve Edge Request

**Input**: HTTP Request
```http
POST /abc123/getWeather HTTP/1.1
Host: gateway.agentic.so
Authorization: Bearer sk_consumer_xyz789
Content-Type: application/json

{ "location": "San Francisco" }
```

**Processing**:
```typescript
// Parse URL
const url = new URL(request.url)
const pathParts = url.pathname.split('/').filter(Boolean)

const deploymentIdentifier = pathParts[0]  // "abc123"
const toolOrPath = pathParts.slice(1).join('/')  // "getWeather"

// Detect mode
const isMCP = toolOrPath === 'mcp' || request.headers.get('Content-Type')?.includes('application/json-rpc')

// Route to handler
if (isMCP) {
  return await resolveMCPEdgeRequest(request, deploymentIdentifier)
} else {
  return await resolveHTTPEdgeRequest(request, deploymentIdentifier, toolOrPath)
}
```

**Output**:
```typescript
{
  deploymentIdentifier: "abc123",
  toolName: "getWeather",
  mode: "http"
}
```

---

#### Step 2: Resolve HTTP Request

**Input**: Parsed request data
**Processing**:

```typescript
// 1. Fetch deployment from database
const deployment = await db.query.deployments.findFirst({
  where: eq(deployments.identifier, deploymentIdentifier)
})

if (!deployment) {
  throw new Error('Deployment not found')
}

// 2. Find tool in deployment config
const tool = deployment.config.tools.find(t => t.name === toolName)

if (!tool) {
  throw new Error(`Tool '${toolName}' not found`)
}

// 3. Parse request body
const requestBody = await request.json()

// 4. Validate against tool schema
const validatedArgs = await validateToolArgs(requestBody, tool.inputSchema)

// 5. Authenticate consumer
const authHeader = request.headers.get('Authorization')
const consumerToken = authHeader?.replace('Bearer ', '')

const consumer = await authenticateConsumer(consumerToken, deployment.id)

if (!consumer && deployment.requiresAuth) {
  throw new Error('Authentication required')
}
```

**Output**:
```typescript
{
  deployment: {
    id: "dep_123",
    identifier: "abc123",
    originAdapter: "openapi",
    originConfig: { baseUrl: "https://api.weather.com" },
    tools: [...]
  },
  tool: {
    name: "getWeather",
    description: "Get current weather",
    inputSchema: { type: "object", properties: {...} },
    originOperation: "GET /weather"
  },
  args: { location: "San Francisco" },
  consumer: {
    id: "consumer_xyz",
    team: { id: "team_abc" },
    rateLimit: { limit: 1000, window: 60 }
  }
}
```

---

#### Step 3: Execute Origin Tool Call

**A. Pre-execution Checks**:

```typescript
// Rate limiting
const rateLimitKey = `ratelimit:${consumer.id}:${deployment.id}`
const currentCount = await env.KV.get(rateLimitKey)

if (currentCount && parseInt(currentCount) >= consumer.rateLimit.limit) {
  throw new Error('Rate limit exceeded')
}

// Cache check
if (tool.cacheEnabled) {
  const cacheKey = `cache:${tool.name}:${JSON.stringify(args)}`
  const cached = await env.KV.get(cacheKey)

  if (cached) {
    return JSON.parse(cached)
  }
}

// Schema validation (strict mode)
const validationResult = await cfValidateJsonSchema(args, tool.inputSchema)

if (!validationResult.valid) {
  throw new Error(`Invalid arguments: ${validationResult.errors}`)
}
```

**B. Origin Request Construction**:

```typescript
// For OpenAPI adapter
if (deployment.originAdapter === 'openapi') {
  // Parse operation (e.g., "GET /weather")
  const [method, path] = tool.originOperation.split(' ')

  // Build URL with path params
  let url = deployment.originConfig.baseUrl + path
  url = url.replace(':location', args.location)

  // Add query params if GET
  if (method === 'GET') {
    const query = new URLSearchParams(args)
    url += '?' + query.toString()
  }

  // Build request
  const originRequest = {
    method,
    url,
    headers: {
      'Content-Type': 'application/json',
      ...(deployment.originConfig.auth && {
        'Authorization': `Bearer ${deployment.originConfig.auth.token}`
      })
    },
    ...(method !== 'GET' && { body: JSON.stringify(args) })
  }
}

// For MCP adapter
if (deployment.originAdapter === 'mcp') {
  const originRequest = {
    method: 'POST',
    url: deployment.originConfig.endpoint + '/mcp',
    headers: { 'Content-Type': 'application/json-rpc' },
    body: JSON.stringify({
      jsonrpc: '2.0',
      method: 'tools/call',
      params: {
        name: tool.name,
        arguments: args
      },
      id: crypto.randomUUID()
    })
  }
}
```

**C. Origin Execution**:

```typescript
// Execute with retry logic
let response
let attempts = 0
const maxAttempts = 3

while (attempts < maxAttempts) {
  try {
    response = await fetch(originRequest.url, {
      method: originRequest.method,
      headers: originRequest.headers,
      body: originRequest.body,
      signal: AbortSignal.timeout(30000) // 30s timeout
    })

    if (response.ok) break

    attempts++
    if (attempts < maxAttempts) {
      await new Promise(resolve => setTimeout(resolve, 1000 * attempts))
    }
  } catch (error) {
    attempts++
    if (attempts >= maxAttempts) throw error
  }
}

// Parse response
const originResult = await response.json()
```

**Output**:
```typescript
{
  data: {
    temperature: 72,
    conditions: "Sunny",
    humidity: 65,
    windSpeed: 10
  },
  executionTime: 245,
  cached: false
}
```

---

#### Step 4: Transform Response

**Processing**:
```typescript
// Apply response transformation (if configured)
let transformedData = originResult.data

if (tool.responseTransform) {
  transformedData = await applyTransformation(originResult.data, tool.responseTransform)
}

// Add metadata
const response = {
  data: transformedData,
  metadata: {
    executionTime: originResult.executionTime,
    cached: originResult.cached,
    deployment: deployment.identifier,
    tool: tool.name,
    timestamp: new Date().toISOString()
  }
}

// Validate response schema (if configured)
if (tool.outputSchema) {
  const valid = await cfValidateJsonSchema(response.data, tool.outputSchema)
  if (!valid.valid) {
    throw new Error('Invalid response from origin')
  }
}
```

---

#### Step 5: Post-Process & Return

**Processing**:
```typescript
// Track usage for billing
await trackUsage({
  consumerId: consumer.id,
  deploymentId: deployment.id,
  toolName: tool.name,
  timestamp: new Date(),
  executionTime: response.metadata.executionTime,
  cost: calculateCost(tool.pricing, args)
})

// Update cache
if (tool.cacheEnabled && !response.metadata.cached) {
  const cacheKey = `cache:${tool.name}:${JSON.stringify(args)}`
  await env.KV.put(cacheKey, JSON.stringify(response.data), {
    expirationTtl: tool.cacheTTL || 3600
  })
}

// Increment rate limit counter
await env.KV.put(
  `ratelimit:${consumer.id}:${deployment.id}`,
  (parseInt(currentCount || '0') + 1).toString(),
  { expirationTtl: consumer.rateLimit.window }
)

// Build response headers
const headers = {
  'Content-Type': 'application/json',
  'X-RateLimit-Limit': consumer.rateLimit.limit.toString(),
  'X-RateLimit-Remaining': (consumer.rateLimit.limit - parseInt(currentCount || '0') - 1).toString(),
  'X-RateLimit-Reset': new Date(Date.now() + consumer.rateLimit.window * 1000).toISOString(),
  'Cache-Control': tool.cacheEnabled ? `max-age=${tool.cacheTTL}` : 'no-cache',
  'X-Agentic-Trace-Id': crypto.randomUUID(),
  'X-Agentic-Deployment': deployment.identifier
}

// Return HTTP response
return new Response(JSON.stringify(response.data), {
  status: 200,
  headers
})
```

**Final Response**:
```http
HTTP/1.1 200 OK
Content-Type: application/json
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 2025-11-15T10:30:00Z
Cache-Control: max-age=3600
X-Agentic-Trace-Id: 550e8400-e29b-41d4-a716-446655440000
X-Agentic-Deployment: abc123

{
  "temperature": 72,
  "conditions": "Sunny",
  "humidity": 65,
  "windSpeed": 10
}
```

---

### MCP Mode Differences

When the gateway operates in MCP mode (URL path ends with `/mcp`), the flow differs:

```
Client
  │
  │  POST /abc123/mcp
  │  Content-Type: application/json-rpc
  │  Body: { jsonrpc: "2.0", method: "tools/call", params: {...} }
  │
  ▼
Gateway
  │
  │  1. Parse JSON-RPC request
  │  2. Extract tool name from params.name
  │  3. Use Durable Object for persistent MCP connection
  │  4. Forward to MCP server via stdio or SSE transport
  │  5. Return JSON-RPC response
  │
  ▼
Client receives JSON-RPC formatted response
```

**Key Differences**:
- Uses JSON-RPC 2.0 protocol
- Maintains persistent connection via Durable Objects
- Supports MCP-specific features (progress notifications, cancellation)

---

### Key Features

1. **Multi-Protocol Support**: Handles both HTTP tool calls and MCP protocol
2. **Authentication**: Optional consumer authentication with token validation
3. **Rate Limiting**: Per-consumer, per-deployment limits with sliding windows
4. **Caching**: Intelligent caching with configurable TTL
5. **Schema Validation**: Strict validation of inputs and outputs
6. **Usage Tracking**: Detailed analytics for billing and monitoring
7. **Error Handling**: Automatic retries and graceful degradation
8. **Observability**: Trace IDs and detailed logging

---

### Error Handling

The gateway handles various error scenarios:

```typescript
// 1. Deployment not found
{
  status: 404,
  error: "Deployment not found"
}

// 2. Tool not found
{
  status: 404,
  error: "Tool 'unknownTool' not found in deployment"
}

// 3. Authentication failure
{
  status: 401,
  error: "Invalid or missing authentication token"
}

// 4. Rate limit exceeded
{
  status: 429,
  error: "Rate limit exceeded",
  retryAfter: 60
}

// 5. Invalid arguments
{
  status: 400,
  error: "Invalid arguments",
  details: ["location is required", "location must be a string"]
}

// 6. Origin server error
{
  status: 502,
  error: "Origin server error",
  originStatus: 500
}
```

---

## 5. MCP Integration Pattern

### Overview

The MCP (Model Context Protocol) Integration Pattern describes how the application discovers and uses tools from MCP servers. MCP is a protocol for exposing tools and resources to AI agents.

### Key Components

- **MCP Client**: Connects to MCP servers via stdio or SSE transport
- **Tool Discovery**: Lists all available tools from MCP server
- **Tool Wrapping**: Converts MCP tools to `AIFunction` format
- **Execution**: Forwards tool calls to MCP server via JSON-RPC

### Flow

```
Developer Code
    │
    │  const tools = await createMCPTools({ transport: 'stdio', command: 'npx' })
    │
    ▼
MCP Client Initialization
    │
    │  1. Spawn MCP server process (stdio) or connect to endpoint (SSE)
    │  2. Send initialize request
    │  3. Receive server capabilities
    │
    ▼
Tool Discovery
    │
    │  Send: { jsonrpc: "2.0", method: "tools/list" }
    │  Receive: { result: { tools: [...] } }
    │
    ▼
Tool Wrapping
    │
    │  For each MCP tool:
    │    - Convert JSON Schema to Zod (if needed)
    │    - Create AIFunction wrapper
    │    - Set execute() to call MCP server's tools/call
    │
    ▼
Tool Usage (when AI calls tool)
    │
    │  Send: {
    │    jsonrpc: "2.0",
    │    method: "tools/call",
    │    params: { name: "toolName", arguments: {...} }
    │  }
    │  Receive: { result: { content: [...] } }
    │
    ▼
Return result to AI
```

### Example

```typescript
import { createMCPTools } from '@agentic/mcp'
import { generateText } from 'ai'

// Connect to filesystem MCP server
const tools = await createMCPTools({
  transport: 'stdio',
  command: 'npx',
  args: ['-y', '@modelcontextprotocol/server-filesystem', '.']
})

// Use with any AI framework
const result = await generateText({
  model: anthropic('claude-3-5-sonnet-20241022'),
  prompt: 'What files are in the current directory?',
  tools: tools.toAISDKTools()
})
```

---

## 6. Tool Provider Pattern (AIFunctionsProvider)

### Overview

The Tool Provider Pattern uses decorators and metadata reflection to automatically discover and expose methods as AI tools. This provides a class-based approach to defining tools.

### Flow

```
Class Definition
    │
    │  class MyService extends AIFunctionsProvider {
    │    @aiFunction({ description: "..." })
    │    async search(query: string) { ... }
    │  }
    │
    ▼
Metadata Collection (at runtime)
    │
    │  Symbol.metadata contains:
    │    - Function name: "search"
    │    - Description: "..."
    │    - Input schema: inferred from parameters
    │
    ▼
AIFunctionSet Creation
    │
    │  const service = new MyService()
    │  const tools = service.asFunctions()
    │    - Discovers all @aiFunction decorated methods
    │    - Creates AIFunction for each
    │    - Returns AIFunctionSet
    │
    ▼
Use with AI Frameworks
    │
    │  tools.toAISDKTools()
    │  tools.toOpenAITools()
    │  etc.
```

### Example

```typescript
import { AIFunctionsProvider, aiFunction } from '@agentic/core'

class SearchService extends AIFunctionsProvider {
  @aiFunction({
    name: 'search',
    description: 'Search the web'
  })
  async search({ query }: { query: string }) {
    const response = await fetch(`https://api.search.com?q=${query}`)
    return await response.json()
  }
}

const service = new SearchService()
const tools = service.asFunctions()

// Use with AI SDK
const result = await generateText({
  tools: tools.toAISDKTools(),
  // ...
})
```

---

## 7. Agentic Tool Client Pattern (Remote Tool Loading)

### Overview

The Agentic Tool Client pattern allows loading tools from the Agentic platform by identifier, making it easy to use pre-configured tools without manual setup.

### Flow

```
Developer Code
    │
    │  const tools = await AgenticToolClient.fromIdentifier('@agentic/weather')
    │
    ▼
Parse Identifier
    │
    │  Project: "agentic"
    │  Deployment: "weather" (latest)
    │  Or version: "weather@v1.0.0"
    │
    ▼
Fetch Project Metadata
    │
    │  GET https://api.agentic.so/v1/projects/agentic
    │  Response: { id, name, deployments: [...] }
    │
    ▼
Fetch Deployment Metadata
    │
    │  GET https://api.agentic.so/v1/deployments/{deploymentId}
    │  Response: {
    │    identifier: "abc123",
    │    config: { tools: [...] }
    │  }
    │
    ▼
Create AIFunctions
    │
    │  For each tool in deployment.config.tools:
    │    - Name: tool.name
    │    - Description: tool.description
    │    - Schema: tool.inputSchema
    │    - Execute: POST to gateway URL
    │
    ▼
Return AIFunctionSet
    │
    │  tools.toAISDKTools()
    │  tools.toOpenAITools()
    │  etc.
```

### Example

```typescript
import { AgenticToolClient } from '@agentic/tool-client'
import { generateText } from 'ai'

// Load tools from Agentic platform
const tools = await AgenticToolClient.fromIdentifier('@agentic/weather', {
  apiKey: 'sk_consumer_...' // Optional for private tools
})

// Tools execute via gateway
const result = await generateText({
  model: anthropic('claude-3-5-sonnet-20241022'),
  prompt: 'What is the weather in London?',
  tools: tools.toAISDKTools()
})
```

**Tool Execution**: When the AI calls a tool, the execute function makes an HTTP POST to:
```
https://gateway.agentic.so/{deploymentId}/{toolName}
```

---

## 8. Origin Adapter Patterns

### 8.1 OpenAPI Origin Adapter

**Purpose**: Expose OpenAPI/REST APIs as AI tools

**Flow**:
```
Tool Call → Parse operation (e.g., "GET /weather") → Build HTTP request
  → Add path/query/body params → Add auth headers → Fetch origin API
  → Parse JSON response → Return to AI
```

**Configuration**:
```typescript
{
  originAdapter: 'openapi',
  originConfig: {
    baseUrl: 'https://api.example.com',
    spec: 'https://api.example.com/openapi.json', // Or inline spec
    auth: {
      type: 'bearer',
      token: process.env.API_KEY
    }
  },
  tools: [{
    name: 'getWeather',
    originOperation: 'GET /weather/{location}',
    inputSchema: { type: 'object', properties: { location: { type: 'string' } } }
  }]
}
```

---

### 8.2 MCP Origin Adapter

**Purpose**: Expose MCP servers as AI tools via gateway

**Flow**:
```
Tool Call → Create JSON-RPC request → Use Durable Object for persistent connection
  → Forward to MCP server → Parse JSON-RPC response → Return to AI
```

**Configuration**:
```typescript
{
  originAdapter: 'mcp',
  originConfig: {
    command: 'npx',
    args: ['-y', '@modelcontextprotocol/server-filesystem', '/workspace'],
    transport: 'stdio'
  },
  tools: [
    // Auto-discovered from MCP server
  ]
}
```

**Durable Objects**: MCP adapter uses Cloudflare Durable Objects to maintain persistent connections to MCP servers, avoiding reconnection overhead.

---

## 9. Schema Transformation & Validation

### Overview

Schema transformation ensures compatibility between different schema formats (Zod, JSON Schema) across frameworks.

### Key Functions

```typescript
// Detect schema type
function isZodSchema(schema: any): boolean

// Convert between formats
function asZodOrJsonSchema(schema: any): ZodSchema | JSONSchema
function asAgenticSchema(schema: any): AgenticSchema
function createJsonSchema(schema: any): JSONSchema

// Validate
function cfValidateJsonSchema(data: any, schema: JSONSchema): ValidationResult
```

### Transformation Matrix

```
Input Schema         → AI SDK    → OpenAI   → LangChain → GenKit    → Mastra    → LlamaIndex
─────────────────────────────────────────────────────────────────────────────────────────────
Zod                 → Zod       → JSON     → Zod       → Zod       → Zod       → JSON
JSON Schema         → Zod       → JSON     → Zod       → JSON      → Zod       → JSON
```

**Note**: Some frameworks require specific conversions:
- LangChain: MUST be Zod, MUST return string from tools
- LlamaIndex: MUST stringify tool results
- Mastra: ALWAYS converts to Zod

---

## 10. Complete End-to-End Example

### Scenario: Weather Query with Multiple Tool Calls

This example shows a complete flow where the AI makes multiple tool calls to answer a complex query.

```
User Query: "What's the weather in San Francisco and should I bring an umbrella?"
```

### Pipeline Flow

```
┌────────────────────────────────────────────────────────────────────────┐
│                    END-TO-END MULTI-TOOL PIPELINE                      │
└────────────────────────────────────────────────────────────────────────┘

Step 1: User Input
  ↓
  "What's the weather in San Francisco and should I bring an umbrella?"

Step 2: Load Tools
  ↓
  const tools = await AgenticToolClient.fromIdentifier('@agentic/weather')
  // Tools: [getWeather, getWeatherForecast, getWeatherAlerts]

Step 3: First AI Call
  ↓
  Messages: [
    { role: 'system', content: 'You are a helpful assistant...' },
    { role: 'user', content: 'What\'s the weather...' }
  ]
  ↓
  AI decides: Call getWeather({ location: "San Francisco" })

Step 4: Execute Tool #1 (getWeather)
  ↓
  POST https://gateway.agentic.so/abc123/getWeather
  Body: { "location": "San Francisco" }
  ↓
  Gateway → Origin API → Response: {
    temp: 68,
    conditions: "Partly Cloudy",
    humidity: 72
  }

Step 5: Second AI Call (with tool result)
  ↓
  Messages: [
    { role: 'system', content: '...' },
    { role: 'user', content: '...' },
    { role: 'assistant', tool_calls: [...] },
    { role: 'tool', content: '{"temp":68,...}' }
  ]
  ↓
  AI decides: Call getWeatherForecast({ location: "San Francisco", hours: 6 })

Step 6: Execute Tool #2 (getWeatherForecast)
  ↓
  POST https://gateway.agentic.so/abc123/getWeatherForecast
  Body: { "location": "San Francisco", "hours": 6 }
  ↓
  Gateway → Origin API → Response: {
    forecast: [
      { time: "2pm", temp: 70, conditions: "Cloudy", precipChance: 20 },
      { time: "3pm", temp: 69, conditions: "Light Rain", precipChance: 60 },
      ...
    ]
  }

Step 7: Third AI Call (with both tool results)
  ↓
  Messages: [
    { role: 'system', content: '...' },
    { role: 'user', content: '...' },
    { role: 'assistant', tool_calls: [getWeather] },
    { role: 'tool', content: '{"temp":68,...}' },
    { role: 'assistant', tool_calls: [getWeatherForecast] },
    { role: 'tool', content: '{"forecast":[...]}' }
  ]
  ↓
  AI generates final response (no more tools needed)

Step 8: Final Response
  ↓
  "The current weather in San Francisco is 68°F and partly cloudy.
   Looking at the forecast, there's a 60% chance of light rain around 3pm,
   so yes, I'd recommend bringing an umbrella."
```

### Message History (Complete)

```typescript
[
  {
    role: 'system',
    content: 'You are a helpful assistant. Be as concise as possible.'
  },
  {
    role: 'user',
    content: "What's the weather in San Francisco and should I bring an umbrella?"
  },
  {
    role: 'assistant',
    tool_calls: [{
      id: 'call_1',
      function: { name: 'getWeather', arguments: '{"location":"San Francisco"}' }
    }]
  },
  {
    role: 'tool',
    tool_call_id: 'call_1',
    content: '{"temp":68,"conditions":"Partly Cloudy","humidity":72}'
  },
  {
    role: 'assistant',
    tool_calls: [{
      id: 'call_2',
      function: { name: 'getWeatherForecast', arguments: '{"location":"San Francisco","hours":6}' }
    }]
  },
  {
    role: 'tool',
    tool_call_id: 'call_2',
    content: '{"forecast":[{"time":"2pm","temp":70,"conditions":"Cloudy","precipChance":20},{"time":"3pm","temp":69,"conditions":"Light Rain","precipChance":60}]}'
  },
  {
    role: 'assistant',
    content: "The current weather in San Francisco is 68°F and partly cloudy. Looking at the forecast, there's a 60% chance of light rain around 3pm, so yes, I'd recommend bringing an umbrella."
  }
]
```

---

## Summary

This document covered 10 distinct pipeline patterns in the Agentic application:

1. **Basic Tool Calling** - Framework-managed automatic tool execution
2. **Iterative Tool Calling** - Manual message loop with full control
3. **Framework-Agnostic Wrapper** - Universal tool abstraction across frameworks
4. **Gateway Flow** - Request routing, auth, rate limiting, caching
5. **MCP Integration** - Connecting to and using MCP servers
6. **Tool Provider** - Decorator-based tool definition
7. **Remote Tool Loading** - Loading tools from Agentic platform
8. **Origin Adapters** - OpenAPI and MCP origin patterns
9. **Schema Transformation** - Converting between Zod and JSON Schema
10. **End-to-End Example** - Complete multi-tool workflow

### Key Architectural Principles

1. **Separation of Concerns**: Tool definition, execution, and framework integration are separated
2. **Framework Agnostic**: Same tools work across 6+ AI frameworks
3. **Type Safety**: Full TypeScript support with Zod schemas
4. **Scalability**: Gateway handles auth, rate limiting, caching at scale
5. **Flexibility**: Supports both automatic and manual control patterns
6. **Observability**: Comprehensive logging and tracing throughout

---

