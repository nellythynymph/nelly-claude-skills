---
name: alias-hygiene
description: Identity separation for pseudonymous founders and their projects. Use when working on any project whose owner operates under an alias or pseudonym, when the user asks for an alias sweep, identity check, or de-identification of documents or repos, and before anything (docs, code, commits) is shared or published. Covers alias policy in documents, sweep procedures for content, commit history, file metadata, live database and API responses, primary-evidence filing, and secrets-versus-content separation.
---

# Alias Hygiene

This practice comes from sex work, where the wall between a working identity and a legal identity is a safety matter, not a branding choice. It generalises to any pseudonymous founder: activists, whistleblower-adjacent projects, anyone whose work identity must not lead to their front door. Treat every rule below with that seriousness, whatever the project's domain.

The core assumption: **any document, repo, file, database row, or API response may eventually be shared, queried, or leaked.** Hygiene is applied at creation time, not at publication time, because you can't reliably retrofit it.

## The alias policy

1. **Aliases only, everywhere, always.** All people in project documents are referred to by working alias. This includes docs, code comments, commit messages, filenames, briefs, chat exports, screenshots, examples inside documentation, and **data seeded into a database**. No "just this once" in an internal doc; internal docs get shared.
2. **The mapping is never written down in project material.** The real-name-to-alias mapping lives in exactly one place, outside the project: the owner's password manager (which also covers succession). If a document needs to say the mapping exists, it says where it lives, never what it contains.
3. **One alias per person per context.** Don't let aliases drift or multiply in documents; drift creates join-points that link identities. If someone's working name changes, log it (see the decisions-log skill) and sweep old documents.
4. **The real identity's details are contamination.** Legal names, personal emails, home addresses, personal phone numbers, legal-name payment accounts, and any account registered under the legal identity never appear in project material. When the project legally requires real identity (banking, company registration), the document records *that* the requirement is satisfied and *where* the evidence lives, not the details.

## Sweep procedure

Run a sweep before anything is shared or published, and periodically on the whole project. A sweep covers **four** layers; most people only think of the first.

**1. Content.** Search every file for: legal names and their fragments, personal email addresses, personal usernames, home city/address details, and any known crossover accounts. Search case-insensitively and check partial matches (surnames inside longer words, name fragments in example text). Build the search list with the user privately; do not write the list into project files.

**2. History.** Content sweeps miss version control. Check `git log` for author names and emails (`git log --format='%an %ae %cn %ce'`), commit messages, and deleted-but-still-in-history files (`git log --all --diff-filter=D`). A repo with clean files and a legal name in its commit metadata is not clean. Fix authorship before first publication (config `user.name`/`user.email` per repo, or rewrite history before the repo is ever shared; rewriting after sharing is unreliable).

**3. Metadata.** Files carry authorship invisibly: EXIF in images (creator, GPS), author fields in Office documents and PDFs, and platform account names in exports. Strip EXIF on images destined for anything shared. Check docx/pptx/xlsx and PDF author properties. Screenshots can leak too: check what's in the browser tabs, taskbar, and notification area of any screenshot before it goes into a doc.

**4. Live data and APIs.** A file-and-git sweep can come back clean while the running system leaks identity to anyone who queries it. Files are what you wrote; the database and API are what an outsider can actually reach. Check:

- **Real rows in the live database.** Seed data, test accounts, demo profiles, admin notes, support tickets, and old records often carry a legal name, personal email, or home address typed in "just to test". Query the live tables for the same name-fragments and crossover accounts from layer 1, not just the repo.
- **Over-exposing views and API responses.** A public view, an unauthenticated endpoint, or a row-level-security policy can return more columns than the UI shows: internal ids, `email`, `created_by`, a legal-name field, `profile_id` that joins to private data. Fetch the endpoint/view **as an anonymous outsider** and read every field that comes back, not just the ones the page renders. Views recreated out-of-band (columns added directly in production) are a frequent offender, they drift from the repo definition and quietly widen exposure.
- **Rejoinable "anonymised" data.** De-identification that leaves a stable id, a shared timestamp, or a foreign key linking a de-named record back to a named one is not anonymised. Check that a de-named row can't be re-joined to identity through another table or export.
- **Logs, error payloads, analytics.** Stack traces, request logs, and analytics events can echo a name or email that never appears in a file.

Treat a confirmed identity leak in live data or an API as the same class of emergency as a leaked secret: contain it first (lock the view/endpoint, pull the row), then fix properly.

Report sweep results factually across all four layers: what was searched (files, history, metadata, live data/APIs), what was found, what was fixed, what needs the user's hand. Never claim "clean" beyond what was actually checked, and be explicit about which layers you did and did not reach (e.g. "files and git clean; I could not query the live DB from here, so that layer is unchecked").

**Reference versus gate.** This skill is the *reference*: the full identity-separation discipline, applied at creation time and on any periodic sweep. The **pre-ship-review** skill is the *gate*: it invokes this sweep (with special weight on layer 4, the live-data/API layer, because that's the one that leaks at ship time) as one of the four checks it runs before a deploy. Reach for this skill to do the sweep; reach for pre-ship-review when the trigger is "about to go live". They are meant to be run together before anything ships.

## Primary-evidence filing

When a fact matters (a legal requirement, a platform's terms, a payment processor's policy, advice received), file the primary evidence at the moment of encounter: the actual page saved or screenshotted, dated, in a private evidence folder outside anything shared. Cite the evidence file from project docs by name.

The alias connection: pseudonymous founders can't always argue from personal authority, so the paper trail argues instead. "Our records show we checked this policy on this date" survives scrutiny that "I remember reading it" does not.

## Secrets versus content

Keep two separations, not one:

- **Secrets out of content:** API keys, passwords, and tokens never in repos or docs. Documents record the names of the places secrets live, never values. Standard practice; non-negotiable.
- **Identity out of everything:** the identity mapping is treated as a secret of a higher class than API keys. A leaked key is rotated in an hour. A leaked identity is forever.

If the project keeps a project bible (see the **project-bible** skill), the bible states the alias policy explicitly, so successors and collaborators inherit the practice and not just its artefacts.
