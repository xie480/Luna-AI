<div align="center">

<h1 align="center">Luna AI</h1>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

**Local-first full-stack AI desktop assistant**

Companion personality · Long-term memory · Intelligent planning · Resumable task execution

[Core Features](#core-features) · [System Architecture](#system-architecture) · [Technology Stack](#technology-stack) · [Project Structure](#project-structure)

</div>

Luna combines daily conversations, knowledge retrieval, and complex task execution into a single desktop assistant. Its **Goal-Stable / Plan-Mutable** architecture preserves the user's global objective while adapting local plans to actual execution results. Task progress, tool calls, approvals, and memory updates are centrally managed by the backend.

## Interface Preview

<p align="center">
  <img src="asset/9.jpg" alt="Luna AI desktop assistant" width="100%" />
</p>

<p align="center">
  <img src="asset/2.jpg" alt="Luna AI interface screenshot 1" width="49%" />
  <img src="asset/1.jpg" alt="Luna AI interface screenshot 2" width="49%" />
</p>
<p align="center">
  <img src="asset/3.jpg" alt="Luna AI interface screenshot 3" width="49%" />
  <img src="asset/4.jpg" alt="Luna AI interface screenshot 4" width="49%" />
</p>
<p align="center">
  <img src="asset/5.jpg" alt="Luna AI interface screenshot 5" width="49%" />
  <img src="asset/6.jpg" alt="Luna AI interface screenshot 6" width="49%" />
</p>

## Core Features

### Four Interaction Modes

Switch between everyday conversations and complex task execution as needed.

| Mode | Use Case |
| --- | --- |
| **Daily Chat** | Everyday questions, conversation, and general knowledge |
| **Casual Chat** | Frequent companion conversations using local or low-latency streaming models |
| **Plan-State-Node** | Break complex problems into planning, execution, and evaluation stages and use the knowledge base and tools to solve them |
| **Agent Loop** | Continuously evaluate results and repair and replan local steps after errors or deviations |

### Intelligent Planning and Task Recovery

- A LangGraph state graph consisting of `Planner`, `StepPlan`, `StepExecutor`, `StateEvaluator`, and `PlanReplan` schedules nodes according to their dependencies and supports parallel execution of independent steps.
- The global goal remains stable while local plans can adapt to tool execution results. Multi-agent subtask dispatch and context isolation are directions for the system's collaborative design.
- Redis and PostgreSQL store workflow checkpoints so that interrupted long-running tasks can resume from persisted execution state.

### MCP Tools and Permission Approval

- Integrate local and remote Model Context Protocol tools through a unified tool gateway, distinguishing risk levels L0–L3.
- For actions requiring approval, such as system commands or file changes, the backend pauses the workflow and delivers a confirmation request to the desktop client over SSE, proceeding only after user approval.
- Human-in-the-loop controls and audit logs record approvals and execution results, preventing direct model access to external resources that bypasses the control layer.

### Knowledge Retrieval and Long-term Memory

- **Hybrid RAG:** Qdrant stores vector data, with semantic, paragraph, and token-based document chunking. BM25 and embedding retrieval are combined with reranking.
- **Layered memory:** Distinguish short-term working memory, episodic memory, and persistent long-term memory; store user profiles, preferences, and interaction facts.
- **Context management:** Extract factual summaries from long conversations and task logs to reduce context budget consumption.

### Live2D and Voice Companion

A work state machine (WSM) and emotional state machine (ESM) maintain task-execution and emotional state respectively. The desktop client expresses interactions through Live2D characters and text-to-speech, with gaze tracking, lip synchronization, and expression changes.

### Observability and Audit Replay

TraceIDs span frontend and backend calls. Desktop debugging and replay pages expose workflow node inputs and outputs, tool latency, token consumption, and approval records to aid troubleshooting.

## System Architecture

Luna uses a decoupled desktop application architecture.

**Interaction Layer · Electron / React / TypeScript**

Desktop windows, streaming conversations, task visualization, tool approvals, and Live2D multimodal presentation.

**Intelligent Control Layer · Python / FastAPI**

Unified model calls, LangGraph workflows, state machines, MCP tool routing, RAG, persistent memory, and audit replay.

**Data Layer · PostgreSQL / Redis / Qdrant**

Relational data and audit records, runtime state and checkpoints, and vector knowledge retrieval, respectively.

Task execution flow:

**Natural language understanding → Global objective → Stepwise planning → Tool execution → State evaluation → Local replanning → Acceptance and memory update**

## Technology Stack

- **Desktop:** Electron, React, TypeScript
- **AI services:** Python, FastAPI, LangGraph
- **Tool protocols:** MCP, SSE
- **Data and retrieval:** PostgreSQL, Redis, Qdrant, BM25, Embedding, Rerank
- **Multimodal presentation:** Live2D, TTS

## Project Structure

- [`frontend/`](frontend/): Electron desktop client and React interface
- [`backend/ai-service/`](backend/ai-service/): Python AI service and control plane
- [`frontend/docs/`](frontend/docs/): Frontend architecture, desktop interaction, and multimodal presentation designs
- [`backend/docs/`](backend/docs/): Workflow, memory, knowledge base, tool, and security designs

## Development Guidelines

Before contributing, read and follow the project conventions, collaboration constraints, and coding boundaries in [`agent.md`](agent.md).

## License

The original source code and documentation in this project for which Yilena holds the relevant rights are licensed under the [MIT License](LICENSE). Third-party code, dependencies, models, and other non-original assets remain subject to their respective licenses. Materials with unverified provenance are outside the scope of this MIT grant. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the scope and exceptions.
