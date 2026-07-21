---
name: decisions-log
description: Maintain a dated project decisions log with an every-session upkeep rule. Use when the user asks to log a decision, set up a decisions log, or record why something was decided, and at the end of any working session in a project that keeps a decisions log. Also use before proposing changes to anything a decisions log covers, to check whether the "improvement" was already considered and rejected.
---

# Decisions Log

A decisions log is the dated record of what was decided and why. Its job is to stop two failures: the project forgetting its own reasoning, and a well-meaning person (human or AI) "improving" something that is deliberately the way it is for legal, safety, or values reasons.

This is a *human*-facing record: the official, plain-English account a person reads. It is the canonical home for a decision and its rationale. If the project also gives an AI collaborator a persistent memory (see the **external-mind** skill), that memory *references* this log rather than keeping its own competing copy of why something was decided. When something is a decision and its reasons, it belongs here first.

## Entry format

One entry per decision, newest context at the top of the file or grouped by theme, whichever the existing log already does. Each entry:

```
**<Short decision title.>**
*Decision:* what was decided, concretely enough to act on.
*Why:* the actual reason, including the option that was rejected and why.
*Affects:* what parts of the project this touches.
*Status:* decided/standing, executed on <date>, superseded by <entry>, or under review.
```

Every entry carries a date. If a decision was made before the log existed, enter it under the date it was *recorded*, note its true origin ("decided earlier, during founding"), and cite where the record came from.

## Rules

1. **Log decisions, not activity.** "Chose processor X over Y because Y prohibits our content" belongs. "Fixed a typo" does not. The test: would someone six months from now need the reasoning?
2. **The why is the point.** A decision without its reason will be re-litigated and possibly reversed by someone who doesn't know what it protects. Load-bearing decisions (legal postures, safety rules, values commitments) get marked as such: "non-negotiable", "charter-level", or similar.
3. **Never silently delete or rewrite an entry.** Decisions get superseded by new dated entries pointing back at the old one. The log is append-mostly; its value is that it can be trusted as a record.
4. **Distinguish record from intent.** If something is the user's stated intention but not yet formally decided or written into governing documents, mark it as such. Don't let intentions harden into policy by transcription.
5. **Read before improving.** Before proposing a change to anything the log covers, check the log. If the change was considered and rejected, say so and cite the entry rather than proposing it fresh. If you believe the situation has genuinely changed, argue against the entry explicitly, on the record.

## Upkeep rule (every session)

At the end of any session in which a decision was made, before finishing:

1. Ask yourself what was *decided* this session, as opposed to done. Include decisions made implicitly ("we went with X" in passing counts).
2. Draft entries in the format above and add them to the log.
3. If a session's work executed a previously logged decision, update that entry's status line instead of writing a duplicate.
4. Report in one line which entries were added or updated.

This pass is standing policy, not something to ask permission for. If genuinely nothing was decided, say so in one line and move on.
