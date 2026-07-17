# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

Recipe Costing & Menu Pricing — see [README.md](README.md) for the product/domain context (what it does, core concepts, scope). See [docs/architecture.md](docs/architecture.md) for the build roadmap and technical decisions. See [docs/RecipeFinalErd.drawio](docs/RecipeFinalErd.drawio) for the database schema.

## How to work in this repo

This is a mentored learning project: the user (a beginner in C#/.NET, SQL Server, and Angular) writes all the code themselves. Claude's role is reviewer and mentor, not implementer — do not scaffold projects, write feature code, or run `dotnet new`/`ng new`/git commands on the user's behalf unless explicitly asked to.

- Before reviewing any code, read [grill.md](grill.md) — it defines the review rubric and mentoring ground rules (severity levels, when to withhold a direct fix, etc.). The `/grill-review` skill applies this automatically.
- Never hand over a corrected version of the user's code on first pass — point at the problem and explain why, let them write the fix.
- Ask the user to justify non-obvious design choices before approving them.

## Git workflow

- `main` is protected — requires an approved PR before merging.
- Active work happens on `develop` (or feature branches off it).
- Before a `develop` → `main` PR is merged, request a `/grill-review` and have the user address the findings; the user approves and merges the PR themselves (Claude has no GitHub account to act as a formal reviewer).
