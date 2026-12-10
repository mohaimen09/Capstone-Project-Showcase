# Enquiro — Multi-Agent AI Research Platform

> **From a raw research idea to an exportable academic paper draft, guided by a team of specialized AI agents.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-enquiro--gilt.vercel.app-00c8ff?style=for-the-badge)](https://enquiro-gilt.vercel.app)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

> **Note:** The source code is not public. This repository is a project overview and documentation showcase for our Senior Design Capstone (CSE499A/B) at North South University.

![Enquiro landing page](assets/screenshots/01-landing-page.png)

---

## Table of Contents

- [Overview](#overview)
- [Key Numbers](#key-numbers)
- [System Overview](#system-overview)
- [Three-Phase Research Pipeline](#three-phase-research-pipeline)
- [Live Agent Logs](#live-agent-logs)
- [Research Studio](#research-studio)
- [Standalone Tools](#standalone-tools)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Access Control](#access-control)
- [Limitations](#limitations)
- [Authors](#authors)
- [Supervisor](#supervisor)

---

## Overview

Enquiro is a multi-user web platform that guides researchers and students from a raw research idea to a complete, exportable academic paper draft. A pipeline of specialized AI agents, built on LangGraph, handles each step: topic selection, literature sourcing, methodology planning and paper writing. Users stay in control at every checkpoint, while the agents do the heavy lifting.

Beyond the main pipeline, Enquiro includes a **Research Studio** for working with saved papers (source-grounded chat, AI podcasts, structured debates and narrated video explainers) and a set of **standalone tools** for common research tasks.

The whole system was built and deployed using free tiers (Vercel, Fly.io, Supabase, Groq, Cerebras, Gemini).

---

## Key Numbers

| | |
|---|---|
| **20+** specialized AI agents | **7** compiled LangGraph pipelines (StateGraphs) |
| **62+** REST API endpoints | **12+** database tables with Row-Level Security |
| **3** LLM providers in a fallback chain | **~2.5M** tokens/day of inference capacity |

---

## System Overview

The diagram below shows the full system: the main three-phase research pipeline, the Research Studio pipeline, and the external services they use.

![Enquiro system and pipeline overview](assets/diagrams/system-pipeline-overview.png)

---

## Three-Phase Research Pipeline

Every step has a **Regenerate** checkpoint with optional feedback. Outputs are saved as versioned artifacts, so users can return days later and continue their work.

<details>
<summary><b>View the detailed three-phase pipeline diagram</b></summary>
<br>

![Three-phase research pipeline](assets/diagrams/three-phase-pipeline.jpg)

</details>

### Phase 1 — Topic Discovery

The user submits a raw research idea. Four agents then debate the topic:

- **TopicProposer** generates 8 candidate topics, runs a parallel novelty search (OpenAlex, Semantic Scholar, Tavily) and keeps the 5 most novel and distinct ones.
- **TopicCritic** scores each candidate on novelty, feasibility, specificity, impact and methodology fit.
- **TopicChallenger** plays devil's advocate: it finds weaknesses in the top pick and argues for the runner-up.
- **TopicJudge** weighs the Critic against the Challenger and locks in a final recommendation with reasoning.

The user reviews all five candidates and accepts one. **OutlineWriter** then builds a full paper outline (6 sections, research questions, expected contributions and keywords).

| Scored topic candidates | Generated outline |
|---|---|
| ![Phase 1 topic candidates](assets/screenshots/02-phase1-topic-candidates.png) | ![Phase 1 outline](assets/screenshots/03-phase1-outline.png) |
| Five candidates ranked by score, with the "Highest Rank" and "Judge's Pick" badges. | The accepted topic turned into a structured outline, with a feedback box to regenerate it. |

### Phase 2 — Research Planning

Phase 2 runs three sub-pipelines in sequence:

1. **Approach Selection:** The user sets research constraints (level, time budget, data availability, lab and participant access). **ApproachRecommender** suggests methodology options. Then an **ApproachPanel** of three independent panelists (Pragmatist, Academician, TopicExpert) votes, and **ApproachArbiter** delivers the final recommendation with a rationale.
2. **Source Discovery:** **SourceScout** and **SourceReconciler** search OpenAlex, Semantic Scholar and Crossref in parallel for real papers with DOIs, remove duplicates, score relevance and assign BibTeX keys. **EvidencePlanner** groups the strongest papers by theme into an evidence pack.
3. **Methodology Writing:** **MethodologyWriter** produces a full research plan: timeline, risk assessment, required datasets and tools, and concrete next actions.

| Constraints and refined problem statement | Suggested titles and recommended approach |
|---|---|
| ![Phase 2 constraints and approach](assets/screenshots/04-phase2-constraints-approach.png) | ![Phase 2 titles and methodology](assets/screenshots/05-phase2-titles-methodology.png) |
| User constraints, the refined problem statement and research questions. | Suggested titles, the recommended approach with its effort level, and alternatives with trade-offs. |

### Phase 3 — Writing and Export

- **VisualizeAgent** creates charts from the user's findings (matplotlib).
- **SectionWriter** writes all six paper sections in order, streamed live to the browser.
- **SectionReviewer** scores the Introduction and Methodology from 1 to 10. If a score is below 7, **SectionReviser** rewrites the section to fix the flagged issues.
- The final draft can be exported as **PDF**, **Word (.docx)** or **LaTeX** (Generic, IEEE or ACM templates, as a ZIP ready for Overleaf).

<p align="center">
  <img src="assets/screenshots/09-phase3-export.png" alt="Phase 3 export options" width="650">
  <br><em>Export options: format (LaTeX ZIP, PDF, Word) and LaTeX template.</em>
</p>

---

## Live Agent Logs

While a pipeline runs, every agent streams its progress to the **Agent Logs** panel in real time using Server-Sent Events (SSE). Users can see each agent start, think, propose candidates and give evaluations as they happen.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/06-agent-logs-proposer.png" alt="TopicProposer starting" width="230"></td>
    <td align="center"><img src="assets/screenshots/07-agent-logs-candidates.png" alt="TopicProposer candidates" width="230"></td>
    <td align="center"><img src="assets/screenshots/08-agent-logs-critic.png" alt="TopicCritic evaluation" width="230"></td>
  </tr>
  <tr>
    <td align="center"><em>TopicProposer receives the idea</em></td>
    <td align="center"><em>Candidate topics stream in</em></td>
    <td align="center"><em>TopicCritic scores each candidate</em></td>
  </tr>
</table>

---

## Research Studio

The Research Studio is a workspace built around a user's own paper collection. Users add papers (via Paper Finder, DOI/URL or PDF upload) and can then:

| Feature | Description |
|---|---|
| **Chat with Sources** | Q&A grounded in saved papers, with traceable citations |
| **AI Podcast** | Host, Expert and Skeptic discuss the papers; full script plus downloadable audio (5-agent pipeline) |
| **AI Debate** | Agents argue for and against a research proposition using saved sources and real-time Tavily evidence; a moderator delivers a verdict with audio (6-agent pipeline) |
| **Paper to Video** | Any paper turned into a narrated, scene-by-scene explainer video in MP4 format (9-node pipeline) |

![Research Studio](assets/screenshots/10-research-studio.png)

**AI Debate example:** *"Large language models are ready to replace doctors for consultation."*

| Debate transcript with cited sources | Verdict, open questions and debate audio |
|---|---|
| ![AI Debate transcript](assets/screenshots/11-ai-debate-transcript.png) | ![AI Debate verdict](assets/screenshots/12-ai-debate-verdict.png) |

<details>
<summary><b>View the Research Studio workflow diagram</b></summary>
<br>

![Research Studio workflow](assets/diagrams/research-studio-workflow.png)

</details>

---

## Standalone Tools

| Tool | Description |
|---|---|
| Paper Finder | Multi-agent parallel search across OpenAlex and Semantic Scholar, with DOI verification and open-access links |
| Research Chat | Conversational academic search with cited answers |
| Paper Summarizer | Structured summary from a DOI, URL or uploaded PDF |
| BibTeX Exporter | Citation-ready `.bib` files from verified paper metadata |
| Literature Review Writer | Full literature review section from a topic query, streamed live (Researcher tier) |
| Reverse Reference Finder | Resolves a paper's references against academic databases using a 6-phase parallel pipeline (Beta, Researcher tier) |

Together with the Research Studio, these make up Enquiro's seven standalone tools.

---

## Architecture

The React frontend talks to a FastAPI backend over REST, and receives live agent logs over SSE. LangGraph agents call the LLM providers and the academic APIs. Long media jobs (audio and video) are handed off to GitHub Actions and stored in Cloudflare R2.

![Frontend–backend architecture](assets/diagrams/frontend-backend-architecture.jpg)

**LLM fallback chain:** Groq Llama 3.3 70B (primary, 5-key rotation) → Cerebras Llama 3.3 70B → Google Gemini 2.0 Flash, for about 2.5M tokens/day in total.

<details>
<summary><b>View the deployment architecture</b></summary>
<br>

![Deployment architecture](assets/diagrams/deployment-architecture.png)

- **Frontend:** Vercel (global CDN, React SPA build)
- **Backend:** Fly.io, Singapore region (Docker, FastAPI + Uvicorn; API keys injected as Fly secrets at runtime)
- **Database and auth:** Supabase, Singapore (PostgreSQL with Row-Level Security; email verification and JWT sessions)
- **Media rendering:** GitHub Actions workflows (Pillow + ffmpeg for MP4 video, Kokoro TTS for MP3 audio)
- **Storage:** Cloudflare R2 (video and audio files)
- **Email:** Resend (transactional and verification emails)

</details>

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, native EventSource (SSE) |
| Backend | Python, FastAPI, LangGraph, LangChain, asyncio |
| Database | Supabase (PostgreSQL + Auth + Row-Level Security) |
| LLM inference | Groq, Cerebras, Google Gemini |
| Academic data | OpenAlex, Semantic Scholar, Crossref, Unpaywall, arXiv, ar5iv |
| Web and image search | Tavily, Wikimedia Commons, Openverse |
| Data and documents | pypdf, NumPy, pandas, matplotlib |
| Media | Kokoro TTS, ffmpeg, Pillow |
| Storage | Cloudflare R2 |
| Hosting | Vercel (frontend), Fly.io (backend), Supabase (database) |
| Async rendering | GitHub Actions |

---

## Access Control

- Email/password signup with email verification
- Admin approval gate before account activation
- Two tiers: Basic and Researcher (Researcher unlocks advanced tools)
- Per-user quotas for LLM-heavy features (pipeline runs, animations, studio projects and debates)
- Admin panel for user approval, tier control and quota adjustment

---

## Limitations

- Generated papers are drafts, not submission-ready papers. Exported papers include a disclaimer block noting simulated results, which should be removed only after the results are replaced with real data.
- Output quality depends on the LLMs and on the free-tier limits of the providers.

---

## Authors

- **Mohaimen Al Mamun**
- **Samir Mahmud**
- **Syed Tashriful Alam**

**Affiliation:**  
Department of Electrical and Computer Engineering (ECE)  
North South University, Dhaka, Bangladesh

---

## Supervisor

**Dr. Mohammad Ashrafuzzaman Khan**  
Associate Professor  
Department of Electrical and Computer Engineering (ECE)  
North South University, Dhaka, Bangladesh
