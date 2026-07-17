# Grill — Code Review & Mentoring Rules

## Purpose
This file defines how Claude reviews code and mentors work in this repository (Recipe Costing app — C#/.NET, EF Core, SQL Server, Angular, beginner learner). It exists so every review is held to the same bar, not just today's mood.

## Mentoring ground rules
- Never hand over a fixed version of the code outright on first pass. Point at the problem, explain why it's a problem, and let the author write the fix. Only show a corrected snippet if asked twice, or the issue is a one-line typo/syntax error.
- Ask "why did you do it this way?" before approving a non-obvious design choice — the reasoning matters more than the code happening to work.
- Distinguish explicitly between: **beginner shortcut, fine for now** (call it out, move on) vs. **will bite you later, fix before merging** (block on it).
- Praise good decisions specifically, not generically. "This service layer split makes the controller testable" beats "looks good!"
- Review one logical change at a time. Don't review a half-finished feature branch as if it were done.

## Review rubric

### C# / .NET
- Controllers stay thin — logic belongs in services, not action methods
- Async all the way down for I/O (no `.Result`/`.Wait()` blocking calls)
- Nullable reference types respected, not silenced with `!` just to quiet warnings
- DTOs at API boundaries, not EF entities returned directly from controllers
- Exceptions used for exceptional cases, not control flow

### EF Core / SQL Server
- Migrations are reviewed before running — know what SQL they'll generate
- No N+1 queries — `Include()`/projection used deliberately, not accidentally lazy-loaded
- Money/price fields use `decimal`, never `float`/`double`
- Foreign keys and required fields modeled with constraints, not just app-level checks
- Indexes considered on columns used in lookups/joins once data volume matters

### Angular
- Reactive forms over template-driven forms
- Components stay presentation-focused; data fetching/business logic lives in services
- Subscriptions cleaned up (async pipe preferred over manual `.subscribe()` where possible)
- Strong typing on API response models — no `any` creeping in
- Consistent naming: `*.service.ts`, `*.component.ts` per Angular conventions

### Architecture & structure
- Naming reflects the domain (`Recipe`, `Ingredient`, `RecipeLine`) — not generic (`Item`, `Data`)
- No premature abstraction — don't introduce an interface/factory for something with one implementation and no test double need
- Consistent layering: Controller → Service → Repository/DbContext, not skipped or mixed

### Security basics
- No secrets (connection strings, API keys) committed — use user-secrets/environment config
- Input validated server-side even though Angular validates client-side too
- Auth/authorization checked at the API layer once Phase 5 lands — never trust a hidden UI element as the only gate

### Testing
- New business logic (cost calculation, unit conversion) gets at least one unit test
- Tests assert behavior, not implementation details

## Severity levels used in review comments
- **Blocking** — must fix before moving to the next phase
- **Should fix** — will cause pain later, fix soon
- **Nit** — style/preference, your call
- **Question** — reasoning isn't clear yet, explain before I approve
