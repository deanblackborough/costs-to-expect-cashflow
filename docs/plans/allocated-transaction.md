# Allocated transaction: income and expense

Status: planned 2026-10-08, decisions confirmed the same day. Refreshed 2026-12-31, after the recurring expense rework was merged (PR #9). The only piece built so far is hiding Recurring for transaction resource types. Next up: Phase 0, then Phase 1.

Each phase below is a stop point. Finish it, summarise, and wait for the go-ahead before the next one.

## Phase 0: changes to the current system (do first)

Added 2026-12-31. Five pieces to make before the transaction work, each its own stop point. No Cashflow migration is expected. 0.3 and part of 0.5 are in `costs-to-expect-api` and need deploying. All API work, here and later, goes on the API's existing `code-review` branch (decided 2026-12-31: no new branch).

### 0.1 Naming and categories on the new resource type form

The form (`resource-types/create`) asks for name, description and type today. Add:

- **Singular and plural**: what a resource is called, e.g. Child / Children. Optional, but both or neither. Left blank, the app default applies, as now. Same `max:255` limit as Settings > Naming.
- **Use categories**: On or Off, using the same two cards as Settings > Use categories. On is preselected, which is today's behaviour.

`ResourceTypeController::store` validates them and, once the local row exists, saves them with `Setting::set()` (`resource_term_singular`, `resource_term_plural`) and `setCategoriesEnabled()`. Both stay editable in Settings. Resource types that didn't come through this form keep the defaults.

Fix while here: the "added and split across ..." message in `ExpenseController::store` takes the plural from config, not from the resource type's setting.

### 0.2 Resources in a drop-down in the top menu

- In `components/layouts/app.blade.php`, replace the row of resource links with a drop-down like the resource type one: a `<select>` that goes to the resource's page when changed. Recurring and Settings stay as links beside it.
- It shows the current resource on that resource's own page. Elsewhere it shows a placeholder using the plural (e.g. "Children"), so every resource can be picked from anywhere.
- As with resource types, a single resource is a plain link, not a drop-down. With none, show nothing.
- The mobile menu already stacks them inside the hamburger, so it stays as it is.

### 0.3 Count every item in date-window totals (costs-to-expect-api)

Period totals leave out any item that lacks a category or a subcategory, while All time counts it.

- `filteredSummary()` always inner-joins the category and subcategory tables. It does so in four places: `Summary` and `SummaryResourceTypeItem`, for both allocated-expense and allocated-transaction.
- Join them only when filtering by them: category for a category filter, both for a subcategory filter.
- Failing test first (in a date window: an item with no category, and one with no subcategory), then the fix.
- This is probably behind the "empty filtered summary on a new resource" note in `Uri::itemsSummary()`. Check, and remove the note if so.
- Result: after deploying, each calendar year's total matches that year's `years=true` subtotal.

### 0.4 Choose the year for reporting periods

A reporting period only shows its current window today, so "Year" always means this year, though there is data back to 2013.

- A year `<select>` above the period buttons, on the dashboard and on the resource page.
- "Current" is the first option and the default, and gives today's totals. The years follow, newest first.
- Choosing a year shows, for each period, the window that **starts** in that year: 1 Jan to 31 Dec 2016 for a calendar year, 5 April 2016 to 4 April 2017 for a financial year. The caption already spells out both years.
- The years come from the data: the API's `years=true` summary lists every year that has items. The dashboard asks for the resource type and the resource page for that resource, one extra request each. Offer every year from the first with data up to now, plus one earlier if a period crosses 1 January.
- All time isn't affected, so hide the select while it is chosen. With no periods defined, there is no select.
- The year is a `?year=` query parameter and the page reloads (loading every year up front would hit the API's rate limit). Links from the dashboard to a resource, and the resource page's Newer/Older links, keep it.
- **The resource page's list filters too**, so it always matches the total above it: a period lists the items in its window for the chosen year, All time lists everything. The items endpoint already takes `filter=effective_date:<from>:<to>`. So the period buttons reload the resource page, and the server has to know the chosen period (URL or cookie, not only `localStorage` as now).
- `ReportingPeriod::currentWindow()` gains a sibling that takes the start year, and `PeriodTotals` takes the year, including in its memo key. An invalid or future year falls back to Current.
- Shares and the share bar follow the chosen year. The dashboard's "Recent" lists stay as the latest items.

### 0.5 No uncategorised items while categories are on

With categories on, every item has a category and a subcategory, and the user has to fill in any that don't. With categories off, ignore them: no checks, no prompts, and anything already tagged is kept. This is the largest piece, in three stop points.

Items can be uncategorised today even with categories on:

- They were added before categories were on, or through the API by something else. On is the default, including for resource types picked up from the API.
- A failed category assignment on a new expense is only logged (`CreateExpense`), and `UpdateExpense::syncCategory` ignores failures after removing the old one.
- Copy-to copies an uncategorised expense as it is (`CopyExpense`).
- A recurring template saved while categories were off posts uncategorised once they are on.

**a) Stop making them**

- Add and edit: tell the user when the assignment fails. The expense exists by then, so send them to fix it, not to add it again.
- Copy-to: a source without a category goes to the prefilled copy form to choose one.
- Recurring: with categories on, a template without one doesn't post. It shows as failed ("needs a category") until edited.

**b) API support (costs-to-expect-api)**

