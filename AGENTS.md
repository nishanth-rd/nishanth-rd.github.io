# AGENTS.md

Source repository for the public portfolio site at `https://nishanth-rd.github.io/`.

## Content Rules

- **No fabrication (`CG-2.1`):** Never invent metrics, dates, roles, publications, benchmark scores, or achievements.
- **Public references (`CG-1.3`):** Include clickable `https://` links for public references (e.g., DOIs, publications, repositories).
- **Inaccessible links (`CG-2.2`):** If a URL returns `403`, `404`, timeout, login wall, or CAPTCHA, never guess its contents. Report the failure or omit the link.
- **Unverified details (`CG-2.3`):** Omit non-essential unverified details, or explicitly label them `(not verified)`.
- **Original synthesis (`CG-3.1`):** Write concise, original summaries; do not copy-paste abstracts or resume text verbatim.
- **Incremental updates (`CG-3.2`):** When updating existing pages or docs, preserve accurate unchanged sections verbatim and edit only what changed.
- **No leaked style instructions (`CG-4.4`):** Never echo prompt or style directives (such as *"plain English"*, *"plain-language"*, *"quick read"*, *"easy-to-understand"*, or *"scannable"*) into headings, descriptions, or prose.

## Privacy & Safety Rules

- **Minimize personal details (`PS-1.1`):** Limit public content to broad, high-level information. Never include family members' names, phone numbers, personal emails, addresses, or internal/employer-specific metrics unless explicitly requested for publication.
- **Ban-list check (`PS-1.2`):** Before finalizing changes, scan generated text (case-insensitive) for any private names, emails, phone numbers, or sensitive details shared in chat.
- **No personal social URLs (`PS-1.3`):** Do not embed personal social/profile URLs (e.g., `linkedin.com/in/...`) in HTML, JSON, or public `.md` files unless explicitly instructed.
- **No absolute local paths (`PS-2.1`):** Never include machine-specific paths (`/home/<user>`, `/Users/<user>`, `C:\Users\<user>`, `/var/`, `/tmp/`, `/etc/`, `file:///...`) in site files, docs, or commit messages.
- **Relative & repo paths (`PS-2.2`):** Use relative paths (e.g., `./README.md`) or repository references (e.g., `nishanth-rd/<repo>`).
- **Public sources only (`PS-3.1`, `PS-3.2`):** Never bypass authentication, paywalls, or anti-bot gates. Rely strictly on accessible public pages or details provided by the user.
- **HTTPS-only links (`PS-3.3`):** Reject `http://` links; use `https://` exclusively.
- **Git & commit hygiene (`PS-4.1`, `PS-4.2`):** Keep private names, local paths, and unnecessary brand names out of commit messages. Prefer short, functional messages (e.g., `docs: update portfolio overview`).
