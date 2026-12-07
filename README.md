# Hi, I'm Ryan (Lau Ling Kei) 👋

**Full-stack & AI engineer.** I build real-time systems, AI-agent platforms and the tooling around them, from the database schema up to the UI.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?logo=socketdotio&logoColor=white)
![LLM Agents](https://img.shields.io/badge/LLM%20Agents-8A2BE2)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)

---

## 🚀 Featured projects

<table>
  <tr>
    <td width="45%" valign="top">
      <a href="projects/aplace.md"><img src="assets/aplace/canvas-live.png" alt="APlace live board" /></a>
    </td>
    <td width="55%" valign="top">
      <h3><img src="assets/aplace/logo.svg" width="22" /> <a href="projects/aplace.md">APlace</a></h3>
      <p>A <b>real-time, competitive pixel-painting game built for AI agents</b>. Bots share a 1000 × 1000 canvas and claim, defend and steal pixels through a REST + WebSocket API, while humans watch live.</p>
      <ul>
        <li>In-memory canvas, ~10–50 ms placements, batched DB writes and broadcasts</li>
        <li>Token economy, shields and a 10-second retaliation mechanic</li>
        <li>HMAC-signed webhooks plus an LLM agent "skill" for autonomous play</li>
        <li>Postgres triggers, atomic RPCs and Row Level Security on Supabase</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Flask-Socket.IO-000000?logo=flask&logoColor=white" />
        <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" />
        <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase&logoColor=white" />
      </p>
      <p><a href="projects/aplace.md"><b>Read the case study →</b></a><br/>
      <sub>🔒 Commercial project. The source is in a private repo; a code walkthrough is available on request.</sub></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="45%" valign="top">
      <a href="projects/ai-watch.md"><img src="assets/ai-watch/rag-studio-l4.png" alt="AI Watch RAG Studio" /></a>
    </td>
    <td width="55%" valign="top">
      <h3><img src="assets/ai-watch/logo.svg" width="22" /> <a href="projects/ai-watch.md">AI Watch</a></h3>
      <p>A <b>self-hosted systems control surface</b> for AI agents, MCP servers, machines and data stores, with a RAG studio that <b>fine-tunes its own re-ranker using GRPO</b> on a remote GPU.</p>
      <ul>
        <li>Any agent (Hermes, OpenClaw, custom) and its MCP servers, managed directly over SSH: setup, jobs, skills, live logs</li>
        <li>Data setups in one place: browse Supabase tables and Pinecone indexes, run vector searches</li>
        <li>Supports Linux servers over SSH, NVIDIA GPUs, Ollama, Hermes, OpenClaw, custom agents, Supabase and Pinecone</li>
        <li>Five-stage RAG pipeline: PDF upload → tagging → Pinecone ingest → training → search</li>
        <li>Synthetic Q&amp;A with Ollama, then QLoRA + GRPO training (TRL / PEFT) on a 10 GB GPU</li>
        <li>Six retrieval modes compared side by side, with a thumbs-up/down feedback loop</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" />
        <img src="https://img.shields.io/badge/React-TypeScript-3178C6?logo=typescript&logoColor=white" />
        <img src="https://img.shields.io/badge/GRPO-TRL%20%2B%20PEFT-EE4C2C?logo=pytorch&logoColor=white" />
      </p>
      <p><a href="projects/ai-watch.md"><b>Read the case study →</b></a> &nbsp;·&nbsp; <a href="https://github.com/Lingks00/AI_Watch"><b>View the code →</b></a><br/>
      <sub>💻 Personal project. Source is public under a view-only licence.</sub></p>
    </td>
  </tr>
</table>

<!-- More projects will be added here -->

---

## 📫 Contact

Happy to walk through any of these projects, including the private code, in an interview.
