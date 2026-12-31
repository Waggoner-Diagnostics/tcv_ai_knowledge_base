> **Ticket:** WS-737
> **Status:** Draft 2026-12-31, approved the same day. Merged into `develop` on 2026-12-31: TCV-Backend PR 438, TCV-Frontend PR 552. Not yet tested in a browser; QA sheet in section 8.
> **Branches:** built and tested on `develop` first, then the same changes go on a hotfix branch cut from the release branch (TCV-Backend and TCV-Frontend)
> **Constraint:** code only. No migrations, no seeding, no data edits by script.

# Organisation test takers get "Access Denied" on Print

## 1. Issue

After completing a test through an organisation (link, email invitation or resume), the result page shows **Print** but no **Download PDF**, and Print returns "Access Denied", although the organisation has both permissions enabled.

Ctrl+P works because the browser prints the page on screen without calling the server. That printout has no date.

## 2. Findings

### Root cause

The app recognises the two permissions by number. The numbers depend on when the database was seeded.

| Database | print page | download certificate |
|---|---|---|
| What the code expects | `2` | `3` |
| Seeded before 27 April 2026 (first QA database checked; not one of the databases in use) | `2` | `3` |
| Seeded after it: QA, UAT and production | `1` | `2` |

QA, UAT and production were confirmed as `1/2` by the team on 2026-12-31.

On a `1/2` database the app reads "download" (`2`) as "print" and finds no download permission (`3`).

### How it happened

| Date | Change |
|---|---|
| 24 June 2025 | Seeder creates `1` save page, `2` print page, `3` download certificate |
| 7 April 2026 | Result page hardcodes `1`, `2`, `3` (correct then) |
| 20 April 2026 | Frontend removes the Save button (`1`) |
| 27 April 2026 | Backend removes "save page"; the seeder now yields `1`, `2`. The frontend checks stay `2`, `3` |
| 4 May 2026 | Print changes from `window.print()` to fetching the PDF from the server |
| 14 August 2026 | Server-side download check added, also using `3`; Print now fails with 403 |

The seeder is not run by container startup (`entrypoint.sh` runs migrations only). It is run by hand. Infrastructure outside the repository was not checked.

### Second bug

Print fetches the same `download-pdf` endpoint, which allows only the download permission. A print-only organisation's test taker is refused even with correct numbers.

## 3. Where privileges are used

Line numbers are from `release/1.2.0`.

### Decides what a user can do (these carry the bug)

| File | What it does | Change |
|---|---|---|
| BE `app/Http/Controllers/TestController.php:559, 673-712` | Refuses the PDF to a non-staff caller unless the organisation has `3` | **Yes** |
| BE `app/Http/Controllers/OrganizationController.php:1115-1143` (`GET /api/organization/privileges`) | Returns the saved numbers to the result page | No |
| FE `src/pages/UserPannel/ResultPage/ResultPage.js:66-83, 434-464` | Shows Download (`3`), Print (`2`), or Close when neither | **Yes** |
| FE `src/apis/miscApis.js:59-62` | Keeps only `data.privileges` from the response | No |
| FE `src/redux/slices/Organisation/OrganisationSlice.js:38-40, 68, 110-118` | Stores that list | No |

The result page is the only screen I found that gates anything on a privilege.

### Stores, edits or displays the permissions (no change)

| File | What it does |
|---|---|
| BE `database/migrations/…create_organizations.php:22` | `organizations.privileges`, a JSON list of IDs |
| BE `app/Models/Organization.php:28, 44` | Fillable, cast to array |
| BE `app/Http/Requests/OrganizationRequest.php:40-41` | Validates a list of integers |
| BE `OrganizationController` `store` / `update` / `show` / `index` | Saves and returns the list |
| BE `OrganizationController.php:94, 157, 188` | Turns IDs into names for audit log entries |
| BE `DropdownValuesController.php:74` (`GET /api/dropdown/privileges`) | Feeds the checkboxes on the organisation form |
| FE `src/components/OrganisationModal.js:345-358, 689-741` | Checkboxes; drops unknown IDs on save |
| FE `src/pages/Organisation/Organisation.js:143`, `src/utils/organisationUtils.js:70`, `src/services/validations.js:41` | Form payload, mapping, validation |
| BE `app/Console/Commands/MigrateTcvUsersAndOrganizations.php:563, 2008-2035` | Legacy migration; matches by name |

