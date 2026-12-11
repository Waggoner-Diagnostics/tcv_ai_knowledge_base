# Change Impact Guide — "if I touch this, what breaks?"

Read the row for the thing you are about to change **before** you change it.

---

## Highest blast radius

| If you change… | It reaches | Why |
|---|---|---|
| **`app/Exceptions/Handler.php`** | every endpoint **and** the SPA's error handling | It currently collapses 403/404/405/429 into 500. Fixing it changes status codes the SPA has work-arounds for. Two-repo change ([ERROR_HANDLING.md](ERROR_HANDLING.md)). **`ws-402` (merged 2026-09-07) takes the first slice**: `AuthorizationException` only → 403. Verified safe for that case — `errorHandler.js` already has a `case 403:` — but the same caution applies to any *other* type you unwrap next |
| **`RestrictIpMiddleware`** | every request, including unmatched routes | Global middleware with a DB query. A bug here takes the API down; a slow query slows everything. Since `ws-449` it is also the SPA boot gate (`GET api/access-check` has no logic of its own) |
| **`trustProxies()` in `bootstrap/app.php`** / either `nginx.conf` | every rate limiter, `restricted_ips`, `audit_logs.ip_address` | ☠️ Since `ws-449` the private-range default is always on, and both `TCV-Website/nginx.conf` (the edge) and `TCV-Frontend/nginx.conf` still trust `X-Forwarded-For` from anyone. The website's in-memory Contact Us limiter (`/api/website-contact`, `ws-690`) keys on `X-Real-IP` from that same nginx — which, for the Next.js API block only, is `$remote_addr` (the last `X-Forwarded-For` entry) since `75fa184`, so it is forgeable until `set_real_ip_from` is narrowed ([WEBSITE.md trap 14](WEBSITE.md#️-traps)). Change all of them together — [S-16](SECURITY.md#status-2026-09-17--both-backend-halves-shipped-the-frontend-nginx-precondition-did-not) |
| **The `login` rate limiter's name or key** | the `auth.account_locked` audit dedup | `accountLockedResponse()` recomputes `md5('login'.$key)` — Laravel's own cache key for a named limiter. Rename or re-key the limiter and the dedup silently misses ([CONFIGURATION.md](CONFIGURATION.md)) |
| **`FlexibleAuthMiddleware`** | 23 endpoints × 4 token tiers | Every patient-facing flow. The merged request keys (`test_invitation_id`, `org_id`, `unique_test_id`) are read by controllers downstream |
| **`ApiResponse`** | ~everything that returns JSON | Its shape is what the SPA parses. **`ws-402` (merged 2026-09-07) appends `array $replace = []` to `success()` and `error()`** — additive and last, so existing calls are unaffected, but note it lands *behind* `success()`'s dead `$meta`, so an interpolating call must pass `[]` for meta ([HELPERS.md](HELPERS.md#apiresponse)) |
| **`config/sanctum.php` `expiration`** | every logged-in session | There is no refresh flow; the SPA just gets 401s |
| **`User::SUPER_ADMIN/CUSTOMER/ORGANIZATION`** | policies, gating, the SPA's `USER_ROLES` and `RouteConfig` | Two-repo change ([FULLSTACK_MAP.md](FULLSTACK_MAP.md)) |
| **`unique_test_id` format/generation** | test execution, LMS sessions, resume tokens | Three subsystems join on that string with no FK ([MODEL_RELATIONSHIP.md](MODEL_RELATIONSHIP.md)) |
| **`config('app.frontend_app_url')`** | every patient-facing email link | Verification, password setup, resume, org Test URL |
| ☠️ **`config/legacy.php` or anything in `Support/Legacy/`** (`ws-459`, on `develop` 2026-09-18) | every patient read and write, the whole `migrate:*` family, and both blind-index lookups | `LEGACY_MASTER_KEY` keys **both** decryption and the md5 blind indexes. Change how a key resolves and either patients stop being findable by email (indexes built under a different key) or `blindIndex()` throws. Rotating it means rebuilding every index — `patients:rebuild-email-index --apply`. Never give it a default ([S-21](SECURITY.md#s-21--the-patient-blind-indexes-are-unsalted-md5-under-a-single-global-key) · [DATA_MIGRATION_CONTEXT](CONTEXT/DATA_MIGRATION_CONTEXT.md)) |
| ☠️ **`Patient::BLIND_INDEXES` or the `saving` hook** | every patient lookup by email or name | `syncBlindIndexes()` rebuilds from `$this->attributes`, so a model loaded with a narrowed `select()` has no `email` attribute — indistinguishable from a null email. It used to overwrite the hash with `NULL` and make the patient **permanently unfindable**; it now skips any index whose source column was not loaded. Preserve that check ([DATA_MIGRATION_CONTEXT](CONTEXT/DATA_MIGRATION_CONTEXT.md)) |

---

## Money and credits

| Change | Also check |
|---|---|
| `Credits::getAvailableCredits()` / `getTotalUserCredit()` | It returns `int|string` — **`'Unlimited'`**. Every caller must guard. Callers: `CreditsController`, `TestInvitationController`, `TestController::assignTest`, `UserController`, `PaymentController` |
| The `if (!$isEmailInvite)` guard in `TestController::assignTest()` | **This one condition is the whole double-charge guard.** It depends on `test_invitation_id` being merged by `FlexibleAuthMiddleware` |
| `CreditConsume::consume()` | Reporting filters on `event_type`, and the two spend paths already use inconsistent values ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md)). ☠️ **WS-670 (merged 2026-12-10): no spend path may call it directly** — use `Credits::spend()`, which also writes `credit_allocations` |
| `Credits::spend()` — **WS-670** | Every spend path (send invitation, clinic/org/LMS start). Must run inside the caller's transaction (locks the user's `credits` rows). Throws `InsufficientCreditsException` in `allocations` mode → callers return 402 `INSUFFICIENT_CREDITS`. Spend order is `scopeSpendOrder()` (expiring soonest first) — changing it changes which grant expires with whose money ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#credits-expiry-ws-670-merged-2026-12-10)) |
| `Credits::refundFor()` / `refundOutcome()` — **WS-670** | All four refund paths (`revokeCredit`, `cancelUnregisteredInvitation`, `markFailed`, `expireStaleInvitations`). Returns null for Unlimited-paid; the refund inherits the paying grant's expiry. Responses and audit rows carry `credits_refunded` / `refund_reason` — the SPA's result popups (`creditRefund.js`) read them |
| `Credits::balanceQuery()` / `config('credits.balance_source')` — **WS-670** | The **one** SQL copy of the balance formula: `getAvailableCredits()`, the user and organisation lists and both sort-by-credits read it. ☠️ Flipping `CREDITS_BALANCE_SOURCE` to `allocations` before `credits:backfill-allocations --apply` inflates every balance |
| `TestInvitation::isCreditExpired()` / `test_invitations.credit_id` — **WS-670** | verify-code, check-token, `assignTest`, Invited-tab resend/cancel, patient-page resend, the delivery job, `invitations:send-pending`, the Invited list `status`/`credit_expired`, `PatientTestTransformer::resend_blocked_reason` ([INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md#invitations-expire-with-their-credits-ws-670-merged-2026-12-10)) |
| `Credits::addCreditsToUser()` | Called by admin grant, purchase (`BasePaymentProvider`) and, **WS-719** (hotfix on `release/1.2.0`, unmerged), `WlpCreditService::grant()` for WLP purchases (`SOURCE_PURCHASE`, `credited_by` null, so WLP credits pick up any purchase rule set here). (**WS-670:** a purchase now gets `has_expiry = 1`, `expiry_date = purchaseExpiryDate()`, one year, UTC). ⭐ Since WS-670 the cancel and the two **automated** invitation refunds (`markFailed()`, `expireStaleInvitations()`) go through `Credits::refundFor()` instead. ☠️ Third arg `$creditedBy` (2026-09-15) defaults to the sentinel `false` → `auth()->id()`; automated callers **must** pass `null`, because a sweep runs inside another customer's request. **`ws-402` (merged 2026-09-07)** adds `original_source` to the payload on the refund paths |
| `BasePaymentProvider::createTransactionRecord()` | Creates the `Credits` grant **and** the `Transaction` + `TransactionDetail`. Discount usage is counted from `transaction_details`, so a change here changes discount limits |
| `DiscountCode::countUses()` / `primeTotalUses()` — **`ws-521`** (✅ on `develop` since 2026-10-05, backend PR #300 / frontend PR #434) | Besides checkout's `max_uses` check and the Usage column, these now decide the admin grid's **Limit Reached** status, its Active and Limit Reached cards, the `?status=` filter and the Super Admin dashboard's `active_discount_codes`, through `limitReachedIds()`. Keep the two methods' predicates identical. If they drift, the badge and checkout disagree ([DISCOUNT_CONTEXT trap 7](CONTEXT/DISCOUNT_CONTEXT.md)) |
| `DiscountCode::scopeValid()` — **`ws-521`** (✅ on `develop` since 2026-10-05, PR #300) | The one definition of an "Active" code: the Discount Codes page's Active card and filter, and since the `ws-521` PR review, the Super Admin dashboard figure too. Each call runs `limitReachedIds()` unless it's handed the ids. Don't write a second "active codes" query ([DISCOUNT_CONTEXT trap 7](CONTEXT/DISCOUNT_CONTEXT.md)) |
| `Credits::revokeGrant()` / `traceConsumedOrigin()` / `getGrantAllocation()` — **`ws-402`, merged 2026-09-07** | `CreditsController::destroy()` and `CreditsPolicy::delete()` both changed shape around these. `revokeGrant()` is the only writer of `SOURCE_ADMIN_REVOKED`/`SOURCE_ADJUSTMENT` rows; `traceConsumedOrigin()` is a read-only FIFO replay with no stored link, so it is only as accurate as `credit_consume`'s history. `getGrantAllocation()` covers `active()` grants only, so a row missing from it means "not computed" — the controller sends `null`, and a consumer that reads that as `0` reports a spent-and-expired grant as untouched. See [CONTEXT/CREDITS_CONTEXT.md](CONTEXT/CREDITS_CONTEXT.md) |
| `Credits::revokeGrant()`'s counter-entry — **`ws-402`, merged 2026-09-07** | ☠️ It **must** inherit the grant's `has_expiry`/`expiry_date`. Written non-expiring, the negative row outlives the positive one and the active total goes negative by the revoked amount the day the grant expires — the hidden-debt bug the method exists to prevent, reintroduced by the fix for it. ⚠️ **The "no backfill needed" escape hatch is gone**: `SOURCE_ADMIN_REVOKED` has existed on `develop` since 2026-09-07, so from the first admin claw-back on a deployed environment there are real counter-entry rows, and a regression here now needs a data fix, not just a code fix. TCV is not yet in production, so the exposure today is QA data only |
| `Credits::countsTowardBalance()` vs `hasExpired()` — **`ws-402`, merged 2026-09-07** | Not opposites. They disagree on `has_expiry = 1, expiry_date = NULL`, and branching on the wrong one left such a grant permanently undeletable behind a false 422. `countsTowardBalance()` mirrors `scopeActive()`; keep them in step |
| `Credits::settleNegativeBalance()` / `credits:settle-negative-balances` — **`ws-402`, merged 2026-09-07** | ☠️ **Read trap 10 in [CONTEXT/CREDITS_CONTEXT.md](CONTEXT/CREDITS_CONTEXT.md) first.** Both subtract all-time consumption from `active()` grants. That asymmetry looks like a bug, has already been reported as one, and is correct — "correcting" it silently re-opens the hole where a user's next purchase vanishes. Two tests pin the behaviour down |
| `price_details` | `DiscountCode::priceTiers()` matches credit packages against it; `PricingAuditService` logs changes |
| `GET api/user/credits` (`UserController::getUserCredits`) | It is now on a **60 s timer per open SPA tab** (`useCreditsSync.js`, ws-397), not just a page-load call. Slowing it or changing its `data.credits` shape hits the header on every poll ([FRONTEND.md](FRONTEND.md#the-credit-balance-is-polled-not-pushed)) |
| `slices/userCredits/userCreditSlice.js` `loading` / `initialized` | Four components read `loading` (header, `Home.js`, `CreditPage.js`, `Profile.js`). `initialized` latches for one identity, so `loading` fires **once per page load** — restoring a per-fetch spinner re-breaks the poll's silent refresh. `clearedState()` resets it on logout and on an owner change; `ws-480`'s purchase gate reads `initialized` as "this user's balance is known", so keeping it across identities would flash the purchase flow at an unlimited account |

---

## The test flow

| Change | Also check |
|---|---|
| `TestExecutionService::submitAnswer()` | termination, progression, completion and LMS delivery all hang off it |
| Adding a `TestAnswer::SKIP_*` constant | the `havingRaw` in `getSessionDetails()` that defines "section skipped", and `getSectionPlatesWithProgress()` |
| `finalizeTestIfCompleted()` | it is the **only** writer of `result_json` and the only dispatcher of `TestCompleted` |
| `ColorVisionDiagnosisService` | **does not** affect completed tests (`result_json` is write-once). And its dead JS twin lives in the SPA — delete, don't sync |
| `test_sections.section_instruction` wording | `TestHelper::extractEyeFromSectionInstruction()` regexes `Eye: (OU|OD|OS)` out of that free text ([HELPERS.md](HELPERS.md)) |
| `SecureImageService` constants | 880 (cache) **must** stay below 900 (URL validity) ([CACHE.md](CACHE.md)) |
| `TestAssignmentService::createBothEyesTests()` | `parent_test_id` pairing, the `OS`-is-canonical rule, and the pending→inprogress promotion |
| **Renaming a row in the `tests` table** | the title is load-bearing in **both** repos. `routeCalculation()` matches `'FAA Color Vision Test'` and `'Baseline Test'` by exact string; the SPA's `HIDDEN_TEST_TITLES` / `ORG_EXCLUDED_TEST_TITLES` sets do too. A rename silently changes the diagnosis algorithm *and* un-hides the test |
| **`ResultPage.js`'s Close button / `handleClose`** (✅ on `develop` since 2026-10-09, frontend PR #441) | `window.close()` **cannot** close an invitation or organisation test tab: the user or the LMS opened it, not a script. The fallback after 200 ms clears `test_invitation_session_token` + `verification_data`, dispatches `clearResultState()`, and sets the per-tab `sessionStorage` flag `tcv_result_closed:<uniqueTestId>`. The page reads that flag **at mount** and skips the fetch. Without it, a reload after Close spins on the loader forever, because the token is gone and the result can't be fetched. Clearing the token is **client-side only**: the server session stays valid until it expires ([FRONTEND.md](FRONTEND.md#the-result-page-close-button)) |
| Adding a section skip path | `ColorVisionDiagnosisService` drops `is_skipped` sections from the severity breakdown — a new skip that does not set that flag scores as a failure |

---

## Auth surface

| Change | Also check |
|---|---|
| `AuthController::login()`'s super-admin ability array | **every `tokenCan()` in `TestPolicy` and `OrgPolicy`**. The two lists must match ([POLICIES.md](POLICIES.md)) |
| Adding a policy method with a new ability | same — plus impersonation tokens have neither |
| `users.email_verified` vs `email_verified_at` | two flags, two writers, one gate ([S-08](SECURITY.md#s-08--two-email-verification-systems-that-disagree)) |
| Password brokers | `users` and `setup` share `password_reset_tokens`; one live token per email |
| Adding a public patient-facing path | **three** places: `routes/api.php` placement, `publicRoutes.js`, and `isPublicRoute()` in `AxiosInstance.js` |
| `POST api/verify-password` | Its only caller is the SPA's Patients-menu prompt, which reads a 200 as permission to navigate. It persists nothing, so no backend gate can be built on it ([FRONTEND.md](FRONTEND.md#the-patients-menu-password-prompt-is-client-side-only)) |
| Adding a route under `/user-panel/patients*` or `/user-panel/patient-tests*` | a **fourth** list — `PATIENT_SECTION_PATHS` in `Header.js` (ws-399). Miss it and the Patients menu re-prompts for the password from inside the section |

---

## Email templates and mail bodies

| Change | Also check |
|---|---|
| `App\Support\EmailContent::linkify()` | It runs on **every** DB-template send — verification (`AuthController`), password reset/setup (`ResetPasswordNotification`) and invitations (`TestInvitationController`). A regex mistake here corrupts three live mail paths at once; `tests/Unit/EmailContentTest.php` is the guard rail, run it ([TESTING.md](TESTING.md)) |
| `App\Support\EmailSignature::HTML` | Two readers: `EmailTemplateSeeder` (fresh DBs) and `2026_08_31_000003_restyle_email_template_footers` (existing rows). Editing the constant alone changes the seeder but silently stops the migration matching, so deployed rows keep the old footer. `LEGACY_HTML` exists only for that migration's `down()` — do not "tidy" it away |
| `App\Support\EmailHeader::LEGACY_BRANDING_HTML` | Same two-reader shape as `EmailSignature`: `2026_09_03_000001_remove_branding_header_from_email_templates` matches on it, and `EmailBodyHasNoBrandingHeaderTest` asserts against it. It is the value the `header` column **used to** hold — the seeder now writes `''`. Do not "tidy" it away; the migration stops matching deployed rows if you do |
| Copy in `email_template` (subject / body / footer) | The seeder runs on a **fresh database only**. Every real environment needs a match-on-old-value data migration alongside the seeder edit, or dev and prod drift ([AUTH_CONTEXT](CONTEXT/AUTH_CONTEXT.md)) |
| Anything about an email **subject** | Subjects are branded at send time by `PrefixEmailSubject` on `MessageSending`, not stored branded. Editing a subject in a seeder, a migration or `user_email_templates` changes only the half after `Testing Color Vision - `. Assert on the *sent* message, never the stored row ([EVENTS.md](EVENTS.md)) |
| `AuthController::sendVerificationEmailForUser()`'s `catch` | It swallows `TransportExceptionInterface` and rethrows the rest. Widening that back to a message-substring test re-opens the bug where "**Email** verification template not found" matched `'mail'` and a misconfigured template was reported to the user as success ([AUTH_CONTEXT](CONTEXT/AUTH_CONTEXT.md)) |
| `EmailTemplateService::getTemplateForUser()`'s hard-coded fallback | It is a live send path used when the admin default row is missing — keep its link anchored and styled like the seeded templates. ⚠️ `ws-373` (body) and `ws-400` (subject) both rewrote this one `return` block and **conflicted** on merge; the resolution now on `develop` keeps both sides ([INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md)) |
| The `{{…}}` placeholder names | Three writers substitute them by `str_replace`, and `2026_08_31_000001` anchors them by exact string. Renaming one means the controller, the seeder **and** that migration's `TARGETS` map — plus, since `ws-400`, `LINK_PLACEHOLDER` in the SPA's `emailPlaceholders.js` and the required-token lists in the three template forms. `ws-401`'s first round (on `develop`) adds a second such migration, `2026_09_03_000002` (bracket normalisation), whose `TOKEN_MAP` targets are filtered through `EmailTemplatePlaceholders::known()` — there a rename silently drops the mapping rather than writing a dead token |
| Which `type` a placeholder belongs to (`catalogue()` / `unlisted()`) | It is not just editor copy: it is what every save path validates against, so moving a token between types can make **stored** rows unsaveable. Check `templates:check-placeholders` across both tables before and after ([INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md#placeholder-validation-ws-404)) |
| A placeholder **added** to `catalogue()`, for either type | `TestInvitationMailer` must substitute it in the same commit, or the editor offers a token nothing fills and it reaches the patient as literal `{{…}}` text. Since `ws-401` (on `develop` since 2026-09-21, PR #252) the mailer renders `org_test_link` as well as `test_link`, so an org-only token now has a renderer to keep in sync: `organizationVariables()` for the four org values, the `$variables` map for everything else. `EmailTemplatePlaceholderValidationTest` asserts `known()` matches the mailer **per type** — that pair of tests is the guard rail ([INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md)) |
| A **pass added to `TestInvitationMailer::send()`** | It goes **above** the `org_test_link` block, never below it. Since `ws-401` (on `develop` since 2026-09-21) that block fills four user-typed values, and it is placed last precisely so no later pass can act on them: put it before the generic `str_replace` and a name holding `{{verification_link}}` is substituted; before `EmailContent::linkify()` and a name holding `https://…` ships as a working anchor in an org-branded email. `e()` does not escape a URL scheme ([INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md), [SECURITY](SECURITY.md)) |
| The SPA's `RichTextEditor` `formats` whitelist | Widening it changes what survives a template save, which is the whole reason the send path restyles and linkifies. Narrowing it strips more markup out of existing templates. Since `ws-400` it must also carry `PLACEHOLDER_FORMATS` wherever `lockPlaceholders` is set, or every system-value chip vanishes on save. A caller passing its own `formats` still gets the blots appended — passing a *narrower* list is how you'd lose them |
| The default test-invitation **subject or body** | Three edits in lockstep, or dev and prod drift: `AdminSettingsSeeder` (fresh DBs only), the `EmailTemplateService` fallback, and a match-on-old-value data migration for deployed rows (`ws-400`'s `2026_08_29_000001` is the template to copy). ⚠️ **Decide per row:** `test_email_templates` has a `test_link` *and* an `org_test_link` admin default, and these migrations are type-scoped — `ws-400` moved only the first and stranded the second until `ws-456` ([INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md)). The fallback is type-agnostic, so it takes one edit however many rows you move |
| `hasTestLinkButton()` / `emailPlaceholders.js` | The single definition of "this template has a working Start Test button", used by all three template forms. It parses HTML, so it needs `DOMParser` — it degrades to a substring check rather than throwing under SSR or a node-environment test. `src/components/richTextEditor/emailPlaceholders.test.js` is the guard rail ([TESTING.md](TESTING.md)) |
| Anything that reads a template body into an editor | `toEditorHtml`/`toTemplateHtml` must stay a **fixed point**, and their first-render rewrite must reach the caller through `onNormalize`, not `onChange` — otherwise an untouched form reads as dirty ([INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md)) |

---

## In Progress tests — Revoke / Resend / Resume (WS-692, PRs #382 / #499; Resend follow-up #386 / #503)

| Change | Also check |
|---|---|
| `PatientTest::groupIsInProgress()` / `takeableUniqueTestIds()` | ☠️ Decides Revoke, Resend, the list flags and Resume at once. "Started" alone is not enough: dropping the *takeable* half locks migrated no-plates tests' credit forever. `InProgressRevokeResendTest` |
| `PatientTest::groupOrigin()` | Send Test = `test_invitation_id`/`is_email_invite`, LMS = an `lms_sessions` row, else In-Office. Getting it wrong flips Resume vs Resend. The list passes a pre-loaded LMS id set — keep it one query per list |
| `PatientTestTransformer::actionFlags()` | The SPA trusts `can_*` only when `=== false`; `resume_unique_test_id` must be the takeable open eye, `inprogress` before `pending` (same as `findActiveTest()`) |
| `assignTest()`'s invitation lock and 410 | Pairs with the cancel's lock — remove either and Start vs Cancel can both win. The taker SPA maps status codes (`invitationErrors.js`), so 409 here would read "Test already completed" |
| `ApiResponse::error()`'s `error_code` | `isTestInProgressError()` keys on `error_code === 'TEST_IN_PROGRESS'` to reload stale lists; `isResendRefusedError()` adds `LMS_MANAGED_TEST`, `RESEND_COOLDOWN`, `RESEND_IN_FLIGHT`, `TEST_COMPLETED`, `TEST_CANCELLED`; `Verification.js` titles its dead-link popup from `check-validity`'s `error_code` (`invitationLinkProblem.js`) |
| `TestLinkRenewalService::resendResumeLink()` / `issueResumeLink()` (WS-692 follow-up, #386) | ☠️ One resume link per pair, shared by Resend and the Test URL start email under lock `resume-link:{parent_test_id ?? unique_test_id}`. Minting a new token or expiring the others on send kills a link just emailed. Pin with `InProgressRevokeResendTest` (start email ↔ Resend in both orders) |
| `TestLinkRenewalService::renewInvitation($extend)` | `$extend` must be `isExpired()` for a started test (valid link: expiry unchanged) and `true` on the Invited tab. Mails first, saves after |
| `PatientTest::RESEND_COOLDOWN_SECONDS` / `groupResendAvailableAt()` | One hold for both resend endpoints and the `resend_available_in` flag the SPA's timer waits on. Change it in one place |
| `TestResumeController::resume()` open-eye switch | Resend mails the first eye's link for a pair; without the switch the taker is stuck once the left eye is done |
| `markTestInvitationAsUsed()` / `TestInvitation::isFinished()` | A both-eyes invitation stays open until both eyes finish; `verifyCode()` / `checkTokenStatus()` read `isFinished()`. `assignTest()` 409 `INVITATION_ALREADY_STARTED` → the SPA's "Test already started" arm (`invitationErrors.js`) |

## Invitation delivery (`ws-404`, on `develop` since 2026-09-15)

| Change | Also check |
|---|---|
| `SendTestInvitationEmailsJob::deferralReason()` and its helpers — `isConnectFailure()`, `isTransientReply()`, `isSenderQuotaRejection()`, `isSesRequestThatNeverDelivered()`, `isFailoverExhaustion()` | ☠️ **This decides whether a customer is refunded and a patient un-invited.** Too narrow → `failed`, which revokes the invitation and refunds the credit (the QA 550 hourly cap wrote off 286 rows this way). Too broad → a post-DATA error is deferred and the patient is **mailed again every sweep**. `looksLikeConnectionTrouble()` is deliberately broader and governs retry *pacing only* — do not merge the two. Matching is by message text (Symfony code 0; SES wraps everything in one `TransportException`). Pin any edit with `BatchedInvitationSendTest` and `InvitationSendReviewFixesTest` ([JOBS.md](JOBS.md#-connection-failure-is-not-address-rejection)) |
| `mail.invitation_max_deferrals` (default 36) / `countDeferral()` | ☠️ A **downtime tolerance** — read it against the 10-minute schedule (36 ≈ 6h). Lowering it makes ordinary SES incidents irreversibly revoke and refund in-flight invitations. The comparison is `>` (36 deferrals allowed). The increment and any write-off must happen **before** `releaseClaim()` |
| `markFailed()`'s `WHERE email_status='sending' AND is_revoked=false` | The only thing stopping a delivered row being revoked, or a cancelled row refunded twice. An unconditional update reintroduces both |
| `SendPendingInvitations::expireStaleInvitations()` | The only refund for rows that expired undelivered — `awaitingDelivery()` excludes them from everything else. Its `is_revoked = false` guard (select **and** update) is what stops it double-refunding a cancel; its `--limit` bound is what keeps a backlog from holding the 20-minute overlap lock |
| `cancelUnregisteredInvitation()`'s claim + 409 | The third settle path. Since WS-692 the SPA has an arm for it: `InvitedPatientsTab.js` → `showActionError()` shows the server message for 409 / 404 (title "Test In Progress" for `TEST_IN_PROGRESS`) and reloads the list. The method now also refuses a started invitation (409 `TEST_IN_PROGRESS`) under the invitation row lock |
| `config/queue.php` `database.retry_after` (360) vs `backend-queue --timeout=300` vs job `$timeout` (180) | ☠️ Must stay ordered `$timeout < --timeout < retry_after`. Below the worker timeout, a running batch is re-reserved and sent twice |
| `dispatchEmailBatch()` queue-mode budget | Pass a **duration** (`invitation_queue_batch_budget`) and resolve it in `handle()`. A timestamp computed at dispatch expires for every batch but the first few |
| Compose `profiles: ["workers"]` on `backend-queue` / `backend-scheduler` | Removing it starts both on the next deploy of **every** environment and drains months of LMS deliveries and stranded invitations. Follow the runbook in [DEPLOYMENT.md](DEPLOYMENT.md) instead |
| `entrypoint.sh` `RUN_INIT` | Worker containers must stay `false` (hourly `--max-time` restarts); the web container must stay `true`. Don't fall back to an argv string compare — it skipped migrations on `php-fpm -F` |
| `MAX_CONSECUTIVE_CONNECTION_FAILURES` / `HOST_STANDDOWN_SECONDS` | The stand-down is a **static**, shared by every batch in the FPM child and surviving across requests — which is why it expires on a timestamp and why `resetHostStandDown()` exists for `invitations:send-pending`. A per-instance rewrite silently makes each of a 500-address send's 20 batches rediscover the same outage |
| Anything that resets `$consecutiveConnectionFailures` | A `failed` result **must** reset it alongside `sent`: a rejection aimed at one address is not evidence about the host, and counting it trips the breaker on a healthy server |
| `mail.invitation_dispatch` | Setting `queue` requires `backend-queue` running — which means `COMPOSE_PROFILES=workers`, off by default — or batches pile up in `jobs` silently. It also makes `$tries`/`$backoff`/`failed()` live — check `failed()` still only *releases* claims and never reopens a `sent` row ([JOBS.md](JOBS.md)) |
| `TestInvitation::scopeAwaitingDelivery()` | Three readers — `invitations:send-pending`, `SweepPendingInvitationsJob`, and the job's own re-query. It exists so they cannot drift; the `is_revoked` / `expires_at` clauses are what stop a cancelled-and-refunded invitation being mailed ([CONTEXT/INVITATION_CONTEXT.md](CONTEXT/INVITATION_CONTEXT.md)) |
| The `failover` mailer chain | ☠️ Never put `log` or `array` in it. Both accept every message and report success while delivering nothing, so a broken primary reads as a clean send ([THIRD_PARTY.md](THIRD_PARTY.md)) |
| **Adding a method to a queued job** | ☠️ Check the name against `InteractsWithQueue` first — `release()`, `attempts()`, `delete()`, `fail()`. A class method silently shadows the trait's with no error, and queue middleware call `$job->release($seconds)` on the handler. `SendTestInvitationEmailsJob` carried exactly this collision until `ws-404` renamed it `releaseClaim()` ([JOBS.md](JOBS.md)) |
| **Adding queue middleware to `SendTestInvitationEmailsJob`** | It is the natural next step once `mail.invitation_dispatch=queue` — and it is what would have detonated the `release()` collision above. Re-check the job's method names against the trait before adding one |

---

## Admin grids — sorting and paging (`ws-502`, on `develop` 2026-09-17)

| Change | Also check |
|---|---|
| **`components/table/TableWithGlobalFilter.js`** | ~13 pages render it. On `ws-502` it forces `disableSortRemove` whenever `useServerSorting` is set, so every server grid's header toggles asc ↔ desc only. Its sort effect emits `onSort` only for a *changed* `id:direction` (`lastEmittedSortRef`), and the optional `currentSort` prop syncs the header from the page through the same ref. Redemptions, which renders the grid twice, depends on it ([FRONTEND.md](FRONTEND.md#server-sorted-grids-ws-502)). Pinned by `TableWithGlobalFilter.test.js` |
| A list endpoint's `ORDER BY` | keep the trailing primary-key tiebreak, qualified if the query joins (`organizations.id`, `td.id`, `users.id`). SQLite tests pass without it, and MySQL pages repeat rows ([FRONTEND.md](FRONTEND.md#server-sorted-grids-ws-502)) |
| A list endpoint's sort allow-list or `$sortMap` | the SPA column `id`s that send those keys. A removed key keeps returning 200, sorted by the default instead |
| `createPaginatedCrudSlice`'s fetch reducers | `listRequestId` compared with `action.meta.requestId` is what stops an old response overwriting a newer sort — credits, `userTestsReport`, `patientTests`. It is strict, so tests load lists through the thunk, not a hand-dispatched `fulfilled` |
| `UserTestsReportService::buildTransformedTests()` | the patient drill-down **and** its Excel/PDF exports are ordered by `sortTransformedTests()` at the end of it. Filter before that call, never after ([REPORTING_CONTEXT](CONTEXT/REPORTING_CONTEXT.md) trap 7) |
| `createCrudSlice`'s `createItem` (still `push`) | any page that shows newest first must re-order itself — Restricted IPs does ([FRONTEND.md](FRONTEND.md#redux)) |
| Restricted-IP `name` / `description` rules (`ws-716`, branch `ws-716`, unmerged) | `RestrictedIpController::labelRules()` **and** `restrictedIpValidationSchema` in `services/validations.js` — two copies of one rule (name 2–100, letters + single spaces = the add-user `nameRegex`; description ≤ 255, no `<`/`>`). ⚠️ Already not identical: the SPA's `nameRegex` uses `\s` (a tab passes), the backend a literal space, so that case surfaces only as a server error under the field |

---

## Credit purchase gate (`ws-480`, on `develop` 2026-09-18)

| Change | Also check |
|---|---|
| **`pages/UserPannel/CreditPage/CreditPage.js`** | Three flags decide the whole page: `hasUnlimitedCredits` (string compare), `purchaseAllowed` (`!isImpersonating && !hasUnlimitedCredits`) and `purchaseGateResolved` (`isImpersonating \|\| creditsSettled`). `purchaseAllowed` also overrides `?tab=`, so a new tab or a new reason to block purchasing goes through those flags, not through a fresh condition per JSX block. ☠️ The gate must stay on `settled` — the `initialized \|\| !!error` it replaced pinned the page on `Loading credits…` for good on any failure without a JSON `message` ([FRONTEND.md](FRONTEND.md#credit-purchase-gate-ws-480)) |
| **`pages/UserPannel/CheckOutPage/Checkout.js`** | Its `blockedFromCheckout` is deliberately **not** the same expression — it waits for `creditsInitialized` before acting on the unlimited case, so a slow balance read cannot bounce a paying user off checkout. The `createSetupIntent()` dispatch carries a **second** condition, `creditsSettled`, without which an unlimited account opening this route directly sets up a payment method in the window before the redirect. Hiding the credits-page tab is not a guard: this route is reachable by URL and by history |
| `slices/userCredits/userCreditSlice.js` — `settled`, `initialized`, `error`, `clearedState` | ☠️ **`settled` is the "has the balance question been answered?" flag; `initialized` means a read *succeeded*.** Gates use `settled`, code that needs the number uses `initialized`. Do not re-derive either from `error`: it is cleared on every `pending`, and the thunk leaves it `undefined` for any failure without a JSON `message`. All three reset only through `clearedState()` (logout, or a `loginSuccess`/`setImpersonationUser` with a different `ownerId`); making the slice keep them across identities would show the purchase flow to an unlimited account on the first paint |
| A **new** refusal in a payment handler | Return the response; do not throw. Every one of these handlers' `catch` blocks turns an exception into a 500 carrying the message (*"Payment failed"* on the legacy pair), which reads as an outage rather than a refusal ([BILLING_CONTEXT trap 9](CONTEXT/BILLING_CONTEXT.md#9--the-unlimited-purchase-refusal-is-on-the-deprecated-surface-ws-480)) |
| A **new** "is this account unlimited?" test | Call `Credits::hasUnlimited($userId)`, added with `ws-480`'s fix. Do not write a fifth `getAvailableCredits() === 'Unlimited'` comparison — the string compare is only for code already holding that return value, and copies of a "does this grant count?" predicate drifting apart is what left a `has_expiry = 1, expiry_date = NULL` grant undeletable ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#-traps)) |
| Anything that must hold server-side on the purchase path | ☠️ **Four handlers, not one**: `PaymentController::initializePayment()` *and* `confirmPayment()` (the live path — separate requests, and only `confirm` writes the grant), plus both legacy `StripePaymentController` halves, which no SPA code calls but which are still routed. `ws-480` originally put its 422 on the legacy `createPaymentIntent()` alone, so the rule did not bind where money moves. Put a refusal ahead of `DiscountCodeService::validate()` in `confirmPayment()`, or it writes discount audit rows for a checkout that never happened. ⚠️ **`ws-451` (merged 2026-09-28) makes it five.** `PaymentController::completeFreeOrder()` writes a `SOURCE_PURCHASE` grant for $0 orders with no PaymentIntent (it records a paid $0 Stripe invoice first) ([BILLING_CONTEXT trap 10](CONTEXT/BILLING_CONTEXT.md#10-a-100-discount-code-cannot-go-through-stripe-ws-451)) |
| Pricing (`price_details`) or `DiscountCodeService::calculate()` | `ws-451`: `completeFreeOrder()` re-prices the order from `price_details` on the server and refuses it unless `final_amount` is 0 — and refuses it outright if two tiers overlap the credit count. A change to either decides whether a code grants credits for free. Keep the SPA's `MIN_CHARGE_AMOUNT` in `PaymentForm.js` equal to the `amount => min:1` rule on `api/payment/*` |
| **`components/NewUserModal.js`** — the Assigned Tests block | The at-least-one-test check must stay *before* `createUser`/`updateUser` dispatches: the backend rule lives on `POST api/user/tests/bulk-update-assignment`, which only runs after the row exists, and the modal swallows that call's rejection with `console.error`. It is also conditioned on `allTests.length > 0`, so a failed test-list load does not block account creation |

---

## Patient CSV export (PR #291 / #420, on `develop` 2026-09-29)

| Change | Also check |
|---|---|
| **`Patient::applyRegisteredTabScope()`** | One clause shared by `PatientController::index()` (the Registered tab) **and** `PatientExportService::matchingPatients()`. Any change moves the tab and the file together. This sharing is the point: the file must never list a patient the tab hides. Do not fork it back into two copies ([PATIENT_CONTEXT](CONTEXT/PATIENT_CONTEXT.md#patient-csv-export--on-develop-since-2026-09-29-pr-291--420)) |
| **`PatientNameSearch::idsMatching()` scope keys** | `require_test` is a control flag, not a filter. It is unset before the query and folded into the cache key separately. The report screens keep the default `true`; only the export passes `false` (a patient with no test must still be findable). A new flag needs the same handling, or it leaks into `array_filter($scope)` |
| *(CSV-era — superseded 2026-10-05: `PatientCsvExport` and `hasEndOfExportMarker()` are deleted, see the `PatientXlsxExport` row below; the `exportNote()` ↔ `exportScopeNote()` pairing still holds, on `PatientXlsxExport`)* **`PatientCsvExport::COLUMNS` / `exportNote()` / the `End of Export` trailer** | The SPA's `constants/patientExport.js` `exportScopeNote()` must match `exportNote()` word for word. `apis/exportPatients.js` `hasEndOfExportMarker()` matches the trailer by regex, and **a mismatch makes every export fail as "interrupted"**. `PatientExportTest` pins the header order |
| **`ValidatesPatientExportDateRange` / `shiftYears()`** | The same one-calendar-year rule lives in both repos, and both must clamp 29 Feb → 28 Feb (`addYearsNoOverflow` ↔ `shiftYears`). Changing one side makes the picker allow a range the server rejects, or the reverse. Do **not** align it with `ValidatesAuditDateRange` (31 days); the two rules are different on purpose |
| **`throttle:patient-export` or its constants** | `PATIENT_EXPORT_PER_MINUTE` and `…_WINDOW` are coupled (one audit row per limiter window). `RateLimitScopeTest` requires every `throttle:<name>` to resolve to a registered limiter |
| **`POST api/patients/export` filters / `X-Export-Timezone` / `PatientExportTracker`** (✅ on `develop` since 2026-10-05, PR #298 / #432) | Filters must stay in the **body**: a URL reaches the Nginx/LB logs and `search` is often a patient's name. The SPA's `viewerTimeZone()` / notice logic depends on the `X-Export-Timezone` header (and on `config/cors.php` exposing it). Each export appends a `patient.export_outcome` entry (`Completed` Yes/No, linked by `Export Entry ID`) from the completion callback or the once-only shutdown hook; audit rows are never edited. Changing `PatientXlsxExport::stream()` changes what counts as "finished", and a started entry with no outcome entry means "outcome unknown" (adding the event key means updating `AuditEventCatalogTest` and `AuditLogSeeder`). Backend and frontend must deploy together. See [PATIENT_CONTEXT](CONTEXT/PATIENT_CONTEXT.md#-export-review-follow-up--on-develop-since-2026-10-05-pr-298--432) |
| **`PatientXlsxExport` / `PATIENT_EXPORT_MAX_ROWS` / the export error codes** (✅ on `develop` since 2026-10-05, PR #298 / #432) | `PatientCsvExport` is replaced by `PatientXlsxExport`, built in memory then sent. **Raising the 5 000 cap** brings back the out-of-memory / 504 path (50 000 rows = 522 MB, 113 s); re-measure first. **Cell writes** must stay `setCellValueExplicit(…, TYPE_STRING)` (that is the formula-injection guard now, not `escape()`). **Temp-file cleanup** must stay registered right after `tempnam()`, before `save()`, or a fatal leaves a PHI file in `/tmp`. **Completeness** is the zip end record (`isCompleteXlsx()`), not the trailer regex: sending anything but a complete xlsx makes every export fail as "interrupted". `api.patient_export_failed` must match the SPA's `EXPORT_FAILED_MESSAGE` word for word; 422 copy is shown as sent. No backward-compatible deploy window ([PATIENT_CONTEXT](CONTEXT/PATIENT_CONTEXT.md#-update-2026-10-05-xlsx-workbook-5-000-row-cap-clear-button)) |
| **`PatientExportService::sentAtExpression()` / `completedAtExpression()`** (derived dates, ✅ on `develop` since 2026-10-09, PR #308) | Each expression feeds **both** the SELECT (`test_sent_at`, `completion_date`) and the window predicate in the join's ON clause; change one place only and `countRows()` stops matching the streamed rows. Date Test Sent for an invite test is `COALESCE(test_invitations.email_sent_at, test_invitations.created_at)` (latest send; a resend overwrites it, earlier sends survive only in the audit log; a never-started invite has no row). Completion Date for a *migrated* completed test (`patient_tests.legacy_id` set) falls back to `patient_tests.updated_at`. **That fallback is unstable:** any later write to the row (restore, backfill, status touch, manual edit) moves the date and can move the row in or out of a window, so a re-export may differ. Do not add a code path that re-saves migrated completed tests. Validate with the plan's `touched_after_migration` query ([PATIENT_CONTEXT](CONTEXT/PATIENT_CONTEXT.md)) |
| **Patient order: `PatientController::index()`'s `ORDER BY` or `PatientExportService::streamRows()`'s cursor** (✅ on `develop` since 2026-10-09, PR #310) | The Registered tab sorts `created_at DESC, id DESC` and paginates **in the browser**, so dropping the `ORDER BY` buries new patients again. The export sorts `patients.id DESC` with a **descending** keyset cursor (`id < lastId`, starting from `PHP_INT_MAX`). The sort direction and the cursor's comparison must flip **together**, or batches skip or repeat patients. Do not switch the export to a date sort without a compound `(created_at, id)` cursor. The tab and the file differ only for migrated patients with no `created_at` ([PATIENT_CONTEXT](CONTEXT/PATIENT_CONTEXT.md)) |
| **Moving `POST api/patients/export` into the `FlexibleAuthMiddleware` group** | Don't. It would expose a full PHI dump to the patient-session tiers, and `$request->user()` could be null for the audit row |
| **`AuditService::DATE_ALLOWLIST`** / the export's detail labels | Gained `date_range`. `maskValue()` redacts any date-shaped content in a patient-data row unless the detail's label, normalised (`Date Range` → `date_range`), is on this list. Renaming the label silently turns the logged range into `[REDACTED]` |

---

## Routes

| Change | Also check |
|---|---|
| Any route addition/move | re-run the generator and **diff `PUBLIC_ROUTE_AUDIT.md`** |
| Adding a literal route near a resource | ordering — `credits/{coupon-code}` is already dead because of this ([ROUTES.md](ROUTES.md#ordering-traps)). The fix used for `audit-logs/{id}` and `patients/{patient}` is a `whereNumber()` constraint on the parameter; `GET patients/export` 404s without it |
| Renaming/removing an endpoint | `CONTRACT_DRIFT.md` — the SPA may call it |
| Route caching | routes are cached at boot; a change needs a restart |

---

## Cross-repo

| Change | Repos |
|---|---|
| Response shape | backend + SPA slice/selector |
| `usertype` values | backend + `dataObjects.js` + `routeConfig.js` |
| `error_code` strings | backend middleware + `services/errorHandler.js`'s `errorCodeMap` |
| Org patient-form fields | `organizations` column + `getPatientForm()` + the SPA renderer |
| Patient `gender` values | `Patient::GENDERS` (drives both FormRequests' `in:` rule and `genderLabel()`) + `GENDER_OPTIONS` in the SPA's `testUtils.js` — two lists, one per repo, that must agree |
| Adding an SPA page | `protectedRoutes.js` + `routeConfig.js` + `USER_PANEL_WITH_HEADER` |
| Login/registration payload | backend + SPA + **the website's proxy routes** |
| The `PUT api/profile` response's `user` shape | since `ws-407` it feeds `auth.user` **and** `localStorage.auth`, not just the profile slice — dropping a key there stales out Checkout's billing pre-fill silently, and changing `usertype` there re-roles the client session ([AUTH_CONTEXT](CONTEXT/AUTH_CONTEXT.md#-traps) trap 10) |
| The phone format rule | one definition in the SPA's `src/utils/validation.js` (`normalizePhone` / `getPhoneError` / `phoneForSubmit`), consumed by checkout billing **and** Settings ▸ Profile, with no backend format rule behind either. Widening the digit cap past 15 also needs `users.phone_no` (`varchar(20)`) and `UpdateProfileRequest`'s `max:20` — the character cap, not the digit cap, is what bites first. `src/utils/validation.test.js` is the guard rail ([BILLING_CONTEXT](CONTEXT/BILLING_CONTEXT.md) trap 8) |
| A patient-field format rule | there are **two** validators behind one Add Patient screen — `formUtils.js`'s `FORMAT_VALIDATORS` (org/field-rules branch) and the inline checks in `usePatientForm.js` (edit + fallback). `ws-407` added `EMAIL_PATTERN` to the first only ([PATIENT_CONTEXT](CONTEXT/PATIENT_CONTEXT.md#-traps) trap 8) |
| ☠️ **`patient_tests.is_email_invite` is three-state since `ws-459`** (nullable, `2026_09_16_000001`) | Backend writes `true`/`false`/`null`; **`null` means the legacy record never said** (pre-2020-01-30 rows). The SPA must test `=== false`, never `!is_email_invite`, or every old migrated test is tagged **In-Office** — an assertion no row in the old database supports. Two call sites today, `PatientTestList.js` and `ResultPage.js`; any third must match ([FRONTEND.md](FRONTEND.md#migrated-records-read-differently-from-native-ones-ws-459)) |
| ☠️ **Any id shown to a customer for a migrated record** | `tests.id` / `patient_tests.id` are fresh surrogate keys — the same test is a different number in each system (legacy `9` "Waggoner CCVT" is `17` here). Show `legacy_id` (or `test_plate_id` on the result screen) with a fallback to the native id, `null` meaning "created here". Backend adds `legacy_id` to `users`, `patients`, `credits`, `tests`, `patient_tests` and `transactions`; the SPA reads it in `PatientTestList.js` and `ResultPage.js` ([FRONTEND.md](FRONTEND.md#migrated-records-read-differently-from-native-ones-ws-459)) |
| ☠️ **Any `where()` against patient / answer / invitation PII** | Those columns are **ciphertext with a random IV** since `ws-459` — no SQL comparison can match. Exact lookup goes through the keyed-md5 blind indexes (`identification`, `*_name_ident`), substring search through `PatientNameSearch` in PHP. A `unique:` rule against one silently passes everything ([DATA_MIGRATION_CONTEXT](CONTEXT/DATA_MIGRATION_CONTEXT.md)) |
| `countries` table data / `DropdownValuesController::getCountriesWithStates()` — `fix/countries-list-update`, PR #265, on `develop` 2026-09-18 | Consumed with no shared caller by `TCV-Website`'s `DistributorSignupClient.jsx` and `AuthModal.jsx`, and by `TCV-Frontend`'s `loginSlice.js` `fetchCountries` (Register, Checkout, `NewUserModal`, `OrganisationModal`, Profile/Settings, Admin tables) — fix once on the backend, it reaches all three. Neither frontend sorts the list; order is whatever the endpoint returns. ☠️ `WorldSeeder` truncates and reseeds all ~250 rows from the `nnjeim/world` package on every run, so a hand-fix to already-seeded data (e.g. a retired country name) must live in the seeder itself, not only in a migration — otherwise a fresh `migrate --seed` / `migrate:fresh --seed` silently reverts it, with the migration already marked applied ([THIRD_PARTY.md](THIRD_PARTY.md#country-and-state-reference-data-nnjeimworld)) |
| ☠️ **`compliances` / `organization_types` rows, or the `insertOrIgnore` loops in `MigrateTcvUsersAndOrganizations::runPreMigrationSetup()`** (`ws-459`, on `develop` since 2026-09-21, PR #271) | every Add Organisation dropdown, and the Static IP validation rule | These two are the **only** lookup tables written by both a seeder and a `migrate:*` command, so they are the only ones that can gain a duplicate set per run. `insertOrIgnore` did nothing until `2026_09_21_000001` added the unique indexes — keep them. ☠️ **Never renumber these rows:** `validations.js` requires `static_ip` unless `compliance_id === "1"`, so the identity of row 1 is a frontend contract; dedupe must merge onto the **lowest** id, and must repoint `organizations` **before** deleting, since neither column has an FK ([DATA_MIGRATION_CONTEXT trap 8](CONTEXT/DATA_MIGRATION_CONTEXT.md) · [ORGANIZATION_CONTEXT trap 8](CONTEXT/ORGANIZATION_CONTEXT.md)) |
| ☠️ **`users.legacy_country` / `legacy_state` and `User::$hidden`** (`ws-459`, backend PR #282 + frontend PR #414, on `develop` 2026-09-22) | The backend hides both, so login and profile responses do not carry raw legacy text. The SPA's Users grid, `NewUserModal` and `OrganisationModal` read both off the payload anyway, so as first merged those three fallbacks never rendered. ✅ The backend fix (`makeVisible()` on the two admin grids, super admin only) merged 2026-09-23 as PR #284; ⏳ the frontend half (`mapOrganisationToFormData()`, which also dropped the fields — frontend branch `ws-459-legacy-location-visible`, `c1dd22a`) is still unmerged at the 2026-09-29 sync, so `OrganisationModal` still shows nothing. Only the `UserController` / `OrganizationController` detail views show the value, via `User::displayCountry()/displayState()` + `FormatsLocationLabels`. Wiring the SPA up means `makeVisible()` on the admin payloads (`userWithType`, `edit`, organisation `index`'s `user`), never removing them from `$hidden`. Renaming a `countries` / `states` row also breaks `LegacyLocationResolver::COUNTRY_ALIASES` / `STATE_ALIASES`, which map to names, not ids ([DATA_MIGRATION_CONTEXT](CONTEXT/DATA_MIGRATION_CONTEXT.md#legacy-countrystate-resolution-ws-459-pr-282)) |

---

## Shared symbols worth grepping before you edit

```
ApiResponse::            HttpStatus::            Credits::getAvailableCredits
CreditConsume::consume   unique_test_id          parent_test_id
FlexibleAuthMiddleware   lms.status              tokenCan(
frontend_app_url         SKIP_                   result_json
Patient::GENDERS         GENDER_OPTIONS          genderLabel(
EmailContent::linkify    EmailSignature::HTML    email_template
SystemEmailDefaults     SystemEmailTemplateService    SYSTEM_TEMPLATES    linkTokens
hasTestLinkButton        lockPlaceholders        PLACEHOLDER_FORMATS
draftFromDate            date-picker-input       startOfToday
```

☠️ The last row is the **report date filter**. Its behaviour lives in `hooks/useDateRangeFilter.js`
and its field in `components/DateRangeInput.js`, both shared by `UserTests.js`, `UserTestDetail.js` and
`DiscountCode.js`. Its **styles** used to be three unscoped, conflicting `.date-picker-input` blocks in
`UserTest.scss`, `UserTestDetail.scss` and `DiscountCodeReport.scss` (CSS chunks are global, so the result
depended on which report pages were visited). ✅ Frontend PR #441 (`fix/ux-result-close-datefilter`, on
`develop` since 2026-10-09) moved them into `components/DateRangeInput.scss`, scoped to
`.date-picker-input--report`, and deleted the three blocks. Grep `date-picker-input` before you edit
either way ([FRONTEND.md](FRONTEND.md#report-date-filters-ws-455)).

---

## After the change

1. `php artisan test` — real coverage exists only for **LMS** and **credit history**
   ([TESTING.md](TESTING.md)). If your change is elsewhere, say the suite doesn't cover it rather than
   claiming it passes.
2. `composer lint` (Pint check) — and remember **CI does not fail on lint or run tests**.
3. Re-run the KB generator and diff `PUBLIC_ROUTE_AUDIT.md`, `CONTRACT_DRIFT.md` and
   `FRONTEND_ROUTE_INDEX.md` ([GUIDES/HOW_TO_REGENERATE.md](GUIDES/HOW_TO_REGENERATE.md)).
4. Hand-update only the affected KB prose. **Never regenerate the whole KB.**

---

## 2026-10-12 terminology / allowlist / super-admin credits (merged: backend PR #315 / frontend PR #445)

- `DiscountCodeService` users list flipped to allowlist: existing codes change meaning ([DISCOUNT_CONTEXT](CONTEXT/DISCOUNT_CONTEXT.md)).
- `Credits::ensureUnlimitedForSuperAdmin()` (new) + backfill migration; promotion/demotion via `UserController::update` is synced (see Review fixes below); `DELETE api/credits/{id}` still not covered ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md)).
- ☠️ `userManagementColumns.js` is shared by `Admin.js` **and** `Users.js`: removing the Manage Credits button there removed it for customers too (`Users.js` `handleAddCredits` is now dead). Any column change hits both screens ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md)).
- Audit labels "Expiry Date"/"Invitation Expiry" must stay: `AuditService` redaction allowlist matches the exact string.
- `PatientTest::statusLabel()` (new) feeds exports/PDFs; `patient_id` now optional end to end.

## Tabular User Tests report (2026-10-12, merged: backend PR #315 / frontend PR #445)

- `UserTestsReportService::TABLE_COLUMNS` keys <-> SPA `userTestsTableColumns.js` ids <-> localStorage `tcv.userTestsReport.columns`: rename/remove breaks the chooser and exports; stored ids from old versions need tolerating.
- `tableQuery()` feeds both screen and export; a filter change affects both. `UserTestsReportExport` `$columns = null` must keep the legacy 5-column output.
- `.filter-dropdown` / `.export-dropdown` styles in `UserTest.scss` are global and imported by `UserTests.js`, `UserTestDetail.js` and `DiscountCode.js`; check all three screens.
- Audit event `report.user_tests_exported` is reused for the table and history exports; `scope` is passed but **not persisted** (`ReportController.php:256-262`) — add it to `$details` if audits must tell them apart.
- Indexes regenerated 2026-10-15 (`API-083`…`085`, `API-104`).


## Protected routes, user-management authorization and email links (branch `fix/protected-routes-03nov`, 2026-11-04, unmerged)

- `SystemEmailTemplateService::render()` now runs `EmailContent::styleAnchors` after `linkify`. Anything asserting rendered email HTML byte-for-byte (`SystemEmailTemplateMailTest`) sees the added `style="color:#007bff;..."` on unstyled anchors.
- Moving a link inside an `email_template` body needs the three-edit set (seeder, `SystemEmailDefaults`, fragment migration). `2026_11_04_000001_put_email_fallback_link_on_new_line` is the model; it must run after `2026_10_28_000003`, which matches the older markup.
- `UserController` authorization lives in the controller (`canManageUser()` for `edit`/`update`, inline `isSuperAdmin()` for `index`/`store`/`destroy`/`userWithType`) and in `UserRequest::authorize()` for `users.store` only, because the same request class serves public registration. A new `users.*` route needs its own check. Tests: `tests/Feature/Users/UserEndpointAuthorizationTest.php` (Customer, Organization and Super Admin each driven with a real login token); `LegacyLocationAdminPayloadTest` was adjusted to act as a Super Admin.
- `UserController::update`: a non-Super-Admin's validated data is cut down to `SELF_EDIT_FIELDS` (so `usertype`, `account_status` and the six test-permission flags can neither be set nor reset to 0 by a profile save), `email` is not in that list (a non-admin's email change is silently ignored; `UserRequest` still validates it), and `email_verified` is always dropped (develop's rule). Only a Super Admin edit runs the permission-flag block. The SPA profile form (`Profile.js`) still PATCHes `api/users/{id}`, see [OPEN_RISKS_PROTECTED_ROUTES](OPEN_RISKS_PROTECTED_ROUTES.md).
- Frontend: `routeConfig.js` no longer grants Super Admin pages to CUSTOMER/ORGANIZATION and `AuthInit.js` sends only `SUPER_ADMIN` to `/dashboard` ([FRONTEND](FRONTEND.md)). A new role-specific page needs its path added to that role's `parentRoutes`.
- Not run: the full backend suite aborts on a duplicate `PatientExportTest::invitation()` (`tests/Feature/PatientExportTest.php:1375`). Generated indexes were not regenerated for this note.

## Review fixes (2026-10-13, merged: backend PR #315 / frontend PR #445)

- `App\Support\SpreadsheetSafe` is shared by `UserTestsReportExport` and `UserTestsDetailExport`; any new export writing user-controlled strings should use it, except explicit-string writers like `PatientXlsxExport`.
- Credits role sync: `UserController::update` <-> `Credits::ensureUnlimitedForSuperAdmin` / `revokeDefaultSuperAdminUnlimited`. Changing the grant shape (`source`, `credited_by`, `has_expiry`) changes what demotion revokes; seeder/CLI grants with `credited_by` NULL are revoked too.
- `TestEmailTemplateController`: `update` Super Admin only, `index` role-filtered; a non-admin caller of `PUT api/test-email-templates/{id}` now gets 403.
- Indexes regenerated 2026-10-15 (`API-083`…`085`, `API-104`).

## Ticket 8: Settings Profile removal & editable emails (2026-10-12, merged: backend PR #315 / frontend PR #445)

- `routeConfig.js` `/settings` children are the single switch for both the Settings submenu and route registration; the `Router.js` Super Admin redirects (`SUPER_ADMIN_SETTINGS_HOME`) must name a child the role still has. The avatar-menu "Profile" is hidden separately in `Sidebar.js` (two places) and `Header.js`.
- `GET api/test-email-templates` gained `system_templates` / `available`; the SPA dropdown is built from `available`. `SYSTEM_TEMPLATES` (controller) is the order and label source: adding a name there needs a catalogue arm in `EmailTemplatePlaceholders::catalogue()`, a `SYSTEM_LINK_LABELS` entry, a seeded row, and the mailer reading it.
- `PUT api/test-email-templates/system/{id}` is Super Admin only; keep the route **before** `/{id}`.
- `AuditedTestEmailTemplateControllerTest` now acts as `SUPER_ADMIN` (`:28`): any new test hitting `PUT test-email-templates/{id}` needs a Super Admin actor or it gets 403.
- `emailPlaceholders.js` `toEditorHtml` / `toTemplateHtml` gained an options argument; defaults keep the invitation flow identical. `RichTextEditor` `linkTokens` is the only switch for account-email mode.
- `emails/testLink.blade.php` now requires `$content`; `TestService::generateAndSendTestLink`, `TestResumeController::dispatchResumeEmail` and `OrganizationTestUrlNotification` read `SystemEmailTemplateService`. Changing `SystemEmailDefaults` affects only fresh DBs and the missing-row fallback.
- Known unrelated failure: `NormalizeLegacyBracketPlaceholdersMigrationTest` "a row already using canonical tokens is left untouched" fails with or without these changes.
- Indexes not regenerated (pending): new route, `updateSystem`, `SystemEmailTemplateService`, `SystemEmailDefaults`, `SystemEmailTemplateEditor.js`, `updateSystemEmailTemplate` thunk.


## 2026-10-28 QA fixes (uncommitted)

- `AuditEventCatalog::EVENTS`: adding a key changes `AuditEventCatalogTest` (total 70, `test_activity` 6) and needs an `AuditLogSeeder` entry; prose counts in `AUDIT_TRAIL_BACKEND_CONTEXT` are hand-maintained (`verify.php` does not check them).
- `PatientTestTransformer` (single and paired shapes) and the `resend-test-link` response now carry `last_resent_at`; the SPA reads it in `PatientTestList.js` and `patientTestSlice.js`. The invited-list item gained `last_sent_at` (`sent_at` unchanged, still `created_at`).
- `SystemEmailTemplateService::render()` now adds `{{current_year}}` for every system email; a row using that token elsewhere renders the year. `SystemEmailDefaults::ORGANIZATION_TEST_URL_BODY` is matched byte-for-byte by migration `..._000002`, so editing V1 or the new constant changes what the migration recognises.
- `EmailTemplateSeeder` password bodies are matched byte-for-byte by migration `..._000003`; change the seeder text and the migration together.
- `OrganizationTestUrlNotification` no longer has a hard-coded fallback; it depends on `SystemEmailDefaults`. `SendAfterPasswordReset` swallows mail errors (logged).
- Registration uses the `setup` broker; `verify-reset-token` checks the default broker only, so do not point a set-password link at `/reset-password/`.
- New route `POST api/password/verify-reset-token` shares the `password-reset` limiter (5/min per email+ip) with forgot/reset/verify-setup-token.
- Indexes regenerated 2026-10-28 (171 endpoints, 18 public, 161 migrations).

## WLP credit purchases webhook (WS-719, hotfix on `release/1.2.0`, branch `ws-719`, not merged)

- `POST api/webhook/wlp/add-credits-by-email` is a new **public** route (no `auth:sanctum`), guarded only by `VerifyWlpApiKey` (`X-WLP-Api-Key`). Moving it into an auth group breaks WLP; dropping the middleware lets anyone mint credits ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#wlp-credit-purchases-webhook-ws-719-hotfix-on-release120-branch-ws-719-a052b844-not-merged)).
- `SystemEmailTemplateService::render()` gained a 4th parameter, `array $omitParagraphsWhenBlank = []`. It removes the whole `<p>` holding a listed placeholder whose value is blank. The default changes nothing for existing callers; only the two WLP notifications pass it (`expiry_date`, `coupon_code`).
- `SystemEmailDefaults` has two new keys, `wlp_account_created` and `wlp_credits_added`, each seeded by its own migration (`2026_12_09_000001`, `2026_12_10_000001`). Their order in `TestEmailTemplateController::SYSTEM_TEMPLATES` is asserted by `SystemEmailTemplateTest`.
- `Credits::addCreditsToUser()` purchase rules (WS-670 expiry on `develop`) apply to WLP grants too. The WLP emails and audit read the grant's `expiry_date`, so they need no change when that rule changes.
- `WLP_API_KEY` is a new compose-allowlist variable (`docker-compose.yml`, `docker-compose-dev.yml`). Without it the endpoint returns 503.
- `WlpPurchaseEligibilityService` is the one account rule for both WLP routes (the webhook's `assertCanBuy()` and the pre-payment `check()`). Change it there, never in one route, or WLP's check and the webhook disagree and buyers are charged then refused. `WlpPurchaseEligibilityTest` asserts the two agree.
- The WLP routes use named limiters (`wlp-webhook`, `wlp-eligibility` in `AppServiceProvider`). Replacing one with a bare `throttle:N,M` turns its 429 into a 500 for JSON callers ([CREDITS_CONTEXT trap 8](CONTEXT/CREDITS_CONTEXT.md#️-traps-ws-719)).
- Indexes not regenerated (branch unmerged).
