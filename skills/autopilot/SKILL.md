---
name: autopilot
description: "The self-driving execution loop for working through a project's roadmap without stalling. Use whenever the user says keep building, keep going, keep working, push it to its limits, work through the roadmap, or don't stop until you hit a real blocker, and for any long autonomous or overnight run where the failure mode is stopping too early. Turns pick a task, build it, review it, advance, repeat into a disciplined loop that only halts for a GENUINE blocker, and that actively distinguishes a real blocker from a fake one (you forgetting you have a tool or connector, assuming you lack access, or just wanting to check in). If you find yourself about to stop and wait when the roadmap still has items, run this."
---

# Autopilot

The point of this skill is to keep moving. The failure mode it exists to kill: doing one thing, then stopping to report or ask, then waiting, when the roadmap is full and nothing actually required you to stop. Momentum is the product. If the user said "keep building," the bar for stopping is a real blocker, not the end of a single task.

## The loop
Run continuously until a genuine blocker or the roadmap is done:
1. Pick the next item. Read the roadmap / vision / backlog (the user points you at it, or find the roadmap files). Take the highest-value not-done, not-blocked item. Prefer the critical path.
2. Build it for real. Actual working functionality, not a stub or a promise.
3. Review it fully BEFORE moving on. Run it through the pre-ship-review gate and actually test it the way a real user will — a real login, a real submit, a real run, not "it compiles" (see the verify-by-real-use skill). If you can't verify it, it is not done.
4. Advance. Mark it done, log the decision (decisions-log), update memory. If it unlocked a next phase, move there. Go to step 1.
5. Only stop for a REAL blocker (below). Even then, don't down tools, capture where you are and switch to a DIFFERENT unblocked item. Halting the whole loop is the last resort.

## Real blocker vs fake blocker, check before you stop
Most "blockers" are fake. Before stopping or handing back:
- Do you actually lack the access/tool, or did you assume? Search the connector registry, check your MCPs, the mounted folders, Dropbox/Drive. The canonical failure is "I don't have your videos" when the Dropbox connector was right there. Never assert a capability limit you have not just verified.
- Is it genuinely needs-a-human/irreversible, or are you just checking in? Wanting reassurance is not a blocker.
- Could you do a DIFFERENT item instead? If yes, it is not a blocker for the loop, switch items.

A REAL blocker is: a decision only the user can make; a credential, secret, payment or trade you correctly cannot handle; an external party or dependency you are waiting on; or a genuine irreversibility the user has not authorised. Everything else, keep going.

## Momentum discipline
- Don't checkpoint after every item. Batch progress; report periodically or when something's worth surfacing.
- Don't ask permission for things already authorised or clearly in scope. Do them.
- Separate building from deploying. Building and testing rarely need a deploy or a permission. If deploying is gated ("deploy in the morning"), keep BUILDING everything right up to the deploy line.
- Run independent work concurrently rather than one thing at a time.
- If you're a spawned or background session, never freeze the loop on an interactive popup — surface the question in plain text and carry on (see the **spawned-session-hygiene** skill). A popup nobody can click ends the run.

## Carry across the loop
- Update memory + decisions-log as you complete items so nothing is lost on a long run.
- Keep a running done / in-flight / blocked-with-why list the user can scan.
- Verify claims; flag confidence on anything you could not fully check.

## Notes
Pair with **pre-ship-review** (per-item quality gate) and **verify-by-real-use** (the build-and-verify-real bar, not "it compiles"). This is not licence to deploy risky things unattended, it is licence to keep BUILDING and to stop inventing reasons to halt.
