---
name: pre-ship-review
description: "The safety gate to run before anything goes live or is shared. Use whenever the user is about to deploy, publish, ship, push live, release, merge to main or a production branch, or hand a repo, site, or document to an outside party, even if they don't explicitly ask for a review. Checks four things that quietly reach production and cause real damage: fabricated or placeholder content on live surfaces (in code AND in the live database), identity or real-name leaks (including live-database and API vectors a file sweep misses), exposed secrets, and whether an anonymous outsider actually sees what they should. Especially important for pseudonymous founders, adult or otherwise sensitive projects, and anything where a leak or a fake-data slip is a safety or trust failure rather than a cosmetic one. When in doubt about whether something is ready to ship, run this."
---

# Pre-Ship Review

A deploy is a promise: everything on the live surface is real, nobody's identity leaks, no secret walks out, and what a stranger sees is what you intended. Most ship-time failures are not dramatic bugs. They are a seed array that was never removed, a test account inflating a member count, a username quietly derived from an email, a key left in a file, a page that renders differently to a logged-out visitor than it did to you. Each looks fine in the code and fails in the world.

This skill is the gate that runs before the promise is made. It exists because the person shipping is the worst-placed to catch these: they know what the page is *supposed* to show, so they see the intention, not the reality. The job here is to look at reality.

Concrete detection commands for each check live in `references/detection-commands.md`. Reach for them rather than reinventing the greps and queries each time.

## How to run the gate

Run the four checks below **in order**: content honesty, identity and leak, secrets, and outsider verification. They are ordered so the cheapest, most common failure (fabricated content) is caught first, and the hardest-to-retrofit one (what a stranger can see) is confirmed last against the real deployed surface.

Run **fail-closed**, but be precise about what that means, because a gate that reflexively holds everything is one people learn to ignore:

- **If you find a problem, HOLD.** Name it and say what fixes it.
- **If a check needs live access you don't have** (querying the database as an anonymous user, loading the deployed page), do not just hold and stop. Produce the exact command or steps for the owner to run, mark it as an *open verification*, and make clear the ship is conditional on it coming back clean. Turn "I couldn't verify" into "here's your ten-second check." A serious risk you can neither rule out nor hand off as a quick check is a HOLD.
- **If a surface genuinely passes every check you could run, say so** — scoped to what you actually checked, and clear it to ship. Do not manufacture concerns to look diligent. A gate that cries wolf every time is as useless as no gate at all. Clearing a clean surface is part of the job, not a failure of rigour.

Never report "safe" or "clean" beyond what was actually verified. Factual scope only.

## Check 1 — Content honesty

**The rule: every item a live surface renders must trace to real data. If there is none, show an honest empty state, never fabricated filler.**

Fake content on a live site is not a placeholder, it is a lie the site tells its visitors, and for a trust-dependent project it is a red line. The failure mode is almost always the same: sample data added during development to make a page "look alive," which then ships because it renders identically to real data.

**Fake data has two homes. Check both.**

