# API — Shape and Conventions

The exhaustive table is generated: [INDEXES/API_ENDPOINT_INDEX.md](INDEXES/API_ENDPOINT_INDEX.md)
(**166 endpoints**) and [INDEXES/PUBLIC_ROUTE_AUDIT.md](INDEXES/PUBLIC_ROUTE_AUDIT.md)
(**18 of 171 endpoints are public**). This page is the shape.

## Base

All API routes are prefixed **`api/`** (applied by `withRouting(api: routes/api.php)`), plus two
non-`api/` routes in `routes/web.php`. The SPA is served at `/app`, so a full URL looks like
`https://host/api/tests/perform`.

## Endpoints by area

| Prefix | Count | Guard | Notes |
|---|---|---|---|
| `api/tests/*`, `api/test-session/*`, `api/test-result/*` | ~20 | `FlexibleAuthMiddleware` | the test player's surface |
| `api/tests`, `api/tests/{id}/…` (resources) | ~35 | `auth:sanctum` | test authoring: conditions, answers, sections, plates |
| `api/users`, `api/user/*`, `api/profile`, `api/password/*` | ~20 | mixed | see [AUTH_CONTEXT](CONTEXT/AUTH_CONTEXT.md) |
| `api/patients` (resource) | 7 | `FlexibleAuthMiddleware` | ⚠️ unscoped — [S-14](SECURITY.md#s-14--patientsid-showupdatedestroy-have-no-ownership-scoping). ☠️ Constrained `whereNumber('patient')` since 2026-09-29, so that `patients/export` is not swallowed by `show()` |
| `api/patients/export` | 1 | `auth:sanctum` · `throttle:patient-export` | `API-062`, CSV stream (PR #291, 2026-09-29). **Not** in the resource's `FlexibleAuthMiddleware` group, by design: no patient-session tier can reach it. 422 when over the row cap or the 1-year range; 500 when the audit write fails. [PATIENT_CONTEXT](CONTEXT/PATIENT_CONTEXT.md#patient-csv-export--on-develop-since-2026-09-29-pr-291--420) |
| `api/organizations`, `api/organization/*` | ~12 | mixed | `verify-signature` is public |
| `api/credits`, `api/user/credits`, `api/patient-tests/*/revoke-credit` | ~9 | `auth:sanctum` | |
| `api/payment/*` | 5 | `auth:sanctum` | the current payment surface |
| `api/stripe/*` | 5 | `auth:sanctum` | ⚠️ deprecated and broken — [BILLING_CONTEXT](CONTEXT/BILLING_CONTEXT.md). 📌 **Not public**: all five moved into the `auth:sanctum` group on 2026-09-07 ([S-17](SECURITY.md#s-17--five-stripe-payment-endpoints-were-public-on-develop)); this row said *public* until 2026-09-17, while [INDEXES/API_ENDPOINT_INDEX.md](INDEXES/API_ENDPOINT_INDEX.md) and the public-route audit already showed otherwise. ⭐ Since `ws-480` (PR #254, on `develop` 2026-09-18), `create-payment-intent` (`API-096`) and `confirm-payment` return **422** for an unlimited-credit account. ☠️ That refusal was at first *only* here, on the surface **no SPA code calls**, leaving the live `api/payment/*` purchase open; it now covers both surfaces ([BILLING_CONTEXT trap 9](CONTEXT/BILLING_CONTEXT.md#9--the-unlimited-purchase-refusal-is-on-the-deprecated-surface-ws-480)) |
| `api/discount-codes/*` | 10 | `auth:sanctum` | includes `GET code-available` (inline uniqueness check; **live rows only** since `ws-392` merged — deleting a code releases its name) |
| `api/test-invitations/*`, `api/test-invitation/*`, `api/test/*` | ~8 | mixed | `test-invitations/send` is now `auth:sanctum` — [S-13](SECURITY.md#s-13--public-test-invitationssend-spends-any-users-credits-500-emails-at-a-time) fixed 2026-08-26. `verify-code` / `check-validity` / `test/resume` stay public by design. ⭐ `send` returns **202** and no longer reports per-address delivery (`ws-404`, on `develop` since 2026-09-15). `POST test-invitations/{id}/cancel` (`API-110`) returns **409** when the row was already cancelled or expiry-refunded |
| `api/admin/lms/*` | 8 | `auth:sanctum` | no role check |
| `api/reports/*`, `api/super-admin/dashboard` | 4 | `auth:sanctum` | no role check |
| `api/dropdown/*`, `api/countries-with-states`, `api/restricted-ips`, `api/price-details` | ~12 | mixed | reference data |
| `api/access-check` | 1 | **public** (closure) | `ws-449` SPA boot gate, 2026-09-14. No logic: the global `RestrictIpMiddleware` answers `IP_RESTRICTED` before the closure runs, so reaching it *is* the "allowed" signal. ⚠️ **No SPA caller on `develop`** |
| `api/test-email-templates/*`, `api/user-email-template` | 6 | `auth:sanctum` | |
| `api/contact` | 2 | `auth:sanctum` (+ `throttle:10,1` on the `POST`) | the **only** throttled route. ⭐ WS-698 (unmerged) adds `GET api/contact/enterprise-status` → `{sent, available_at}`; an enterprise `POST` can return **429** / **409** — see [CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#get-test-credits-popup--the-enterprise-enquiry-ws-698-2026-12-02-pushed--unmerged) |

## Request conventions

- **JSON in, JSON out.** `Content-Type: application/json`, `Accept: application/json`.
- **Auth**: `Authorization: Bearer <token>`. Session-token routes also accept `X-Session-Token`.
- **Validation**: a FormRequest where one exists ([REQUESTS.md](REQUESTS.md)); otherwise inline.
- **Pagination**: `?limit=` (default 10) plus a sort pair and `?search=`. **The sort pair is spelled two
  ways.** `sortBy`/`sortOrder` for `users/type/{usertype}`, `organizations` and `audit-logs`;
  `sort_by`/`sort_order` for `discount-codes`, `credits` and both reports. The wrong spelling is ignored.
  Sort fields are allow-listed per endpoint, and an unknown key **silently falls back** to the default
  (`created_at`; `used_on` for redemptions). The one exception is `audit-logs`, whose FormRequest
  rejects it. ✅ **Both of the sort defects this section used to warn about are fixed on `develop`**
  since `ws-502` (PR #253, 2026-09-17): `reports/user-tests?patient_id=` now honours the sort pair, and
  every paged list carries a trailing `id` tiebreak, so rows no longer repeat or go missing across pages
  on MySQL. Per-endpoint table in [FRONTEND.md](FRONTEND.md#server-sorted-grids-ws-502).
- **Search** goes through the `Searchable` trait ([HELPERS.md](HELPERS.md)).

## Response conventions — and the eight shapes

The intended envelope:

```json
{ "success": true, "status_code": 200, "message": "…", "data": { } }
{ "success": false, "status_code": 422, "message": "…", "errors": { } }
```

But **eight different shapes** are actually emitted, from `ApiResponse`, the exception handler, three
middleware and several hand-built controller responses. The full table is in
[ERROR_HANDLING.md](ERROR_HANDLING.md#response-shapes). A client cannot key on a single field; the SPA
checks several.

**New endpoints must use `ApiResponse`.**

## Status codes you will actually see

| Code | When |
|---|---|
| 200 / 201 | success |
| 401 | no/invalid token, expired session, restricted IP with a token |
| 402 | insufficient credits |
| 403 | restricted IP without a token — **and almost nothing else** |
| 409 | LMS session status mismatch |
| 410 | expired resume token |
| 422 | validation failure |
| **500** | everything else, **including what should be 403, 404, 405 and 429** |

That last row is the one to internalise ([ERROR_HANDLING.md](ERROR_HANDLING.md)).

## Versioning

**There is none.** No `api/v1`, no `Accept` versioning, no deprecation headers. The `api/stripe/*` group
is the de-facto "old version" and is still live and routed (behind `auth:sanctum` since
2026-09-07). Any breaking change to a response shape is a coordinated deploy with `TCV-Frontend`
([FULLSTACK_MAP.md](FULLSTACK_MAP.md)).

## Documentation

No OpenAPI spec, no Swagger, no Postman collection in the repo. The generated
[API_ENDPOINT_INDEX](INDEXES/API_ENDPOINT_INDEX.md) is the closest thing to an API reference — and
unlike a hand-written spec, it cannot drift, because it is re-derived from the route file.