### Setup and tests

- BE `database/seeders/PrivilegesTableSeeder.php` (truncates and inserts), migration `2026_04_23_135224_remove_save_page_privilege.php`, `OrganizationsSeeder.php:57`
- BE `tests/Feature/Authorization/OrganizationScopeTest.php` (asserts the ID list), `tests/Feature/Organizations/AuditedOrganizationControllerTest.php` (names in audit), `tests/Feature/Lms/LmsLaunchTest.php` (reads the privileges endpoint)
- FE `src/pages/UserPannel/ResultPage/ResultPage.test.js` (mocks the privilege list)

`Organization::privileges()` points to an `organization_privilege` table that no migration creates. Do not use it. TCV-Website has no use of these privileges.

## 4. Solution

Update the app to use the numbers the current seeder produces: **print = `1`, download = `2`**. Code only.

### Precondition: met for QA, UAT and production

The team confirmed print = `1`, download = `2` on all three (2026-12-31). Any other database used for testing, such as a local or dev one, must match too:

```sql
SELECT id, privilege FROM privileges ORDER BY id;
```

### Backend

1. Add named constants to `Privilege`: `PRINT_PAGE = 1`, `DOWNLOAD_CERTIFICATE = 2`.
2. `organizationAllowsDownload`: allow the PDF if the organisation has **either** one, so print-only works. Update the comments that mention "id 3".

### Frontend

3. `ResultPage.js:82-83`: print `'2'` becomes `'1'`, download `'3'` becomes `'2'`, as named constants.

### Tests

4. Backend: both / print only / download only / neither for the PDF request. Another organisation's result is still refused.
5. Guard test: run `PrivilegesTableSeeder` and assert each constant matches the row's name. It protects the backend constants only: it does not check the frontend's own numbers or a deployed database.
6. Frontend: the buttons for each combination; update the existing mock.

### Alternative

Looking the permissions up by name would also work on `2/3` databases, at the cost of changing the privileges response and the Redux slice. Not needed: every database in use is `1/2`.

## 5. Blast radius

### Who is affected

| Caller | Effect |
|---|---|
| Organisation test takers (link, invitation, resume, and any other flow on `/test-invitation/…`) | **Changed**, see below |
| Organisation staff and admins (logged in) | None: the server skips the check and both buttons always show |
| Test takers invited by a customer with no organisation | None: no permissions are returned, so they see only Close, before and after |
| Organisations with a redirect URL | None: the taker is redirected and sees no buttons |
| Organisation create / edit, audit log, legacy migration | None |

### What test takers see on a `1/2` database

| Saved permissions | Today | After the fix |
|---|---|---|
| Print and Download | Print fails, no Download | Both work |
| Print only | No buttons (Close) | Print works |
| Download only | Print button, fails | Download works |
| Neither | Close | Close |

Organisations will see buttons appear that have been missing. Worth telling support.

### Risks

- **Print-only takers can save the PDF:** Print opens the real PDF. Confirmed as expected behaviour (2026-12-31). Ownership checks do not change.
- **Numbers still tied to the seeder:** changing its list or order would break this again. The guard test covers the backend side.
- **Deploy order:** backend first. A new frontend on the old backend shows buttons that return 403.
- **Merging:** low. `TestController` differs between `release/1.2.0` and `develop`/`QA` only in test assignment, not in the PDF check. `ResultPage.js` is identical.

### Old saved permissions

Each organisation stores permission numbers, not names. If one was last saved while its database still used the old numbering, its numbers now mean something else:

| Saved under the old numbering | Meant then | Means now |
|---|---|---|
| `[1]` | Save page | Print |
| `[2]` | Print | Download |
| `[3]` | Download | Nothing |
| `[1, 2]` | Save page and Print | Print and Download |
| `[2, 3]` | Print and Download | Download only |

This only affects organisations saved before their database was re-seeded. Rows holding `3` are certain cases:

```sql
SELECT id, organization_name, privileges FROM organizations
WHERE JSON_CONTAINS(privileges, '3') OR JSON_CONTAINS(privileges, '"3"');
```

