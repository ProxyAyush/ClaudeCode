# ClaudeCode (Research Fork)

This repository contains the source code for ClaudeCode, an agentic coding assistant by Anthropic. This fork is intended for **research and educational purposes only**, allowing developers to study the architecture of a state-of-the-art AI coding agent.

## 🚀 Overview

ClaudeCode is a terminal-based tool that enables Claude to interact directly with your local codebase. It can read/write files, run shell commands, and manage complex engineering tasks through a multi-agent orchestration system.

### Key Components
- **Orchestrator:** Manages the task lifecycle and delegates to specialized sub-agents.
- **Tools:** A rich set of capabilities including `BashTool`, `FileEditTool`, `LSPServerManager`, and more.
- **MCP (Model Context Protocol):** Native support for extending capabilities via MCP servers.
- **Terminal UI:** Built with `Ink` (React for CLI) for a rich, interactive experience.

---

## 🛠 Installation

> **Note:** This repository contains the leaked `src` directory. To make it functional, you will need to set up a Node.js environment and install dependencies manually.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ProxyAyush/ClaudeCode.git
   cd ClaudeCode
   ```

2. **Initialize a Node project:**
   The original `package.json` is missing. You can initialize a new one and install the core dependencies:
   ```bash
   npm init -y
   npm install @anthropic-ai/sdk ink react ws biome zod
   ```

3. **Build the project:**
   Since the project uses TypeScript and JSX (`.tsx`), you will need to compile it.
   ```bash
   # Install dev dependencies
   npm install --save-dev typescript @types/react @types/node @types/ws
   
   # Compile
   npx tsc
   ```

---

## 🌐 Custom API Configuration (2026 Edition)

By default, ClaudeCode looks for the Anthropic API. However, you can use any OpenAI-compatible provider (OpenRouter, Groq, Gemini) by setting environment variables.

### 1. Using OpenRouter (Recommended for 2026)
OpenRouter provides access to `Claude 3.7 Sonnet`, `Claude 4.6 Opus`, and the latest `GPT-5.4`.

```bash
export ANTHROPIC_BASE_URL="https://openrouter.ai/api/v1"
export ANTHROPIC_API_KEY="your_openrouter_api_key"
export ANTHROPIC_MODEL="anthropic/claude-3.7-sonnet" # Or anthropic/claude-3.7-sonnet:thinking
```

### 2. Using Groq (High Speed)
In 2026, Groq (now Nvidia Groq LPX) is the leader in token throughput.

```bash
export ANTHROPIC_BASE_URL="https://api.groq.com/openai/v1"
export ANTHROPIC_API_KEY="your_groq_api_key"
export ANTHROPIC_MODEL="openai/gpt-oss-120b" # Groq's 2026 flagship
```

### 3. Using Gemini 3.1 (Google AI)
Google's Gemini 3.1 Pro offers 1M+ context window, ideal for large codebases.

```bash
export ANTHROPIC_BASE_URL="https://generativelanguage.googleapis.com/v1beta/openai"
export ANTHROPIC_API_KEY="your_gemini_api_key"
export ANTHROPIC_MODEL="google/gemini-3.1-pro"
```

---

## 🔬 Research Insights

### How it Works
1. **Bootstrap:** The `src/bootstrap/` directory handles the initial state and environment setup.
2. **The Loop:** `src/main.tsx` initializes the `QueryEngine` which starts the agentic loop.
3. **Tool Execution:** When the model requests a tool, `src/services/tools/toolExecution.ts` validates permissions and executes the command.
4. **Safety:** Extensive permission handling in `src/components/permissions/` ensures the agent doesn't perform destructive actions without approval.

### Identified Dependencies
Based on the source code, these packages are essential:
- `@anthropic-ai/sdk`: For LLM communication.
- `ink`: For the Terminal UI.
- `ws`: For proxy and relay functionality.
- `google-auth-library`: For Vertex AI integration.
- `biome`: Used for linting and formatting.

---

## 📜 Disclaimer

This code is provided for educational purposes. It is based on a leak of the ClaudeCode source. Use of this software may violate Anthropic's Terms of Service. The maintainers of this repository are not responsible for any misuse or legal consequences.

**March 2026 Update:** This README reflects the latest API standards for the 2026 AI landscape.
