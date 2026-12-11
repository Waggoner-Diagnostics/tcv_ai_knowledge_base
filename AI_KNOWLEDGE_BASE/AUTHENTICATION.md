# Authentication

> Mechanism-level reference. For the flows and their traps, load
> [CONTEXT/AUTH_CONTEXT.md](CONTEXT/AUTH_CONTEXT.md) instead — it is shorter and covers more.

## Guards

`config/auth.php`:
```php
'defaults' => ['guard' => 'api', 'passwords' => 'users'],
'guards'   => ['api' => ['driver' => 'sanctum', 'provider' => 'users']],
```
There is no `web` guard in use for the API. `app/Http/Controllers/Auth/*` (the `laravel/ui`
scaffolding) assumes one and is unreachable from `routes/api.php` — ignore it.

## Sanctum

| Setting | Value | Where |
|---|---|---|
| Token lifetime | **900 seconds (15 minutes)** | `config/sanctum.php` → `'expiration' => 900` |
| Token prefix | none (`SANCTUM_TOKEN_PREFIX` unset) | `config/sanctum.php` |
| Storage | `personal_access_tokens` | Sanctum default |

`User` uses `HasApiTokens`. Tokens are issued in exactly three places:

| Token name | Issued by | Abilities |
|---|---|---|
| `superadmin-token` | `AuthController::login()` when `usertype === 1` | explicit list of 9 |
| `api-token` | `AuthController::login()` otherwise | default `['*']` |
| `impersonation-token` | `AuthController::impersonateUser()` | `['impersonated-by:{id}']` |

The abilities matter — see [AUTHORIZATION.md](AUTHORIZATION.md).

**Logout** (`AuthController::logout()`) deletes only the current token.
**Password change** (`changePassword()`) deletes **all** of the user's tokens.

## Session tokens (not Sanctum)

Three additional credential types exist, all resolved by `FlexibleAuthMiddleware`
([MIDDLEWARE.md](MIDDLEWARE.md)):

| Type | Table | Stored | TTL |
|---|---|---|---|
| Test session | `test_sessions.session_token` | **SHA-256 hashed** (merged from `tcv-backend-codefix`; backfilled by `2026_08_14_121502_hash_existing_session_tokens`). Clients hold the raw token | 2 h |
| LMS session | `lms_sessions.session_token` | **SHA-256** of a 32-byte random | 120 or 180 min (provider config) |
| Legacy org session | `organization_patient_sessions.token` | **SHA-256 hashed** (same merge and backfill) | per row |

📌 **Both `test_sessions.patient_id` and `invalidated_reason` exist on `develop`** (verified 2026-09-17 —
`2026_09_02_000001_add_patient_id_to_test_sessions_table` and
`2026_08_17_092413_add_invalidated_reason_to_test_sessions_table`); the earlier "neither exists" note
predates the `tcv-backend-codefix` merge. That branch added `patient_id` (nullable — set for org-added-patient sessions, which carry
no invitation) and `invalidated_reason` (distinguishing a deliberately superseded session from one that
simply expired); those columns are what the `auth_context` request attribute is built on. See
[CONTEXT/AUTH_CONTEXT.md](CONTEXT/AUTH_CONTEXT.md#the-four-token-tiers) for why reading merged request
keys for authorization is unsafe — which, on `develop`, is still what every controller does.

And two single-use-ish credentials that are *exchanged* for a session:

| Credential | Table | TTL |
|---|---|---|
| Invitation token + 6-char code | `test_invitations` | 7 days |
| Resume token | `test_resume_tokens` | 7 days |

## Password storage & policy

- Hashing: `bcrypt` via the `'password' => 'hashed'` cast on `User`. `BCRYPT_ROUNDS=12`.
- Policy on **reset** and **change**: `PasswordRule::min(8)->mixedCase()->numbers()->symbols()`.
  `->uncompromised()` and `->letters()` are present but **commented out** in `setOrResetPassword()`.
- Policy on **register**: only `min:8|max:20`. The two paths disagree — registration accepts a weaker
  password than a subsequent reset would.

## Password brokers

```php
'passwords' => [
    'users' => ['table' => 'password_reset_tokens', 'expire' => 60,   'throttle' => 60],
    'setup' => ['table' => 'password_reset_tokens', 'expire' => 2880, 'throttle' => 60],  // 48 h
],
```

☠️ **Both brokers share one table**, keyed by email. Only one live token per address can exist, so
issuing a reset invalidates a pending setup and vice versa. `register()` mints the setup token with the
**default** broker while `verifySetupToken()` validates it with the **`setup`** broker; that works only
because of the shared table.

## Email verification

Two flags that can still disagree — `email_verified` (`'yes'`/`'no'` string, what `login()` checks) and
`email_verified_at` (timestamp, what `hasVerifiedEmail()` checks). Since `ws-417`
`markEmailAsVerified()` writes **both**; the columns were not collapsed, so new code must keep writing
both. See [S-08](SECURITY.md#s-08--two-email-verification-systems-that-disagree).

Two verification endpoints exist, and both now set both flags:
- `GET api/verify-email/{id}/{hash}` — Laravel's `signed` route, `sha1(email)` hash → `markEmailAsVerified()`
- `POST api/verify-email-token` — a 24-hour `Str::random(60)` token in `users.email_verification_token`

The second is the one the SPA and the email template use. The first used to leave users locked out.

The mail carrying that token is sent at **registration** (`ws-417`); a login attempt sends nothing.
An unverified user's recovery path is `POST api/resend_email_verification_link`, which mints a fresh
token if the stored one has expired. See [CONTEXT/AUTH_CONTEXT.md](CONTEXT/AUTH_CONTEXT.md).

## Client-side token handling

`TCV-Frontend/src/apis/AxiosInstance.js` attaches, in priority order:
1. `sessionStorage.impersonateToken`
2. `localStorage.test_invitation_session_token` — only on `/test-invitation/*`, `/organization/*`, `/test/resume/*`
3. `localStorage.auth.token` (falling back to `localStorage.token`)

The `?impersonateToken=` query param is **no longer read** (WS-538, frontend PR #535, on `develop`
2026-12-10) — a link could otherwise switch a tab onto another account. Nothing in the SPA writes
`sessionStorage.impersonateToken` any more either; tier 1 only serves a session that was already open.

On **401** it clears storage and redirects to `/login`, **except** on those same public paths. See
[FRONTEND.md](FRONTEND.md).

`TCV-Website` holds no token in the browser at all — `POST /api/auth` is a **server-side proxy** to
`POST /api/login` ([WEBSITE.md](WEBSITE.md)).
