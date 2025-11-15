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

## 2. User Query Examples

These are example user prompts used to demonstrate tool functionality and agent capabilities across different SDK implementations.

### 2.1 Weather Information Query

**Purpose**: Standard example query demonstrating weather tool usage across all SDK implementations.

**Usage**: Primary testing and demonstration prompt for tool calling capabilities. Shows how agents can invoke external APIs to retrieve real-time data.

**Tool Invoked**: Weather API tool (retrieves current weather for specified location)

**Locations**:
- `/examples/ts-sdks/ai-sdk/bin/weather.ts:17`
- `/examples/ts-sdks/ai-sdk/bin/weather-experimental-active-tools.ts:21`
- `/examples/ts-sdks/openai/bin/weather.ts:15`
- `/examples/ts-sdks/openai/bin/weather-responses.ts:16`
- `/examples/ts-sdks/langchain/bin/weather.ts:31`
- `/examples/ts-sdks/llamaindex/bin/weather.ts:19`
- `/examples/ts-sdks/genkit/bin/weather.ts:19`
- `/legacy/examples/xsai/bin/weather.ts:23`
- `/legacy/examples/dexter/bin/weather.ts:19`

**Prompt**:
```
What is the weather in San Francisco?
```

---

### 2.2 News Search Query

**Purpose**: Generic search tool example for documentation and testing.

**Usage**: Default example in developer configuration showing how search tools can be used to retrieve current information.

**Tool Invoked**: Generic search tool

**Location**: `/apps/web/src/lib/developer-config.ts:144`

**Prompt**:
```
What is the latest news about AI?
```

---

### 2.3 Filesystem Browsing Query

**Purpose**: Demonstrates MCP (Model Context Protocol) filesystem tool usage.

**Usage**: Example showing how agents can interact with local filesystem through MCP servers to list directory contents.

**Tool Invoked**: MCP filesystem tool (list_directory)

**Location**: `/examples/ts-sdks/ai-sdk/bin/mcp-filesystem.ts:32`

**Prompt**:
```
What files are in the current directory?
```

---

### 2.4 Code Visualization Query

**Purpose**: Demonstrates E2B code interpreter capabilities for data visualization and statistical analysis.

**Usage**: Shows how agents can generate and execute code to create visualizations and perform calculations.

**Tool Invoked**: E2B code interpreter (executes Python/JavaScript code in sandboxed environment)

**Expected Output**: Data visualization chart and median value calculation

**Location**: `/legacy/examples/dexter/bin/code-interpreter.ts:16-17`

**Prompt**:
```
Visualize a distribution of height of men based on the latest data you know. Also print the median value.
```

---

## 3. Tool Configuration Examples

These are example prompts embedded in tool configurations (`agentic.config.ts` files) that demonstrate specific tool usage patterns. These prompts serve as featured examples in documentation.

### 3.1 Context7 Documentation Query

**Purpose**: Demonstrates using Context7 MCP server for accessing up-to-date library documentation and generating code examples.

**Usage**: Featured example showing how agents can retrieve current documentation for libraries and frameworks to generate accurate, up-to-date code.

**Tool**: Context7 (provides current documentation for specified libraries)

**Tool Arguments**: `{ libraryName: 'Next.js' }`

**Featured**: Yes (appears in tool documentation)

**Location**: `/examples/mcp-servers/context7/agentic.config.ts:26-27`

**Prompt**:
```
Create a Next.js middleware that checks for a valid JWT in cookies and redirects unauthenticated users to /login. use context7
```

**Notes**: This example specifically requests Context7 usage to ensure the middleware code follows current Next.js best practices and API patterns.

---

### 3.2 GitHub User Information Query

**Purpose**: Simple GitHub API example demonstrating user profile retrieval.

**Usage**: Featured example showing basic GitHub tool usage for accessing user account information.

**Tool**: GitHub MCP server (provides access to GitHub API)

**Tool Arguments**: `{ reason: 'github hack night!' }`

**Featured**: Yes (appears in tool documentation)

**Location**: `/examples/mcp-servers/github/agentic.config.ts:32`

**Prompt**:
```
Get my github user information
```

**Notes**: The `reason` argument is used to provide context for why the GitHub API is being accessed.

---

## 4. Infrastructure & Schema

This section documents the underlying infrastructure for prompt handling, including type definitions, message schemas, and framework integrations.

### 4.1 Tool Configuration Schema

**Purpose**: Defines the TypeScript schema for how tool examples can include custom system and user prompts.

**Location**: `/packages/types/src/tools.ts:117-131`

**Schema Fields**:
```typescript
{
  prompt: string           // Required: user input prompt for agents
  systemPrompt?: string    // Optional: system instruction
                          // Defaults to: "You are a helpful assistant. Be as concise as possible."
}
```

**Usage**: This schema is used throughout the application to validate and type-check tool configuration objects. Ensures consistency in how prompts are defined across all tools.

**Default Behavior**: When `systemPrompt` is not provided, the default system prompt is automatically applied.

---

### 4.2 Core Message Types

