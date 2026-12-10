# Context: Discount Codes

> Load this **instead of** reading the discount subsystem. ~900 tokens.

## Files
| File | Role |
|---|---|
| `app/Services/DiscountCodeService.php` | ⭐ `validate()`, `calculate()`, `syncRestrictions()`, `countUses()` |
| `app/Http/Controllers/DiscountCodeController.php` (255 lines) | CRUD + `stats`, `formOptions`, `validateCode`, `toggle`, `codeAvailable` |
| `app/Models/DiscountCode.php` · `DiscountCodePriceTier.php` · `DiscountCodeUser.php` | |
| `app/Http/Requests/StoreDiscountCodeRequest.php` · `UpdateDiscountCodeRequest.php` · `ValidateDiscountCodeRequest.php` | |
| `app/Services/Reports/DiscountCodeReportService.php` · `app/Exports/DiscountCodeReportExport.php` | Reporting |

## Tables
`discount_codes` · `discount_code_price_tiers` · `discount_code_users` · `price_details` · `transaction_details`

---

## Routes (all `auth:sanctum`)
```
GET   api/discount-codes/stats
GET   api/discount-codes/form-options
GET   api/discount-codes/code-available     ?code=…&ignore_id=…   (added 2026-08-26)
POST  api/discount-codes/validate
PATCH api/discount-codes/{discount_code}/toggle
      api/discount-codes            ← apiResource (index/store/show/update/destroy)
```
The four literal paths are registered **before** the `apiResource`, which is what keeps
`/stats`, `/form-options`, `/code-available` and `/validate` from being swallowed by
`GET discount-codes/{discount_code}`.
**Preserve that order** — it is deliberate, and the `credits` group gets it wrong
([ROUTES.md](../ROUTES.md#ordering-traps)).

---

## Validation order (`DiscountCodeService::validate`)

Each check returns immediately with its own HTTP status, so the *first* failure is what the user sees:

| # | Check | Status |
|---|---|---|
| 1 | code exists (`strtoupper(trim($code))`, `deleted_at` null) | 404 |
| 2 | `is_active` | 400 |
| 3 | `starts_at` not in the future | 400 |
| 4 | `expires_at` not in the past | 400 |
| 5 | `amount >= minimum_order_amount` | 400 |
| 6 | credit quantity matches an attached price tier — **only if tiers are attached** | 400 |
| 7 | user **is in** `discount_code_users` → **rejected** | 403 |
| 8 | global `max_uses` not reached (`countUses($id)`) | 400 |
| 9 | per-user `max_uses_per_user` not reached (`countUses($id, $userId)`) | 400 |

Codes are matched **upper-cased and trimmed**. Store them upper-cased or lookups miss.

---

## Client-side form rules (`DiscountCodeModal.jsx`, `ws-392`)

The admin create/edit drawer enforces its own bounds *before* the API sees them. None of this is
mirrored server-side — `StoreDiscountCodeRequest` only checks `numeric, min:0.01` — so these are UI
guard-rails, not a contract. A non-SPA client can still post values the drawer would refuse.

**Bounds come from the pricing table, not from constants.** An order of N credits falls in exactly one
tier and costs `N × that tier's rate`, so `getOrderBounds(priceTiers)` searches **every** tier for each
bound:
- `min` = `Math.min(...tiers.map(t => t.from × t.price_per_credit))`
- `max` = `Math.max(...tiers.map(t => t.to × t.price_per_credit))`

☠️ **Neither bound can be read off the first or last tier.** Nothing in `validatePricingTiers` requires
the rate to fall as volume rises, so a mid-table tier can bill more than the top one — on the seeded
table the middle tier's `999 × $8.85 = $8,841.15` beats the top tier outright. Taking the tier with the
largest `to` gets today's seed wrong by $2.95 and a re-rated table by hundreds.

☠️ **An open-ended top tier has no ceiling at all.** `to >= 99999` is the sentinel `CreditPage` renders
as “∞”; there is no dearest order behind it, so `max` comes back **`null`** and every field it would
have bounded is left unbounded above. Callers must test `max !== null` rather than compare against it.

The two bounds are **not** interchangeable, and this is the distinction the field split turns on:

| Field | Floor | Ceiling |
|---|---|---|
| `minimum_order_amount` | `bounds.min` — a threshold under the cheapest order is a no-op, always met | `bounds.max` — above the dearest order it is never met |
| **fixed** `value` | **none beyond `0.01`** | `bounds.max` — more could never be redeemed in full |

☠️ **Do not floor the fixed discount to `bounds.min`.** That figure bounds what a customer *spends*,
not what can be taken *off* it — flooring it makes “$10 off” impossible to create and locks every legacy
code under the floor out of being re-saved at all, even when the admin only touched the description. The
API agrees: `value` is `min:0.01` there, with no tie to the price table. Percentages are bounded by
constants instead: **0.1 – 100**. With no tiers loaded everything falls back (`min:0`, no max).

Each bound is quoted in its field's placeholder so the hint cannot drift from the rule — **without the
`$`**, because the `dc-adorn` chip is already showing one a few pixels to the left. `money()` carries the
symbol and belongs in error messages; `amount()` drops it and belongs inside the money fields.

☠️ **Keystroke filtering enforces the ceiling only — never the floor.** `exceedsLimits()` refuses a
keystroke that would exceed the max, add a third decimal, or run past the length of the ceiling written
out (`$4,500.00` → 8 characters is a typo). A floor is deliberately *not* applied while typing: `0.1`
has to be reachable by typing `0` then `0.`, and `29.60` by passing through `2` and `29`. The floor is
reported by the Yup schema on submit. Adding a floor to `exceedsLimits()` makes the smallest valid
discount impossible to enter.

The decimal count is taken from the **raw text**, not the parsed number — `29.605` parses to an ordinary
float and by then the extra digit is invisible. The length cap lives here because
`<input type="number">` ignores `maxLength`.

☠️ **`minimum_order_amount` has two spellings of “none”: blank and a stored `0`.** The column defaults
to `0` and the modal writes `0` back whenever the field is left empty, so `0` is what every code carries
that no threshold was ever chosen for. Both are transformed to `null` *before* the bounds apply
(`blankOrZeroToNull`) and a stored `0` is loaded back as a blank field showing “No minimum” — otherwise
reopening such a code fails validation on a field nobody touched. For the same reason the native `min`
attribute stays at `0` whatever the tiers say: Formik does not set `noValidate`, and a `min` of `$29.60`
would have the browser block the submit before the schema ever saw the `0`.

☠️ **`ws-402` (merged 2026-09-07) adds tier-reachability gating to the price-tier chips.** A package chip is
rendered disabled (`dc-chip--disabled`, with a title explaining why) when that package's priciest
possible order still falls short of the current Minimum Order — `tierReachesMinimum(tier, minOrder)`
checks `round2(tier.to × tier.price_per_credit) >= minOrder`, always `true` for an open-ended top tier
(`to >= UNBOUNDED_TIER_TO`, no ceiling to fall short of) and always `true` when there is no minimum. This
exists because restricting a minimum-order code to a package that can never reach that minimum would make
the code unredeemable — offered as a chip to pick around, not something the admin has to reason about
manually. `TierReachabilitySync` (renders nothing, mirrors `CodeAvailability`'s pattern) watches for a
Minimum Order raise that strands an **already-selected** chip and auto-deselects it via
`dropUnreachableTiers()` — so raising the minimum after picking packages can silently narrow the
selection, not just gray out new choices. This is UI-only: `DiscountCodeService::validate()` and
`StoreDiscountCodeRequest` are untouched, so a non-SPA client can still save a code with an unreachable
tier restriction.

☠️ **Switching discount type resets the whole form**, keeping only `code` (and its duplicate warning):
20% off and $20 off are different offers, and every limit, date and restriction was chosen against the
type being abandoned. `resetForm()` also clears `touched`/`errors`, which is what stops a stale
"Cannot exceed 100%." surviving the switch. **`BLANK_VALUES` must therefore list every field the form
owns** — add a field without adding it there and that field silently survives a type switch. Because the
reset reaches well past the two type-specific fields — it reactivates the code, clears its dates and
empties the **user allowlist** (empty = everyone), widening who may redeem — it is confirmed through `window.confirm()`
whenever the form has anything to lose, and done silently when it does not.

---

## ☠️ Traps

1. **Both restriction lists are now ALLOW lists (2026-10-12, merged: backend PR #315 / frontend PR #445).** `priceTiers` permit only the
   attached credit packages; `users` is now a real allowlist in `DiscountCodeService::validate()` (~line 54):
   non-empty users list = only those users may apply, empty = everyone. It used to be an exclusion list
   (listed users failed). UI label "Restrict to Specific Users" -> **"Allow Specific Users"**; audit label
   **"Allowed Users"**. ☠️ No data migration: existing codes with selected users flip meaning. Still populated
   by `syncRestrictions($discount, $userIds, $priceTierIds)` from the `user_ids` form field.
   - The allowlist 403 ("This discount code is not available to your account.") runs **after** the expiry,
     minimum-order and package checks (`DiscountCodeService.php:39-52`), so a non-listed user sees those 400s
     first — leaking the code's minimum order and package restriction.
   - Internal names were **not** renamed: `discountRestrictedUsers()` (`DiscountCodeController.php:50`) and
     `$restrictedUsersBefore/After` (`:236`) now hold the *allowed* users.
   - Audit history mixes meanings: pre-merge rows say "Restricted Users" (exclusion), new rows "Allowed Users".
     Anything reading audit history must handle both.
   - **No test covers the flip** — `AuditedDiscountCodeControllerTest.php` only had label renames.
   - SPA copy: `DiscountCodeModal.jsx:331` (label), `:376` (empty-state hint).

2. **Usage is counted from `transaction_details`, not from a counter.** `countUses()` aggregates, so
   `max_uses` is only as accurate as the transaction records. A payment that charged but never reached
   `POST api/payment/confirm` ([BILLING_CONTEXT](BILLING_CONTEXT.md)) does not count toward the limit.

3. **The usage check is not atomic.** Between `validate()` and `confirmPayment()` nothing holds a lock, so
   two concurrent redemptions can both pass a `max_uses` check on the last remaining use.
   `ws-451` (merged 2026-09-28) closes this on the **$0 path only**. `PaymentController::completeFreeOrder()`
   locks the code row before `validate()`
   ([BILLING_CONTEXT trap 10](BILLING_CONTEXT.md#10-a-100-discount-code-cannot-go-through-stripe-ws-451)).
   The Stripe path is unchanged.

4. **`value` and `minimum_order_amount` are `decimal:2` casts** — they arrive as strings from Eloquent.
   `$amount < $discount->minimum_order_amount` works via PHP's numeric-string comparison, but do not
   assume you are holding a float.

**Deleting a discount code releases its name for reuse** — changed by `ws-392` (2026-08-27), the
opposite of how it behaved before.

> ✅ **`ws-392` is merged and is the indexed tree** (as of the 2026-09-04 sync of `develop` at
> `486a5cef`). Both migrations are present, and `DiscountCodeController::codeAvailable()` now checks
> the default non-trashed scope with no `withTrashed()`
> ([DiscountCodeController.php:204-218](../../../TCV-Backend/app/Http/Controllers/DiscountCodeController.php#L204)).
> Read the right-hand column as current; the left is history.

| | before `ws-392` (≤ 2026-08-26) | **`ws-392`, now on `develop`** |
|---|---|---|
| `discount_codes.code` index | **unique**, spanning trashed rows | plain index (`2026_08_27_000001`) **+ `discount_codes_code_active_unique`** (`2026_08_31_000001`) — unique over live rows only |
| Where uniqueness is enforced | the database | the database, **narrowed to live rows**; `Rule::unique(…)->whereNull('deleted_at')` in `StoreDiscountCodeRequest` *and* `UpdateDiscountCodeRequest` supplies the 422 |
| `codeAvailable()` scope | `withTrashed()` — a deleted code stayed reserved forever | default scope — **live rows only** |

☠️ **The FormRequests are the message, not the guarantee.** `Rule::unique` is a SELECT with no lock and
no transaction around `DiscountCode::create()`, so two concurrent `POST api/discount-codes` can both
pass it. What stops the second row is `discount_codes_code_active_unique`: a writer that skips the
FormRequests (a seeder, a console command, a direct `DiscountCode::create()`) gets a `QueryException`
instead of a duplicate. Keep the `whereNull('deleted_at')` rule on **both** requests — dropping it from
either turns a friendly 422 into an unhandled 500, and widening it past `deleted_at` re-reserves
deleted names. Covered by `tests/Feature/DiscountCodes/DiscountCodeUniquenessTest.php`.

Redemption looks the code up with `->orderBy('id')` (`DiscountCodeService::validate`). At most one live
row can hold a name, so the order is belt-and-braces — but `countUses()` budgets `max_uses` per **row
id**, so an unordered `first()` would mean an arbitrary usage counter if a duplicate ever did appear.

The two migrations are ordered so the table is never left unconstrained: `2026_08_27_000001` only adds
the plain index, then `2026_08_31_000001` creates the live-only unique index **and drops the blanket one
last**. `down()` reverses in the same order, restoring the blanket index before removing its replacement.
That restore is the step that can fail: it only applies while no code is shared by a live and a trashed
row, so once a name has been reused after a delete, rolling back `2026_08_31_000001` needs one side
renamed or purged first. `2026_08_27_000001` rolls back cleanly either way.

`codeAvailable()` still answers `available: true` for an empty `code`, and `ignore_id` still excludes the
row being edited.

5. **Validation happens twice on different inputs.** `POST api/discount-codes/validate` validates against
   a client-supplied `amount`/`credits`; `POST api/payment/initialize` validates again with the real
   figures. Only the second one is authoritative — never grant a discount from the first call's result.
   ⚠️ `confirmPayment()` validates against the client's `original_amount`, so "real" here depends on
   Stripe charging the card. A code that covers the whole order (100%, or a fixed amount at or above the
   subtotal) cannot use that path: `amount` is `min:1`. Since `ws-451` (merged 2026-09-28) such an order goes to
   `POST api/payment/complete-free-order`, which prices the subtotal from `price_details` itself
   ([BILLING_CONTEXT trap 10](BILLING_CONTEXT.md#10-a-100-discount-code-cannot-go-through-stripe-ws-451)).
6. **The admin list's sort order (`DiscountCodeController::index()`, `ws-502`, on `develop` 2026-09-17).** Allowed
   `sort_by`: `code`, `type`, `expires_at`, `created_at`, `minimum_order_amount`, `is_active`. Anything
   else silently becomes `created_at`. The grid's columns send `code`, `type` (the *Discount* column)
   and `expires_at` (*Valid Until*).
   - **`type` was missing from that list before `ws-502`**, so sorting *Discount* returned newest-first
     in both directions. It now groups by type, then orders by `value`, because comparing 10% with
     $10.00 means nothing. The group order is spelled out,
     `orderByRaw("CASE WHEN type = 'fixed' THEN 0 ELSE 1 END …")`, so ascending lists *fixed* first
     on every engine. ☠️ **Don't simplify it to `orderBy('type')`.** `type` is
     `enum('percentage','fixed')` on MySQL (rebuild migration `2026_04_17_000001`), and MySQL orders an
     enum by **declared position** (*percentage* first), while SQLite stores a plain string and orders it
     alphabetically (*fixed* first). The first `ws-502` commit did exactly that, and its SQLite test pinned
     the opposite order to dev/QA. Fixed in the 2026-09-17 review round, checked on MariaDB 10.4: the
     `CASE` passes `DiscountCodeListSortTest` there and the plain column fails it.
   - **`expires_at` NULL means "Never"**, so it sorts after every date ascending and before every date
     descending (`orderByRaw('expires_at IS NULL …')`). MySQL's default puts NULLs *first* ascending.
     Expiries are stored at `endOfDay()`, so codes expiring the same day tie exactly.
   - **Every sort ends on `id`**, because `LIMIT/OFFSET` over ties is non-deterministic on MySQL.
     `code` alone never ties among live rows (the unique index above), but the rest do.
   Pinned by `tests/Feature/DiscountCodes/DiscountCodeListSortTest.php`. Its page-walk test passes even
   without the tiebreak (SQLite sorts ties stably); the id-order test is the one that guards it. The
   **redemptions report** had its own sort-key bug, in
   [REPORTING_CONTEXT](REPORTING_CONTEXT.md) trap 8.
7. **The admin grid's Status is derived on every read, not stored** (**`ws-521`**, ✅ **on `develop`
   since 2026-10-05** — backend PR #300, frontend PR #434 — and indexed 2026-10-13: `DiscountCode` is now
   18 methods in `METHOD_INDEX`).
   The two halves shipped together; an SPA older than PR #434 has no label for `limit_reached`.
   - **The bug it fixes:** `getStatusLabelAttribute()`, `scopeValid()` (the **Active** card and filter) and
     `stats()` only read `is_active` and the dates. A 1/1 code stayed **Active** even though checkout refuses
     it at step 8 above ("reached its usage limit").
   - **Precedence** (first match wins): `inactive` (switch off) → `expired` → **`limit_reached`** → `scheduled` →
     `active`. A code that is both expired and used up reads `expired`.
   - **`limit_reached` = `max_uses !== null && total_uses >= max_uses`.** `total_uses` is `countUses()`, so
     the badge, the Usage column and checkout share one definition of "a use". That includes migrated
     credits for `created_by = null` codes. ☠️ Don't reimplement the count in SQL for the badge. Change
     `countUses()` and `primeTotalUses()` together, or the screen and checkout disagree again.
   - **Not SQL-expressible, so `DiscountCode::limitReachedIds()` resolves it in PHP.** It loads the codes
     that have a `max_uses` **and are switched on and not expired**, primes their counts (2 queries), then
     returns ids. `scopeValid()` excludes them, and `scopeLimitReached()` (switched on, not expired) includes
     them. `stats()` returns a `limit_reached` count, and `index()` accepts `?status=limit_reached`. Cost
     scales with the number of live limited codes, not with page size, and the historic half can full-scan
     `credits`. The switched-on/not-expired narrowing came from the second `ws-521` review, so the Super Admin
     dashboard stops loading every capped code on each visit. It changes no result, because both scopes
     already drop those codes. ⚠️ So the ids aren't "every used-up code": a switched-off or expired code
     that's used up won't be in them. Don't reuse `limitReachedIds()` for anything that needs that.
   - **Both scopes take an optional `?array $limitReachedIds`** (`ws-521` PR review). Pass it when one
     request needs both, as `stats()` does: compute `limitReachedIds()` once and hand it to `valid()` and
     `limitReached()`, rather than paying for it twice. Omitted, each scope works it out itself.
   - **`scopeValid()` is the single definition of "Active"** (`ws-521` PR review). The Super Admin dashboard's
     `active_discount_codes` (`SuperAdminDashboardController::index()`) used its own `is_active` + expiry
     query, so it kept counting used-up and not-yet-started codes after the grid stopped. It now calls
     `DiscountCode::valid()->count()`. ☠️ Any new "active codes" figure must use `valid()` too, or it drifts
     from the Discount Codes page's Active card.
   - ☠️ **`is_active` is never flipped automatically.** It stays the admin's own switch. Raising `max_uses`
     makes a used-up code Active again with no toggle. An auto-flip would need the admin to re-enable it,
     and for dates a scheduler, which no environment runs (see
     [AUDIT_TRAIL_BACKEND_CONTEXT](AUDIT_TRAIL_BACKEND_CONTEXT.md)). QA's ticket asked for "Inactive". The
     screen says **Limit Reached** for the same reason it already says **Expired**: "Inactive" beside a switch
     that is on contradicts itself.
   - **Frontend:** `DiscountCodes.jsx` maps the key through `STATUS_TEXT` (`limit_reached` → "Limit Reached";
     the badge would otherwise print `Limit_reached` under `text-transform: capitalize`). There's a fifth
     stats card and a `.status-badge.limit_reached` style. The status `<select>` lives in `FiltersBar`, which
     is **defined but never rendered**: commit `0af4aa5` (2026-04-23, "Modification UI") commented
     `<FiltersBar />` out, and `54ad3e1` (2026-04-27) deleted the commented block. The page has had no status
     or type filter since. The `limit_reached` `<option>` is in `FiltersBar` anyway: the second `ws-521`
     review asked for it, so the filter works as soon as the bar is rendered again. Whether to bring the bar
     back is an open question for the product owner, not part of `ws-521`. Until then, used-up codes are
     findable only by the badge in the unfiltered list and the Limit Reached card's count.
   - **Still open:** trap 3's race on the Stripe path. Two simultaneous paid checkouts can push a code to
     "2 / 1". The badge will then correctly read Limit Reached, but the over-redemption already happened.
   Pinned by `tests/Feature/DiscountCodes/DiscountCodeLimitStatusTest.php` (10 tests: single-use,
   unlimited until expiry, both conditions, switch-off precedence, raising the limit, failed payments
   not counting, legacy credits counting, `show` agreeing with `index`, filter + stats split). The last
   one also asserts the dashboard's `active_discount_codes` matches the Active card (`ws-521` PR review).

## ☠️ Deployment warning: allowlist flip (2026-10-13, merged: backend PR #315 / frontend PR #445)

Before release, review the discount-code users pivot data: after the allowlist flip, any existing code with a **non-empty users pivot becomes usable ONLY by those users** (they were previously excluded). See [DISCOUNT_CONTEXT](DISCOUNT_CONTEXT.md) trap 1. There is no data migration.

## WLP buyers are added to a code's allowlist (WS-719, hotfix on `release/1.2.0`, unmerged)

`WlpCreditService::linkDiscountCode()` adds every WLP buyer to `discount_code_users` for `config('services.wlp.discount_code')`
(`WLP_DISCOUNT_CODE`, default `EYELOVEMYCHILD`, legacy code id 6 = new id 5).
- It does this **only when the code already has allowlisted users.** Since the allowlist flip, attaching the first user to an
  open code would make it usable **only** by that user, so the service skips with a warning instead.
- A missing code is skipped too; the credits still land.
- The WLP emails show the code only when the user was linked **and** `status_label === 'active'`.
- Full flow in [CREDITS_CONTEXT](../CONTEXT/CREDITS_CONTEXT.md#wlp-credit-purchases-webhook-ws-719-hotfix-on-release120-branch-ws-719-a052b844-not-merged).
