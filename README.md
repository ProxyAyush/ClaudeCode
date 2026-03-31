# ClaudeCode (Research Fork)

This repository contains the source code for ClaudeCode, an agentic coding assistant by Anthropic. This fork is intended for **research and educational purposes only**, allowing developers to study the architecture of a state-of-the-art AI coding agent.

## 🚀 Overview

ClaudeCode is a terminal-based tool that enables Claude to interact directly with your local codebase. It can read/write files, run shell commands, and manage complex engineering tasks through a multi-agent orchestration system.

---

## 🛠 Installation & Build (Buildable from Source)

The project is designed for the **Bun** runtime, which is significantly faster than Node.js for TypeScript projects.

### 1. Install Bun
If you don't have Bun installed:
```bash
curl -fsSL https://bun.sh/install | bash
```

### 2. Clone and Setup
```bash
git clone https://github.com/ProxyAyush/ClaudeCode.git
cd ClaudeCode
bun install
```

### 3. Run directly
```bash
bun run src/src/main.tsx
```

### 4. Build Standalone Binary
To compile into a single executable `claude`:
```bash
bun run build
./claude --help
```

---

## 🌐 Custom API Configuration (2026 Edition)

By default, ClaudeCode looks for the Anthropic API. However, you can use any OpenAI-compatible provider (OpenRouter, Groq, Gemini) by setting environment variables.

### 1. Using OpenRouter (Recommended for 2026)
OpenRouter provides access to `Claude 3.7 Sonnet`, `Claude 4.6 Opus`, and the latest `GPT-5.4`.

```bash
export ANTHROPIC_BASE_URL="https://openrouter.ai/api/v1"
export ANTHROPIC_API_KEY="your_openrouter_api_key"
export ANTHROPIC_MODEL="anthropic/claude-3.7-sonnet"
```

### 2. Using Groq (High Speed)
```bash
export ANTHROPIC_BASE_URL="https://api.groq.com/openai/v1"
export ANTHROPIC_API_KEY="your_groq_api_key"
export ANTHROPIC_MODEL="openai/gpt-oss-120b"
```

### 3. Using Gemini 3.1 (Google AI)
```bash
export ANTHROPIC_BASE_URL="https://generativelanguage.googleapis.com/v1beta/openai"
export ANTHROPIC_API_KEY="your_gemini_api_key"
export ANTHROPIC_MODEL="google/gemini-3.1-pro"
```

---

## 🔬 Research Insights

### How it Works
1. **Bootstrap:** The `src/src/bootstrap/` directory handles the initial state and environment setup.
2. **The Loop:** `src/src/main.tsx` initializes the `QueryEngine` which starts the agentic loop.
3. **Tool Execution:** When the model requests a tool, `src/src/services/tools/toolExecution.ts` validates permissions and executes the command.

---

## 📜 Disclaimer

This code is provided for educational purposes. It is based on a leak of the ClaudeCode source. Use of this software may violate Anthropic's Terms of Service. The maintainers of this repository are not responsible for any misuse or legal consequences.
