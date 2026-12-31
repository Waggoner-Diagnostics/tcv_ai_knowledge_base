# Context: Authentication, Tokens & Sessions

> Load this **instead of** reading the auth subsystem. ~2.1k tokens.

## Files
| File | Role |
|---|---|
| `app/Http/Controllers/AuthController.php` (776 lines) | ⭐ Login, register, verify, password set/reset, impersonation |
| `app/Http/Middleware/FlexibleAuthMiddleware.php` | ⭐ **The four-tier session gate** |
| `app/Http/Controllers/PasswordController.php` | Self-service password change |
| `app/Http/Requests/UserRequest.php` | Registration/user validation — see [SECURITY S-01](../SECURITY.md#s-01--public-registration-accepts-usertype--1) |
| `app/Models/User.php` | `usertype` constants, `canImpersonate*()`, verification helpers |
| `app/Notifications/ResetPasswordNotification.php` · `VerifyEmailNotification.php` | Mail |
| `app/Support/EmailContent.php` · `EmailSignature.php` | ⭐ Shared mail-body cleanup + the one sign-off (`ws-373`) |
| `app/Http/Controllers/Auth/*` | **Laravel/ui scaffolding — unused by the API.** Ignore. |

## Tables
`users` · `personal_access_tokens` (Sanctum) · `password_reset_tokens` (shared by **both** brokers) ·
`test_sessions` · `lms_sessions` · `organization_patient_sessions` · `test_resume_tokens`

## Roles
```
usertype: 1 = SUPER_ADMIN   2 = CUSTOMER   4 = ORGANIZATION      ← there is NO 3
account_status: 'active' | 'inactive' | 'suspended'              ← a STRING, not an int
```
Identical values in `TCV-Frontend` (`src/constants/dataObjects.js` → `USER_ROLES`). The website has no
role concept.

---

## The four token tiers

`FlexibleAuthMiddleware` tries them **in order** and stops at the first hit. This is the single most
important mechanism in the codebase.

| # | Tier | Presented as | Looked up | Merged into the request |
|---|---|---|---|---|
| 1 | **Sanctum** | `Authorization: Bearer …` | `Auth::guard('sanctum')->check()` | **nothing** (normal `$request->user()`) |
| 2 | **TestSession** | Bearer **or** `X-Session-Token` | `test_sessions.session_token` = **SHA-256** | `test_session_id`, `test_invitation_id`, `session_token` |
| 3 | **LmsSession** | same | `lms_sessions.session_token` = **SHA-256** | `lms_session_id`, `org_session_id`, `org_id`, `patient_id`, `unique_test_id`, plus `lmsSession` on `$request->attributes` |
| 4 | **OrganizationPatientSession** | same | `organization_patient_sessions.token` = **SHA-256** | `org_session_id`, `org_id`, `patient_id`, `test_id`, `org_session_token` |

### 🔑 `auth_context` — the only trustworthy answer to "who is calling" (2026-09-02)

Read the **`auth_context` request attribute**, never request input, in any authorization check:

```php
$context = FlexibleAuthMiddleware::context($request);   // null ⇒ treat as unauthorized
// ['tier', 'user_id', 'org_id', 'patient_id', 'test_invitation_id', 'test_session_id']
```

All four tiers publish it. It lives on `$request->attributes`, which — unlike `$request->merge()` —
nothing a client sends can reach or overwrite.

**Why this exists.** Look at the *Merged* column: `org_session_id`, `org_id` and `patient_id` are
merged by tiers **3 and 4 only**. On tiers 1 and 2 they stayed raw client input, but the ownership
checks read them anyway, so:

- `org_session_id` (any value) short-circuited `callerOwnsPatient()` to `true` against any patient;
- `?org_id=<org with the download privilege>` defeated the certificate-download gate;
- a body `patient_id` let any session mail itself a resume link for someone else's test.

Merged keys are safe to *read* on the tier that merged them. They are not safe to *authorize* on,
because you cannot tell from the value which tier you are on. That is what `auth_context` is for.

**Tier 2 now carries a patient.** `test_sessions.patient_id` was added 2026-09-02. Org-added-patient
sessions have `test_invitation_id = null` and previously carried no identity at all — so every
ownership check fell through to "deny" and the whole organization patient flow 404'd, which is why
the forgeable `org_session_id` short-circuit was sitting in front of them. Set it wherever a session
is created for a patient (`PatientController::storeOrganizationPatient`, and the resume path, which
must carry the binding across).

Tier 4 is explicitly marked *"fallback for pre-migration sessions — remove after Phase 3 cutover."*
Expired sessions in any tier return `401 {error_type: 'session_expired'}`; no match returns
`401 'Authentication required.'`

### Facts
- **All four tiers store their *session* token SHA-256 hashed** — ✅ **on `develop`** since
  `tcv-backend-codefix` merged (2026-09-07; the "not yet merged" wording here was stale and was
  corrected at the 2026-09-21 sync, verified by `FlexibleAuthMiddleware` hashing before every lookup and
  by the hashed writes in `TestInvitationController`, `TestResumeController` and `PatientController`).
  Related: the **verification code** is no longer written to the logs either — it is the credential
  that mints a tier-2 session, and the logs are now JSON-formatted and shippable.
- ☠️ **"A DB read no longer yields usable tokens" is not true yet — the hashing is partial.** It
  covers `test_sessions.session_token` and `organization_patient_sessions.token`. The credentials that
  *mint* those sessions are still plaintext:
  `test_resume_tokens.token` (a **7-day** credential — written raw by `TestLinkRenewalService::mailPairLink()` and
  looked up raw in `TestResumeController::resume()`), `test_invitations.token`, and `test_invitations.verification_code`.
  A database read still hands over everything needed to mint a session, so the threat model the
  hashing was adopted for is only half closed. Finishing it is the obvious follow-up; do not cite the
  hashing as if it already covers the whole chain.
- **Tier 3 sets `unique_test_id` on the request — and it is the only tier that does.** Controllers
  nonetheless read `unique_test_id` from the URL, which is [S-02](../SECURITY.md#s-02--test-session-endpoints-never-check-that-the-caller-owns-the-test).
- Session TTLs: TestSession **2 h**, LmsSession **per provider config** (120 or 180 min),
  resume token **7 days**, invitation **7 days** (`TestInvitation::INVITATION_VALIDITY_DAYS`).

---

## Sanctum specifics

- **Tokens expire after 900 minutes (15 hours)** — `config/sanctum.php` → `'expiration' => 900`.
  Sanctum reads `expiration` in **minutes**; the inline comment there saying "15 minutes" is wrong
  (corrected here 2026-11-03). This is the answer to most "it logged me out" reports.
- Token names carry meaning:
  | Name | Created in | Abilities |
  |---|---|---|
  | `superadmin-token` | `login()` when `isSuperAdmin()` | an **explicit 9-item list** (`view-tests`, `create-test`, … `delete-organization`) |
  | `api-token` | `login()` for everyone else | default `['*']` |
  | `impersonation-token` | `impersonateUser()` | `['impersonated-by:{id}']` only |
- ☠️ **The super-admin token's ability list omits `*`.** Any policy that calls `tokenCan('…')` for an
  ability outside those nine **fails for super admins and passes for customers** (whose `['*']` token
  satisfies `tokenCan` unconditionally). The `usertype` half of each policy is what actually holds the
  line. See [AUTHORIZATION.md](../AUTHORIZATION.md).
- ☠️ **`impersonation-token` has neither `*` nor the nine abilities**, so an impersonating super admin
  fails every policy check. Impersonation cannot reach `/tests` or `/organizations` admin endpoints.
- ⚠️ **The SPA no longer mints `impersonation-token`s** (WS-538, frontend PR #535, 2026-12-10): Login as
  User is gone and `?impersonateToken=` is ignored. `impersonateUser()` and its route are unchanged and
  still callable directly. See [FRONTEND.md](../FRONTEND.md#login-as-user-removed-ws-538-merged-2026-12-10-frontend-pr-535).

---

## Login flow

```
POST api/login
  ├─ Authorization header present and token unexpired?
  │     → 200 "Already logged in"   ← skips account_status, trashed, email_verified   [S-07]
  │       (branch fix/test-email-and-account-restriction: a restricted account's token never
  │        gets here — RestrictAccountMiddleware answers it first with ACCOUNT_RESTRICTED)
  ├─ validate(email, password)
  ├─ User::withTrashed()->where(email)          → 401 api.unauthorized  if missing
  ├─ account_status !== 'active' || trashed()   → 401 api.resticted     (sic — typo'd lang key)
  ├─ Hash::check(password)                      → 401 api.unauthorized  if wrong
  ├─ createStripeCustomer($user)                ← side effect on EVERY successful login, failures swallowed
  ├─ email_verified !== 'yes'                   → 401, sends nothing   (ws-417)
  └─ createToken(...) → { access_token, token_type, user }
```

☠️ **`users.email` is no longer unique in the database** (`ws-459`, PR #255, on `develop` 2026-09-18).
`2026_09_07_000001_drop_unique_index_on_users_email` replaced `users_email_unique` with a **plain**
index, because the legacy `tcv_user` table allows one address on many rows and the unique constraint
was forcing the migration to drop or merge real accounts. `2026_09_15_000001` then made the column
**nullable**. The same migration adds `users.username`, which the migration command had been writing
since its first run although no migration ever created it — it existed only where someone added it by
hand.

Three consequences, and the third is the one that bites:

1. **`where('email')->first()` can now resolve the wrong account.** Order is not defined. Anything that
   identifies a user by address alone is a coin flip between duplicates.
2. **Nothing enforces uniqueness at the application layer either** — there is no `unique:users,email`
   rule in the FormRequests. The constraint is simply gone, not relocated.
3. ☠️ **Password reset had to stop using `Password::reset()` for exactly this reason.**
   `setOrResetPassword()` resolves the account itself and then drives the broker by hand
   (`$broker->tokenExists($user, $token)` → `forceFill` → `deleteToken`), because Laravel's
   `Password::reset()` runs its *own* unordered `where('email')->first()` and could reset a **different
   account** from the one the token was issued to. If you add a path that resets or verifies by address,
   resolve the user first and pass the model — never hand an address to a broker.

☠️ **`login()` no longer mails anything** (`ws-417`, 2026-09-03). It used to mint-or-reuse a token and
send the verification mail on every unverified login attempt; the mail now goes out at **registration**
(below). The 401 body is byte-identical to before — same message string, same `has_existing_token` —
so the SPA's `includes('verify your email')` branch in `loginSlice.js` is untouched. Recovery for an
unverified user is the login screen's **Resend Verification Link** button
(`POST api/resend_email_verification_link`), not a retry of the login itself.

Note the response envelope: `login()` returns a **hand-built** shape, not `ApiResponse`. So do
`isTokenValid()` (`{valid, …}`) and `verifyEmailByToken()` (`{status, message}`). Clients cannot assume
one envelope — see [CODING_GUIDELINES.md](../CODING_GUIDELINES.md).

---

## Account restriction ends the session (2026-11-03, branch `fix/test-email-and-account-restriction`, unmerged)

"Restricted" in the UI is `users.account_status = 'inactive'` (`'suspended'` behaves the same).
Before this branch a restriction only blocked the *next* `login()`; an existing token kept working.

| Event | Tokens of the account | Impersonation tokens it minted (`impersonated-by:{id}`) |
|---|---|---|
| Restricted (`active` → anything else) | **kept**, on purpose | deleted |
| Re-activated (→ `active`) | deleted (fresh login required) | — |

Wired in `User::booted()` (`static::updated`, on `wasChanged('account_status')`), so every path that
changes the status is covered — `UserController::update()`, `OrganizationController::update()`, or code.

**Why tokens are kept:** `RestrictAccountMiddleware` (global, [MIDDLEWARE.md](../MIDDLEWARE.md)) answers
each one with 401 `error_code: ACCOUNT_RESTRICTED` and `api.resticted`'s message; the SPA shows that and
logs out. A deleted token would surface as a bare "Unauthenticated." → "Your session has expired", and
the user would not know they were restricted. The login screen's own message for a restricted account
(`api.resticted`, from `login()`) is unchanged.

- A restricted user can still `POST api/logout`. `api/login` is **not** exempt (see the S-07 note above).
- A Super Admin's "Login as" session on a restricted account keeps working; it stops as soon as that
  **admin** is restricted.

### Deleting an account (2026-11-04, branch `fix/account-deleted-popup`, unmerged)

| Event | Tokens of the account | Answered with |
|---|---|---|
| Deleted — soft (`UserController::destroy`) or forced (`OrganizationController::destroy`, Integrated Partner) | **kept**, on purpose (a force-deleted owner's rows are orphaned) | 401 `error_code: ACCOUNT_DELETED`, message `api.account_deleted` |
| Restored (`User::restored`) | deleted — own tokens and any `impersonated-by:{id}` ones; fresh login required | — |

Before this, a deleted user's next request was a bare 401 "Unauthenticated." (no `error_code`) and the SPA
jumped to `/login` with no popup; `?sessionExpired=true` was never read by anything. The Sanctum guard cannot
tell a deleted owner from an unknown token, so `RestrictAccountMiddleware` looks the token up itself — see
[MIDDLEWARE.md](../MIDDLEWARE.md). It also lets a deleted or restricted clinic **finish its own in-clinic
test** (six routes, own unfinished test only), with `test_may_finish` in the 401 body; product choices open as
[R-13](../OPEN_RISKS_PROTECTED_ROUTES.md). Nothing about login changes: `login()` still gates on
`trashed()` / `account_status` itself, and a deleted user's *token* is now caught before `login()` runs.

### Admin edits no longer change email verification (same branch)

`UserController::update()` and `OrganizationController::update()` drop `email_verified` from the
validated input, and the SPA's user/organization forms no longer send it. Before, both forms re-sent it
with a `"no"` default, so restricting and re-activating a verified user could leave them facing "Please
verify your email" at login. Verification now changes only through `verifyEmailByToken()` and the
`setup` password flow. ⚠️ Accounts already flipped need a one-off repair after review:
`SELECT id, email FROM users WHERE email_verified = 'no' AND email_verified_at IS NOT NULL`.

`tests/Feature/Auth/AccountRestrictionTest.php` pins the restriction parts of the above;
`tests/Feature/Auth/DeletedAccountSessionTest.php` (14) pins deletion, restore and the finish-test exception.

### Super Admin: reuse a deleted email, restore, protected accounts (2026-12-08, hotfix on `release/1.2.0`: backend #408 / frontend #531, QA'd on UAT)

Before this, deleting a Super Admin left the soft-deleted row holding the email, so re-adding it failed the
`unique:users,email` rule, and nothing could restore the row. **Scope is Super Admin only** — customers and
organisations behave exactly as before. `users.email` has **no DB unique index** (migration `2026_09_07_000001`),
so uniqueness lives entirely in `UserRequest`.

| Piece | Behaviour |
|---|---|
| Email rule (`UserRequest`) | `Rule::unique('users','email')->where(fn ($q) => $q->whereNull('deleted_at')->orWhere('usertype', '!=', User::SUPER_ADMIN))->ignore($id)`, applied only when the email changes. Only a **deleted Super Admin** frees its address; a deleted customer / organisation still blocks it (422). |
| `POST /api/users` | A Super Admin create whose email belongs to a deleted Super Admin returns **409** `error_code: DELETED_ACCOUNT_EXISTS` with a top-level `deleted_account` object (not under `errors`). Resend with `create_new_account: true` (validated nullable boolean) to create a fresh row anyway. |
| `POST /api/users/{id}/restore` | Transaction + `lockForUpdate` on the exact email, re-reads under the lock, then a case-insensitive "is the email live elsewhere" check. 404 `deleted_account_not_found`, 409 `RESTORE_EMAIL_IN_USE`. Restored account comes back **`inactive`** (Restricted) until a Super Admin sets it Active; audited `account.super_admin_restored` (critical). `User::restored` still wipes its tokens. |
| `GET /api/users/type/1?status=deleted` | New Deleted tab; `counts.deleted`; every row carries `is_protected`. |
| Protected accounts | `config/protected_accounts.php` (env `PROTECTED_ACCOUNT_EMAILS`, comma list; default `tj@waggonerdiagnostics.com`, `pooja@dynamisch.co`). `User::isProtectedFromDeletion()` = `isSuperAdmin()` **and** email match. `destroy()` → 403 `ACCOUNT_PROTECTED` (`api.account_protected`); `update()` → 403 `api.account_protected_edit` if email, usertype or account_status would change (a profile edit still passes). |

**Frontend:** `pages/Admin/Admin.js` Deleted tab + `handleRestore` (`apis/restoreUser.js`); `components/NewUserModal.js`
catches `DELETED_ACCOUNT_EXISTS` and opens `DeletedAccountPrompt` (Create new account / Restore account / Cancel);
`StatusBadge` renders `deleted`; `services/errorHandler.js` shows the server message for a 403 `ACCOUNT_PROTECTED`
(any other 403 keeps the generic text). Delete icon is hidden when `is_protected`.

Tests: `tests/Feature/Users/SuperAdminRestoreTest.php`, `ProtectedAccountTest.php`; frontend
`NewUserModal.deletedAccount.test.js`, `DeletedAccountPrompt.test.js`, `userManagementColumns.test.js`,
`errorHandler.protected.test.js`. No migration, no seeder (`AuditLogSeeder` is demo data only).

**Traps**
- ☠️ **Protection is keyed on email, not a column.** A legacy duplicate row sharing a protected address is *not*
  protected unless it is a Super Admin (that is why `isSuperAdmin()` is in the check). An `is_protected` column
  is the proper follow-up.
- **Re-adding a deleted address makes two rows with one email** (the deleted one stays). `User::candidatesForEmail`
  / `primaryForEmail` rank live before deleted, so login and the set-password link resolve to the live row.
- **"Create new account" replaces the earlier setup link.** `password_reset_tokens` (broker `setup`, 48 h) holds
  one token per email and `createToken` deletes the old one, so the *first* email's link shows "Link Expired" once
  a second account is created for that address — only the newest email works. QA raised this on UAT; the cause is
  inferred from code and a throwaway repro, not confirmed on UAT. The SPA does not say "a newer link was sent".
- **Restore discards the New Admin form** the user had typed (the modal closes on success).
- **Branch state:** the same change was also merged to `develop` (#406 / #529) and is being reverted there
  (#411 / #534), so `develop` — and anything regenerated from it — will not show it until it is merged back.

---

## Password set vs. reset — one endpoint, two brokers

`POST api/password/reset` → `setOrResetPassword()` branches on a required `type` of `setup` | `reset`.

| | `type=setup` | `type=reset` |
|---|---|---|
| Broker | `Password::broker('setup')` — 48 h (`AUTH_PASSWORD_SETUP_TOKEN_EXPIRE`, default 2880 min) | default broker — 60 min |
| Precondition | `$user->password` **must be null** | password must exist and differ |
| Side effects | sets `email_verified_at`, `email_verified='yes'`, clears `password_setup_token`, fires `UserPasswordSet` | fires `PasswordReset` |

☠️ **Both brokers share one table** (`password_reset_tokens`, keyed by email). Issuing a reset token
therefore **overwrites** a pending setup token and vice versa — only one can be live per address at a
time. 📌 **Updated 2026-10-28 (uncommitted):** `register()` (`AuthController` ~275) now creates the setup
token with `Password::broker('setup')`; it used to use the default broker and only worked because the
validating (`setup`) broker's 48 h applied. See [the 2026-10-28 section](#2026-10-28-qa-fixes-uncommitted).

`UserPasswordSet` → `SendAfterPasswordReset` → mails `OrganizationTestUrlNotification` **if the user
owns an Organization**. That is how an org gets its test URL. Wired by auto-discovery, *not* by
`EventServiceProvider` ([ARCHITECTURE_REALITY.md](../ARCHITECTURE_REALITY.md)).

---

## Self-service change is a third path

`PUT api/password/change` → `PasswordController::update()`, validated by `ChangePasswordRequest`. No
token and **no broker**: it re-checks `current_password` with `Hash::check`, then revokes every *other*
Sanctum token and keeps the caller's. A wrong current password returns 422 via `ApiResponse::error`
(`api.current_password_incorrect`) — so that response carries **no `errors` key**, unlike a real
validation failure.

☠️ **The strength rules differ between the two paths.** `ChangePasswordRequest` adds
`->uncompromised()` — a live k-anonymity lookup against Have I Been Pwned — while the same call sits
**commented out** in `AuthController::setOrResetPassword()`. A breached password rejected on the profile
page is therefore still accepted through the emailed reset link. See
[SECURITY.md](../SECURITY.md#what-is-done-well).

---

## `verify-password` is a fourth path, and it decides nothing

`POST api/verify-password` (`API-170`, `auth:sanctum`, no throttle — the only rate limit in
`routes/api.php` is on `/contact`) → `AuthController::verifyPassword()`: validate, `Hash::check`,
return 200, or 422 `api.incorrect_password`. It writes **nothing** — no session flag, no token
ability, no log line. Its only caller is the SPA's Patients-menu prompt, which treats the 200 as
permission to `navigate()`
([FRONTEND.md](../FRONTEND.md#the-patients-menu-password-prompt-is-client-side-only), narrowed by
ws-399). Anything that must *enforce* a re-auth has to add its own state — there is none to read here.

---

## Where the verification mail is triggered, and when its 24 h starts

`ws-417` (2026-09-03) moved the send from `login()` to `register()`. Three callers reach
`AuthController::sendVerificationEmailForUser()`:

| Caller | Token behaviour |
|---|---|
| `register()` | No token yet → mints one, **24 h clock starts here**. Wrapped in its own `try`/`catch` so a mail failure logs but does not fail an account that was already created |
| `resendEmailVerificationLink()` (email, from the login screen) | Reuses a token that is still in date; **mints a fresh one if it has expired** |
| `resendVerificationByToken()` (token, from the *Link Expired* popup) | Nulls the stored token first, so it always mints a fresh one |

☠️ **The reuse check is expiry-aware, and has to be.** `sendVerificationEmailForUser()` originally
reused any stored token by mere existence. That was survivable while `login()` did the sending — an
unverified user arriving days later had no token, so login minted a fresh one. Once the mail moved to
registration the clock starts at signup, so the commonest path (register, don't click, come back
tomorrow) hit a **stored-but-expired** token and the resend mailed a dead link.
`verifyEmailByToken()` enforces the expiry that the sender did not, so producer and consumer
disagreed. The guard is now:

```php
$tokenIsUsable = $user->email_verification_token
    && (is_null($user->email_verification_expires_at)
        || $user->email_verification_expires_at->isFuture());
```

The `is_null` arm is load-bearing: a token with no expiry never goes stale, which is what
`verifyEmailByToken()` also accepts.

☠️ **`login()` must never write to the token or its expiry.** The deadline a user is given is the one
they were mailed; restarting it on a login attempt would silently extend a link they cannot see.
`tests/Feature/RegistrationVerificationEmailTest.php` pins this.

**Every send now restarts the 24 h** (2026-11-03, branch `fix/test-email-and-account-restriction`,
unmerged). The `email_verification` body states "This link expires in 24 hours." directly below the link
(migration `2026_11_03_000001_state_link_expiry_in_verification_email`, plus the seeder), so a resend
that *reuses* a still-valid token now also resets `email_verification_expires_at` to `now()+24h`; the
token itself is kept, so earlier emails keep working. A send is still never triggered by `login()`.
☠️ Combined with the two resend endpoints having **no rate limit**, a link can be kept alive
indefinitely by resending — tracked as improvement I-4 in the plan, not fixed here.

## A missing template is no longer mistaken for an SMTP blip

`sendVerificationEmailForUser()` swallows transport failures (the account exists, the link can be
resent) and rethrows everything else. It classifies on the **exception type**,
`Symfony\…\TransportExceptionInterface` — never on the message text:

```php
// what it used to do
if (strpos($errorMessage, 'SMTP') !== false || strpos($errorMessage, 'mail') !== false) { return; }
```

☠️ `strpos('Email verification template not found in database', 'mail')` returns **`1`** — the word
"E**mail**". A missing or `status != 'enable'` row was therefore absorbed as a transport hiccup, so
`register()` returned `201` with "check your email" having sent nothing and logged nothing at the
registration level. With `login()` no longer sending, nothing retried. Fixed in `ws-417`; this is why
[ARCHITECTURE_REALITY](../ARCHITECTURE_REALITY.md) no longer says the DB-template path fails silently.

## The reset and verification mail bodies live in the database

Neither body is a Blade file. `ResetPasswordNotification::toMail()` and
`AuthController::sendVerificationEmailForUser()` both read a row out of **`email_template`** (by `name`:
`password_reset`, `set_password`, `email_verification`), substitute `{{first_name}}`, `{{reset_url}}`,
`{{set_password_url}}`, `{{verification_link}}` by `str_replace`, and render it through
`emails.dynamic-template`. The row is editable by SQL and by data migrations, so the markup around a
placeholder is **not** guaranteed — the same placeholder can be an `<a href>` in one environment and
plain text in another.

`ws-373` (2026-08-31 — merged into `ws-404` on 2026-09-01, on `develop` since `ws-404` merged 2026-09-15) closed that gap from
both ends:

| Where | What changed |
|---|---|
| **At send time** | `EmailContent::linkify()` runs on the substituted body in both paths, so a bare URL still goes out clickable ([ARCHITECTURE_REALITY.md §4](../ARCHITECTURE_REALITY.md)) |
| **In the stored row** | `2026_08_31_000001_anchor_bare_link_placeholders_in_email_templates` wraps a bare `{{reset_url}}` / `{{set_password_url}}` / `{{verification_link}}` in a styled button, so the template editor stops showing it as plain text |
| **Subject** | `2026_08_31_000002` renames the `password_reset` subject from `Reset Your Password` to **`Forgot your password? Reset it now`** — and `EmailTemplateSeeder` now seeds the new wording |
| **Footer** | `2026_08_31_000003` replaces the old raw-newline sign-off with `EmailSignature::HTML` (styled, `mailto:`/`tel:` links). `EmailSignature::LEGACY_HTML` is kept **only** so `down()` can recognise a row it may revert |
| **Blade fallback** | `resources/views/emails/verify-email.blade.php`'s "copy and paste this link" paragraph is now an anchor, not grey text |

☠️ **The three data migrations are match-on-old-value, not overwrite.** Each one only touches a row that
still holds exactly the value it expects, so a subject or footer somebody tailored in the database
survives, and `down()` cannot stamp a value the row never held. Copy that shape for any future template
migration — and note `000001` is deliberately **irreversible** (`down()` is empty), because unwrapping
anchors could not tell the ones it added from the ones an author wrote.

`ws-417` (2026-09-03) added two more changes in the same family:

| Where | What changed |
|---|---|
| **Header** | `2026_09_03_000001_remove_branding_header_from_email_templates` blanks the `header` column, and `EmailTemplateSeeder` now seeds `''`. The column held a portal title plus a literal rendering of the from-address, which every sender printed **above "Hello,"** — both already carried by the real `From` header and the footer sign-off. The old value lives in `App\Support\EmailHeader::LEGACY_BRANDING_HTML`, the same shape as `EmailSignature::LEGACY_HTML` |
| **Subject** | Not a migration at all — see the `MessageSending` listener below |

☠️ **`000001`'s `down()` is a deliberate no-op, and the reason generalises.** The footer migration could
be symmetric because its `from` value was a distinctive non-empty string. Blanking is not reversible
that way: `''` is not distinctive, so restoring by matching it would brand every row the seeder writes
plus any header an admin deliberately cleared — the exact defect being removed. **When a template
migration's `up()` clears a column rather than swapping one known value for another, `down()` cannot be
match-on-old-value.** Say so and no-op it.

## Subjects are branded at send time, not in the stored row

`App\Listeners\PrefixEmailSubject` hooks **`MessageSending`** and prefixes every outgoing subject with
`Testing Color Vision - `. It is deliberately *not* a fourth data migration: subjects reach the mailer
from three unrelated places — hardcoded in Mailables/Notifications, read from `email_template`, and read
from the user-editable `user_email_templates` — and only a send-time hook covers all of them, including
rows edited later and emails added afterwards. Stored rows stay unbranded.

It is idempotent (a subject already starting with the brand is not doubled) and normalises casing, so a
hand-typed `testing color vision - …` ships in the canonical form. An empty subject becomes the brand
alone rather than a dangling `Testing Color Vision - `.

☠️ **There is no opt-out.** A white-label customer editing their invitation subject in
`user_email_templates` still gets the prefix. That is the requirement as specified, not an oversight —
but it is the first thing to revisit if white-label branding becomes a real requirement.

## Account emails are now editable from Settings (2026-10-12, merged: backend PR #315 / frontend PR #445)

`email_template` rows `password_reset`, `set_password` and `email_verification` can now be edited by a Super Admin in the SPA (Settings > Email Templates) through `PUT api/test-email-templates/system/{id}` (subject and body only; header/footer stay SQL/migration-managed; Super Admin only). The save path validates the required link placeholder, rejects unknown, padded or split placeholders, and re-anchors a bare `{{reset_url}}` / `{{set_password_url}}` / `{{verification_link}}` with a label so the stored row stays clickable. The mailers themselves (`ResetPasswordNotification`, `AuthController::sendVerificationEmailForUser`) are unchanged, so trap 8 below still applies to the seeder: a UI edit is per environment and the seeder only reaches fresh databases. Full contract: [INVITATION_CONTEXT](INVITATION_CONTEXT.md), section "Editable account/system emails". Three more emails (test link resent, start/resume link, Integrated Partner test URL) joined the same table in migration `2026_10_12_000002`.


---

## 2026-10-28 QA fixes (uncommitted)

Branch `client-unbilled-changes`, working tree, not committed.

**Link windows (verified in `config/auth.php` and the code cited):**

| Link | Window | Source |
|---|---|---|
| Password reset | 60 min | default broker `users`, `expire => 60` |
| Set password (new account / admin-created) | 48 h | `setup` broker, `AUTH_PASSWORD_SETUP_TOKEN_EXPIRE` (2880 min) |
| Email verification | 24 h | `users.email_verification_expires_at` (`AuthController` ~862) |
| Test invitation / resume | 7 days | `TestInvitation::INVITATION_VALIDITY_DAYS` / `TestResumeController::TOKEN_EXPIRY_DAYS` |

**New public route `POST api/password/verify-reset-token` (`API-058`)** -> `AuthController::verifyResetToken`,
`throttle:password-reset` (the limiter comment in `AppServiceProvider` now lists four routes). Read-only:
`Password::broker()->tokenExists()` does not consume the token. Returns 200 `api.success`, or 400
`api.link_expired` for an expired, wrong, replaced or unknown-email token. ⚠️ A failed validation (missing/invalid
`token` or `email`) is also mapped to 400 `api.link_expired`, not 422. Any other exception is 500 `api.error`.
It is in the public zone with `verify-setup-token` ([PUBLIC_ROUTE_AUDIT](../INDEXES/PUBLIC_ROUTE_AUDIT.md): 18 public).
It only tests the **default** (reset) broker, so it is correct for `/reset-password/{token}` links and would
wrongly say "expired" for a 48 h setup token older than 60 min; setup links use `/set-password/` and
`verify-setup-token` instead.

**`setOrResetPassword` is unchanged:** it still returns the same `api.invalid_token` for expired and invalid. Only the
new pre-check distinguishes the "expired" page.

**Registration** now uses `Password::broker('setup')->createToken` so token and `verifySetupToken` agree on 48 h.
`users.password_setup_token` is effectively vestigial for registered users: validity lives in `password_reset_tokens`;
the column is still written (register ~279, `OrganizationController` ~375, `UserController` ~148) and nulled on set.

**Email wording:** `EmailTemplateSeeder` adds "This link expires in 60 minutes." (`password_reset`) and "This link
expires in 48 hours." (`set_password`). Existing databases: migration `2026_10_28_000003_state_link_expiry_in_password_emails`
rewrites a row **only if its body is exactly the seeded text** (idempotent; `down()` reverses under the same rule), so
edited rows are left alone. These expiry lines are a deliberate difference from the client's email document
([INVITATION_CONTEXT](INVITATION_CONTEXT.md#2026-10-28-qa-fixes-uncommitted)).

**SPA:** `loginSlice.js` `verifyResetToken` thunk (`skipErrorPopup: true`); `ResetPassword.js` calls it on mount
(`linkStatus`: `checking` spinner / `valid` form / `expired`) and the expired state shows "Link Expired" with links to
`/forgot-password` and `/login`. Missing `token` or `email` in the URL is treated as expired without a call. Tests:
`PasswordLinkWindowsTest`, `PasswordEmailExpiryMigrationTest`, `ResetPassword.test.js`.

---

## ☠️ Traps

1. **`usertype` has no `3`.** `1`/`2`/`4`. Never `range(1, 4)`.
2. **`account_status` and `email_verified` are strings**, not booleans or ints. `'active'`, `'yes'`.
3. **Two verification flags still exist** — `email_verified` (string, gates login) and
   `email_verified_at` (timestamp, used by `hasVerifiedEmail()`). `markEmailAsVerified()` now sets
   **both** (`ws-417`), so the signed-link route no longer locks the user out — but the columns were
   not collapsed, so anything writing one must still write the other.
   See [S-08](../SECURITY.md#s-08--two-email-verification-systems-that-disagree).
4. **`stopImpersonation` deletes nothing** — the ability string is double-prefixed before the
   `whereJsonContains`. [S-09](../SECURITY.md#s-09--stopimpersonation-never-deletes-the-impersonation-token).
5. **`AuthController::isTokenValid()` is declared `public static`** yet routed as a normal action. It
   works, but do not copy the shape, and do not call it statically expecting `$this`.
6. **`app/Http/Controllers/Auth/*` is `laravel/ui` scaffolding.** Web-session based, unreferenced by
   `routes/api.php`. Editing it changes nothing.
7. **Every successful login hits Stripe.** `createStripeCustomer()` swallows its exception into a log
   line, so a Stripe outage shows up only as slow logins.
8. **The mail bodies are DB rows, so "change the copy" is usually a migration, not an edit.** Wording,
   footer and subject for `password_reset` / `set_password` / `email_verification` live in
   `email_template`; the seeder only runs on a fresh database. Changing the seeder alone leaves every
   existing environment on the old text — pair it with a match-on-old-value data migration (`ws-373`).
9. **Never hand-write the sign-off.** It is `App\Support\EmailSignature::HTML`, referenced by both the
   seeder and the restyle migration precisely so the contact details cannot drift between them.
10. ☠️ **The SPA's `auth.user` is written by two slices now (`ws-407`, merged 2026-09-08).**
    `redux/slices/auth/loginSlice.js` is no longer the only writer: it adds an
    `.addCase(updateProfile.fulfilled)` — importing the thunk from
    `slices/userProfile/profileSlice.js` — that merges the saved user into `state.user` and rewrites the
    `auth` key in `localStorage`. Before this, Settings ▸ Profile saved only into the *profile* slice, so
    anything reading `auth.user` (Checkout's billing pre-fill: `phone_no`, `state_id`, `city`, …) kept
    showing pre-edit values until the next login. Consequences worth knowing:
    - **`auth.user` is a merge, not a replacement** (`{ ...state.user, ...action.payload.user }`), and
      `userType` is re-derived from `usertype` on the merged object. A `PUT api/profile` response that
      omits `usertype` therefore leaves the old one standing — but one that *returns a different* one
      silently re-roles the session in the client. Keep the profile response's user shape aligned with
      login's.
    - The reducer no-ops on `!action.payload?.user`, so a profile endpoint that stops returning `user`
      degrades to the old stale-prefill behaviour **silently**, with no error anywhere.
    - `localStorage.auth` is now written from two places with the same four keys
      (`token`, `user`, `userType`, `isAuthenticated`). Adding a fifth means editing both.
    - Because that merge is what feeds Checkout's pre-fill, **`phone_no` is now normalized on the
      profile side too** (`ws-407`, branch only): `useProfileForm` runs it through `normalizePhone` on
      load *and* on change, `validateProfile` rejects a short number, and `ProfilePage`'s save sends
      `phoneForSubmit(...)` so a separator-only value is stored blank. All four come from
      `src/utils/validation.js` — the same helpers checkout uses
      ([BILLING_CONTEXT](BILLING_CONTEXT.md) trap 8). A value written to `users.phone_no` by any other
      client is still unchecked: the backend has no format rule.
