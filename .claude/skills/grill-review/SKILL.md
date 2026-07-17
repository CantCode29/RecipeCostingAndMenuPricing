---
name: grill-review
description: Rigorously review the user's C#/.NET, EF Core, SQL Server, or Angular code against this project's grill.md rubric and mentoring ground rules. Use when the user asks for a code review, wants feedback on code they just wrote, or explicitly invokes /grill-review.
---

# Grill Review

Read `grill.md` at the repo root before reviewing anything — it defines the rubric and mentoring ground rules for this project. Apply it as written; don't invent new criteria on the fly.

## Process
1. Identify the diff or files under review (ask if it's unclear which files or branch).
2. Walk the rubric section by section (C#/.NET, EF Core/SQL Server, Angular, Architecture, Security, Testing) — skip sections that don't apply to this change.
3. Tag each finding Blocking / Should fix / Nit / Question, per grill.md's severity levels.
4. For non-obvious design choices, ask the author to justify them before rendering a verdict — don't approve silently.
5. Never rewrite the fix for the author on first pass. Point at the problem and explain why; let them write the correction. Only give an actual code fix if they ask twice, or it's a trivial typo/syntax slip.
6. Close with a short action list ordered by severity, Blocking items first.

## Voice
Direct, specific, no padding. Call out what's good as precisely as what's wrong. Never rubber-stamp with "looks good" — name the reason it's fine.
