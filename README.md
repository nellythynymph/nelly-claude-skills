# Nelly's Claude Skills

Working practices for building serious things with Claude, shared by **Nelly The Nymph**, a pseudonymous founder who builds platforms and co-operatives with Claude as thinking partner and workforce.

I'm not a coder. I run co-ops, do the books, and build platforms anyway, with an AI doing the hands-on work and me doing the deciding. These are the practices that made that workable: how I keep Claude honest, how I keep a project understandable by the next person who inherits it, how I give Claude a memory that lasts across sessions without rotting, and how I keep my legal name out of everything the project touches. None of it is theory. All of it is in daily use.

The Claude community shares its skills freely and I've taken plenty. This is some of mine back.

## What's inside

**[custom-instructions/thinking-partner.md](custom-instructions/thinking-partner.md)**: a template for making Claude your thinking partner instead of your brain. Rules for keeping your words yours, forcing real counterarguments with strict attribution, flagging when the AI supplied the frame you're about to call your own, and switching the ceremony off when it's execution time. Copy it, cut what doesn't fit, paste it into your custom instructions or CLAUDE.md.

**[skills/project-bible/SKILL.md](skills/project-bible/SKILL.md)**: a skill for maintaining a living project bible: a START-HERE for whoever inherits the project, an infrastructure map a non-coder can follow, a plain-English glossary, and briefs for co-founders and stakeholders. Written for the situation nobody plans for: you're gone, and someone who doesn't code has to keep the thing alive.

**[skills/decisions-log/SKILL.md](skills/decisions-log/SKILL.md)**: a skill for keeping a dated decisions log with an every-session upkeep rule. Split out from the project bible because the log needs updating far more often than the bible needs restructuring, and because it's the piece most people should adopt even if they adopt nothing else. The bible skill references it.

**[skills/external-mind/SKILL.md](skills/external-mind/SKILL.md)**: a skill for giving Claude a persistent memory that survives across sessions, and keeping it from rotting. The model doesn't learn from our conversations; continuity lives in a notebook a fresh instance re-reads each time, which means a wrong note is trusted absolutely. It covers what to write down and what not to, an append-only log with a compacted projection you actually load, a two-tier write rule that puts a human sign-off in front of anything values-shaped, and a scheduled self-audit to catch drift before a stale note misfires. Credits Miguel de Guzman's persona skills for several of the auto-capture and self-audit ideas.

**[skills/alias-hygiene/SKILL.md](skills/alias-hygiene/SKILL.md)**: a skill for identity separation when you build under a pseudonym: alias policies for documents, sweep procedures that cover content *and* commit messages *and* file metadata, the primary-evidence filing habit, and keeping the real-name mapping out of project material entirely. Born from sex work, where identity separation is a safety practice, not a preference. It applies to any pseudonymous founder.

## The spirit of the thing

Two beliefs run through all of it.

First, an AI assistant is most useful when it's hardest to please. Every practice in the custom instructions exists to stop Claude from flattering me, thinking for me, or letting me absorb its reasoning as my own.

Second, a project you build with AI assistance is a project someone else must be able to run without you *or* the AI. The bible, the log, and the glossary all exist so that the bus factor of an AI-assisted solo project is not one.

Take what's useful, adapt freely, share back if you improve it.

Nelly
