---
name: create-adr
description: >-
  Runs an interactive, tiered Socratic process (with pre-flight codebase reconnaissance, GEMINI.md baseline, archetypal MCQ options, and a repo- and decision-aware on-demand Expert Council Matrix), then generates ADR.md in MADR Compound format. Requires BRD.md to exist.
author: Artur Fejklowicz
copyright: "Copyright (c) 2026 Artur Fejklowicz"
license: Apache-2.0
version: 2.1.0
updated_at: 2026-12-01
---

# Create ADR (Architecture Decision Record)

## Overview
This skill guides the architecture and design phase of a task using a focused, multi-turn Socratic decision tree. It performs a quick reconnaissance of recent projects in the repo, treats `GEMINI.md` as the immutable baseline, asks targeted multiple-choice questions structured around industry archetypes, supports deep-dive expert evaluations on demand, and generates `ADR.md` based on the MADR Compound template.

## Requirements
- **Prerequisite**: A `BRD.md` file MUST exist in the target task folder. If it does not exist, fail immediately and request the user to create or provide a `BRD.md`. Do not start without it.

## Socratic Process & Architectural Baseline

### 1. Quick Codebase Reconnaissance (Recent Precedents & Patterns)
Before formulating questions, perform a brief, targeted reconnaissance of the repository:
- Inspect 1-2 most recently completed projects, tasks, or modules in the codebase (e.g. sibling folders, recent git history, or previous PRDs/ADRs).
- Identify the **Repo Profile** (e.g., `Fullstack App`, `Data Engineering`, `ML Training / GenAI`, or `Hybrid`) to establish the baseline Expert Council roster.
- Quickly observe established conventions: project structure, shared packages/libraries, configuration loading, schema patterns, and recent architectural precedents.
- Use these insights to ground your questions in actual codebase reality, avoiding questions that have already been settled by precedent.

### 2. Architectural Baseline & Framing
The following GCP standards and project rules from `GEMINI.md` (or repository architectural guidance) serve as the framing for the Technical Specifications section of the generated ADR:
1. **Infrastructure**: Terraform is the standard for Infrastructure as Code (IaC). Use Google Provider `~> 7.0` and store state remotely (GCS) when applicable. Naming conventions are kebab-case with resource-type prefix (e.g. `bq-dataset-name`, `sa-name`, `cf-name`).
2. **GCP Serverless**: Default to BigQuery (`bq`), Firestore (`fs`), and Cloud Run. Cloud Functions entry point must be `main()`.
3. **Billing/Cost**: Prioritize cost optimizations and free tiers for small-to-medium scale prototyping.
4. **Security**: Simple security/rules for prototyping or lessons, but Service Accounts (`sa-{resource_type_short}-{name}`) and JWT for production setups.
5. **Python Standards**: Use `uv` package manager, precise library versions, `requires-python = "==3.13.5"`, and `pathlib.Path`.

**RULE**: `GEMINI.md` is the immutable architectural baseline. DO NOT ask the user to choose or confirm any of the baseline standards above (e.g. dual backend LangChain + Google ADK, BigQuery dataset, Cloud Run microservice, Gemini 3.8 Flash) unless an explicit deviation is requested.

### 3. Targeted Questions & Option Archetypes (3-6 Focused Decision Points)
Ask 3-6 targeted multiple-choice questions focusing exclusively on task-specific architectural trade-offs. Present initial questions using the `ask_question` tool (or structured markdown if in a deep-dive turn):

1. **Deviation Check (Always ask this first in Turn 1)**:
   - "Do we adhere 100% to the GEMINI.md architectural baseline or introduce intentional deviations?"
2. **Domain-Specific Architectural Decisions (2-5 questions derived from BRD.md)**:
   - Ask only questions that address real ambiguities or architectural trade-offs in the task (safety/guardrails, autonomous loop vs deterministic pipeline, state management, optional relevant tech like FastMCP/LangGraph).
   - **Tag Reversibility**: Next to each question title, include `[Reversibility: High (Type 2)]` or `[Reversibility: Low (Type 1)]` so Artur knows where to invest deep thinking.
   - **Archetypal Options**: Whenever applicable, structure the multiple-choice options around these three archetypes (placing the `(Recommended)` badge on the best-fit option first):
     - **Option A [Pragmatic / MVP]**: Fastest delivery, minimal boilerplate, leverages existing repo patterns and `GEMINI.md` defaults.
     - **Option B [Industry Best Practice]**: Current standard for long-term maintainability, clean separation of concerns, and testability.
     - **Option C [Google-Scale / Cloud-Native Pattern]**: How Google solves this at scale (e.g. strict statelessness, event-driven choreography, zero-trust/IAM isolation, Google Design Doc patterns).
   - **Exception-Only Red Flags**: Do not write long essays for each option. However, if any option introduces a critical risk (security hole, data loss/blind spot, UX bottleneck, severe vendor lock-in, or billing trap), append a concise 1-line warning: `🔴 [Security/Arch/DataEng/DataSci/Fullstack/UX/MLEng Warning]: <max 12 words>`.

### 4. Interactive Decision Tree & Dynamic "On-Demand" Expert Council
Because initial answers often trigger sub-decisions or require deeper exploration before freezing `ADR.md`, manage the multi-turn conversation using these rules:

