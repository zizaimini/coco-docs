# 002 — Price Timestamp Standard

**Status:** approved
**Date:** 2026-03-03

## Context

On-chain transactions have multiple associated timestamps: block timestamp (when mined), confirmation time (when finalized), and data-fetch time (when our system polled the API). For valuing assets at transaction time, the choice of timestamp affects consistency across wallets and sync schedules.

## Decision

Use **block timestamp** as the canonical time reference for all price lookups. Fetch the corresponding price from CoinGecko at the block timestamp, not at fetch time.

## Rationale

- Block timestamp is objective, deterministic, and chain-native
- Using fetch time would cause the same transaction to be valued differently depending on when it was synced — breaking auditability
- Block timestamp aligns with standard accounting practice of "rate at date of transaction"

## Consequences

- Price lookups must be historical (not real-time spot) — CoinGecko's `/coins/{id}/history` endpoint handles this
- Slight latency in historical price availability is acceptable
- Edge case: block timestamps can occasionally be manipulated by miners/validators — treat as known limitation for MVP
