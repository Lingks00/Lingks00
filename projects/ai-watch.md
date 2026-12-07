<div align="center">

<img src="../assets/ai-watch/logo.svg" alt="AI Watch logo" width="80" />

# AI Watch

**A self-hosted systems control surface for AI agents, MCP servers, machines and data stores, with a RAG studio that trains its own re-ranker.**

One dashboard to set up and run your infrastructure: connect servers over SSH, manage any agent and its MCP servers, browse your Supabase and Pinecone data, and build retrieval pipelines end to end, from PDF upload to a GRPO-fine-tuned model compared against standard RAG.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector%20DB-000000)
![PyTorch](https://img.shields.io/badge/GRPO-TRL%20%2B%20PEFT-EE4C2C?logo=pytorch&logoColor=white)

*Built by **Lau Ling Kei**.*

💻 **Source code:** [github.com/Lingks00/AI_Watch](https://github.com/Lingks00/AI_Watch) (public, view-only licence)

<img src="../assets/ai-watch/rag-studio-l4.png" alt="RAG Studio: GRPO vs normal RAG search" width="100%" />

<sub>RAG Studio, L4: GRPO-trained retrieval ranked against baseline RAG (demo mode, sample data).</sub>

</div>

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [What it supports](#what-it-supports)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [The RAG Studio pipeline](#the-rag-studio-pipeline)
- [Tech stack](#tech-stack)

---

## Overview

AI Watch started as a dashboard for a single news-monitoring agent and grew into a general **systems control surface**: one place to set up, run and inspect everything an AI stack is made of. That means **agents** of any type (Hermes, OpenClaw or custom), the **MCP servers** they use, the **machines** they run on, and the **data stores** behind them (Supabase, Pinecone).

The backend talks to every machine **directly over SSH**: no agent-side daemon, no proxy. It detects what's installed (GPU, Ollama models, agent binaries and config), reads and edits the agent's cron jobs and skills, tails its logs, and can run jobs on demand.

On top of that sits **RAG Studio**, a five-stage pipeline for document intelligence. It goes beyond standard retrieval: it generates synthetic training data from your own documents, fine-tunes a small model with **GRPO** (Group Relative Policy Optimisation) on the remote GPU, and lets you compare that model's ranking against normal cosine-similarity RAG side by side.

---

## Features

| | |
|---|---|
| 🖥️ **Server setup over SSH** | Add-server wizard, connection test, capability detection (GPU, Ollama models, agent binaries and paths), several systems per machine |
| 🤖 **Any agent, plus MCP servers** | Agent-agnostic data model (Hermes, OpenClaw, custom); view and edit each agent's config, sub-agents and MCP servers |
| ⏱️ **Agent jobs & cron** | View and edit agent cron jobs, run any job on demand, per-job output history, Telegram / Discord notify channels |
| 🧩 **Skills & agent config** | Browse and edit agent skills and `config.yaml` remotely |
| 📜 **Live logs & health** | Streaming agent log, CPU / memory / disk / uptime, Supabase connectivity |
| 📰 **Story feed** | Every item the monitoring agent saw, classified NOTIF / SKIP / DUPE / ERR with significance score and grounding sources |
| 🧠 **RAG Studio (L1 → L4)** | Upload PDFs, tag and structure, ingest to Pinecone, train, then search and compare across retrieval modes |
| 🎯 **GRPO fine-tuning** | Synthetic Q&A generation with Ollama, QLoRA + GRPO training via TRL on the remote GPU, versioned adapters with NDCG / MRR |
| 🔀 **Six retrieval modes** | Normal, Nexus, RL-PPO, RL-GRPO, self-evolving and Pinecone Assistant, each with its own scoring signals |
| 👍 **Feedback loop** | Thumbs up / down on results flows back into the training set for the next GRPO run |
| 🗄️ **Data setups** | Register several Supabase projects and Pinecone accounts, browse tables row by row, inspect index namespaces and run vector searches; credentials stay server-side |
| 🧪 **Demo Mode** | RAG Studio, Supabase and Pinecone pages ship with sample data so every screen can be explored without real accounts |

---

## What it supports

AI Watch is built to **help set up and run** the pieces of a self-hosted AI stack, not just display them.

| Area | Supported | What AI Watch does |
|---|---|---|
| **Servers** | Any **Linux** machine reachable over **SSH** (Ubuntu / Debian VPS, home GPU box, cloud VM) | Add-server wizard, connection test, one-click capability detection, several agent systems per machine |
| **GPUs** | **NVIDIA** (via `nvidia-smi`) | Detects the card and checks free VRAM before training or inference |
| **Local models** | **Ollama** | Detects the Ollama endpoint and installed models; uses them for synthetic data generation and as a direct-inference option in the model picker |
| **Agents** | **Hermes**, **OpenClaw**, **custom agents / scripts** | Detects Hermes binary, version, config, cron, logs and skills; registers OpenClaw and custom agents by binary and log path; edit config, sub-agents, jobs and skills |
| **MCP servers** | Any MCP server listed in an agent's config | Shows each agent's configured MCP servers alongside its models and sub-agents |
| **Scheduling** | Agent cron jobs | Create, edit and run jobs on demand; per-run output and history |
| **Notifications** | **Telegram**, **Discord** (through the agent's platform config) | Choose notify channels per job; delivery success tracked in the run log |
| **Databases** | **Supabase** (PostgreSQL + Storage), multiple projects | Browse tables and rows; stores app state, documents and training data |
| **Vector stores** | **Pinecone** (indexes + Assistant), multiple accounts | Inspect indexes and namespaces, run vector searches, ingest documents |
| **Model training** | **Hugging Face** models, **PyTorch** (CUDA 12.1), **TRL**, **PEFT**, **bitsandbytes** | One-click GRPO environment setup on the remote server (venv + packages), QLoRA training and versioned LoRA adapters |
| **Deployment** | **Caddy** reverse proxy, **FastAPI / Uvicorn** | Production Caddyfile template and setup scripts for Windows, macOS and Linux |

---

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="../assets/ai-watch/dashboard.png" alt="Dashboard" /><br/><sub><b>Dashboard:</b> host health and the agent pipeline's last run, step by step</sub></td>
    <td width="50%"><img src="../assets/ai-watch/story-feed.png" alt="Story feed" /><br/><sub><b>Story Feed:</b> classified items with significance score and grounding</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="../assets/ai-watch/rag-intel.png" alt="RAG Intel" /><br/><sub><b>RAG Intel:</b> news scored against the knowledge base, with gaps flagged</sub></td>
    <td width="50%"><img src="../assets/ai-watch/manage-servers.png" alt="Manage servers" /><br/><sub><b>Manage Servers:</b> SSH connection and detected capabilities</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="../assets/ai-watch/supabase-demo.png" alt="Supabase browser" /><br/><sub><b>Supabase:</b> projects, tables and rows (sample game backend)</sub></td>
    <td width="50%"><img src="../assets/ai-watch/pinecone-demo.png" alt="Pinecone browser" /><br/><sub><b>Pinecone:</b> indexes, namespaces and vector search (fictional compliance corpus)</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="../assets/ai-watch/rag-studio-l35.png" alt="GRPO pipeline studio" /><br/><sub><b>RAG Studio L3.5:</b> GRPO pipeline config</sub></td>
    <td width="50%"><img src="../assets/ai-watch/lock.png" alt="Lock screen" /><br/><sub><b>Lock screen:</b> systems control entry point</sub></td>
  </tr>
</table>

<sub>Screenshots use sample data. The "reg-intel" examples are fictional (the Isle of Corval and its regulator do not exist).</sub>

---

## Architecture

```mermaid
flowchart LR
    UI["React + Vite dashboard<br/>(TypeScript)"]

    subgraph API["FastAPI backend"]
        R["Routers<br/>system · jobs · cron · skills · agents<br/>logs · run · servers · systems<br/>data · rag · grpo"]
        SSH["SSH layer (asyncssh)<br/>connection pool · SFTP"]
        RAG["RAG services<br/>ingest · 6 query modes · grounding"]
    end

    subgraph Box["Remote GPU server(s)"]
        AG["AI agents + MCP servers<br/>(Hermes / OpenClaw / custom)"]
        OL["Ollama<br/>local models"]
        TR["GRPO train / infer<br/>TRL + PEFT + QLoRA"]
    end

    SB[("Supabase<br/>Postgres + Storage")]
    PC[("Pinecone<br/>vector index + assistant")]

    UI -->|X-API-Key| R
    R --> SSH
    R --> RAG
    SSH -->|commands, files, logs| AG
    SSH --> OL
    SSH --> TR
    R --> SB
    RAG --> PC
    RAG --> SB
    TR -->|versions, metrics| SB
```

**Data model in one line:** `aiwatch_servers` = a machine (SSH credentials, GPU, Ollama); `aiwatch_systems` = an agent instance on that machine (binary, paths, model).

---

## The RAG Studio pipeline

| Stage | What happens |
|---|---|
| **L1: Documents** | Upload PDFs to private Supabase Storage |
| **L2: Tag** | Structure and label: domain, region, source, namespace |
| **L3: Ingest** | Chunk, embed and push to Pinecone (index or Assistant) |
| **L3.5: Train** | **Generate:** Ollama writes Q&A pairs per chunk over SSH → **Train:** GRPO with a token-F1 reward, 4-bit QLoRA, LoRA on `q_proj`/`v_proj` → versioned adapter with NDCG / MRR |
| **L4: Search** | Query across retrieval modes and compare rankings; feedback becomes training data |

Why GRPO: it scores a *group* of candidate answers against each other, so it needs **no separate value model**. That makes RL fine-tuning feasible on a single 10 GB consumer GPU.

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Backend | Python, FastAPI, Uvicorn, asyncssh, httpx, psutil |
| Data | Supabase (PostgreSQL, Storage), Pinecone (vector index + Assistant) |
| ML | Ollama (generation), Hugging Face Transformers, TRL (GRPO), PEFT (LoRA), bitsandbytes (4-bit) |
| Agents | Agent-agnostic: Hermes, OpenClaw, custom agents and their MCP servers |
| Deployment | Linux VPS, Caddy reverse proxy |

---

<sub>© 2026 Lau Ling Kei. All rights reserved. Screenshots and descriptions are shared for portfolio purposes only.</sub>

[← Back to profile](../README.md)
