# 📚 DevDocs AI — AI-Powered Developer Documentation Assistant Using Context7 MCP

<p align="center">
  <img src="https://img.shields.io/badge/Project-Day%2004-6366F1?style=for-the-badge" alt="Day 04">
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Protocol-MCP-8B5CF6?style=for-the-badge" alt="MCP">
  <img src="https://img.shields.io/badge/Docs-Context7-0EA5E9?style=for-the-badge" alt="Context7">
  <img src="https://img.shields.io/badge/LLM-DeepSeek-4D6BFE?style=for-the-badge" alt="DeepSeek">
  <img src="https://img.shields.io/badge/Status-Implemented-22C55E?style=for-the-badge" alt="Status">
</p>

<p align="center">
  <b>Ask. Retrieve. Understand. Build.</b>
</p>

---

## 📌 Project Introduction

**DevDocs AI** is an intelligent developer documentation assistant built with **n8n**, **DeepSeek**, and the **Model Context Protocol (MCP)**.

It connects an AI Agent to the **Context7 MCP server**, so developers can retrieve relevant technical documentation through natural-language conversation. Instead of navigating multiple documentation websites, developers ask a technical question and receive a documentation-based explanation in a chat interface.

The workflow combines five components:

- 💬 **MCP Chat** as the conversational interface
- 🧠 An **AI Agent** for orchestration and tool use
- ✨ **DeepSeek** as the language model
- 🗂️ **Simple Memory** for conversational context
- 🔌 An **MCP Client** connected to the Context7 server

### 🔎 Quick Facts

| | |
|---|---|
| 📦 **Project** | DevDocs AI |
| ⚙️ **Platform** | n8n |
| 💬 **Language Model** | DeepSeek |
| 🔌 **Protocol** | Model Context Protocol (MCP) |
| 📚 **Documentation Source** | Context7 MCP Server |
| 🧠 **Architecture** | AI Agent with Memory and MCP Client |
| 📅 **Training Stage** | Four-Day Agentic AI & n8n Training |

---

## 🎯 Problem Definition

Developers work across many languages, libraries, frameworks, and APIs. Finding accurate, up-to-date documentation takes time, especially when switching between technologies.

DevDocs AI explores how MCP can connect AI agents with external documentation services to simplify technical research.

> **Core problem:** How can an AI assistant retrieve current technical documentation through a standard protocol instead of relying only on its training knowledge?
>
> **Proposed approach:** Connect an n8n AI Agent to the Context7 MCP server, so the agent can use the documentation tools the server exposes.

---

## 💡 Project Goals

1. Integrate Context7 with an AI Agent using MCP
2. Retrieve technical documentation through conversational queries
3. Simplify developer access to library and framework documentation
4. Explore external MCP server integration
5. Maintain conversational context across interactions
6. Demonstrate practical AI agent and tool orchestration

---

## 🧩 System Capabilities

| Capability | Implementation |
|---|---|
| 💬 Conversational interaction | MCP Chat (n8n Chat Trigger) |
| ✨ AI response generation | DeepSeek Chat Model |
| 🧠 Task orchestration | n8n AI Agent |
| 🗂️ Context management | Simple Memory |
| 🔌 Documentation tool access | MCP Client |
| 📚 Documentation source | Context7 MCP Server |

> ⚠️ **Current scope:** Available operations depend on the tools exposed by the Context7 server, and documentation coverage depends on the libraries Context7 supports.

---

## 📸 Project Showcase

### 🧩 Workflow Overview

<div align="center">
  
<img width="1723" height="618" alt="image" src="https://github.com/user-attachments/assets/6b10ead2-3def-48b7-80e0-748856be19fa" />

</div>

<br>

### 🎬 Full Execution Demo

A walkthrough of a technical question in the chat, from query to documentation retrieval to response.

https://github.com/user-attachments/assets/8a2746f6-e0c3-4bcc-a3f1-6e03e4fd9a3c

---

## 🏗️ System Architecture

The AI Agent sits at the center. The model, memory, and MCP client connect to it as AI connections, and the MCP client talks to the external Context7 server.

