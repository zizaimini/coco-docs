# 001 — AI is a Copilot, Not an Autopilot

**Status:** approved
**Date:** 2026-03-03

## Context

When designing an AI-assisted accounting system for on-chain transactions, a key architectural question is how much authority the AI should have. Fully automated entry posting would reduce operator workload, but financial records require auditability, human accountability, and low error tolerance.

## Decision

AI generates classification suggestions and journal recommendations with confidence scores and explanations. All suggestions require explicit human confirmation before a journal entry is posted. AI cannot post, modify, or delete confirmed entries autonomously.

## Rationale

- Financial systems require an audit trail with a named human approver
- AI models can hallucinate; a wrong journal entry is significantly harder to unwind than a delayed one
- Regulators and auditors expect human sign-off on accounting decisions
- The productivity gain from AI suggestions is high even without autonomous posting

## Consequences

- Operators must review AI suggestions before entries are posted — adds a step but ensures accuracy
- The system must support a clear "AI suggested → human confirmed" state transition
- AI output must be structured JSON (not free-form text) to make review efficient
