# Error Handling

> **The single most consequential file in the repo for debugging.**
> [`app/Exceptions/Handler.php`](../../TCV-Backend/app/Exceptions/Handler.php) is bound explicitly via
> `bootstrap/app.php` → `->withBindings([ExceptionHandler::class => Handler::class])`.

## What the handler actually does

```php
public function render($request, Throwable $exception)
{
    if ($exception instanceof AuthenticationException)  return json(['success'=>false,'message'=>'Unauthenticated.'], 401);
    if ($exception instanceof ValidationException)      return json([... 'errors'=>$exception->errors()], 422);

    if ($request->expectsJson()) {                       // ← EVERYTHING else lands here
        logger()->error($exception);
        if (app()->environment('production')) return json([... 'Something went wrong…'], 500);
        return json(['success'=>false,'message'=>$exception->getMessage(),
                     'trace'=>config('app.debug') ? $exception->getTrace() : []], 500);
    }

    return parent::render($request, $exception);
}
```

Two exception types are handled. **Everything else becomes a 500.**

### The status codes that get thrown away

| Thrown | Correct status | What the client actually receives |
|---|---|---|
| `ModelNotFoundException` (`findOrFail`, `firstOrFail`) | 404 | **500** |
| `AuthorizationException` (`$this->authorize()` fails) | 403 | **500** |
| `NotFoundHttpException` (unmatched route / failed model binding) | 404 | **500** |
| `MethodNotAllowedHttpException` | 405 | **500** |
| `ThrottleRequestsException` (`throttle:10,1`) | 429 | **500** |
| any `HttpException` a package throws | its own | **500** |

⭐ Code that needs a real 404 must **return** it (`ApiResponse::error(HttpStatus::NOT_FOUND, …)`), not
`abort(404)`. `EnsureFeatureEnabled` (WS-714) does this ([MIDDLEWARE.md](MIDDLEWARE.md)).

`findOrFail` and `firstOrFail` are used throughout — `TestExecutionService`, `CreditsController`,
`PatientController`, `TestInvitationController`. **A missing record presents as a server error.**

Likewise, all ~20 `$this->authorize()` call sites (`TestController`, `TestConditionController`,
`TestSectionController`, `OrganizationController`, `CreditsController`) return **500 on denial**, not
403. That is why the SPA's error handling cannot distinguish "you may not do this" from "the server
broke".

**✅ Fixed on `develop` 2026-09-07 (`ws-402`) — `AuthorizationException` only.** `Handler.php` gains a dedicated
`instanceof AuthorizationException` branch returning `{success: false, message}` at **403**, ahead of the
generic 500 fallback. It is scoped to that one exception type — `ModelNotFoundException`,
`NotFoundHttpException` and the rest below are untouched and still surface as 500. The motivating case is
`CreditsController::destroy()`'s `$this->authorize('delete', $credits)`, which the same branch also
changes from a hard delete to a partial claw-back — see
[CONTEXT/CREDITS_CONTEXT.md](CONTEXT/CREDITS_CONTEXT.md). That method's own responses were hand-built
`response()->json()` calls on the same branch and now go through `ApiResponse` on both branches, so its
422 ("these credits have already been used") carries the `success: false` every other error shape in the
app has. This is not the "breaking change for the SPA"
the section below warns about: `src/services/errorHandler.js` already has a `case 403:` (type
`AUTHORIZATION`, a fixed "You do not have permission to perform this action." message — it discards
`error.response.data.message`), so a denial that used to fall into the generic `case 500:` "Server error"
toast now shows that friendlier one instead. An improvement, not a regression to coordinate.

### Consequences you will actually hit

- **Debugging:** a 500 in the logs means nothing on its own. Read the logged exception class before
  assuming a crash — most 500s in this app are 404s and 403s in disguise.
- **The SPA cannot branch on status.** `src/services/errorHandler.js` shows a generic popup for 500s;
  there is no way for it to render "not found" correctly.
- **Rate limiting is invisible.** A throttled `POST api/contact` returns 500, so a client cannot back off.
  ⭐ The one exception is the WS-698 enterprise enquiry limit, which returns a real **429** / **409** with an
  `error_code` (`enterprise_enquiry_limit`, `enterprise_enquiry_in_progress`) the SPA branches on — via the new
  `HttpStatus::TOO_MANY_REQUESTS` and `ApiResponse::error(..., $errorCode)`.

