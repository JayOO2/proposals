<!-- Short, actionable instructions for AI coding agents working in this repository -->
# AI Coding Agent Instructions

**Repo Summary:** The `WICG/proposals` repository hosts incubation *proposals* for web platform ideas. The primary workflows are issue-driven: short proposal summaries and discussion happen in issues; larger proposals may be added as standalone Markdown documents in the repository or in a new repo once an incubation begins.

**Big picture / boundaries**
- **Primary components:** `issues` (discussion + staging), top-level proposal Markdown files (optional), metadata files (`README.md`, `CONTRIBUTING.md`, `LICENSE.md`, `CODE_OF_CONDUCT.md`, `w3c.json`).
- **Service boundaries:** This repo is for collecting and discussing proposals. Active incubations often move to their own repos; maintainers/chairs (see `w3c.json` `contacts`) manage that transition.
- **Why:** Centralize proposal discovery and discussion in GitHub (instead of Discourse) and provide a canonical place to start incubations.

**Key files to read first**
- `README.md` — repo purpose, categories, and process notes (categories/labels example: `Category: APIs`, `Category: HTML`, `Category: CSS`).
- `CONTRIBUTING.md` — contributor expectations and links to the admin process.
- `CODE_OF_CONDUCT.md` — community behavior rules (note: file appears to contain accidental embedded content; do NOT modify governance files without explicit human approval).
- `w3c.json` — repo metadata; lists `contacts` (e.g. `travisleithead`).

**When and how to edit**
- Prefer creating changes that are minimal and self-contained: one proposal file or a short README change per PR.
- If you add a proposal document, open an issue first that summarizes the proposal and link the PR to that issue.
- Do not rewrite governance files (`LICENSE.md`, `CODE_OF_CONDUCT.md`) or change repository-level configuration unless the user explicitly asks and provides rationale.

**Proposal file conventions (examples and template)**
- File type: Markdown. Place at repository root (or a sensible subfolder) and name it clearly: `my-proposal.md` or `proposals/my-proposal.md`.
- Minimal recommended sections:
  - `Title:` A short, descriptive title
  - `Summary:` 1–3 lines
  - `Problem:` concise description of the problem being solved
  - `Proposal:` concrete API/behavior/format with examples
  - `Rationale:` why this approach
  - `Security/Privacy:` important considerations
  - `References:` related specs, issues, or repos
- Example header (agent should produce this when creating new proposal files):
```
Title: Example API to Do X
Summary: One-line summary.

## Problem
Describe the real-world problem here.

## Proposal
Describe the API, with examples and minimal code snippets.

## Rationale
Explain trade-offs and alternatives.

## Security and Privacy
Notes on attacker surface and mitigations.

## References
- Link to related issues/specs
```

**Workflow tips for agents**
- Always search existing issues and files before proposing duplicates (use the issue tracker and `README.md` categories).
- When making non-trivial edits, create a PR and link it to an existing issue; include a short PR description explaining intent and risk.
- Keep changes small and focused; maintainers prefer incremental, reviewable PRs.

**Patterns and conventions discovered here**
- The repo is discussion-first: issues are the canonical place to start a proposal lifecycle. Large proposals should be surfaced by issues and can then be added as standalone markdown.
- Categories are represented with labels (see `README.md` for category list and label links).

**Danger zones / do not change**
- Do not alter `CODE_OF_CONDUCT.md` or `LICENSE.md` unless explicitly instructed — `CODE_OF_CONDUCT.md` currently contains duplicated/corrupted content; flag this to maintainers rather than auto-fix.
- There is no build/test system in the repo — assume documentation-first changes only.

**Contacts & escalation**
- Use `w3c.json` `contacts` (`travisleithead`) as a contact hint. Open an issue tagging maintainers for non-trivial governance or structural changes.

If anything here is unclear or you want a narrower focus (e.g., authoring proposal templates or enforcing a file header), tell me which parts to expand or adapt.