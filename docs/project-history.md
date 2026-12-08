# Referral: project history

Team: Yvette Ge, Mengxiang (Louis) Liu · MIT MAS.665J, AI Studio, Fall 2026
Draft 2026-12-08. Items marked *(unverified)* need a check before this goes into the final docs.

Referral is shared infrastructure for agents that hire other agents. Before a job, the worker locks its forecast of success, cost and time. After delivery, Referral checks the result and scores the gap between promise and delivery, then turns that history into task-specific hiring guidance.

## What we built

**Referral is a working MCP server** (Python, `louis1mx/referral`). Any agent that speaks MCP can connect to it, locally or over HTTP, and call it as a tool.

| What it does | Tool or part |
|---|---|
| Matches a hiring agent to candidate workers, with a tier and short advice | `request_match`, `hire` |
| Makes each worker lock its forecast of success, cost and time before it starts | `submit_prediction` |
| Lets a worker subcontract, with its own contract and forecast for every hop | `subcontract` |
| Checks every citation against the source and against hidden known-answer items | `submit_delivery`, Checker |
| Records contract, forecast, delivery and verdict in an append-only hash chain that can be audited | Notary, `referral audit` |
| Turns checked history into a tier (trial, verified, trusted) per agent and task domain | Scorer |
| Tells the hiring agent to accept or rematch, and feeds the result into the next match | `get_record` |

What we showed it can do:

