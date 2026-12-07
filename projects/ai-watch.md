<div align="center">

<img src="../assets/ai-watch/logo.svg" alt="AI Watch logo" width="80" />

# AI Watch

**A self-hosted control surface for AI agents, with a RAG studio that trains its own re-ranker.**

Manage agent servers over SSH, schedule and monitor their jobs, and build retrieval pipelines end to end: from PDF upload to a GRPO-fine-tuned model that you can compare against standard RAG.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector%20DB-000000)
![PyTorch](https://img.shields.io/badge/GRPO-TRL%20%2B%20PEFT-EE4C2C?logo=pytorch&logoColor=white)

*Built by **Lau Ling Kei**.*

🔒 *The source code is in a private repository. A code walkthrough is available on request.*

<img src="../assets/ai-watch/rag-studio-l4.png" alt="RAG Studio: GRPO vs normal RAG search" width="100%" />

<sub>RAG Studio, L4: GRPO-trained retrieval ranked against baseline RAG (demo mode, sample data).</sub>

</div>

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [The RAG Studio pipeline](#the-rag-studio-pipeline)
- [Tech stack](#tech-stack)

---

## Overview

AI Watch started as a dashboard for a news-monitoring agent and grew into a general **control surface for self-hosted AI agents** (Hermes, OpenClaw, or custom) running on remote GPU boxes.

The backend talks to every machine **directly over SSH**: no agent-side daemon, no proxy. It detects what's installed (GPU, Ollama models, agent binaries and config), reads and edits the agent's cron jobs and skills, tails its logs, and can run jobs on demand.

On top of that sits **RAG Studio**, a five-stage pipeline for document intelligence. It goes beyond standard retrieval: it generates synthetic training data from your own documents, fine-tunes a small model with **GRPO** (Group Relative Policy Optimisation) on the remote GPU, and lets you compare that model's ranking against normal cosine-similarity RAG side by side.

---

## Features

| | |
|---|---|
| 🖥️ **Fleet management over SSH** | Add-server wizard, connection test, capability detection (GPU, Ollama models, agent binary and paths), multiple agents per machine |
| ⏱️ **Agent jobs & cron** | View and edit agent cron jobs, run any job on demand, per-job output history, Telegram / Discord notify channels |
| 🧩 **Skills & agent config** | Browse and edit agent skills and `config.yaml` remotely |
| 📜 **Live logs & health** | Streaming agent log, CPU / memory / disk / uptime, Supabase connectivity |
| 📰 **Story feed** | Every item the monitoring agent saw, classified NOTIF / SKIP / DUPE / ERR with significance score and grounding sources |
| 🧠 **RAG Studio (L1 → L4)** | Upload PDFs, tag and structure, ingest to Pinecone, train, then search and compare across retrieval modes |
| 🎯 **GRPO fine-tuning** | Synthetic Q&A generation with Ollama, QLoRA + GRPO training via TRL on the remote GPU, versioned adapters with NDCG / MRR |
| 🔀 **Six retrieval modes** | Normal, Nexus, RL-PPO, RL-GRPO, self-evolving and Pinecone Assistant, each with its own scoring signals |
| 👍 **Feedback loop** | Thumbs up / down on results flows back into the training set for the next GRPO run |
| 🗄️ **Multi-account data tabs** | Register several Supabase projects and Pinecone accounts; credentials stay server-side |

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
    <td width="50%"><img src="../assets/ai-watch/rag-studio-l35.png" alt="GRPO pipeline studio" /><br/><sub><b>RAG Studio L3.5:</b> GRPO pipeline config</sub></td>
    <td width="50%"><img src="../assets/ai-watch/rag-studio-l4.png" alt="RAG search compare" /><br/><sub><b>RAG Studio L4:</b> GRPO vs normal RAG results</sub></td>
  </tr>
</table>

<sub>Screenshots use sample data and a documentation IP address (192.0.2.x).</sub>

---

## Architecture

```mermaid
flowchart LR
    UI["React + Vite dashboard<br/>(TypeScript)"]

    subgraph API["FastAPI backend"]
        R["Routers<br/>system · jobs · cron · skills · agents<br/>logs · run · servers · systems · rag · grpo"]
        SSH["SSH layer (asyncssh)<br/>connection pool · SFTP"]
        RAG["RAG services<br/>ingest · 6 query modes · grounding"]
    end

    subgraph Box["Remote GPU server(s)"]
        AG["AI agent<br/>(Hermes / OpenClaw)"]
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
| Agents | Hermes, OpenClaw |
| Deployment | Linux VPS, Caddy reverse proxy |

---

<sub>© 2026 Lau Ling Kei. All rights reserved. Screenshots and descriptions are shared for portfolio purposes only.</sub>

[← Back to profile](../README.md)
