# Context: Credits

> Load this **instead of** reading the credits subsystem. ~2.3k tokens. Credits are the product's
> currency: one credit ≈ one test.

## Files
| File | Role |
|---|---|
| `app/Models/Credits.php` | ⭐ **The live model.** Grants, balance maths, `addCreditsToUser()` |
| `app/Models/CreditConsume.php` | ⭐ The spend ledger |
| `app/Models/Credit.php` | ⚠️ **Second model on the same table.** Near-dead — see trap 1 |
| `app/Http/Controllers/CreditsController.php` | List, grant, delete, revoke |
| `app/Http/Controllers/PaymentController.php` | `getCreditHistory()` — the unified view |
| `app/Http/Requests/CreditsAddRequest.php` | Grant validation |
| `app/Policies/CreditsPolicy.php` | Only `delete` returns anything but `false`. Since `ws-402` (2026-09-07) it finally reads `$user` — see trap 4 and [S-19](../SECURITY.md#s-19) |
| `app/Console/Commands/SettleNegativeCreditBalances.php` | `credits:settle-negative-balances`, one-time repair for pre-fix hidden debt. On `develop` since 2026-09-07 — **still nothing schedules it**, run it manually. **WS-670:** a no-op once `CREDITS_BALANCE_SOURCE=allocations` |
| `app/Models/CreditAllocation.php` | **WS-670.** Which grant paid for each spent credit (`credit_allocations`) — see [Credits expiry](#credits-expiry-ws-670-merged-2026-12-10) |
| `app/Console/Commands/BackfillCreditAllocations.php` | **WS-670.** `credits:backfill-allocations` — one-time replay of past spending onto grants; must run before the balance-source switch |
| `app/Console/Commands/ExpireUnstartedInvitations.php` | **WS-670.** `invitations:expire-unstarted`, scheduled daily 00:15 UTC — bookkeeping stamp only |
| `config/credits.php` | **WS-670.** `balance_source` ← `CREDITS_BALANCE_SOURCE` (`legacy` default / `allocations`) |
| `app/Exceptions/InsufficientCreditsException.php` | **WS-670.** Thrown by `Credits::spend()` when grants cannot cover a spend (→ 402 `INSUFFICIENT_CREDITS`) |

## Tables
`credits` (grants) · `credit_consume` (spends) · `credit_allocations` (**WS-670**: spend → paying grant) · `transactions` / `transaction_details` (Stripe link)

---

## The model: balance is derived, never stored

```
available = Credits::getTotalUserCredit(userId)          // SUM over non-expired grant rows
          − CreditConsume::getTotalConsumed(userId)      // SUM(credits_used)
```

`Credits::getAvailableCredits(int $userId): int|string` clamps at `max(0, …)`.

⭐ **WS-670 (merged 2026-12-10): that is now only the `legacy` formula.** `config('credits.balance_source')`
(`CREDITS_BALANCE_SOURCE`) picks it. In `allocations` mode the balance is *what is left on each active grant*,
read from `credit_allocations`, so a grant expiring loses only its **unused** credits instead of dragging
already-spent credit out of the client's other grants. Both modes live behind one SQL builder,
`Credits::balanceQuery($userIds = null, $source = null)` → rows of `user_id, has_unlimited, balance`;
`getAvailableCredits()` and the user / organisation lists (and their sort-by-credits) all read it — the four
inline copies of the formula are gone. ☠️ Never write a fifth. Full rules:
[Credits expiry](#credits-expiry-ws-670-merged-2026-12-10).

**There is no balance column.** Every read is two aggregate queries. Never cache the result across a
request, and never "correct" a balance by writing a number — write a grant or a consume row.

### Grant rows (`credits`)
| Column | Meaning |
|---|---|
| `credits` | quantity granted — **negative on `ws-402` (merged 2026-09-07)** for a `SOURCE_ADMIN_REVOKED` counter-entry |
| `source` | `0 = SOURCE_MANUAL` · `1 = SOURCE_PURCHASE` · `2 = SOURCE_REVOKED` · on `ws-402` (merged 2026-09-07) also `3 = SOURCE_ADMIN_REVOKED` · `4 = SOURCE_ADJUSTMENT` |
| `original_source` | **On `develop` since 2026-09-07 (`ws-402`).** Meaningful only on a `SOURCE_REVOKED` row: which grant (Manual/Purchase) funded the test this refund covers. Null otherwise — including on every refund written before the column existed. Cast to `integer` alongside `source`, because `CreditsPolicy::delete()` compares it with `===` and MySQL's PDO can hand an integer column back as a string |
| `has_expiry` / `expiry_date` | expiry is opt-in; `expiry_date >= today` to count — **compared as a DATE, see below** |
| `is_unlimited_credit` | see below |
| `coupon_code`, `price_per_credit`, `total_price`, `credited_by` | provenance |
| `parent_credit_id` | **WS-670.** On a refund (`SOURCE_REVOKED`) or claw-back row: the grant it belongs to, whose expiry it inherits. Null on legacy rows |
| `amount_paid` / `note` | **WS-670.** Super Admin only — `$hidden` on the model; only `CreditsController::index()/store()` call `makeVisible(Credits::SUPER_ADMIN_FIELDS)`. Null ("-") on grants created before the release. `price_per_credit` / `total_price` stay the list-price figure |
| `popup_30d_shown_at` / `popup_7d_shown_at` | **WS-670.** When the "credits expiring soon" popup was dismissed for this grant, per window |

### Spend rows (`credit_consume`)
| Column | Meaning |
|---|---|
| `credits_used` | quantity spent |
| `event_type` | `'test_invitation'` or `'test_completion'` |
| `ref_id` | **JSON array** (cast to `array`) of the ids the spend covers |

`CreditConsume::consume()` records **even for unlimited holders**, deliberately, for audit.
⭐ **WS-670: no spend path calls it directly any more** — every spend goes through `Credits::spend()`, which
records the consume row *and* the `credit_allocations` rows saying which grant paid.

### ⚠️ Expiry is compared DATE-to-DATE, and that changed behaviour

`expiry_date` is a **DATE** column. Comparing it against a DATETIME (`now()`, or
`now()->startOfDay()`) made a credit dated "expires today" stop counting from 00:00 **on its own expiry
day** — MySQL widens the DATE to midnight so `'2026-09-07' >= '2026-09-07 09:00'` is false, and SQLite
compares the two as strings with the same outcome. The holder lost a full day they were entitled to.

`getTotalUserCredit()` (both the unlimited probe and the finite sum) and
`CreditsController::checkDiscountCodeValidity()` now compare against `now()->toDateString()`, so a
credit or coupon dated today is valid for the whole of that day.

☠️ **This is a production behaviour change, not a portability no-op.** The in-code comment originally
described it as a SQLite fix, which undersold it — the same bug and the same change apply on MySQL.
Anything that reconciles credit balances across the boundary will see the shift. Pinned by
`tests/Feature/Credits/CreditsExpiryBoundaryTest.php`, which walks the day before / first second /
last minute / day after, for both finite and unlimited grants.

---

## `'Unlimited'` is a string

`getTotalUserCredit()` and `getAvailableCredits()` return the **string** `'Unlimited'` when the user has
any live `is_unlimited_credit` grant. Every caller must compare before doing arithmetic:

```php
$credit = Credits::getAvailableCredits($userId);
if ($credit !== 'Unlimited' && $credit < 1) { /* insufficient */ }
```

Forget the guard and PHP coerces `'Unlimited'` to `0` in a numeric comparison — an unlimited customer is
told they have no credits. Both `TestInvitationController` and `TestController::assignTest()` do guard;
copy their shape.

⭐ **`ws-480` (on `develop` since 2026-09-18, PR #254) adds a third kind of caller: one that refuses rather than adapts.**
An unlimited grant covers every test, so there is nothing left to sell — the credits page stops offering
the purchase flow, and all four routed purchase handlers answer **422** instead of taking the money
(`PaymentController::initializePayment()` / `confirmPayment()`, plus the two legacy
`StripePaymentController` halves).

📌 **The backend half does not compare against the string.** It calls
`Credits::hasUnlimited(int $userId): bool`, the single predicate added with the fix, which wraps the
`is_unlimited_credit` + `scopeActive()` query `getTotalUserCredit()` already ran (and which now calls it).
Use that for any new "is this account unlimited?" decision; `=== 'Unlimited'` remains the rule only for
code that has a `getAvailableCredits()` return value in hand. The SPA half still does a lower-cased
string compare, because what crosses the wire is the string. See
[BILLING_CONTEXT trap 9](BILLING_CONTEXT.md#9--the-unlimited-purchase-refusal-is-on-the-deprecated-surface-ws-480)
for why the refusal is returned rather than thrown, and why the two `confirm` copies log at `warning`.

---

## Where credits are spent

| Path | When | Amount | `event_type` recorded |
|---|---|---|---|
| `TestInvitationController::sendInvitations()` | at **queue** time, per email (`ws-404`) | 1 per invited address (always the authenticated caller since 2026-08-26) | `test_invitation` |
| `SendTestInvitationEmailsJob::markFailed()` | **refund**, per undeliverable address — or per row that passed the deferral cap (`ws-404`) | +1, as a `SOURCE_REVOKED` grant, `credited_by = null` | — |
| `SendPendingInvitations::expireStaleInvitations()` | **refund**, per row that expired while still `pending` (2026-09-15) | +1, `SOURCE_REVOKED`, `credited_by = null` | — |
| `TestAssignmentService` (via `TestController::assignTest()`) | at **assign** time — *unless* `test_invitation_id` is present | 1 | ⚠️ `test_completion` |
| — | never actually at completion | — | — |

⭐ **Invitation credits are now charged before the email is sent** (`ws-404`). Delivery moved out of the
request, so the whole batch is billed inside the insert transaction and each address that cannot be
delivered is refunded individually by the job. Consequences worth knowing:

- A send that is interrupted (container restart) leaves rows at `email_status = 'pending'` **already
  charged**. Two automatic paths finish them on `develop`: `SweepPendingInvitationsJob` (dispatched after
  the response from the send and invitation-list endpoints, so it needs web traffic) and the scheduled
  `invitations:send-pending` — ☠️ the latter only where `COMPOSE_PROFILES=workers` runs
  `backend-scheduler`, which is **off by default**. See [../JOBS.md](../JOBS.md).
- ⭐ **A row that expires while still undelivered is now refunded** (`expireStaleInvitations()`,
  2026-09-15). Before, it fell out of `awaitingDelivery()` (which needs `expires_at > now()`) and stayed
  charged forever. It runs only inside `invitations:send-pending` — so without the scheduler, only when
  an operator runs the command.

⭐ **`ws-404` narrows what counts as "undeliverable", and that changes the refund rate** (on `develop`
since 2026-09-15). A refund fires when the mail service **rejected the recipient**. Three things instead
leave the row `pending` with its charge and live token intact for a sweep to retry: never reaching the
host (refused connection, STARTTLS failure, SES cURL 6/7/35, SES throttling/5xx/credential errors), an
SMTP **4xx**, and a **sender-scoped quota 5xx** such as the QA host's 200-emails/hour cap. Full rules:
[../JOBS.md](../JOBS.md#-connection-failure-is-not-address-rejection).

⚠️ **Two cases still refund that a reader might expect to defer.** (1) A post-connect socket error —
`timed out`, `closed unexpectedly` — **fails** the row, because the server may already have accepted the
message and a retry would mail the patient again. (2) A row deferred more than
`mail.invitation_max_deferrals` (**36**, ≈6h of outage at one sweep per 10 min) is written off and
refunded. A long mail outage therefore still ends in a burst of `SOURCE_REVOKED` grants — just after
hours, not minutes.

☠️ Before this, an unreachable mail host produced a burst of `SOURCE_REVOKED` refund grants — one per
address in flight — and revoked every one of those invitations. The credits balanced, but the customer's
patients were silently un-invited and had to be re-sent by hand. If you are reconciling credit history
across a known outage window on `develop`, that burst is the signature to look for.

⚠️ **`SendTestInvitationEmailsJob::failed()` no longer refunds either.** It used to mark the whole batch
failed, revoked and refunded; it now only releases `sending` claims back to `pending`, leaving
`sent` and `failed` rows alone. The job dying says nothing about whether any address is deliverable.
This is reachable only under `mail.invitation_dispatch=queue`.
- A refunded row is also `is_revoked = true`, which deliberately blocks both resend and cancel — a
  resend would be free and a cancel would refund the same charge twice.
- The refund goes to `User::find($this->userId)`, the invitation's own owner — **not** the caller, who in
  a sweep is whichever customer's request happened to trigger it. `cancelUnregisteredInvitation()`
  credits `auth()->user()` instead, which is the same account there because its select is scoped to
  `user_id = auth()->id()` (📌 an earlier KB note called that a wrong-account trap; it is not).
- ⭐ **Every refund path is now race-guarded — one charge, one refund** (2026-09-15). `markFailed()`
  writes only `WHERE email_status='sending' AND is_revoked=false`; `expireStaleInvitations()` only
  `WHERE email_status='pending' AND is_revoked=false`; `cancelUnregisteredInvitation()` flips
  `is_revoked` with `WHERE is_revoked=false` and returns **409 "This invitation has already been
  cancelled."** if it lost. Whoever flips the flag owns the refund; the loser changes nothing. Before
  this, the expiry refund and a user's cancel could both refund one invitation.

☠️ **`Credits::addCreditsToUser($user, $credits, $creditedBy = false)`** — the third argument is new
(2026-09-15) and its default is a sentinel, not null. `false` (omitted) → `auth()->id()`, correct when a
human's own request triggers the grant. **Pass `creditedBy: null` from any automated path.** The sweep
runs inside *another* customer's request, so `auth()->id()` there recorded that stranger as the person who
refunded this customer's credit in `credits.credited_by`. The job's
`markFailed()` and `expireStaleInvitations()` both pass `null`.

☠️ **The `event_type` values are misleading.** Both spends happen before the test is taken, but the
direct-assign path records `EVENT_TEST_COMPLETION`. Any report filtering `credit_consume.event_type`
mis-attributes one of the two. Do not "correct" the constant without migrating existing rows — the
history would then be inconsistent in a different way.

The two must not double-charge: `assignTest()` skips the deduction when the request carries a
`test_invitation_id` (merged by `FlexibleAuthMiddleware` from the session), because the invitation
already paid. **If you change how `test_invitation_id` reaches `assignTest`, you change billing.**

### Refunds
Only `CreditsController::revokeCredit()` and `cancelUnregisteredInvitation()` refund, and they do it by
**granting a new row** with `source = SOURCE_REVOKED` — never by deleting a consume row. Refund is
always **1 credit**, even for a both-eyes (two-row) test, because a monocular pair is one purchase.

⭐ **WS-670: every refund (these two, plus the job's `markFailed()` and `expireStaleInvitations()`) now goes
through `Credits::refundFor()`**, and "always 1 credit" no longer holds in `allocations` mode: Unlimited-paid
→ no row, 0 refunded; paying grant already expired → the row is written *born expired*, 0 refunded. The
cancel / revoke responses carry `credits_refunded` (0/1) and `refund_reason` (`unlimited` · `expired` · null),
and the audit row records the real count. See [Credits expiry](#credits-expiry-ws-670-merged-2026-12-10).

`revokeCredit()` also sets every test in the group to `abandoned` and expires the invitation so the
patient's link stops working.

**WS-692 (PRs TCV-Backend #382 / TCV-Frontend #499, merged to `develop`):** neither refund path runs once
the taker has **started** the test (`PatientTest::groupIsInProgress()`): `revokeCredit()` → 422 `TEST_IN_PROGRESS`,
`cancelUnregisteredInvitation()` → 409 `TEST_IN_PROGRESS`. Since every new test is created `inprogress` with its plates,
`revokeCredit()` now effectively refunds only **migrated no-plates** tests. 📌 Signed off: a started Send Test / LMS test
whose link expires unfinished keeps its credit consumed; since 2026-11-26 the account can Resend it for 7 more days
on the same credit (no charge, no refund). Details: [INVITATION_CONTEXT](INVITATION_CONTEXT.md#in-progress-tests-no-revoke--resend-resume-for-in-office--ws-692-2026-11-25).

**`ws-402` (merged 2026-09-07) adds provenance to that refund row.** Both methods now call
`Credits::traceConsumedOrigin($user, $eventType, $candidateRefIds)` before granting the refund, and store
the result as the new row's `original_source`. `traceConsumedOrigin()` replays FIFO history — it never
reads a stored link, because `credit_consume` only records an aggregate count per event, not which grant
paid for it: find the consumption event the test belongs to, work out how many credits had already gone
out (other consumption, plus prior admin claw-backs) strictly before it, then walk the user's grants
oldest-first to see whose capacity that position falls inside. It falls back to `SOURCE_PURCHASE` — never
admin-deletable — whenever the trace can't be pinned down (e.g. the test was sent while the user held an
unlimited grant, which draws from no finite grant at all); understating what's revocable is the only safe
direction to be wrong in here. The point of recording it: `CreditsPolicy::delete()` (below) uses it to
decide whether *this refund itself* may later be deleted by an admin.

The two "prior outflow" queries inside it are **deliberately asymmetric**. `$priorConsumed` breaks a
same-timestamp tie on `id` (`created_at <` OR `created_at =` AND `id <`) because both sides are
`credit_consume` rows. `$priorAdminRevoked` cannot: those are `credits` rows being compared against a
`credit_consume` row, two independent id sequences with nothing meaningful to order across. It uses
`created_at <=` instead, counting a same-second claw-back as prior. That only ever pushes `$position`
further down the grant list, toward the `SOURCE_PURCHASE` fallback; under-counting would pull it back
onto an earlier Manual grant and mark a refund deletable that isn't. Do not "tidy" this into a matching
`id` tiebreak — there is no shared sequence to tiebreak on.

### Admin revocation (`DELETE api/credits/{id}`, `CreditsController::destroy()`)

This is the opposite direction from a refund — an admin taking back credits they (or a purchase) granted
— and on `develop` it is a straight `$credits->delete()`: the whole grant row is removed, including
whatever part of it the user had already spent. Every balance in the app is `granted − consumed` clamped
at zero, so deleting a partly-spent grant pushes `granted` below `consumed` and the clamp hides the
resulting deficit — invisible right up until the user's *next* grant or purchase silently pays it off.

**`ws-402` (merged 2026-09-07) replaces this with `Credits::revokeGrant($grant)`,** which takes back only the
**unspent** part:

- `Credits::getUnusedCreditsForGrant($grant)` reads `Credits::getGrantAllocation($userId)` — a FIFO
  spread of total consumption (tests) *and* prior admin claw-backs across the user's active grants,
  oldest first — to find how much of this specific grant is still unspent.
- Untouched (`unused === credits`) → the row is deleted outright, same as today.
- Partly spent (`0 < unused < credits`) → the row is **kept**, and a new negative
  `SOURCE_ADMIN_REVOKED` row (`credits = -$unused`) is written alongside it.

  ☠️ **The counter-entry inherits the grant's `has_expiry` / `expiry_date`, and must.**
  Written with `has_expiry = false` it outlived the grant it offsets: `scopeActive()` kept the −N
  forever while the +N dropped out on its expiry date, so the account's active total went negative by
  exactly the revoked amount and the user's next purchase silently vanished into the deficit. Grant 10
  with an expiry, spend 3, revoke 7 → correct today, **−7** the day the grant expires. That is the
  hidden-debt mechanism this method exists to eliminate, reintroduced by the fix for it — and
  `settleNegativeBalance()` is no safety net, because it is manual, one-shot, and this deficit is
  spurious rather than historical, so settling it would mint credits from nothing. Keep the pair
  symmetric: both count, or neither does. Pinned by
  `test_a_partial_revoke_does_not_leave_a_deficit_once_the_grant_expires()`. The original grant still
  shows what was given; the counter-entry shows what was taken back. Nothing is ever deleted or edited in
  place.
- Fully spent (`unused === 0`) → nothing to take back. The controller returns **422** ("These credits
  have already been used and can no longer be removed."), not a silent no-op.
- **Unlimited grant** → still deleted outright (there is no "unspent part" of unlimited), but losing it
  turns everything consumed while it was active into a debt against the user's finite credits — the same
  hidden-deficit problem as above, just triggered by losing the *unlimited flag* instead of a finite
  grant. `revokeGrant()` calls `Credits::settleNegativeBalance($userId)` afterward, which writes a
  `SOURCE_ADJUSTMENT` row for exactly the deficit if one now exists.
- **A grant that doesn't count toward the balance** → deleted outright; it already counted for nothing,
  so there is nothing to hand back and nothing to unbalance.

  ☠️ **This branches on `Credits::countsTowardBalance()`, not `hasExpired()` — the two are not
  opposites.** A row with `has_expiry = 1` and `expiry_date = NULL` (which `CreditsAddRequest` accepted
  until `required_if` was added) falls between them: `scopeActive()` excludes it, because
  `NULL >= today` is NULL and neither branch matches, so it never appears in `getGrantAllocation()` and
  its unused count defaults to `0`; while `hasExpired()` calls it *live*, because
  `&& $this->expiry_date` short-circuits before the date compare. Branching on `hasExpired()` here
  therefore skipped the delete and fell through to `$unused <= 0` → **422 "These credits have already
  been used and can no longer be removed"** on a grant nobody had ever spent. Permanently undeletable,
  and a regression against `develop`, which just deleted the row. `countsTowardBalance()` is the
  row-level mirror of `scopeActive()`; keep the two in step, and prefer it anywhere the real question
  is "does removing this row change the balance?"
- The whole thing runs inside `DB::transaction()` with `self::where('user_id', $userId)->lockForUpdate()`
  first — holding the user's ledger for the transaction so two concurrent revokes on the same user can't
  both read the same unspent balance and each write a counter-entry for it. No-op on SQLite (no row
  locks), so this protection is real only under MySQL.

`CreditsController::destroy()`'s response now also reports what actually happened. Both branches go
through `ApiResponse`, so they carry the standard `{success, status_code, message}` envelope:

| Outcome | Status | Message key | `data` |
|---|---|---|---|
| Whole grant removed | 200 | `api.credits_deleted` | `{revoked_credits, available_credits}` |
| Only the unspent part taken | 200 | `api.credits_partially_revoked` — `":revoked"` / `":used"` | `{revoked_credits, available_credits}` |
| Nothing left to take | 422 | `api.credits_already_used` | — |

Those three keys are new in `resources/lang/en/api.php` (+3 on the indexed tree's 78). The partial
message interpolates, which is why `ApiResponse::success()` / `error()` gained a trailing
`array $replace = []` passed straight to `__()` — see [HELPERS.md](../HELPERS.md#apiresponse).

⭐ **The partial message is the whole point of the feature, so it has to reach the user.** The grant row
is still on screen with a counter-entry beside it; a flat "Credits deleted successfully" toast would
contradict what the admin is looking at. That means the SPA delete thunk must not discard the response —
see the `createPaginatedCrudSlice` note in [FRONTEND.md](../FRONTEND.md#redux).

`GET api/credits` (the list) is enriched the same way: every row carries server-computed
`used_credits` / `revoked_credits` / `remaining_credits` from `getGrantAllocation()`, so the SPA can show a grant's real
state and gray out / disable revoking what's already gone (`AddCredits.js`, `addCreditsColumns.js` — new
"Utilized" column and "Revoked" status).

⭐ **`used` and `revoked` are reported separately** (`used_credits` / `revoked_credits`, alongside
`remaining_credits`). Both draw a grant down identically and the revocation maths only ever needs
`remaining` — but only `used` is something the *user* did. They were once summed into a single `used`
figure, so a grant of 10 where the user spent 3 and an admin clawed back 7 displayed "10 utilized" and
a disabled Delete tooltip reading *"Already used by the user"*. That is a factual claim about a
person's behaviour, and it was wrong. `getGrantAllocation()` now runs two FIFO passes over the same
ordering — consumption first, then claw-backs against what each grant has left — which yields exactly
the `remaining` the single-pool version did, so `revokeGrant()` is unaffected.

⚠️ **Consumption recorded under a lapsed unlimited grant is still spread across finite grants.**
`getGrantAllocation()` excludes `is_unlimited_credit` rows from the grant pool but draws on *all-time*
`credit_consume`, so an account that spent 10 under unlimited and is then granted 10 finite credits
sees that brand-new grant reported `used: 10, remaining: 0`, and revoking it returns 422. This is
**consistent, not corrupt** — `getAvailableCredits()` already returns 0 for that account, and deleting
the grant would push granted below consumed, which is the bug this whole branch exists to prevent. It
is trap 10's unlimited case; the remedy is `credits:settle-negative-balances`, not a change here. On
`develop` the row simply deleted, which is why it can look like a regression.

☠️ **Both fields are `null`, not `0`, on a row `getGrantAllocation()` never allocated against** — an
unlimited grant, or an expired one (the allocation walks `active()` grants only). `null` means "not
computed"; `0` would claim the grant was never touched. An expired grant of 500 that was spent in full
is the case that matters: reporting `0 used / 0 remaining` made the confirm dialog read *"0 of 0 credits
have been utilized. Delete this record and remove the remaining 0?"*. The SPA mirrors the distinction —
the Utilized column renders `—` and the dialog says the record no longer counts toward the balance
rather than quoting numbers. Any new consumer must treat null and zero as different answers.

**One-time repair for accounts already carrying the old bug's hidden debt:**
`php artisan credits:settle-negative-balances` (dry run by default; `--apply` to write) walks every user
with any `credit_consume` history, and for each whose `consumed > granted` writes a `SOURCE_ADJUSTMENT`
row for the deficit — the same repair `revokeGrant()` now does proactively for the unlimited-grant case.

A pre-fix revocation is not the only way an account gets there. **Expiry produces the identical
deficit**: consumption never decays, but a grant stops counting the day it expires, so a grant that was
spent and then expired — an expired *unlimited* grant included — leaves the same hole with no admin
involved. Those accounts are meant to be settled here too.

---

## The client's copy of the balance goes stale

`GET api/user/credits` (`UserController::getUserCredits()`) returns the balance for the **authenticated
caller only** — a Super Admin cannot push a new figure to the affected user, and there is no
broadcasting in this stack. The SPA re-fetches instead: `TCV-Frontend/src/hooks/useCreditsSync.js`
(ws-397, merged into `develop` 2026-08-31) refreshes on mount, on route change, on
tab focus and on a 60 s visible-only interval, so a grant or revoke shows up without a manual page
refresh. Details and its gotchas are in [FRONTEND.md](../FRONTEND.md#the-credit-balance-is-polled-not-pushed).

**`ws-402` (merged 2026-09-07) extends the admin-facing `AddCredits` grant list, not the balance poll above.** The
per-grant "Utilized" column and "Revoked" status come from the enriched `GET api/credits` response (see
Admin revocation, above) — a page load, not a timer, so it does not add to the polling cost noted below.

⚠️ **`getAvailableCredits()` logs a warning when the balance is negative — throttled to once an hour
per user.** It has to be: this is the hottest path in the subsystem (the poll above hits it every 60s
per open tab), and the accounts that trip it are exactly the ones still awaiting
`credits:settle-negative-balances`, so an unthrottled warning is one line per tab per minute,
indefinitely, per affected account. The throttle is a `Cache::add` on
`credits:negative-balance-warned:{userId}`. It is a standing condition, not an event — if you need
per-occurrence detail, log from the write paths instead of loosening this.

☠️ **That polling multiplies the derived-balance cost.** Every call is two aggregate `SUM`s — there is no
balance column and the result must not be cached — so each open portal tab now costs one such pair per
minute on top of its normal traffic. Any work that makes `getAvailableCredits()` heavier (extra joins,
per-grant expiry logic) is now paid on a timer, not just on page load. Cheapening it is the fix;
lengthening `POLL_INTERVAL_MS` only trades freshness away.

---

## ☠️ Traps

1. **Two models, one table.** `App\Models\Credits` (live) and `App\Models\Credit` (3 fillable columns,
   no business methods) both resolve to the `credits` table. Everything real uses `Credits`. Writing
   through `Credit` bypasses `addCreditsToUser()`'s defaults (`source`, `credited_by`, `total_price`) and
   silently produces a malformed grant. Use `Credits`.
2. **The balance check is not atomic.** `assignTest()` reads the balance inside a transaction, and the
   code comments admit it "reduces (but does not eliminate) the race window". There is no row lock and
   no `SELECT … FOR UPDATE` on the aggregate. Two concurrent assigns can both pass a 1-credit check.
3. **`Credits::transactions()` is a `hasOne`** despite the plural name, and it joins on `ref_id`
   (`hasOne(Transaction::class, 'ref_id')`). Do not assume a collection.
4. **`CreditsPolicy` returns `false` for everything except `delete`.** On `develop`, `delete` allows it
   only for `source === SOURCE_MANUAL` — and ☠️ **decides purely on the row, never reading `$user`**,
   while `Route::resource('credits', …)` carries only `auth:sanctum`. Any authenticated user can
   therefore delete anyone's Manual grant by id: [S-19](../SECURITY.md#s-19). Only
   `CreditsController::destroy()` calls `authorize()`; `store()`, `index()` and `show()` do not.

   **On `ws-402` (merged 2026-09-07)** the policy checks `$user->isSuperAdmin()` **first**, then the source
   rules — who, then what. `delete` also allows a `SOURCE_REVOKED` row whose
   `original_source === SOURCE_MANUAL`, so a refund is deletable only when it traces back to money the
   user never paid for. A denial is **403** on that branch, not 500 (see
   [ERROR_HANDLING.md](../ERROR_HANDLING.md)); `destroy()` itself no longer plain-deletes even a
   Manual/eligible row — see `Credits::revokeGrant()` above.

   ⚠️ **`index()` is still unscoped even on `ws-402`** — it reads `user_id` from the request, so any
   authenticated caller can list another user's grants along with the new per-grant usage figures.
5. **`GET api/credits/{coupon-code}` is unreachable.** `Route::resource('credits', …)` is registered on
   the line *above* it, so `GET credits/{credit}` (the resource `show`) matches first and
   `checkDiscountCodeValidity()` is dead code. See [ROUTES.md](../ROUTES.md#ordering-traps).
6. ~~**`sendInvitations` spends the credits of a `user_id` taken from an unauthenticated request body.**~~
   ✅ **Fixed 2026-08-26** —
   [S-13](../SECURITY.md#s-13--public-test-invitationssend-spends-any-users-credits-500-emails-at-a-time).
   The route is now `auth:sanctum` and the spend is always billed to `$request->user()`; `user_id` is no
   longer a validated input. **A short balance still truncates instead of failing** — `sendInvitations()`
   sends only the first `credit` addresses and returns 200, so a caller can ask for 500 and be charged
   for 3 without an error.
7. **`CreditsController::show($userId)` calls `->get($userId)`**, passing an int where Eloquent expects a
   column list. It is not routed (the resource `show` is), so it is currently unreachable — do not
   "restore" it without fixing the call.
8. **`ws-402` (merged 2026-09-07): `traceConsumedOrigin()` is a read-only replay, not a stored link — trust it
   accordingly.** It has no way to know which grant funded a test if the test was sent while the user held
   an *unlimited* grant (unlimited draws from no finite grant), so that case — and any other it can't pin
   down — falls back to `SOURCE_PURCHASE`, deliberately the never-admin-deletable answer. Do not read a
   `SOURCE_PURCHASE` `original_source` as proof the user paid Stripe for it; it may just mean the trace
   gave up safely.

   📌 **The code and this note used to disagree, and the code was wrong (fixed 2026-09-07).** Excluding
   `is_unlimited_credit` rows from the FIFO walk is not sufficient on its own: for a user holding
   unlimited *and* a finite Manual grant, the walk landed inside the Manual grant and returned
   `SOURCE_MANUAL` — marking the refund admin-deletable for a test that grant never funded, which
   overstates what is revocable. `traceConsumedOrigin()` now checks whether an unlimited grant was
   active at the event's timestamp and short-circuits to `SOURCE_PURCHASE` if so. Detectable only while
   that unlimited row still exists — an admin-revoked one is hard-deleted, and then the walk applies as
   before. Pinned by `test_unlimited_wins_over_a_finite_grant_the_test_never_drew_on()`.
9. **`ws-402` (merged 2026-09-07): the admin-revoke lock is MySQL-only.** `revokeGrant()`'s
   `lockForUpdate()` is a no-op on SQLite, so the "two concurrent revokes on the same user" race it exists
   to close is only actually closed in a MySQL-backed environment (dev/QA/prod) — a SQLite test suite can
   pass while the race still exists.
10. ☠️ **`ws-402` (merged 2026-09-07): the deficit maths compares active grants to all-time consumption, and that
    is correct. Do not "fix" it.** `settleNegativeBalance()` and `credits:settle-negative-balances` both
    compute `CreditConsume::getTotalConsumed()` (all-time, no expiry notion) minus
    `getTotalUserCredit()` (`active()` grants only). It reads like a bug — two different populations —
    and it has already been reported as one: *"grants free credits to healthy accounts"*, on the
    reasoning that a grant spent in full and then expired shows a deficit while owing nothing.

    It owes plenty. Consumption never decays but the grant stops counting at expiry, so the spend stays
    on the books with nothing behind it, and `getAvailableCredits()` — the same two sums — clamps the
    result at zero. Measured on a grant of 10, spent in full, then expired:

    ```
    active granted 0 · all-time granted 10 · consumed 10 → balance 0
    user then buys 5                                     → balance 0   ← the purchase is eaten
    ```

    The `SOURCE_ADJUSTMENT` row is what stops that, and it is always **exactly** the deficit, so it
    settles the balance to zero and never above it — no spendable credit is created at the moment it
    runs. Counting expired grants on the grant side instead (the suggested "fix") leaves the hole open:
    the deficit computes to 0, nothing is written, and the next purchase still disappears. The same
    applies to `revokeGrant()`'s unlimited branch — netting an expired grant off there under-credits by
    that grant's amount and re-opens the hole it exists to close. Locked down by
    `CreditRevocationTest::test_settle_command_repairs_a_grant_spent_before_it_expired()` and
    `…_does_not_hand_back_credits_that_expired_unspent()`.
11. **`GET api/credits` (the Add Credits grid) must not let stored stand-ins decide order** (`ws-502`,
    on `develop` 2026-09-17). An unlimited grant is stored as `credits = 0`, and "No expiry" is `has_expiry = 0` or a
    NULL `expiry_date`. Sorted naively, Unlimited mixed in with real zeros and "No expiry" came before
    every date ascending. `CreditsController::index()` now orders `credits` as `is_unlimited_credit`
    then `credits`, so Unlimited ranks above any amount, the same as the Users grid. `expiry_date` puts
    no-expiry after every date ascending. Every sort then ends on `id`.
    📌 **That tiebreak re-ordered an existing test.** A revocation counter-entry is written in the same
    second as the grant it claws back. Newest-first now reliably lists the counter-entry *above* the
    grant, where SQLite's insertion order used to put the grant first.
    `CreditRevocationTest::test_credits_an_admin_took_back_are_not_reported_as_user_usage` now finds the
    grant by `id` instead of reading `data.data.0`. Any new assertion on this listing should do the same.
    Pinned by `tests/Feature/Credits/CreditListSortTest.php`. ⚠️ The grid's
    All/Available/Used/Expired tabs still filter only the rows on screen
    ([FRONTEND.md](../FRONTEND.md#server-sorted-grids-ws-502)).
12. **An unlimited holder could be sold credits, and the purchase eaten later** — closed by `ws-480`
    (on `develop` 2026-09-18). **Nothing in the credit *model* forbids it**, which is why this stays on the list: the
    arithmetic below is still what happens if a grant reaches an unlimited account by any route the
    refusal does not cover. `BasePaymentProvider::createTransactionRecord()` writes a finite grant beside
    the unlimited one. While unlimited lives, `getAvailableCredits()` still answers `'Unlimited'`, so the
    purchase shows up nowhere. When it lapses, the new grant meets **all-time** consumption — including
    every test taken *under* unlimited — and is consumed by it: granted 10, consumed 10 under unlimited,
    balance **0**. That is trap 10's arithmetic, reached by buying instead of by being granted, and the
    repair is the same `credits:settle-negative-balances` (run it *before* the purchase, or the deficit
    it would have written has already been absorbed).
    ✅ `ws-480` now closes the door in the SPA (`CreditPage`, `Checkout`) **and on all four routed
    purchase handlers** — `api/payment/initialize`, `api/payment/confirm`, and both legacy
    `api/stripe/*` halves. It was for a time on the legacy surface only, which is the more useful lesson
    ([FRONTEND.md](../FRONTEND.md#credit-purchase-gate-ws-480),
    [BILLING_CONTEXT trap 9](BILLING_CONTEXT.md#9--the-unlimited-purchase-refusal-is-on-the-deprecated-surface-ws-480)).
    `ws-451` (merged 2026-09-28) adds a fifth grant-writing handler, `api/payment/complete-free-order` for $0
    orders. It carries its own copy of the refusal
    ([BILLING_CONTEXT trap 10](BILLING_CONTEXT.md#10-a-100-discount-code-cannot-go-through-stripe-ws-451)).
    ⚠️ Still uncovered by the refusal: an **admin grant** to an unlimited account
    (`CreditsController`), and `confirmACHPayment()`, which writes a grant but is not routed.
    ⚠️ **Undoing such a purchase is not a code path that exists**: `refund()` / `partialRefund()` are
    written but unrouted (BILLING trap 5), so it is a Stripe-side refund plus
    `CreditsController::destroy()` on the grant — which writes a `SOURCE_ADMIN_REVOKED` counter-entry
    (see *Admin revocation*), not a deletion.

---

## Super Admins get unlimited credits by default (2026-10-12, merged: backend PR #315 / frontend PR #445)

`Credits::ensureUnlimitedForSuperAdmin()` grants an `is_unlimited_credit` row; called from
`UserController::store` and `SuperAdminSeeder`; migration `2026_10_12_000001_backfill_unlimited_credits_for_super_admins.php`
backfills existing Super Admins. Known gap: `DELETE api/credits/{id}` can still revoke it. (The earlier gap "promotion via `UserController::update` does not grant it" is **closed**, see below.) SPA: "Log in as user" removed from the `Admin.js` screen (`userManagementColumns.js` renders it
only if `onLoginAsUser` is passed). ☠️ **Manage Credits was deleted from the shared `userManagementColumns.js`
itself**, so it is gone from **both** `Admin.js` and the customer `Users.js` page. `Users.js:142-145`
`handleAddCredits` (CUSTOMER → `/add-credits`) is still passed at `:160` but nothing reads it — dead code, and
customers have no Manage Credits entry from the Users list (`Organisation.js` → `organisationColumns.js` still
has one). Unconfirmed whether that is intended — ask the product owner before "fixing" either way.
Wording: ~~"Credits" everywhere~~ — **superseded 2026-11-04: the dashboard now says "Test Credits"** (see the last section of this file).

Traps (verified on `9082ae22`):
- ⚠️ `ensureUnlimitedForSuperAdmin()` (`Credits.php:169`) is a no-op whenever `hasUnlimited()` (`:101`) is
  already true — **including an expiring unlimited grant**. A Super Admin holding only a time-limited grant gets
  no default; when it expires they fall to finite credits and nothing re-grants. The backfill uses the same
  predicate. `usertype` has no cast, hence the `(int)` at `:174`.
- The default grant's shape is the contract demotion matches on: `source` 0 (`SOURCE_MANUAL`), `credited_by`
  NULL, `has_expiry` 0, `credits`/price 0. Don't change one without the other.
- The backfill skips soft-deleted users and its `down()` is a no-op (not reversible).
- No test covers `UserController::store`'s grant, `SuperAdminSeeder`, or the backfill migration.

## Role change syncs the default unlimited grant (2026-10-13, merged: backend PR #315 / frontend PR #445)

`UserController::update()` runs the update plus credit sync inside `DB::transaction`:
- **Promotion to Super Admin** -> `Credits::ensureUnlimitedForSuperAdmin()`.
- **Demotion** -> new `Credits::revokeDefaultSuperAdminUnlimited()`, which goes through `revokeGrant()` so negative-balance settlement still runs. It revokes only grants that are unlimited, `source` manual, `credited_by` NULL and `has_expiry` 0.
- ☠️ **Blind spot:** seeder/CLI-created grants also have `credited_by` NULL, so they are indistinguishable and are revoked on demotion too.
- ☠️ **Demotion hard-deletes the grant** (`Credits` has no `SoftDeletes`; `revokeGrant()` ~`Credits.php:500`) and
  `revokeGrant()` writes **no credits audit row** — only `CreditsController::destroy` audits. The only trace is the
  account-updated audit for the `usertype` change. `settleNegativeBalance()` (~`:613`) then writes a
  `SOURCE_ADJUSTMENT` row for everything consumed while unlimited (`credited_by` = acting admin); the demoted
  user ends at balance 0.
- Runs only on a usertype **transition** (before-value captured `UserController.php:223`, compared `:251-255`);
  a non-role update never re-grants.
- Tests: `tests/Feature/Users/AuditedUserControllerTest.php` — ⚠️ both role-sync tests call
  `skipWithoutOutboundDns()`, so a CI host without DNS skips them silently. Remaining gap: `DELETE api/credits/{id}` can still revoke the grant.

## Terminology: "Test Credits" in the dashboard UI (2026-11-04, merged: frontend PR #461, `6177cfe`)

**Display-only rename — no API, schema, route or backend change.** Bare "Credit(s)" labels in the SPA became
"Test Credits": Super Admin dashboard and admin tables (`SuperAdminDashboard.js`, `adminColumns.js`,
`dashboardColumns.js`, `organisationColumns.js`, `userManagementColumns.js`, `addCreditsColumns.js`), Integrated
Partners (`Organisation.js`), the Add / Manage Credits page and modal (`AddCredits.js`, `AddCreditsModal.js`),
the user-panel credit page, header chip, checkout and payment form (`CreditPage.js`, `Header.js`, `Checkout.js`,
`PaymentForm.js`), and the add-credits validation messages (`validationSchemaAddCredits.js`).

- Reverses the earlier "Credits everywhere" note above, so website and dashboard now agree on "Test Credits".
- ☠️ **Grep traps:** code identifiers, Redux keys (`userCredits`), API fields (`credits`, `credits_remaining`),
  routes (`/add-credits`, `api/credits`) and the backend's own message keys are **unchanged**. Searching the UI
  string "Test Credits" will not find the API, and searching `credits` will not find the label.
- The **Audit Trail** is the exception that needs a map — see [AUDIT_TRAIL_FRONTEND_CONTEXT](AUDIT_TRAIL_FRONTEND_CONTEXT.md#test-credits-labels-in-the-detail-modal-2026-11-04-merged-frontend-pr-461).
  Audit rows store the backend's label text, so history cannot be rewritten; the SPA relabels on display.
- Copy-only change: `AddCredits.test.js` and `AuditDetailSections.test.js` were updated; no other behaviour moved.

## "Get Test Credits" popup & the enterprise enquiry (WS-698, 2026-12-02, merged: backend PR #397, frontend PRs #519/#520)

Branches: TCV-Backend `feat/WS-698-credits-checkout-develop` (PR #397 → `develop`), TCV-Frontend
`feat/WS-698-credits-popup-develop` (PR #519 → `develop`), TCV-Website `feat/WS-698-organization-plan-copy`
(from `website-integration`, no PR yet — see [WEBSITE.md](../WEBSITE.md#organization-plan-copy--take-the-test-ws-698-2026-12-02)).
**Merge Backend first**: the SPA reads fields the old API does not send. Plan, QA matrix and ACs live in the
workspace's `.claude/plans/ws-698-credits-popup-followups.md`.

### What the user sees
`GetCreditsPopup` (`src/pages/UserPannel/GetCreditsPopup/`) opens on the dashboard **Home** only. Plan step is
closable (X / Escape); the payment step (embedded `Checkout`) is not — use Go Back. The enterprise card's
**Contact Us** files the enquiry straight into HubSpot with the sign-up profile (same `POST api/contact`), falling
back to `/user-panel/contact` when the profile is incomplete. Success copy: **"Request Submitted!" / "Thanks for your
query, our sales team will get back to you within 24 hours."**; OK closes the whole popup.

### When it shows — `Home.js`, ALL of these
`!dismissed` · credits loaded (`initialized`) · customer · **not impersonating** · `credits === 0` ·
`hasPurchased === false` · `!enterpriseEnquirySent`. A Super Admin never sees it (intended).

### New API fields (`GET api/user/credits`, `UserController::getUserCredits`)
| Field | Meaning |
|---|---|
| `has_purchased` | `Credits` row **or** `Transaction` row exists for the user — ever. True for purchased, admin-granted, unlimited, expired or revoked credits, even at balance 0. ☠️ Despite the name it is "ever had credit history", not "paid" |
| `enterprise_enquiry_sent` | `users.enterprise_enquiry_sent_at !== null` — stays true **forever**, so a user who has asked sales never gets the popup again |

Slice (`userCreditSlice.js`): `hasPurchased` is `null` until a read lands (**fails closed** — old backend ⇒ popup
never shows); `enterpriseEnquirySent` defaults `false`. Both reset by `logoutSuccess` and identity change.

### Enterprise enquiry rules (Backend, `ContactController`)
- One `enquiry_type=enterprise` enquiry per user per **rolling 24 h**; plain contact enquiries are never limited.
- State is a **DB column**, `users.enterprise_enquiry_sent_at` (migration `2026_12_02_000001`) — *not* the cache, so a
  deploy's `cache:clear` (`entrypoint.sh`) cannot reset it. (Earlier design used a cache key; replaced in review.)
- Written **only after HubSpot accepts** the enquiry, via a query-builder update (no model events, `updated_at`
  untouched). A failed send never locks the user out.
- A per-user **cache lock** (`enterprise-enquiry-lock:{userId}`, 90 s, `Cache::lock()->block(10)`) serialises
  check → send → mark so a double click files one ticket. 90 s must outlast a send: `HubSpotService::withBoundedTimeouts()`
  caps each HubSpot request at 15 s (5 s connect) and a send is ≤ ~4 requests. ⚠️ The timeouts are **opt-in and used only
  here** — `DistributorController` and plain enquiries keep Laravel's 30 s default.
- `GET api/contact/enterprise-status` → `{ sent, available_at }` (`sent` is the **24 h window**, not "ever").
- Refusals (both carry `error_code`; the SPA branches on it):

| Status | `error_code` | Meaning | SPA |
|---|---|---|---|
| 429 | `enterprise_enquiry_limit` | already sent in the last 24 h; body has top-level `available_at` | greyed **Sent** + tooltip |
| 409 | `enterprise_enquiry_in_progress` | the lock wait (10 s, `services.hubspot.enterprise_lock_wait_seconds`) timed out while a first send is still running and nothing is recorded yet | "Still sending" popup, button stays usable |

☠️ A lock timeout is **not** "already submitted": if the first send then fails nothing was filed. If the first send
finished meanwhile, the real 429 (with the date) is returned instead.

### Dismissal flag — once per login, across tabs AND apps (`src/constants/creditsPopup.js`)
- `localStorage` key `tcv_credits_popup_dismissed:<userId>`; the **value is a fingerprint of the login token**
  (`t<sanctum row id>`, the part before `|`; the secret is never stored; non-Sanctum tokens get an FNV hash).
- Why tied to the token: the marketing site and the dashboard share the browser's localStorage in production, and the
  website's sign-in modal (`AuthModal.jsx`) / header logout never touch the dashboard's flag. Every sign-in mints a new
  token, so the old flag stops matching — **no sign-in/out path in either app has to clear it**.
  `loginUser.fulfilled`, `logoutSuccess` and the `AxiosInstance` 401 branch also call `clearCreditsPopupDismissed()`,
  as tidy-up only.
- ☠️ **Not `sessionStorage`** (per tab: a new tab re-showed it) and **no cross-tab `storage` listener** (it closed the
  payment step in a second tab mid-payment, and a logout in one tab re-opened the popup in others). Home reads the flag
  on load / when user or token changes; a tab already open keeps its popup until its next load.
- The key holds a UI preference, not a secret; the user id is already in the `auth` localStorage entry, so no encryption.

### No flash after a purchase
`markPurchased` (`userCreditSlice.js`) sets `hasPurchased = true` and bumps `balanceVersion` (dropping any older read
still in flight) as soon as a payment succeeds — `PaymentStatus.js` after confirm, and the free-order path of
`PaymentForm.js` (which now also awaits `fetchUserCredits()` before navigating). Without it Home briefly rendered with
"balance 0, never purchased" and the popup flashed open. Orders started from the popup carry `returnTo: '/user-panel'`,
so the status page says **"Redirecting to home…" / "Go to Home now"** instead of "credits".

### "Sent" state (`GetCreditsPopup.js`)
Driven by `getEnterpriseEnquiryStatus()` on open and by a 429. It is `availableAt` in the **future** — compared with the
clock and re-rendered at expiry, so a tab left open past 24 h (or reopened modal) does not stay greyed. The tooltip sits
on a focusable wrapper `<span>` (a disabled button fires no hover/focus) with hover, focus and click triggers for mobile.

### Tests added
Backend: `ContactFormTest` (+12: limit/429, after 24 h, failed send not counted, plain unaffected, per-user, status, status auth,
in-progress 409, lock-timeout-after-success, survives `Cache::flush()`, column only on success, status after 24 h),
`Credits/UserCreditsHasPurchasedTest` (6), `Unit/Services/HubSpotServiceTimeoutTest` (2). Frontend: `GetCreditsPopup.test.js`
(copy, OK closes, Sent from status, 429, expired window, 409, failed status), `constants/creditsPopup.test.js` (7),
`userCreditSlice.test.js` (+`hasPurchased`, `enterpriseEnquirySent`, `markPurchased`). Not covered: `Home.js` gating, a
truly concurrent double submit, the migration on MySQL.

## Credits expiry (WS-670, merged 2026-12-10)

Branches: TCV-Backend `feat/WS-670-credits-expiry` → **PR #412** (merge `bcca1b3f`), TCV-Frontend
`feat/WS-670-credits-expiry-copy` → **PR #527** (merge `7baeae8`), both on `develop`. **Deploy them together.**
The backend's own runbook is `TCV-Backend/docs/releases/WS-670-credits-expiry.md` (pre-release checks, report
reading rules, rollback) — read it before touching the release. Decision ids (`D1`…`D25`) in code comments refer
to the WS-670 plan in the workspace's `.claude/plans/credits-expiry-v3-dev-plan.md`.

### What changes for users
- **Purchases expire** one calendar year after purchase, valid through the whole expiry day **in UTC**
  (`Credits::purchaseExpiryDate()` = `now('UTC')->addYearNoOverflow()`, set in `addCreditsToUser()` for
  `SOURCE_PURCHASE`). Purchases made before the release keep `has_expiry = 0` and never expire. Manual grants
  expire only if the admin sets a date, as before. **Nothing removes or limits existing Unlimited.**
- **An unstarted invitation expires with the credit that paid for it** (D12): it cannot be started, resent or
  revoked, and nothing is refunded. A **started** test carries on (D14). Taker copy: *"This invitation has
  expired. Please contact the sender."* — see [INVITATION_CONTEXT](INVITATION_CONTEXT.md#invitations-expire-with-their-credits-ws-670-merged-2026-12-10).
- **Manage Credits (Super Admin):** required **Amount Paid** (`$0` allowed, ≤ 2 dp, ≤ 99,999,999.99) and an
  optional **Note** (≤ 500 chars) on each grant. An **expired grant can no longer be deleted** (D13).
- **"Your test credits are expiring soon" popup** for clients, once at 30 days and once at 7 days before a grant
  expires. Reminder **emails are not in this release**.
- Copy: "Note: Credits are valid for **12 months** from the date of purchase." on Test Credits, checkout and the
  Get Test Credits popup. Test Credits page shows **Date** and **Expires on** as `MM-DD-YY`
  (`PaymentController::getCreditHistory()` date format `d-m-y` → `m-d-y`).

### ☠️ The balance-source flag — the one thing that can break balances
| `CREDITS_BALANCE_SOURCE` | Balance | Notes |
|---|---|---|
| `legacy` (**default**) | active grants − everything ever consumed | the pre-WS-670 formula; an expiring grant takes its full amount with it even if already used |
| `allocations` | sum of what is left on each active grant (`credit_allocations`) | per-grant; an expired grant loses only its unused credit |

- `Credits::spend()` writes allocations **in both modes**, but `allocations` is only correct after
  `php artisan credits:backfill-allocations --apply` has replayed pre-release spending onto grants.
  ☠️ **Setting the flag without the backfill makes every grant look unspent and balances jump up.**
- Release order: deploy (migrations run from `entrypoint.sh`) → backfill dry run (`--report=…csv`), review →
  `--apply` → set the flag **straight after** → restart / `config:clear && config:cache`. Keep the
  deploy→switch gap to minutes, off-peak: spends in between land on the wrong grants (the backfill corrects them),
  and invitations sent before the switch **never** get a `credit_id`, so never expire with credits.
- **Rollback is the flag** (`legacy`), never the migrations (rolling back drops Amount Paid / Note and the
  allocation history). The backfill writes nothing to `credits`, so `legacy` reads exactly as before.
- The backfill **refuses `--apply` once the flag is `allocations`** (dry runs still work): after the switch the
  allocations *are* the balance, and e.g. a revoked Unlimited grant is deleted with its allocations, so a replay
  would charge those tests to finite grants. One run at a time (cache lock); each user's credit rows are locked
  while that user is rebuilt.
- Expected backfill result: balances stay the same or go **up** (`flag = UP`: clients whose expiring grant was
  spent then expired while they held other credit — the bug WS-670 fixes, D25). Any `DOWN: REVIEW` row blocks
  `--apply`. `adjustment_unexplained` / `unallocated` should be 0.
- ☠️ **Do not run `credits:settle-negative-balances` between backfill and switch** (it would write an Adjustment
  the backfill never saw). After the switch it refuses by design (`usesAllocations()` → no-op).
- `phpunit.xml` pins `CREDITS_BALANCE_SOURCE=legacy` (`force="true"`); tests that need allocations switch it on
  themselves. Check the mode with `Credits::usesAllocations()` — never compare the config string yourself.

### Spending: `Credits::spend($user, $n, $eventType, $refIds)`
Every spend path calls it — `TestInvitationController::sendInvitations()` and both `TestAssignmentService`
start paths (clinic / org / LMS). Must run **inside the caller's transaction**: it `lockForUpdate()`s the user's
credit rows, then:
- a live Unlimited grant pays for everything (no finite credit touched);
- otherwise finite grants in **`scopeSpendOrder()`**: expiring grants first, soonest expiry first, then
  non-expiring, ties by `created_at`, `id` (D1/D22 — plain FIFO for purchases);
- short → `InsufficientCreditsException` in `allocations` mode, caught by the controllers as **402
  `INSUFFICIENT_CREDITS`** (`HttpStatus::PAYMENT_REQUIRED` is new). This is the race guard for two concurrent sends
  that both passed the balance check. In `legacy` mode it allocates what fits and lets the backfill rebuild.
- `ref_id` on `credit_allocations` = the single invitation id (`test_invitation`) or patient-test id
  (`test_completion`) the credit paid for.
- After a send, **only in `allocations` mode**, `CreditAllocation::stampInvitations()` copies the paying grant onto
  `test_invitations.credit_id` (one allocation per invitation). That link is what makes the invitation expire.

### Refunds: `Credits::refundFor($user, $eventType, $refIds, $creditedBy = false, $traceOrigin = true)`
- `allocations` mode: finds the paying allocation (`findPayingAllocation()`). **Unlimited paid → returns null,
  nothing refunded.** Otherwise the refund row gets `parent_credit_id` = paying grant and **copies its
  `has_expiry` / `expiry_date`** (D11) — so a refund of an expired grant is born expired and adds nothing.
- **Exception (decision "option A", 2026-12-09):** an invitation sent **before** the switch (`credit_id` NULL —
  `sentBeforeSwitch()`) refunds a usable, non-expiring credit with no parent, as before WS-670. Known gap: not
  applied to an in-office test started before the switch and revoked after its grant expired (very rare).
- `legacy` mode: writes a non-expiring 1-credit refund as before, `original_source` from `traceConsumedOrigin()`
  (so a refund of a purchased test cannot become admin-deletable). Unlimited-paid still refunds 1 in legacy.
- `refundOutcome($refund)` → `{credits_refunded, refund_reason}`; `refundOutcomeText()` gives the audit / response
  sentence. `REFUND_REASON_UNLIMITED = 'unlimited'`, `REFUND_REASON_EXPIRED = 'expired'`.
- Automated refunds (`SendTestInvitationEmailsJob::markFailed()`, `invitations:send-pending`'s
  `expireStaleInvitations()`) pass `creditedBy: null, traceOrigin: false`. Both now **skip** an invitation whose
  credits expired first: `markCreditExpired()` instead of a refund.
- Known gap (follow-up): revoking an Unlimited grant deletes it and its allocations; cancelling an invitation it
  paid for afterwards looks pre-switch and refunds a usable credit. No worse than pre-WS-670.

### Expiry rules and checks
- "Active" is unchanged (`scopeActive()` / `countsTowardBalance()`): `has_expiry = 0` or `expiry_date >= today`
  as a DATE — valid all of the expiry day in **UTC** (≈ 7 pm US Eastern). The SPA mirrors this in
  `src/utils/creditExpiry.js` (`dayOf`, `utcToday`, `isPastDay`) by comparing `YYYY-MM-DD` **strings** — ☠️ never
  `new Date('2026-12-08')`, which parses as UTC midnight = the previous evening in the US and greyed a grant out
  on its last valid day.
- `DELETE api/credits/{id}` on an expired grant → **422 `CREDITS_EXPIRED`** ("These credits have expired and can no
  longer be removed."). Deleting would cascade its allocations and a later backfill would re-charge those spends
  to live grants. A `has_expiry = 1, expiry_date = NULL` defect row stays deletable.
- `SuperAdminDashboardController` "recent users" `credits` now shows the **available** balance
  (`getAvailableCredits()`), not granted total.

### "Credits expiring soon" popup (PR 5)
- **API:** `GET api/user/credits` adds `expiring_soon` — `Credits::expiringSoonFor($user)`; **`[]` for Super
  Admins and for impersonation tokens** (`User::isImpersonated()`, new: token ability `impersonated-by:*`).
  Item shape: `{credit_id, kind: purchase|manual|unlimited, credits_unused (null for Unlimited), added_at,
  expiry_date, days_left, window: 30|7}`.
- Qualifies: own Manual/Purchase grant, no `parent_credit_id`, expiry within 30 days and not passed, still
  something to lose. **Refunds count toward their root grant's `credits_unused`** (buy 10, send 10, cancel 4 →
  the purchase shows 4 unused), following refund-of-refund chains (`refundsUnusedByGrant()`, 50-hop guard).
- Windows (`EXPIRY_POPUP_WINDOWS = [30, 7]`): ≤ 7 days → the 7-day window; ≤ 30 → the 30-day one; each shows once
  per grant. A grant first seen inside 7 days shows once.
- **Dismiss:** `POST api/user/credits/expiry-popup/seen` `{credit_ids: int[1..100]}` →
  `UserController::markCreditsExpiryPopupSeen()` → `Credits::markExpiryPopupSeen()` stamps the current window
  (a 7-day stamp also sets the 30-day column). **403 while impersonated.** Others' / out-of-window ids ignored.
- **SPA:** `src/pages/UserPannel/CreditsExpiryPopup/` mounted from `Header.js`, **only on `/user-panel` (Home) and
  `/user-panel/credit`** (`EXPIRY_POPUP_PATHS`) so Buy Credits never pulls a user out of a test or checkout.
  Fed by the existing `useCreditsSync` poll (`userCreditSlice.expiringSoon`). Static backdrop, no Esc — only
  **Close** / **Buy Credits** dismiss (both call `markExpiryPopupSeen`; the `.pending` reducer drops the ids at once
  so an in-flight poll can't reopen it). A failed dismiss just shows it again next load. Rows: "N credits expire
  on MM-DD-YY", a "N days left" / "Last day" tag, "Purchased/Added MM-DD-YY".

### Manage Credits page (`AddCredits.js`, Super Admin)
- `GET api/credits` and `POST api/credits` are now **Super Admin only** (`CreditsController::index()` → 403
  `api.forbidden`; `CreditsAddRequest::authorize()` → `isSuperAdmin()`). Both were open to any signed-in user —
  `POST` let a customer grant themselves credits, Unlimited included. See [SECURITY S-24](../SECURITY.md#s-24--post-apicredits-let-any-signed-in-user-grant-themselves-credits).
- `POST api/credits` now answers through `ApiResponse` (`api.credits_added`, 201) and audits **Amount Paid** and
  **Note**. Validation: `amount_paid` `required|numeric|min:0|max:99999999.99|decimal:0,2`, `note`
  `nullable|string|max:500`; the SPA's Yup schema mirrors it (string-typed so `1.234` is not rounded away).
- List: new **Amount Paid** column (purchase rows fall back to Stripe's `transactions.amount`, then `total_price`;
  pre-release manual grants show "-") and **Note** column (an ⓘ button opening the note). Note field has a live
  `n / 500` counter. Delete is disabled on expired grants ("Expired — these credits can no longer be removed").

### Refund copy in the SPA (`src/utils/creditRefund.js`)
- Confirm popups (Invited tab revoke/cancel, patient test list revoke) no longer promise a credit:
  `REFUND_CONFIRM_NOTE` = "Any credit it used will be returned to your balance, unless it was covered by Unlimited
  credits or has expired." — deliberately neutral, because the client cannot know which grant paid or the mode.
- Result popups use `refundOutcomeMessage(done, creditsRefunded, refundReason)` from the server's answer; a reply
  without `credits_refunded` (older server) keeps "… and 1 credit refunded."
- `revokeCredit` thunk now resolves `{status, creditsRefunded, refundReason}` (was the bare status) —
  `patientTestSlice` reducers read `action.payload?.status`.

### Schema (four migrations, all additive)
| Migration | Change |
|---|---|
| `2026_12_04_000001_create_credit_allocations_table` | `credit_allocations` (`credit_consume_id` FK cascade, `credit_id` FK cascade, `credits`, `ref_id`); `credits.parent_credit_id` (FK null on delete) |
| `2026_12_08_000001_add_credit_expiry_to_test_invitations_table` | `test_invitations.credit_id` (FK → `credits`, null on delete), `expired_at` — ⚠️ FK add can lock a big table on MySQL |
| `2026_12_08_000002_add_amount_paid_and_note_to_credits_table` | `credits.amount_paid` `decimal(10,2)`, `note` `text` |
| `2026_12_08_000003_add_expiry_popup_seen_to_credits_table` | `credits.popup_30d_shown_at`, `popup_7d_shown_at` |

`MigrateTcvUsersAndOrganizations` now also truncates `credit_allocations`.

### Traps
1. ☠️ **Never flip `CREDITS_BALANCE_SOURCE` to `allocations` on a database the backfill has not been applied to.**
2. ☠️ **New spend path? Call `Credits::spend()` inside a transaction**, never `CreditConsume::consume()` — a raw
   consume writes no allocation and, in `allocations` mode, the credit is simply never subtracted.
3. ☠️ **New refund path? Call `Credits::refundFor()`** and surface `refundOutcome()`; `addCreditsToUser(SOURCE_REVOKED)`
   writes a non-expiring credit with no parent, i.e. hands back credit that may have expired, or that Unlimited paid.
4. **Balance anywhere = `Credits::balanceQuery()` / `getAvailableCredits()`.** An inline `SUM(credits) − SUM(credits_used)`
   is the legacy formula and will disagree with the header in `allocations` mode.
5. `invitations:expire-unstarted` is **bookkeeping only** — every check reads `TestInvitation::isCreditExpired()`
   live, so expiry is enforced even with the scheduler off (`expired_at` just stays empty).
6. `amount_paid` / `note` are hidden on the model; a new Super Admin endpoint must `makeVisible(Credits::SUPER_ADMIN_FIELDS)`
   explicitly — and a client-facing one must not.
7. Legacy Stripe route `POST api/stripe/confirm-payment` is **unchanged (still grants 0 credits)** — an interim commit
   made it grant `credits_purchased` and was reverted: the route trusts the request and does not check payment.
   Follow-up ticket: check and remove/restrict it and `POST api/stripe/create-payment-intent` (the app uses `api/payment/*`).

### Tests added (backend)
`Credits/CreditAllocationsTest`, `CreditExpiryTest`, `CreditExpiryPopupTest`, `BackfillCreditAllocationsTest`,
`CreditsReviewFixesTest`, `ManageCreditsAmountPaidTest`, plus edits to `CreditHistoryTest`, `CreditRevocationTest`,
`CreditRevokeOriginTest`, `AuditedCreditsControllerTest`. Frontend: `CreditsExpiryPopup.test.js`,
`Header.expiryPopup.test.js`, `creditExpiry.test.js`, `creditRefund.test.js`, `addCreditsColumns.test.js`,
`validationSchemaAddCredits.test.js`, and updates to `InvitedPatientsTab`, `PatientTestList`, `userCreditSlice`,
`invitationErrors`, `testActionAvailability`, `GetCreditsPopup` tests. Not covered: the migrations on MySQL, the
backfill against a production-shaped dump (the runbook's dry-run step is the check).

---

## WLP credit purchases webhook (WS-719, hotfix on `release/1.2.0`, branch `ws-719` `a052b844`, not merged)

📌 **Status:** WS-719 is a **hotfix**. Branch `ws-719` was cut from and PRs into `release/1.2.0`, not `develop`. It is not
merged. The indexes are not regenerated for it, so `INDEXES/*` and `PUBLIC_ROUTE_AUDIT.md` do not list the route yet. The
earlier work-in-progress history (dummy commits) is still on branch `wlpTotcvUseradd`, which is what dev ran first.

**What it is.** WS-719 ports the legacy CodeIgniter `Webhook::add_credits_by_email` (`v2/application/controllers/Webhook.php`
in the old repo). **WLP** is a separate Waggoner client application that sells TestingColorVision credits. After a sale it
calls TCV server-to-server. TCV then finds or creates the buyer's account and adds the credits. The legacy Shopify
`index` / `order` webhooks in the same controller were **not** ported.

### Endpoint (WS-719)

`POST api/webhook/wlp/add-credits-by-email`. It is in the **public** part of `routes/api.php` (outside `auth:sanctum`),
with middleware `throttle:wlp-webhook` and `VerifyWlpApiKey`.
- `wlp-webhook` is a named limiter: 60/min (`AppServiceProvider::WLP_WEBHOOK_PER_MINUTE`), keyed by `$request->ip()`, with the
  shared 429 response and `Retry-After` header (WS-719). It replaced a bare `throttle:60,1`, which returned **500** instead of 429
  for a JSON request (trap 8).
- A second WLP route, `check-purchase-eligibility`, is called **before** payment. See
  [Pre-payment eligibility check](#pre-payment-eligibility-check-ws-719).

| Piece | File | Notes |
|---|---|---|
| Auth | `app/Http/Middleware/VerifyWlpApiKey.php` | Shared secret in header **`X-WLP-Api-Key`**, compared with `hash_equals` against `config('services.wlp.api_key')`. Key unset → **503** `api.wlp_not_configured` (fails closed). Missing/wrong key → **401** `api.wlp_invalid_api_key`, logged with the IP. Legacy had **no auth at all** |
| Validation | `app/Http/Requests/WlpAddCreditsRequest.php` | Legacy field names kept: `email` (required, `email:rfc` — no DNS check, deliberately), `add_credits` (required int **1–100000**, `MAX_CREDITS`), optional `first_name`, `last_name`, `address`, `city`, `province`, `country`, `zip`. `email` is trimmed and lowercased in `prepareForValidation()`. 422 is the standard validation JSON |
| Controller | `app/Http/Controllers/WlpWebhookController.php::addCreditsByEmail()` | **201** new account / **200** existing, message `api.wlp_credits_added`, `data: {user_id, email, user_created, credits_added, discount_code_linked}`. `LockTimeoutException` → **409** `api.wlp_request_in_progress` (nothing written, safe to retry). `WlpAccountNotEligibleException` → **422** with `error_code` `WLP_ACCOUNT_DELETED` / `WLP_ACCOUNT_RESTRICTED` / `WLP_ACCOUNT_NOT_ELIGIBLE` (nothing written, **not** retryable; see the refusals below), logged as a warning with `user_id`, `account_status` and `credits` where known (WS-719). Any other error → 500 `api.error`, logged as exception class, code, `file:line` and `credits` only. There is no `getMessage()` and no exception object, because a `QueryException` message carries the SQL bindings: the buyer's email, name and address (WS-719) |
| Logic | `app/Services/WlpCreditService.php::grant()` | See below |
| Account rule | `app/Services/WlpPurchaseEligibilityService.php` | `assertCanBuy()` (webhook) and `check()` (pre-payment check): one rule for both routes, so they can't disagree (WS-719) |
| Config | `config/services.php` `wlp.api_key` (`WLP_API_KEY`), `wlp.discount_code` (`WLP_DISCOUNT_CODE`, default `EYELOVEMYCHILD`) | `HttpStatus::SERVICE_UNAVAILABLE = 503` was added for the middleware |

### What `WlpCreditService::grant()` does (WS-719)

1. **Serialises per email**: `Cache::lock('wlp-credits:'.sha256(email), 30)->block(10)` plus one `DB::transaction`.
   This is needed because `users.email` is **not unique** (dropped 2026-09-07). Without it, two concurrent calls create two accounts.
2. **Finds the account** with `User::primaryForEmail()`, then **refuses an account that can't buy**
   (`WlpPurchaseEligibilityService::assertCanBuy()`, WS-719; it was `WlpCreditService::assertAccountCanBuy()` until the
   pre-payment check needed the same rule). It runs inside the lock and transaction even when WLP has already checked,
   because the account can change between the check and the payment. It throws `WlpAccountNotEligibleException` before anything is written: no
   account, no credits, no allowlist link, no email. The controller answers **422**:

   | Case | `error_code` | Message key | Log warning |
   |---|---|---|---|
   | No live account, and a **deleted customer or organisation** holds the address. It keeps blocking it, as in `UserRequest` | `WLP_ACCOUNT_DELETED` | `api.wlp_account_deleted` | `WLP purchase refused: deleted account.` + `credits` |
   | The matched account is **inactive or suspended**. Only happens when no active account holds the address, because `candidatesForEmail()` ranks an active one first | `WLP_ACCOUNT_RESTRICTED` | `api.wlp_account_restricted` | `… restricted account.` + `user_id`, `account_status`, `credits` |
   | The matched account is a **Super Admin** (checked before status) | `WLP_ACCOUNT_NOT_ELIGIBLE` | `api.wlp_account_not_eligible` | `… Super Admin account.` + `user_id`, `credits` |

   - Messages (WS-719):
     - Deleted: "The account for this email address has been deleted. Your credit purchase could not be completed. Please contact TestingColorVision support."
     - Restricted: "The account for this email address is restricted. Your credit purchase could not be completed. Please contact TestingColorVision support."
     - Super Admin: "This email address belongs to a Super Admin account. Your credit purchase could not be completed. Please contact TestingColorVision support."
   - All three are sent **after** WLP has charged the buyer (WLP calls TCV after the sale), so each refusal needs a refund
     on the WLP side. The [pre-payment check](#pre-payment-eligibility-check-ws-719) exists to make these rare.
   - ⚠️ The Super Admin message tells WLP that the address belongs to an admin. Only callers holding the API key see it.
   - **Organisation** accounts are credited like customers.
   - A **deleted Super Admin** gives its address up, so a new customer account is still created.
   - Refusals are logged only; there is no audit row.

   Otherwise, when no account matched, `createCustomer()` creates one:
   - `usertype` CUSTOMER, `account_status` active, `email_verified` `'no'`.
   - Country, state and city go through `LegacyLocationResolver`. Text that doesn't resolve is kept in `legacy_country` / `legacy_state`.
   - `password_setup_token` comes from `Password::broker('setup')`. Legacy used `md5(email)` as both password and token.
   - The default test (`TestConstants::DEFAULT_TEST_TITLE`) is assigned.
3. **Adds credits**: `Credits::addCreditsToUser($user, ['credits' => add_credits, 'source' => SOURCE_PURCHASE], null)`.
   - `credited_by` is null (system action). `price_per_credit` / `total_price` are 0, since WLP sends no price.
   - **Exactly `add_credits`.** Legacy added **one extra free credit** to every purchase; that is deliberately dropped.
   - `SOURCE_PURCHASE` means an admin can't delete it as a manual grant.
   - **An account that already holds Unlimited still gets the grant** (WS-719). WLP has already taken payment, so it
     can't be refused the way the routed purchase handlers refuse (ws-480). It is flagged instead: a `Log::warning`
     ("WLP purchase added to an account that holds Unlimited credits", with `user_id` and `credits`) and an audit
     detail `Note: Account holds Unlimited`. The email's balance still reads "Unlimited credit(s)".
4. **Links the discount code** (`linkDiscountCode()`): adds the user to the `WLP_DISCOUNT_CODE` allowlist (`discount_code_users`).
   - Only when the code exists **and already has allowlisted users**. Attaching one user to an open code would restrict it to that user ([DISCOUNT_CONTEXT](DISCOUNT_CONTEXT.md) allowlist flip).
   - A missing or open code is skipped with a warning; the credits still land.
   - Prod check 2026-12-08: legacy code id 6 = new id 5 `EYELOVEMYCHILD`, active, 205 allowlisted users.
5. **After commit**, emails the buyer and writes the audit rows. A mail failure is logged and swallowed; the credits stand.

### Pre-payment eligibility check (WS-719)

WLP calls this **before** the buyer can use "Proceed to payment", so an address the webhook would refuse is stopped
before anyone is charged. It is WS-719 Part 2, in the same ticket and branch as the webhook.

`POST api/webhook/wlp/check-purchase-eligibility`: public, middleware `throttle:wlp-eligibility` then `VerifyWlpApiKey`
(same `X-WLP-Api-Key`, no new env variable).

| Piece | File | Notes |
|---|---|---|
| Validation | `app/Http/Requests/WlpCheckEligibilityRequest.php` | `email` only. Trimmed, lowercased and validated exactly like `WlpAddCreditsRequest`, so both routes look up the same address |
| Controller | `WlpWebhookController::checkPurchaseEligibility()` | Calls `WlpPurchaseEligibilityService::check()`. **Writes nothing**: no user, credits, allowlist row, email or audit row |
| Rule | `WlpPurchaseEligibilityService::check()` | Returns `null` (eligible) or the `WlpAccountNotEligibleException` **without throwing it** |
| Rate limit | `AppServiceProvider` `wlp-eligibility` | `WLP_ELIGIBILITY_PER_MINUTE = 300`, keyed by `$request->ip()`, shared 429 + `Retry-After`. 300 is a **starting figure** until WLP gives its peak checkouts per minute (2–3 checks per checkout). Runs before the key check, so bad-key floods are limited too. Separate bucket from `wlp-webhook` |

Responses:
- **Eligible** → 200 `{success: true, message: "Eligibility checked.", data: {eligible: true}}`. The same answer for "no
  account yet" and "active account", so it doesn't reveal whether an account exists.
- **Not eligible** → 200 `data: {eligible: false, error_code, message}`, with the same `error_code` and message the
  webhook's 422 carries (table in step 2 above).
- Missing or wrong key → 401. Key not configured → 503. Invalid email → 422 with `errors`. Over the limit → 429.
- Nothing else is returned: no name, user id, usertype or balance.
- A refusal is logged as `WLP eligibility check: not eligible.` with `reason`, `user_id` and `account_status` where
  known. Never the email. Eligible answers are not logged.

WLP's side (their own work): check on email entry or change, keep "Proceed to payment" disabled until eligible, check
again server-side when the button is clicked, call from WLP's server only (never the browser, the key must not leak),
and still handle the webhook's 422 with a refund.

### Credit expiry and WLP (WS-719 × WS-670)

- **On `release/1.2.0`, WLP credits do not expire.** `addCreditsToUser()` there has no purchase expiry.
- **Once the hotfix is merged forward into `develop`**, WS-670's `addCreditsToUser()` gives every `SOURCE_PURCHASE` grant `has_expiry = 1` and `expiry_date = purchaseExpiryDate()` (one year, UTC). WLP credits then expire like any purchase, with no WLP code change.
- The emails and audit row read the grant's own `expiry_date`, so they follow automatically: blank on release, a date on develop.

### Emails (WS-719)

Two new editable `email_template` rows. A Super Admin edits them under Settings > Email Templates. The wording is
**temporary**; the client will supply the final text, which is an edit in Settings, not a code change.

| Dropdown label | Key | Notification | Sent when | Required link | Other placeholders |
|---|---|---|---|---|---|
| WLP Purchase - New User | `wlp_account_created` | `WlpAccountCreatedNotification` | account was created | `{{set_password_url}}` (`/set-password/{token}?email=`, 48 h setup broker) | `{{first_name}}` `{{last_name}}` `{{credits}}` `{{expiry_date}}` `{{coupon_code}}` |
| WLP Purchase - Existing User | `wlp_credits_added` | `WlpCreditsAddedNotification` | account already existed | `{{login_url}}` (`config('app.frontend_app_url')` = `FRONTEND_URL` + `/app`, then `/login`) | same + `{{available_credits}}` (balance after this purchase; may be `Unlimited`) |

- The legacy system sent **only** the new-user email (`website/set_pass_email_template.php`). The existing-user email is **new behaviour**.
- New users no longer get `ResetPasswordNotification`'s generic set-password mail; they get the WLP email instead.
- **Optional lines are dropped, not left blank.** Both notifications call `SystemEmailTemplateService::render(..., omitParagraphsWhenBlank: ['expiry_date', 'coupon_code'])`, which removes the whole `<p>` holding a blank placeholder:
  - `{{expiry_date}}` (format `F j, Y`) is blank when the grant doesn't expire. That is always the case on `release/1.2.0`.
  - `{{coupon_code}}` is filled only when the user was linked **and** the code's `status_label === 'active'`, so the email never offers an inactive, expired or limit-reached code.
  - ⚠️ An admin who moves either placeholder into a paragraph with other text will lose that paragraph whenever the value is blank.
- **Seeding:** each row has its own idempotent migration, `2026_12_09_000001_seed_wlp_account_created_email_template` and `2026_12_10_000001_seed_wlp_credits_added_email_template`. `2026_10_12_000002` had already run everywhere. Each `down()` deletes the row only while its body is unchanged.
  - ⚠️ Dev ran the first migration from the `wlpTotcvUseradd` branch, so its `wlp_account_created` row holds the older body with **no expiry paragraph**. Changing `SystemEmailDefaults` doesn't update stored rows.
- **Labels:** `TestEmailTemplateController::SYSTEM_TEMPLATES` and `SYSTEM_LINK_LABELS` hold the dropdown labels and link labels (`Set Password`, `Sign In`). The SPA needs no change; it is driven by the backend's `available` list.

### Audit (WS-719)

Both rows have a **null actor** (system action):
- **`New User is registered`** (`accountEventKey(CUSTOMER, 'created')`): written for a new account, with details Name, Email, Source `WLP`.
- **`Credits assigned to user account`** (`creditEventKey(usertype, 'assigned')`): written for every purchase, with details Type `Fixed`, Credits, Source `WLP purchase`, Added Date, Expiry Date (blank on release), plus `Note: Account holds Unlimited` when the account already held Unlimited.

### Deploy (WS-719)

- `WLP_API_KEY` must be in the server env (`BACKEND_ENV`) **and** in the compose `environment:` allowlist. The branch adds `WLP_API_KEY: ${WLP_API_KEY}` to `docker-compose.yml` and `docker-compose-dev.yml`.
- Compose is devops-owned, so call this out in the PR.
- Recreate the container (`docker compose up -d --force-recreate`); a restart does not pick up new env.
- With the key missing, every WLP call gets a 503, which is the first thing to check if "WLP buyers got no credits".
- Use **one key per environment** (dev, QA, UAT, prod), shared with the WLP team over a secure channel only.
- WLP needs only the new URL and the header. The payload is the legacy one.

### ☠️ Traps (WS-719)

1. **No idempotency.** A WLP retry after a timeout, where TCV succeeded but the response was lost, **adds the credits twice**.
   - The payload has no order id to dedupe on.
   - The per-email lock only stops *concurrent* duplicates, not sequential ones.
   - If WLP retries, add an `order_id` field and a unique key.
2. **`users.email` is not unique.** `primaryForEmail()` picks the account. Never replace it with `where('email')->first()`.
3. **The shared secret is static.** There is no HMAC over the body and no timestamp, so a leaked key works until rotated. See [SECURITY S-25](../SECURITY.md#s-25--wlp-webhook-is-guarded-by-a-static-shared-secret-with-no-replay-protection).
4. **The 409 is "busy", not "failed".** A second call for the same address within 10 s of the first gets 409 with nothing written. WLP must retry it.
5. **Validation is all-or-nothing.** A payload over the length limits (e.g. `zip` > 20) is rejected 422 and no credits are added, so WLP has to fix and resend.
6. **A purchase on an Unlimited account can be absorbed.** Under `CREDITS_BALANCE_SOURCE=legacy` (the default), once
   the Unlimited grant lapses, all-time consumption can swallow the new grant (this file's main trap 10, not this list). The grant is flagged, not
   refused; search the logs for "holds Unlimited" or the audit for `Note: Account holds Unlimited`.
7. **A 422 refusal means WLP has charged a buyer who got nothing.** WLP must not retry it. The buyer needs support
   (reactivate or restore the account, or refund), so search the logs for "WLP purchase refused". Treat a 422 with an
   `error_code` as an account refusal, and a 422 with `errors` as a payload fault.
8. **A bare `throttle:N,M` answers 500, not 429, to a JSON request.** It throws `ThrottleRequestsException`, which
   `App\Exceptions\Handler` doesn't pass through, so it falls into the generic 500. Only a **named** limiter with a
   `->response()` callback throws `HttpResponseException`, which the handler returns as-is. That is why both WLP routes
   use named limiters (WS-719). For the webhook a 429 is safe to retry after `Retry-After`: it is rejected before
   anything runs.
9. **The pre-payment check is advice; the webhook decides.** An account can be deleted or restricted between WLP's check
   and the payment, so the webhook keeps its own check and WLP must still refund a 422. Change the rule only in
   `WlpPurchaseEligibilityService`, never in one route; the test file proves the two routes agree.

### Tests (WS-719)

`tests/Feature/Wlp/WlpAddCreditsWebhookTest.php` has 30 tests (counting data-provider cases):
- API key 401 and 503.
- A new account gets exactly the credits bought, with `SOURCE_PURCHASE`, the coupon link, the WLP email (not `ResetPasswordNotification`) and both audit titles.
- Welcome and credits-added email content: balance, coupon and links.
- Admin-edited rows, and the fallback when a row is missing.
- Repeat purchases add up.
- An open code is not restricted to one user.
- A missing or inactive code is omitted from the email.
- The audit Expiry Date matches the grant.
- The expiry paragraph is shown or dropped.
- An unmapped country is kept as text.
- A minimal payload is accepted.
- Invalid payloads are rejected (data provider).
- A purchase on an Unlimited account is granted but flagged (warning and audit `Note`); a normal account gets no `Note`.
- While the per-email lock is held, the call gets 409 and nothing is written (`Sleep::fake(syncWithCarbon: true)` keeps the 10 s wait instant).
- An unexpected failure is logged without the buyer's email or name.
- Refusals: a deleted customer or organisation; inactive and suspended accounts; a Super Admin. Each returns 422 with its `error_code`, and the test checks that no credits, allowlist link or email were written.
- Still credited: an address held only by a deleted Super Admin (gets a new account), an active account that shares its address with a restricted one, and an Organisation.
- Over the rate limit: the 61st call in a minute gets 429 with `Retry-After`, and nothing is written.

`tests/Feature/Wlp/WlpPurchaseEligibilityTest.php` has 37 tests (counting data-provider cases), for the pre-payment check:
- Eligible: new address, active customer, active organisation, an address held only by a deleted Super Admin, and an
  active account sharing its address with a restricted one. `data` is exactly `{eligible: true}`.
- Not eligible: deleted customer or organisation, inactive, suspended, Super Admin, and a restricted Super Admin
  (`WLP_ACCOUNT_NOT_ELIGIBLE`). `data` is exactly `{eligible, error_code, message}`.
- Every case above is also sent to the webhook, which credits or refuses it with the same `error_code`.
- Writes nothing; a refusal is logged without the email; 401, 503 and 422 (invalid email).
- Rate limit: call 301 gets 429 with `Retry-After`, and the webhook's bucket is unaffected.

`tests/Feature/Settings/SystemEmailTemplateTest.php` also expects the two new dropdown keys.

The full suite on `release/1.2.0` had the same failures with and without the branch.
