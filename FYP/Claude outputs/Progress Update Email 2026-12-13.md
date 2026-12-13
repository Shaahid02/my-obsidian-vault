---
created: 2026-12-13
type: supervisor-email-draft
status: draft
tags: [fyp, supervisor, progress-update]
---

# PoC update email, draft, 13 December 2026

Scope: the PoC changes since the 24 November version (fixes 0 to 14), the last one the supervisor reviewed. Written against [[Implementation Handoff, A3 to A8 2026-12-01]], [[Pre-Implementation Research Closure 2026-11-27]] and note 07 Part 4A (frozen 13 December).

**Subject:** FYP PoC update since the 24 November version

Dear Mr. Poravi,

A short update on the PoC since the version you last reviewed (24 November, 15 development counters).

**What changed**

- Reproducibility: the environment is pinned and every run is archived with a fingerprint of the data it read. Two lookahead defects were fixed: the timing of the volatility agent's signal, and training rows whose outcome fell inside the test window.
- Pre-registration v2: the changes made after the pilot are recorded as 13 dated amendments, each noting whether pilot results had been seen. The main ones:
  - the CSE statutory fee of 112 bps per side as the primary cost, with a cost sweep;
  - a shared no-trade band, fitted on the equal-weight arm's training positions and applied identically to every arm;
  - a cross-sectional liquidity level added to the state, since the original liquidity measure could not separate thin counters from liquid ones;
  - standardised state inputs, and the orchestrator fitted on the combined forecast's error instead of the FFORMA loss, which had pushed the weights to corners;
  - abstention rules for the volatility and liquidity agents, so abstention is now exercised beyond the technical agent;
  - a revised decision rule on the daily return difference, and data masks for doubtful corporate-action dates and stale closing prices.
- Reporting: every run also reports the original configuration and decision rule beside v2.

**Where it stands**

At 112 bps with the band, the state-conditioned arm is slightly behind equal weight (+0.112 against +0.124 net return per fold, HAC p 0.75), so the rule fails, as it did on 24 November. Without the band, every arm loses money at this fee. My reading is that on these 15 counters the mechanism's results cannot yet be told apart from equal weighting.

v2 was frozen today, 13 December, before any run on the 218-counter confirmatory set. Next is that confirmatory run, then the fundamental agent for the IPD.

Kind regards,
Shahid
