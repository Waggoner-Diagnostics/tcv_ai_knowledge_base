# Routes

`routes/api.php` is **21 KB, 351 lines**, registering **163 `api/*` endpoints** (non-QA environment; 2026-09-17 sync) — small enough to read,
which is exactly why people read it and draw the wrong conclusion. Authorisation here is expressed
by a route's **physical position** inside one of two group blocks. Use [INDEXES/API_ENDPOINT_INDEX.md](INDEXES/API_ENDPOINT_INDEX.md) to answer
"is this guarded?", not the route's own line.

## The three zones

```php
// ── Zone 1: top of file, NO middleware ───────────────── 18 endpoints, 17 fully public
Route::post('/login', …);  Route::post('/register', …);  Route::post('/password/forgot', …);  …

// ── Zone 2: session-token routes ─────────────────────── 21 endpoints
Route::middleware('FlexibleAuthMiddleware')->group(function () { … });

// ── Zone 3: Sanctum-only routes ──────────────────────── 124 endpoints
Route::middleware('auth:sanctum')->group(function () { … });
```

Plus `routes/web.php`: `GET /` (a view) and `GET /payment/callback` → `StripePaymentController@paymentCallback`.

**Every route additionally passes `RestrictIpMiddleware`**, appended globally in `bootstrap/app.php`
(`api/logout` is the one exemption). It is not shown per-route in the index.

### Middleware aliases (`bootstrap/app.php`)
| Alias | Class |
|---|---|
| `FlexibleAuthMiddleware` | `App\Http\Middleware\FlexibleAuthMiddleware` |
| `lms.status` | `App\Http\Middleware\LmsSessionStatusMiddleware` |

`auth:sanctum`, `signed` and `throttle` are Laravel's own. `EnsureTokenIsValid` is **not aliased and
never used** ([ARCHITECTURE_REALITY.md](ARCHITECTURE_REALITY.md)).

---

## Zone 1 — what is public

18 `api/*` endpoints sit here, plus the web routes. **17 of them are reachable with no credential at
all** — the odd one out is `GET api/verify-email/{id}/{hash}`, which carries `signed`, so Laravel's
signature check guards it even though no auth group does. That is why
[INDEXES/PUBLIC_ROUTE_AUDIT.md](INDEXES/PUBLIC_ROUTE_AUDIT.md) reports **17 of 163**, not 18. The full
list is there. Group them by *why*:

