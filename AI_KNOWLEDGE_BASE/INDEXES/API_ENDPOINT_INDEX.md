# API Endpoint Index

Every `api/*` route in TCV-Backend, with the middleware that actually executes — the group stack a
route is physically nested inside, resolved the way Laravel resolves it.

**171 endpoints.** Auth column: `auth:sanctum` = Sanctum token required · `FlexibleAuthMiddleware` = **four** accepted token kinds (see [AUTH_CONTEXT](../CONTEXT/AUTH_CONTEXT.md)) · `—` = **public**.

> Route source: `artisan route:list --json`.
> `RestrictIpMiddleware` is appended **globally** in `bootstrap/app.php` and therefore runs on every
> row below; it is omitted from the table rather than repeated 179 times.

| ID | Method | URI | Action | Middleware | Route file |
|---|---|---|---|---|---|
| `API-001` | GET|HEAD | `api/access-check` | _(closure)_ | — | — |
| `API-002` | GET|HEAD | `api/admin/lms/dead-letters` | LmsAdminController@deadLetters | `auth:sanctum` | — |
| `API-003` | POST | `api/admin/lms/dead-letters/{id}/dismiss` | LmsAdminController@dismiss | `auth:sanctum` | — |
| `API-004` | POST | `api/admin/lms/dead-letters/{id}/replay` | LmsAdminController@replay | `auth:sanctum` | — |
| `API-005` | GET|HEAD | `api/admin/lms/delivery-status` | LmsAdminController@deliveryStatus | `auth:sanctum` | — |
| `API-006` | GET|HEAD | `api/admin/lms/provider-configs` | LmsAdminController@listProviderConfigs | `auth:sanctum` | — |
| `API-007` | POST | `api/admin/lms/provider-configs` | LmsAdminController@upsertProviderConfig | `auth:sanctum` | — |
| `API-008` | POST | `api/admin/lms/provider-configs/{id}/rotate-key` | LmsAdminController@rotateSigningKey | `auth:sanctum` | — |
| `API-009` | GET|HEAD | `api/admin/lms/provider-configs/{id}/signing-key` | LmsAdminController@revealSigningKey | `auth:sanctum` | — |
| `API-010` | GET|HEAD | `api/audit-logs` | AuditLogController@index | `auth:sanctum` | — |
| `API-011` | GET|HEAD | `api/audit-logs/export` | AuditLogController@export | `auth:sanctum` | — |
| `API-012` | GET|HEAD | `api/audit-logs/people` | AuditLogController@people | `auth:sanctum` | — |
| `API-013` | GET|HEAD | `api/audit-logs/{id}` | AuditLogController@show | `auth:sanctum` | — |
| `API-014` | POST | `api/contact` | ContactController@submit | `auth:sanctum` · `throttle:10,1` | — |
| `API-015` | GET|HEAD | `api/countries-with-states` | DropdownValuesController@getCountriesWithStates | — | — |
| `API-016` | GET|HEAD | `api/credits` | CreditsController@index | `auth:sanctum` | — |
| `API-017` | POST | `api/credits` | CreditsController@store | `auth:sanctum` | — |
| `API-018` | GET|HEAD | `api/credits/coupon/{coupon_code}` | CreditsController@checkDiscountCodeValidity | `auth:sanctum` | — |
| `API-019` | DELETE | `api/credits/{credit}` | CreditsController@destroy | `auth:sanctum` | — |
| `API-020` | GET|HEAD | `api/credits/{credit}` | CreditsController@show | `auth:sanctum` | — |
| `API-021` | PUT|PATCH | `api/credits/{credit}` | CreditsController@update | `auth:sanctum` | — |
| `API-022` | GET|HEAD | `api/discount-codes` | DiscountCodeController@index | `auth:sanctum` | — |
| `API-023` | POST | `api/discount-codes` | DiscountCodeController@store | `auth:sanctum` | — |
| `API-024` | GET|HEAD | `api/discount-codes/code-available` | DiscountCodeController@codeAvailable | `auth:sanctum` | — |
| `API-025` | GET|HEAD | `api/discount-codes/form-options` | DiscountCodeController@formOptions | `auth:sanctum` | — |
| `API-026` | GET|HEAD | `api/discount-codes/stats` | DiscountCodeController@stats | `auth:sanctum` | — |
| `API-027` | POST | `api/discount-codes/validate` | DiscountCodeController@validateCode | `auth:sanctum` | — |
| `API-028` | DELETE | `api/discount-codes/{discount_code}` | DiscountCodeController@destroy | `auth:sanctum` | — |
| `API-029` | GET|HEAD | `api/discount-codes/{discount_code}` | DiscountCodeController@show | `auth:sanctum` | — |
| `API-030` | PUT|PATCH | `api/discount-codes/{discount_code}` | DiscountCodeController@update | `auth:sanctum` | — |
| `API-031` | PATCH | `api/discount-codes/{discount_code}/toggle` | DiscountCodeController@toggle | `auth:sanctum` | — |
| `API-032` | POST | `api/distributor-enquiry` | DistributorController@submit | `throttle:10,1` | — |
| `API-033` | GET|HEAD | `api/dropdown/allowed-tests` | DropdownValuesController@activeAllowedTests | `auth:sanctum` | — |
| `API-034` | GET|HEAD | `api/dropdown/compliances` | DropdownValuesController@activeCompliances | `auth:sanctum` | — |
| `API-035` | GET|HEAD | `api/dropdown/organization-settings-options` | DropdownValuesController@activeOrgSettingsOptions | `auth:sanctum` | — |
| `API-036` | GET|HEAD | `api/dropdown/organization-types` | DropdownValuesController@activeOrganizationTypes | `auth:sanctum` | — |
| `API-037` | GET|HEAD | `api/dropdown/privileges` | DropdownValuesController@activePrivileges | `auth:sanctum` | — |
| `API-038` | POST | `api/impersonate/{id}` | AuthController@impersonateUser | `auth:sanctum` | — (no SPA caller since WS-538, 2026-12-10) |
| `API-039` | POST | `api/login` | AuthController@login | `throttle:login` | — |
| `API-040` | POST | `api/logout` | AuthController@logout | `auth:sanctum` | — |
| `API-041` | POST | `api/organization/patient/default` | OrganizationPatientController@storeDefaultPatient | `FlexibleAuthMiddleware` · `LmsSessionStatusMiddleware:launched,identity_resolved` | — |
| `API-042` | POST | `api/organization/patient/prolific` | OrganizationPatientController@storeProlificPatient | `FlexibleAuthMiddleware` · `LmsSessionStatusMiddleware:launched,identity_resolved` | — |
| `API-043` | GET|HEAD | `api/organization/patientForm` | OrganizationController@getPatientForm | `FlexibleAuthMiddleware` | — |
| `API-044` | GET|HEAD | `api/organization/privileges` | OrganizationController@getOrganizationPrivileges | `FlexibleAuthMiddleware` | — |
| `API-045` | GET|HEAD | `api/organization/redirect-url` | OrganizationController@getOrganizationRedirectUrl | `FlexibleAuthMiddleware` | — |
| `API-046` | GET|HEAD | `api/organization/test` | _(closure)_ | `auth:sanctum` · `signed` | — |
| `API-047` | GET|HEAD | `api/organization/tests/default` | OrganizationController@getDefaultTests | `FlexibleAuthMiddleware` | — |
| `API-048` | POST | `api/organization/verify-signature` | OrganizationController@verifySignature | `throttle:signature-verify` | — |
| `API-049` | GET|HEAD | `api/organizations` | OrganizationController@index | `auth:sanctum` | — |
| `API-050` | POST | `api/organizations` | OrganizationController@store | `auth:sanctum` | — |
| `API-051` | POST | `api/organizations/{id}/upload-logo` | OrganizationController@uploadLogo | `auth:sanctum` | — |
| `API-052` | DELETE | `api/organizations/{organization}` | OrganizationController@destroy | `auth:sanctum` | — |
| `API-053` | GET|HEAD | `api/organizations/{organization}` | OrganizationController@show | `auth:sanctum` | — |
| `API-054` | PUT|PATCH | `api/organizations/{organization}` | OrganizationController@update | `auth:sanctum` | — |
| `API-055` | PUT | `api/password/change` | PasswordController@update | `auth:sanctum` | — |
| `API-056` | POST | `api/password/forgot` | AuthController@sendResetLinkEmail | `throttle:password-reset` | — |
| `API-057` | POST | `api/password/reset` | AuthController@setOrResetPassword | `throttle:password-reset` | — |
| `API-058` | POST | `api/password/verify-reset-token` | AuthController@verifyResetToken | `throttle:password-reset` | — |
| `API-059` | POST | `api/password/verify-setup-token` | AuthController@verifySetupToken | `throttle:password-reset` | — |
| `API-060` | POST | `api/patient-tests/{identifier}/revoke-credit` | CreditsController@revokeCredit | `auth:sanctum` | — |
| `API-061` | GET|HEAD | `api/patients` | PatientController@index | `FlexibleAuthMiddleware` | — |
| `API-062` | POST | `api/patients` | PatientController@store | `FlexibleAuthMiddleware` | — |
| `API-063` | POST | `api/patients/export` | PatientController@export | `auth:sanctum` · `throttle:patient-export` | — |
| `API-064` | GET|HEAD | `api/patients/{id}/tests` | PatientController@getPatientTests | `auth:sanctum` | — |
| `API-065` | DELETE | `api/patients/{patient}` | PatientController@destroy | `FlexibleAuthMiddleware` | — |
| `API-066` | GET|HEAD | `api/patients/{patient}` | PatientController@show | `FlexibleAuthMiddleware` | — |
| `API-067` | PUT|PATCH | `api/patients/{patient}` | PatientController@update | `FlexibleAuthMiddleware` | — |
| `API-068` | POST | `api/payment/complete-free-order` | PaymentController@completeFreeOrder | `auth:sanctum` · `throttle:free-order` | — |
| `API-069` | POST | `api/payment/confirm` | PaymentController@confirmPayment | `auth:sanctum` | — |
| `API-070` | POST | `api/payment/initialize` | PaymentController@initializePayment | `auth:sanctum` | — |
| `API-071` | GET|HEAD | `api/payment/providers` | PaymentController@getProviders | `auth:sanctum` | — |
| `API-072` | POST | `api/payment/setup-intent` | PaymentController@createSetupIntent | `auth:sanctum` | — |
| `API-073` | POST | `api/payment/webhook/{provider}` | PaymentController@handleWebhook | `auth:sanctum` | — |
| `API-074` | GET|HEAD | `api/price-details` | PriceDetailController@index | `auth:sanctum` | — |
| `API-075` | POST | `api/price-details` | PriceDetailController@store | `auth:sanctum` | — |
| `API-076` | DELETE | `api/price-details/{price_detail}` | PriceDetailController@destroy | `auth:sanctum` | — |
| `API-077` | PUT|PATCH | `api/price-details/{price_detail}` | PriceDetailController@update | `auth:sanctum` | — |
| `API-078` | GET|HEAD | `api/profile` | ProfileController@show | `auth:sanctum` | — |
| `API-079` | PUT | `api/profile` | ProfileController@update | `auth:sanctum` | — |
| `API-080` | POST | `api/register` | AuthController@register | `throttle:register` | — |
| `API-081` | GET|HEAD | `api/reports/discount-codes` | ReportController@discountCode | `auth:sanctum` | — |
| `API-082` | GET|HEAD | `api/reports/list-patients-having-tests` | ReportController@getPatientsHavingTests | `auth:sanctum` | — |
| `API-083` | GET|HEAD | `api/reports/user-tests` | ReportController@userTestsReport | `auth:sanctum` | — |
| `API-084` | GET|HEAD | `api/reports/user-tests/table` | ReportController@userTestsTable | `auth:sanctum` | — |
| `API-085` | GET|HEAD | `api/reports/user-tests/table/export` | ReportController@exportUserTestsTable | `auth:sanctum` | — |
| `API-086` | GET|HEAD | `api/reports/user-tests/test-takers/{patient}/export` | ReportController@exportTestTakerHistory | `auth:sanctum` | — |
| `API-087` | POST | `api/resend-test-link` | PatientController@resendTestLink | `auth:sanctum` | — |
| `API-088` | POST | `api/resend-verification-by-token` | AuthController@resendVerificationByToken | — | — |
| `API-089` | POST | `api/resend_email_verification_link` | AuthController@resendEmailVerificationLink | — | — |
| `API-090` | GET|HEAD | `api/reset-password/{token}` | _(closure)_ | — | — |
| `API-091` | GET|HEAD | `api/restricted-ips` | RestrictedIpController@index | `auth:sanctum` | — |
| `API-092` | POST | `api/restricted-ips` | RestrictedIpController@store | `auth:sanctum` | — |
| `API-093` | DELETE | `api/restricted-ips/{restricted_ip}` | RestrictedIpController@destroy | `auth:sanctum` | — |
| `API-094` | PUT|PATCH | `api/restricted-ips/{restricted_ip}` | RestrictedIpController@update | `auth:sanctum` | — |
| `API-095` | POST | `api/stop-impersonate/{id}` | AuthController@stopImpersonation | `auth:sanctum` | — |
| `API-096` | POST | `api/stripe/confirm-payment` | StripePaymentController@confirmPayment | `auth:sanctum` | — |
| `API-097` | POST | `api/stripe/create-payment-intent` | StripePaymentController@createPaymentIntent | `auth:sanctum` | — |
| `API-098` | GET|HEAD | `api/stripe/payment-methods` | StripePaymentController@getPaymentMethods | `auth:sanctum` | — |
| `API-099` | POST | `api/stripe/payment-methods/set-default` | StripePaymentController@setDefaultPaymentMethod | `auth:sanctum` | — |
| `API-100` | DELETE | `api/stripe/payment-methods/{payment_method_id}` | StripePaymentController@removePaymentMethod | `auth:sanctum` | — |
| `API-101` | GET|HEAD | `api/stripe/transactions` | PaymentController@getTransactions | `auth:sanctum` | — |
| `API-102` | GET|HEAD | `api/super-admin/dashboard` | SuperAdminDashboardController@index | `auth:sanctum` | — |
| `API-103` | GET|HEAD | `api/test-email-templates` | TestEmailTemplateController@index | `auth:sanctum` | — |
| `API-104` | GET|HEAD | `api/test-email-templates/placeholders/{type}` | TestEmailTemplateController@getPlaceholders | `auth:sanctum` | — |
| `API-105` | PUT | `api/test-email-templates/system/{id}` | TestEmailTemplateController@updateSystem | `auth:sanctum` | — |
| `API-106` | PUT | `api/test-email-templates/{id}` | TestEmailTemplateController@update | `auth:sanctum` | — |
| `API-107` | POST | `api/test-invitation/check-validity` | TestInvitationController@checkTokenStatus | — | — |
| `API-108` | POST | `api/test-invitation/verify-code` | TestInvitationController@verifyCode | — | — |
| `API-109` | POST | `api/test-invitations/send` | TestInvitationController@sendInvitations | `auth:sanctum` · `throttle:bulk-invitations` | — |
| `API-110` | GET|HEAD | `api/test-invitations/unregistered` | TestInvitationController@getUnregisteredInvitations | `auth:sanctum` | — |
| `API-111` | POST | `api/test-invitations/{id}/cancel` | TestInvitationController@cancelUnregisteredInvitation | `auth:sanctum` | — |
| `API-112` | POST | `api/test-invitations/{id}/resend` | TestInvitationController@resendUnregisteredInvitation | `auth:sanctum` | — |
| `API-113` | GET|HEAD | `api/test-result/{unique_test_id}` | TestController@getTestResult | `FlexibleAuthMiddleware` | — |
| `API-114` | GET|HEAD | `api/test-result/{unique_test_id}/download-pdf` | TestController@downloadTestResultPDF | `FlexibleAuthMiddleware` | — |
| `API-115` | GET|HEAD | `api/test-session/{unique_test_id}` | TestController@getTestSession | `FlexibleAuthMiddleware` | — |
| `API-116` | GET|HEAD | `api/test-session/{unique_test_id}/plate/{test_answer_id}/url` | TestController@getPlateUrl | `FlexibleAuthMiddleware` · `LmsSessionStatusMiddleware:test_assigned` · `throttle:plate-url` | — |
| `API-117` | GET|HEAD | `api/test-session/{unique_test_id}/section/{section_id}/plates` | TestController@getSectionPlates | `FlexibleAuthMiddleware` · `LmsSessionStatusMiddleware:test_assigned` | — |
| `API-118` | POST | `api/test/resume` | TestResumeController@resume | — | — |
| `API-119` | POST | `api/test/send-resume-email` | TestResumeController@sendResumeEmail | `FlexibleAuthMiddleware` · `throttle:send-resume-email` | — |
| `API-120` | GET|HEAD | `api/tests` | TestController@index | `auth:sanctum` | — |
| `API-121` | POST | `api/tests` | TestController@store | `auth:sanctum` | — |
| `API-122` | POST | `api/tests/assign` | TestController@assignTest | `FlexibleAuthMiddleware` · `LmsSessionStatusMiddleware:form_submitted` | — |
| `API-123` | POST | `api/tests/check-active` | TestController@getActiveTest | `FlexibleAuthMiddleware` · `LmsSessionStatusMiddleware:form_submitted,test_assigned` | — |
| `API-124` | POST | `api/tests/perform` | TestController@performTest | `FlexibleAuthMiddleware` · `LmsSessionStatusMiddleware:test_assigned` | — |
| `API-125` | POST | `api/tests/result-pdf` | TestController@generateTestResultPDF | `FlexibleAuthMiddleware` | — |
| `API-126` | GET|HEAD | `api/tests/{testID}/answers` | TestAnswerController@index | `auth:sanctum` | — |
| `API-127` | POST | `api/tests/{testID}/answers` | TestAnswerController@store | `auth:sanctum` | — |
| `API-128` | DELETE | `api/tests/{testID}/answers/{answer}` | TestAnswerController@destroy | `auth:sanctum` | — |
| `API-129` | GET|HEAD | `api/tests/{testID}/answers/{answer}` | TestAnswerController@show | `auth:sanctum` | — |
| `API-130` | PUT|PATCH | `api/tests/{testID}/answers/{answer}` | TestAnswerController@update | `auth:sanctum` | — |
| `API-131` | POST | `api/tests/{testID}/clone` | TestController@cloneTest | `auth:sanctum` | — |
| `API-132` | GET|HEAD | `api/tests/{testID}/conditions` | TestConditionController@index | `auth:sanctum` | — |
| `API-133` | POST | `api/tests/{testID}/conditions` | TestConditionController@store | `auth:sanctum` | — |
| `API-134` | DELETE | `api/tests/{testID}/conditions/{condition}` | TestConditionController@destroy | `auth:sanctum` | — |
| `API-135` | GET|HEAD | `api/tests/{testID}/conditions/{condition}` | TestConditionController@show | `auth:sanctum` | — |
| `API-136` | PUT|PATCH | `api/tests/{testID}/conditions/{condition}` | TestConditionController@update | `auth:sanctum` | — |
| `API-137` | GET|HEAD | `api/tests/{testID}/section/plates` | TestSectionPlateController@index | `auth:sanctum` | — |
| `API-138` | POST | `api/tests/{testID}/section/plates` | TestSectionPlateController@store | `auth:sanctum` | — |
| `API-139` | DELETE | `api/tests/{testID}/section/plates/{plate}` | TestSectionPlateController@destroy | `auth:sanctum` | — |
| `API-140` | GET|HEAD | `api/tests/{testID}/section/plates/{plate}` | TestSectionPlateController@show | `auth:sanctum` | — |
| `API-141` | PUT|PATCH | `api/tests/{testID}/section/plates/{plate}` | TestSectionPlateController@update | `auth:sanctum` | — |
| `API-142` | GET|HEAD | `api/tests/{testID}/sections` | TestSectionController@index | `auth:sanctum` | — |
| `API-143` | POST | `api/tests/{testID}/sections` | TestSectionController@store | `auth:sanctum` | — |
| `API-144` | DELETE | `api/tests/{testID}/sections/{section}` | TestSectionController@destroy | `auth:sanctum` | — |
| `API-145` | GET|HEAD | `api/tests/{testID}/sections/{section}` | TestSectionController@show | `auth:sanctum` | — |
| `API-146` | PUT|PATCH | `api/tests/{testID}/sections/{section}` | TestSectionController@update | `auth:sanctum` | — |
| `API-147` | DELETE | `api/tests/{test}` | TestController@destroy | `auth:sanctum` | — |
| `API-148` | GET|HEAD | `api/tests/{test}` | TestController@show | `auth:sanctum` | — |
| `API-149` | PUT|PATCH | `api/tests/{test}` | TestController@update | `auth:sanctum` | — |
| `API-150` | DELETE | `api/user-email-template` | UserEmailTemplateController@destroy | `auth:sanctum` | — |
| `API-151` | GET|HEAD | `api/user-email-template` | UserEmailTemplateController@show | `auth:sanctum` | — |
| `API-152` | PUT | `api/user-email-template` | UserEmailTemplateController@update | `auth:sanctum` | — |
| `API-153` | GET|HEAD | `api/user/credit-history` | PaymentController@getCreditHistory | `auth:sanctum` | — |
| `API-154` | GET|HEAD | `api/user/credits` | UserController@getUserCredits | `auth:sanctum` | — |
| `API-155` | GET|HEAD | `api/user/tests` | TestController@userIndex | `auth:sanctum` | — |
| `API-156` | GET|HEAD | `api/user/tests/all` | TestController@getActiveTestsWithAssignmentFlag | `auth:sanctum` | — |
| `API-157` | POST | `api/user/tests/bulk-update-assignment` | TestController@bulkUpdateAssignment | `auth:sanctum` | — |
| `API-158` | GET|HEAD | `api/user/tests/{id}` | TestController@show | `auth:sanctum` | — |
| `API-159` | DELETE | `api/user/tests/{id}/assign` | TestController@unassignUserTest | `auth:sanctum` | — |
| `API-160` | POST | `api/user/tests/{id}/assign` | TestController@assignUserTest | `auth:sanctum` | — |
| `API-161` | GET|HEAD | `api/users` | UserController@index | `auth:sanctum` | — |
| `API-162` | POST | `api/users` | UserController@store | `auth:sanctum` | — |
| `API-163` | PUT | `api/users/change-password` | AuthController@changePassword | `auth:sanctum` | — |
| `API-164` | GET|HEAD | `api/users/type/{usertype}` | UserController@userWithType | `auth:sanctum` | — |
| `API-165` | GET|HEAD | `api/users/{id}` | UserController@edit | `auth:sanctum` | — |
| `API-166` | DELETE | `api/users/{user}` | UserController@destroy | `auth:sanctum` | — |
| `API-167` | PUT|PATCH | `api/users/{user}` | UserController@update | `auth:sanctum` | — |
| `API-168` | GET|HEAD | `api/validate-token` | AuthController@isTokenValid | — | — |
| `API-169` | POST | `api/verify-email-token` | AuthController@verifyEmailByToken | — | — |
| `API-170` | GET|HEAD | `api/verify-email/{id}/{hash}` | AuthController@verifyEmail | `signed` | — |
| `API-171` | POST | `api/verify-password` | AuthController@verifyPassword | `auth:sanctum` | — |

