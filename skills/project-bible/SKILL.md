---
name: project-bible
description: Create and maintain a living "project bible", a small folder of plain-English documents that lets a non-technical successor take over the project cold. Use when the user asks to set up a project bible, handover docs, succession docs, a START-HERE guide, an infrastructure map, or a glossary, or when substantive project work happens in a session and the bible needs its upkeep pass. Not for API reference docs or code comments.
---

# Project Bible

A project bible is a folder of documents written so that a specific person, the successor, can take over the project with no warning and no help. The successor is assumed to be intelligent but non-technical, and possibly reading it on the worst day of their life. Everything below serves that reader.

This matters most for AI-assisted projects: when one person builds with an AI doing the hands-on work, nothing forces the usual knowledge-spreading (code review, pairing, onboarding). The bible is the deliberate replacement. The bus factor of a solo AI-assisted project must not be one.

## The files

Keep the bible in a dedicated folder (e.g. `bible/`). Core set:

| File | Purpose |
|---|---|
| `00-START-HERE.md` | The successor's entry point. What the project is, who the people are, the non-negotiable ground rules, and the reading order for everything else. |
| `infrastructure-map.md` | Every system the project runs on, what it does, what breaks without it, and where its secrets live (names of locations only, never values). |
| `glossary.md` | Plain-English definitions of every jargon term used anywhere in the bible, alphabetical, with analogies. |
| `decisions-log.md` | Dated record of decisions and their reasons. Maintained per the separate **decisions-log** skill; use it. |
| Briefs (e.g. `founders-brief.md`) | Per-audience summaries for co-founders, partners, or stakeholders, calibrated to what each audience needs and doesn't yet know. |

Add project-specific files as needed, but keep the set small enough to read in an afternoon. Say so in START-HERE if that's true; it's a feature.

## Writing rules

1. **Write for the named reader.** START-HERE addresses the successor directly. Briefs address their audience directly. If you can't say who a document is for, you don't know what to put in it.
2. **Plain English, no unexplained jargon.** Any technical term used anywhere in the bible must have a glossary entry. Analogies earn their keep ("an API key is a password for a program rather than a person").
3. **Date everything.** Every file carries a "last updated" date at the top. An undated handover document is worse than none, because the reader can't tell what's stale.
4. **No secret values, ever.** The infrastructure map records the NAMES of the places secrets live (which dashboard, which environment variable, which password-manager entry), never the secrets themselves. The bible should be safe to show anyone the project trusts with its existence.
5. **Aliases if the project uses them.** If the project has an alias policy (see the **alias-hygiene** skill), the bible follows it absolutely, including in examples and file paths.
6. **Record the "why" with the "what".** The successor's most dangerous move is "fixing" something that is deliberately the way it is. Ground rules in START-HERE get one line of why each, with a pointer to the decisions log for the full reasoning.

## Creating a bible from scratch

1. Ask the user (batched, all at once): who is the successor persona? Who are the stakeholders needing briefs? What are the non-negotiables? Where do secrets live (names only)?
2. Draft `00-START-HERE.md` first. Writing it exposes what else is needed.
3. Draft the infrastructure map by walking the actual systems (repos, hosting, DNS, databases, payment processors, email), not from memory. Verify each entry against something live where possible.
4. Seed the decisions log per the decisions-log skill, including retroactive entries for founding decisions.
5. Build the glossary last, by sweeping the other files for jargon.
6. Have the user read START-HERE as the successor would, and fix what confuses them.

## Upkeep rule (every session)

At the end of any session that changed the project in a way the bible describes, before finishing:

1. Update the affected bible files and their "last updated" dates.
2. Run the decisions-log upkeep pass (see the decisions-log skill).
3. Sweep new text for unexplained jargon; add glossary entries.
4. If a session changed something a brief's audience would care about, flag to the user that the brief is stale rather than silently rewriting it. Briefs are communications, and the user decides when to re-send one.

Do not ask permission to do the upkeep pass; it's standing policy once this skill is in use. Do report in one line what was updated.