```mermaid
flowchart TD
    U["Developer"]
    C["MCP Chat"]
    A["AI Agent"]
    M["DeepSeek Chat Model"]
    MEM["Simple Memory"]
    MC["Context7 MCP Client"]
    S["Context7 MCP Server"]
    D["Technical Documentation"]
    R["Documentation-Based Response"]

    U --> C
    C --> A
    M -.->|Language Model| A
    MEM -.->|Conversation Context| A
    MC -.->|Documentation Tools| A
    MC --> S
    S --> D
    A --> R
    R --> U

    classDef user fill:#172554,stroke:#1e3a8a,color:#ffffff
    classDef agent fill:#6D28D9,stroke:#4c1d95,color:#ffffff
    classDef model fill:#2563EB,stroke:#1e40af,color:#ffffff
    classDef memory fill:#047857,stroke:#065f46,color:#ffffff
    classDef tool fill:#B45309,stroke:#78350f,color:#ffffff
    classDef output fill:#0F766E,stroke:#115e59,color:#ffffff

    class U,C user
    class A agent
    class M model
    class MEM memory
    class MC,S,D tool
    class R output
```

> Dotted lines are AI-specific connections (language model, memory, tools), not ordinary sequential execution.

### Architecture Layers

| Layer | Responsibility |
|---|---|
| 💬 **Interaction** | MCP Chat receives developer questions and displays responses |
| 🧠 **Intelligence** | The AI Agent interprets requests and decides when documentation tools are needed |
| ✨ **Language** | DeepSeek provides language understanding and response generation |
| 🗂️ **Context** | Simple Memory keeps a window of recent conversation |
| 🔌 **Integration** | The MCP Client exposes Context7 documentation tools to the agent |

---

## ⚙️ Detailed Workflow Implementation

### 1️⃣ MCP Chat — Chat Trigger

**Category:** User Interaction

**Purpose:** The entry point of the workflow. It provides the chat interface for developers.

**Responsibilities:**

- Accept technical questions
- Start the n8n workflow
- Send user messages to the AI Agent
- Display the assistant's responses

**Execution:**

1. The developer opens the chat interface.
2. The developer submits a technical question.
3. The Chat Trigger receives the message.
4. The message is passed to the AI Agent.

---

### 2️⃣ AI Agent

**Category:** Intelligence and Orchestration

**Purpose:** The central component. It coordinates the language model, memory, and MCP client to handle developer questions.

**Responsibilities:**

- Understand developer questions
- Interpret technical requirements
- Decide when documentation tools are needed
- Coordinate the language model, memory, and MCP client
- Generate responses using retrieved information

**Execution:**

1. Receives the question from MCP Chat.
2. Sends the request to DeepSeek for language processing.
3. Loads recent context from Simple Memory.
4. Decides whether documentation retrieval is needed.
5. Calls Context7 tools through the MCP Client when required.
6. Reads the returned documentation information.
7. Produces the final response.

> ⚠️ **Current configuration:** The exported workflow does not specify custom AI Agent instructions. Adding a system message (role, answering rules, source-grounding rules) is a recommended improvement.

---

### 3️⃣ DeepSeek Chat Model

**Category:** Language Model Integration

**Purpose:** Provides natural-language understanding and response generation.

**Responsibilities:**

- Process developer questions
- Interpret technical instructions
- Support reasoning and tool selection
- Generate understandable technical explanations

**Execution:**

1. The AI Agent sends a language-processing request.
2. DeepSeek interprets the request and the available tools.
3. DeepSeek generates the output, including tool-use decisions.
4. The output is returned to the AI Agent.

---

### 4️⃣ Simple Memory

**Category:** Context Management

**Purpose:** Keeps a window of recent conversation so the assistant understands follow-up questions.

| Message | Example |
|---|---|
| **First** | "How do React Hooks work?" |
| **Follow-up** | "Show an example with useState." |

Memory helps the assistant understand that the second question refers to the topic from the first.

**Responsibilities:**