## Non-`api/` routes (`routes/web.php`)

| Method | URI | Action | Middleware |
|---|---|---|---|
| GET|HEAD | `/` | _(closure)_ | — |
| GET|HEAD | `payment/callback` | StripePaymentController@paymentCallback | — |
| GET|HEAD | `sanctum/csrf-cookie` | Laravel\Sanctum\Http\Controllers\CsrfCookieController@show | — |
| GET|HEAD | `storage/{path}` | _(closure)_ | — |
| PUT | `storage/{path}` | _(closure)_ | — |
| GET|HEAD | `up` | _(closure)_ | — |
| GET|HEAD | `{prefix?}/cities` | Nnjeim\World\Http\Controllers\City\CityController@index | `throttle:60,1` · `Localization` |
| GET|HEAD | `{prefix?}/countries` | Nnjeim\World\Http\Controllers\Country\CountryController@index | `throttle:60,1` · `Localization` |
| GET|HEAD | `{prefix?}/currencies` | Nnjeim\World\Http\Controllers\Currency\CurrencyController@index | `throttle:60,1` · `Localization` |
| GET|HEAD | `{prefix?}/geolocate` | Nnjeim\World\Http\Controllers\Geolocate\GeolocateController@index | `throttle:60,1` · `Localization` · `Geolocate` |
| GET|HEAD | `{prefix?}/languages` | Nnjeim\World\Http\Controllers\Language\LanguageController@index | `throttle:60,1` · `Localization` |
| GET|HEAD | `{prefix?}/states` | Nnjeim\World\Http\Controllers\State\StateController@index | `throttle:60,1` · `Localization` |
| GET|HEAD | `{prefix?}/timezones` | Nnjeim\World\Http\Controllers\Timezone\TimezoneController@index | `throttle:60,1` · `Localization` |

---

_Generated from source by `tools/extract.php` + `tools/extract-clients.php` + `tools/render.php` on 2026-10-28. Do not hand-edit — re-run the generator._
