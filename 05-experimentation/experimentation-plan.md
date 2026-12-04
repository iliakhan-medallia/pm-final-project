# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Based on coordinators losing 31 minutes a day to manual workarounds (up from ~9 minutes two years ago) and the workflow gaps at compliance checks and shift handoff, I believe that moving route assignment and shift handoff fully into the platform for coordinators will result in cutting daily manual workaround time from 31 to about 20 minutes, as measured by a 35% reduction in that metric. I will protect Live Dispatch Board usage (91%), Route Optimizer usage (85%), and Core Dispatch CSAT (4.1), and will make a go/no-go decision after 90 days.
- **From M3, your primary success metric & guardrail metric:** Primary: Daily manual-workaround time per coordinator, 31 → 20 min (−35%). The 20 min is the midpoint between today and the 9-min baseline.
Guardrail: Live Dispatch Board usage (91%), Route Optimizer usage (85%) and Core Dispatch CSAT (4.1) must not drop.
Decision window: 90 days with a weekly readout. Go if time lost falls at least 35% and the guardrails hold. Pivot if the reduction is under 15%. Kill if a guardrail drops.
- **From M4, the feature you scoped in your PRD this is what you're testing:** Driver Alert Notifications v1: push on route change (B6). Its Vision line reads: every route reassignment reaches the driver's phone in under 2 minutes, and the dispatcher can see that it did.

When a dispatcher confirms a reassignment, the driver's phone gets a push alert, for example "Route 22 · 9 stops, was Route 14".
The dispatcher's confirmation shows Sent → Delivered → Seen with timestamps.
The leading indicator is median reassignment-to-Seen under 2 min, down from 8–15 min today.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** Driver Alert Notifications v1 (B6): a push alert to the driver on every confirmed route reassignment. The dispatcher's confirmation shows Sent → Delivered → Seen with timestamps.
- **Persona pull your M2 persona:** Persona 1: Fleet Dispatcher (night-shift coordinator) at a mid-size 3PL, who reassigns routes and monitors driver progress.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** Coordinators finish coordination inside the platform instead of WhatsApp and re-entry. That cuts daily manual-workaround time from 31 to about 20 min, which should lift NPS and reduce churn. For this feature, reassignments reach the driver in under 2 min.
- **Primary success metric the one number that defines success, from M3:** Daily manual-workaround time per coordinator: 31 → 20 min (−35%). The 20 min is the midpoint between today and the 9-min baseline.
- **Baseline rate today's rate of your primary metric, from your M3 data:** 31 min per coordinator per day, up from about 9 min two years ago (3.4×). Feature-level baseline: reassignment-to-driver-seen takes 8–15 min.
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Live Dispatch Board usage (91%), Route Optimizer usage (85%) and Core Dispatch CSAT (4.1) must not drop. Boundary: the variant arm's Live Dispatch Board usage must not fall below 89% (a 2-point drop from 91%), compared against the control arm; below that we stop and investigate.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** 15% reduction in daily manual-workaround time, so 31 → about 26.4 min (−4.6 min)
- **Sample size per arm use the calculator in the builder, baseline + MDE:** 62 coordinators per arm
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50/50, randomized by dispatcher, not by individual reassignment. Duration: 4 weeks, covering 4 weekly night-shift cycles (minimum 2), with the read fixed at the end of week 4.
- **Significance threshold p < 0.05 is standard, explain any deviation:** p < 0.05 two-sided, with 80% power. No deviation.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Reassign: The dispatcher reassigns a route in the current platform and gets no delivery status. There is no push alert tied to the reassignment, and the dispatcher can't see whether the driver got or opened the change.
Moment of misery (M2): "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." (UXR-02; BUG-2044, Critical).
Workaround: The dispatcher repeats every change in WhatsApp and then checks whether anyone saw it. The board is also not trusted: "I can't trust the board." (UXR-09; BUG-2072).
Baseline data (M3):
Daily manual-workaround time: 31 min per coordinator (up from about 9 min two years ago).
Reassignment-to-driver-seen: 8–15 min. This is qualitative only, so the CS lead's Week 1 time-study sets the measured baseline.
Workflow funnel: Assign Routes 71% → Compliance Checks 48%, and 31% reach Shift Handoff.
Guardrails today: Live Dispatch Board usage 91%, Route Optimizer usage 85%, Core Dispatch CSAT 4.1.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Screens (exactly 3):

