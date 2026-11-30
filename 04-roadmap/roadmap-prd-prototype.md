# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Scored against the Velocity anchors: persona = Fleet Dispatcher (night-shift coordinator); primary metric = daily manual-workaround time 31 → 20 min (−35%); guardrails = Live Dispatch Board usage 91%, Route Optimizer usage 85%, Core Dispatch CSAT 4.1. Capacity: 2 eng + 1 designer + 1 CS lead, 4-week pilot, 3 accounts._

### Scoring

Quadrant rule: Value 4–5 = high value; Effort 1–2 = low effort. Value 1–3 counts as low value and Effort 3–5 as high effort (my reading of the rule for scores of 3). No item scores Value 5 unless it moves the primary metric. B1 is split into B1a (v1, Now) and B1 (full rollout, Next).

| ID | Feature | Value | Effort | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1: pre-filled form, 3 pilot accounts) | 4 | 3 | Major Project | Core | Now | Compliance is the largest measured workflow gap (+11.6 of ~30 min vs benchmark; step takes 14.6 min), so it is the biggest single lever on 31 → 20 min; Value 4 not 5 because it is a workflow-time gap, not the reassignment-lag misery (UXR-02). |
| B6 | Driver Alert Notifications (v1: push on route change) | 5 | 2 | Quick Win | Core | Now | Directly attacks the moment of misery: reassignments take 8–15 min to reach drivers, so dispatchers re-send in WhatsApp (UXR-02; BUG-2044, Critical). Removing the double entry is the only item that hits the misery itself, hence Value 5. Assumes the lag is a missing push (inferred in M2, not validated). |
| B1 | One-Click Compliance Checklist (full rollout) | 4 | 4 | Major Project | Core | Next | Extends v1 to every checklist field and account; Value 4 for the same reason as v1 and Effort 4 for exception handling and rollout beyond the pilot. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | Core | Next | Handoff is a confirmed M3 friction (+6.8 min gap, saves ~6.8 min/day), the second-largest persona-confirmed lever; Next because the team can carry one major project this cycle. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | Core | Later | Cheap but does not reduce workaround time on its own; a distraction this quarter. |
| B7 | Contextual AI ETA Display | 2 | 2 | Fill-In | Explore | Later | Predictive ETA relies on status data coordinators say they cannot trust (UXR-09; BUG-2072) and does not cut workaround time. |
| B9 | Compliance Audit Trail Export | 2 | 2 | Fill-In | Adjacent | Later | Compliance-adjacent but serves after-the-fact audits, not the dispatcher's daily workaround time. |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | Explore | Cut | Report gap is real (+6.7 min) but AI auto-fill would copy untrusted board statuses into reports (UXR-09; BUG-2072), and AI quality risk does not fit 2 eng in 4 weeks. |
| B4 | Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | Adjacent | Cut | Rebuilds the screen behind the 91% Live Dispatch Board guardrail and is far beyond capacity; the mobile pain in research (3-tap delivered flow, UXR-01) is the driver's, not the dispatcher's. |
| B8 | Fleet Analytics Manager View | 1 | 5 | Time Sinker | Adjacent | Cut | Serves the manager, not the dispatcher, and adds surface area when complexity is the stated churn reason (4 of 5 churned accounts). |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | Adjacent | Cut | Trains new coordinators on a workflow the pilot is about to change, and does nothing for existing coordinators' 31 min. |

**Gap:** no backlog item fixes the stale dispatch board (UXR-09; BUG-2072), the second half of the moment of misery. Recommend adding one for the next scoring pass.

### Now

- **B1a · One-Click Compliance Checklist (v1: pre-filled form, 3 pilot accounts)** (Major project (first shippable version))
  - **Ships:** Pre-filled compliance form for the top checklist fields, pulling driver, vehicle, route and stop data already in the platform; coordinator reviews and submits in one step. Live at the 3 pilot accounts.
  - **Done when:** Live at all 3 accounts by end of Week 3; by end of Week 4 median compliance step is at least 5 min below the 14.6-min baseline (proposed threshold) and guardrails hold.
  - **Metric link:** Compliance is +11.6 min of the ~30-min gap, so every minute saved counts toward 31 → 20 min (−11 min).
- **B6 · Driver Alert Notifications (v1: push on route change)** (Quick win)
  - **Ships:** Push notification to the driver app on every route reassignment, with the delivery time logged so lag can be measured. Route-change alerts only; compliance-flag alerts wait for B1 full.
  - **Done when:** At the 3 accounts by end of Week 2: median reassignment-to-driver-seen under 2 min (from 8–15; proposed threshold) and CS lead logs fewer WhatsApp re-sends. Week 1 check: engineering confirms the lag is a missing push, not slow sync; if it is sync, re-score as a Major Project.
  - **Metric link:** Removes the WhatsApp double entry behind the 31-min workaround time. Lag is qualitative-only in the snapshots (BUG-2044), so the CS lead runs a Week 1 baseline time-study at the 3 accounts.

This cycle's capacity is full: one major project v1 plus one quick win, and no explore bet qualifies for a second slot (none scores Value 4 or 5).

### Next

- **B1 · One-Click Compliance Checklist (full rollout):** All checklist fields and exception cases, all accounts, plus compliance-flag alerts (the part of B6 deferred from Now).
- **B3 · Shift Handoff Wizard:** Guided handoff that carries open reassignments and current stop statuses to the incoming coordinator; pilot at the same 3 accounts.

### Later

- **B5 · Step Progress Indicator** (Core, Fill-In): Coordinators see where they are in the dispatch workflow, so fewer abandon mid-flow. _Request from: Backlog item; related M3 funnel drop-off (Assign Routes 71% → Compliance Checks 48%). No direct UXR quote._
- **B7 · Contextual AI ETA Display** (Explore, Fill-In): More coordinators use predictive ETA inline (adoption today is 11%). _Request from: Backlog item; M3 adoption snapshot (11%). No UXR quote._
- **B9 · Compliance Audit Trail Export** (Adjacent, Fill-In): One-click PDF so audits no longer need manual assembly. _Request from: Backlog item; no UXR evidence in the research. CS lead to confirm demand from pilot accounts._

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B2 | Smart Daily Report Auto-Fill | AI would auto-fill from board data coordinators say they cannot trust (UXR-09; BUG-2072), and the effort does not fit a 4-week pilot. Revisit once status accuracy is fixed. |
| B4 | Mobile-First Coordinator Dashboard | Effort 5 exceeds capacity, and redesigning the board puts the Live Dispatch Board usage guardrail (91%) at risk. The mobile pain in research belongs to drivers, a different persona. |
| B8 | Fleet Analytics Manager View | Wrong persona (manager, UXR-10) and adds complexity, the stated churn driver (4 of 5 churned accounts). No effect on coordinator workaround time. |
| B10 | In-App Coordinator Training | Content would be stale as soon as compliance and reassignment flows change, and it does not reduce workaround time for existing coordinators. Revisit after the pilot. |

### Now lane mix (70 / 20 / 10)

- **Now lane (B1a, B6): 100 / 0 / 0** (Core / Adjacent / Explore). Both items improve the existing core dispatch flow. This is off the 70 / 20 / 10 target on purpose: a 4-week pilot at 3 accounts has room for two items, and an explore bet may only take a slot at Value 4 or 5 (B7 is the only explore candidate and scores 2). B6 is tagged Core because it fixes the existing reassignment loop; if you count push as a new channel it would be Adjacent and the mix becomes 50 / 50 / 0.
- **Whole roadmap, Now + Next + Later (7 items): 71 / 14 / 14**, close to target once the lanes are combined.


_____

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