- Retain recent conversation information
- Help interpret follow-up questions
- Support continuous technical discussions

> ⚠️ **Technical limitation:** Simple Memory provides conversational context. It is not permanent documentation storage.

---

### 5️⃣ MCP Client — Context7

**Category:** External MCP Integration

**Purpose:** Connects the AI Agent to the external Context7 MCP server.

**Configured endpoint:**

```text
https://mcp.context7.com/mcp
```

**Responsibilities:**

- Connect to the Context7 MCP service
- Expose available documentation tools to the AI Agent
- Enable documentation retrieval through MCP
- Return tool results to the AI Agent

**Execution:**

1. The AI Agent decides documentation is needed.
2. The agent calls a Context7 tool through the MCP Client.
3. The Context7 server returns relevant documentation information.
4. The result is returned to the AI Agent.
5. The agent uses it to prepare its answer.

> ⚠️ The actual available operations depend on the tools exposed by the Context7 server.

---

## 🔄 Complete Execution Lifecycle

| Stage | Component | Operation |
|---|---|---|
| 01 | MCP Chat | Receives the developer's question |
| 02 | AI Agent | Takes over and starts processing |
| 03 | Simple Memory | Supplies recent conversation context |
| 04 | DeepSeek | Interprets the question and decides on tool use |
| 05 | MCP Client | Calls Context7 tools when documentation is needed |
| 06 | Context7 | Returns relevant documentation information |
| 07 | AI Agent | Turns the retrieved information into a response |
| 08 | MCP Chat | Displays the response to the developer |

### 💬 Example Interaction

**Developer question:**

```text
How do React Hooks work?
```

**Expected workflow behaviour:**

1. MCP Chat receives the question.
2. The AI Agent passes it to DeepSeek with the conversation context.
3. The agent decides documentation retrieval is needed.
4. The agent calls Context7 through the MCP Client.
5. Context7 returns relevant documentation.
6. The agent writes a readable explanation and returns it in the chat.

> The exact behaviour depends on the model output and the tools Context7 exposes.

### ❓ Example Developer Queries

| Technology | Example Question |
|---|---|
| ⚛️ React | How do React Hooks work? |
| ▲ Next.js | Explain the App Router architecture. |
| 🐍 Python | How does Python exception handling work? |
| ☕ Java | Explain Java Stream API with examples. |
| 🟢 Node.js | How do I create an HTTP server? |
| 🌐 APIs | Explain REST API integration. |
| 🧱 Frameworks | Show the recommended setup for a supported framework. |

> Actual documentation coverage depends on the libraries indexed and supported by Context7.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| ⚡ **n8n** | Workflow automation and AI orchestration |
| ✨ **DeepSeek** | AI language model |
| 🔌 **Model Context Protocol** | AI-to-tool communication |
| 📚 **Context7** | Technical documentation retrieval |
| 🗂️ **Simple Memory** | Conversational context |
| 🧠 **AI Agent** | Reasoning and tool orchestration |
| 📄 **JSON** | Workflow export and configuration |

---

## 🚀 Installation and Setup

### 📋 Prerequisites

- An n8n instance (local or cloud)
- DeepSeek API access, or a supported n8n AI Gateway connection
- Internet connectivity
- Access to the Context7 MCP server

### Step 1 — Import the Workflow

Import `devdocs-ai.json` into your n8n instance.

### Step 2 — Configure DeepSeek

Open the **DeepSeek Chat Model** node and connect it using your own credentials or a supported AI Gateway configuration.

### Step 3 — Configure Context7 MCP

Open the **MCP Client** node and set the endpoint:

```text
https://mcp.context7.com/mcp
```

Confirm the connection succeeds and the available tools are exposed.

### Step 4 — Verify the Agent Connections

Confirm these connections:

- MCP Chat → AI Agent
- DeepSeek Chat Model → AI Agent
- Simple Memory → AI Agent
- MCP Client → AI Agent

### Step 5 — Test the Assistant

Open the chat, ask a technical question about a supported library or framework, and verify that the agent retrieves documentation through Context7 and returns a suitable response.

