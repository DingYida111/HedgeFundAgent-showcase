# Architecture Notes

This document summarizes the public, non-sensitive architecture of HedgeFundAgent.

## System Layers

### 1. Research UI

The UI is designed as a research workbench rather than a single chat page. It contains surfaces for:

- Research dialogue
- Market and sector views
- Screening workflows
- Portfolio analysis
- Factor and backtest results
- Admin analytics and feedback review

### 2. API Layer

The backend exposes modular endpoints for separate research workflows:

- Chat and orchestration
- Market data and indicators
- Screening
- Portfolio analysis
- Factor analysis
- Reports and knowledge retrieval
- Admin analytics
- Meeting notes and async jobs

### 3. Orchestration Layer

A CIO-style orchestrator routes questions to specialized perspectives. This design avoids asking a single generic model to handle every investment task directly.

The orchestrator decides:

- Which data tools are needed
- Which specialist perspectives should respond
- Whether a response needs risk checks
- How to merge conclusions into one answer

### 4. Data and Knowledge Layer

The system connects structured and unstructured research inputs:

- Market data cache
- Technical indicators
- Sector and instrument metadata
- Factor and rotation backtest outputs
- Research documents and knowledge-base retrieval
- User feedback and analytics events

## Reliability Principles

Investment research systems are vulnerable to confident but unverifiable outputs. HedgeFundAgent is designed around a few reliability principles:

- Prefer structured tool calls over unsupported model memory.
- Surface data readiness instead of silently producing results.
- Keep logs and feedback for later review.
- Treat AI-generated investment commentary as a draft that needs verification.
- Use backtests and factors as research evidence, not as standalone truth.

## Finance-Specific AI Boundaries

AI can help summarize, classify, retrieve, draft, and inspect. It should not directly bypass:

- Out-of-sample validation
- Transaction cost assumptions
- Capacity checks
- Risk exposure analysis
- Compliance and review workflows

This boundary is the main product lesson behind the project.
