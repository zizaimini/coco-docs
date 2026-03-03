# PRD — AI Finance System MVP

**Status:** draft
**Date:** 2026-03-03
**Author:** 自在
**Reviewer:** —

---

## 1. Background & Goal

Blockchain-native teams and individuals face a growing problem: on-chain transactions are objective facts, but assigning financial meaning to them (classification, accounting treatment, reconciliation) requires significant manual effort and domain expertise.

The goal of this MVP is to build an **AI-assisted accounting system** — not a fully automated one. Humans remain the final decision-makers. The system handles data collection, normalization, and AI-generated suggestions; accountants/operators confirm and post entries.

**Core principle:** AI is a copilot, not an autopilot.

---

## 2. Target Users

- Blockchain-native companies with treasury operations
- DAOs with on-chain fund management
- Individual crypto investors who need clean financial records

---

## 3. MVP Scope

### In Scope

- Wallet address management (add, label, select chain)
- Transaction fetching (historical + incremental sync)
- Balance snapshots
- Transaction normalization (unified schema across chains)
- Rule-based transaction classification
- AI classification and accounting suggestions for unmatched transactions
- Human review workflow
- Journal entry generation after confirmation

### Out of Scope (v1)

- Multi-entity / multi-ledger
- Full financial report generation
- Automated tax treatment
- Automated reconciliation close
- Self-hosted blockchain nodes or indexers
- Multi-currency accounting policy engine
- User-configurable AI agent workflows

---

## 4. Official Transaction Type System

| Type | Description |
|------|-------------|
| `transfer_in` | Received tokens from external address |
| `transfer_out` | Sent tokens to external address |
| `swap` | Token exchange (DEX or CEX) |
| `fee` | Platform or protocol fee |
| `gas_fee` | Network gas cost |
| `staking` | Assets locked for staking |
| `staking_reward` | Reward received from staking |
| `bridge` | Cross-chain asset transfer |
| `deposit` | Asset deposited to protocol |
| `withdraw` | Asset withdrawn from protocol |
| `internal_transfer` | Movement between owned wallets |

---

## 5. Accounting Event Model

| Transaction Type | Accounting Treatment |
|-----------------|---------------------|
| `transfer_in` | Asset increase |
| `transfer_out` | Asset decrease |
| `swap` | Asset decrease (sold) + Asset increase (bought) + Fee expense |
| `gas_fee` | Expense |
| `fee` | Expense |
| `staking` | Asset reclassification (liquid → staked) |
| `staking_reward` | Revenue (mark-to-market at receipt) |
| `bridge` | Asset reclassification (chain A → chain B) |
| `deposit` | Asset reclassification (wallet → protocol) |
| `withdraw` | Asset reclassification (protocol → wallet) |
| `internal_transfer` | No P&L impact; balance transfer between owned accounts |

---

## 6. Review State Machine

```
raw_fetched → normalized → ai_suggested → human_confirmed → journal_posted
```

| State | Description |
|-------|-------------|
| `raw_fetched` | Raw chain data stored, no processing done |
| `normalized` | Converted to unified schema |
| `ai_suggested` | AI has produced a classification and journal suggestion |
| `human_confirmed` | Operator has reviewed and approved the suggestion (possibly modified) |
| `journal_posted` | Accounting entry finalized and written to journal |

---

## 7. AI Role & Boundaries

AI is permitted to:
- Suggest transaction type classification
- Suggest accounting treatment (debit/credit accounts)
- Split one on-chain transaction into multiple accounting events
- Provide confidence score and explanation
- Flag anomalies or reconciliation warnings

AI is NOT permitted to:
- Post journal entries without human confirmation
- Modify confirmed entries
- Access or modify wallet signing keys

---

## 8. AI Output Schema (strict JSON)

```json
{
  "transaction_type": "swap",
  "confidence": 0.94,
  "reason": "Transaction involves two token transfer events in opposite directions within a single tx hash, consistent with DEX swap pattern.",
  "journal_suggestion": [
    {
      "line": 1,
      "account": "Digital Assets — ETH",
      "direction": "credit",
      "amount": "1.5",
      "token": "ETH",
      "usd_value": "4521.00"
    },
    {
      "line": 2,
      "account": "Digital Assets — USDC",
      "direction": "debit",
      "amount": "4500.00",
      "token": "USDC",
      "usd_value": "4500.00"
    },
    {
      "line": 3,
      "account": "Transaction Fees",
      "direction": "debit",
      "amount": "0.002",
      "token": "ETH",
      "usd_value": "6.03"
    }
  ],
  "needs_human_review": true,
  "review_reason": "Swap amounts imply a price of $3014/ETH which differs >1% from reference price. Please verify."
}
```

---

## 9. Supported Chains (MVP)

| Chain | Explorer API |
|-------|-------------|
| Ethereum | Alchemy |
| Base | Alchemy |
| Arbitrum | Alchemy |
| Polygon | Alchemy |
| Solana | Alchemy |

---

## 10. Minimum Feature Modules

| Module | Description |
|--------|-------------|
| Wallet Management | Add wallet address, select chain, assign label |
| Transaction Fetch | Pull history + incremental sync, deduplicate, store raw |
| Balance Snapshot | Pull current balances (native + tokens), scheduled snapshots |
| Normalization | Unify chain-specific formats into standard schema |
| AI Classification | Classify unmatched txns, generate structured journal suggestion |
| Review Console | List pending items, view raw + AI suggestion, confirm or modify, post journal |

---

## 11. Technical Stack

| Layer | Tool |
|-------|------|
| Frontend | Next.js + Tailwind CSS |
| Hosting | Vercel (Hobby — free) |
| Database + Auth | Supabase (Free tier → Pro $25/mo) |
| Chain Data | Alchemy (Free 30M CU/mo) |
| Price Data | CoinGecko Demo API (free, 10K calls/mo) |
| AI | OpenAI API (pay-per-token) |
| Cron / Background | Supabase Edge Functions Cron or Vercel Cron |

---

## 12. Development Timeline (MVP)

**Week 1**
- Project init, auth, wallet management
- Transaction fetch + raw storage
- Balance snapshots

**Week 2**
- Normalization layer
- Rule engine (known patterns)
- AI classification + structured output

**Week 3**
- Review console UI
- Journal generation
- Basic dashboard + error log

---

## 13. Open Questions

- [ ] Price timestamp standard: use block timestamp or fetch time? *(Recommended: block timestamp)*
- [ ] Which accounting standard to target: IFRS, US GAAP, or agnostic?
- [ ] Staking rewards: accrue daily or recognize on receipt?
- [ ] Internal transfer detection: rule-based (owned address list) or AI-assisted?
