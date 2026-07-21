---
name: verify-by-real-use
description: "Verify a thing works by exercising it the way its real user will, not by trusting a proxy. The general principle behind any 'is it actually done' check, for ANY artefact — a game, a level, a UI, a document, a data export, a flow — not only code diffs. Use before reporting any build, feature, fix, game, or flow as done, working, verified, passing, or shippable, and treat it as a hard checkpoint whenever the evidence is a proxy: a green build, passing tests, a solver or automated checker, a headless run, an HTTP 200, or a string-grep, rather than the artefact being driven end-to-end. Especially important where a checker and reality can disagree: puzzle or level solvability, game feel, a UI that must render and hydrate, an auth or payment flow, anything where 'the code intends X' is not the same as 'X happens when a person does it'. Born from a puzzle game whose automated solver passed every level while the levels were unwinnable when actually played."
---

# Verify by real use

## The lesson

A proxy passing is not the real thing working. The failure that names this skill: a puzzle game had an automated solver that confirmed every level was solvable, the build was green, the checks passed — and when a human actually played, levels were unwinnable and the thing was broken. Every signal said "done." None of them was the game.

This is not a rare edge case; it is the default way "verified" lies. A model shipping its own work is the worst-placed to catch it, because it knows what the thing is *supposed* to do and reads the intention instead of the behaviour. The proxy measures the intention. Only real use measures the reality.

## Proxy versus real use

A **proxy** is anything that stands in for the real experience and can pass while the real experience fails:

- a green build, a clean typecheck, "it compiles"
- passing unit/integration tests, a headless run, a smoke script
- a solver, validator, or automated checker saying the artefact is valid/solvable/correct
- an HTTP 200, a successful API call, a row written to the database
- a string-grep confirming the code *contains* the thing
- your own reading of the code ("this function returns the right value, so the page must show it")

**Real use** is exercising the artefact through the same surface, and in the same role, as the person who will actually use it:

- a puzzle: *play it to completion* (and try to lose), don't just run the solver
- a UI change: *load the rendered page and interact with it* — it must render AND hydrate AND respond, not merely build
- an auth or payment flow: *complete a real login / a real transaction* on the deployed surface, as the user, not as a code path
- a game's feel or difficulty: *play several rounds*; "the numbers look balanced" is a proxy for "it feels right"
- a data transform: *open the output* and read it, don't trust the exit code
- anything with roles: drive it as the role that matters — logged-out visitor, second non-owner account, the anon API caller

The test for whether you have a proxy: **could this pass while the real experience is broken?** If yes, it's a proxy, and it does not, on its own, license the word "done".

## The rule

Before you call something working, verified, or shippable, drive it once through its real surface as its real user. If the only evidence you have is a proxy, you have not verified it — you have verified the proxy.

The stronger the proxy feels, the more it earns this. A solver that says "all levels solvable" is *more* dangerous than no solver, because it manufactures confidence. Treat a strong green signal as a reason to go look, not a reason to skip looking.

## When you can't drive it yourself

Sometimes you genuinely can't reach the real surface — no browser, no live credentials, a viewport that won't render, a device you don't have. Then:

1. **Say so, precisely.** Name what you verified (which proxy) and what remains unverified (the real use). "Build is green and the solver passes; **not** playtested by a human" is honest. "Verified" is not.
2. **Hand over the exact real-use check.** Turn "I couldn't verify" into a ten-second task for the owner: the exact URL to load, the level to play, the account to log in as, the button to click, what a pass looks like. Make it trivial for them to close the gap.
3. **Gate the claim on it.** Mark it an open verification: the thing is *provisionally* done, conditional on the real-use check coming back clean. Don't let a proxy-pass quietly harden into "shipped and working" in a status update.

Never launder a proxy result into a reality claim. "The tests pass" is a fact; "it works" is a different, larger claim that only real use can support.

## Where this shows up

- **Pre-ship:** this is the principle under **pre-ship-review**'s outsider-verification check — look at the deployed surface as a stranger, don't reason about it.
- **Deploy:** it's the "verify with a real action, not an assumption" step in **deploy-coordinator** — a green build is not a verified deploy.
- **Autonomous runs:** it's step 3 of the **autopilot** loop — "if you can't verify it, it is not done" — and the reason a long run doesn't accumulate a pile of proxy-passed, actually-broken work.

The habit is the same everywhere: find the real user, become them for a minute, and watch the thing actually happen.
