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
- [Funding and role](#funding-and-role)
- [Hypotheses](#hypotheses)
- [Workflow and method](#workflow-and-method)
- [How archetype priming works](#how-archetype-priming-works)
- [Expected outcomes](#expected-outcomes)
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

## Funding and role

AGE is funded by the **Hong Kong Innovation and Technology Fund (ITF)** under the **Research Talent Hub (RTH-SPC)** scheme, which supports R&D posts at Science Park and Cyberport start-ups. The project runs as a multi-year programme with half-yearly progress reports to the Innovation and Technology Commission.

I hold the funded **Gaming AI Researcher** post (2025–2027). I design and build the agents, game environments, measurement tools and analysis pipelines, and co-write the research reports.

---

## Hypotheses

| | Hypothesis |
|---|---|
| **Main** | Turning traditional assessments into game environments can **improve the quality and depth of the data and participant engagement, without compromising validity**. |
| **Sub-hypothesis** | Three characteristics matter most for a successful AGE: **(1) the game environment** (art, UX, immersion that takes attention off being assessed), **(2) the games and mechanics** (rules, objectives, scoring that produce real decisions), and **(3) the AI tools** that interpret play (multiple LLMs, mixture-of-agents, reflexion, anti-hallucination filters and similar). |
| **Subsidiary** | A **standard method** for extracting and analysing data from AGEs can be developed that works across different kinds of assessment. |

---

## Workflow and method

```mermaid
flowchart LR
    D[1 · Develop<br/>prototype AGE for one<br/>set of attributes] --> A[2 · Analyse<br/>game situations vs attributes<br/>compare AI techniques<br/>compare with questionnaire]
    A -->|improve the 3 characteristics| D
    A --> F[3 · Further prototypes<br/>soft skills, reasoning]
    F --> G[4 · Generalise<br/>a reusable model for<br/>building AGEs]
```

1. **Develop** a first AGE for one set of attributes (personality, roughly MBTI / Big Five), with AI tools that extract signals from play.
2. **Analyse** how game situations relate to the attributes, compare AI techniques and filters, and compare the results with a traditional questionnaire measuring the same thing. This sets the quality each of the three characteristics needs to reach the questionnaire's level (the "success threshold").
3. **Repeat** with further prototypes for other attributes (for example communication, cooperation, working under pressure, or reasoning skills) to make the conclusions more robust.
4. **Generalise** what works into a reusable process for building new AGEs.

**Why LLM agents first?** A primed agent has no social-desirability bias, fatigue or test anxiety, can run many sessions in parallel, and any difference in behaviour comes from the priming. That makes it a clean first population for testing both the games and the measurement tools before human studies.

---

## How archetype priming works

An **archetype** is a written persona that tells an LLM *who it is*, paired with the personality profile we expect it to produce.

```yaml
# archetype (simplified example)
name: The Analyst
priming_prompt: |
  [5 paragraphs, second person: "You approach every situation through ..."]
predicted_traits:      # Big Five / OCEAN, 0–100
  openness: …
  conscientiousness: …
  extraversion: …
  agreeableness: …
  neuroticism: …
```

1. **Design the target.** In the archetype designer, set the five OCEAN sliders (with a live radar chart) for the personality you want.
2. **Generate the persona.** An LLM writes five paragraphs: **thinking style, core values, communication style, decision-making and social preferences**. Each paragraph has influence weights per trait, so, for example, the decision-making paragraph leans on conscientiousness and neuroticism, and the social paragraph on extraversion and agreeableness. The result reads as a believable person, not a list of scores.
3. **Prime the agent.** The persona becomes the agent's system prompt. The model, provider and temperature are configurable, so the same archetype can be tested across models.
4. **Measure it twice.**
   - **Questionnaire:** the agent answers each item in its own words. Each answer is embedded and compared with "strongly disagree" and "strongly agree" anchor statements (Semantic Similarity Rating), which gives a continuous trait score.
   - **Games:** the agent faces scenes and choices (cooperate or defect, pick a class and companion, how to answer a dilemma) and must return a **structured decision with its reasoning**. Every choice, the reasoning, token use and cost are logged.
5. **Compare** the measured profile and the in-game behaviour with the predicted profile, across repeated runs and different models.

---

## Expected outcomes

- **More accurate, more engaging assessments:** game-based assessments whose data quality matches or beats the questionnaire they replace.
- **A scalable model** for turning assessments into games across **education and recruitment**.
- **Reusable measurement tools** for LLM psychometrics: SSR scoring, MCTS anchor optimisation and the cross-validation workflow.
- **A research paper** (in preparation).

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
