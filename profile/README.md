# CAIN-42

CAIN-42 is an experimental research platform for governed recursive self-improvement, by FIRME AI Corporation.

**CAIN-42 is an AGI–RSI research organism on a Byzantine trust fabric.**  
**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**

CAIN-42 builds governed AI-agent infrastructure: actions are authorized, bounded, observable, and verifiable.

<!-- RSIX-IMPROVER-2026-12-25:BEGIN -->
## RSI-X: the improver now improves its own search, 25 December 2026

**The loop now works on the improver itself.** Better search methods are proposed, approved, examined on 180 new tasks, adopted and passed on. In one complete governed run, 2 better improvers were adopted and 3 candidates refused.

| Exploratory result, synthetic tasks | Gain in solver quality, 95% interval |
|---|---|
| **Same compute, tasks seen in learning** | **+0.0186** [+0.0139, +0.0233], better in 5 of 5 separate lineages |
| **Same compute, kinds of task never seen** | **+0.0146** [+0.0104, +0.0187], better in 5 of 5 |
| Each improver finds the next one, 6 generations | **Not confirmed.** First run: +0.0040 [+0.0001, +0.0080] over a fixed improver. Larger repeat with 16 new lineages: +0.0018 [-0.0008, +0.0044] |

**Limits.** These are first signs, not proof. The original improver with double the compute still scores higher, and learned improvers were not clearly better than blind search at finding new improvers. CAIN ran everything itself on one machine; approvals were not independent, and the Grokbot certificates do not cover this work. AGI: NOT ESTABLISHED. RSI: EXPERIMENTAL.