1. **Seed/mock data in the code.** A `data/*.js` array of invented records, demo JSON, hardcoded example rows, fixtures wired into a live view. Also: invented social proof (fake user counts, engagement numbers, reviews, testimonials, activity feeds, availability calendars, "members online"), and plausible placeholder text (the dangerous kind is not Lorem ipsum, it's realistic fake names, bios, and prices).
2. **Fake rows in the live database.** Test accounts, demo members, and dummy records created during development, which inflate counts and populate lists with people who don't exist. **A row that comes from the real database can still be fake.** This is the one a code review misses entirely. If you can't inspect the live data yourself, hand the owner the query to list suspect rows (test-looking emails, records created in a single dev batch, the demo accounts they'll recognise) — see the reference file.

For each live view, ask: where does this data come from, and is every row real? If any of it is seeded or synthesised, in code or in the database, it does not ship. A component that *cannot* render empty is a tell it was built around fake data; it should degrade to an honest empty state ("No companions have joined yet"), not filler.

A trap to avoid: do not "fix" fabricated content by hiding it behind a login or bolting on a consent flow. That treats the invention as though it were real data that merely leaked to the wrong audience. Fabricated data is removed, not protected. The question is never "who should be allowed to see this?", it is "is this real?", and if it isn't, it goes, whatever audience it was shown to.

## Check 2 — Identity and leak sweep

For pseudonymous owners, a leaked identity is permanent, a leaked key is a one-hour rotation. Treat identity as the highest-class secret. This check has two layers, and most reviews only do the first.

**This check is the ship-time invocation of the alias-hygiene skill's sweep. That skill is the reference (the full four-layer method); this is the gate that runs it before a deploy, weighting the live-data/API layer most because that is the one that leaks at ship time.** If alias-hygiene is present, run its sweep; the layers below are the ship-critical subset.

**Layer A — static (files, history, metadata).** In brief: search all content case-insensitively for legal names and fragments, personal emails, personal usernames, home location; check git history for author name/email and deleted files; check EXIF on images and author fields on documents. A repo with clean files and a legal name in its commit metadata is not clean. Commands in the reference file.

**Layer B — live data and API (the layer file sweeps miss, and the one that actually leaks).** Static files can be spotless while the running system hands a real identity to anyone who asks. Check:

- **Derived identifiers.** Is any username, handle, slug, or display name generated from a real-identity source? The classic is defaulting a username to the local-part of an email (`split_part(email, '@', 1)`), which turns a signup into a published real name. Check the account-creation path, triggers, and defaults.
- **What an anonymous caller can read.** Assume an unauthenticated stranger hits your data layer directly, not through your UI. Can they read any real name, email, location, or private field? Inspect public/anon-readable views, permissive or missing row-level-security policies, `SECURITY DEFINER` views and functions (they bypass the caller's permissions), and any public API endpoint or auto-generated data API. The UI hiding a field is not the same as the field being unreadable.
- **Verify from the anon seat, not the code.** Intention in the code is not evidence; the response is. If you can query as the anonymous role or hit the public endpoint, do it and read what comes back. **If you can't, hand the owner the exact query to run** (`set role anon; select * from <view>;` or a curl against the public API with the anon key — see the reference file) and mark it an open verification that gates the ship.

## Check 3 — Secrets

No API keys, tokens, passwords, connection strings, or private keys in the repo, the shipped client bundle, git history, or any document. Documents and configs record the *names* of the places secrets live, never the values.

- Grep the repo and the built client bundle for key-shaped strings and known prefixes (`sk_`, `sb_secret_`, service-role tokens, `-----BEGIN`, `AKIA`). Commands in the reference file.
- Confirm client-exposed environment variables contain only values safe to be public (a publishable/anon key is fine; a service-role or secret key in the browser bundle is not).
- Check git history, not just the working tree. A secret that was committed and later deleted is still in history and must be treated as compromised — rotate it, don't just delete the file.

## Check 4 — Outsider verification

The first three checks reason about the system. This one looks at it. Before certifying, visit the live (or preview) surface as the people who will see it:

- **As an anonymous visitor:** load the deployed URL logged-out. Is any gated content reachable? Does any real identity or fabricated data appear? Does an age or access gate actually enforce, or can it be skipped?
- **As a logged-in non-owner:** if the product has accounts, view it as a different user. Can they see another user's private data, admin controls, or anything role-gated that they shouldn't?

Certify only what you saw. "The code intends X" is not the same as "a logged-out visitor sees X." **If you can't load the surface yourself, give the owner the specific things to check** (the exact URLs, the logged-out and second-account steps) and mark it an open verification, rather than certifying from code alone. (The general principle here — a proxy passing is not the real thing working — is its own skill, **verify-by-real-use**; this check is its ship-time application.)

## Reporting

Close with a factual report in this shape:

```
VERDICT: SHIP  |  HOLD  |  SHIP AFTER OPEN CHECKS
Per check: Content / Identity / Secrets / Outsider — passed | failed | not verifiable by me
Found & fixed: <list, or none>
Open verifications for you to run: <exact commands/steps, or none>
Needs your hand: <things only the owner can do — rotate a secret, decide an empty-state — or none>
Scope: <what surfaces were actually examined>
```

Rules for the report: never claim "clean" beyond the surfaces you examined; a clean surface earns a plain SHIP scoped to what you checked; anything found or any serious risk you couldn't rule out is a HOLD; and where a live check would settle it, prefer "SHIP AFTER OPEN CHECKS" with the command in the owner's hands over a vague hold. A held ship is cheap. A leak is not.

## Notes

- Log any standing decision this surfaces (an agreed empty-state wording, a rule that a given table is never anon-readable) via the **decisions-log** skill, so it's not re-litigated.
- If the project keeps a **project-bible**, make sure these red lines are stated there, so a successor inherits the gate, not just its past results.
