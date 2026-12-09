# $KICKS — The Native Token of the Kick Ecosystem

**Official Development Announcement — Phase 1: Devnet Testing**

**Testing Treasury (Devnet):** `634TAmoSTeUJ49sEZFfnoo34UcUP6AVL8uCM4sXkick`

> All $KICKS transactions during this phase occur exclusively on **Solana Devnet**. Devnet tokens have zero value and exist for testing only.

---

## Table of Contents

1. [The Vision](#the-vision)
2. [Why Solana?](#why-solana)
3. [Architecture Overview](#architecture-overview)
4. [Token Design](#token-design)
5. [Core Use Cases](#core-use-cases)
6. [Rollout Plan](#rollout-plan)
7. [Security & Program Audits](#security--program-audits)
8. [Technical Specifications Summary](#technical-specifications-summary)
9. [FAQ](#faq)
10. [Community & Feedback](#community--feedback)

---

## The Vision

Since day one, Kick has been built on a simple promise: **creators keep what they earn.**

$KICKS takes that promise to its logical conclusion — a world where value flows directly between viewers and creators, instantly, globally, and without intermediaries deciding who gets paid, when, and how much.

Every tip, every gifted sub, every community reward becomes an on-chain transaction settled in **under a second** for a **fraction of a cent**. No processors skimming off the top. No banking rails that stop at borders. Just the Kick economy, running at the speed of chat.

This document describes the token architecture, technical design, and rollout plan for $KICKS.

**Current status: active development, live on Solana Devnet.**

---

## Why Solana?

We evaluated EVM L2s, alt-L1s, and app-chain architectures. Solana won, and it wasn't close:

| Requirement | Solana | EVM L2s | Alt-L1s |
|---|---|---|---|
| Finality | ~400ms optimistic confirmation | minutes (safe) | seconds–minutes |
| Fee per tx | < $0.01 | variable, often 10–50x higher | varies |
| Practical throughput | 3,000–4,000+ TPS | hundreds | hundreds–low thousands |
| Micro-payment viability at scale | ✅ | ❌ | ⚠️ |
| Wallet UX for non-crypto users | Phantom, Solana Pay, native mobile support | fragmented | fragmented |

A tip is a $0.50 transaction. If gas and latency eat 20% of it and it takes a minute to confirm, it's dead on arrival. **Solana is the only chain where real-time, high-frequency micro-payments — the exact workload of a live-stream chat — actually work.**

Additional deciding factors:

- **Proven consumer scale.** Solana already powers the largest consumer crypto events in history without collapsing.
- **Token-2022 extensions.** Transfer fees, transfer hooks, interest-bearing mechanics — native features that would require custom contracts elsewhere.
- **Firedancer roadmap.** Independent validator client improving throughput and resilience, exactly during our rollout window.
- **The audience is already there.** Crypto-native streaming culture lives on Solana. We build where our users are.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────┐
│                   KICK PLATFORM                      │
│   (streams, chat, creator dashboard, wallet UI)      │
└───────────────────────┬──────────────────────────────┘
                        │
              ┌─────────▼──────────┐
              │   $KICKS API LAYER  │
              │  (indexer, webhooks, │
              │   custodial bridges) │
              └─────────┬──────────┘
                        │
        ┌───────────────▼────────────────┐
        │        SOLANA RUNTIME            │
        │  ┌──────────────────────────┐  │
        │  │  $KICKS SPL / Token-2022  │  │
        │  │  Tipping Program           │  │
        │  │  Creator Vault Program     │  │
        │  │  Staking & Rewards Engine  │  │
        │  └──────────────────────────┘  │
        └─────────────────────────────────┘
```

**Token standard:** SPL Token with **Token-2022 extensions** under active evaluation:

- **Transfer fees** — protocol-level fee on every transfer, routed to the creator-rewards vault
- **Transfer hooks** — programmatic logic for future gamification (chat-triggered events, raid rewards)
- **On-chain metadata** — via Metaplex, no off-chain dependency for core token identity

**Core components:**

| Component | Function | Stack |
|---|---|---|
| Tipping Program | Atomic tip routing (viewer → creator, with optional split to raids/clips) | Rust / Anchor |
| Creator Vault | Non-custodial escrow for streaming payouts, vesting schedules | Rust / Anchor |
| Staking Engine | Stake $KICKS → earn platform rewards, unlock perks | Rust / Anchor |
| Indexer | Real-time event stream for chat overlays and leaderboards | Geyser plugin / Yellowstone gRPC |
| Custodial Bridge | Fiat on/off-ramp for users who never want to see a seed phrase | MPC wallets (Turnkey-class) |

---

## Token Design

- **Name:** Crypto KICKs
- **Ticker:** $KICKS
- **Chain:** Solana (SPL Token, Token-2022)
- **Decimals:** 9
- **Initial supply:** 10,000,000,000 $KICKS
- **Mint authority:** revoked at mainnet launch (fixed supply, no surprise inflation)

### Allocation (proposed)

| Allocation | % | Notes |
|---|---|---|
| Community & Creator Rewards | 40% | Emitted via tips, staking, events over 5+ years |
| Ecosystem Treasury | 20% | Partnerships, liquidity, grants — multisig governed |
| Team & Contributors | 15% | 36-month linear vesting, 12-month cliff |
| Early Backers | 10% | 24-month vesting |
| Liquidity & Listings | 10% | DEX liquidity at launch, CEX reserve |
| Airdrop Reserve | 5% | Historical creator/viewer activity-based |

### Utility

- **Tip currency** — default unit for micro-payments in chat
- **Staking** — lock $KICKS to earn a share of protocol transfer fees, reduced platform cuts
- **Governance** (roadmap) — vote on platform features and creator fund allocations
- **Perks** — badge tiers, exclusive streams, prediction markets on platform events

---

## Core Use Cases

1. **Instant tipping in chat.** Click a user, send $KICKS, settled in ~400ms, visible in chat overlay via the indexer's real-time event stream.
2. **Cross-border payouts.** A creator in Brazil gets paid by a viewer in Japan with no bank in between. The vault streams unlocked funds on a schedule the creator controls.
3. **Raid & clip rewards.** Transfer hooks atomically split a single tip across raid participants or clip editors — impossible cleanly with fiat rails.
4. **Community staking.** Viewers stake $KICKS to boost their favorite creator's visibility and earn a cut of the fees their activity generates.

---

## Rollout Plan

| Phase | Network | Scope | Status |
|---|---|---|---|
| **1 — Devnet Testing** | Devnet | Tipping Program, Creator Vault, indexer, wallet UX | 🟢 **LIVE** |
| 2 — Closed Beta | Devnet | 5,000 users, load testing to 10k TPS, bug bounties | Q3 |
| 3 — Public Beta | Mainnet (capped) | Real tips, capped pool, opt-in creators | Q4 |
| 4 — Full Launch | Mainnet | Mint authority revoked, staking live, airdrop snapshot | TBD |

**Devnet specifics:**

- Testing treasury: `634TAmoSTeUJ49sEZFfnoo34UcUP6AVL8uCM4sXkick`
- Devnet airdrop faucet for beta participants (rate-limited)
- Full state resets possible between builds — Devnet balances are never guaranteed
- All programs deployed with upgradeable authorities held by a 2-of-3 multisig

---

## Security & Program Audits

- Independent audit of the Tipping and Vault programs scheduled before Phase 3 (audit firm TBD publicly)
- Continuous fuzzing and integration tests in CI on every program commit
- Bug bounty program opening with Phase 2
- Upgrade authorities on multisig; long-term goal: freeze authorities on stable programs

---

## Technical Specifications Summary

| Spec | Value |
|---|---|
| Token | $KICKS (Crypto KICKs) |
| Standard | SPL / Token-2022 |
| Decimals | 9 |
| Supply | 10B, fixed after mainnet launch |
| Chain | Solana (Devnet → Mainnet-Beta) |
| Programs | Tipping, Creator Vault, Staking (Anchor, Rust) |
| Finality target | < 1s user-perceived |
| Fee target | < $0.01 per on-chain action |
| Custodial option | MPC wallets, seed-phrase-optional onboarding |

---

## FAQ

**Is $KICKS live?**
On Devnet, yes. On mainnet, not yet. Everything during this phase is test data with zero value.

**Will creators be forced to use it?**
No. $KICKS will be opt-in for creators and viewers. Fiat rails remain fully supported.

**What happens to my Devnet tokens at mainnet launch?**
Nothing — Devnet and mainnet are separate ledgers. Devnet $KICKS never carry over.

**How do I participate in testing?**
Join the beta program (announcement channels), grab Devnet SOL from a faucet, and use the testing treasury above during Phase 1 test flows.

---

## Community & Feedback

This is being built in the open. Bug reports, edge cases, and general abuse of our Devnet programs are all welcome — finding where it breaks now is the entire point of Phase 1.

Build the economy you want to stream in.

**— Kick Development Team**

---

*Test on Devnet. Trust no one's mainnet promises until the mint authority is revoked.*