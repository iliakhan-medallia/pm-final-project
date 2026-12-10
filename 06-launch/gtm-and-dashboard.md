# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

_A concise overview of your launch plan: channels, launch size, and overall strategy._

**Feature:** Driver Alert Notifications v1: push on route change (B6). When a dispatcher confirms a route reassignment, the driver's phone gets a push alert (for example "Route 22 · 9 stops, was Route 14") and one tap opens the new route. The dispatcher's confirmation shows Sent → Delivered → Seen with hh:mm:ss timestamps, so the WhatsApp group stops being the system of record. Reassignments take 8–15 min to reach drivers today (UXR-02, BUG-2044); the target is under 2 min to Seen.

**Goal: Conversion (move a business metric).** B6 fixes an existing, core workflow for users already in the product, so there is no category to establish and no perception to win. The business needs proof that the platform removes work: daily manual-workaround time per coordinator, 31 → about 20 min (−35% aspiration), with a ship floor of ≥15% (≤26.4 min). Sending the alert is automatic, but the habit change (stopping the WhatsApp re-send) is the open risk.

**Audience.**
- **Primary:** Fleet Dispatchers (night-shift coordinators) at mid-size 3PLs, at the 3 pilot accounts. The M5 test needs 62 dispatchers per arm (124 total). _Open: the real headcount at the 3 accounts is not yet confirmed._
- **Secondary:** the drivers they reassign. Drivers must have push enabled or "Delivered" never happens.
- **Not the audience:** regional managers (B8 was cut as the wrong persona).

**Launch size: M (targeted, focused comms).** The audience is a small group reachable directly through the CS lead. Broad channels would add cost and risk reaching the control arm, breaking the 50/50 randomization. Revenue impact is indirect (retention, via less workaround time) and unproven until the read, so a larger spend would run ahead of the evidence. Silence is the real risk: if variant-arm dispatchers and drivers are not told the alert is coming and that "Seen" means a real device open, they will keep using WhatsApp and a missed result would be misread as a failed feature. Move to L only after a ship decision.

**Channels (all owned; no earned or paid for the pilot).**
1. **In-app message** in the reassignment confirmation, shown once to variant-arm dispatchers only (feature-flagged).
2. **CS lead briefing** (shift-start note or huddle) to variant dispatchers, plus a short note to account owners on the pilot window and read date.
3. **Driver note** (turn on notifications; one tap opens the new route), and the first push explains itself. _Open: how drivers are reached today is unconfirmed; assign an owner._

**Enablement and assets (priority order).** In-app message; CS dispatcher brief; driver note; Support FAQ and 30-min briefing with the prototype demo; CS pilot runbook (arms, dates, measurement, ship/iterate/kill criteria); account owner note. Skipped on purpose: app-store copy, partner one-pager, polished demo video, public launch email (would reach the control arm).

**Ownership and budget.** PM owns the plan, goal and readout. Engineering owns the feature flag, randomization by dispatcher and the push build. Design owns the in-app message and driver note. CS lead owns the dispatcher brief, runbook, baseline and time-study. Support is briefed before launch. No incremental cash spend (all channels owned); the cost is team time. _Open: owners are roles, not names. Support, Sales, account owners and driver outreach are unassigned. CS lead capacity is the main risk (baseline, time-study, brief, re-send log). Event logging is a Should and may need extra engineering time._

**Timeline.**
- **Phase 1, Beta and prep (Weeks 1–2):** engineering confirms the lag is a missing push, not slow sync (if sync, re-score B6). CS lead runs the baseline time-study. Randomize dispatchers 50/50 behind a flag. Brief Support. Send variant-arm enablement. Dry-run the offline, not-delivered and not-seen paths. Gate: flag goes on only when at least 90% of variant-arm drivers have notifications enabled (proposed).
- **Phase 2, Launch (end of Week 2):** flag on for the variant arm at all 3 accounts. Quiet switch-on with focused comms only.
- **Phase 3, Post-launch (Week 3 to the read date):** weekly guardrail and health check and issue log. Fixed read date, then ship, iterate or kill. Wider rollout is a separate plan.

**Bad signals to watch for (proposed thresholds, confirm after the Week 1 baseline).**

| Signal | Threshold | Checked | Action |
|---|---|---|---|
| Drivers not receiving pushes | Push-enabled drivers under 90%, or Delivered under 95% within 10 s | Weekly | Pause and fix before reading outcomes |
| Delivered but unopened | Over 30% of pushes show "Not seen after 2 minutes" two weeks running | Weekly | Driver outreach, then consider the re-alert |
| Habit not changing | WhatsApp re-sends flat against control at mid-test | Weekly | Re-brief dispatchers |
| Trust-breaking defect | Any wrong-driver push, Seen without a device open, or silent failure | Continuous | Same-day escalation to engineering |
| Guardrail | Live Dispatch Board usage below 89% | Weekly | Stop and investigate |
| Contamination | Control arm improves, or B1a ships mid-test | Weekly | Flag the result as unattributable |

If Seen is under 2:00 but workaround time is flat, the lag was not the main driver (compliance and handoff are larger gaps). That only shows at the read, so the weekly re-send check is the early warning.

**Most likely post-launch decision: Iterate.** B6 addresses only part of the 31 min and the missing-push assumption is unvalidated, so a positive-but-below-15% result is the most plausible.
- **Double down** if workaround time falls ≥15% (≤26.4 min) at p < 0.05 with Live Dispatch Board usage ≥89% and other guardrails held.
- **Iterate** if the direction is positive but under 15%: add event logging, the 2-minute re-alert and the driver "Got it" tap, then re-test.
- **Pivot** if Seen is under 2:00 but workaround time is flat, or the lag proves to be sync: move toward B1 (compliance) or B3 (handoff).
- **Deprioritize** on no improvement, a negative result, or a guardrail breach.

**Open items to resolve before sign-off.**
1. **B1a collision:** the roadmap has the compliance checklist live at all 3 accounts by Week 3, but M5 requires it to stay off in both arms during the test.
2. **Read date:** end of Week 4 per M5, or end of Week 6 for four full exposure cycles after a Week 2 launch (recommended).
3. **Dispatcher headcount** at the 3 accounts (124 is the sample-size output, not a confirmed count).
4. **Driver reach** and an owner for driver outreach.
5. **Named owners** for Support, Sales, account notes and driver outreach.
6. **Decision rule:** M3 says pivot below 15% and kill on any guardrail drop; M5 says iterate below 15% and kill only on no or negative effect. This plan follows M5.

_Customer-facing copy and push behavior need human review before launch._

_____

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Daily manual-workaround time per coordinator (primary) | 31 min (up from ~9 min two years ago) | Ship at ≥15% lower (≤26.4 min), p < 0.05; aspiration −35% (~20 min) | Week 1 baseline vs the read date (end of Week 4 per M5, or Week 6; to be confirmed), variant vs control |
| Median reassignment-to-Seen (leading) | 8–15 min (qualitative only; Week 1 time-study sets the measured baseline) | Median under 2:00, p90 under 5:00 | Weekly, to the read date |
| WhatsApp re-sends per reassignment (behavior) | Not measured; set in the Week 1 time-study | At least 20% below control (proposed; confirm after baseline) | Week 1 baseline vs the read date |
| Guardrail: Live Dispatch Board usage | 91% | Not below 89% vs control | Weekly, throughout the test |
| Guardrail: Route Optimizer usage and Core Dispatch CSAT | 85% and 4.1 | No drop | Weekly readout, 90-day window |