| Why it's public | Endpoints |
|---|---|
| Precedes a token, legitimately | `login`, `register`, `password/forgot`, `password/reset`, `password/verify-setup-token`, `verify-email-token`, `resend-verification-by-token`, `resend_email_verification_link`, `validate-token`, `countries-with-states` |
| Authenticates by its own emailed/embedded token | `test-invitation/verify-code`, `test-invitation/check-validity`, `test/resume`, `organization/verify-signature` |
| Server-to-server, shared secret (**WS-719**, hotfix on `release/1.2.0`, unmerged; not in the counts above) | `webhook/wlp/add-credits-by-email` (`throttle:wlp-webhook`) and `webhook/wlp/check-purchase-eligibility` (`throttle:wlp-eligibility`), both gated by `VerifyWlpApiKey` (`X-WLP-Api-Key`, 503 when unset). Never move them into `auth:sanctum`: WLP has no user session ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#wlp-credit-purchases-webhook-ws-719-hotfix-on-release120-branch-ws-719-a052b844-not-merged)) |
| Unauthenticated site form, by intent | `distributor-enquiry` (`throttle:10,1`, forwards to HubSpot — [SECURITY.md](SECURITY.md#s-17--five-stripe-payment-endpoints-were-public-on-develop)) |
| SPA boot gate (`ws-449`, 2026-09-14) | `access-check` — a closure returning `{success: true}`. The global `RestrictIpMiddleware` answers a blocked client with `IP_RESTRICTED` before it runs, so reaching it *is* the answer. ⚠️ No SPA caller on `develop` yet, and its verdict is only as good as `$request->ip()` — see [S-16](SECURITY.md#s-16--every-client-shares-one-ip-rate-limits-and-ip-restriction-are-both-inert) |
| Leftover | `reset-password/{token}` (a closure echoing the token back) |

The five `stripe/*` routes that used to sit here moved inside `auth:sanctum` on 2026-09-07
([S-17](SECURITY.md#s-17--five-stripe-payment-endpoints-were-public-on-develop), fixed).

**Re-read the public audit after every route change.** A route added at the top of the file, or after the
closing `});` of a group, is public with no warning.

---

## Zone 2 — `FlexibleAuthMiddleware`

Accepts **four** token kinds ([AUTH_CONTEXT](CONTEXT/AUTH_CONTEXT.md)). Anything in this group is
reachable by a Sanctum user *and* by an invitation session *and* by an LMS session *and* by a legacy org
session. That breadth is the point — and the reason `patients` being in this group is a problem
([S-14](SECURITY.md#s-14--patientsid-showupdatedestroy-have-no-ownership-scoping)).

Several routes here add `->middleware('lms.status:…')`. Read that as *"if this is an LMS session it must
be in state X"* — it does nothing for the other three tiers ([MIDDLEWARE.md](MIDDLEWARE.md)).

---

## Ordering traps

Laravel matches the **first** registered route. Two places get this wrong:

### 1. `credits/{coupon-code}` is unreachable
```php
Route::resource('credits', CreditsController::class);                     // line 179 → GET credits/{credit}
Route::get('credits/{coupon-code}', [CreditsController::class, 'checkDiscountCodeValidity']);  // line 180
```
**Three independent bugs are stacked here, all live on `develop`.** First, `GET api/credits/anything`
always hits `CreditsController@show`, because the literal route is registered *second* at the same
shape. Second, `{coupon-code}` is not a valid route parameter name — Laravel's compiler only treats
`{\w+}` as a placeholder, and the hyphen breaks that, so the segment compiles as a **literal**: the
route could only ever match the exact path `GET credits/coupon-code`, never a real coupon. Third,
`checkDiscountCodeValidity()` calls `$request->validate(['coupon_code' => …])`, but `Request::validate()`
reads query + body only and never route parameters, so the handler would 422 before running even if it
were reachable. `checkDiscountCodeValidity()` is therefore dead code three times over. Fixing it means
moving the literal route **above** the resource (the way the `discount-codes` block correctly does),
renaming the parameter to `{coupon_code}`, and validating the route parameter rather than the request
([CONTEXT/DISCOUNT_CONTEXT.md](CONTEXT/DISCOUNT_CONTEXT.md)).

### 2. `restricted-ips` is registered twice
```php
Route::prefix('restricted-ips')->group(function () {
    Route::apiResource('/', RestrictedIpController::class)->except(['show']);   // line 183 — malformed
});
…
Route::apiResource('restricted-ips', RestrictedIpController::class)->except(['show']);  // line 210
```
The first form passes `'/'` as the resource name, which produces a degenerate parameter name. Both map
to the same controller, so behaviour is unaffected — but the duplicate makes `route:list` confusing and
the two registrations can drift. Delete the `prefix` block; keep line 210.

### 3. Ordering that is correct — do not "tidy" it
```php
Route::put('users/change-password', …);                       // before the resource — deliberate
Route::resource('users', UserController::class)->except(['show']);
Route::get('users/{id}', [UserController::class, 'edit'])->name('users.show');   // show is excluded above
Route::get('discount-codes/stats', …);  Route::get('discount-codes/form-options', …);
Route::post('discount-codes/validate', …);  Route::patch('discount-codes/{discount_code}/toggle', …);
Route::apiResource('discount-codes', DiscountCodeController::class);   // literals first — correct
```

### 4. A literal segment registered in a *later* group — `whereNumber()` instead of ordering
```php
// FlexibleAuthMiddleware group (registered first)
Route::apiResource('patients', PatientController::class)->whereNumber('patient');
// auth:sanctum group (registered later)
Route::get('/patients/export', [PatientController::class, 'export'])->middleware('throttle:patient-export');
```
On `develop` since 2026-09-29 (PR #291). The export cannot be moved above the resource, because it
deliberately lives in a different middleware group ([PATIENT_CONTEXT](CONTEXT/PATIENT_CONTEXT.md#patient-csv-export--on-develop-since-2026-09-29-pr-291--420)).
So the resource's `{patient}` is constrained to digits instead. Without that constraint, `export` is a
valid `{patient}` and the request lands in `show('export')` → 404. `AuditLogController@show` uses the
same fix. ☠️ Keep the constraint whenever you add another literal `patients/<word>` route.

### ⚠️ All three traps above are still live on `develop`

`tcv-backend-codefix` (merged into `develop` 2026-09-07) fixed them, and it is the shape to follow — but
none of it ships yet. Verified on `develop` at `486a5cef`: `routes/api.php` still has **8**
`Route::resource(...)` calls, `credits/{coupon-code}` still sits after the resource at line 180,
`restricted-ips` is still registered twice (lines 183 and 210), and `EnsureTokenIsValid` still exists.
On that branch every `Route::resource(...)` in this file (`patients`, `users`, `tests`, `conditions`,
`answers`, `sections`, `section/plates`, `credits`) becomes `Route::apiResource(...)`: this is a **pure
JSON API**, and `resource()` additionally registers `GET .../create` and `GET .../{id}/edit`, neither
backed by a real form page, so both 500 if hit. `UserController` is the one exception — its `edit` is
kept and re-exposed as `GET users/{id}`, per the block above that must not be "tidied". Dropping those
unreachable form routes is what moves the endpoint total; do not read a count change there as new
surface. Until the branch merges, treat this section as *the fix*, not *the state*
([README.md](README.md), [GUIDES/HOW_TO_REGENERATE.md](GUIDES/HOW_TO_REGENERATE.md)).

---

## Conventions for a new route

1. **Pick the zone first.** Default to Zone 3 (`auth:sanctum`). Only use Zone 2 if an unauthenticated
   patient must reach it with a session token. Only use Zone 1 if it genuinely precedes any credential.
2. **Literal segments before parameterised ones** within the same prefix.
3. **Name the route** if the SPA or a notification links to it (`->name('…')`).
4. **Throttle anything that sends mail or costs money.** Today only `POST api/contact` has
   `throttle:10,1` — `test-invitations/send` (≤500 emails, now `auth:sanctum` but still unthrottled),
   `password/forgot` and the resend endpoints have none.
5. **Re-run the generator** and check the diff of `PUBLIC_ROUTE_AUDIT.md`
   ([GUIDES/HOW_TO_REGENERATE.md](GUIDES/HOW_TO_REGENERATE.md)).

## How the index is built

TCV-Backend does not vendor its dependencies, so `php artisan route:list` cannot boot from a clean
clone. `tools/extract.php` walks `routes/api.php` and `routes/web.php` with the AST instead, tracking
the group stack (prefix + middleware) and expanding `Route::resource` / `apiResource` including
`->only()` / `->except()`. The method actually used is recorded in `facts.json` → `routes_source` and
printed at the top of the index. If you run `composer install` inside TCV-Backend, the extractor
switches to `artisan route:list --json` automatically — prefer that when available.
