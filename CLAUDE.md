# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

`awesome-design-md` is a curated, content-first repository of `DESIGN.md` documents extracted from public websites. It is not an application codebase (no runtime, package manager, or test harness is defined).

## Common commands for working here

There are no configured build/lint/test commands in this repository.

Use these commands for day-to-day work:

- List available site design packs:
  - `ls design-md`
- Inspect one site pack:
  - `ls design-md/<site>`
- Review local edits:
  - `git status`
  - `git diff`

### Test/lint/build status

- Build: not configured
- Lint: not configured
- Automated tests: not configured (so there is no single-test command)

Validation is content review:
- Compare `DESIGN.md` against the live website.
- If token/style changes affect rendered references, update preview artifacts when present (per `CONTRIBUTING.md`).

## High-level architecture

### 1) Content collection model

- Root `README.md` is the catalog and usage guide.
- Main dataset lives under `design-md/<brand-or-product>/`.
- Each pack is primarily:
  - `DESIGN.md`: structured design-system spec for agents
  - `README.md`: short pointer/metadata for the pack

### 2) DESIGN.md schema expectations

Per root docs, each `DESIGN.md` follows Stitch-style design-system structure (theme, palette, typography, components, layout, elevation, responsive guidance, and prompt guidance). In practice, these files are rich token/spec documents (colors, typography, radii, spacing, etc.) meant for AI consumption.

### 3) Contribution workflow constraints (important)

From `CONTRIBUTING.md`:
- Open an issue first before proposing changes.
- Repository currently does **not** accept pull requests that add/modify `DESIGN.md` files directly.
- Improvements are discussed with maintainers first, with rationale and visual consistency checks.

This means work in this repo is mostly documentation/content curation rather than executable software changes.

## Other repo-specific notes

- `cc.bat` exists as a local helper to run Claude CLI with skipped permission prompts on Windows.
- No `.cursorrules`, `.cursor/rules/`, or `.github/copilot-instructions.md` are present in this snapshot.
