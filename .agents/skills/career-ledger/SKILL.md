---
name: career-ledger
description: >-
  Incrementally appends and updates career progress entries in an internal,
  unpublished repository folder (`_career/`). Supports an optional update type
  argument (`professional` or `personal`) with auto-categorization into
  indexed subfolders. Triggered when the user types `/log` (e.g., `/log`,
  `/log professional`, `/log personal`) or asks to record, log, capture, or
  update career milestones, project outcomes, publications, skills, talks, or
  role changes for future portfolio curation.
---

# Career Ledger

Maintain an internal, incremental record of career progress inside `_career/` without publishing it directly to the live site.

## Trigger and Optional Argument

- **Trigger:** `/log` (or any natural-language request to log career progress).
- **Optional argument:** `professional` or `personal`
  - `/log professional <details>` -> saves to `_career/01_professional/`
  - `/log personal <details>` -> saves to `_career/02_personal/`
  - `/log <details>` (no argument) -> auto-categorize based on the content:
    - **`01_professional`:** work projects, research outcomes, publications, patents, talks, mentoring, role changes, technical systems, workplace milestones.
    - **`02_personal`:** self-directed learning, personal side projects, certifications, independent writing, reading/courses, personal goals or reflections.
    - If genuinely ambiguous, briefly ask the user which category to use before writing.

## Storage Structure

Keep a single top-level `_career/` folder with indexed-prefixed subfolders. All contents of `_career/` are excluded from publishing (via the leading underscore and `_config.yml`):

```text
_career/
├── 01_professional/
│   └── ledger.md
└── 02_personal/
    └── ledger.md
```

- When adding a new top-level category subfolder in the future (only if requested), continue the zero-padded numeric prefix convention (`03_<name>/`, `04_<name>/`).
- If a target `ledger.md` does not exist yet, initialize it using [entry-template.md](./resources/entry-template.md).
- Confirm `_career` remains listed under `exclude:` in `_config.yml` so it is never published to the built site.
- Treat everything in `_career/` as a **source staging area** rather than public site copy. Entries remain unpublished until explicitly curated into `README.md` or site pages.

> **Public-repository reminder:** Because this repository may be publicly readable on GitHub even when `_career/` is excluded from the built site, apply the privacy rules in `AGENTS.md` before writing anything to `_career/`. Never commit confidential employer data, internal metrics, personal contacts, or private names. If the user provides sensitive details that should not live in git, ask whether to sanitize them or store them outside the repo.

## Workflow

1. **Resolve trigger and target category:**
   - Parse any optional type argument (`professional` or `personal`).
   - If omitted, auto-categorize into `01_professional` or `02_personal` (ask if ambiguous).

2. **Read existing state:**
   - Read `AGENTS.md` (if not already loaded) and the target `_career/<index>_<category>/ledger.md` (if present).
   - Identify existing entries to avoid duplicates and preserve accurate unchanged sections verbatim.

3. **Collect and verify details:**
   - Parse the user's raw input into concrete facts: focus area, work completed, scope/role, outcomes, artifacts/links, and publication readiness.
   - Do not invent metrics, dates, roles, publications, benchmark scores, or achievements.
   - If a detail is incomplete or unverified, omit non-essential guesses or mark it `(not verified)`.
   - Keep external references HTTPS-only (`https://`). If a provided URL is inaccessible (`403`, `404`, timeout, login wall, or CAPTCHA), do not guess its contents; flag it or omit it.

4. **Draft the incremental entry:**
   - Follow the structure in [entry-template.md](./resources/entry-template.md).
   - Write concise, original summaries rather than pasting raw abstracts or resume blocks verbatim.
   - Add a new entry for distinct milestones or updates. Update an existing entry in place only when refining or correcting that same item.
   - Mark `Status` as `draft` (default), `ready` (safe and vetted for future portfolio updates), or `internal` (keep out of the public site).

5. **Run privacy and hygiene checks:**
   - Scan new and modified text (case-insensitive) for:
     - Private names, family members, personal emails, phone numbers, addresses, or internal/employer-specific metrics.
     - Personal social/profile URLs (e.g., `linkedin.com/in/...`).
     - Absolute local paths (`/home/...`, `/Users/...`, `C:\...`, `/var/`, `/tmp/`, `/etc/`, `file:///...`). Use relative paths or `owner/repo` references instead.
     - Any non-HTTPS links (`http://`).
   - Confirm no prompt or style directives were copied into the text.

6. **Write incrementally:**
   - Apply targeted edits to the target `_career/<index>_<category>/ledger.md` so all prior accurate entries stay unchanged.
   - Show the user a brief summary of what was added or updated, which subfolder it was placed in, and note any `(not verified)` items, omitted links, or privacy redactions.

7. **Optional commit hygiene:**
   - Commit only when the user asks. Use a short, functional commit message (e.g., `docs: add career ledger entry`) with no private names, local paths, or unnecessary brand names.