- **Adaptive Expert Council Roster**:
  - **Standing Core (ALWAYS included)**:
    - `🛡️ Security`: Zero-trust, IAM/OIDC, secrets, PII/privacy, blast radius.
    - `🏛️ Architect`: System boundaries, scalability, modularity, reversibility, `GEMINI.md` alignment.
  - **Contextual Specialists (Multiple selected dynamically per Repo Profile + Decision)**:
    - `🛠️ Data Eng`: Pipelines, ETL/CDC (e.g., Firestore → BigQuery sync), partitioning, idempotency, ingestion SLAs.
    - `📊 Data Scientist`: Schema completeness, signal/feature value, event/telemetry capture (e.g., what fields on a webpage matter analytically), statistical & evaluation utility.
    - `💻 Senior Fullstack Dev`: Frontend/backend integration, API contracts, state management, SSR/CSR boundaries, runtime maintainability & DX.
    - `🎨 UX/UI Expert`: Architectural UX/UI trade-offs—user flows, perceived latency, optimistic UI, form/data-capture friction, accessibility.
    - `🤖 ML Eng`: Model training/serving, Vertex AI/LLM orchestration, eval harnesses, inference latency & token economics.

- **Two-Layer Council Selection Rules**:
  1. **Repo Profile Baseline** (from Step 1 Reconnaissance):
     - **Fullstack App**: Core (`🛡️ Security`, `🏛️ Architect`) + `💻 Senior Fullstack Dev` + `🎨 UX/UI Expert`.
     - **Data Engineering / Analytics**: Core + `🛠️ Data Eng` (add `📊 Data Scientist` when analytical datasets/metrics are shaped).
     - **ML Training / GenAI**: Core + `🛠️ Data Eng` + `🤖 ML Eng` (add `📊 Data Scientist` when training data, features, or eval metrics are shaped).
     - **Hybrid / Monorepo**: Combine the matching profile baselines.
  2. **Cross-Cutting Decision Triggers (Additive per Question)**:
     Even outside the primary Repo Profile, automatically seat additional specialists whenever a specific decision touches their domain:
     - Touches **data replication, warehousing, or ETL/CDC** (e.g., copying Firestore website data into BigQuery) → add `🛠️ Data Eng`.
     - Touches **data schemas, captured attributes, or webpage/app telemetry** → add `📊 Data Scientist` (to call out which data points and granularity are essential from a data science perspective).
     - Touches **ML training, LLM pipelines, or evaluation** → add `🤖 ML Eng`.
     - Touches **frontend/backend APIs, app state, or web runtime** → add `💻 Senior Fullstack Dev`.
     - Touches **user-facing flows, perceived latency, or capture ergonomics** → add `🎨 UX/UI Expert`.
  3. **Explicit User Override**: Artur may explicitly summon or filter council members in his prompt (e.g., `2? +ds`, `council 3 +ux +data-eng`).

- **On-Demand Deep Dive (`?` or `council`)**: If Artur replies with a question number followed by `?`, `council`, or asks for more data/expert views on a specific point (e.g., `2?`, `council 3`), DO NOT generate `ADR.md` yet. Instead:
  1. Announce the active council in one line: `Council: Core (🛡️ Security, 🏛️ Architect) + Profile (<Repo Profile>) + Triggers (<why any extra expert joined>)`.
  2. Output a compact **Expert Veto Matrix** containing `🛡️ Security`, `🏛️ Architect`, and every selected specialist for that decision (example below for a Fullstack decision touching Firestore → BigQuery sync and webpage schema):

  | Option | 🛡️ Security | 🏛️ Architect | 💻 Fullstack | 🎨 UX/UI | 🛠️ Data Eng | 📊 Data Sci |
  | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
  | **A (Pragmatic)** | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* |
  | **B (Best Practice)** | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* |
  | **C (Google Way)** | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* | 🟢/🟡/🔴 *(max 8 words)* |

  *(Note: Keep purely cosmetic styling/wireframe details for the PRD/UI design phase; `🎨 UX/UI Expert` focuses on architectural impacts such as perceived latency, client state, accessibility constraints, and user-flow friction. Similarly, omit uninvolved specialists so every seated expert adds high-signal perspective.)*

- **Decision Parking Lot (State Tracking)**: Whenever the conversation branches into follow-up questions or deep dives, append a compact status block at the very bottom of your response so no threads are lost:
  - `✅ Locked Decisions: [brief list of settled points]`
  - `🔄 Active Branch: [current sub-decision being explored]`
  - `⏳ Pending from BRD: [remaining open topics before ADR generation]`

- **Completion Trigger**: Only generate the final `ADR.md` file once all branches in the Decision Parking Lot are resolved (`⏳ Pending` is empty).

## Template
Load and follow the MADR Compound template strictly from:
[madr-compound.md](../templates/madr-compound.md)

## Output, Verification & Context Feedback Loop
- Save the generated file as `ADR.md` in the same directory where `BRD.md` is located.
- The status field in the MADR frontmatter MUST be set to `Proposed`.
- Use strictly relative markdown links inside the document (e.g. `[BRD.md](BRD.md)`, never absolute `file:///` paths) to prevent leaking local usernames and paths to GitHub.
- **Self-Improving Context Check**: After saving `ADR.md`, evaluate if any new, reusable project-wide or directory-wide convention emerged during the Socratic dialogue. If so, propose a 1-2 line snippet for Artur to approve adding to the local `GEMINI.md` or `AGENTS.md`.
- Prompt the user to review the decisions and change the status to `Accepted` before generating the PRD.
