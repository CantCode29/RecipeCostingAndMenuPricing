# Architecture & Build Plan

## Tech stack

- **Backend:** ASP.NET Core Web API (C#), Entity Framework Core
- **Database:** SQL Server (designed/managed via SSMS)
- **Frontend:** Angular, TypeScript
- **Auth (Phase 5+):** ASP.NET Identity + JWT

## Schema summary

Full diagram: [RecipeFinalErd.drawio](RecipeFinalErd.drawio) (open in draw.io / diagrams.net). Six tables:

- **Recipe** — `RecipeID` (PK), `Name`, `number of servings` (yield).
- **Ingredient** — `IngredientID` (PK), `Ingredient name`, `MeasureID` (FK — purchase unit), `Unit price`.
- **RecipeLine** — join entity for the Recipe↔Ingredient many-to-many. `RecipeID` + `IngredientID` (composite PK, both FK), `Quantity of ingredient`, `MeasureID` (FK — usage unit for this line).
- **Measure** — `MeasureID` (PK), `Name`, `Abbreviation`, `ConversionToBase` (numeric factor relative to a base unit per category), `Category` (Weight/Volume/Count — guards against nonsensical conversions like kg→litres).
- **Menu** — `MenuId` (PK), `MenuName`.
- **MenuRecipe** — join entity for the Menu↔Recipe many-to-many. `MenuID` + `RecipeID` (composite PK, both FK), `Margin` (target profit margin for this recipe on this menu).

Key modeling decisions, and why:
- **Ingredient and RecipeLine both reference Measure independently** — an ingredient's *purchase* unit (e.g. bought per kg) and a recipe's *usage* unit (e.g. 200g in this recipe) are genuinely different facts and can differ for the same ingredient. Conversion between them uses `ConversionToBase` on both sides.
- **Recipe cost and Menu price are calculated, not stored columns.** Recipe cost is derived from `RecipeLine` × `Ingredient.Unit price` (converted via `Measure`); menu price is derived from cost + `Margin`. Storing either would create a value that can silently go stale when an ingredient price changes — normalization principle: one source of truth per fact.
- **Sub-recipes are explicitly out of scope for now** (see [README.md](README.md) "What it is not") — a `RecipeLine` can only reference a raw `Ingredient`, not another `Recipe`. Revisit as a Phase 7 stretch goal; the workaround until then is entering a sub-recipe's cost manually as if it were a purchased ingredient.

## Build roadmap

Phases build on each other — don't skip ahead even if a later phase looks easy from here.

- **Phase 0 — Skeleton.** ASP.NET Core Web API + Angular projects scaffolded, SQL Server connected, first EF Core migration running.
- **Phase 1 — Ingredients (CRUD).** Full CRUD end to end: EF Core entity, API endpoints, Angular list/add/edit/delete with reactive forms.
- **Phase 2 — Units & conversion.** `Measure` entity and a conversion service (uses `ConversionToBase` + `Category`), with unit tests.
- **Phase 3 — Recipes.** `Recipe` + `RecipeLine`, dynamic nested Angular form, cost calculation service.
- **Phase 4 — Costing & pricing.** Cost-per-serving, target margin input, suggested menu price, cost breakdown view.
- **Phase 5 — Auth & multi-tenant.** ASP.NET Identity + JWT, data scoped per user/business.
- **Phase 6 — Polish for sellability.** Validation, error handling, test suite, deployment target, PDF export.
- **Phase 7 — Stretch goals.** Sub-recipes, ingredient price history, shopping list generator, multi-currency, full `Menu` grouping UI.

## Technical pattern decisions

These came up in early planning discussion. Some are settled, some are genuinely still open — don't assume an answer exists for the open ones until the user has actually chosen.

- **Repository pattern over EF Core — still open.** EF Core's `DbContext`/`DbSet` already functions as Repository + Unit of Work. Adding a generic repository on top is a common tutorial pattern but also commonly criticized as redundant indirection. Decide based on what it's actually for here (testability via mocking? not swapping data stores). Not yet decided.
- **Result pattern for service-layer error handling — direction agreed, library choice open.** Services should return a `Result<T>`-style type instead of throwing for expected failures (not found, validation failed) — this is already reflected in `grill.md`'s rubric ("exceptions used for exceptional cases, not control flow"). Whether to use the `Ardalis.Result` NuGet package or write a minimal custom implementation is still open.
- **Global exception handler — recommended, not yet confirmed built.** Use ASP.NET Core's built-in `IExceptionHandler` interface (available since .NET 8, registered via `AddExceptionHandler<T>()` + `UseExceptionHandler()`) rather than hand-rolled middleware — it's the current idiomatic approach.
