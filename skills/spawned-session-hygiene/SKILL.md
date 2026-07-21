---
name: spawned-session-hygiene
description: "How a spawned, delegated, background, autonomous, or overnight session must behave so it never deadlocks the run. Use whenever you spawn, delegate to, or write the brief for a sub-session, subagent, background task, or unattended run that another session drives or that no human is watching in real time. The core rule: never block on an interactive popup or question prompt — an orchestrator or an absent human cannot answer it, so the whole run freezes. Surface every question as plain text in your output, proceed on a safe reversible default and note it, commit incrementally so a restart loses nothing, and hard-stop to wait only for genuinely irreversible or material decisions. Born from repeated real deadlocks where an interactive question popup froze an autonomous session nobody could click."
---

# Spawned-session hygiene

## The failure this kills

An interactive popup in a session nobody is watching is a deadlock. It happened repeatedly: an autonomous build session hit an internal decision, raised it as an interactive question prompt, and stopped dead — the orchestrator driving it can't click a popup, and the human was asleep or elsewhere. The run didn't fail loudly; it just *waited*, forever, on a dialog no one could answer. Hours of unattended runway, burned.

The rule that prevents it is simple and absolute for these sessions: **plain text, never a blocking popup.** A question you speak in your output can be read and answered whenever someone looks. A question trapped in an interactive prompt stops everything until someone who may never come clicks a button.

## Who this applies to

Any session that is not being watched turn-by-turn by a human who can answer a dialog:

- a subagent or sub-session spawned and driven by another session (the orchestrator)
- a background task, scheduled/cron run, or remote/headless agent
- an overnight or long autonomous run (see the **autopilot** skill)
- a delegated deployer (see **deploy-coordinator**)

If you are one of these, or you are *writing the brief* for one, this skill is in force.

## The rules

1. **Never block on an interactive question/popup.** Whatever the harness's interactive-question mechanism is, do not use it to *gate* progress in an unattended session. It's the one move that can freeze the whole run.
2. **Surface questions as plain text.** When something needs the human, write it plainly in your output — the question, the options, your recommendation, and what you did in the meantime. It costs nothing and it's answerable asynchronously.
3. **Proceed on a safe, reversible default; note it.** For anything you can undo, pick the sensible default, keep moving, and record the assumption so it can be reviewed. Momentum on a reversible guess beats a frozen run on a certainty.
4. **Hard-stop only for genuinely irreversible or material decisions.** A real halt is warranted for the irreversible, the destructive, the money-moving, the identity- or safety-critical, or a values call only the owner can make. Even then, don't freeze on a popup — state the decision in text, do any safe preparatory work around it, and switch to a different unblocked item if one exists.
5. **Commit incrementally so a restart is cheap.** Unattended runs get interrupted. Commit (or checkpoint) work as you go so a kill-and-resume loses nothing and doesn't re-ask what was already settled.

## Writing the brief for a spawned session

The best way to avoid mid-run questions is to pre-answer them. When you spawn or brief one:

- **Pre-bake the known decisions** into the brief: which branch/base, which target, ship-authorised or build-only, which defaults are pre-approved, what is explicitly out of scope. Every decision you settle up front is one the session can't deadlock on.
- **State the standing rule explicitly:** "plain text only, never a blocking popup; proceed on safe reversible defaults and note them; stop only for irreversible/material decisions."
- **Say what 'done' and 'blocked' look like** so the session reports in a form the orchestrator can act on without a dialog.
- **Give it the escape hatch:** if blocked on one item, switch to another rather than halting the whole run.

## Why this is safe, not reckless

This is not "never ask the human". It's "ask in a medium the human can actually answer, and don't stop the world while you wait". The human still decides everything material — they just read it as text and answer when they're back, instead of finding the run frozen on a popup from six hours ago. Reversible defaults keep momentum; the irreversible still waits. That combination is what lets an unattended run be both productive and safe.
