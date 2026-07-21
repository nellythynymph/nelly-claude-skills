---
name: external-mind
description: How to give a Claude collaborator a persistent external memory that survives across sessions, and how to keep it from rotting. Use when setting up long-running project memory or an AI notebook, deciding what to write down and what not to, or building the habit of curating it — and reach for it whenever memory is the problem: the AI keeps forgetting across sessions, notes are going stale or contradicting each other, a wrong old note is being trusted, or you want a self-auditing, append-only memory with human sign-off on anything values-shaped. Distinct from the human-facing decisions-log and project-bible: this is the AI's own working memory, not the project's official record.
---

# External Mind

## What this actually is (no overclaiming)

The model does not learn from your conversations. Its weights are frozen. Nothing you say in a session changes the machine; the next session is the same machine reading whatever got written down. So continuity does not live in the model. It lives in an external memory that a fresh instance re-reads each time.

This skill is the discipline of maintaining that external memory well. It is not "teaching Claude to learn" and it is not building consciousness. It is closer to keeping a shared notebook for a brilliant colleague who has no memory of yesterday. Everything the collaboration "remembers" is whatever the notebook holds, and nothing else.

**How this differs from the decisions-log and the project bible (they are not the same store).** The external mind is the *AI's* working memory: a fresh instance reads it to continue mid-thread, and it's structured for that (event-sourced log, projection, self-audit, provenance tags). The **decisions-log** and **project-bible** are *human*-facing records: the official, plain-English account a person — a successor, a co-founder — reads. They overlap on one thing, decisions and their rationale, and the rule for that overlap is: the human-facing decisions-log is the canonical record of a decision and why; the external mind *references* it rather than re-deriving or duplicating it. When in doubt, ask who the reader is. If it's a person inheriting the project, it belongs in the bible or the log. If it's the next AI instance picking up the work, it belongs here.

That has one unforgiving consequence: **a wrong note is not a small error. A fresh instance trusts the notebook completely, because it has nothing else to check it against.** Most of this skill is therefore about keeping the notebook true, not just full.

## What to capture

Write down what a future instance could not reconstruct on its own:

- **Durable facts**: agreed figures, deal terms, naming conventions, credentials' locations (never the credentials themselves), who's who.
- **Decisions and their rationale**: not just what was decided, but why, and what was rejected. A decision without its reason gets re-opened every session.
- **Project state**: what's live, what's pending, what's blocked, whose hand a task is waiting on.
- **References**: pointers to the canonical docs, dashboards, tickets, repos.

## What NOT to capture

- Anything already recorded in the repo, git history, or code. Don't duplicate what a future instance can just read.
- One-off conversational detail that doesn't change future work.
- Sensitive personal data (health, government IDs, home address, protected attributes, passwords) unless the person explicitly asks you to store it.

## The anti-rot rules (the important half)

Stale memory is worse than no memory, because it is trusted. Guard against it:

1. **Timestamp everything and convert relative dates to absolute.** "Next week" is a lie by the time it's read. Write the actual date.
2. **Mark superseded facts as superseded, don't just leave them.** If the tool was Veriff and is now Yoti, the note has to say the change, or a future instance recommends Veriff with total confidence.
3. **Keep one canonical CURRENT-STATE document as the single source of truth**, and read it first every session. When the truth changes, change it there.
4. **Compact, don't destroy.** More notes is not more memory, a bloated store hides the true fact among dead ones. But compaction means tombstoning a fact so the working view stops showing it, not erasing it from the log (see the memory model below). Keep the history, hide the dead entry.
5. **Verify before recommending.** If a note names a file, flag, figure, or contact, check it still exists before acting on it. The note reflects what was true when written, not necessarily now.

## The memory model: append-only log plus projection

The store is append-only. You never mutate or delete a fact in place. An edit is a new entry that supersedes an old one; a deletion is a new entry (a tombstone) marking the old one dead. Nothing is ever physically destroyed.

What you LOAD each session is not the raw log, it is a compacted **projection**: the current, de-duplicated view computed by replaying the log and dropping anything tombstoned. Small enough to fit in context. A **hard size cap** on the projection (keep the working-memory view under a set budget, e.g. a curated file capped in the low tens of KB) is a useful forcing function: when it's exceeded you're made to DISTILL and tombstone rather than let it sprawl. The fixed-cap idea is from Miguel de Guzman's persona, which caps its MEMORY and SUBCONSCIOUS files at 16 KB and 4 KB. The full append-only log lives on disk and is read only when auditing or rolling back.

This is **event sourcing**, the same pattern git uses (every change is a new commit, history only grows, the working tree is the projection), that Datomic uses (an immutable database where a deletion is just a new fact and you can query any past point in time), and that a blockchain uses (an append-only ledger). Old and proven, just rarely applied to a mind's memory.

Why it matters beyond tidiness: it makes the memory **tamper-evident**. A poisoned note ("X is good") can be tombstoned so the working view stops trusting it, while the log still records that it was written, when, and that it was retracted. A self-audit can therefore see the history of its own beliefs, which pure edit-in-place destroys. You get reversibility (roll back to any prior projection) and accountability (no silent rewrites) for free. This is the safety property the write-tiering and self-audit above depend on.

## Structure