- **Rows found:** open the organisation in the form, re-select the correct permissions and save.
- **No rows:** probably nothing to fix, but old `[1]`, `[2]` and `[1, 2]` rows look valid and are not caught. If an organisation reports the wrong buttons, check what its form shows and correct it there.

**Result (2026-12-31, reported by the team):** no rows in production or UAT. QA not reported.

## 6. Release and verification

1. Old-number query (section 5): done for production and UAT, no rows. Run it on QA before testing there.
2. Make the change on `develop` in both repositories and run both test suites.
3. Test it from `develop` with the QA sheet in section 8.
4. Cut a hotfix branch from the release branch in each repository, apply the same tested changes, and run both test suites again.
5. Deploy the hotfix branches, backend first, then frontend. The deploy workflow takes typed branch names that default to `develop`, so enter the hotfix branch explicitly and choose `backend`, then `frontend`, not `both`.
6. Merge the hotfix back to the release branch and carry the change to `QA` and `UAT`.
7. After release, update the documents that mention privilege `2` or `3`: the knowledge base (done 2026-12-31), and `docs/02-business-context.md` and `docs/04-frontend.md`.

## 7. Not in this change

- **Completion date.** Out of scope, confirmed 2026-12-31. The PDF "Date" stays the assignment date (`patient_tests.created_at`), so the reported audit need remains unmet. A later change would not need a migration: `patient_tests.result_generated_at` is already set at completion, and the patient export uses it as "Completion Date". Migrated tests lack it and would need a fallback.
- **Print window.** Out of scope, decided 2026-12-31. Print still opens the PDF in a new window after fetching it. If a browser or a single-screen LMS blocks that window, Print does nothing and shows no message.
- **Seeder.** No change. It already produces `1` and `2` on every run.

## 8. QA testing sheet

Mark each row Pass, Fail or Blocked. On a failure, add a screenshot, the browser, the organisation name and the time.

### User types

| User type | Who they are | Result page buttons |
|---|---|---|
| **Test taker (organisation)** | Not logged in. Takes a test through an Integrated Partner's link, email invitation, resume link or LMS | **Depend on the partner's Privileges. This is what changed** |
| **Test taker (customer)** | Not logged in. Invited by a customer who is not an Integrated Partner | Close only, as before |
| **Integrated Partner** (organisation login) | Logged in, runs in-office tests | Always Print and Download PDF, as before |
| **Customer** (user login) | Logged in, runs in-office tests | Always Print and Download PDF, as before |
| **Super Admin** | Logged in, manages Integrated Partners and their Privileges | Always Print and Download PDF, as before |

### Setup

1. Confirm the backend **and** frontend fixes are both deployed. Reload the page fully before starting.
2. Ask a developer to run the two queries: privilege numbers (section 4) should show print page = `1` and download certificate = `2`; old numbers (section 5) should return no rows.
3. Prepare four Integrated Partners, each with credits, an allowed test and **no Redirect URL**. As Super Admin, set the Privileges in Integrated Partner Management:

| Partner | Print page | Download certificate |
|---|---|---|
| A | Ticked | Ticked |
| B | Ticked | Not ticked |
| C | Not ticked | Ticked |
| D | Not ticked | Not ticked |

4. Allow pop-ups for the site. Take organisation tests in a private window, so you are not logged in.

"Print works" means the result PDF opens in a new tab and the print dialog appears, with no "Access Denied". "Download works" means a PDF is saved and opens with the right test taker and result.

### Smoke test

Run first. If any row fails, stop and report it.

| ID | User type | Steps | Expected | Result |
|---|---|---|---|---|
| S1 | Test taker (organisation) | Complete a test from partner **A**'s link | Print and Download PDF show; Close does not | |
| S2 | Test taker (organisation) | On that page, click **Print** | Print works | |
| S3 | Test taker (organisation) | Click **Download PDF** | Download works | |
| S4 | Test taker (organisation) | Complete a test from partner **B**'s link, click Print | Only Print shows, and it works | |
| S5 | Test taker (organisation) | Complete a test from partner **D**'s link | Only Close shows | |
| S6 | Integrated Partner | Log in as partner **D**, complete an in-office test, click both buttons | Both show and work, although D has no privileges | |

### Full test list

**Privileges on the result page**