Entry point, Reassign a route (dispatcher): driver list, new-route list, live summary line ("Reassign Route 22 (9 stops) to Dana R., currently on Route 14"), and a "Confirm reassignment" button that is disabled until both choices are made and differ.
Feature core, Reassignment status plus driver phone: a live "time since you confirmed" timer, a three-row status stepper (Sent, Delivered, Seen) with hh:mm:ss timestamps, and a status banner (waiting, delivered, not seen after 2 minutes, or not delivered). The driver phone shows "Route changed: Route 22 · 9 stops, was Route 14" with an "Open route" button. There is a Retry button for the failed path.
Success, Confirmed on the device: a success banner naming the driver, route and Seen time, with time to Seen shown against the under-2:00 target.

Functional requirements (Must Have):

Confirming a reassignment sends exactly one push to the assigned driver, delivered within 10 s (p95).
100% of pushes show the new route name and stop count; tapping opens the updated route in 1 tap.
The confirmation shows Sent, Delivered and Seen in that order, each with an hh:mm:ss timestamp, updating within 2 s of the event.
A live elapsed timer runs from confirmation; at 2:00 without Seen the status shows "Not seen after 2 minutes" (display only, no re-alert).
Seen is set only by a device open event. A timeout can never produce Seen.
Status is shown inside the reassignment confirmation; the Live Dispatch Board layout has 0 changes.
A route change is saved even when the push fails; the dispatcher sees "Not delivered" within 10 s.
Reassign, confirm and see status takes 3 clicks or fewer, and Confirm is blocked when the chosen route equals the driver's current route.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** The following are identical in both arms:

App version and build: Same release for dispatchers and drivers. The variant is a feature flag by dispatcher, not a different build.
Live Dispatch Board: 0 layout changes. Delivery status lives only in the reassignment confirmation, so BUG-2072 (stale board) is untouched.
Compliance checklist (B1a): It is also a "Now" item, so it must stay off in both arms during the test. If it ships to the pilot accounts mid-test, it moves the 31-min metric and the result can't be attributed to B6.
Other roadmap items: Shift Handoff Wizard (B3), Step Progress Indicator, AI ETA display, report auto-fill, mobile dashboard and training stay out of both arms.
Route Optimizer, scheduling and reassignment logic: The route change itself and its saving behavior are the same in both arms. Only the notification and status differ.
Other notifications and onboarding: Existing alerts, onboarding and training content are unchanged. There are no new compliance-flag alerts, no quiet-hours settings and no AI-generated text.
Accounts and time: Both arms come from the same 3 pilot accounts, over the same 4 weeks and the same night shifts. Randomize by dispatcher (62 each, 124 total), not by reassignment.
Measurement: The same CS-lead time-study and the same definition of "seen" in both arms. Note that the control arm has no Seen timestamp, so its baseline must come from the CS-lead time-study, not from the event log.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that Driver Alert Notifications v1 (a push alert to the driver on every confirmed route reassignment, with Sent → Delivered → Seen status shown in the confirmation) for night-shift fleet dispatchers (coordinators) at mid-size 3PLs will result in coordinators finishing route changes inside the platform instead of repeating them in WhatsApp, as measured by a 35% reduction in daily manual-workaround time per coordinator (31 → about 20 min) within 4 weeks. We will protect Live Dispatch Board usage (91%), alongside Route Optimizer usage (85%) and Core Dispatch CSAT (4.1) throughout the test.
- **Your shipping criteria (filled in):** We will SHIP if daily manual-workaround time per coordinator improves by ≥ 15% (about 4.6 min, from 31 to ≤ 26.4) at p < 0.05 (two-sided, 80% power, 62 coordinators per arm, 124 total) and Live Dispatch Board usage does not fall below 89% (a 2-point drop from 91%) after 4 weeks.

We will ITERATE if direction is positive but lift is below the 15% MDE.

We will KILL if the primary metric shows no improvement or moves negatively.

The read date is fixed at the end of week 4, no results reviewed before this date.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The hardest parameter was the guardrail boundary. My M3 files named the guardrails (91%, 85%, 4.1) but never said how far one can move before you act. M3 treated any drop as a kill, which is too strict to test, because normal noise would trigger it. I had to choose a tolerance with no data to back it, and the narrower B6 feature also made me lower the ship floor to 15% from the 35% target.
