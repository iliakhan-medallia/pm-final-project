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

**Title:** Driver Alert Notifications v1: push on route change (B6) · **Author:** Me (Product Manager, Velocity) · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. The Big Picture

**Vision.** Every route reassignment reaches the driver's phone in under 2 minutes, and the dispatcher can see that it did, so the WhatsApp group stops being the system of record.

**Press Release.**

*Velocity pilot, 3 accounts.* Night-shift dispatchers at mid-size 3PLs have worked around the platform for years: "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." (UXR-02; BUG-2044, Critical). Reassignments took 8 to 15 minutes to reach drivers, so dispatchers repeated every change in WhatsApp and then waited to learn whether anyone had seen it. That double entry is a large part of the 31 minutes a day each coordinator now loses to manual workarounds, up from about 9 minutes two years ago.

Now, when a dispatcher confirms a reassignment, the driver's phone gets an alert that says what changed ("Route 22 · 9 stops, was Route 14"), and one tap opens the new route. The dispatcher's confirmation shows Sent, Delivered and Seen with timestamps, so there is nothing left to check in WhatsApp. The pilot's goal is to cut daily manual-workaround time from 31 to about 20 minutes (−35%).

**Success Metrics.**
- **Primary (M3):** Daily manual-workaround time per coordinator, 31 → 20 min (−35%), 90-day window, weekly readout. Leading indicator for this feature: median reassignment-to-Seen under 2 min, from 8 to 15 min today.
- **Guardrail (M3):** Live Dispatch Board usage must stay at 91% or above. The Route Optimizer (85%) and Core Dispatch CSAT (4.1) are also checked in the weekly readout; any guardrail drop is a kill signal.

### 2. The Details

**User Stories.**

1. *As a night-shift dispatcher, I want the driver's phone alerted the moment I confirm a reassignment, so that the driver changes course before driving the wrong way.*
   - AC: one push per confirmed reassignment, sent within 10 s.
   - AC: the push shows the new route and stop count.
   - AC: I need 3 or fewer clicks (driver, route, confirm).
2. *As a night-shift dispatcher, I want to see Delivered and Seen with timestamps in the reassignment confirmation, so that I stop texting the WhatsApp group to check.*
   - AC: states appear in the order Sent, Delivered, Seen, each with an hh:mm:ss timestamp.
   - AC: Seen appears only after a real device open, never from a timeout.
   - AC: the Live Dispatch Board layout does not change.
3. *As a driver on a route, I want the alert to tell me what changed at a glance and open the new route in one tap, so that I don't stop to call the office.*
   - AC: alert text is "Route 22 · 9 stops" plus the previous route.
   - AC: one tap on the alert opens the updated route.

**Screens to Build (exactly 3).**

1. **Entry point: Reassign a route (dispatcher).**
   - Driver radio list (4 mock drivers, each with current route and stop count).
   - New-route radio list (3 mock routes with stop counts).
   - Live summary line ("Reassign Route 22 (9 stops) to Dana R., currently on Route 14").
   - "Confirm reassignment" button, disabled until both choices are made and differ.
   - Prototype-only control: simulate the driver's device being offline.
2. **Feature core: Reassignment status plus driver phone.**
   - Live "time since you confirmed" timer.
   - Three-row status stepper (Sent, Delivered, Seen) with hh:mm:ss timestamps.
   - Status banner: waiting, delivered, not seen after 2 minutes, or not delivered.
   - Driver phone mock showing the push ("Route changed: Route 22 · 9 stops, was Route 14") and an "Open route" button.
   - Retry button (failed path) and a prototype-only "Fast-forward 2 minutes" control.
3. **Success / confirmation: Confirmed on the device.**
   - Success banner naming the driver, route and Seen time.
   - Time to Seen, shown against the under-2:00 target and the 8 to 15 minute baseline, with a plain-text "target met / missed" line.
   - Event log (Sent, Delivered, Seen with times).
   - "Reassign another route" button.

**Functional Requirements** (all from MUST HAVE).