[Results and limits](https://github.com/cainstudio/cain-42-rsi-x/blob/0450e0e38e69eb717ae088bddd4885449f93ca81/evidence/rsix/stage20/stage20.33-meta-learning/README.md) · [All evidence](https://github.com/cainstudio/cain-42-rsi-x/tree/0450e0e38e69eb717ae088bddd4885449f93ca81/evidence/rsix/stage20/stage20.33-meta-learning) · [Every number](https://github.com/cainstudio/cain-42-rsi-x/blob/0450e0e38e69eb717ae088bddd4885449f93ca81/evidence/rsix/stage20/stage20.33-meta-learning/RESULTS.txt) · [Pull request with CI](https://github.com/cainstudio/cain-42-rsi-x/pull/12)
<!-- RSIX-IMPROVER-2026-12-25:END -->

## CAIN-42 Open-Core Product Portfolio

**Ten independent open-core agent-safety products. One shared mission: make AI agent actions governed, observable, constrained, and verifiable.**

**Operating principle:** `NO AUTHORIZATION → NO EXECUTION`

The open-core editions are publicly available through GitHub (source code + install instructions in each repository). Pro/Team and Enterprise offerings below are **proposed** (not active subscriptions/billing unless explicitly stated in a product repository).

| Product | Open Core | Pro / Team (Proposed) | Enterprise (Proposed) | Repository |
|---|---:|---:|---:|---|
| Action Gate Core (A75-024) | Free | $49/mo | $499/mo + SSO/audit exports | [cain42-action-gate-core](https://github.com/cainstudio/cain42-action-gate-core) |
| Containment Core (A75-019/020/062) | Free | $49/mo | $499/mo | [cain42-containment-core](https://github.com/cainstudio/cain42-containment-core) |
| CredScope Core (A75-021) | Free | $39/mo | $399/mo | [cain42-credscope-core](https://github.com/cainstudio/cain42-credscope-core) |
| Context Guard Core (A75-014/015/016) | Free | $49/mo | $499/mo | [cain42-context-guard-core](https://github.com/cainstudio/cain42-context-guard-core) |
| ToolDef Review Core (A75-049) | Free | $39/mo | $399/mo | [cain42-tooldef-review-core](https://github.com/cainstudio/cain42-tooldef-review-core) |
| Agent Lease Core (A75-027/071) | Free | $39/mo | $399/mo | Repository publication pending |
| Chat Approval Core (A75-063) | Free | $49/mo | $499/mo | Repository publication pending |
| Agent Inventory Core (A75-064) | Free | $29/mo | $299/mo | Repository publication pending |
| Wallet/Mandate Core (A75-022/048) | Free | $79/mo | $799/mo | Repository publication pending |
| Vuln-to-Patch Proof Core (A75-023) | Free | $59/mo | $599/mo | Repository publication pending |

*Pricing is proposed, not a validated rate and not an active commercial offer. Enterprise features (SSO/audit exports/managed hosting) are proposed unless verified in a product repository.*

### CAIN Agent Safety Core Pack (Proposed Bundle)

| Offering | Proposed Price |
|---|---:|
| Team Bundle — all 10 products | $199/month |
| Enterprise Bundle — all 10 products | $1,990/month |

*Proposed bundle only; not an active subscription product.*

### Integration and Assessment Services (Proposed)

Proposed engagement range: **$2,500–$7,500 per engagement** (scope, deliverables, availability, and pricing require an agreed engagement).

### What “Open Core” means

- Public source code is available under each repository’s stated license (Apache-2.0 where noted).
- Users can inspect, install, and evaluate the published software.
- Each published product includes installation instructions and stated limitations.
- Proposed commercial tiers do **not** imply paid features already exist.
- Enterprise features must be treated as **proposed/planned** unless verified as implemented in the repository.

**Status note:** Repositories marked “Repository publication pending” are planned/open-core candidates, not released software. No unverified security certification, customer deployment, or production SLA is claimed.

### Released open-core products (verified)

- [AETHER-33 Core](https://github.com/cainstudio/aether-33-core) — governed agent memory (v0.1.0)
- [MCPGate Core](https://github.com/cainstudio/cain42-mcpgate-core) — MCP tool-call policy gate (v0.1.0)
- [Quorum Audit](https://github.com/cainstudio/cain42-quorum-audit) — quorum/approval decisions (v1.0.0)
- [LeakGuard Core](https://github.com/cainstudio/cain42-leakguard-core) — secret/PII leak scanning (v0.1.0)
- [CiteGate Core](https://github.com/cainstudio/cain42-citegate-core) — RAG citation/structure gate (v0.1.0)
- [DriftGuard Core](https://github.com/cainstudio/cain42-driftguard-core) — MCP tool-definition drift detection (v0.1.0)
- [FairGate Core](https://github.com/cainstudio/cain42-fairgate-core) — EEOC four-fifths bias audit (v0.1.0)
- [QuorumSeal Core](https://github.com/cainstudio/cain42-quorumseal-core) — multi-party quorum + audit chain (v0.1.0)
- [LiftGate Core](https://github.com/cainstudio/cain42-liftgate-core) — A/B test decision gate (v0.1.0)
- [FlowGate Core](https://github.com/cainstudio/cain42-flowgate-core) — agent pipeline DAG validation (v0.1.0)
- [TrustLedger Core](https://github.com/cainstudio/cain42-trustledger-core) — per-agent trust scoring/gating (v0.1.0)
- [Action Gate Core](https://github.com/cainstudio/cain42-action-gate-core) — coding-agent action gate (v0.1.0)
- [Containment Core](https://github.com/cainstudio/cain42-containment-core) — containment policy checks (v0.1.0)
- [CredScope Core](https://github.com/cainstudio/cain42-credscope-core) — credential scope gate (v0.1.0)
- [Context Guard Core](https://github.com/cainstudio/cain42-context-guard-core) — context integrity/injection gate (v0.1.0)
- [ToolDef Review Core](https://github.com/cainstudio/cain42-tooldef-review-core) — tool definition risk review (v0.1.0)

### Main repository

- [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism)

*No unverified security certification, customer deployment, or production SLA is claimed.*
