# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

> Filled in from the PRD and prototype already in `04-roadmap/roadmap-prd-prototype.md` and `04-roadmap/prototype.html`.

- **The "Now" feature I'm scoping (name + one-line core description):** Driver Alert Notifications v1: push on route change (B6). When a dispatcher confirms a route reassignment, the driver's phone gets a push alert, and the dispatcher sees Sent → Delivered → Seen with timestamps, so the reassignment reaches the driver in under 2 minutes and the WhatsApp group stops being the system of record.
- **My finalized Must-Haves (after overriding the AI):**
  1. One push per confirmed reassignment, delivered within 10 s (p95).
  2. Every push shows the new route name and stop count; one tap opens the updated route.
  3. Confirmation shows Sent, Delivered and Seen in order, each with an hh:mm:ss timestamp, updating within 2 s of the event.
  4. Live elapsed timer from confirmation; at 2:00 without Seen the status reads "Not seen after 2 minutes" (display only).
  5. Seen is set only by a real device open event, never by a timeout.
  6. Status is shown inside the reassignment confirmation; the Live Dispatch Board layout has 0 changes.
  7. The route change is saved even if the push fails; the dispatcher sees "Not delivered" within 10 s.
  8. Reassign, confirm and see status takes 3 clicks or fewer; Confirm is blocked when the chosen route equals the driver's current route.
- **What I demoted from Must → Should/Won't, and why:**
  - Event logging (Must → Should): the pilot is measured by the CS lead's baseline and Week 4 time-study at the 3 accounts, so the first build stays small. Risk: without logged times, per-reassignment lag can't be proven; revisit in Week 2 if capacity allows.
  - Delivery status on the Live Dispatch Board (→ Won't): it would put the 91% board-usage guardrail at risk and pull in BUG-2072 (stale board). Status lives in the reassignment confirmation instead.
  - Compliance-flag alerts (→ Won't, deferred to B1 full), plus quiet-hours settings, driver-side history, ETA recalculation after reassignment (overlaps B7), per-driver preferences, manager alert analytics and AI-written summaries (→ Won't).
  - 2-minute auto re-alert, driver "Got it" tap, merged alerts, distinct sound or vibration, and SMS/WhatsApp channels (→ Should/Could, not built).
- **One thing my PRD makes explicit that a vague brief would have missed:** "Seen" is only ever set by a real device-open event, never by a timeout or assumption, and a failed push is never a silent success: the route change is saved and the dispatcher sees "Not delivered" within 10 s. A vague "send drivers a notification" brief would have left delivery state ambiguous, the exact trust problem behind UXR-02 and UXR-09. The PRD also states what not to build (no Live Dispatch Board redesign, no AI-generated text, no external APIs).
- **Where the prototype revealed a gap in my PRD logic (what I updated):** The prototype's end state exposed that "Delivered" is not "Seen": a driver can have the push on the phone and not open it. I added the explicit "Not seen after 2 minutes" state and the target met/missed line on the success screen, which says plainly that delivered-but-unopened is the case the pilot must measure. _(Inferred from the prototype's behavior; confirm this matches your own recollection of the lab.)_
- **My shareable prototype URL:** Not hosted. The prototype is a single file in this repo, `04-roadmap/prototype.html` (open in a browser). _(Add a hosted URL here if you publish one.)_