### The information leak
Outside `production` the response carries `$exception->getMessage()`, plus the **entire stack trace**
when `app.debug` is on. Shared dev/QA environments therefore expose internals to anyone who can reach
them. [S-12](SECURITY.md#s-12--non-production-error-responses-leak-messages-and-stack-traces).

---

## The pattern controllers use instead

Because the handler is unhelpful, controllers catch their own exceptions and return an explicit status:

```php
try {
    $result = $this->executionService->submitAnswer(…);
    return ApiResponse::success(HttpStatus::OK, 'api.answer_submit_success', […]);
} catch (\Exception $e) {
    Log::error('Error submitting answer.', ['error' => $e->getMessage()]);
    return ApiResponse::error(HttpStatus::SERVER_ERROR, 'api.answer_submit_failed');
}
```

**Follow this.** An explicit `ApiResponse::error(HttpStatus::NOT_FOUND, …)` is the only reliable way to
return a 404 from this codebase today.

☠️ But note what the pattern costs: the `catch (\Exception)` also swallows genuine bugs into a generic
`api.*_failed` message. When a feature "just returns an error", the real cause is in the log line above
the response, not in the response.

---

## Response shapes

| Source | Shape |
|---|---|
| `ApiResponse::success()` | `{success, status_code, message, data?}` |
| `ApiResponse::error()` | `{success, status_code, message, error_code?, errors?}` — `error_code` via the optional 5th argument (WS-692; e.g. `TEST_IN_PROGRESS`, `INVITATION_CANCELLED`, `TEST_COMPLETED`; WS-692 follow-up: `LMS_MANAGED_TEST`, `RESEND_COOLDOWN`, `RESEND_IN_FLIGHT`, `INVITATION_ALREADY_STARTED`; 2026-11-27: `TEST_COMPLETED` / `TEST_CANCELLED` from Resend and Revoke, and `check-validity` adds `INVITATION_NOT_FOUND`, `INVITATION_CANCELLED`, `TEST_COMPLETED`, `INVITATION_EXPIRED`) |
| `Handler` (auth) | `{success, message}` — **no `status_code`** |
| `Handler` (validation) | `{success, message, errors}` — **no `status_code`** |
| `AuthController::login()` | `{access_token, token_type, user}` or `{status, message, has_existing_token}` |
| `AuthController::isTokenValid()` | `{valid, …}` |
| `FlexibleAuthMiddleware` | `{success, message, error_type?}` |
| `LmsSessionStatusMiddleware` | `{success, message, code, current_status, allowed}` |
| `RestrictIpMiddleware` | `{success, error_code, message}` |

Eight shapes. A client cannot key on one field. The SPA copes by checking several
(`error.response?.data?.error_code`, `?.message`, `?.error_type`). **New code should use `ApiResponse`**
— do not add a ninth.

> ⚠️ **The `error_type` family is the one place "just use `ApiResponse`" is wrong.** Five responses put
> `error_type` at the **top level** — `FlexibleAuthMiddleware` (`session_expired`, `session_superseded`;
> `session_expired` also covers a session ended by an invitation **cancel**, so the taker-facing text must
> not claim a reason or duration — see [INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md#what-the-test-taker-sees-when-an-invitation-is-cancelled-mid-flow))
> and `TestResumeController` (`token_invalid`, `token_expired`, and `test_completed` on
> `tcv-backend-codefix`). `ApiResponse::error()` has no slot for it: anything extra lands under `errors`,
> so converting these moves the field to `data.errors.error_type` and silently breaks
> `ResumeTest.js:34`, which reads `payload?.error_type`. The scanner's `R-B10` flags these lines
> correctly as hand-built — but acting on it piecemeal is a regression, not a cleanup. Either extend
> `ApiResponse` with a first-class `error_type`, or leave the family alone; do not convert one member of
> it in isolation. See the `error_type` note in [FULLSTACK_MAP.md](FULLSTACK_MAP.md).

Message keys resolve through `__()` against `resources/lang/en/api.php` (78 keys). A missing key renders
as the raw key string, which is how `api.resticted` (sic) is visible in responses today.

☠️ **On a 422 the top-level `message` is always the literal `"The given data was invalid."`** —
`Handler::render()` hard-codes it and never surfaces the validator's own text. The actionable message
exists **only** in `errors[field][]`. A client that shows `data.message` on a validation failure is
showing the user nothing; read `errors` instead. That mismatch is what produced the duplicate
password-change popups fixed in ws-395 ([FRONTEND.md](FRONTEND.md) — the `skipErrorPopup` trap).

---

## If you change the handler

The obvious improvement is to let `HttpExceptionInterface` carry its own status:

```php
if ($exception instanceof HttpExceptionInterface) {
    return response()->json([...], $exception->getStatusCode());
}
```

That is a **breaking change for the SPA**, which currently treats 403/404 paths as 500s and has
work-arounds built on that. Coordinate it with `src/services/errorHandler.js` and the slices that pass
`skipErrorPopup` ([FRONTEND.md](FRONTEND.md)), and check
[CHANGE_IMPACT_GUIDE.md](CHANGE_IMPACT_GUIDE.md) first.

---

## Message changes (2026-10-12, merged: backend PR #315 / frontend PR #445)

Terminology pass changed `resources/lang/en/api.php` and controller literals ("Organization" -> "Integrated
Partner", "patient" -> "test taker"). Clients/tests matching message text must be updated; status codes unchanged.
The restricted-account login 401 is **unchanged** (`api.resticted`, `AuthController.php:125`); only the audit Reason
detail became "Account is restricted" (`:120`).

Changed strings — `api.php`: `organization_created/updated/deleted`, `patient_export_too_large` /
`too_many_patients` / `audit_failed`, `patient_no_email`, `patient_not_found` ("Test Taker not found."),
`download_not_allowed`. Controller literals: "Test Taker created/updated/deleted successfully", "An error
occurred while creating the test taker.", "Integrated Partner not found", "Integrated Partner session not found",
"No allowed tests found for integrated partner", "Prolific ID is required for this integrated partner"
(`PatientController.php:785`), "Test Taker form configuration retrieved successfully",
`TestAssignmentService.php:61` "…already exists for this test taker…".

☠️ **Dead string match:** `OrganizationPatient.js:56` tests `error?.message === 'Organization configuration not
found'` against `verifyOrganizationSignature`, whose backend returns `'Integrated Partner not found or
restricted'` (`OrganizationController.php:827`). It never matched (previously `'Organization not found or
inactive'`), and the nearest backend string is now `'Integrated Partner configuration not found'` (`:727`,
`getPatientForm`). The "Integrated Partner Not Found" popup is unreachable; users get the generic "Failed to load
integrated partner data". Match on status / `error_code`, never on text.
