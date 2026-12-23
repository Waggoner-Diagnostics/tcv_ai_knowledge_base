# Business Flow

End-to-end: **account → credits → assignment → test → result → report**. Each step names the code that
owns it, so you can jump straight there.

---

## 1. Account

```
POST api/register  (PUBLIC)  → AuthController::register()
   ├─ UserRequest validates  usertype ∈ {1,2,4}, account_status ∈ {active,inactive,suspended}
   ├─ User::create(... email_verified: 'no')
   ├─ Password::broker()->createToken()  → users.password_setup_token
   └─ usertype === CUSTOMER ? assign the 'Adult Diagnostic' test (TestConstants::DEFAULT_TEST_TITLE)
```

Then one of two paths sets the password:
- **self-registered** — verify email (`POST api/verify-email-token`), then log in;
- **admin-created** — a setup link (`type=setup`, 48-hour broker) → `setOrResetPassword()` sets the
  password, marks the email verified, and fires `UserPasswordSet`.

`UserPasswordSet` → `SendAfterPasswordReset` → **if the user owns an Organization**, mails the
`OrganizationTestUrlNotification` carrying the signed Test URL.

☠️ `POST api/register` is public and accepts `usertype: 1`
([S-01](SECURITY.md#s-01--public-registration-accepts-usertype--1)).

## 2. Credits

Two sources, one ledger ([CONTEXT/CREDITS_CONTEXT.md](CONTEXT/CREDITS_CONTEXT.md)):

```
admin grant   → POST api/credits           → Credits row, source = 0 (MANUAL)   (Super Admin only + amount_paid/note, WS-670)
purchase      → POST api/payment/initialize → Stripe PaymentIntent
                POST api/payment/confirm    → Transaction + Credits row, source = 1 (PURCHASE), expires in 1 year UTC (WS-670)
$0 order      → POST api/payment/complete-free-order → same rows, amount 0, a paid $0 Stripe invoice, no PaymentIntent   (ws-451)
```

Discount codes are validated during `initialize`
([CONTEXT/DISCOUNT_CONTEXT.md](CONTEXT/DISCOUNT_CONTEXT.md)).

☠️ Credits are granted **in the `confirm` request**, not by a webhook. A browser that dies between the
charge and `confirm` leaves the customer paid and un-credited, with nothing to reconcile it
([CONTEXT/BILLING_CONTEXT.md](CONTEXT/BILLING_CONTEXT.md)).

Balance = `SUM(credits.credits) − SUM(credit_consume.credits_used)`, or the **string** `'Unlimited'`.

## 3. Assignment — three doors

| Door | Endpoint | Charges a credit | Produces |
|---|---|---|---|
| **Clinician, in the room** | `POST api/tests/assign` | ✅ at assign time | `PatientTest` + all `TestAnswer` rows |
| **Email invitation** | `POST api/test-invitations/send` | ✅ at **send** time, per address | `TestInvitation` (7-day token + code) |
| **Organisation / LMS** | `POST api/organization/verify-signature` → patient form → assign | per the org's arrangement | `LmsSession` → `PatientTest` |

`assignTest()` **skips** the deduction when the request carries a `test_invitation_id` — the invitation
already paid. That one condition is the whole double-charge guard.

For a **monocular** test, `TestAssignmentService` creates **two** `PatientTest` rows sharing a
`parent_test_id` (`OS` and `OD`); the `OD` row starts `pending` and is promoted when `OS` completes.

## 4. Taking the test

```
patient opens the link
   ├─ invitation: POST api/test-invitation/verify-code   → 2-hour TestSession
   ├─ resume:     POST api/test/resume                   → 2-hour TestSession
   └─ org:        POST api/organization/verify-signature → LmsSession (120–180 min)

GET  api/test-session/{uuid}                              → sections + progress
GET  api/test-session/{uuid}/section/{id}/plates          → unanswered plates (+1 pre-signed URL)
GET  api/test-session/{uuid}/plate/{answerId}/url         → a pre-signed URL per plate (900 s)
POST api/tests/perform  { test_answer_id, answer }        → repeat until the section ends
```

Per answer, `TestExecutionService::submitAnswer()` scores it, may **terminate the section early** (last
*N* non-demo plates all wrong), and on section completion may **skip later sections** per
`test_conditions`. Full detail in
[CONTEXT/TEST_EXECUTION_CONTEXT.md](CONTEXT/TEST_EXECUTION_CONTEXT.md).

## 5. Completion

`finalizeTestIfCompleted()` — inside a locked transaction, once no `answered = 0` rows remain:

```
status = completed · ip_address recorded
result_json = ColorVisionDiagnosisService output    ← written ONCE, never recomputed
TestInvitation.is_used = true
paired eye (if any) promoted pending → inprogress
────── transaction commits ──────
event(TestCompleted)
```

## 6. Reporting back

```
TestCompleted
  → HandleLmsNotificationOnCompletion         (auto-discovered listener)
      → LmsDeliveryService::enqueueCompletion()  → lms_delivery_queue row (idempotent)
          → ProcessLmsDeliveryJob                 → provider (webhook or Cornerstone xAPI)
              retries 30 s → 2 m → 10 m → 1 h → 6 h, then dead_letter
```

Non-LMS tests are a no-op — the listener finds no `LmsSession` and returns.

☠️ **Nothing runs the queue** in either compose file, so enqueued deliveries wait
([QUEUES.md](QUEUES.md)).

## 7. Results out

| Audience | Path |
|---|---|
| Patient / clinician on screen | `GET api/test-result/{uuid}` |
| PDF | `GET api/test-result/{uuid}/download-pdf` · `POST api/tests/result-pdf` (dompdf, reads `result_json`) |
| Admin reports | `GET api/reports/user-tests`, `/discount-codes`, `/list-patients-having-tests` + Excel exports |
| LMS | the delivery above |

## Reversal: revoking a credit

```
POST api/patient-tests/{identifier}/revoke-credit
   ├─ requires at least one test in the group to be 'inprogress'
   ├─ WS-692: refused (422 TEST_IN_PROGRESS) if the taker started and can still continue
   ├─ 2026-11-27: completed → 409 TEST_COMPLETED; already revoked → 409 TEST_CANCELLED (the page reloads)
   │          → in practice only migrated no-plates tests pass
   ├─ grants 1 credit back (source = 2, REVOKED) to the test OWNER — WS-670: via Credits::refundFor(),
   │    0 when Unlimited paid or the paying grant expired (allocations mode); response has credits_refunded/refund_reason
   ├─ every test in the group → 'abandoned'
   └─ the invitation's expires_at = now()   (the patient's link stops working)
```

Always **one** credit (at most — see WS-670 above), even for a two-row monocular pair. Credit expiry, the
balance-source flag and invitations that expire with their credits:
[CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#credits-expiry-ws-670-merged-2026-12-10).

**WS-705 rework (merged 2026-12-23, PRs #428/#550):** once an Unlimited grant is revoked, cancelling what it paid for gives 1 credit back ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#ws-705-rework-unlimited-revoke-merged-2026-12-23)).

Once a test is started, Revoke is refused (all flows), and an In-Office test left unfinished shows **Resume Test** on
the Test Taker page instead — [INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md#in-progress-tests-no-revoke--resend-resume-for-in-office--ws-692-2026-11-25).
Resend on a started Send Test / plain Test URL test mails the **same** link: its expiry is unchanged while it is valid,
and moves to 7 days from the resend once it has expired. External LMS tests cannot be resent. One minute between
resends — [INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md#resend-on-started-tests-same-link-expiry-moves-only-once-expired--ws-692-follow-up-2026-11-26).

☠️ Cancelling an *unregistered invitation* refunds `auth()->user()` instead of the invitation's owner —
[CONTEXT/INVITATION_CONTEXT.md](CONTEXT/INVITATION_CONTEXT.md).

---

## Money and credits at a glance

```
Stripe charge ──▶ transactions + transaction_details
                        │ ref_id
                        ▼
                    credits (source=1)  ──┐
admin grant     ──▶ credits (source=0)  ──┼──▶ SUM ──┐
revocation      ──▶ credits (source=2)  ──┘          ├──▶ available balance
                                                      │
invitation send ──▶ credit_consume ('test_invitation')┤
direct assign   ──▶ credit_consume ('test_completion')┘  (subtracted)
```

☠️ The two spend paths use **different `event_type` values** for the same economic event —
`TestInvitationController` records `EVENT_TEST_INVITATION`, while `TestAssignmentService` records
`EVENT_TEST_COMPLETION` even though it charges at *assign* time, not completion. Any report that filters
`credit_consume` by `event_type` will mis-attribute one of them.

There is no balance column and no ledger-closing process. Every read recomputes.