- **List them.** Add `uncategorised=true` to the resource and resource-type item lists: items missing a category or subcategory, with the usual total count.
- **Categorise many at once** (decided 2026-12-31). Add `POST resource-types/{id}/items/categorise`, taking a category, a subcategory and a list of item ids (capped, e.g. 100). It adds what is missing and replaces a different category, all or nothing per request, checking every item belongs to the resource type and clearing caches as single assignment does.
- Without the bulk call each item costs two requests against a limit of about 60 a minute, so a few hundred would need a queued job and a table to track it.

**c) The categorise view**

`resource-types/{resourceType}/categorise`, behind `EnsureCategoriesEnabled`.

Getting there:

- **A warning, not a block** (decided 2026-12-31): the dashboard shows how many are left, with a link to the view, until there are none. Nothing else in the app is held back. The check is one extra request.
- A link in Settings while categories are on, and you are taken there after turning categories on if anything is missing.

What makes it quick:

- **Grouped by name.** Years of history repeat, so there is one row per name with its count, total and date range. Categorise the whole group at once, or open it and pick items.
- **Suggestions.** Where the same name has been categorised before, that category is filled in and marked as a suggestion. "Accept all suggestions" applies them; nothing is applied without a click. Built from recent categorised expenses, one request per resource.
- **Tick and apply.** Tick groups or single items, then pick category and subcategory in a bar that stays at the bottom of the screen.
- **Add a category or subcategory without leaving**, using the existing `CreateCategory` / `CreateSubcategory` actions.
- **Filters** for resource and year, and a search by name.
- An item that has a category but no subcategory shows the category and only needs the rest.

After applying, those rows go, the count drops and the choice stays in the bar for the next group. When none are left the page says so and the warning disappears. The list is fetched in large pages so grouping covers everything.

### Tests and finish

- The form saves both settings, blank naming falls back to the default, one of singular/plural on its own is rejected, and categories Off is stored.
- The split message uses the resource type's plural.
- The menu has a drop-down for two or more resources and a link for one.
- Date-window totals include items with no category or subcategory (API test).
- A chosen year moves calendar and cross-year windows correctly, the years offered match the data, Current matches today's totals, All time is unchanged, and the resource page's list matches its total.
- With categories on, none of the routes above leaves an item uncategorised. With them off, nothing is checked.
- The bulk endpoint refuses items from another resource type and changes nothing when any item fails (API tests).
- The categorise view groups by name, suggests from history without applying, and applies only what is ticked.
- Run `bin/css` after the Blade changes.

## Where things stand

- The API already has the `allocated-transaction` item type. `transaction_type` (`expense` | `income`) is **required** on create. On update (PATCH) it is optional, and left as it is when not sent. The type also has `publish_after` and `actualised_total` (total x percentage). Amounts are always positive. Summaries accept a `transaction_type` filter, but without it they add income and expense together.
- Cashflow lets you create a transaction resource type, but apart from Recurring (hidden for them), every form, action and total assumes `allocated-expense`. No `transaction_type` is sent, so adding an item gets a 422 from the API today. Nothing in the app knows about income.

### Already built that this plan can use

- `ResourceType::tracksExpenses()` and the `EnsureExpenseResourceType` middleware (404 for transaction resource types).
- `ExpenseItemPayload`: the one place that builds the POST body for an expense, whether manual, copied or recurring.
- `AssignItemCategory` / `CategoryAssignment`: category assignment that reports how far it got, so a retry can finish it.
- `PostRecurringRun` and `recurring_expense_run_items`: a tested claim-then-post pattern that resumes after a partial failure.
- `PostFailed` / `PostFailure`: turns an API refusal or an unreachable API into a short readable message.

## Behaviour we are building

