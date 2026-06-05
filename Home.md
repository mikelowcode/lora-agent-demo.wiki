# LORA Agent Demo

Welcome to the LORA Agent Demo Wiki — the home of LORA (Locally Orchestrated Research Agent), a fully local, multi‑agent research system built with strict layer separation, a pluggable runtime, and a complete SvelteKit UI.
LORA is not a framework. It is a reference architecture for developers who want to understand how a modern agentic system actually works — end‑to‑end, with no black boxes and no cloud dependencies.
---
What LORA Is
LORA is a local‑first, multi‑agent research architecture designed to:
• ingest raw documents
• build a structured wiki
• perform multi‑step research reasoning
• synthesize structured reports
• run entirely on local hardware
All model inference flows through a unified runtime abstraction (Azure AI Foundry or oMLX).
All reasoning is handled by pure Python agents.
All UI is handled by a SvelteKit frontend with SSE streaming.
The system is intentionally explicit, modular, and inspectable.
---
What LORA Demonstrates
LORA showcases a complete, modern agentic workflow:
• Intent classification (conversational / research / ingest)
• Planning via model‑generated JSON subtasks
• Deterministic multi‑agent dispatch
• Wiki ingestion (raw → structured pages)
• Research pipeline (retrieve → extract → detect gaps → synthesize)
• Local embedding generation
• Vector‑based retrieval (optional)
• Streaming synthesis via SSE
• Strict layer separation across UI, backend, runtime, and agents
Every component is visible, modifiable, and designed for clarity.
---
Why LORA Exists
Most agent frameworks today are:
• opaque
• cloud‑dependent
• over‑abstracted
• difficult to reason about
LORA takes the opposite approach:
• Local-first
• Composable
• Observable
• Runtime‑agnostic
• Minimal surface area
• Explicit control flow
It is ideal for:
• teaching
• prototyping
• research workflows
• personal automation
• building your own agent system from scratch
---
Who This Project Is For
LORA is built for developers who want:
• a transparent agent architecture
• a local‑first workflow
• a clean reference implementation
• a real UI + real backend + real agents
• a system they can extend, inspect, and reason about
If you want to see the agent loop, modify it, and understand it, this project is for you.
---
How LORA Works (High‑Level)

SvelteKit UI (localhost:5173)
    │  HTTP / SSE
    ▼
FastAPI Backend (main.py)
    │  task_dict
    ▼
ControllerAgent
    │
    ├── IntentClassifier ─────────────► Runtime.infer()
    │       conversational / research / ingest
    │
    ├── ConversationalAgent ─────────► Runtime.infer()
    │
    ├── Planner ─────────────────────► Runtime.infer()
    │       │ [SubTask list]
    │       ▼
    ├── _dispatch()
    │       ├──► WikiAgent      ─────► Runtime.infer()
    │       └──► ResearchAgent  ─────► Runtime.infer() / embed()
    │
    └── Synthesizer ─────────────────► Runtime.infer()

Core Components
Frontend — SvelteKit UI
A complete local interface with:
• persistent sidebar
• live backend/model status
• streaming chat
• research viewer
• file browser
• settings panel
Backend — FastAPI
Acts as the operating system of the ecosystem:
• /task — blocking task execution
• /task/stream — SSE streaming
• /health — runtime health
• /agents — registered agent roster
Runtime Layer — Pluggable Backends
All inference flows through BaseRuntimeClient:
• FoundryRuntimeClient (Azure AI Foundry local runtime)
• OMLXRuntimeClient (OpenAI‑compatible local server)
Agents never call model APIs directly.
Agent Core
• ControllerAgent — central coordinator
• IntentClassifier — conversational / research / ingest
• Planner — JSON plan generation
• WikiAgent — ingestion pipeline
• ResearchAgent — multi‑step research pipeline
• Synthesizer — final answer generation
• MemoryManager — per‑task rolling context
---
Design Philosophy
LORA is guided by seven epistemological principles that define how the system reasons, escalates, and structures information.
See the full page:
➡️ [Looks like the result wasn't safe to show. Let's switch things up and try something else!]
---
Wiki Structure
This Wiki will expand to include:
• Architecture Overview
• Runtime Loop
• Tool System
• Vector Store
• Azure Integration
• Examples & Demos
• Roadmap
Each page builds on the Home page to form a complete guide to the LORA architecture.
---
Status
LORA is in active development.
This Wiki will track:
• new capabilities
• architectural decisions
• design patterns
• implementation notes