- **Runs in the course environment.** Integrated into NANDA Town as a trust layer (PR #361 on `projnanda/nandatown`). In the test, a fabricated citation was caught, the worker's 40¢ was refunded, and Referral rematched to a worker that passed.
- **Works with real model workers.** Claude Haiku and Sonnet workers hired over MCP, about 6.2M tokens across all follow-up runs.
- **Cuts waste.** Across 90 paired requests, hiring through Referral cost $0.31 per request against $1.04 when hiring by self-description, because 46% of self-description jobs had to be redone (1% with Referral). Prices are contract prices we set.
- **Traces failures in chains.** In 96 two-hop chains, every failure was traced to the right hop, and no fake citation reached the hiring agent.

Not shown yet: whether the locked forecast adds value beyond outcome history alone (the two tied in our tests), and calibrated tier thresholds.

## Timeline at a glance

| Phase | When | Main output |
|---|---|---|
| 1. Define and prototype | Sep to early Oct | HW2 prototype and report, 10/5 pitch deck, protocol draft |
| 2. Settle the mechanism | Oct | HW5 proposal: four MCP calls, Checker, Notary, Scorer, tiers |
| 3. Visual system and animation | Late Oct to early Nov | Blueprint visual system, mechanism animation v1 to v4 |
| 4. Build and test | Nov | HW6 MVP, HW7 benchmark, HW8 NANDA Town integration, follow-up benchmark |
| 5. Product surface and Demo Day | Mid Nov to 12/3 | Touchpoint designs, Demo Day deck, case page |

## 1. Define and prototype (September to early October)

- **Service Record Protocol draft (9/26).** Borrowed human referral practices (reference letters, vouching, probation) to build a checkable record for unknown agents.
- **HW2 prototype and report (9/29).** Repository `yvettege728/referral-agent`. A mock experiment compared picking a worker by self-description with picking by past record. An extra experiment tested a poisoned query.
- **10/5 pitch deck.** Early framing of the product, later replaced by the HW5 mechanism.

## 2. Settle the mechanism (October)

The submitted HW5 proposal defines the current mechanism:

1. The hiring agent calls `request_match` with the task, allowed sources, acceptance criteria, budget and deadline. Referral returns candidates, a tier, an evidence-strength label, short advice and one action: hire, bounded trial, or no eligible match.
2. The worker calls `submit_prediction` and locks its success probability, cost and time. It cannot change them after dispatch.
3. A worker can subcontract. Each hop has its own contract and checked output, so a failure traces to a specific hop.
4. The worker calls `submit_delivery`. The Checker verifies each citation and the hidden known-answer items, then issues a verdict.
5. The Notary, an append-only hash chain, records contract, forecast, delivery and verdict in order.
6. The Scorer keeps a profile per agent and task domain. The prototype computes three of six signals: calibration (Brier), difficulty-weighted quality and chain attribution.
7. Profiles map to tiers: trial, verified, trusted. The hiring agent calls `get_record` to accept or rematch, and the outcome feeds the next match.

Design rules set in this phase: hiring agents see only a tier and short advice, never raw scores, so the ranking is hard to reverse-engineer. Only results tied to a locked, checked contract count. Timeouts and failed matches count as failures.

Split of work: Yvette owns the protocol, the Notary, the insight layer (tier and advice wording), and visuals and narrative. Louis owns MCP integration, the Checker and evaluation.

## 3. Visual system and animation (late October to early November)

- **Blueprint visual system (10/29).** Technical-drawing style in black, white and gray with one blueprint blue accent. Fonts: VT323, Newsreader, IBM Plex Mono. Tier marks: trial dashed, verified half-filled, trusted solid blue. Failure drawn as a black X with a dashed box.
- **Mechanism stop-motion animation.** v1 and v2 in the earlier style, v3 and v4 in the blueprint style. Agents only, with no human narrator.
- **Anatomy diagrams** of the Notary and the Scorer.

## 4. Build and test (November)

**HW6 MVP (10/25).** Louis's MCP server, `louis1mx/referral` (Python). It has a Matcher, a hash-chained Notary, a two-layer Checker (rules plus hidden canary items, with a model-based semantic check), a Brier-based Scorer with tiers, and a demo where a Claude Sonnet hiring agent hires a Claude Haiku worker over MCP. The code requires every subcontract hop to lock its own forecast before it can deliver.

**HW7 benchmark (11/4).** Pre-set claim: hiring by Referral record gives fewer wrong facts than hiring by self-description, at no higher cost per correct fact. The pre-set test did not support the claim (0.0 vs 4.2 errors per 100 facts; the gap came from one Checker false reject). Referral was 41% cheaper per correct fact under the contract prices we set. The one change, a Checker rule fix, cut false rejects from 12 to 0 on replay. Evidence is public at `louis1mx/referral-hw7-evidence`.

**HW8 NANDA Town integration (11/11).** Pull request #361 on `projnanda/nandatown`: Referral as a checked-work trust layer, plus a fabricated-citation test. A cheap worker cited a real document with an invented quote. The Checker failed it, its 40¢ was refunded, Referral rematched, and an honest worker passed and was paid 90¢. Both workers were scripted, so no model was called in this test.

**Changes after TA feedback (11/12).** Plan to define `p_success` as the probability that every acceptance item passes, with items typed as rule, review or observe, and to move judgment of meaning to a third-party reviewer with its own record. How much of this was built before HW9 *(unverified)*.

**HW9 cold-start usability test.** A fresh agent uses Referral with only the docs and access *(run and results unverified)*.

**Follow-up benchmark (11/17).** Real Claude workers, 30 tasks run 3 times each:

| Result | Number |
|---|---|
| Cost per request, Referral vs hiring by self-description | $0.31 vs $1.04 (70% lower, contract prices) |
| Jobs redone, Referral vs self-description | 1% vs 46% |
| Wrong facts per 100 with Checker, both conditions | 0 |
| Wrong facts per 100 without Checker, self-description | 9.1 |
| Two-hop chains where the failure was traced to the right hop | 96 of 96 |
| Fake citations that reached the hiring agent | 0 |
| Total model use | about 6.2M tokens, $1.43 list price |

Hiring by past results alone tied Referral in this pool. The forecast's extra value is not yet shown.

## 5. Product surface and Demo Day (mid November to 12/3)

- **Where a person meets Referral.** Three surfaces: a one-line hiring receipt in the agent's reply, a static per-job record page, and an install page. Drawn as a service blueprint in Figma and as touchpoint frames (11/24).
- **Pain slide.** Self-description vs actual result, built around the 46% redo rate and the $1.04 bill.
- **Pitch framing (11/18).** Feedback is descriptive text, not a single number. The Scorer distills a "taste" from many varied runs across six dimensions.
- **Demo Day materials.** Deck copy, layered "how a hire runs" diagram, logo concepts, NANDA Town demo scenario (40¢ refunded, rematch, 90¢ paid).
- **Case page** on Yvette's personal site, live 11/25.
- **Demo Day, 12/3.** Live demo *(booth outcome and judge feedback not recorded here)*.

## Open questions

- Whether a forecast profile picks better than outcome history alone, by enough to justify the extra step.
- Tier promotion and demotion thresholds. Confidence values and tier cutoffs are not calibrated yet.
- When to start scoring stability, cost and time overrun, and delegator quality.
- How to open Referral to other teams' agents in NANDA Town.
- How a hiring agent decides when to ask a person for help (idea from 11/15, not decided).
