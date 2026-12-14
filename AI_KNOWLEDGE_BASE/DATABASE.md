# Database

MySQL, **55 tables**, reconstructed from 161 migrations — the indexed snapshot, taken from
`TCV-Backend@develop` at `0197fd1b` (2026-09-23 sync). The jump of 20 migrations at the 2026-09-21 sync
was almost all `ws-459`, which merged as PR #255 on 2026-09-18 and brought the legacy migration tooling and
**patient PII encryption at rest** onto `develop` — [DATA_MIGRATION_CONTEXT](CONTEXT/DATA_MIGRATION_CONTEXT.md).
The 2026-09-23 sync added five: the `ws-459` lookup dedup and `users.legacy_country/legacy_state`, plus
three `ws-401` `org_test_link` template migrations.
Full column detail: [INDEXES/DATABASE_TABLE_INDEX.md](INDEXES/DATABASE_TABLE_INDEX.md).

> **The index is a union across migrations, not a live schema.** A column added and later dropped still
> appears. `DESCRIBE` is the only authority before you write a migration.

☠️ **One of the two new tables is a phantom — `discount_code_usages` is not live** (`ws-459`).
`2026_09_10_000001_create_discount_code_usages_table` created it for a legacy redemption log
(`tcv_discount_code_usage`) that turned out not to exist, and `2026_09_18_000001_drop_unused_discount_code_usages_table`
drops it again in the same merge. It never held a row and nothing reads it — discount usage is derived
from migrated credits and transactions instead ([DISCOUNT_CONTEXT](CONTEXT/DISCOUNT_CONTEXT.md)). It is
in the index only because the index unions migrations. **`migration_progress` is the one genuinely new
live table** (`table_name` unique + `last_processed_id`), the resume cursor every `migrate:*` command
chunks against. The rest of that migration —`transactions.legacy_id` — does matter and stands.