1. Confirming a reassignment sends exactly one push to the assigned driver, delivered within 10 s (p95).
2. 100% of pushes show the new route name and stop count; tapping opens the updated route in 1 tap.
3. The confirmation shows Sent, Delivered and Seen in that order, each with an hh:mm:ss timestamp, updating within 2 s of the event.
4. A live elapsed timer runs from confirmation; at 2:00 without Seen the status shows "Not seen after 2 minutes" (display only, no re-alert).
5. Seen is set only by a device open event. A timeout can never produce Seen.
6. Status is shown inside the reassignment confirmation; the Live Dispatch Board layout has 0 changes.
7. A route change is saved even when the push fails; the dispatcher sees "Not delivered" within 10 s.
8. Reassign, confirm and see status takes 3 clicks or fewer, and Confirm is blocked when the chosen route equals the driver's current route.

**Smart Behaviors.**

| Situation | Outcome |
|---|---|
| Dispatcher confirms; driver device online | Push sent; status moves Sent → Delivered within 10 s |
| Driver taps the alert | Status shows Seen with timestamp; success screen available |
| Delivered but not Seen at 2:00 | Amber "Not seen after 2 minutes" banner; no auto re-alert (Could Have) |
| Driver device offline or push fails | "Not delivered" banner; route change still saved; Retry offered |
| Dispatcher picks the driver's current route | Confirm disabled; message "already on this route" |
| Route record missing stop count | Push reads "Route changed. Open app"; no stop count guessed |
| Second reassignment to the same driver before the first is Seen | Latest wins; earlier one marked Superseded |

**Technical Constraints (what not to build).**
- No external APIs: no real push service, SMS or WhatsApp. The push is simulated in the page.
- No login or accounts.
- useState only: all state is in-memory and resets on reload; no database, localStorage or backend.
- No Live Dispatch Board redesign, no compliance-flag alerts, no AI-generated text.

### 3. The Logistics

**Features Out** (from WON'T HAVE; none built in the prototype).
- Quiet-hours settings
- Driver-side history of recent route changes
- Compliance-flag alerts (deferred to B1 full)
- Side-bar conversations feature
- Fixing board status staleness (UXR-09; BUG-2072), which needs its own backlog item
- ETA recalculation after reassignment (overlaps B7)
- Per-driver notification preferences, manager-level alert analytics and AI-written summaries

Should and Could items are also not in the prototype: event logging, driver "Got it" tap, merged alerts, distinct sound or vibration, 2-minute re-alert, and SMS or WhatsApp channels. The no-external-APIs rule rules out the last of these in the prototype.

**Edge Cases.**
1. **Offline or failed push:** the route change is saved and "Not delivered" is shown; never a silent success.
2. **Delivered but never opened:** after 2:00 the dispatcher sees "Not seen"; Seen is never assumed.
3. **Same route or no change selected:** Confirm is blocked.
4. **Second reassignment before the first is Seen:** the driver only ever gets the latest route; the earlier one is Superseded.
5. **Safety / hallucination guard:** push text is built only from the route record (route name and stop count), never generated. If a field is missing the push says "Route changed. Open app" and the dispatcher sees "Details missing"; it does not guess. The confirm summary names the driver and route before sending, to prevent a wrong-driver alert.

**Decision Log.**
1. **Delivery status lives in the reassignment confirmation, not on the Live Dispatch Board.** It protects the 91% board-usage guardrail and keeps BUG-2072 out of scope. Cost: the dispatcher loses the status once they leave the confirmation.
2. **Event logging is a Should, not a Must.** The pilot is measured by the CS lead's baseline and Week 4 time-study at the 3 accounts, so the first build stays small. Risk: without logged sent, delivered and seen times, per-reassignment lag can't be proven. Revisit if capacity allows in Week 2.

**Evals** (3 targets).
1. **Time-on-task:** median reassignment-to-Seen under 2:00 (from 8 to 15 min), p90 under 5:00, across at least 20 reassignments per pilot account. If event logging is not shipped, measure by CS lead observation.
2. **Accuracy:** 100% of audited pushes (30 reassignments) show the correct route name and stop count, and 0 cases of Seen without a device open.
3. **Safety triggers:** 100% of failed pushes show "Not delivered" to the dispatcher within 10 s, with 0 silent failures. The Live Dispatch Board usage guardrail holds at 91% or above.

_____

## Wireframes / prototype

**Prototype:** `04-roadmap/prototype.html` (single file; open in a browser).

Demonstrates a dispatcher confirming a reassignment and watching Sent → Delivered → Seen with timestamps while the driver's phone gets the alert, including the offline and not-seen-after-2-minutes paths.