> 🔐 **Note:** Never publish API keys or credentials in the workflow export. Configure your own after importing.

---

## ⚠️ Current Implementation and Limitations

| Component | Current Implementation |
|---|---|
| 💬 User interface | n8n Chat Trigger |
| 🧠 AI orchestration | Single AI Agent |
| ✨ Language model | DeepSeek |
| 🔌 External integration | Context7 MCP |
| 📚 Documentation source | Context7 MCP server |
| 🗂️ Conversation context | Simple Memory |
| 🌐 MCP endpoint | Context7 remote MCP endpoint |

### 🔧 Important Considerations

1. **External dependency:** The workflow uses the external Context7 service. It does not maintain its own documentation database.
2. **Coverage:** Documentation availability depends on the libraries and services Context7 supports.
3. **Memory:** Simple Memory is conversational memory, not permanent storage.
4. **Agent instructions:** The exported workflow does not specify custom AI Agent instructions.
5. **No execution environment:** The workflow does not run, test, or debug code.

---

## 🔮 Future Enhancements

- [ ] Add a system message with role and answering rules
- [ ] Code explanation and review assistance
- [ ] Multi-framework documentation comparison
- [ ] Programming error troubleshooting
- [ ] Code generation based on retrieved documentation
- [ ] Documentation source references
- [ ] Multi-agent developer assistance
- [ ] Langfuse integration for observability
- [ ] Promptfoo integration for response evaluation

---

## 🧠 Technical Concepts Demonstrated

| Concept | Description |
|---|---|
| 🔌 **Model Context Protocol** | Standardized communication between an AI agent and external tools |
| 🌐 **Remote MCP Integration** | Connecting an agent to an external MCP server over HTTP |
| 📚 **Documentation Retrieval** | Pulling current technical documentation through Context7 |
| 🤖 **AI Agent Orchestration** | Coordinating a language model, memory, and tools |
| 🧰 **Tool Calling** | Letting an agent invoke external capabilities |
| 🗂️ **Conversational Memory** | Maintaining context across related interactions |

---

## 🎓 Training Journey and Acknowledgement

This implementation is part of a **Four-Day Hands-on Agentic AI and n8n Training Journey**, which explored AI-powered workflow automation, agent architecture, integrations, and intelligent applications.

| Contribution | Name |
|---|---|
| 🎓 **Trainer and Technical Guidance** | Santhosh NC |
| 🤖 **AI Learning Assistant** | Sam |

---

## 💭 Project Philosophy

> *Technical knowledge should be accessible when developers need it, not buried across countless documentation pages.*

---

## 👨‍💻 Developer

<div align="center">

### ⚡ Lalith Krish

**AI & Data Science Engineer**

*Building intelligent systems • AI applications • Geospatial intelligence • Data-driven solutions*

<br>

<a href="mailto:lalithkrish2006@gmail.com">
  <img src="https://img.shields.io/badge/📧%20Email-lalithkrish2006%40gmail.com-EA4335?style=for-the-badge" alt="Email">
</a>
<a href="https://www.linkedin.com/in/lalithkrish-data/">
  <img src="https://img.shields.io/badge/LinkedIn-Lalith%20Krish-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
</a>
<a href="https://github.com/Lalithkrish06">
  <img src="https://img.shields.io/badge/GitHub-Lalithkrish06-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>
<a href="https://lalithkrish.dev/">
  <img src="https://img.shields.io/badge/🌐%20Portfolio-lalithkrish.dev-000000?style=for-the-badge" alt="Portfolio">
</a>

</div>

---

## ⭐ Support the Project

If you find this project useful or inspiring:

⭐ Star the repository<br>
🍴 Fork the project<br>
🐛 Report issues<br>
💡 Suggest improvements<br>
📢 Share the project

Your support helps the project grow. 🚀

---

<div align="center">

### 📚 DevDocs AI

**Making Technical Documentation Conversational.**

Built with ❤️ using n8n, DeepSeek & Context7 MCP.

⭐ **Thanks for visiting!** ⭐

</div>
