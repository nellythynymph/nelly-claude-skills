---
name: deploy-coordinator
description: Ship staged work to production safely when multiple sessions, branches, or people touch the same site. Use whenever you're about to deploy, push to prod, release, or "deploy everything that's built", and especially when more than one session could push to the same site at once. Enforces one-deployer-per-site (merge-queue), reconciling onto the LIVE commit rather than a stale main, running the ship gate, applying owed migrations, a single push, and verifying live with a real action rather than an assumption. Built to prevent the classic failure: two parallel deploys clobbering each other and regressing what was already live.
---

# Deploy Coordinator

The job of a deploy is not "get my branch live". It is "get my branch live **without losing anything already live** and **without racing another deployer**". Most production damage in a multi-session project comes from ignoring the second half.

## The one rule that prevents most disasters

**One deployer per site at a time.** Never let two sessions push to the same site's production concurrently. Parallel pushes clobber each other: whoever deploys last wins, and everything the other deployer built is silently reverted. If several sessions have staged work for the same site, they form a **queue**, not a race. Pick one deployer, consolidate everyone's work into it, deploy once.

Before you deploy, confirm no other deployer is mid-flight for that site. If one is, either wait, or make yourself the sole deployer and have the others stand down. When you spawn or designate a deployer, say explicitly: "you are the sole deployer for <site>."

## Reconcile onto LIVE, never onto stale main

In a project where multiple sessions work in parallel, **`main` (or the default branch) drifts behind what is actually live in production.** Fixes get deployed straight from feature branches or hotfix commits that never landed on main. So:

- Do **not** fast-forward main and deploy main. That reintroduces whatever main is missing and regresses live features.
- Identify the **actual live commit** (what the hosting project last deployed), and reconcile the staged feature branches **onto that commit** by cherry-pick or targeted merge.
- After reconciling, diff against live and sanity-check that nothing already-live (other wings, admin panels, previously shipped fixes) has disappeared.

If you can't determine the live commit with confidence, stop and find out before pushing. Deploying from the wrong base is how you regress production.

## The deploy sequence

1. **Enumerate** every staged branch that should go in this deploy. Don't assume you know them all; list branches and inspect recent commits.
2. **Reconcile** them onto the live commit (above), resolving conflicts.
3. **Build.** Fix conflicts and build breaks.
4. **Apply owed database migrations** as part of the deploy, so the shipped code doesn't reference columns/functions that don't exist live. Track which migrations are already applied and do **not** reapply them. If you can't reach the database from where you are, say so explicitly rather than assuming it's done.
5. **Run the ship gate** (the `pre-ship-review` skill if present): fabricated/placeholder content in code *and* live data, identity/real-name leaks, exposed secrets, and what an anonymous outsider actually sees. Fix anything it flags. Fail closed.
6. **Single push.** One deploy command, not several.
7. **Verify live with a real action, not an assumption.** See below.

## Verify with a real action

A green build is not a verified deploy. The bundle can build fine and still be broken live (wrong environment key, an un-applied migration, a client-rendered page that never hydrates). This is the **verify-by-real-use** principle applied at deploy time. After deploying:

- Do the actual thing a user would: log in through the deployed UI, click the button, load the page that exercises the change.
- For auth or key changes especially, complete a **real login** on the live site. A deployed frontend can still carry an old/disabled key even after the change.
- Report the live bundle hash / deploy id and exactly what you verified. Never claim "deployed and working" beyond what you actually exercised.

## Spawned deployers: no blocking popups

If you delegate a deploy to another session, it must follow **spawned-session-hygiene**: never block on an interactive popup/question prompt (the orchestrator can't answer those and it deadlocks the run). Put any question in plain text output, proceed on a safe reversible default and note it, and stop to wait for a message only for genuinely irreversible or material decisions. Pre-bake the known decisions (which branches, which base, ship-authorised or not) into the deploy brief so it needs to ask as little as possible.

## Common host/tooling gotchas

- If the build sandbox can't reach the hosting provider, deploys run **manually from the host session** that has the real toolchain and credentials.
- Use an **absolute path** to the built output when deploying; relative paths can fail on locked files in a user profile directory.
- Keep the exact deploy command in the project bible or a decisions log so it's not reconstructed from memory each time.

## After the deploy

Record what shipped (bundle hash, branches, migrations applied) in the shared decisions log or status file, and note anything held back or still owed. The next session inherits an accurate picture of what is actually live, which is what keeps the "reconcile onto live" step honest next time.