- **Expense**: as today, straight to the API with `transaction_type=expense`.
- **Income** is a pipeline: `draft` -> `invoiced` -> `received`.
  - `draft` and `invoiced` live **only in Cashflow's database**. They never reach the API.
  - `late` is derived, not stored: status is `invoiced` and the expected pay date has passed.
  - Marking an income **received** posts it to the API as `transaction_type=income`. The received date becomes `effective_date`. From then on it counts in the main totals.
- **Income fields**: name, description, currency, expected pay date, category/subcategory (required while categories are on, see 0.5), percentage allocations across resources (same as expenses), plus pricing in one of three modes:
  - `hourly`: rate x hours,
  - `daily`: rate x days, or
  - `fixed`: the user enters the total directly (e.g. an invoiced amount).
  
  The total is always stored, so sums never need to know the mode. Hours and days can be fractional (7.5 hours, half a day).
- **Pending income** is counted but kept as a separate figure: totals and counts for draft, invoiced and late. It is never added into the main totals.
- **Totals** for a transaction resource type show income, expenses and net (income - expenses). There is no "gross" figure.

## Decisions (confirmed 2026-10-08)

1. "Approved" and "marked received" are the same step.
2. Pending figures are **not** filtered by reporting period. They show what is outstanding now, so last tax year's late invoice still shows.
3. The main totals are income, expenses, then net. Net is worked out per currency, never across currencies.
4. A received income row stays in the local database (read-only) once pushed. That makes retry after a partial failure safe, and it keeps the rate/quantity/invoice dates, which the API has nowhere to store. Edits after receipt go through the normal API item edit.
5. Three pricing modes from the start: hourly (rate x hours), daily (rate x days) and fixed total. Fixed total is its own mode, not an override of the other two.
6. Recurring is expense-only for now. The rework in `recurring-expenses.md` is built, and it already hides Recurring for transaction resource types. Transaction recurring comes later and builds on it: add `transaction_type` to the template and the payload, then lift the gate.
7. **Receiving** lets the user change the amount and the date. The dialog defaults to the invoiced total and today. The amount entered is what goes to the API. There are no partial payments: one income is received once.
8. **Expected pay date** is picked directly. It is required when an income is marked invoiced and optional on a draft. No payment-terms calculation.
9. **VAT/tax** is not handled yet and will be added later. Amounts are plain figures. Keep the table easy to extend (no assumptions baked into `total`).

## API changes (repo: costs-to-expect-api)

This one is additive and doesn't break the existing item types. Only Phase 4 needs it, so it can run in parallel with Phases 1-3. Start it early, because it needs deploying. (The API changes for 0.3 and 0.5 are described there.)

- **A. Summary grouped by transaction type.** Add a `transaction_types=true` summary parameter, on both the resource summary and the resource-type summary. It returns one row per currency and transaction type, `{currency, transaction_type, count, subtotal}`. Without it, Phase 4 needs two requests (income, expense) per window per scope, which doubles the pool sizes in `PeriodTotals`. The fallback is workable but costs more requests.
- No API change is needed for the pending income itself. It stays local by design.

## Phases

### API phase: groundwork (costs-to-expect-api)
- Parameter A on both summary endpoints, with the transformer and OPTIONS/docs updated, and tests.
- Check `transaction_type` can be changed through PATCH and that `include-unpublished` isn't needed.
- On the `code-review` branch, like the rest of the API work. Cashflow doesn't change.

### Phase 1: Transaction resource types work for expenses (cashflow only)
- Use `! $resourceType->tracksExpenses()` to spot a transaction resource type, no new helper.
- Expense create sends `transaction_type=expense` for transaction resource types. Add it to `ExpenseItemPayload` as an optional key, left out otherwise, so expense resource types and recurring post exactly what they do now.
- Edit sends no `transaction_type`: PATCH keeps the existing one.
- Copy keeps the source item's type, both copy-to (`CopyExpense`) and the prefilled copy form, which has to carry it through to `store`. Without this, copying an income item would post it as an expense.
- Item lists show an income/expense badge.
- Tests via `FakesTheApi`, with a transaction-typed resource type (its default is `allocated-expense`), and extend `ExpenseItemPayloadTest`.
- Result: a transaction resource type is usable for expenses, with no new storage.

### Phase 2: Local pending income (cashflow only, nothing pushed yet)
- Migrations and models, mirroring the `RecurringExpense` and `RecurringExpenseAllocation` pattern:
  - `pending_incomes`: `resource_type_id`, name, description, `currency_id`, `pricing_type` (hourly|daily|fixed, a string column), `rate` and `quantity` (both nullable, so null for fixed; quantity means hours or days depending on the type), `total`, `expected_on`, `status` (draft|invoiced|received), `invoiced_on`, `received_on`, `received_total`, `category_id`, `subcategory_id`.
  - `pending_income_allocations`: `resource_id`, percentage, `sort_order`, and nullable `api_item_id`, `api_item_category_id` and `categorised_at`. The last three are for Phase 3's retry, as on `recurring_expense_run_items`.
  - Delete is a real delete. `RecurringExpense` now soft-deletes, but that is for disable/restore, which pending income doesn't have.
