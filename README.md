# Coco Docs

This repository contains all product, technical, and decision documents for Coco projects.

## Structure

| Directory | Purpose |
|-----------|---------|
| [`prd/`](./prd/) | Product Requirements Documents — feature specs, user stories, acceptance criteria |
| [`tech/`](./tech/) | Technical documentation — architecture, database schema, API specs, infrastructure |
| [`decisions/`](./decisions/) | Architectural Decision Records (ADR) — key choices, rationale, and consequences |
| [`research/`](./research/) | Research notes, competitive analysis, user insights |

## Document Status

Documents progress through these states:

- `draft` — being written, not yet reviewed
- `in-review` — sent for review, awaiting feedback
- `approved` — reviewed and confirmed
- `superseded` — replaced by a newer document

## ADR Format

Each decision in `decisions/` follows this structure:

```
# NNN — Title

**Status:** draft | approved | superseded
**Date:** YYYY-MM-DD

## Context
What situation prompted this decision?

## Decision
What was decided?

## Rationale
Why was this the right choice?

## Consequences
What are the trade-offs or follow-on implications?
```

## Current Projects

- [AI Finance System](./prd/ai-finance-system-mvp.md) — AI-assisted blockchain accounting platform