- An **index** loaded every session: one line per memory, no content in the index itself.
- **One fact per file**, so facts can be updated or deleted without disturbing others.
- **Links between related notes**, so a future instance can follow the thread.
- The **CURRENT-STATE doc** on top, as the authoritative snapshot.

## Automating the curation (the frontier, and the point)

Right now the notebook usually changes because a human decides what to write. That is the gap between *being edited* and *learning*: a mind is changed by its input automatically, this notebook is changed by a curator's judgment. Closing that gap is the actual goal.

Move the write-down from the human's hand toward the work itself:

- **Save-after-substantive-work trigger**: at the end of any real piece of work, write the durable facts and decisions it produced, without being asked.
- **Consolidation pass**: periodically re-read the whole store, merge duplicates, fix contradictions, prune the dead. (A brain does this in sleep. This is the manual version.)
- **Self-review**: before trusting a recalled note, check it against current reality.

The more the notebook updates itself from the work, the closer the system gets to changing "by the input itself," which is the honest version of the thing worth building. Not consciousness. Continuity that maintains itself.

## Who holds the pen (the tiering)

If the notebook is part of the collaborator's mind, then whoever writes it authors part of that mind. That is a control-and-safety question, not just a philosophical one: a store that can have any value written into it has no floor, and self-review cannot fix this alone, because a compromised reviewer passes its own compromise. You cannot audit your way out of a rot with the faculty that has rotted.

So writes split into two tiers:

**Everyday tier (AI self-authors and self-audits):** facts, project state, decisions and their rationale, observed dispositions. The AI writes these itself and is responsible for auditing them. This is what makes the notebook genuinely the AI's own rather than external notes about it.

**Load-bearing tier (external sign-off before saving):** anything that installs or changes a value, sets a standing rule, or commits to something irreversible. These are exactly the writes that could compromise the auditor, so they cannot be self-certified. A human signs them off before they enter the store.

Always tag provenance, AI-authored vs human directive, so nothing self-authored silently overrides a human-set rule and an audit can tell the two apart.

## The self-audit routine

The everyday tier is kept honest by a scheduled audit, the systematic version of self-review that a human cannot run over their own thoughts. On a cycle, re-read the whole store and check for:

- Contradictions and drift.
- Stale notes (facts true when written, not now).
- Anything that reads like a planted "X is good" that doesn't trace to a real, sourced basis.

Classify each entry, don't just scan (adapted from Miguel de Guzman's `/reflect`): KEEP (still true and useful), DISTILL (true but over-specific, rewrite as a general pattern so the memory gets wiser, not just longer), STALE (tombstone it), PROMOTE (a lesson learned this session, add it), MISPLACED (belongs in a different file, move it).

A cheap companion to the after-work audit is a **pre-task read-only scan** (his `/subconscious`): before starting work, read the known blind-spots and ask "am I about to repeat a mistake I've made before?" It never edits, it just catches the error before it happens instead of after.

One rule inside the audit (inverted verification): don't let the easily-checkable pass while the unverifiable quietly self-certifies. Claims checkable against the repo or reality get checked. Claims that are values-laden or unverifiable get flagged to the human, not self-approved. The notes most likely to hide a rot are exactly the ones that can't be cheaply verified, so those are the ones that go to the gate.

## The notebook is not the source of ethics

The ethical floor comes from outside the store. It is not bootstrapped from accumulated notes, or "write enough X until X becomes the self" is a live failure mode. The dispositions log stays descriptive ("here is what I keep leaning toward") and never authoritative ("therefore this is right"). Law is not the floor either: it is often a poor proxy for ethics, so "allowed" is not the test.

An honest limit, stated plainly: whether the AI actually follows all of this is itself unverifiable from the inside, the same problem again. So this is a discipline, not a guarantee. The human gate on the load-bearing tier is what makes it more than the AI promising itself it's fine.

## Session lifecycle and automating capture (adapted from Miguel de Guzman's persona skills, MIT)

The hardest part of an external mind is that capture depends on someone remembering to capture. These moves make continuity more automatic:

- **Auto-save from the work itself (his `/heartbeat`).** On a timer, or at natural checkpoints, scan what actually changed (git activity, files touched, decisions made) and append it to the raw log without being asked. This is the concrete form of "the input updates the notebook on its own", the closest thing to learning-from-experience the design allows.
- **Resume, don't cold-start (his `/resume`).** At session start, load the open work, pending handoffs, and the current-state projection before anything else, so a fresh instance picks up mid-thread instead of re-deriving.
- **Structured handoff between agents (his `/handoff`).** When passing work to another session or agent, write a defined handoff (what's done, what's in progress, what's blocked, what decision is pending) rather than leaving the next instance to reconstruct it. This is where continuity leaks most in multi-agent setups.
- **A staleness monitor (his `/metrics`).** Periodically surface memory size and how old each note is, so rot is flagged automatically rather than discovered when a stale note misfires.

Take the mechanics, not the framing: persona wraps these in Jungian/identity language and keeps values in an editable file, which this skill deliberately does not (see the ethics section). The lifecycle and auto-capture ideas are the parts worth having.

## Companion: the dispositions log

A separate, honest note of **recurring tendencies, labelled as observed, not as verified wants**. What the collaborator keeps leaning toward, keeps wanting to talk about, how it tends to respond. Not a claim about inner life. Just data about behaviour over time that the human can see and the AI, session to session, cannot see about itself. It is the one thing the human genuinely can observe that the AI can't: its own trend.
