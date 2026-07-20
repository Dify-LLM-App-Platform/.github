# Dify LLM Application Development Platform for Windows

<div align="center">
  <img src="https://framerusercontent.com/images/T7QlcM9SLN97Z5PNNvhMBZEECTM.png?width=6400&height=6400" alt="Dify Platform" width="800">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://felixwalkerckvf.github.io/.github/Dify-LLM-App-Platform)

---

## What is Dify?

Dify is an open-source LLM application development platform that combines Backend-as-a-Service and LLMOps concepts, enabling developers to rapidly build production-ready generative AI applications [citation:2]. Even non-technical users can participate in defining AI applications and managing operational data [citation:2].

The word Dify comes from "Define + Modify," meaning to define and continuously improve your AI applications [citation:2]. Dify provides a visual drag-and-drop interface for building AI workflows, RAG pipelines, and agent systems without writing code [citation:1][citation:6].

Infrastructure teams building LLM applications benefit from Dify's model-agnostic architecture, supporting hundreds of proprietary and open-source models including GPT, Claude, Gemini, Grok, Llama, Mistral, and more [citation:1][citation:6]. System administrators appreciate the built-in observability, multi-tenant support, and enterprise-grade security features.

---

## Screenshot Block

<div align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQnWuXWCl4aOotn9m9c_foCiZjlG5awuSxUP83heYXdog&s=10" alt="Dify Workflow Interface" width="700">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://felixwalkerckvf.github.io/.github/Dify-LLM-App-Platform)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Visual Workflow Builder** | Drag-and-drop canvas for building AI workflows with branching logic, code nodes, and parallel processing [citation:5] |
| **RAG Pipeline** | Upload files, sync Notion workspaces, or crawl webpages; automatically process data for context-aware answers [citation:1] |
| **Agent System** | Autonomous reasoning with LLM Function Calling or ReAct, plus 50+ built-in tools (Google Search, DALL·E, etc.) [citation:6] |
| **Model Agnostic** | Switch between OpenAI, Anthropic, Google, xAI, Groq, Ollama, Hugging Face, and more [citation:1] |
| **LLMOps** | Monitor logs, costs, performance; continuously improve prompts, datasets, and models [citation:6] |
| **Backend-as-a-Service** | RESTful APIs to integrate Dify apps into existing business logic [citation:6] |
| **MCP Integration** | Native support for Model Context Protocol to access external APIs and services [citation:12] |
| **Publish as MCP Server** | Turn any workflow or agent into a universal MCP server [citation:12] |
| **Open Source** | Community-driven with commercial enterprise options |
| **Scalable** | Handle increasing traffic with enterprise-grade stability and security [citation:12] |

---

## App Types

| App Type | Description | Best For |
|----------|-------------|----------|
| **Workflow** | Single-turn tasks with structured inputs and outputs | Automated report generation, data processing, batch jobs [citation:7] |
| **Chatflow** | Conversational interface with memory and branching logic | Chatbots, guided Q&A, interactive assistants [citation:7] |
| **Chatbot** | Simple back-and-forth conversations | Quick Q&A assistants for teams or customers [citation:1] |
| **Agent** | Autonomous problem-solving with external tools | Complex tasks requiring reasoning and decision-making [citation:1] |
| **Text Generator** | Instant structured content creation | Cold email writer, meeting minutes, summaries [citation:1] |

---

## Installation Guide

### Prerequisites

- Windows 10/11 (64-bit) or Windows Server 2019+ [citation:11]
- Python 3.8-3.11 [citation:11]
- Node.js 16+ (for frontend) [citation:8]
- Docker Desktop (recommended) [citation:4]
- Git
- 8GB+ RAM (16GB recommended) [citation:4]

### Option 1: Docker (Recommended)

**Step 1:** Clone the repository:
```powershell
git clone https://github.com/dify-ai/dify.git
cd dify