⚠️ **`ws-459` also reshaped columns you may have cached.** `users.email` lost its unique index
(`2026_09_07_000001`) and became nullable (`2026_09_15_000001`); `patient_tests.is_email_invite` became
nullable; `legacy_id` was added to `users`, `patients`, `credits`, `tests`, `patient_tests` and
`transactions`. The patient/answer/invitation PII columns now hold **ciphertext**, with keyed-md5 blind
indexes beside them — see [What is encrypted](CONTEXT/DATA_MIGRATION_CONTEXT.md#what-is-encrypted)
before writing any `where()` against them.

## What the 55 include

| Group | Tables |
|---|---|
| Laravel plumbing | `sessions`, `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs`, `password_reset_tokens`, `personal_access_tokens` |
| Identity | `users`, `restricted_ips` |
| Test template | `tests`, `test_sections`, `test_section_plates`, `test_conditions` |
| Test instance | `patient_tests`, **`testanswers`**, `patients`, `prolific_ids` |
| Sessions & tokens | `test_sessions`, `test_invitations`, `test_resume_tokens`, `lms_sessions`, `organization_patient_sessions`, `lms_delivery_tokens` |
| Organisations | `organizations`, `organization_configs`, `organization_types`, `organization_settings_options`, `compliances`, `privileges`, `allowed_tests` |
| LMS | `lms_provider_configs`, `lms_sessions`, `lms_delivery_queue`, `lms_delivery_tokens` |
| Money | `credits`, `credit_consume`, `transactions`, `transaction_details`, `user_stripe_details`, `price_details`, `discount_codes`, `discount_code_users`, `discount_code_price_tiers` |
| Email | `email_template`, `user_email_templates`, `test_email_templates` |
| Assignment | `user_assigned_tests`, `user_hidden_tests` |
| Audit | `pricing_audit_logs`, `audit_logs` (general audit trail, on `develop` since 2026-09-09 — see SERVICES.md) |
| Migration | `migration_progress` (resume cursor for `migrate:*`, on `develop` since 2026-09-18 / `ws-459`) |
| **Historical names** | `user_emails`, `admin_settings`, `user_email_settings`, `discount_code_user` — see below |
| **Phantom** | `discount_code_usages` — created and dropped by `ws-459`; in the index, not in the database |

---

## `email_template` is now written by the API (2026-10-12, merged: backend PR #315 / frontend PR #445)

`email_template` (singular) holds six named rows: `password_reset`, `set_password`, `email_verification` (seeder) and `test_link_resent`, `test_resume_link`, `organization_test_url` (seeder + migration `2026_10_12_000002_seed_editable_system_email_templates`, defaults from `App\Support\SystemEmailDefaults`). `TestEmailTemplateController::updateSystem` updates `subject`, `body`, `updated_at` by id; `header`/`footer` are never written by the app. Rows are read by name with `status = 'enable'` (`SystemEmailTemplateService`, `ResetPasswordNotification`, `AuthController`). The Settings API (`TestEmailTemplateController::systemTemplates` / `updateSystem`) reads and writes them with **no** `status` filter. The migration skips a name that already exists, and its `down()` only deletes rows still holding the seeded body. `email_template.id` is not `test_email_templates.id`. See [INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md).


## Naming is inconsistent — know the exceptions

| Table | Why it's odd |
|---|---|
| **`testanswers`** | No underscore. Every other test table has one. `TestAnswer` declares `protected $table = 'testanswers'` explicitly. Its migration is named `create_test_answers_table.php` — **the file name lies**. |
| **`email_template`** | Singular, while `user_email_templates` and `test_email_templates` are plural. |
| **`credit_consume`** | Singular verb form; `CreditConsume` declares `protected $table = 'credit_consume'`. |
| **`credits`** | Served by **two** models, `Credits` (live) and `Credit` (near-dead) — [CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md). |
| **`lms_delivery_queue`** | Singular `queue`, while every sibling LMS table is plural. |

Never infer a table name from a model or a migration filename here. Check
[INDEXES/MODEL_INDEX.md](INDEXES/MODEL_INDEX.md) or the model's `$table`.

## Renamed tables the index still lists

`2026_04_12_180607_rename_user_emails_to_user_email_templates.php`:
```php
Schema::rename('user_emails',    'user_email_templates');
Schema::rename('admin_settings', 'test_email_templates');
```
So `user_emails`, `admin_settings` and `user_email_settings` are **former names**. They appear in the
index because their `Schema::create` migrations still exist; they do not exist in a migrated database.
`user_email_templates` and `test_email_templates` show `_altered only_` for the same reason — they were
never `create`d, they were renamed into existence.

Likewise `discount_code_user` (2025) was dropped and replaced by `discount_code_users` in
`2026_04_17_000001_rebuild_discount_codes_system.php`, which drops **all four** discount tables and
recreates them. **Only `discount_code_users` is live.**

---

## Conventions that do hold

- `id` bigint auto-increment primary key everywhere except `lms_sessions` / `lms_delivery_queue`, whose
  ids are supplied (UUID-shaped) — note `LmsSession::$fillable` includes `'id'`.
- `created_at` / `updated_at` on essentially everything — **except `countries` and `states`**, which
  come from the `nnjeim/world` package and have neither column. Both models need
  `public $timestamps = false;` or any write fails. `countries` is exactly
  `id, iso2, name, status, phone_code, iso3, region, subregion` — there is **no `code` column**, though
  `Country::$fillable` still lists one — and every optional column is NOT NULL, so a hand-built row
  (a test fixture, say) must supply `iso3`, `phone_code`, `region` and `subregion` as well.
- Foreign keys are declared on the newer tables (LMS, discounts) and **often absent on the older ones**.
  Do not rely on the DB to enforce referential integrity; the LMS subsystem does, the test subsystem
  largely does not.
- Only **four** models soft-delete: `User`, `Patient`, `DiscountCode`, `LmsProviderConfig`. A
  soft-deleted parent silently drops children from any query that joins through it —
  [PATIENT_CONTEXT trap 3](CONTEXT/PATIENT_CONTEXT.md).
  **A soft-deleted row keeps its unique keys — where a unique index still exists.** The two cases now
  diverge, so check which one you are in:
  - **`users.email` — still uniquely indexed.** The DB enforces it regardless of `deleted_at`, so a
    deleted user's address is **not** reusable. `UserRequest` validates without a
    `whereNull('deleted_at')` clause so validation agrees with the DB ([REQUESTS.md](REQUESTS.md)).
  - **`discount_codes.code` — unique index narrowed to live rows** (`ws-392`, 2026-08-27).
    ✅ **In the indexed tree** — `ws-392` is merged; both `2026_08_27_000001` and `2026_08_31_000001`
    are on `develop` at `486a5cef`.
    Deleting a code now **releases** its name. The blanket unique index became a plain index plus
    `discount_codes_code_active_unique`, unique over **live rows only**: on MySQL a virtual generated
    column `code_active` that is `NULL` whenever `deleted_at` is set, on SQLite a partial index with
    the same filter. NULLs are distinct in a unique index, so trashed rows no longer collide while two
    live rows still cannot share a code. `StoreDiscountCodeRequest` / `UpdateDiscountCodeRequest`
    carry a matching `Rule::unique(…)->whereNull('deleted_at')` — that is what turns a collision into
    a 422 rather than a 500 — and `DiscountCodeController::codeAvailable()` dropped its
    `withTrashed()`. See [DISCOUNT_CONTEXT](CONTEXT/DISCOUNT_CONTEXT.md).
- **`countries` and `states` have no `created_at`/`updated_at`.** They come from the `nnjeim/world`
  package, so `Country` and `State` set `public $timestamps = false` (2026-08-27). Writing to either
  model without that flag throws `Unknown column 'updated_at'`. Treat the whole `nnjeim/world` set as
  timestamp-less reference data.
- Money is `decimal:2` on `transactions`; `organizations.registration_fee_paid` is cast **`float`**.
  Follow the decimal, not the float.
- Booleans are usually `tinyint` cast in the model. `test_answers.answered` / `.correct` are `0`/`1`
  integers and are **summed**, not counted — see `TestExecutionService`.

---

## The tables that carry real semantics

| Table | Why it matters |
|---|---|
| `patient_tests` | `unique_test_id` (UUIDv4) is the de-facto capability for a test session; `parent_test_id` pairs OS/OD; `result_json` is a **write-once** snapshot |
| `testanswers` | One row per plate, created up-front with `answered = 0`. Progress is a `COUNT`, never a counter |
| `credits` + `credit_consume` | Balance is `SUM(grants) − SUM(spends)`. **No balance column exists** |
| `lms_sessions` | `status` is a forward-only state machine; `session_token` is a SHA-256 hash |
| `password_reset_tokens` | Shared by **two** brokers (`users`, `setup`) — one live token per email |
| `personal_access_tokens` | `abilities` decides policy outcomes ([AUTHORIZATION.md](AUTHORIZATION.md)) |
| `restricted_ips` | Read on **every** request by global middleware. `ws-716` (branch `ws-716`, unmerged; migration `2026_12_07_000001_add_name_and_description_to_restricted_ips`) adds `name` varchar(100) and `description` varchar(255), **both nullable with no backfill** — rows imported from legacy `tcv_ips` (`MigrateBaseData`) and rows added before `ws-716` have `NULL` name even though the API now requires one on add and update |

## Migration practice

- `entrypoint.sh` runs `php artisan migrate --force` on every container boot and **continues on
  failure** (it logs `❌ Migrations FAILED — continuing anyway`). A broken migration therefore yields a
  running app on a half-migrated schema. Check the boot log, not just the health check.
- There is no seeder set for reference data beyond `database/seeders`; `compliances`, `privileges`,
  `organization_types`, `organization_settings_options` and `price_details` are lookup tables that must
  be populated for the app to be usable.
- ☠️ **Lookup tables that the migration also writes need a unique index, or every run duplicates them.**
  `compliances.compliance` and `organization_types.name` are unique as of
  `2026_09_21_000001_deduplicate_organization_lookup_tables` (`ws-459`, **merged 2026-09-21**, PR #271). They are seeded *and* filled from legacy data by `migrate:tcv-users-orgs`,
  which used `insertOrIgnore` — a plain INSERT without a constraint to ignore against — so QA carried two
  of each compliance and six duplicate org types, one extra set per run
  ([DATA_MIGRATION_CONTEXT trap 8](CONTEXT/DATA_MIGRATION_CONTEXT.md)). `countries`, `states`,
  `allowed_tests` and `privileges` have no unique index either; that is safe **only** because no
  `migrate:*` command writes them. Seeder-only is the precondition — if one ever gains a migration
  writer, it needs the index first.
- ☠️ **MySQL-only SQL in a migration takes down the entire test suite, not one test.** Tests run on
  in-memory SQLite and `RefreshDatabase` re-migrates from scratch for every test, so a single
  unguarded `ALTER TABLE … MODIFY` or `CONCAT()` aborts migration and **every test errors**. This is
  not hypothetical: `2026_04_17_090859_update_source_column_comment_in_credits_table` left the suite
  100% red from **2026-04-17 to 2026-08-21** (joined in April by the `discount_codes` normalization),
  and nothing caught it because CI runs no tests ([TESTING.md](TESTING.md)). Guard raw
  driver-specific statements:

  ```php
  if (DB::getDriverName() === 'mysql') {
      DB::statement('ALTER TABLE credits MODIFY COLUMN source …');
  }
  ```

  Skipping on SQLite is correct rather than a workaround: SQLite has no column comments and does not
  enforce column types, and a one-off production data normalization has nothing to normalize in an
  empty test database. Adding such a guard to a migration that has **already run** in production is
  safe — it will not re-execute, and the MySQL path is unchanged.
- ☠️ **Never match a template migration on a verbatim fragment of stored HTML.** `ws-401`'s
  `2026_09_22_000001` / `000002` did, and they became silent no-ops wherever Quill had re-saved the
  row (`<br />` → `<p><br></p>`). They were still recorded as run, so `migrate` never retries them.
  `2026_09_22_000003` had to follow, anchored on the `{{verification_link}}` placeholder instead
  ([INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md#org_test_link-carries-the-verification-code-and-expiry-ws-401-2026-09-22)).
- **`users.legacy_country` / `users.legacy_state`** (`2026_09_22_000004`, `ws-459` PR #282) hold the
  raw legacy text behind `country_id` / `state_id`. NULL means the account was created in the new
  system. Both are in `User::$hidden`
  ([DATA_MIGRATION_CONTEXT](CONTEXT/DATA_MIGRATION_CONTEXT.md#legacy-countrystate-resolution-ws-459-pr-282)).
- **`users.enterprise_enquiry_sent_at`** (`2026_12_02_000001`, WS-698, merged — backend PR #397) — nullable timestamp, cast `datetime`.
  When the user last sent an enterprise-plan enquiry: backs the one-per-24 h limit **and** "never show the get-credits
  popup again". A column rather than a cache key so `cache:clear` on deploy cannot reset it. Written only after HubSpot
  accepts the enquiry ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#get-test-credits-popup--the-enterprise-enquiry-ws-698-2026-12-02-merged-backend-pr-397-frontend-prs-519520)).
- **WS-670 credits expiry** (merged 2026-12-10, backend PR #412) — four additive migrations: new table
  **`credit_allocations`** (`credit_consume_id` → `credit_consume` cascade, `credit_id` → `credits` cascade,
  `credits`, `ref_id` = invitation id or patient-test id) and `credits.parent_credit_id` (`2026_12_04_000001`);
  `test_invitations.credit_id` (FK → `credits`, null on delete) + `expired_at` (`2026_12_08_000001` — ⚠️ the FK add
  can lock a large `test_invitations` on MySQL); `credits.amount_paid` `decimal(10,2)` + `note` `text`, both
  `$hidden` (`2026_12_08_000002`); `credits.popup_30d_shown_at` / `popup_7d_shown_at` (`2026_12_08_000003` — **dropped again by
  `2026_12_13_000002`** in backend PR #417, frontend PR #539, merged to `develop` 2026-12-14: the popup is now once per login, tracked by the SPA). Roll back
  with the `CREDITS_BALANCE_SOURCE` flag, **not** these migrations ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#credits-expiry-ws-670-merged-2026-12-10)).
- `Schema::defaultStringLength(191)` is set in `AppServiceProvider::boot()` — a legacy MySQL index-length
  workaround. A `string` column is 191 chars unless you say otherwise.
- **Data migrations that edit seeded content must match on the old value, not overwrite.** `email_template`
  rows are hand-edited in every environment, so a blind `update()` would silently destroy a tailored
  subject or footer, and `down()` would stamp back a value the row never held. The three `ws-373`
  migrations are the reference shape:

  ```php
  $current = DB::table('email_template')->where('name', 'password_reset')->value('subject');
  if ($current !== $from) { Log::info('… left as it is', ['reason' => $current === $to ? 'already applied' : 'customised']); return; }
  ```

  They also guard with `Schema::hasTable()` / `hasColumn()` (so an empty SQLite test DB is a no-op rather
  than an error), `chunkById(100)` over `user_email_templates` because it holds one `longText` body per
  user, and bump `updated_at` so nothing keyed on it serves pre-migration markup. One of the three,
  `2026_08_31_000001_anchor_bare_link_placeholders_in_email_templates`, is deliberately **irreversible** —
  an empty `down()` with a comment saying why, which is better than a `down()` that guesses.
- ☠️ **A data migration answers to no validator, so it has to enforce their rules itself.** Nothing
  between `DB::table()->update()` and the column checks what a FormRequest would have rejected, and an
  irreversible migration has no way back once it has written. `2026_09_03_000002_normalize_legacy_bracket_placeholders_in_email_templates`
  (`ws-401` round 1, merged as PR #212) is the reference for both halves of that: it scopes the tokens it writes to the row's own template
  type (a placeholder valid for one type is a hard 422 for the other — [INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md#placeholder-validation-ws-404)),
  and it refuses a rewrite that would outgrow the column instead of letting the driver decide.
- ⚠️ **A rewrite that lengthens a string needs its own width check — the tests cannot fail on this.**
  Tests run on in-memory SQLite, which ignores `VARCHAR(n)` entirely; MySQL in strict mode throws
  `Data too long` and aborts the migration **mid-run with no transaction around it**, and `entrypoint.sh`
  serves traffic through the failure and retries the same half-applied migration on the next boot.
  Non-strict mode truncates silently, which is worse. Check `mb_strlen()` against the declared width and
  `Log::warning` the rows you skip. The widths worth knowing: `test_email_templates.test_email_subject`
  is `VARCHAR(225)`, `user_email_templates.subject` is `VARCHAR(250)` — and `UpdateUserEmailTemplateRequest`
  accepts a subject of exactly 250, so that column has no headroom at all.
- ☠️ **`->after('column')` is a MySQL-only failure the tests cannot see.** SQLite ignores `after()`, but MySQL
  rejects an `ALTER … AFTER` naming a missing column ("Unknown column") and every later migration is skipped.
  Branches make this easy: migrations run in **filename order of the ones not yet run**, so an earlier-dated
  migration on a feature branch runs *after* `develop`'s later-dated ones on a server that already has them.
  WS-670's `2026_12_11_000001` used `after('popup_7d_shown_at')`, which `develop`'s `2026_12_13_000002` drops — it
  would have stopped `migrate` on dev/QA (fixed in backend `6b5f2cba`). Column order never matters to the code:
  leave `after()` out unless the column it names is created in the same migration or is permanent.


---

## 2026-10-28 migrations (uncommitted)

- `2026_10_28_000001_add_last_resent_at_to_patient_tests_table`: nullable `timestamp` `patient_tests.last_resent_at` after
  `resend_count` (guarded by `hasColumn`; `patient_tests` now 25 columns in the index union).
- `2026_10_28_000002_restore_organization_test_url_email_structure`: data migration on `email_template`
  (`organization_test_url`), swaps body only when it equals `SystemEmailDefaults::ORGANIZATION_TEST_URL_BODY_V1`.
- `2026_10_28_000003_state_link_expiry_in_password_emails`: data migration, adds the expiry sentence to `password_reset` /
  `set_password` bodies only when they equal the seeded text.
Both data migrations leave edited rows alone and are reversible under the same rule. Migration count is now 161.
Remember the Settings email dropdown lists only emails with an `email_template` row, so a database that missed
`2026_10_12_000002` shows fewer entries ([HOW_TO_DEBUG](GUIDES/HOW_TO_DEBUG.md)).