**Purpose**: Defines the message role types and helper functions for creating properly formatted prompts.

**Location**: `/stdlib/core/src/message.ts`

**Supported Message Roles**:

```typescript
type MessageRole =
  | 'system'      // System instructions (e.g., the system prompt)
  | 'developer'   // Claude developer-specific instructions
  | 'user'        // User input/queries
  | 'assistant'   // Model responses
  | 'function'    // Function call results (legacy)
  | 'tool'        // Tool call results
```

**Helper Functions**:

The following helper functions create properly formatted message objects:

```typescript
// Create system message
Msg.system(content: string, opts?: MessageOptions): Message

// Create user message
Msg.user(content: string, opts?: MessageOptions): Message

// Create assistant message
Msg.assistant(content: string, opts?: MessageOptions): Message

// Create Claude developer message
Msg.developer(content: string, opts?: MessageOptions): Message
```

**Usage**: These helpers ensure consistent message formatting across all AI framework integrations. Each framework adapter translates these universal message objects into framework-specific formats.

---

### 4.3 AI Framework Integration Points

**Purpose**: Documents how prompts are handled across different AI frameworks supported by Agentic.

The application provides framework-agnostic prompt handling that adapts to each framework's specific requirements.

#### 4.3.1 Vercel AI SDK

**Location**: `/stdlib/ai-sdk/src/ai-sdk.ts`

**Prompt Parameters**:
- `system`: System prompt (string)
- `prompt`: User prompt (string)

**Example**:
```typescript
await generateText({
  system: "You are a helpful assistant. Be as concise as possible.",
  prompt: "What is the weather in San Francisco?",
  // ...other parameters
})
```

---

#### 4.3.2 OpenAI SDK

**Location**: `/examples/ts-sdks/openai/bin/weather.ts`

**Prompt Format**: Messages array with role-based objects

**Example**:
```typescript
await client.chat.completions.create({
  messages: [
    { role: 'system', content: 'You are a helpful assistant. Be as concise as possible.' },
    { role: 'user', content: 'What is the weather in San Francisco?' }
  ],
  // ...other parameters
})
```

---

#### 4.3.3 LangChain

**Location**: `/stdlib/langchain/src/langchain.ts`

**Prompt Format**: `ChatPromptTemplate.fromMessages()` with tuple arrays

**Example**:
```typescript
const prompt = ChatPromptTemplate.fromMessages([
  ['system', 'You are a helpful assistant. Be as concise as possible.'],
  ['user', '{input}']
])
```

---

#### 4.3.4 LlamaIndex

**Location**: `/stdlib/llamaindex/src/llamaindex.ts`

**Prompt Parameter**: `systemPrompt` (string)

**Example**:
```typescript
const agent = new ReActAgent({
  systemPrompt: "You are a helpful assistant. Be as concise as possible.",
  // ...other parameters
})
```

---

#### 4.3.5 Mastra

**Location**: `/stdlib/mastra/src/mastra.ts`

**Prompt Parameter**: `instructions` (string)

**Example**:
```typescript
const agent = new Agent({
  instructions: "You are a helpful assistant. Be as concise as possible.",
  // ...other parameters
})
```

---

#### 4.3.6 Firebase GenKit

**Location**: `/stdlib/genkit/src/genkit.ts`

**Prompt Parameter**: `system` (string)

**Example**:
```typescript
await generate({
  system: "You are a helpful assistant. Be as concise as possible.",
  prompt: "What is the weather in San Francisco?",
  // ...other parameters
})
```

---

## 5. Key Findings & Best Practices

### 5.1 Consistency

- **Unified Default Prompt**: All examples share the same base system prompt ("You are a helpful assistant. Be as concise as possible.") for consistency across implementations.
- **Temperature Setting**: All examples use `temperature: 0` for reproducibility and deterministic outputs.

### 5.2 Customization

- **Optional Overrides**: Tools can override the default system prompt via `agentic.config.ts` files.
- **Contextual Extensions**: Specialized use cases (like news analysis) extend the base prompt with additional requirements (markdown formatting, source citations).

### 5.3 Framework Agnostic Design

- **Universal Abstraction**: The application provides framework-agnostic message objects that are translated to each framework's specific format.
- **No Vendor Lock-in**: Prompts are defined once and work across 6+ different AI frameworks without modification.

### 5.4 Scalability

- **Centralized Configuration**: Prompts are centralized in config files and developer-facing utilities, making them easy to discover and modify.
- **Type Safety**: TypeScript schemas ensure prompts are properly validated at compile time.
- **Documentation Integration**: Featured examples are automatically pulled from config files into documentation.

---

## 6. Summary

This application contains:

- **2 System Prompts**: Default and specialized (news analysis)
- **4 User Query Examples**: Weather, news search, filesystem, code visualization
- **2 Tool Configuration Examples**: Context7 and GitHub
- **6 Framework Integrations**: Each with framework-specific prompt handling
- **Comprehensive Type System**: Ensuring type-safe prompt definitions

All prompts are well-documented, easily discoverable, and designed for maintainability across multiple AI frameworks.

