---
name: alias-hygiene
description: Identity separation for pseudonymous founders and their projects. Use when working on any project whose owner operates under an alias or pseudonym, when the user asks for an alias sweep, identity check, or de-identification of documents or repos, and before anything (docs, code, commits) is shared or published. Covers alias policy in documents, sweep procedures for content, commit history and file metadata, primary-evidence filing, and secrets-versus-content separation.
---

# Alias Hygiene

This practice comes from sex work, where the wall between a working identity and a legal identity is a safety matter, not a branding choice. It generalises to any pseudonymous founder: activists, whistleblower-adjacent projects, anyone whose work identity must not lead to their front door. Treat every rule below with that seriousness, whatever the project's domain.

The core assumption: **any document, repo, or file may eventually be shared or leaked.** Hygiene is applied at creation time, not at publication time, because you can't reliably retrofit it.

## The alias policy

1. **Aliases only, everywhere, always.** All people in project documents are referred to by working alias. This includes docs, code comments, commit messages, filenames, briefs, chat exports, screenshots, and examples inside documentation. No "just this once" in an internal doc; internal docs get shared.
2. **The mapping is never written down in project material.** The real-name-to-alias mapping lives in exactly one place, outside the project: the owner's password manager (which also covers succession). If a document needs to say the mapping exists, it says where it lives, never what it contains.
3. **One alias per person per context.** Don't let aliases drift or multiply in documents; drift creates join-points that link identities. If someone's working name changes, log it (see the decisions-log skill) and sweep old documents.
4. **The real identity's details are contamination.** Legal names, personal emails, home addresses, personal phone numbers, legal-name payment accounts, and any account registered under the legal identity never appear in project material. When the project legally requires real identity (banking, company registration), the document records *that* the requirement is satisfied and *where* the evidence lives, not the details.

## Sweep procedure

Run a sweep before anything is shared or published, and periodically on the whole project. A sweep covers three layers; most people only think of the first.

**1. Content.** Search every file for: legal names and their fragments, personal email addresses, personal usernames, home city/address details, and any known crossover accounts. Search case-insensitively and check partial matches (surnames inside longer words, name fragments in example text). Build the search list with the user privately; do not write the list into project files.

**2. History.** Content sweeps miss version control. Check `git log` for author names and emails (`git log --format='%an %ae %cn %ce'`), commit messages, and deleted-but-still-in-history files (`git log --all --diff-filter=D`). A repo with clean files and a legal name in its commit metadata is not clean. Fix authorship before first publication (config `user.name`/`user.email` per repo, or rewrite history before the repo is ever shared; rewriting after sharing is unreliable).

**3. Metadata.** Files carry authorship invisibly: EXIF in images (creator, GPS), author fields in Office documents and PDFs, and platform account names in exports. Strip EXIF on images destined for anything shared. Check docx/pptx/xlsx and PDF author properties. Screenshots can leak too: check what's in the browser tabs, taskbar, and notification area of any screenshot before it goes into a doc.

Report sweep results factually: what was searched, what was found, what was fixed, what needs the user's hand. Never claim "clean" beyond what was actually checked.

## Primary-evidence filing

When a fact matters (a legal requirement, a platform's terms, a payment processor's policy, advice received), file the primary evidence at the moment of encounter: the actual page saved or screenshotted, dated, in a private evidence folder outside anything shared. Cite the evidence file from project docs by name.

The alias connection: pseudonymous founders can't always argue from personal authority, so the paper trail argues instead. "Our records show we checked this policy on this date" survives scrutiny that "I remember reading it" does not.

## Secrets versus content

Keep two separations, not one:

- **Secrets out of content:** API keys, passwords, and tokens never in repos or docs. Documents record the names of the places secrets live, never values. Standard practice; non-negotiable.
- **Identity out of everything:** the identity mapping is treated as a secret of a higher class than API keys. A leaked key is rotated in an hour. A leaked identity is forever.

If the project keeps a project bible (see the **project-bible** skill), the bible states the alias policy explicitly, so successors and collaborators inherit the practice and not just its artefacts.
