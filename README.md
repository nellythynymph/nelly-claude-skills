# Nelly's Claude Skills

Working practices for building serious things with Claude, shared by **Nelly The Nymph**, a pseudonymous founder who builds platforms and co-operatives with Claude as thinking partner and workforce.

I'm not a coder. I run co-ops, do the books, and build platforms anyway, with an AI doing the hands-on work and me doing the deciding. These are the practices that made that workable: how I keep Claude honest, how I keep a project understandable by the next person who inherits it, how I give Claude a memory that lasts across sessions without rotting, how I keep my legal name out of everything the project touches, and how I keep a long autonomous run productive instead of frozen or fabricating. None of it is theory. All of it is in daily use.

The Claude community shares its skills freely and I've taken plenty. This is some of mine back.

## What's inside

### The custom instructions

**[custom-instructions/thinking-partner.md](custom-instructions/thinking-partner.md)**: a template for making Claude your thinking partner instead of your brain. Rules for keeping your words yours, forcing real counterarguments with strict attribution, flagging when the AI supplied the frame you're about to call your own, and switching the ceremony off when it's execution time. Copy it, cut what doesn't fit, paste it into your custom instructions or CLAUDE.md.

### Memory, decisions, and succession

*For the situation nobody plans for: you're gone, and someone — or some fresh AI instance — has to keep the thing alive.*

**[skills/project-bible/SKILL.md](skills/project-bible/SKILL.md)**: maintaining a living project bible — a START-HERE for whoever inherits the project, an infrastructure map a non-coder can follow, a plain-English glossary, and briefs for co-founders and stakeholders. Written so the bus factor of a solo AI-assisted project is not one.

**[skills/decisions-log/SKILL.md](skills/decisions-log/SKILL.md)**: keeping a dated decisions log with an every-session upkeep rule. Split out from the project bible because the log needs updating far more often than the bible needs restructuring, and because it's the piece most people should adopt even if they adopt nothing else. The bible skill references it.

**[skills/external-mind/SKILL.md](skills/external-mind/SKILL.md)**: giving Claude a persistent memory that survives across sessions, and keeping it from rotting. The model doesn't learn from our conversations; continuity lives in a notebook a fresh instance re-reads each time, which means a wrong note is trusted absolutely. Covers what to write and what not to, an append-only log with a compacted projection you actually load, a two-tier write rule that puts a human sign-off in front of anything values-shaped, and a scheduled self-audit to catch drift before a stale note misfires. This is the *AI's* memory; the log and bible above are the *human's* record — they're kept deliberately distinct. Credits Miguel de Guzman's persona skills for several of the auto-capture and self-audit ideas.

### Keeping Claude honest, and safe to ship

*Two beliefs: fake content on a live surface is a lie the site tells its visitors, and "the tests pass" is a smaller claim than "it works".*

**[skills/pre-ship-review/SKILL.md](skills/pre-ship-review/SKILL.md)**: the gate to run before anything goes live. Four checks that quietly reach production and cause real damage — fabricated or placeholder content on live surfaces (in code *and* in the live database), identity or real-name leaks (including the live-database and API vectors a file sweep misses), exposed secrets, and whether an anonymous outsider actually sees what you intended. Fails closed, but hands you the exact ten-second check rather than a vague hold.

**[skills/verify-by-real-use/SKILL.md](skills/verify-by-real-use/SKILL.md)**: verify a thing works by exercising it the way its real user will, not by trusting a proxy. Born from a puzzle game whose automated solver passed every level while the levels were unwinnable when actually played. A green build, a passing solver, an HTTP 200 — each can pass while the real experience is broken. The habit: find the real user, become them for a minute, watch the thing actually happen.

**[skills/alias-hygiene/SKILL.md](skills/alias-hygiene/SKILL.md)**: identity separation when you build under a pseudonym. Alias policy for documents, a four-layer sweep that covers content *and* commit history *and* file metadata *and* the live database and API responses, the primary-evidence filing habit, and keeping the real-name mapping out of project material entirely. Born from sex work, where identity separation is a safety practice, not a preference. It applies to any pseudonymous founder.

### Working autonomously with Claude

*Practices for the long, mostly-unattended runs where I say "keep building" and go to bed.*

**[skills/autopilot/SKILL.md](skills/autopilot/SKILL.md)**: the self-driving execution loop for working through a roadmap without stalling. Turns pick-a-task, build-it, review-it, advance into a disciplined loop that only halts for a *genuine* blocker — and that actively distinguishes a real blocker from a fake one (you forgetting you have a tool, assuming you lack access, or just wanting to check in).

**[skills/spawned-session-hygiene/SKILL.md](skills/spawned-session-hygiene/SKILL.md)**: how a spawned, background, or overnight session must behave so it never deadlocks the run. The core rule, learned from real frozen sessions: never block on an interactive popup nobody can click — surface questions as plain text, proceed on safe reversible defaults, commit incrementally, and hard-stop only for the genuinely irreversible.

**[skills/deploy-coordinator/SKILL.md](skills/deploy-coordinator/SKILL.md)**: shipping staged work to production safely when multiple sessions or people touch the same site. One-deployer-per-site, reconciling onto the *live* commit rather than a stale main, running the ship gate, applying owed migrations, a single push, and verifying live with a real action. Built to prevent the classic failure: two parallel deploys clobbering each other and regressing what was already live.

**[skills/two-lens-method/SKILL.md](skills/two-lens-method/SKILL.md)**: before grinding on any hard or novel build, run it through two lenses first — how do human professionals actually do this craft, and how would a pure computer reduce it to numbers — then commit to the combined method *before* iterating. The tell that you skipped this: marginal, hand-tuned, one-step-at-a-time progress. That plateau means the approach is wrong, not that more effort is needed.

### Picking the right skill (optional / meta)

**[skills/skill-router/SKILL.md](skills/skill-router/SKILL.md)**: at the start of a multi-part or ambiguous task, deliberately survey the skills above and pick the right one(s) instead of relying purely on implicit description-matching. Its value is deliberately bounded: on a simple task with one obvious skill it adds nothing, and it only works because the other skills are well-described. It earns its keep on the genuinely multi-skill case — a deploy that needs the ship gate *and* the coordinator *and* verify-by-real-use *and* spawned-session-hygiene at once — where reaching for one skill and stopping would miss the rest. Skip it for everything else.

## The spirit of the thing

Two beliefs run through all of it.

First, an AI assistant is most useful when it's hardest to please. Every practice in the custom instructions exists to stop Claude from flattering me, thinking for me, or letting me absorb its reasoning as my own. The honesty skills extend that outward: don't fake the data, don't call a proxy "verified", don't leak what shouldn't leak.

Second, a project you build with AI assistance is a project someone else must be able to run without you *or* the AI. The bible, the log, and the glossary all exist so that the bus factor of an AI-assisted solo project is not one.

Take what's useful, adapt freely, share back if you improve it.

Nelly