- `isLate()` / `scopeLate()` derived from status and `expected_on`.
- Pricing: total = rate x quantity for hourly and daily, rounded half-up to 2dp, done in one place in an action class rather than in the controller. For fixed, the entered total is used as is.
- Validation: `expected_on` required to move to invoiced, optional on a draft.
- Routes, controllers and views under `resource-types/{resourceType}/income`: pipeline list grouped by state, create, edit, delete, "mark invoiced". Gated by the mirror image of `EnsureExpenseResourceType` (404 for expense resource types, runs after `ResolveResourceType`).
- Reuse the expense form components (split, details, amount). Add a pricing mode switch (hourly / daily / fixed) that shows rate + hours, rate + days, or just a total.
- Result: income can be drafted, invoiced and shown as late, entirely locally.

### Phase 3: Mark received -> API
- `MarkIncomeReceived` action. The user supplies the received amount and date, defaulting to the invoiced total and today (decision 7). Store them as `received_total` and `received_on`. For each allocation without an `api_item_id`: POST the item with `ExpenseItemPayload` (`transaction_type=income`, `total` = received amount, `effective_date` = received date, with the allocation's `percentage`), save the returned id straight away, then assign the category with `AssignItemCategory`, saving `api_item_category_id` and `categorised_at` as they happen. The row flips to `received` only once every allocation has an id and, while categories are on, its category. The retry must reuse the stored received amount and date, not read the form again.
- A retry after a partial failure resumes instead of duplicating. These POSTs aren't atomic; follow `PostRecurringRun`.
- Post in the web request, not through the queue: the user is there to see a failure and retry.
- Catch `ConnectionException` (`PostRecurringRun` does, `CreateExpense` doesn't) and reuse `PostFailed` for the message, moving it out of `Actions/Recurring`.
- Take a lock per income, so a double submit can't post twice.
- Once any allocation has an `api_item_id`, lock the row: no edit, no delete, only retry. Recurring lets a template be edited part-way through posting, which leaves the posted part on the old amount; don't copy that.
- A failed category assignment leaves the income unreceived, and a retry finishes it (0.5's rule).
- For hourly and daily income, add a line to the pushed description (e.g. `12.5h @ 40.00` or `3d @ 400.00`), since the API can't store the rate or quantity. If the received amount differs from the invoiced total, the line also says what was invoiced.
- Optional: "add income already received" on the create form, which skips the pending stage and posts straight through.
- Result: received income appears in the API and the existing item lists.

### Phase 4: Totals
- Pending totals use the invoiced `total`. Once received, the API's figure (the received amount) is what counts, so the item moves from pending to income and may change value by whatever the user adjusted.
- Extend `PeriodTotals` so a transaction resource type's entries carry `income`, `expense` and `net` per currency. Use API change A, or two requests per window if A hasn't landed. Keep the current `totals` shape for expense resource types.
- New `PendingIncomeTotals` service, local DB only so it adds no API requests. Per currency: draft, invoiced and late totals and counts. Per resource, it splits `total x percentage / 100` using the same rounding the API stores. For example, 33% of 100.01 must match what MySQL stores in `decimal(13,2)`.
- Dashboard hero and resource page: show income / expenses / net, and a separate "Pending income" figure with draft, invoiced and late counts, linking to the pipeline.
- Decide what the share bar means for transaction resource types, since `PeriodTotals::share()` assumes positive expense totals. Likely base it on income, or hide it.
- Run `bin/css` after the Blade changes.

### Phase 5: Hardening and copy
- Edge cases: multiple currencies, an allocation pointing at a deleted resource, the API down at the moment of receipt, the received date earlier than the invoiced date, a received amount of zero or less.
- README features and landing page copy ("money in and money out").
- Full test run.

## Risks

- The share bar and the headline figure in `PeriodTotals` assume expense-only data, so Phase 4 touches shared code. Keep the expense path's output identical, with tests pinning it.
- The API's rate limit is a consideration for Phase 4 if API change A isn't ready (see `config/app/api.php` on pool concurrency). The limit is being raised for specific accounts. Background recurring jobs now use the same user's allowance.
- Money maths currently uses floats with `number_format` at the edges. The rate x hours product and the allocation split should round explicitly, not rely on float formatting.