| ID | User type | Steps | Expected | Result |
|---|---|---|---|---|
| P1 | Test taker (organisation) | Partner **C**: complete a test by link, click Download PDF | Only Download PDF shows, and it works | |
| P2 | Test taker (organisation) | Partner **D**: click Close | The tab closes, or a message says it can be closed | |
| P3 | Test taker (organisation) | Partner **A**: reload the result page, click both buttons again | Same buttons, both work | |
| P4 | Test taker (organisation) | Partner **A**: complete a test on both eyes, switch between OD and OS, click both buttons | Both work; the PDF contains both eyes | |

**Ways into the test**

| ID | User type | Steps | Expected | Result |
|---|---|---|---|---|
| E1 | Test taker (organisation) | Partner **A**: complete a test from an email invitation, click both buttons | Both show and work | |
| E2 | Test taker (organisation) | Partner **B**: complete a test from an email invitation, click Print | Only Print shows, and it works | |
| E3 | Test taker (organisation) | Partner **A**: leave a test part-way, continue from the resume link, finish, click both buttons | Both show and work | |
| E4 | Test taker (organisation) | Partner **A**: launch from the LMS, complete the test, click both buttons | Both show and work. See the known limit below | |
| E5 | Test taker (organisation) | Partner with a Redirect URL and both privileges: complete a test | Sent to the Redirect URL; no buttons seen | |
| E6 | Test taker (customer) | Complete a test from a customer's email invitation | Only Close shows, as before | |

**Changing privileges**

| ID | User type | Steps | Expected | Result |
|---|---|---|---|---|
| C1 | Super Admin | Edit partner **D**, tick both Privileges, save, reopen | Saved and shown correctly | |
| C2 | Test taker (organisation) | After C1, complete a new test for **D** | Print and Download PDF show and work | |
| C3 | Super Admin | Untick both for **D**, save. Then complete a new test as a test taker | Only Close shows | |
| C4 | Super Admin | Create a new partner with only Print page ticked. Then complete a test as a test taker | Only Print shows, and it works | |
| C5 | Super Admin | Open the Audit Trail entries for C1, C3 and C4 | Correct privilege names are shown, not numbers | |

**Logged-in users (should be unchanged)**

| ID | User type | Steps | Expected | Result |
|---|---|---|---|---|
| L1 | Customer | Complete an in-office test, click both buttons | Both show and work | |
| L2 | Super Admin | Complete an in-office test, click both buttons | Both show and work | |
| L3 | Integrated Partner | Open a test taker's test list, click **Download Result** on a completed test | Download works | |
| L4 | Customer | Same as L3 | Download works | |

**Security (use browser developer tools, or ask a developer)**

| ID | User type | Steps | Expected | Result |
|---|---|---|---|---|
| X1 | Test taker (organisation) | Partner **D**: with the test taker's session, request `/api/test-result/{test id}/download-pdf` directly | Refused with 403 | |
| X2 | Test taker (organisation) | Partner **A**: request the same address with a test id belonging to another partner | Refused with 404 | |

**Browsers**

| ID | User type | Steps | Expected | Result |
|---|---|---|---|---|
| B1 | Test taker (organisation) | Partner **A**: repeat S1 to S3 in Chrome, Edge, Firefox and Safari | Same as S1 to S3 | |
| B2 | Test taker (organisation) | Partner **A**: repeat S1 to S3 on a phone or tablet | Buttons show with no "Access Denied". Note how the PDF opens, as this varies by device | |

### Known behaviour, not a failure of this fix

- **"Not found" on Print or Download after another test was opened in the same browser window.** A window holds one test session at a time, so the newer test replaces the older one. Use one test per private session and close all private windows in between. Logged as improvement I-9 in the [improvements log](test-email-and-account-restriction-fixes.md#improvements-log-not-in-this-release).
- **Print does nothing when pop-ups are blocked**, including in some single-screen LMS apps. Out of scope (section 7). Record it separately.
- **The PDF "Date" is the assignment date**, not the completion date. Out of scope (section 7).
- **A test taker with Print only can save the PDF** from the print tab. Confirmed as expected.

### Sign-off

| Environment | Tester | Date | Smoke | Full | Notes |
|---|---|---|---|---|---|
| QA | | | | | |
| UAT | | | | | |
| Production (smoke only) | | | | | |
