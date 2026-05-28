# HedgeFundAgent Showcase

AI-powered private fund research workflow platform.

This is a sanitized public showcase repository for interview and portfolio review. It describes the product architecture, research workflow, and engineering decisions behind HedgeFundAgent without exposing production code, credentials, logs, databases, or private deployment details.

## Positioning

HedgeFundAgent is an AI research workbench for investment analysis. It is not designed as an automatic trading decision maker. Its purpose is to help researchers organize market information, query structured data, retrieve research documents, run analytical workflows, and keep the research process more traceable.

The core idea is:

> AI should improve research throughput and workflow quality, while investment conclusions still need structured data checks, out-of-sample validation, cost assumptions, risk controls, and human review.

## Why I Built It

I wanted to explore how AI agents can fit into a professional investment workflow without becoming an unverified black box.

The project focuses on four questions:

- How can multiple research perspectives be coordinated instead of relying on one generic chatbot?
- How can real-time data, technical indicators, factor analysis, and document retrieval be connected in one workflow?
- How can AI outputs be constrained by data readiness, risk checks, and feedback loops?
- How can a research system preserve enough context for review, iteration, and auditability?

## Core Capabilities

- Multi-agent research orchestration
- A-share market analysis and screening
- Value, growth, macro, and risk-control perspectives
- Market data cache and technical indicator APIs
- Portfolio analysis and optimization surface
- ETF rotation and factor backtest workflow
- Research document and knowledge-base retrieval
- Meeting note ingestion and summarization workflow
- Admin analytics and feedback loop

## High-Level Architecture

```mermaid
flowchart LR
    User[Researcher / Portfolio Manager]

    subgraph Workbench[Research Workbench]
      UI[Next.js Research UI]
      API[FastAPI Backend]
      CIO[CIO Orchestrator]
    end

    subgraph Agents[Specialized Agents]
      Value[Value Research]
      Growth[Growth Research]
      Risk[Risk Control]
      Macro[Macro Cycle]
      Quant[Quant / Factor Analysis]
    end

    subgraph Data[Data and Knowledge Layer]
      Market[Market Data Cache]
      Indicators[Technical Indicators]
      Factors[Factor Backtest]
      KB[Knowledge Retrieval]
      Feedback[Analytics and Feedback]
    end

    User --> UI
    UI --> API
    API --> CIO
    CIO --> Value
    CIO --> Growth
    CIO --> Risk
    CIO --> Macro
    CIO --> Quant
    CIO --> Data
```

## Research Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Workbench UI
    participant API as API Layer
    participant CIO as CIO Orchestrator
    participant D as Data / Knowledge Tools
    participant A as Specialist Agents

    U->>UI: Ask a research question
    UI->>API: Submit request
    API->>CIO: Route and plan workflow
    CIO->>D: Check market data / documents / factors
    CIO->>A: Request specialist perspectives
    A-->>CIO: Return structured analysis
    D-->>CIO: Return data evidence
    CIO-->>API: Merge conclusion and risk notes
    API-->>UI: Stream result and diagnostics
```

## Engineering Highlights

- Backend: FastAPI service with modular APIs for market data, screening, portfolio, factor analysis, reports, and admin analytics.
- Frontend: Next.js research workbench with dashboard-style surfaces rather than a plain chat-only UI.
- Storage: SQLite-first local development, with optional production database support.
- Workflow: Streaming responses, async task handling, cache readiness checks, and exportable research artifacts.
- Validation: Regression checks for screening, analytics, knowledge retrieval, and factor-related workflows.

## Quant and Risk Design Principles

The system intentionally treats AI as an assistant, not as the final investment authority.

Important safeguards:

- Avoid relying on in-sample backtest results only.
- Separate training, validation, and final evaluation periods.
- Check for look-ahead bias in market and fundamental data.
- Distinguish model confidence from tradable edge.
- Evaluate transaction costs, turnover, capacity, and risk exposures.
- Preserve research traces so results can be reviewed later.

## What This Project Demonstrates

- Ability to build a full-stack AI research platform.
- Understanding of investment research workflows beyond simple chat interfaces.
- Practical sense of data readiness, factor validation, and risk-control constraints.
- Engineering habits around modular APIs, async jobs, analytics, and deployment.
- A restrained view of AI in finance: useful for workflow acceleration, but not a substitute for verification.

## Interview Talking Point

The best way to describe this project:

> HedgeFundAgent is my attempt to put AI into a private-fund-style research workflow. The goal is not to let AI directly make trading decisions, but to connect research dialogue, market data, knowledge retrieval, factor analysis, portfolio review, and feedback logging into one system. What I learned is that AI products in finance need workflow discipline: data readiness, sample-out validation, traceability, and risk checks matter as much as model output quality.

## Repository Scope

This public repository is intentionally documentation-only. The private implementation contains application code and deployment configuration that are not included here.

No API keys, environment files, databases, logs, private datasets, or production scripts are included.
