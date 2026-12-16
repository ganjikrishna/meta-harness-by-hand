# Running a Meta-Harness by Hand

By Vinay K Ganji Krishna
Written December 16, 2026

A harness turns one model into one agent. A meta-harness sits above many harnesses and answers four questions for every run: who is allowed to act, what it may touch, what it costs, and how we know the result is true.

I have been running that layer by hand across Claude, Codex, and Pi, with a manager seat above a small fleet of agents. This note stakes the design and the dates in public. It describes the system at a generic level only.

## How it flows

```mermaid
flowchart TD
    H[Human: asks, decides, approves] --> M[Manager seat: judgment and dispatch]
    M --> F[Fleet: named roles, scoped work]
    F --> G{Gate: tested, checked, matches the ask?}
    G -- No --> F
    G -- Yes --> R[Report: tested line first, NOT VERIFIED line]
    R --> H
```

```mermaid
flowchart LR
    A[Ask in human words] --> B[Cheapest verifiable seat]
    B --> C[Build]
    C --> D[Cold test, ordinary work]
    D --> E{Pass?}
    E -- No --> C
    E -- Yes --> F[Human sees it]
```

## The system

1. Manager seat. One seat owns judgment, dispatch, spot checks, and reporting. Execution is delegated. The manager does not do the heavy lifting and does not grade work on another seat's word alone.
2. Fleet with named roles. Each agent has a role, a scope, and a strike count. Repeated corrected mistakes have consequences. A replacement seat is briefed in full at creation, never empty.
3. Gates before eyes. Nothing reaches the human unless it first matches what was actually asked, in the human's own words and given reference. A miss gets one plain line. Fixing happens on the agent side.
4. Tested line first. Every report opens with whether the reporting seat tested it herself, in what chair, what was clicked, and what happened, plus a NOT VERIFIED line naming what was not checked. A relayed pass is never reported as tested. Scripted checks are not a user pass.
5. No blind confirmations. Check it yourself, or say plainly you did not check and name whose record it rests on. Validate, not just confirm.
6. Keep Uncertainty Marked Upfront. Uncertainty is stated at the top of a report, not buried at the bottom.
7. Token governance. The cheapest verifiable seat wins. Expensive seats are reserved for quality critical judgment. Spend is judged across the whole fleet, not per chat.
8. Share is complete on acknowledgment. A handoff is not done when it is sent. It is done when the receiving seat has visibly acknowledged and filed it. The sender owns the follow-up.
9. Mistakes report up. A mistake found in any seat is reported to the manager seat as it is found, so the lesson lands once and binds everyone.
10. Rosters from records, not pulses. A complete list is built from each item's own record, never from status summaries alone.

## Dated rules, as they were set

- November 25, 2026: break-it testing. Build like a builder, test like someone who is going to break it. Cold, as a stranger, from a fresh copy. Outside eyes before anything is called final.
- November 26, 2026: mistakes report up, and a strike ladder binding every seat including the manager.
- November 27, 2026: ask-match gate, and share complete only on acknowledgment.
- December 3, 2026: hands-on rule. Every managing seat tests the work itself, with its own hands, before calling anything final, in every project.
- December 5, 2026: no skimming. Every job detailed and thorough, line by line, counts that add up.
- December 11, 2026: no blind confirmations anywhere, and every report opens with the tested line and a NOT VERIFIED line. Keep Uncertainty Marked Upfront became the method for all work.

## Why this layer matters

Models commoditize. Harnesses multiply. The value moves to the layer that decides which model runs, with what permissions, at what cost, and with what proof. That layer is governance, and governance is a design problem, not a prompt.

This is lived practice, not a pitch. The rules above exist because each one was paid for by a real failure that reached a human who should never have seen it.

Vinay K Ganji Krishna, December 16, 2026
