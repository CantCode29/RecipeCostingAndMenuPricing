# Recipe Costing & Menu Pricing

## What problem does this solve?

Small food businesses — home bakers, food truck owners, caterers, meal-prep sellers — usually price what they sell by guessing, or by copying a competitor. They rarely know their *actual* cost per dish, because working it out by hand means converting units (a recipe uses grams, but flour is bought by the kg), tracking prices that change over time, and redoing the math every time an ingredient or a recipe changes.

This app does that math for them. You tell it what ingredients cost and how recipes use them; it tells you the true cost of a dish and suggests what to charge for a given profit margin.

## Who is it for?

Someone running a small food business who is *not* an accountant and doesn't want to maintain a spreadsheet. They think in recipes and ingredients, not in database tables — the app should speak their language.

## Core concepts

These are the domain objects the whole app is built around. Get comfortable with these names — they show up in the database, the API, and the UI.

- **Ingredient** — something you buy. Has a name, a purchase unit (e.g. "per kg", "per litre", "each"), and a purchase price. Example: Flour, R28.00 per kg.
- **Unit of measure** — how much of something. Ingredients are *bought* in one unit but *used* in a recipe in another (bought per kg, used in grams) — the app converts between them.
- **Recipe** — a dish, made of a list of ingredient lines. Each line says how much of an ingredient the recipe uses (e.g. "200g flour", "2 eggs"). A recipe also has a yield — how many servings it makes.
- **Recipe cost** — calculated, not entered. It's the sum of (ingredient price × quantity used, converted to the right unit) across every line, divided by the yield to get cost per serving.
- **Menu price** — what the business charges. The app suggests one based on cost per serving and a target profit margin the user sets (e.g. "I want 65% margin on this").

## What the app actually does, end to end

1. User adds ingredients they buy, with current prices.
2. User builds a recipe by adding ingredient lines with quantities.
3. The app calculates cost per serving automatically, and keeps it up to date if an ingredient's price changes.
4. User sets a target margin; the app suggests a menu price.
5. (Later) User groups recipes into a menu and sees overall margin across everything they sell.

## What it is *not* (out of scope for now)

- Not a point-of-sale or ordering system — it doesn't process customer orders or payments.
- Not inventory/stock tracking — it doesn't know how much flour is physically left in the pantry, only what it costs.
- Not a supplier marketplace — prices are entered manually, not pulled from a supplier API.
- **Not sub-recipes** — a recipe line can only reference a raw Ingredient, not another Recipe. A cake that needs its own frosting recipe can't nest that frosting recipe inside the cake recipe. Supporting this properly means a recipe line can point to *either* an Ingredient or a Recipe, recursive cost calculation, and detecting circular references (recipe A using recipe B using recipe A) — real complexity, not a quick add. It's a Phase 7 stretch goal. Until then, the workaround is to cost a sub-recipe separately and enter its per-unit cost manually as if it were a purchased ingredient (e.g. "Frosting — R0.12/g").

These could become future features, but they're not part of the core product this project builds.

## How this maps to the build

The project is built in phases (see the plan we agreed on) — Ingredients CRUD first, then unit conversion, then Recipes, then cost/pricing logic, then auth so multiple businesses can use it as real SaaS, then polish for something sellable. Each phase adds one layer on top of the domain concepts above; nothing here should surprise you once you've read this page.

## Questions?

If something above is unclear, or you can think of a scenario the model above doesn't handle (e.g. a recipe that uses another recipe as an ingredient, like a cake that needs frosting made separately) — ask. That's exactly the kind of thing worth nailing down before writing code, not after.
