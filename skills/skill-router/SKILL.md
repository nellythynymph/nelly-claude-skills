---
name: skill-router
description: "At the start of a non-trivial task, deliberately survey the available skills and decide which one(s) to invoke, instead of relying only on implicit description-matching. Use when a task is multi-step or ambiguous, when several skills might apply and could compete or combine, when you're unsure which skill fits, or when a task changes shape partway through and a different skill now applies. Its whole value is bounded by how well-written the skill descriptions are: it cannot rescue a skill whose description doesn't say when to fire, and for a simple task with one obvious skill it adds nothing. Reach for it when the risk is picking the wrong skill or missing that two skills should run together, not for the easy single-skill case."
---

# Skill router

## What this is for, and what it is not

Skills are normally selected implicitly: each one advertises itself in a `description`, and the description that matches the task gets used. That works well for a task with one clear owner. It fails in three specific situations, and this skill exists for exactly those:

1. **A task needs several skills together** and implicit matching fires the loudest one and stops (e.g. a deploy that needs deploy-coordinator *and* pre-ship-review *and* verify-by-real-use).
2. **Two skills compete** and the wrong one wins on surface keywords (e.g. "verify this works before we ship" could pull pre-ship-review, verify-by-real-use, or deploy-coordinator — they are not interchangeable).
3. **The task changes shape mid-flight** — you started building and now you're deploying — and the skill selected at the start is no longer the right one.

**Be honest about the ceiling.** This router is only ever as good as the descriptions it reads. It cannot make a badly-described skill fire at the right time; the fix for that is a better description, not this router. For an unambiguous single-skill task ("read this PDF"), running this router is pure overhead — skip it. Use it when the *selection itself* is the hard part.

## The procedure

1. **Decompose the task into its sub-jobs.** Write the two-to-five things this task actually requires, in plain terms. "Deploy the staged games build" decomposes into: reconcile branches, check nothing fake/leaking ships, get it live safely, confirm it actually works live. Selection is easy once the sub-jobs are explicit; it's hard when the task is one undifferentiated blob.
2. **Match each sub-job against the roster**, not the task as a whole. Read the available skill descriptions and, for each sub-job, name the skill whose trigger it hits — or "none, handle natively". One task can legitimately map to several skills.
3. **Resolve competitions with the known boundaries** (below). When two skills both look right, the tie is usually already settled by an explicit reference-vs-gate or audience distinction in their descriptions.
4. **Invoke the chosen skill(s), in order.** If a sub-job maps to no skill, do it natively — don't force a skill that doesn't fit. If nothing maps, say so and proceed; a router that invents a match is worse than none.
5. **Re-run steps 1–4 at phase transitions.** When the work crosses from deciding to building, or building to shipping, the right skill changes. Re-survey rather than riding the original choice.

## Known boundaries in this set

These are the ties implicit matching most often gets wrong. Encode them here so selection is deliberate:

- **verify-by-real-use vs pre-ship-review vs deploy-coordinator.** verify-by-real-use is the *general principle* (a proxy passing ≠ the thing works) and applies during development, to any artefact. pre-ship-review is the *four-check gate* (content honesty, identity, secrets, outsider) run specifically before going live. deploy-coordinator is the *mechanics of shipping* when multiple sessions touch one site. A "does it actually work" question mid-build → verify-by-real-use; an "is it safe to ship" question → pre-ship-review; a "how do I get it live without clobbering" question → deploy-coordinator. A real deploy often needs all three.
- **alias-hygiene vs pre-ship-review (identity).** alias-hygiene is the *reference* (the full identity sweep, any time). pre-ship-review is the *gate* that invokes it at ship time. Reach for alias-hygiene to do a sweep; pre-ship-review when the trigger is "about to go live".
- **external-mind vs decisions-log vs project-bible.** Split by *reader*. external-mind is the *AI's* working memory. decisions-log and project-bible are the *human's* record. Decisions + rationale live in the human log; the AI memory references it.
- **autopilot vs spawned-session-hygiene.** autopilot is about *not stopping early* (real vs fake blocker) on a long run. spawned-session-hygiene is about *not deadlocking* a delegated/background run on an un-clickable popup. A long run usually wants both.
- **two-lens-method** is upstream of all of these: it fires at the *start* of a hard build, to choose the approach, before any of the execution/ship skills apply.

## Output

State, briefly: the sub-jobs you identified, the skill chosen for each (or "native"), and — where two competed — one line on why the winner won. Then invoke them. Keep it to a few lines; this is a routing decision, not a report.
