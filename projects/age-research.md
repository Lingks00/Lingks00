<div align="center">
  <img src="../assets/age-research/logo.svg" width="72" alt="AGE logo" />

  # AGE Research

  **Assessment Game Environments: can a personality test be *played* instead of filled in?**

  Research code for turning personality assessments (MBTI, Big Five) into games, using **LLM agents primed with personality archetypes** as the first test population.<br/>
  Questionnaire scoring, game environments and validation tooling in one repo.

  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI_Embeddings-412991?logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white" />

  <sub>🔒 Research project at AInt Games. The source is in a private repo; a code walkthrough is available on request.</sub><br/><br/>

  *Developed at **AInt Games** by **Lau Ling Kei** and **Stephen Tsang**. ITF-funded research, 2025–present.*

  <img src="../assets/age-research/age-overview.png" alt="AGE research design" width="900" />
</div>

---

## Contents
- [Overview](#overview)
- [What's in this repo](#what-was-built)
- [Validation methods](#validation-methods)
- [Early findings (qualitative)](#early-findings-qualitative)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)

---

## Overview

Personality questionnaires are easy to give but easy to game: people answer how they *think* they should, get bored, or cluster around the middle of the scale. **AGE** asks whether the same traits can be measured from **what someone does in a game**, without losing validity.

Before involving people, the project uses **LLM agents as a controlled test population**. Each agent is primed with an *archetype* (a narrative persona with a predicted Big Five / MBTI profile). The same archetype is then measured two ways:

1. **Self-report:** the agent answers established questionnaires (IPIP-NEO-120, OEJTS, MBTI-style items).
2. **Behaviour:** the agent plays game environments (dilemma scenes, an RPG "gauntlet", trust games, a live multi-agent canvas).

If both agree, that supports both the game-based assessment and the priming method. Where they diverge shows where priming breaks down under game pressure. The Connect 4 and Cows vs Aliens projects were the RL sandboxes used to build and test the agent and game pipeline.

---

## What was built

| Folder | What it is |
|---|---|
| 🧬 `archetype-research/` | **Archetype Research Platform.** Archetype designer (OCEAN radar chart), questionnaire validation with **Semantic Similarity Rating (SSR)**, an **AlphaZero-style MCTS anchor optimiser**, narrative game tester (Prisoner's Dilemma, Goblin Ritual, Trust Game, **Gauntlet** build-choice runs), multi-experiment results viewer. FastAPI + TypeScript; a Next.js `research-platform/` prototype |
| 🎭 `dilemma-game/` | **Dilemma Game.** Story-based assessment game: scenes with forced choices map to MBTI/OEJTS dimensions. AI-player runs, **hill-climb question-set optimisation**, consensus and variant scenes, clustering, logistic regression and charts. FastAPI + React/Vite, LangChain + LangSmith tracing |
| 🧠 `mbti-test/` | **MBTI priming test.** Per-type priming prompts with version history, a prompt optimiser (rounds search, tournaments) and composite scoring with an **LLM rubric judge**. FastAPI |
| 🔴 `connect-four-rl/` | **Connect 4 RL sandbox.** DQN training and inference microservices (PyTorch, Flask, Docker, Prometheus monitoring) plus a Three.js 3D client |
| 🐄 `cows-vs-aliens-dqn/` | **Cows vs Aliens.** Three.js card-swap strategy game with rule variations, Simple-AI self-play, a DQN training pipeline and a Flask DQN inference API |

---

## Validation methods

| Method | Where | What it checks |
|---|---|---|
| **IPIP-NEO-120** (public-domain Big Five, 120 items) | `archetype-research/backend/validators` | Does a primed agent's self-report match the archetype's predicted OCEAN profile? |
| **Semantic Similarity Rating (SSR)** | `semantic_similarity_scorer.py` | Free-text answers embedded and scored by cosine similarity to "strongly disagree" / "strongly agree" anchor statements, instead of a 1–5 Likert number |
| **MCTS anchor optimisation** | `mcts_anchor_optimizer.py`, `mcts_node.py` | Tree search (UCB selection, adaptive temperature, checkpoint/resume) for anchor pairs that are as semantically far apart as possible, so SSR stays discriminative |
| **Multi-iteration robustness** | validation runs | Same archetype × many iterations × several model providers: is the profile stable? |
| **OEJTS** (Open Extended Jungian Type Scales) | `dilemma-game`, `mbti-test` | Reference MBTI-style scoring for agents and game choices |
| **LLM rubric judge** | `mbti-test/.../services/rubric.py` | A separate model grades responses against a type description; combined into a composite score |
| **Behavioural consistency** | Gauntlet, dilemma scenes | Do build choices and scene decisions repeat across independent runs and models? |
| **Question-set optimisation** | `dilemma-game` (hill climb, set tests) | Which scenes and questions separate types best, and which are low-signal controls? |
| **Statistical analysis** | `dilemma-game` (`regression.py`, `clusters.py`, `diagnosis.py`) | Logistic regression, clustering and per-question diagnosis on play data |

---

## Early findings (qualitative)

The work is ongoing and unpublished (paper in preparation), so this section stays qualitative: no figures or result data.

- **Priming produces consistent behaviour.** Archetype-primed agents made distinct, personality-aligned choices in the games, and Gauntlet build choices repeated across independent runs and across different model providers.
- **Likert scales hide personality in LLMs.** Agents answering 1–5 questionnaires cluster around the midpoint (extreme response bias), which makes archetypes hard to tell apart. Scoring free-text answers with **SSR** separated the archetype profiles where Likert scoring collapsed.
- **Anchor quality decides SSR quality.** Weak anchor statements pull scores back to the middle, which is why the MCTS anchor optimiser was built.
- **Consistency is not the same as accuracy.** An archetype can answer very consistently and still land on neutral scores, so the project measures both stability and distance from the predicted profile.
- **Winning is not a personality signal on its own.** A cooperative archetype can lose a competitive game *because* it behaves in character, so game outcomes are read as behaviour, not skill.

---

## Architecture

```mermaid
flowchart LR
    A[Archetype YAML<br/>persona + predicted OCEAN] --> P[Priming generator]
    P --> L[LLM agent<br/>OpenAI · Anthropic · OpenRouter · Kimi]
    L -->|free-text answers| Q[Questionnaire runner<br/>IPIP-NEO-120 / OEJTS]
    Q --> S[SSR scorer<br/>embeddings + anchors]
    M[MCTS anchor optimiser] --> S
    L -->|decisions| G[Game environments<br/>Dilemma · Gauntlet · Trust · APlace]
    S --> R[(Results JSON)]
    G --> R
    R --> V[Results viewer<br/>compare archetypes, runs, models]
```

**How one validation run works**

```
archetype + questionnaire + model
  → prime agent → ask each item (free text)
  → embed answer and the item's A1/A5 anchors → cosine similarity → continuous score
  → reverse-key where needed → aggregate per OCEAN dimension
  → compare with predicted profile, repeat N iterations → save JSON → results viewer
```

---

## Tech stack

| Layer | Tools |
|---|---|
| LLMs and agents | OpenAI, Anthropic, OpenRouter, Moonshot (Kimi), LangChain, LangSmith tracing |
| Measurement | OpenAI `text-embedding-3-small`, NumPy, scikit-learn, pandas, matplotlib |
| Search and RL | MCTS (UCB) anchor search, Deep Q-Networks (DQN) in PyTorch |
| Backends | FastAPI, Pydantic, Flask, SQLAlchemy, Docker, Prometheus |
| Frontends | TypeScript, React + Vite, Next.js + Tailwind, Three.js |
| Testing | pytest, Vitest + Testing Library |

---

<sub>© 2026 AInt Games Limited. All rights reserved. Descriptions are shared for portfolio purposes only; research results are unpublished.</sub>

[← Back to profile](../README.md)
