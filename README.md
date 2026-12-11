<div align="center">

<!-- BANNER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=Sabesonk&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=32&desc=AI%20Agents%20%7C%20RAG%20Platforms%20%7C%20Intelligent%20Automation&descAlignY=52&descSize=18" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=58A6FF&center=true&vCenter=true&random=false&width=600&lines=Software+Engineer+%40+AI3X+Technologies;Building+the+Orion+Platform" alt="Typing SVG" />
</a>

</div>

---

## About Me

Software Engineer at [**AI3X Technologies**](https://github.com/AI3XTechnologies). I design and build enterprise AI systems — multi-agent orchestration, RAG pipelines, voice interfaces, and the platform infrastructure underneath them. Everything I work on lives inside the **Orion Platform**, an enterprise AI ecosystem that lets organizations deploy, manage, and observe intelligent agents at scale.

---

## What I've Built

### A Multi-Agent Orchestration Engine

Designed and built the second generation of the Orion Agent Hive — a platform where enterprise teams compose, deploy, and monitor AI agent workflows visually. I created a **drag-and-drop agent composer** using ReactFlow where users wire together orchestrator agents, subagents, and MCP tool servers into executable graphs. The system supports **live graph visualization** that renders an agent's real topology at runtime, **SSE-streamed chat** with human-in-the-loop interrupt and resume, **checkpoint time-travel** so operators can inspect any point in an agent's execution, and a **runs monitor** that tracks agent runs across threads with live reconnection. I also built the scheduling, cost tracking, and agent store modules around it.

---

### An Enterprise Root Cause Analysis Agent

Architected and implemented **ERCA** — an agentic system for automated root cause analysis on enterprise data. Built on **LangGraph**, it runs as a 6-node state graph where each node is a specialized reasoning step: a **data gathering** pass, an **analysis engine**, a **self-consistency layer** that runs N parallel inferences and takes majority vote to suppress hallucinations, an **adversarial critic agent** that challenges every conclusion before it ships, **deterministic safety guardrails**, and a **report generator** that persists findings to both a database and a vector store. The whole system checkpoints asynchronously to PostgreSQL so runs are resumable, and I wired it to **LiteLLM** so it can swap between model providers without code changes. I also built the frontend UI for interacting with the analysis results.

---

### The Orion Platform Core

The foundational layer of the Orion ecosystem. I work on the **extension kernel** — the system that lets customer-specific logic and third-party tools plug into the platform as containerized extensions deployed via Helm. I built the **Business Rule Management** integration that lets agents read, evaluate, and simulate business rules from configurable rule groups. I authored the **MCP SDK 2.x migration**, rewiring the platform's tool-server infrastructure to the latest Model Context Protocol. I designed and maintain the **end-to-end journey testing** framework — an automated system that stands up the full Orion stack, runs named user journeys through it, and validates outcomes across services. I also own the platform's merge processes, upgrade documentation, and release engineering workflows.

---

### An Agent Registry and Lifecycle System

Built the central service that manages agent identities, configurations, and deployments across the platform. It handles agent registration, versioning, and runtime configuration — including a **config-driven fallback system** that lets agents operate in mock mode with full production parity for testing and demos. I developed the production deployment stack with Docker Compose, built the CRIB (agent sandbox) demo infrastructure, and maintained schema-driven configuration enhancements across releases.

---

### A Real-Time Voice AI Interface

Built a real-time voice interaction system that connects human speech to Orion agents. I ported the client from vanilla TypeScript to **React**, integrated **LiveKit** for low-latency audio streaming, and added **Gemini's full 30-voice set** with provider-level latency tuning. The system connects to the Agent Hive so voice conversations are backed by the same agent workflows as the rest of the platform. I built a **diagnostic tool** that traces audio through every layer of the pipeline to pinpoint where silence originates, and designed the UI with the AI3X brand identity including an animated nebula background and the Orion persona prompt.

---

### Vision RAG and Document Intelligence

Built a **vision-based RAG engine** for understanding visually rich documents — PDFs with complex layouts, tables, and figures that traditional text-based RAG misses. The system handles ingestion, multimodal retrieval, and runs an agent over the extracted content to answer questions grounded in what the document actually shows.

---

### Enterprise MCP Tool Servers

Implemented mock MCP servers for enterprise scenarios — including a **5-server synthetic estate management** system with a triage agent, E2E test harness, and integration test scaffolds. These serve as both demonstration environments for sales and functional test infrastructure for the platform.

---

## GitHub Stats

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Sabesonk&show_icons=true&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff&text_color=c9d1d9&count_private=true&include_all_commits=true" height="180" alt="GitHub Stats"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Sabesonk&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&langs_count=8" height="180" alt="Top Languages"/>
</div>

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com?user=Sabesonk&theme=github-dark-blue&hide_border=true&background=0d1117&stroke=58a6ff&ring=58a6ff&fire=ff6e40&currStreakLabel=58a6ff" alt="GitHub Streak"/>
</div>

---

## Activity

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Sabesonk&theme=github-compact&hide_border=true&bg_color=0d1117&color=58a6ff&line=58a6ff&point=ff6e40&area=true&area_color=58a6ff" width="95%" alt="Contribution Graph"/>
</div>

---

## Tech Stack

<div align="center">

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

**AI / Agents**

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![LiteLLM](https://img.shields.io/badge/LiteLLM-000000?style=for-the-badge&logoColor=white)
![MCP](https://img.shields.io/badge/MCP_Protocol-58a6ff?style=for-the-badge&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![ReactFlow](https://img.shields.io/badge/ReactFlow-FF0072?style=for-the-badge&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Infrastructure**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![LiveKit](https://img.shields.io/badge/LiveKit-000000?style=for-the-badge&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

---

## Side Projects & Open Source

| Project | Description |
|---------|-------------|
| [agent_protocol](https://github.com/Sabesonk/agent_protocol) | A standardized protocol for AI agent communication |
| [demo-video-studio](https://github.com/Sabesonk/demo-video-studio) | Generate product demo videos directly from a codebase |
| [test-vision-rag](https://github.com/Sabesonk/test-vision-rag) | Vision-based RAG for document understanding |
| [doc-agent](https://github.com/Sabesonk/doc-agent) | An AI-powered documentation agent |
| [cognee](https://github.com/Sabesonk/cognee) | Contributor — knowledge engine for AI agent memory |
| [langextract](https://github.com/Sabesonk/langextract) | Contributor — structured info extraction from text using LLMs |
| [pke](https://github.com/Sabesonk/pke) | Contributor — Python keyphrase extraction module |

---

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sabesonk)
[![AI3X Technologies](https://img.shields.io/badge/AI3X_Technologies-58a6ff?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AI3XTechnologies)

</div>

---

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=Sabesonk&style=for-the-badge&color=58a6ff&label=Profile+Views" alt="Profile Views"/>
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>
</div>
