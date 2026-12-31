# TCV-Frontend — the React SPA

The clinician/admin portal **and** the patient test player. Served under `/app`
(`package.json` → `"homepage": "/app"`), which is why `PUBLIC_URL` shows up in path logic.

| | |
|---|---|
| Stack | React 18 · Redux Toolkit · React Router **v7** · Axios · Bootstrap 5 / React-Bootstrap · Formik + Yup · Stripe.js · Sass |
| Scale | 287 source files · ~41.0k lines · 65 top-level routes · 45 Redux slices · 18 hooks |
| Env | `REACT_APP_BASE_URL`, `REACT_APP_STRIPE_PUBLIC_KEY`, `REACT_APP_TURNSTILE_SITE_KEY`, `PUBLIC_URL` |
| Build | `react-scripts` (CRA 5) |

The repo also ships its own `CLAUDE.md`. It is accurate on stack and layout; **this KB is the authority
on cross-repo contracts, gating drift and API mismatches**, which that file does not cover.

Generated views: [INDEXES/FRONTEND_ROUTE_INDEX.md](INDEXES/FRONTEND_ROUTE_INDEX.md) ·
[INDEXES/FRONTEND_API_CALL_INDEX.md](INDEXES/FRONTEND_API_CALL_INDEX.md) ·
[INDEXES/CONTRACT_DRIFT.md](INDEXES/CONTRACT_DRIFT.md)

---

## Routing is a two-key lock

A protected page renders **only if it appears in both places**:

| File | Question it answers |
|---|---|
| `src/router/routes/protectedRoutes.js` | Does the route exist? |
| `src/constants/routeConfig.js` → `RouteConfig[role].parentRoutes` | May this role see it? |

`Router.js` intersects them at runtime:

```js
const allowedRoutes = getAllowedRoutes(userType);
protectedRoutes
  .filter(route => allowedRoutes?.parentRoutes?.includes(route.path))
  .map(route => ({ ...route, children: route.children?.filter(c =>
      allowedRoutes?.childRoutes?.[route.path]?.includes(c.tab)) }));
```

**Adding a page is a two-file change.** Register it *and* grant it. Miss the second and the page silently
never renders — no error, no 404, it is simply filtered out of the route table.

The intersection, and every place the two files disagree, is computed for you in
[INDEXES/FRONTEND_ROUTE_INDEX.md](INDEXES/FRONTEND_ROUTE_INDEX.md), which lists:
- **routes registered that no role can reach** (dead pages), and
- **paths granted in `RouteConfig` that no route defines** (dead grants).

Read that table rather than `routeConfig.js` when answering "can this role see X?".

**Current drift** (regenerated each run — check the index, not this paragraph, after any route change):

| Registered but unreachable by every role | Granted to a role but no such route exists |
|---|---|
| `/user-panel/start-test/instruction` → `InstructionPage` | `/logout` · `/profile` · `/page-categories` |
| `/user-panel/start-test/test` → `TestPage` | `/user-panel/instruction` · `/user-panel/test` · `/user-panel/result/:uniqueTestId` |

The pattern is visible in the two columns: `RouteConfig` grants `/user-panel/instruction` and
`/user-panel/test`, while `protectedRoutes.js` registers `/user-panel/start-test/instruction` and
`/user-panel/start-test/test`. **The two files disagree about the same two pages** — the parameterised
variants (`.../instruction/:uniqueTestId`, `.../test/:uniqueTestId`) are granted correctly, which is why
the flow works and the bare paths are simply dead.

### Route kinds
| Kind | File | Wrapper |
|---|---|---|
| public (21) | `publicRoutes.js` | `PublicRoute` |
| protected (42 + 10 tabs) | `protectedRoutes.js` | `ProtectedRoute`, inside `AuthLayout` or `UserPanelLayout` |
| shared (1) | `sharedRoutes.js` | `SharedRoute` |

`USER_PANEL_WITH_HEADER` in `Router.js` is a **hard-coded array of paths** that decides which protected
routes get the persistent `UserPanelLayout` (Header rendered once, children via `<Outlet>`). A new
`/user-panel/*` page must be added there too, or it renders without the header — a **third** list to keep
in sync.

Every lazy route uses `lazyWithRetry` (`src/utils/misc.js`), which reloads the page on `ChunkLoadError`
— the standard stale-chunk-after-deploy fix. Use it for new lazy imports.

---

## Auth in the client

`src/pages/AuthInit.js` runs once on mount: hydrates Redux from `localStorage.auth`, then calls
`GET api/validate-token` to confirm freshness, redirecting to `/login` if not.

`src/apis/AxiosInstance.js` attaches a token in **priority order**:

1. `sessionStorage.impersonateToken`
2. `localStorage.test_invitation_session_token` — only on `/test-invitation/*`, `/organization/*`, `/test/resume/*`
3. `localStorage.auth.token`, falling back to `localStorage.token`

⚠️ Since WS-538 (frontend PR #535, 2026-12-10) the `?impersonateToken=` query param is **ignored** — by
the interceptor and by `AuthInit.js`, whose `isSuperAdminLogin` is now just
`Boolean(sessionStorage.getItem('impersonateToken'))`. See *Login as User removed* below.

Those same three prefixes define `isPublicRoute()`, which is what stops a 401 from bouncing a patient
mid-test to `/login`. **Adding a new unauthenticated patient-facing path means adding it here too** —
otherwise the first 401 destroys the session.

☠️ **Backend Sanctum tokens live 15 minutes** ([AUTHENTICATION.md](AUTHENTICATION.md)). There is no
refresh flow. Long admin sessions get logged out; that is the backend's setting, not a client bug.

---

## Public auth pages share `AuthSplitLayout` (`ws-688` / client ref `TCV-37`, frontend PR #490)

`src/components/AuthSplitLayout.js` renders the 50/50 split (`LeftPanel` + right panel) for the public auth
pages. **Use it for any new page of this kind** instead of hand-writing `login-wrapper` / `login-right`.

- **Pages on it:** `Login`, `Register`, `ForgotPassword`, `SetPassword`, `ResetPassword`, `Verification`
  (the test-taker "Complete Verification" page). `VerifyEmail.js` has no left panel and is **not** on it.
- **Props:** `showBack` (the "Back to Website" button), `wide` (720px form column instead of 560px; Register),
  `wrapperClassName` / `rightClassName` (Register passes `register-page` / `register-right` so its own
  `register.scss` rules keep applying).
- **"Back to Website":** outlined button, chevron-left, top-right on desktop, **footer on mobile** (`order: 2`
  inside `.login-right-inner`) so the form stays vertically centred. Shown on **Login, Register, Forgot
  Password only**; deliberately *not* on Set/Reset Password or Verification (email-link flows).
- **It, the left-panel logo and the mobile logo are all plain `<a href="/">`, not `NavLink`.** The SPA is
  mounted at `/app` (`homepage: "/app"` → router `basename`), so `NavLink to="/"` would land on the SPA's own
  root. `/` is the marketing site, which only exists behind Nginx in production or the Website dev server
  (`:3001`) — on CRA alone (`:3000`) it does not resolve. `LeftPanel` takes an optional `logoHref`; other
  callers still get a plain image.
- ⚠️ **There are two logos per page, one per breakpoint.** Desktop shows `LeftPanel`'s logo; at ≤772px the
  left panel is hidden and each page's own `.logo-wrap` > `img.logo-right` (`assets/images/login-logo.png`,
  imported as `RightLogo`) shows above the form instead. That second one is markup **in each page file**, not
  in `AuthSplitLayout`, so a change to the logo (link, image, alt text) has to be made in both places — and
  in all three states of `ResetPassword` / `SetPassword`. Until frontend PR #507 (`fix/mobile-logo-link`,
  2026-11-27) the mobile logo was an unlinked `<img>`, so "logo → marketing site" worked on desktop only. It
  is now `<a href="/" className="logo-link">` with alt "Testing Color Vision home". The logged-in header
  logo (`UserPannel/Header`) is a different thing and goes to `/user-panel` on purpose.
- **Styles:** everything is under `.login-split` in `scss/login.scss`; no other page is affected.

☠️ **`body { overflow: hidden }` is global** (`styles/main.scss`), so a page can never scroll itself. On mobile
(≤772px) `.login-split` is therefore exactly `100dvh` and `.login-right` scrolls (`overflow-y: auto`). Letting
the wrapper grow to its content looks fine in a screenshot but makes tall forms (Register, or Login with
the email-verification message showing) unscrollable. The mobile breakpoint is **772px**, not 768 —
`custom.scss` hides `.left-section` at 772 and `login.scss` at 768; the layout uses 772.

Verified in a browser (no backend): desktop Register + Forgot Password; mobile Login, Forgot Password,
Register (scrolls to the bottom), Set Password "Link Expired". **Not checked:** Reset Password, Verification,
the Set Password form, tablet width (~800px), Login error states.

---

## The Patients menu password prompt is client-side only

Clicking **Patients** in the header is not a plain navigation. `handlePatientsClick`
(`src/pages/UserPannel/Header/Header.js`) opens `components/PasswordVerificationModal.js`, which POSTs
`api/verify-password` (`API-170`) through `slices/auth/passwordVerificationSlice.js`; only on a 200 does
the header navigate to `/user-panel/patients`. The navigate is deferred to the modal's `onExited` via a
`pendingNav` flag, so the route changes *after* the exit animation — move it back into `onSuccess` and
the modal unmounts mid-transition.

**Nothing else in either repo knows about this gate:**

| | |
|---|---|
| `ProtectedRoute` | never reads `state.passwordVerification` |
| `AuthController::verifyPassword()` | `Hash::check` → 200, else 422 `api.incorrect_password`. No session flag, no token ability, nothing persisted |
| every other route into the section | `RegisteredPatientsTab.js` → `/user-panel/patient-tests/:id`, `PatientTestList.js` → `/patients/edit/:id`, `AddPatient.js` and `StartTestConfirmPage.jsx` all `navigate()` straight in |
| typing the URL, back, forward | loads the page directly |

So it is a shoulder-surfing speed bump on **one click path**, not access control — and the endpoints
behind it have their own ownership gap
([S-14](SECURITY.md#s-14--patientsid-showupdatedestroy-have-no-ownership-scoping)). `isVerified` is
reset every time the modal closes, so it is a one-shot handshake between modal and header, never
session state. Do not build authorisation on it.

**ws-399** (merged into `develop` 2026-08-31) stops the prompt re-firing from
inside the section:

| Click **Patients** while… | before | ws-399 |
|---|---|---|
| outside the section (Take a Test, Credits, Contact Us, Profile) | prompt | prompt — unchanged |
| already on `/user-panel/patients` | prompt again, then a `replace: true` navigate re-renders the list | nothing happens |
| on a sub-route (`/patients/add`, `/patients/edit/:id`, `/patient-tests/:id`) | prompt again | back to the list, no prompt |

Leaving the section and returning **still** prompts. The rule is once per *entry*, not once per session;
that is deliberate, not a regression.

☠️ **`PATIENT_SECTION_PATHS` in `Header.js` is a fourth hard-coded path list**, after
`protectedRoutes.js`, `routeConfig.js` and `USER_PANEL_WITH_HEADER`. It holds two prefixes —
`/user-panel/patients` and `/user-panel/patient-tests` — matched as `=== base` or `startsWith(base + "/")`.
A new patient sub-route registered in the other three but missing here leaves the user inside the
section while the header still thinks they are outside it, and the prompt comes back.

---

## Redux

`src/redux/store.js` wires **68 reducers** across 17 slice folders. Two generic factories exist:

| Factory | File | Use |
|---|---|---|
| `createCrudSlice` | `slices/createSlice.js` | simple REST resource: `fetchItems`, `createItem`, `updateItem`, `deleteItem` |
| `createPaginatedCrudSlice` | `slices/createpaginatedslice.js` | ⭐ preferred for new paginated tables: `fetchConfig.buildRequest` / `mapResponse`, `resetList`, separate `pagination` |

Both build URLs from a `baseUrl` at runtime, which is why they show as `_scanner limit_` rows in
[CONTRACT_DRIFT.md](INDEXES/CONTRACT_DRIFT.md) — that is expected, not a finding.

☠️ **`createCrudSlice`'s `createItem` appends** (`s.list.push`), so a new row lands **last** whatever
order the page shows. Restricted IPs (`pages/Setting/RestrictedIps.js`) therefore sorts its rows by `id`
descending on every list change, so a just-added IP is the first row (`ws-502`, on `develop` 2026-09-17). Its API
(`RestrictedIpController::index()` → `RestrictedIp::all()`) is still unordered. *(`ws-716`, branch `ws-716`,
unmerged: the page also adds Name + Description inputs and columns, validates every field at once
(`abortEarly: false`) and shows each error — client or server `errors.{field}` — under its own input;
search matches IP, name or description; long labels clamp to two lines with the full text in `title`
(`.restricted-ips-page__clamp`). ⚠️ Name is required on **update** too, so editing a legacy or
pre-`ws-716` row's IP forces the admin to name it.)* Pricing, Patients,
Organisations and the admin slices share this factory, so **fix order per page, not in the factory**.

**`createPaginatedCrudSlice` drops stale list responses (`ws-502`, on `develop` 2026-09-17).** `pending` stores
`action.meta.requestId` in `listRequestId`; `fulfilled`/`rejected` return early unless their `requestId`
matches. No exceptions, the same check as `discountSlice` and `discountCodesReportSlice`. So a test has
to load a list through the thunk with a mocked `AxiosInstance` (`createpaginatedslice.test.js`'s
`loadList`). A hand-dispatched `widgets/fetchPaginated/fulfilled` is now ignored. See
[Server-sorted grids](#server-sorted-grids-ws-502).

☠️ **`deleteItem` in `createPaginatedCrudSlice` omitted `skipErrorPopup` until 2026-09-07.**
`createSlice.js` passes `{ skipErrorPopup: true }` on the request; the paginated twin did not. The
`showPopup: false` in the thunk's catch only suppresses the *handler's* popup — the Axios response
interceptor has already fired its own by then, so any component rendering its own toast showed the
message twice. Harmless while failed deletes were rare; `ws-402` makes 422 (nothing left to revoke)
and 403 (not a super admin) routine, so it became a double popup on every attempt. Both factories now
match. See the `skipErrorPopup` trap below.

☠️ **`deleteItem` throws the server's response away** — `await axiosInstance.delete(...); return id;`, in
*both* factories. Any endpoint whose delete says something worth reading (a partial outcome, a count, a
warning) is silently reduced to "it happened", and the calling component ends up hardcoding its own
success toast. Check what the endpoint actually returns before assuming a delete is all-or-nothing.

> **`ws-402` (merged 2026-09-07) fixes this in `createPaginatedCrudSlice` only.** Its `deleteItem` now returns
> `{ id, ...data }`, and because the payload is no longer the bare id, the `fulfilled` reducer takes the
> id from `a.meta.arg` (the thunk argument) to filter the row out of `state.list`. `createSlice.js` is
> untouched and still discards. The motivating case is credit revocation, where the response says how
> much was actually taken back — see [CONTEXT/CREDITS_CONTEXT.md](CONTEXT/CREDITS_CONTEXT.md). Only
> `credits/creditsSlice.js` consumes delete from the paginated factory, so the blast radius is one page;
> the other paginated slices (`reports/patientTestsSlice`, `reports/userTestsReportSlice`) are read-only.
> Covered by `src/redux/slices/createpaginatedslice.test.js`.

☠️ **Slices are not islands — `auth` listens to `profile` (`ws-407`, merged 2026-09-08).**
`loginSlice.js` imports `updateProfile` from `slices/userProfile/profileSlice.js` and handles its
`fulfilled` in `extraReducers`, merging the saved user into `auth.user` and rewriting `localStorage`.
This is the pattern to copy when one slice's write has to be visible through another (here: Settings ▸
Profile edits showing up in Checkout's billing pre-fill) — cross-slice `addCase`, not a duplicate
dispatch at the call site. Two things follow: the profile save now mutates **two** slices, and
`auth.user`'s writers are no longer greppable by `loginSlice` alone. Details and the failure modes in
[CONTEXT/AUTH_CONTEXT.md](CONTEXT/AUTH_CONTEXT.md#-traps) trap 10.

Table column definitions live one-file-per-table in `src/utils/columns/`, fed straight into `react-table`.

> **`ws-402` (merged 2026-09-07) — a column trap worth knowing.** `addCreditsColumns.js` decides whether to render
> the Delete action by mirroring `CreditsPolicy::delete()`. The policy compares `original_source === 0`
> in PHP, where `null === 0` is **false**; the column originally compared `Number(original_source) === 0`
> in JS, where `Number(null)` is **0** — so every legacy `SOURCE_REVOKED` row (the column is new and
> nullable, so all of them) got a Delete button that returned 403. Any client-side mirror of a policy has
> to reproduce its null handling, not just its value. Covered by
> `src/utils/columns/addCreditsColumns.test.js`.
>
> **A second lesson from the same file: a disabled control's tooltip is a factual claim.** The
> "Utilized" column and the disabled-Delete tooltip originally showed one merged figure, so a grant of
> 10 where the user spent 3 and an admin clawed back 7 read "10 utilized" and told the admin
> *"Already used by the user — cannot be removed."* The user used 3. The server now sends
> `used_credits` and `revoked_credits` separately and the column renders both
> (`3` · `7 revoked · 0 remaining`), with the tooltip naming whichever actually applies. If a
> column merges two quantities for a calculation, check nothing downstream is *describing* the merged
> figure to a human.

## Error handling

`src/services/errorHandler.js` is a singleton with an `errorCodeMap` keyed on the backend's
`error_code` (on `develop` only `IP_RESTRICTED`, from
[`RestrictIpMiddleware`](MIDDLEWARE.md)). The Axios response interceptor calls it automatically unless
the request passes `skipErrorPopup: true` (or a thunk passes `showPopup: false`).

**`ACCOUNT_RESTRICTED`** (2026-11-03, branch `fix/test-email-and-account-restriction`, unmerged) is the
second entry, from `RestrictAccountMiddleware`, with its text in
`POPUP_MESSAGES.ACCOUNT_RESTRICTED` (`src/constants/messages.js`). A Super Admin restricting an account
mid-session makes its next request 401 with this code; the interceptor's existing "401 with an
`error_code`" branch then clears the session, shows the message and goes to `/login` after 2.5 s. ☠️ A code
missing from `errorCodeMap` falls through to the generic 401 case, which says "Your session has expired"
— so **every new backend `error_code` on a 401 needs an entry here**, or the user is told the wrong thing.

**`ACCOUNT_DELETED`** (2026-11-04, branch `fix/account-deleted-popup`, unmerged) is the third entry, with
`POPUP_MESSAGES.ACCOUNT_DELETED` (and `ACCOUNT_DELETED_FINISH_TEST`, `ACCOUNT_RESTRICTED_FINISH_TEST`,
`ACCOUNT_ENDING_SIGN_OUT`). Before it a deleted user's bare 401 went straight to `/login` with no popup
(`handleAuthError()` writes `?sessionExpired=true`, but nothing in `src/` reads it).

**Finishing a test after the account is removed** is `src/utils/accountEnding.js`. The response interceptor
(`AxiosInstance.js`) calls `handleAccountEndingDuringTest(data, path)` first on a 401 — **before** the
`skipAuthRedirect` check, so a background poll can raise it. When the body has `test_may_finish: true` **and**
the page is a test page (`TEST_FLOW_PATH`: `/user-panel/start-test/{instruction|prepare|countdown|test|section-complete|transition|result}/:id`)
it stores `sessionStorage['tcv_account_ending']`, shows the "you can finish this test, then you'll be signed
out" popup once, **keeps the session**, and rejects the call. `ResultPage` then runs
`promptSignOutIfAccountEnding()` once the result has loaded (or its fetch failed): OK →
`signOutAndGoToLogin()`. The flag and the once-only guard are cleared by `clearAccountEnding()` on
`loginSuccess`, `logoutSuccess`, `logoutUser.fulfilled` and the interceptor's ordinary 401 sign-out, so it can
never reach a healthy later session in the same tab. The backend half is in [MIDDLEWARE.md](MIDDLEWARE.md).
- ☠️ `TEST_FLOW_PATH` is a **hard-coded copy** of the test routes in `protectedRoutes.js`; adding a test page
  means editing it.
- The popup appears on the **first flagged response**, not at the moment of deletion: test calls keep
  succeeding, so it is usually the next background credits poll (`useCreditsSync`, ~60 s). Not run in a browser.
- Tests: `utils/accountEnding.test.js` (5). The interceptor change and the new `ResultPage` effect have none.

**`sendTestResumeEmail` is silent** (same branch). `testResumeSlice.js` passes `{ skipErrorPopup: true }`:
both callers (`VerifiedDefaultUser.js`, and `AddPatient.js` on the email-invite path) fire it in
the background while the test starts, so a 404 or a `send-resume-email`
429 must not pop up over "Test Taker added successfully!". Failures are `console.warn`ed. `AddPatient`
sends it only on a **fresh** assignment. 📌 Since 2026-11-26 (WS-692 follow-up) a send no longer revokes the
previous resume link: it mails the pair's existing link (`TestLinkRenewalService::issueResumeLink()`), so a repeat
send is just a duplicate email, not a broken one. (`VerifiedDefaultUser` still sends on every submit.)
☠️ **Not from the dashboard start-test path, on purpose.** There the clinic runs the test on its own
device: the emailed link would open a second, unsupervised way into the same test (`resume()` supersedes
only test-taker `TestSession`s, not the clinic's Sanctum session), and a two-eye (`both`) assignment
returns only the left eye's `unique_test_id`. Adding it needs its own setting (plan improvement I-8).

⚠️ **The backend's SPA boot gate has no caller.** `ws-449` (backend, on `develop` since 2026-09-14) added a
public `GET api/access-check` so a blocked client could see a full "access denied" page before the login
form renders. Nothing in `TCV-Frontend/src` on `develop` — or on the local frontend `ws-449` branch, which
has no commits beyond `develop` — calls it (verified 2026-09-17). A restricted client still sees the app
until its first API call returns `IP_RESTRICTED`.

☠️ It classifies into `NETWORK / VALIDATION / AUTHENTICATION / AUTHORIZATION / PAYMENT / SERVER / UNKNOWN`
— but the backend collapses 403 and 404 into **500** ([ERROR_HANDLING.md](ERROR_HANDLING.md)), so the
`AUTHORIZATION` branch is largely unreachable in practice. Do not add client logic that depends on
receiving a 403.

### ☠️ A popup button can run twice — use `useConfirmPopup` (WS-699 follow-up, 2026-11-24)

`showPopup` buttons stay clickable for the ~200 ms the modal fades out, so a double-click on **Confirm** used to run the
action twice. Two layers now: `showPopup` runs each popup's button once (a `useRef` flag — a local `let` inside
`PopupComponent` is reset by the closing re-render), and `src/hooks/useConfirmPopup.js` gives pages `ask(content, onConfirm)`
(one open popup, `onConfirm` through a running-guard) and `guard(fn)`. Wording for the pre-test popups lives in
`src/utils/confirmChanges.jsx`. Full flow table and the expiry rule: [INVITATION_CONTEXT.md](CONTEXT/INVITATION_CONTEXT.md#confirm-changes--start-test-popups--ws-699-follow-up-2026-11-24).

### Disabled actions with a reason — `DisabledActionButton` (WS-692, 2026-11-25)

`src/components/DisabledActionButton.js` renders an action that is shown but unavailable: `aria-disabled="true"` (not
`disabled`, so it stays focusable), the reason as a tooltip on hover and keyboard focus (`aria-describedby`), Esc closes
it, touch screens get helper text. Use it instead of hiding a button when the user should learn *why* they cannot act.
First used for Revoke / Resend on started tests (`PatientTestList.js`), with the messages in
`src/utils/testActionAvailability.js`. Rule and flags: [INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md#in-progress-tests-no-revoke--resend-resume-for-in-office--ws-692-2026-11-25).

### ☠️ Two popups for one error — the `skipErrorPopup` trap

`showPopup` is **not** a singleton. Every call appends a new `div.popup-container` to `document.body`
and mounts its own React root (`src/components/showPopup.js`); nothing dedupes them. A slice that both
lets the interceptor fire **and** popups its own rejected state therefore stacks **two modals** for one
response. The later call renders on top, so the user dismisses them in reverse order — which is why the
generic one is seen first and the useful one second.

Tell the two apart by **title**, which is unique to each source:

| Title | Written by |
|---|---|
| `Validation Error` · `Server Error` · `Network Error` · `Access Denied` … | `errorHandler.getErrorTitle()` — the **interceptor** |
| anything else (`Error`, `Password Changed`, …) | the component's own `showPopup` call |

Fixed for password change in **ws-395** (merged into `develop` 2026-09-07). A 422
from `PUT api/password/change` raised both `Validation Error — "…has appeared in a data leak…"`
(interceptor, flattening `errors`) and `Error — "The given data was invalid."` (the slice echoing the
backend's useless top-level `message`, see [ERROR_HANDLING.md](ERROR_HANDLING.md)). **Copy this fix:**

1. pass `skipErrorPopup: true` on the request, **and**
2. route `response.data.errors` into a separate `fieldErrors` slice key, leaving `error` **null**
   whenever field errors exist — so the popup fires only when there is nothing to attach to a field.

`passwordChangeSlice.js` + `ChangePasswordPage.js` then render `fieldErrors` inline under the offending
input. Doing only step 1 leaves the generic popup; only step 2 leaves the interceptor's.

☠️ **The same shape is still live on the Profile tab.** `slices/userProfile/profileSlice.js` passes no
`skipErrorPopup` while `ProfilePage.js` popups from its own `catch`, so a 422 on profile save still
double-fires. Not yet fixed.

---

## The credit balance is polled, not pushed

The header's credit counter is the only piece of Redux state that can be invalidated by **someone
else's session** — a Super Admin grants or revokes credits from their own login, and the affected
user's tab has no idea. `Header` mounts once inside `UserPanelLayout`, so before **ws-397** the balance
was fetched a single time per page load and stayed stale until a manual refresh.

☠️ **There is no push transport in this stack, and adding one is not a small change.** The backend has
no `config/broadcasting.php` and no Pusher/Reverb dependency; the SPA has no socket, Echo or
`EventSource`. Do not go looking for a channel to subscribe to — refreshing means re-fetching.

`src/hooks/useCreditsSync.js` (ws-397, merged into `develop` 2026-08-31) owns the
re-fetching. `Header.js` is its only caller: `useCreditsSync(Boolean(user))`. Four triggers:

| Trigger | Call | Throttled? |
|---|---|---|
| mount | `fetchUserCredits({ background: false })` | no — guarded by a `didInitialFetch` ref |
| `location.pathname` change | `{ background: true }` | 5 s (`MIN_REFRESH_GAP_MS`) |
| `window` focus · `visibilitychange` → visible | `{ background: true }` | 5 s |
| `setInterval` 60 s, only while `visibilityState === "visible"` | `{ background: true }` | 5 s |

So "immediately" in the ticket means **instantly on navigation or tab focus, and within 60 s otherwise**.
It is not real time; do not describe it as such in release notes.

`background: true` lands in `action.meta.arg` and is read by `fetchUserCredits.pending` in
`slices/userCredits/userCreditSlice.js`, which skips flipping `loading` so the header keeps showing the
last known number instead of its `—` placeholder while the poll is in flight.

**`initialized` latches true for as long as one identity holds the tab.** `loading` therefore goes true
**once per page load** — the first non-background fetch. Every consumer of `state.userCredits.loading`
(the header's `—`, `HomePage/Home.js`, `CreditPage/CreditPage.js`, `Setting/Profile.js`) shows its
placeholder only on that first fetch and never again. A spinner that "stopped working" here is this,
not a broken request.

📌 **Corrected 2026-09-17.** This page used to say `initialized` is never reset and that nothing clears
the credits slice on logout. Both stopped being true on 2026-08-31, in `ws-397`'s own follow-ups
(`400cf66`, on `develop`): `clearedState()` rebuilds the slice from `initialState` — `initialized` back
to `false` included — on `logoutSuccess`, and on `loginSuccess`/`setImpersonationUser` whenever the
payload's user id differs from the stored `ownerId` (first sight of an owner is adopted without
clearing, because auth hydrates from `localStorage` before the Header's first fetch resolves). So
logging out and back in as a **different user in the same tab** does show the placeholder and does not
show the previous user's balance. `ws-480`'s purchase gate depends on exactly that reset — it treats
`settled` (added on that branch, reset the same way) as "this user's balance question has been answered"
([Credit purchase gate](#credit-purchase-gate-ws-480)). Any field added to this slice that a gate
will read has to go in `initialState`, or `clearedState()` will not clear it and it will leak across
identities.

☠️ **The effect order inside the hook is load-bearing.** The mount effect is declared *before* the
`location.pathname` effect, and both run on mount; the mount effect stamps `lastFetchedAt`, so the 5 s
throttle swallows the route effect's duplicate. Reorder them and every mount fires two requests.

Each poll is `GET api/user/credits` → `UserController::getUserCredits()` → `Credits::getAvailableCredits()`,
which is **two aggregate `SUM` queries with no balance column and no cache**
([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md)). Budget one such pair per open tab per minute before
shortening `POLL_INTERVAL_MS`.

The hook does not replace the other refresh points, which are still separate and still needed —
`PatientTestList.js`, `InvitedPatientsTab.js`, `PaymentStatus/PaymentStatus.js` and `Setting/Profile.js`
each dispatch `fetchUserCredits()` with **no argument** (i.e. foreground), and
`sendTestInvitation.fulfilled` / `assignTest.fulfilled` write the backend's `credits_remaining` straight
into the slice without any request at all.

---

## Patient export (PR #420, on `develop` 2026-09-29)

> ✅ **Follow-up `ui/refine-export-patient-modal` merged 2026-10-05 (PR #432)** — the two notes below are the current `develop` behaviour and **supersede the table and the "three strings" note further down**, which describe the 2026-09-29 CSV/GET version. It changes this section: `exportPatients.js` becomes a `POST` body with an abort `signal`, a one-export-at-a-time guard, timezone omission/notice and a 429 "try again in N seconds" message; `ExportPatientModal.js` blocks Esc/backdrop/X while exporting, keeps Cancel enabled (it aborts), shows a wait note and a UTC hint; the picker adopts the shared outlined `DateRangeInput` (`allowTyping`, `aria-required`) with an `aria-hidden` asterisk. Details and traps: [PATIENT_CONTEXT](CONTEXT/PATIENT_CONTEXT.md#-export-review-follow-up--on-develop-since-2026-10-05-pr-298--432).
>
> ✅ **Then `80e6de7` (2026-10-05, same PR):** the download is an **XLSX** (`isCompleteXlsx()` checks the zip end record; the `End of Export` regex is gone; `EXPORT_FAILED_MESSAGE`, `EXPORT_TIMED_OUT_MESSAGE` for 502/503/504); a slow-export note after 15 s; the picker's "today" is always the local date; `DateRangeInput` gets an `onClear` / `clearLabel` clear button (`allowTyping` only, so the report screens are unchanged); and the Export, Password Verification and Send Test modals share `src/styles/components/UserPanelModal.scss` (`user-panel-modal`). Needs backend `f361256d` or later. [PATIENT_CONTEXT](CONTEXT/PATIENT_CONTEXT.md#-update-2026-10-05-xlsx-workbook-5-000-row-cap-clear-button).

**Patients ▸ Registered ▸ Export Patients** now asks the server for the CSV. The deleted
`components/ExportPatients.js` used to build one in the browser from `filteredPatients`. Backend
behaviour and the full trap list are in
[PATIENT_CONTEXT](CONTEXT/PATIENT_CONTEXT.md#patient-csv-export--on-develop-since-2026-09-29-pr-291--420).

| File | Role |
|---|---|
| `pages/UserPannel/PatientPage/PatientPage.js` | Owns `showExportModal` and the tab's current quick filter (`onExportScopeChange({count, filter})`, a stable `useCallback`). The button is disabled when the tab lists 0 rows. Hidden in the start-test flow |
| `PatientPage/RegisteredPatientsTab.js` | Sets `exportFnRef.current = ({from, to}) => …`. It sends **parameters, not rows**: `search` when there is one, otherwise `activeFilter`, the same precedence as its own `filteredPatients`. Triggers the download with an anchor click and revokes the object URL after 1.5 s (Safari aborts if revoked in the same tick) |
| `PatientPage/ExportPatientModal.js` | From/To `react-datepicker` fields (mm/dd/yyyy), portalled to `<body>`, one portal id per field. Shows the scope note and an error line per field. The fake password check is gone |
| `apis/exportPatients.js` | `POST api/patients/export` (since 2026-10-05; was `GET`) with the filters in the **body**, `responseType: 'blob'` and `skipErrorPopup: true`. Sends `timezone` from `Intl.DateTimeFormat().resolvedOptions().timeZone` (omitted if unresolvable). Parses JSON error bodies out of the `Blob` (`messageFromBlobError`). Rejects a file that is not a complete xlsx (`isCompleteXlsx()`, zip end record) as `EXPORT_INCOMPLETE` — the CSV-era trailer check is gone |
| `constants/patientExport.js` | `MAX_RANGE_YEARS` (1) · `shiftYears()` (UTC-only, clamps 29 Feb) · `rangeViolation(field, {from, to, today})` → `RANGE_VIOLATION` code · `exportScopeNote()` |

☠️ **Dates stay `'YYYY-MM-DD'` strings everywhere except at the picker boundary.** `isoToLocalDate()` /
`localDateToIso()` are the only places a `Date` object exists. react-datepicker compares with *local*
getters, while `shiftYears()` works in UTC, and mixing the two is what produced an off-by-one day for
users ahead of UTC (IST) during review. "Today" for the future-date check is the **local** calendar day.

☠️ **`rangeViolation()` returns a code, never a sentence.** The modal owns the wording
(`requiredMessage`, `futureDateMessage`, …). The rule judges one field at a time, in this order:
required → future → order → too-wide. That ordering is why two dates entered the wrong way round
report "cannot be before/after", not "range too wide". It is pinned by `patientExport.test.js`.

⚠️ **Things mirrored from the backend that must stay in step:** `exportScopeNote()` ↔
`PatientXlsxExport::exportNote()`, `EXPORT_FAILED_MESSAGE` ↔ `api.patient_export_failed`, and the year rule ↔
`ValidatesPatientExportDateRange`. (The CSV trailer regex ↔ `PatientCsvExport::stream()` pairing is gone
since 2026-10-05.) Tests: `apis/exportPatients.test.js`, `constants/patientExport.test.js`,
`PatientPage/ExportPatientModal.test.js`.

## Send Test & invited patients (`ws-404`)

Delivery moved out of the request on the backend, and both components had to follow.

**`SendTestModal/SendTestModal.js`** — the CSV upload is parsed client-side into the same `emails[]`
array as typed addresses, so `Upload CSV` and typing 500 addresses hit the identical endpoint. The
modal now reads `data.queued_invitations`; `successful_emails` / `failed_emails` are gone from the
response, and reading them produced `NaN` and an empty failure list. Success copy says *queued*, not
*sent*, because at that point nothing has been delivered yet.

`skipped_emails` still means "dropped for insufficient credit" and is still shown as a partial success.
It no longer carries send failures — those surface later, per row.

**`PatientPage/InvitedPatientsTab.js`** — `status` gained two values and `statusBadge`'s map had no
entry for either, so they rendered as an unstyled badge showing the raw word:

| `status` | Badge | Actions |
|---|---|---|
| `sending` | "Sending…" | Revoke only — there is nothing to resend yet |
| `failed` | "Send Failed" | none; shows "Send Failed — Credit Refunded" |

A `failed` row is `is_revoked` server-side, so **both** `resend` and `cancel` 404 on it — offering the
buttons would only produce errors. Retry by sending the address again from Send Test, which charges a
credit properly ([CONTEXT/CREDITS_CONTEXT.md](CONTEXT/CREDITS_CONTEXT.md)).

⚠️ **Since the 2026-09-15 backend merge, "Send Failed — Credit Refunded" has three more causes** besides a
rejected address: a post-connect socket error (the host may have accepted the message), a row deferred
more than 36 times (≈6h of mail outage), and a row that **expired** while still undelivered —
`email_error` then reads `Invitation expired before it could be delivered`. Conversely a QA send that hits
the host's 200/hour cap now stays `sending` for hours instead of flipping to failed. The tab shows none of
this detail; read `test_invitations.email_error` ([CONTEXT/INVITATION_CONTEXT.md](CONTEXT/INVITATION_CONTEXT.md)).

⚠️ **Cancel can now return 409** (`This invitation has already been cancelled.`) when the expiry refund
or a second cancel got there first. `handleCancelInvitation` has no 409 arm — it shows
`err?.message || "Failed to cancel invitation."` in an "Error" popup. [not traced whether the thunk
rejects with the server message]

☠️ If you add a `status` value on the backend, it must be added to `statusBadge` here too — the map
falls through to the raw string rather than failing loudly.

---

## Report date filters (`ws-455`)

The From/To `react-datepicker` pair under **Reports** appears on three pages. It **was** pasted into
each of them with no shared component — four copies of the helpers, in fact, since `DiscountCode.js`
redefined `toYyyyMmDd`/`toDateObject` *inside* the component on every render — and the copies had
already drifted apart by the time `ws-455` was filed. Review of `ws-455` collapsed them
(2026-09-11, −320 lines across the three pages):

| Shared piece | Lives in |
|---|---|
| Draft range, cross-linked bounds, apply-time re-check | `hooks/useDateRangeFilter.js` |
| The text field react-datepicker renders | `components/DateRangeInput.js` |

| Page | File | Disabled-state styles live in |
|---|---|---|
| Reports → User Tests | `pages/Reports/UserTests.js` | `pages/Reports/UserTest.scss` |
| … → patient drill-down | `pages/Reports/UserTestDetail.js` | `pages/Reports/UserTestDetail.scss` |
| Reports → Discount Code Redemptions | `pages/Reports/DiscountCode.js` | `styles/pages/DiscountCodeReport.scss` |

Each page now renders `<DatePicker {...fromPickerProps} customInput={<DateRangeInput />} />` and calls
`apply()`, which returns `false` and pops the error rather than dispatching. **The styles are still
three files** — Discount Code Redemptions borders the wrapper where the other two border the input —
so a visual change is still three edits even though the behaviour is one.

The contract — all three match:

- **To is `disabled` until From is set**, with its placeholder switched to *"Select From date first"*.
- **From** `maxDate` = the chosen To, else `startOfToday()`. **To** `minDate` = the chosen From,
  `maxDate` = `startOfToday()`. Equal dates are allowed — a single-day report is a real query.
- **Both** `minDate` floor at `EARLIEST_SELECTABLE_DATE` (2015-01-01). Not a business rule — it sits
  before the oldest record the system can hold, so it hides no data; it exists to stop the year
  dropdown wandering back to 1970.
- **Moving From past an existing To clears To** (as does clearing From), which re-locks the field.
- `apply()` re-checks both rules, pops *"Invalid Date Range"* and returns `false` rather than
  dispatching. The comparison is a plain string `<` on the `yyyy-mm-dd` values, not `Date` objects.

☠️ **Cross-linked `minDate`/`maxDate` alone does not prevent an inverted range.** `DiscountCode.js` had
them before `ws-455` and could still submit From > To: picking From *after* an already-chosen To left
the stale To in place, because nothing reset it. `UserTests.js` had no cross-link at all, which is how
`From 09/09/2026 · To 09/08/2026` reached the API and returned an empty report that looked like a data
bug. Both halves — the calendar bounds *and* the reset — are load-bearing.

☠️ **These three pages are the only thing enforcing the range.** The report endpoints apply the two
bounds independently with no validation of either, so an inverted range still answers 200-with-no-rows
to anything that reaches them outside the SPA ([REPORTING_CONTEXT](CONTEXT/REPORTING_CONTEXT.md) trap
6). Loosening a guard here removes the only check there is.

☠️ **Do not "disable past dates" on these pickers.** The `ws-455` report asked for it; it is wrong.
Every row in a report was created in the past, and `maxDate` is already the start of *today*, so the
restriction would leave exactly one selectable day and break the filter. Future dates were never
selectable — that part was never the bug.

☠️ **Everything is a LOCAL calendar date, and must stay that way.** `toYyyyMmDd`, `toDateObject` and
`startOfToday` all read local parts, and the API filters on a plain `yyyy-mm-dd` string. Converting one
step to UTC splits the pipeline: a UTC `startOfToday()` against a local `toYyyyMmDd()` lets a user west
of Greenwich pick a "today" that is tomorrow elsewhere — reopening the future-date hole. For the same
reason these strings are never passed to `new Date(string)`: ES parses a bare `yyyy-mm-dd` as **UTC
midnight**, which reads back as the previous day at any negative offset. The string `<` comparison is
correct precisely because the format is fixed-width, big-endian and zero-padded.

☠️ **A `customInput` must destructure and forward `disabled`.** react-datepicker clones the element and
passes `disabled` down, but `DateRangeInput` takes an explicit prop list — drop `disabled` from it and
the field still refuses to open while *looking* fully enabled, which reads as a dead control. It also
drives the `.is-disabled` class on the wrapper and the `aria-disabled` a screen reader announces.
react-datepicker does **not** forward unknown props to `customInput`, so an extra prop passed through
`fromPickerProps`/`toPickerProps` reaches `DatePicker` and not the input — put it on the element
(`customInput={<DateRangeInput foo="bar" />}`) instead.

Three stylesheets rather than one because Discount Code Redemptions styles the field differently: the
border and background sit on the `.date-picker-input` wrapper with a transparent borderless input
inside, where the other two style `input.form-control` directly. Same tokens in all three
(`#f3f4f6` fill, `#9ca3af` text), so the disabled state looks identical across the reports.

☠️ **…and on `develop` those three blocks are unscoped, so they stack.** `DiscountCode.js` imports
both `DiscountCodeReport.scss` and `UserTest.scss`, and CRA's CSS chunks are global once loaded. The
input ends up with the wrapper's 12 px padding **plus** `UserTest.scss`'s 42 px left and 32 px right
padding, inside a 260 px menu. That cut the locked To placeholder to *"Select From date fi…"* and pushed
it off-centre. How bad it looks depends on which report pages the user has visited.

### ✅ Update: one stylesheet, labels, tooltips (frontend `fix/ux-result-close-datefilter`, PR #441, on `develop` since 2026-10-09)

This supersedes the "three stylesheets" paragraphs above, which now describe history.

- **Styles.**
  - New `components/DateRangeInput.scss`, imported by `DateRangeInput.js`. In report mode (no
    `allowTyping`) the wrapper carries a `date-picker-input--report` modifier, and every report rule is
    scoped to it.
  - Layout: the wrapper has the border, a 40 px height, `padding: 0 12px` and a `:focus-within` orange
    border. The icon is static. The input has `flex: 1; min-width: 0; padding: 0` plus `text-overflow:
    ellipsis`.
  - A `has-value` class adds 32 px right padding for react-datepicker's clear "×".
  - The three old `.date-picker-input` blocks are **deleted**.
  - The patient export modal's typed field (`allowTyping`) gets no modifier. It keeps its scoped copy in
    `UserPanel.scss`.
- **Wording.**
  - Each picker is wrapped in `.date-range-field` with a visible, `aria-hidden` caption, *From date* or
    *To date*.
  - Placeholders become the format hint `MM/DD/YYYY` (`DATE_FORMAT_HINT`). The locked To field reads
    *"Pick a From date first"* (`TO_LOCKED_HINT`), down from *"Select From date first"*, so it fits.
  - The filter menu is widened from 260 to 280 px (`UserTest.scss`, `UserTestDetail.scss`).
- **Accessible name and tooltip.**
  - `useDateRangeFilter()` also returns `fromLabel` / `toLabel`: *"From date"*, *"To date"*, or *"To date
    – pick a From date first"* while locked.
  - These are returned **beside** the picker props, not inside them. Per the `customInput` trap above,
    react-datepicker would swallow them. The pages pass them as `<DateRangeInput label={…} />`.
  - In report mode, `aria-label` is `label || placeholder`. `title` is `value || label || placeholder`,
    on both the input and the wrapper, so hovering anywhere on the field shows the full text even when it
    is cut off.
- **Tests.**
  - `useDateRangeFilter.test.js` is updated for the new strings and labels.
  - New `components/DateRangeInput.test.js` (4).

Long placeholders in general: **do not** reach for a scrolling ("marquee") placeholder. `::placeholder`
can't be animated reliably, and moving text needs a pause control (WCAG 2.2.2) and a
`prefers-reduced-motion` opt-out. The house pattern is the one above:

1. a short format-hint placeholder;
2. a visible label for the instruction;
3. a `title` tooltip;
4. an ellipsis for anything that can still overflow.

---

## The test player

Sequential URL flow under `/user-panel/start-test/:testId/`:

```
instruction → prepare → countdown → test → (section-complete →) transition → result
```

Driven by `testExecutionSlice`; `src/pages/UserPannel/TestPage/TestPage.js` orchestrates plate display
and answer capture. Plate images are preloaded by `src/utils/testPlatePreloader.js`; per-test
configuration (sections, timing, input type) is in `src/constants/testConfig.js`.

**The same flow is mounted three times** with different prefixes — `/user-panel/start-test/*` (logged
in), `/test-invitation/test/start-test/*` (emailed link), `/organization/*` (org launch). They share the
screen components. A change to a screen affects all three; a change to a **route** affects only one.

### The result page Close button

`pages/UserPannel/ResultPage/ResultPage.js` serves both `/user-panel/start-test/result/:id` and the public
`/test-invitation/test/start-test/result/:id`. On the invitation route it first asks
`GET api/organization/redirect-url`:

- `send_result_to_email` → a "results will be emailed" screen;
- any other URL → token removed, then `window.location.href = …`;
- none → the result is rendered.

**Close** shows only on the invitation route, and only when the org has neither the print (`1`) nor the
download (`2`) privilege. The ids live in `src/constants/privileges.js` (since WS-737, frontend PR #552,
2026-12-31; the page used `2` / `3` before) and must match the backend's `Privilege` constants:
[ORG — Print and Download privileges](CONTEXT/ORGANIZATION_CONTEXT.md#print-and-download-privileges).

☠️ **One window, one test session.** `test_invitation_session_token` is a single `localStorage` key, so
opening a second test in any tab replaces the first test's session. Reloading the first result page then
shows the result, but Print and Download answer 404 "Not found". Improvement I-9 in
[the improvements log](../.claude/plans/test-email-and-account-restriction-fixes.md#improvements-log-not-in-this-release).

☠️ **On `develop`, Close does nothing.** It calls `window.close()`, which browsers allow only for a tab a
script opened. Every invitation and organisation flow reaches this page by plain navigation
(`OrganizationPatient.js`, `Verification.js`, `ResumeTest.js`). The only `window.open`s in the SPA are
impersonation (removed by WS-538, 2026-12-10), report downloads and print. So the call is refused with *"Scripts may close only the
windows that were opened by them."*

✅ **Fix on frontend `fix/ux-result-close-datefilter` (PR #441, on `develop` since 2026-10-09).** `handleClose` still tries
`window.close()`. If the tab is still open 200 ms later, it:

1. removes `test_invitation_session_token` and `verification_data` from `localStorage`;
2. sets `sessionStorage['tcv_result_closed:<uniqueTestId>'] = '1'`;
3. dispatches `clearResultState()`;
4. shows *"Test Complete – You can now close this tab."*

The flag is read in the `useState` initialiser, and the fetch effect returns early when it is set. A
reload after Close therefore shows the closed screen instead of `PageLoader` forever, which is what
happens otherwise: no token means the fetch fails, and the loading guard waits on `!result` with no error
branch. `clearResultState()` also runs on unmount. `ResultPage` is the only consumer of `testResult`, and
the slice isn't persisted.

⚠️ **This is a client-side logout only.** The `TestSession` / `OrganizationPatientSession` stays valid on
the server until it expires. Anyone who copied the token can still use it. Pinned by
`ResultPage/ResultPage.test.js` (8, five of them the Print / Download buttons), which follows the virtual `react-router-dom` mock pattern
([TESTING.md](TESTING.md)).

☠️ **Plate URLs are pre-signed and short-lived.** `getPlateUrl` returns a URL valid 900 s, cached
server-side for 880 s ([CONTEXT/TEST_EXECUTION_CONTEXT.md](CONTEXT/TEST_EXECUTION_CONTEXT.md)).
Aggressive preloading far ahead of display will fetch URLs that expire before use.

---

## Server-sorted grids (`ws-502`)

✅ **`ws-502` merged into `develop` in both repos on 2026-09-17** — backend PR #253 (`820747a6`,
carrying `00d5e98f` and the review fix `15207600`), frontend PR #390 (`9152b45`, carrying `a28074f`).
The generated indexes now show it, and everything marked `ws-502` below describes shipped code.
The frontend half alone never fixed the ticket: rows repeating across pages is the backend's missing
tiebreak, which is why the two shipped together.

Every admin grid that pages on the server also sorts there. `useServerSorting` on
`TableWithGlobalFilter` sets react-table's `manualSortBy`, so **the table never reorders rows itself**.
A header click only calls `onSort(columnId, 'asc' | 'desc')` and the page refetches. The column's `id`
(or string `accessor`) **is** the sort key sent to the API.

| Grid | Page | Endpoint · param names | Keys the API accepts | Order beyond the column itself |
|---|---|---|---|---|
| Users / Super Admins | `pages/users/Users.js` · `pages/Admin/Admin.js` | `GET api/users/type/{usertype}` · `sortBy`/`sortOrder` | `full_name` `account_status` `country_id` `credits` `created_at` (+ `id` `name` `first_name` `last_name` `email` `updated_at`) | Country by **`countries.name`**, not id; unmatched id ("—") last ascending (`ws-502`). Credits: Unlimited above any number. Its clamp is `GREATEST` on MySQL and multi-argument `MAX` on SQLite (picked by `DB::getDriverName()`, as Organizations does). Before `ws-502`, a test sorting Users by credits was a 500 on SQLite |
| Organizations | `pages/Organisation/Organisation.js` | `GET api/organizations` · `sortBy`/`sortOrder` | `organization_name` `account_status` `test_url` `compliance` `credits` | Compliance by name; none ("-") last ascending (`ws-502`) |
| Discount Codes | `pages/DiscountCodes/DiscountCodes.jsx` | `GET api/discount-codes` · `sort_by`/`sort_order` | `code` `type` `expires_at` (+ `created_at` `minimum_order_amount` `is_active`) | Discount (`type`) = fixed before percentage ascending (explicit `CASE`, not the enum), then value; Valid Until "Never" last ascending (`ws-502`) |
| Add Credits | `pages/AddCredits.js` | `GET api/credits` · `sort_by`/`sort_order` | `credits` `created_at` `expiry_date` | Unlimited above any amount; "No expiry" last ascending (`ws-502`). WS-670 adds **Amount Paid** / **Note** columns (not sortable) |
| Discount Code Redemptions | `pages/Reports/DiscountCode.js` | `GET api/reports/discount-codes` · `sort_by`/`sort_order` | `code` `username` `email` `company` `total_credits` `discount_amount` `original_amount` `paid_amount` `used_on` | User = first then last name; a blank company (NULL or `''`, both shown "—") last ascending (`ws-502`) |
| User Tests → patient detail | `pages/Reports/UserTestDetail.js` | `GET api/reports/user-tests?patient_id=` · `sort_by`/`sort_order` | `unique_test_id` `test_name` `created_at` `status` (mapped by the page's `sortFieldMap`) | sorted in PHP, not SQL — [REPORTING_CONTEXT](CONTEXT/REPORTING_CONTEXT.md) trap 7 |
| Audit Trail | `pages/AuditTrail/AuditTrail.js` | `GET api/audit-logs` · `sortBy`/`sortOrder` | `audit_id` `category` `created_at` `status` | the only one that **rejects** an unknown key (`AuditLogIndexRequest`); had an `id` tiebreak before `ws-502` |

Note the two parameter spellings: `sortBy`/`sortOrder` versus `sort_by`/`sort_order`. Sending the wrong
one is silently ignored.

☠️ **Three rules, all learned from `ws-502` ("sort order not kept across pages"):**

1. **Every paged `ORDER BY` ends on the primary key, in the sort direction.** Status has two values,
   most users share a country, and dates tie to the second. MySQL leaves tie order undefined under
   `LIMIT/OFFSET`, so a row can appear on page 1 *and* page 2, or on neither. Before `ws-502` only Audit
   Trail and the Users *Credits* sort had a tiebreak. ☠️ **The suite cannot catch a missing one**,
   because SQLite sorts ties stably ([TESTING.md](TESTING.md)).
2. **A header whose key isn't on the endpoint's allow-list sorts by nothing, silently.** Most list
   endpoints swap an unknown key for their default (`created_at`, or `used_on` for redemptions) and
   return 200, so the arrow flips and the rows don't move. `ws-502` found two: Discount Codes'
   *Discount* column (`type`, now allowed) and Redemptions' *Discount Code* column (`discount_code`, now
   `id: 'code'`). ☠️ **`sortable: true/false` in a column file does nothing.** react-table v7 ignores it,
   and `disableSortBy: true` is what hides a header's sort control.
3. **Only the latest request may write the grid.** Sort clicks aren't debounced, and the
   Users/Admins/Organizations search fires on every keystroke. An older response landing last used to
   overwrite the newer one: rows in one order, the arrow and every later page in another. `ws-502`
   guards every server grid. The four pages that hold rows in local state (Users, Admin, Organisation,
   AuditTrail) use a `latestRequest` ref counter. `discountSlice`, `discountCodesReportSlice` and
   `createPaginatedCrudSlice` store a `listRequestId` and compare it with `action.meta.requestId`, which
   covers Add Credits and the report drill-down too. **A replaced request's error is dropped the same
   way.** User Tests and User Test detail skip their error popup once the fetch effect's cleanup has
   cleared `isActive`, and Add Credits checks a `latestCreditsRequest` counter in `fetchCreditsPage`.
   The Axios interceptor's own popup still fires for any failed GET without `skipErrorPopup`, as it does
   everywhere in the app.

**A server-sorted header toggles asc ↔ desc only (`ws-502`).** `TableWithGlobalFilter` passes
`disableSortRemove: disableSortRemove || useServerSorting`. Before, a third click cleared the arrow but
the rows stayed in the last server order, because nothing tells the page the sort was removed.
Client-sorted grids (Tests, Public Pages, Page Categories, Profile Summary) keep the three-state cycle.
Covered by `components/table/TableWithGlobalFilter.test.js`.

**`currentSort` keeps a header in step with the page's sort (`ws-502`).** Each `TableWithGlobalFilter`
is its own react-table instance with its own `sortBy` state, and the page never used to tell it the
sort. Redemptions renders the grid **twice**: inline, and again in the fullscreen portal. A sort picked
in fullscreen left the inline arrow on the old column after closing. The optional
`currentSort={{ id, order }}` prop now syncs the header whenever the page's sort changes.
`lastEmittedSortRef` is the sort the table and page last agreed on, so the page echoing a click back
changes nothing, and a sort adopted from the page is never reported as a click. Redemptions passes
`sortState`, so Date Used also shows ↓ on first load. **The other grids don't pass it yet**, so their
arrow starts blank while the API applies `created_at desc`. To wire one up, pass its sort state. Don't
seed react-table's `initialState.sortBy` without seeding `lastEmittedSortRef` too, or the mount itself
emits `onSort` and refetches page 1.

**Redemptions now returns to page 1 on sort** (`ws-502`), like every other grid. It used to re-fetch the
*current* page in the new order.

⚠️ **Seen, not fixed:** Add Credits' All/Available/Used/Expired tabs and its search box filter
`filteredTableData` client-side, **over the 10 rows on screen**, not the user's whole grant list.

---

## Credit purchase gate (`ws-480`)

✅ **`ws-480` merged into `develop` in both repos on 2026-09-18** — backend PR #254 (`10a8ae73`),
frontend PR #392 (`1f31854`). ⚠️ **Cite the merges, not `8d247f8c` / `346efce`**: both of those are the
pre-review state. The review defects were fixed on the branches first (backend `b081b618`, `23d005ff`;
frontend `e3a222e`, `2b745ce`), so what shipped is the corrected shape described below.

An account holding a live unlimited grant has nothing left to buy, so the credits page must stop
selling to it. `pages/UserPannel/CreditPage/CreditPage.js` decides that with three flags:

| Flag | Value | Decides |
|---|---|---|
| `hasUnlimitedCredits` | `String(userCredits).toLowerCase() === "unlimited"` | the hero subtitle, the balance readout, the notice |
| `purchaseAllowed` | `!isImpersonating && !hasUnlimitedCredits` | the tab strip, the Purchase tab, the empty-history CTA, and which tab `?tab=` may select |
| `purchaseGateResolved` | `isImpersonating \|\| creditsSettled` | whether the **Purchase** tab may paint yet |

**The balance is a string, so the client compares it as one.** `Credits::getAvailableCredits()` returns
`int|string` and `'Unlimited'` is the string ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md)). The header
chip (`UserPannel/Header/Header.js`), `SendTestModal`, the credits page and the checkout page all do the
same lower-cased string compare — four call sites, one rule. A numeric comparison coerces
`'Unlimited'` to `0` and re-opens the purchase flow for exactly the accounts that must not see it.

**`purchaseAllowed` merges two rules that used to be one.** Hiding the purchase flow while a Super Admin
impersonates the account predates this ticket; `ws-480` folds the unlimited case into the same flag, so
the read-only balance block, the hidden tab strip and the suppressed empty-state CTA now cover both.
`?tab=purchase` is forced to `TABS.HISTORY` whenever `purchaseAllowed` is false — a URL or a stale
history entry cannot reopen the flow either way.

☠️ **The two rules are not knowable at the same moment, which is why the third flag exists.** Auth state
answers impersonation on the first paint; the unlimited grant is only knowable once `GET api/user/credits`
has come back. Painting the purchase tab before then flashes it in front of the accounts it is meant to
be hidden from — a direct load of `/user-panel/credit?tab=purchase` is the reported repro. Until
`purchaseGateResolved`, the page renders a `Loading credits…` line in place of the Purchase tab. A failed
read **falls open** rather than trapping a paying customer behind an unrelated outage.

### ☠️ `settled`, not `initialized || !!error` — the gate has to key off something forward-only

The gate was first written as `creditsInitialized || !!creditsError`, and a code review on 2026-09-17
found that expression fails in both directions. `userCredits.settled` was added to the slice to replace
it, set in **both** `fetchUserCredits.fulfilled` and `.rejected` (after the staleness guard) and reset
only by `clearedState`. Read it for any "has the balance question been answered?" gate; `initialized`
still means specifically *a read succeeded*, which is the right test when you need the number itself.

| What goes wrong with `initialized \|\| !!error` | Why |
|---|---|
| ☠️ Gate never resolves — `Loading credits…` forever | The thunk rejects with `error.response?.data?.message`, so `error` is left **`undefined`** whenever the failure carried no JSON `message`: offline, server unreachable, or an nginx HTML 502. `initialized` is false too, so the gate that was meant to fall open pinned itself shut instead — the exact opposite of the intent. Pinned by `userCreditSlice.test.js` |
| ⚠️ Gate un-resolves on every retry | `fetchUserCredits.pending` clears `error` unconditionally, including for background polls, so the page flipped back to `Loading credits…` and returned when the request rejected again. `useCreditsSync`'s backoff spaced that up to 8 minutes apart (`POLL_INTERVAL_MS` × `2 ** consecutiveFailures`, capped at 8) |

### ☠️ Anything that waits on `settled` needs the read to be **bounded**

`axiosInstance` sets **no global timeout**, deliberately — bulk invitation sends and report exports
legitimately run for minutes. So a request that *hangs* rather than fails never rejects, and a gate
waiting on `settled` never resolves. A second review round caught this: gating `Checkout`'s
`createSetupIntent()` on `settled` had made **paying** depend on `GET api/user/credits` answering, so a
stalled FPM pool would have stopped checkout for everyone — a worse failure than the stray SetupIntent
that gate was added to prevent.

The fix is a **per-request** timeout on the balance read (`CREDITS_REQUEST_TIMEOUT_MS`, 15s, inside
`fetchUserCredits`), not a global one. It is under `useCreditsSync`'s 60s poll so a timed-out read is
retried by the next tick. A timeout carries no `status`, so the response interceptor cannot mistake it for
a 401 and nobody is logged out; it does reach the global error popup, but only for the one *foreground*
read per session (`useCreditsSync` passes `background: initialized`), which is an accepted trade against
a silent stall. `userCreditSlice.test.js` pins both the timeout's presence and that a timeout still sets
`settled`.

⚠️ **The general rule:** a readiness flag is only as good as the slowest path that sets it. Before making
anything wait on one, check that every path — success, failure **and hang** — reaches it.

📌 **Credit history no longer waits on the gate at all.** It has its own thunk and its own loading state
and nothing on it depends on the balance, so gating it too only meant a credits outage took the history
away as well — the one thing still worth reading when the balance will not load. The `Loading credits…`
placeholder is scoped to `activeTab === TABS.PURCHASE` for the same reason; without that scoping it would
render *alongside* the history rather than instead of it.

**`/user-panel/checkout` is guarded separately, and on a different condition.** `CheckOutPage/Checkout.js`
is reachable by URL and by browser history, so hiding the tab is not a guard. Its
`blockedFromCheckout = isImpersonating || (creditsInitialized && hasUnlimitedCredits)` redirects to
`/user-panel/credit`. Note the asymmetry with the credits page: here an **unread** balance lets the page
through (`creditsInitialized &&`), because bouncing a paying user off their own checkout on a slow read is
the worse failure. The credits page holds its paint instead — it has something to show while it waits, and
checkout does not.

⚠️ **The `createSetupIntent()` dispatch needs `creditsSettled` on top of that**, and did not have it until
the 2026-09-17 review. Blocking requires a *successful* read, so on a cold load `blockedFromCheckout` is
still false while the balance is in flight, and an unlimited account opening `/user-panel/checkout`
directly set up a Stripe payment method in the moment before the redirect fired. It waits for `settled`
rather than `initialized` deliberately: gating on `initialized` would close that hole but block checkout
for **everyone** whenever the credits endpoint is down, which is the worse trade.

**The unlimited notice reuses the header chip's green** — `cp-alert--info` in `CreditPage.scss`
(`#F0FDF4` / `#86EFAC` / `#166534`, darker text than the chip's `#16A34A` because this is body copy on a
pale ground, not a large label). A new `cp-alert--*` modifier needs its own rule here or it renders
unstyled, the same trap as the `&--type-*` credit-history badges
([BILLING_CONTEXT](CONTEXT/BILLING_CONTEXT.md)).

☠️ **The backend half of `ws-480` at first guarded only the surface the SPA does not use.** The 422
landed in `StripePaymentController::createPaymentIntent()` — `POST api/stripe/create-payment-intent`,
`API-096`, the **deprecated** surface. The SPA's checkout runs on `POST api/payment/initialize` →
`POST api/payment/confirm` (`slices/payment/paymentSlice.js`,
`services/paymentProviders/StripeProvider.js`), and nothing in `TCV-Frontend/src` calls
`api/stripe/create-payment-intent` at all — so the live money path was gated client-side only.

✅ **Fixed on the branch (2026-09-17).** `PaymentController::initializePayment()` and `confirmPayment()`
now carry the same refusal, as does the legacy `StripePaymentController::confirmPayment()`. Both `confirm`
handlers matter on their own: `confirm` is where `BasePaymentProvider::createTransactionRecord()` writes
the `SOURCE_PURCHASE` grant, so a caller skipping the SPA cannot run `initialize` and then `confirm` past
the gate.
[BILLING_CONTEXT trap 9](CONTEXT/BILLING_CONTEXT.md#9--the-unlimited-purchase-refusal-is-on-the-deprecated-surface-ws-480)
has the detail, including why the backend now calls `Credits::hasUnlimited()` rather than comparing
against the string.

⚠️ **The SPA half is still unpinned.** `tests/Feature/Billing/UnlimitedCreditPurchaseRefusedTest.php`
covers the four backend handlers, but there is still no `CreditPage` or `Checkout` test — the frontend
gate passes whether it works or not, and it is the gate a customer actually meets.

### The user modal's at-least-one-test pre-check (same ticket)

`ws-480` also puts a client-side check in front of **Assigned Tests** in `components/NewUserModal.js`,
which the ticket bundles with the purchase gate. It only applies to `USER_ROLES.CUSTOMER` rows, the only
usertype whose tests the modal manages.

☠️ **The order of the two calls is the whole reason it exists.** `handleSubmit` creates or updates the
user first, then dispatches `bulkUpdateAssignment` for the test selection — the invariant lives on the
*assignment* endpoint (`POST api/user/tests/bulk-update-assignment`, `API-156`, 422
`api.at_least_one_test_required`), which only runs once the row exists. Worse, that second dispatch's
rejection is caught and `console.error`'d, so before `ws-480` clearing every checkbox **created the
account** and then dropped the 422 in the console: a saved user with a selection nobody agreed to, and no
message on screen. The pre-check returns before `createUser`/`updateUser` is dispatched at all, so the two
stay consistent.

| Piece | Detail |
|---|---|
| The condition | `shouldManageTests && allTests.length > 0 && assignedTests.length === 0` |
| Why `allTests.length` gates it | list still loading or failed ⇒ no checkbox to tick and no assignment call either, and the backend's own default assignment leaves the account valid. Blocking there would be a dead end |
| On failure | sets `testError`, scrolls the group into view through `assignedTestsRef`, `setSubmitting(false)`, returns |
| Clearing | an effect clears `testError` as soon as `assignedTests` is non-empty again, and the show/`initialData` effect clears it when the modal opens |
| Label | *Assigned Tests* now carries a red `*` |

⚠️ **The backend only enforces the invariant when the payload actually unassigns something**
(`if (! empty($unassign))` in `TestController::bulkUpdateAssignment()`), and `unassignUserTest()` refuses
only the last remaining row. The client check is not a mirror of a rule that would otherwise catch it —
on this path it is the rule.

### Assigned Tests: Cancel no longer reverts saved selections (2026-11-04, merged: frontend PR #459, `feb9d78`)

`hooks/useTestAssignment.js` is shared by `pages/UserPannel/SettingPage/ProfilePage.js` (Cancel → Discard,
Save) and `components/NewUserModal.js` (`reset()` on close/open, `updateOriginal()` after a successful
`bulkUpdateAssignment`).

☠️ **Bug (introduced by PR #240 / `c86fb92`):** save a change to Assigned Tests, then click Cancel → Discard,
and the checkboxes snapped back to the *pre-save* selection while the server held the new one.
- `reset()` called `setIsInitialized(false)`, which re-ran the init effect and rebuilt the baseline from
  `allTests[].is_assigned`. `allTests` is the list fetched on mount and is **never updated after a save**, so
  it still carries the old flags.
- The baseline lived in a ref (`originalAssignedRef`). `hasChanges` is a `useMemo` over `[assignedTests]`, so
  after `updateOriginal()` it did not recompute and stayed `true` — Cancel then showed "Discard changes?"
  instead of "no changes".
- The old `useTestProfileVisibility` had the same logic but was masked: its Redux slice wrote the new flags back
  into `allTests` after save.

**Fix:** the baseline is state (`originalAssigned`). `reset()` only restores `assignedTests` to that baseline
and no longer re-initialises; `updateOriginal()` advances it; `hasChanges` / `getChanges` depend on it, so both
clear after Save. Cancel therefore reverts only what was changed *since the last save*.
Tests: new `hooks/useTestAssignment.test.js` (save-then-cancel, cancel-only-unsaved).

⚠️ **Still open (not part of #459):** `ProfilePage.handleSave` runs `Promise.all([updateProfile,
bulkUpdateAssignment])`. If one rejects, neither `profileForm.updateOriginal()` nor
`testAssignment.updateOriginal()` runs, so a partly-saved result (tests saved, profile failed) leaves the UI
showing the tests as unsaved and Cancel → Discard reverts the UI away from what the DB holds. Re-sending is safe
(`bulkUpdateAssignment` uses `syncWithoutDetaching` / `detach`; no-op changes are not audited). A planned
follow-up switches to `Promise.allSettled` and advances each baseline independently. Also unverified by hand:
`NewUserModal` close/reopen, new-user default test, edit-existing-user.

---

## Migrated records read differently from native ones (`ws-459`)

✅ **On `develop` 2026-09-18** — frontend PR #395 (`d0da885`), the client half of the `ws-459` data
migration ([DATA_MIGRATION_CONTEXT](CONTEXT/DATA_MIGRATION_CONTEXT.md)). 8 files, ~360 lines, all in
`pages/UserPannel/PatientTestList/`, `PatientPage/InvitedPatientsTab.js`, `ResultPage/`,
`pages/Reports/UserTests.js` and `utils/dateUtils.js`.

The theme: **a migrated row and a row created in this system are not the same shape**, and the screens
that render both had been asserting things the legacy data does not support.

☠️ **Legacy country/state fallback (frontend PR #414, `22e5332`, 2026-09-22): merged but inert.** The
Users grid's Country cell (`userManagementColumns.js`, `um-country--legacy`, which also now compares ids
with `Number()`) and a "Previously recorded as …" hint in `NewUserModal` / `OrganisationModal` read
`legacy_country` / `legacy_state` off the payload. The backend hides both fields in `User::$hidden`
(backend PR #282), so they never arrived and none of the three rendered. `mapOrganisationToFormData()`
also dropped them before `OrganisationModal` could see them. ✅ The backend half of the fix
(`makeVisible()` for a super admin, branch `ws-459-legacy-location-visible`) merged as **PR #284**
(2026-09-23), so the grid cell and `NewUserModal` hint now render. ⏳ The frontend half (`c1dd22a`, same
branch name) is **still not on `develop`** at the 2026-09-29 sync, so `OrganisationModal` stays blank. Read
[DATA_MIGRATION_CONTEXT](CONTEXT/DATA_MIGRATION_CONTEXT.md#-the-frontend-half-of-the-fallback-is-dead-on-arrival)
before "fixing" it on the client.

☠️ **`is_email_invite` has three states, so `!is_email_invite` is wrong.**

| Value | Means | In-Office tag |
|---|---|---|
| `true` | emailed invitation | no |
| `false` | taken in office | **yes** |
| `null` | the legacy record never said | **no** |

Legacy had no emailed column before **2020-01-30**, so those rows' `0` meant nothing, and the backend's
`2026_09_16_000001_make_is_email_invite_nullable_on_patient_tests` makes the column nullable to preserve
that "unknown". `!is_email_invite` treats `null` as false and tags every pre-2020 migrated test
**In-Office** — asserting something no row in the old database supports. Both `PatientTestList.js` and
`ResultPage.js` now test `=== false` explicitly. Any new consumer of this flag must do the same.

☠️ **Test ID on screen is `legacy_id`, not `id`.** `tests.id` is a fresh surrogate key, so the same
test carries a different number in each system — legacy `9` "Waggoner CCVT" is `17` here. The list
renders `pt.test?.legacy_id ?? pt.test?.id`, and `legacy_id` is `null` for anything created in this
system. `ResultPage` has the same problem one level down: legacy's "Test/Plate ID" printed
`tcv_assign_test.id` (the *assignment*), not the test type, so it renders
`result.test_plate_id ?? result.test?.id` and the label was corrected from "Test ID" to **"Test/Plate
ID"**. `test_plate_id` carries the legacy row's id for a migrated test and `patient_tests.id` for a
native one. A `legacy_id` is the only safe thing to quote to a customer comparing the two systems.

⭐ **`formatLocalDate()` is new in `utils/dateUtils.js`, and it is not a duplicate of `formatDate()`.**
`formatDate()` matches fixed patterns and **ignores the offset**, so handed an ISO 8601 instant it
prints the **UTC** calendar date — a day off near midnight for anyone not on UTC. Use `formatLocalDate()`
for any timestamp that came from the API as an instant; keep `formatDate()` for date-only strings.
Related: the audit trail's own offset handling in
[AUDIT_TRAIL_FRONTEND_CONTEXT](CONTEXT/AUDIT_TRAIL_FRONTEND_CONTEXT.md).

**Status wording mirrors the legacy Patient Test List** so a row reads the same in both systems —
`TEST_STATUS_LABELS` in `PatientTestList.js`:

| `status` | Label shown |
|---|---|
| `pending` | Pending |
| `inprogress` | In Progress |
| `completed` | Test Complete |
| `abandoned` | **Credit Revoked** |

Without the badge, two rows for one test — one taken, one never opened — render identically.
`pending` now shares the "no result to view or download" branch with `inprogress`; it used to fall
through and offer a result page that could only fail. That is defensive rather than load-bearing:
`getPatientTests()` excludes `openInvitation()` rows, which is every migrated unfinished test, so
pending rows surface on the **Invited Patients** tab instead.

---

## ☠️ Known drift and dead code

Regenerated every run; the current state:

1. **`src/utils/calculateColorVisionResult.js` (349 lines) is dead.** It is exported but imported
   nowhere. The diagnosis now runs server-side in `ColorVisionDiagnosisService.php`, whose docblock says
   it was ported from this file. **Do not sync it — delete it.**
2. **`src/constants/testDescriptionConstants.js` (1,307 lines) is dead.** Despite the name it is a React
   component (`TestSelectionScreen`), imported by nothing, containing React-Native/Electron code
   (`Alert.alert`, `ipcCalls`, `deviceInfo`) and calls to endpoints that do not exist
   (`api/auth/ping-api`, `api/orders/free-trial`). It is pasted from another product.
3. **Two live calls hit endpoints that do not exist** — both return 404 today:
   | Call | Slice |
   |---|---|
   | `GET /api/tests/sent-invitations` | `slices/tests/sendTestSlice.js` |
   | `POST /api/user/tests/bulk-update-visibility` | `slices/tests/testVisibilitySlice.js` |

   Both slices are wired into live components (`InvitedPatientsTab.js`, `useTestProfileVisibility.js`).
   The backend has `POST api/user/tests/bulk-update-assignment` but no `-visibility` variant. Decide per
   case whether the client or the backend is wrong — see
   [INDEXES/CONTRACT_DRIFT.md](INDEXES/CONTRACT_DRIFT.md).

---

## Conventions

- `src/components/index.js` re-exports shared UI — import from there, not by deep path.
- Sass (`.scss`) alongside Bootstrap utilities.
- Formik + Yup for forms; schemas in `src/utils/validationSchema/`.
- **Plain (non-Formik) form rules live in `src/utils/validation.js`** — `validateProfile`,
  `validatePasswordForm`, and since `ws-407` the shared phone helpers (`normalizePhone`,
  `getPhoneError`, `phoneForSubmit`, `PHONE_*`) used by **both** checkout billing and Settings ▸ Profile.
  A field collected on more than one screen belongs here, not inline in each component: the phone rule
  existed only inside `Checkout.js`'s change handler, which is how the pre-filled value reached Stripe
  unvalidated ([BILLING_CONTEXT](CONTEXT/BILLING_CONTEXT.md) trap 8).
- **A Country → State pair requires State only when that country has states.** Show the field
  unstarred before a country is picked, and hide it when the country has none. Register, `NewUserModal`,
  Settings ▸ Profile and (since frontend PR #536, 2026-12-10) Checkout all do this. Checkout used to
  always require it, which blocked Pay for countries with no states ([BILLING_CONTEXT](CONTEXT/BILLING_CONTEXT.md) trap 8).
  The website Sign Up modal followed on 2026-12-15 (website PR #80, [WEBSITE.md](WEBSITE.md#sign-up-state-optional-for-countries-with-no-states-2026-12-15-pr-80--website-integration)).
- **Zip rules differ by screen on purpose.** Create-account forms (Register, `NewUserModal`,
  `OrganisationModal`, website Sign Up) use letters/numbers ≤ 10; Settings ▸ Profile uses the backend's
  `max:20` only, so stored legacy zips still save ([Profile address validation](#settings--profile-address-validation-merged-2026-12-15-frontend-pr-544)).
- Prefer `createPaginatedCrudSlice` over `createCrudSlice` for anything paginated.
- **A server-sorted column's `id` must be a key the endpoint allow-lists**, and a page that fetches into
  local state must drop out-of-date responses. See
  [Server-sorted grids](#server-sorted-grids-ws-502).
- **A slice that renders its own errors must pass `skipErrorPopup: true`**, or the interceptor popups
  on top of it. Field errors belong inline via a `fieldErrors` key, not in a modal (see above).
- **State another session can change must be re-fetched, not assumed fresh.** Nothing is pushed to the
  client. Follow `useCreditsSync.js`'s shape — mount + route change + focus/visibility + a visible-only
  interval, all behind one throttle ref — and pass a `background` flag so a refresh does not flip
  `loading` and blank the value already on screen.
- **Adding a page = 3 files**: `protectedRoutes.js`, `routeConfig.js`, and (for user-panel pages)
  `USER_PANEL_WITH_HEADER` in `Router.js`.
- **A page under `/user-panel/patients*` or `/user-panel/patient-tests*` = 4** — the same three plus
  `PATIENT_SECTION_PATHS` in `Header.js`, or the Patients menu re-prompts for the password from inside
  the section (ws-399, see above).
- **Renaming a page = 4** — the same three plus `Sidebar.js`'s `menuItems`. `/test` → `/tests` on
  2026-08-27 (ws-359) had to touch all four; miss `routeConfig.js` and the page 403s for every role,
  miss `Sidebar.js` and the nav entry silently stops matching.
- **Touching a report date filter = 3 pages + 3 stylesheets.** `UserTests.js`, `UserTestDetail.js` and
  `DiscountCode.js` each hold their own copy of the same From/To picker pair (ws-455, see above). There
  is no shared component to change instead; fix one and you have fixed one third of the bug.
- **A value the server fills in should not be free text in the editor.** `RichTextEditor`'s
  `lockPlaceholders` (ws-400) renders `{{token}}`s and the Start Test button as atomic Quill embeds, so
  they can be moved or deleted but never half-typed. Two things come with it: any custom `formats` list
  must carry `PLACEHOLDER_FORMATS` or the chips vanish on save, and the editor's first-render
  re-serialisation has to reach the page through `onNormalize` (which moves the dirty-check baseline)
  rather than `onChange` (which would mark an untouched form dirty). See
  [INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md).

**Two tests are hidden by title, in the client only** (`src/constants/testConstants.js`, ws-359):
`HIDDEN_TEST_TITLES` drops *FAA Color Vision Test* from the admin Tests listing and
`ORG_EXCLUDED_TEST_TITLES` drops it from the org "allow test" picker. Both are `Set`s keyed on the
**exact title string**, and the backend enforces neither — the API still returns and accepts the test.
Renaming that test in the `tests` table un-hides it here *and* changes its diagnosis path server-side
([TEST_EXECUTION_CONTEXT](CONTEXT/TEST_EXECUTION_CONTEXT.md)); the title is load-bearing in both repos.

---

## Login as User removed (WS-538, merged 2026-12-10, frontend PR #535)

Frontend only — **the backend impersonation routes are unchanged** (`POST api/impersonate/{id}`,
`POST api/stop-impersonate/{id}`, `AuthController::impersonateUser()`), so they still work for any caller
with a super-admin token. The SPA simply no longer starts a session.

Removed (`e7d21c6`, `0855b23`):

- The **Login as User** action on Users (`pages/users/Users.js`) and Integrated Partners
  (`pages/Organisation/Organisation.js`), and the `onLoginAsUser` prop + button from
  `userManagementColumns.js`, `organisationColumns.js`, `adminColumns.js`, `dashboardColumns.js`
  (`DESKTOP` / `FiMonitor` icon imports dropped with them; `restrictedIpsColumns.js` tidy-up too).
- `?impersonateToken=` handling: `getQueryParamToken()` and tier 2 of the request interceptor in
  `apis/AxiosInstance.js`; the URL half of `isSuperAdminLogin` in `pages/AuthInit.js`.
- `useAdminLogin().loginAsUser`, `getLoginToken`, `isLoading` (`hooks/UseAdminLogin.js`) and the
  `getImpersonateToken` thunk (`redux/slices/impersonateSlice.js`) — dead once the buttons went, and
  broken anyway: it still minted a token and opened `/user-panel?impersonateToken=…`, which the popup
  would ignore and open **as the admin** while looking like it worked.

Kept, deliberately: `stopImpersonate` thunk, `useAdminLogin().closeWindow`/`stopImpersonateSession`,
`WindowManager`, the `sessionStorage.impersonateToken` interceptor tier, `isSuperAdminLogin` and every
"hide while impersonating" guard (purchase, logout, expiry popup, impersonate border). They end or
honour a session that was already open when the deploy landed; with no entry point left they are
otherwise inert.

- ☠️ **Do not re-add a `?impersonateToken=` reader** to restore the feature: that is exactly the
  "a link silently switches your tab to another account" hole this ticket closed. If Login as User comes
  back, hand the token to the popup another way (e.g. `postMessage` to a known origin).
- ☠️ **The remaining guards are now effectively dead code.** Removing them is a separate cleanup; do not
  assume `isSuperAdminLogin` can be true in a fresh session when testing.
- The backend still exposes `api/impersonate/{id}` — removing or locking it down was out of scope
  (backend follow-up, not done).

---

## Terminology, Contact page, Admin screen (2026-10-12, merged: frontend PR #445)

UI strings: patient -> Test Taker, Patient ID -> Unique Identifier (optional), Organization -> Integrated Partner,
Inactive -> Restricted via the shared `StatusBadge` (`misc.js:22`), which **also relabels inactive tests** on the Tests
list (`testColumns.js:34-36`; `EditTestForm.js:172` still says "Inactive"). `ContactPage.js`: email
Help@WaggonerDiagnostics.com, phone +1 (949) 396-1694 (no ext); TCV-Website used info@waggonerdiagnostics.com until `ws-690` (TCV-37, 2026-11-26) removed every published address in favour of its own `/contact` form ([WEBSITE.md](WEBSITE.md#contact-us-form--apiwebsite-contact-ws-690--tcv-37-2026-11-26)) — which is **not** this `ContactPage.js` and does not go through HubSpot.
`Admin.js` stops passing `onLoginAsUser` (the column renders Log-in-as only when passed, `userManagementColumns.js:125-135`). ⚠️ Superseded by WS-538 (2026-12-10): Log in as User is gone from **every** screen and `onLoginAsUser` no longer exists.
☠️ Manage Credits was deleted from the shared `userManagementColumns.js` itself, so the customer `Users.js` page lost it
too; `Users.js:142-145` `handleAddCredits` is dead ([CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md)). `organisationColumns.js`
keeps Manage Credits for orgs. ~~With `onLoginAsUser` passed, a row renders two `um-action-divider`s back to back
(`:133`, `:139`) — cosmetic leftover.~~ Moot since WS-538 removed the button. `OrganisationModal.js` no longer has `run_test_on_subdomain` (removed from
`initialForm`, the `Organisation.js` payload, `organisationUtils.js` and `validations.js`), and the "Run Test On
Subdomain" option checkbox is hidden via `HIDDEN_OPTION_NAMES` (`OrganisationModal.js:31`). Route paths unchanged.

- ☠️ **Label-keyed nav:** `Header.js:215` picks the password-gated Test Takers nav button by `item.label === "Test Takers"`.
  Renaming the label silently drops the password gate — key it on path (`PATIENTS_PATH`).
  `Sidebar.js` `ROLE_LABELS[4] = 'Integrated Partner'`; menu title "Integrated Partners".
- Export scope wording is duplicated in backend `PatientXlsxExport` (`:129-131`) and `constants/patientExport.js`
  (`:107-111`); both say "test takers" — change them together.
- ☠️ `OrganizationPatient.js:56` matches an error message that the backend never sends — see
  [ERROR_HANDLING](ERROR_HANDLING.md#message-changes-2026-10-12-merged-backend-pr-315--frontend-pr-445).

## Tabular User Tests report (2026-10-12, merged: frontend PR #445)

`src/pages/Reports/UserTests.js` rewritten from a card grid to `TableWithGlobalFilter`: search, Filter dropdown (date range + status), server-side pagination/sorting, Columns chooser (required columns locked; selection persisted in localStorage `tcv.userTestsReport.columns`), Export selected / all, per-row View and a per-row **"Export"** button (full test history; label shortened from "Export full test history" in PR #459 because it clipped in the Actions column — the `title` tooltip still says "Export this Test Taker's full test history", and `UserTests.test.js` now finds the row button by that tooltip). Contract: [REPORTING_CONTEXT](CONTEXT/REPORTING_CONTEXT.md).

- State: `redux/slices/reports/userTestsTableSlice.js`, registered as `userTestsTable` in `store.js`.
- `utils/columns/userTestsTableColumns.js`: column ids **must stay in sync with backend `UserTestsReportService::TABLE_COLUMNS` keys**. Distinct from `userTestsColumns.js` (detail page).
- Styling: `um-header` classes, bordered card like `DiscountCodeReport.scss`; `UserTest.scss` carries the **shared global `.filter-dropdown` / `.export-dropdown`** styles (also imported by `DiscountCode.js` and `UserTestDetail.js` — check all three screens); cells ellipsis at 240px.
- No UI for `test_id` / `user_id` / `organization_id`. `patient_id` is not even in the slice's `FILTER_KEYS` (`userTestsTableSlice.js:6`), so the SPA can never send it.
- The card list is gone. The `list-patients-having-tests` endpoint and `redux/slices/reports/patientTestsSlice.js` remain but have **no page consumer** (only registered in `store.js`); `userTestsReportSlice` is still used by `UserTestDetail.js`. ⚠️ The list screen's **PDF export was removed**: table export and history export are xlsx only (no `format` sent).
- `loadSelectedColumns()` drops unknown stored ids, re-adds required ones, falls back to all (`userTestsTableColumns.js:28-41`) — old localStorage values are tolerated.
- Exports send the applied filters plus the current sort, never the page (`UserTests.js:170-172`). The list fetch ignores stale responses via `listRequestId` (slice `:117-133`).
- ⚠️ The View action puts the **decrypted Test Taker name in the URL** (`/reports/user-tests/patient/:id/:name`, `UserTests.js:186-189`), as the old card list did — PHI in browser history / logs.


## SPA route grants for CUSTOMER and ORGANIZATION trimmed (2026-11-03)

`constants/routeConfig.js` used to grant the Super Admin pages to the other roles, so typing `app/users` or `app/organisation` opened them for an organization user. Removed: `/dashboard`, `/users`, `/organisation` from `ORGANIZATION`; `/dashboard`, `/users`, `/admin`, `/pricing`, `/tests` from `CUSTOMER`. Those paths now fall through to `NotFound`.
- `pages/AuthInit.js`: the post-hydration redirect from a public path now sends only `SUPER_ADMIN` to `/dashboard` and every other role to `/user-panel` (it used to send everything except `CUSTOMER` to `/dashboard`, which would 404 an organization user).
- ⚠️ Still client-side only: `ProtectedRoute` checks authentication, not role, and `userType` is seeded from `localStorage` (`loginSlice.js:210`), so editing it renders the page shell. The data is protected by the backend change in [S-22](SECURITY.md#s-22--any-signed-in-account-can-promote-itself-to-super-admin-through-put-apiusersid).
- Branch `fix/protected-routes-03nov` (frontend `8210531`, committed, unmerged; contains develop through #450). `constants/routeConfig.test.js` (existing, Settings > Profile only) was not extended to cover these grants.
- `pages/Setting/Profile.js` (Settings > Profile, Customer and Organization only, linked from the sidebar user menu): the Email field is `disabled`, because `PATCH api/users/{id}` ignores `email` for a non-admin self-edit (backend `d6553d46`). The form still posts the unchanged value.

## Settings: Super Admin Profile removal & Email Templates dropdown (2026-10-12, merged: frontend PR #445)

**Settings > Profile is gone for Super Admin only.**
- `constants/routeConfig.js`: `"profile"` removed from `childRoutes["/settings"]` for `SUPER_ADMIN` (customer/org keep it). That alone drops the sidebar submenu item (Sidebar filters by `tab`) and unregisters the route.
- `router/Router.js`: for `userType === SUPER_ADMIN` the `/settings` route gets an `index` redirect and a `profile` redirect, both to `SUPER_ADMIN_SETTINGS_HOME = /settings/restricted-ips` (first remaining item). Without it `/settings/profile` would 404.
- `Sidebar.js` (expanded and collapsed user menu) and `Header.js` hide the avatar-menu "Profile" entry when `userType === SUPER_ADMIN` (impersonating super admins, `isSuperAdminLogin`, keep it). `Profile.js` still exists; its `navigate(..., { from: '/settings/profile' })` calls are now unreachable for Super Admin.
- Test: `constants/routeConfig.test.js`. The Router redirect itself has no test.

**Email Templates page (`pages/Setting/TestEmailTemplates.js`) is now a dropdown.**
- Options come from `GET api/test-email-templates` -> `data.available` (ordered `[{key,label,source}]`), kept in `adminTestEmailTemplateSlice` (`available`, `systemTemplates`, `systemSaving`). The frontend hard-codes no template list. Eight options today: Test Invitation (Test Taker), Test Invitation (Integrated Partner), Test Link Resent, Start or Resume Test Link, Verify Email Address, Set Password for a New Account, Password Reset, Integrated Partner Test URL.
- **Default selection:** the option whose key/label matches `/welcome/i`, else the first. **No Welcome template exists in the backend** (checked 2026-10-12), so today the default is the first option, "Test Invitation (Test Taker)". Decision pending with the user.
- Two kinds of editor: `test_link` / `org_test_link` keep the original inline sections (only the selected one renders; state lives in the page); every `source: 'email_template'` option renders `SystemEmailTemplateEditor.js` (subject + the same `RichTextEditor` with `lockPlaceholders` and `linkTokens`, placeholder info banner, Save/Cancel, last-modified). **No preview** (neither editor has one).
- **Discard guard:** changing the select with unsaved edits (either kind) opens a `showPopup` "Discard Changes"; the select stays on the current template until Discard. The system editor reports dirtiness up via `onDirtyChange` (ref), and its baseline moves on save and on the editor's first-render normalise.
- Save goes through thunk `updateSystemEmailTemplate` -> `PUT api/test-email-templates/system/{id}`; client validation requires the template's required link placeholder (`placeholders[*].required`); the server validates again.
- Select style: bootstrap `form-select` (as `UserTests.js`); header uses `um-header`.
- Tests: `TestEmailTemplates.test.js` (list/order, Welcome default, switch, discard guard, save endpoint, required-placeholder refusal; RichTextEditor stubbed as a textarea) and the `linkTokens` block in `richTextEditor/emailPlaceholders.test.js`.

**Quill `linkTokens` mode (`richTextEditor/emailPlaceholders.js`, `RichTextEditor.js`).** Quill's link sanitiser rewrites `href="{{reset_url}}"` to `about:blank`. The Test Invitation editor already dodged this with a `testLink` chip blot for `{{verification_link}}`; the blot now carries a `token` (`data-token`), and `toEditorHtml(html, { linkTokens, healBareLink })` / `toTemplateHtml(html, { healBareLink })` take options (defaults reproduce the old behaviour exactly). `RichTextEditor` prop `linkTokens` (array of names without braces) switches on account-email mode: `<a href="{{token}}">` becomes an atomic chip and is written back as an anchor with the standard button style, **except** an anchor whose text is the token itself (the "copy and paste" fallback), which is written back unstyled. A bare `{{token}}` is left as text (not healed into a button); the server re-anchors it (`EmailContent::anchorPlaceholders`).
- Lost on an edit round trip: inline `style` on non-link elements, `target="_blank"`, and a custom style on a labelled link (replaced by the standard button style). Header and footer (`EmailSignature::HTML`) are separate columns and are never loaded into the editor.

## Review fixes: export errors & template fallback (2026-10-13, merged: frontend PR #445)

- `exportUserTestsTable` / `exportTestTakerHistory` (only these two, `userTestsTableSlice.js:21-38`, `:141-146`) parse a Blob error body into `{message}` (`exportErrorPayload`: `message`, else first `errors` entry, else `err.message`). Their `rejected` case does not write `s.error`; `UserTests.js` `runDownload` (`:162-168`) shows the one popup. Discount Code and `userTestsReportSlice` exports are unchanged.
- `TestEmailTemplates.js`: if `available` is empty after load it falls back to `test_link` / `org_test_link`; if still nothing it shows "No email templates could be loaded." with a Retry button. For non-Super-Admins `available` carries no account-email entries (backend gating). The fallback only runs once `templates.test_link || templates.org_test_link` has loaded (`loaded`/`options` memo); before that, or after a failed fetch, the empty state shows. Covered by `TestEmailTemplates.test.js` (`:82` fallback, `:91` empty state + Retry).


## 2026-10-28 QA fixes (uncommitted)

- `pages/ResetPassword.js`: on mount dispatches `verifyResetToken({token, email})` (new thunk in `redux/slices/auth/loginSlice.js`,
  `POST api/password/verify-reset-token`, `skipErrorPopup`). `linkStatus` = `checking` (spinner) / `valid` (existing form) /
  `expired` ("Link Expired", links to `/forgot-password` and `/login`). Missing `token`/`email` in the URL = expired, no call.
  ⚠️ Any rejection, including a network error or 500, shows "expired". `pages/ResetPassword.test.js` added.
- `UserPannel/PatientTestList/PatientTestList.js`: button "Resend Test" -> "Resend Test Email"; "Resent <date>" line from
  `last_resent_at` when `resend_count > 0`. `redux/slices/tests/patientTestSlice.js` stores `last_resent_at` on resend.
  `PatientTestList.test.js` added.
- `UserPannel/PatientPage/InvitedPatientsTab.js`: "Resent <date>" line from `last_sent_at`; its button still reads "Resend Test".
- Backend counterparts: [INVITATION_CONTEXT](CONTEXT/INVITATION_CONTEXT.md#2026-10-28-qa-fixes-uncommitted),
  [AUTH_CONTEXT](CONTEXT/AUTH_CONTEXT.md#2026-10-28-qa-fixes-uncommitted).

## Get Test Credits popup (WS-698, 2026-12-02, PR #519 — unmerged)

Full behaviour, API fields and traps: [CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#get-test-credits-popup--the-enterprise-enquiry-ws-698-2026-12-02-merged-backend-pr-397-frontend-prs-519520). The parts you will trip over in the SPA:

- **Gate is in `Home.js`**, not in the popup; the popup is controlled (`show`, `onClose`). New slice fields:
  `userCredits.hasPurchased` (`null` until read — fails closed) and `enterpriseEnquirySent`.
- **Dismissal flag = `src/constants/creditsPopup.js`**: `localStorage` `tcv_credits_popup_dismissed:<userId>` whose value is a
  fingerprint of the login token. It is read by the **marketing site's** login too (shared localStorage), which is why it is
  token-tied rather than cleared on logout. `AxiosInstance`'s 401 branch, `loginUser.fulfilled` and `logoutSuccess` call
  `clearCreditsPopupDismissed()` as tidy-up. Do not add a `storage` listener (closes the payment step mid-payment).
- **`markPurchased`** must be dispatched on any new payment-success path, or Home flashes the popup until the balance refresh lands.
- `PaymentStatus` labels follow `checkoutState.returnTo`: set (popup orders, `'/user-panel'`) ⇒ "Go to Home now", else "Go to Credits now".
- `src/apis/miscApis.js`: `getEnterpriseEnquiryStatus()` (`GET api/contact/enterprise-status`, `skipErrorPopup`); `submitContactForm`
  already passes `skipErrorPopup`, so the 429/409 handling is in `GetCreditsPopup.contactEnterprise`.
- Tests: `GetCreditsPopup.test.js`, `constants/creditsPopup.test.js`, `userCreditSlice.test.js`. `Home.js` gating has no test.
  ⚠️ `src/App.test.js` fails on a clean checkout (cannot resolve `react-router-dom`) — unrelated.

## Credits expiry UI (WS-670, merged 2026-12-10, frontend PR #527)

Backend contract and rules: [CREDITS_CONTEXT](CONTEXT/CREDITS_CONTEXT.md#credits-expiry-ws-670-merged-2026-12-10). SPA pieces:

| Piece | File | What |
|---|---|---|
| Expiring-soon popup | `pages/UserPannel/CreditsExpiryPopup/` (mounted in `Header.js`) | Only on `/user-panel` and `/user-panel/credit` (`EXPIRY_POPUP_PATHS` / `showsExpiryPopup()`); hidden when `isSuperAdminLogin`; static backdrop, no Esc. **Frontend PR #539 (open 2026-12-14):** once per login via `isExpiryPopupDismissed` / `markExpiryPopupDismissed` (`constants/creditsPopup.js`, token-fingerprinted `localStorage`); title "Credit expiry reminder"; **Dismiss** (was Close) / Buy Credits; Buy Credits hidden while Unlimited is live |
| Slice | `redux/slices/userCredits/userCreditSlice.js` | `expiringSoon` from `GET api/user/credits`. Before PR #539: `markExpiryPopupSeen` thunk → `POST api/user/credits/expiry-popup/seen`; **PR #539 removes the thunk** (backend PR #417 removes the route) |
| Day maths | `utils/creditExpiry.js` | `dayOf` / `utcToday` / `isPastDay` — compare `YYYY-MM-DD` strings in UTC; ☠️ never `new Date('YYYY-MM-DD')` (UTC midnight = previous evening in the US) |
| Refund copy | `utils/creditRefund.js` | neutral `REFUND_CONFIRM_NOTE`; `refundOutcomeMessage()` from `credits_refunded` / `refund_reason`. `revokeCredit` thunk now resolves an object, not the status string |
| Expired invitations | `PatientPage/InvitedPatientsTab.js`, `utils/testActionAvailability.js`, `utils/invitationErrors.js`, `utils/invitationLinkProblem.js` | "Expired" badge, disabled Resend/Revoke with tooltip, "Credits Expired" popup, taker dead end on `INVITATION_CREDITS_EXPIRED` |
| Manage Credits | `pages/AddCredits.js`, `utils/columns/addCreditsColumns.js`, `utils/validationSchema/validationSchemaAddCredits.js` | Amount Paid (required) + Note (≤ 500, live counter); `formatAmountPaid()`; Delete disabled on expired grants |
| Copy | `CreditPage.js`, `CheckOutPage/Checkout.js`, `GetCreditsPopup.js` | "Credits are valid for 12 months from the date of purchase."; Expires on shown `MM-DD-YY` |

## Settings ▸ Profile address validation (merged 2026-12-15, frontend PR #544)

Branch `fix/profile-page-address-validation` (`81727ee` → `0eee098` → `c5ecc99`), merged to `develop` as
`c832edd`. Frontend only, no backend change. Before this PR `validateProfile` checked only name and phone,
so a cleared Address or Zip reached `PUT /api/profile` and came back as one 422 popup with no field marked.

**Rules now in `utils/validation.js` → `validateProfile(profile, { hasStates })`** (they match backend
`UpdateProfileRequest.php:35-46` exactly):

| Field | Rule | Message |
|---|---|---|
| Address | required (trimmed), ≤ 500 | "Address is required" / "…at most 500 characters" |
| City | required (trimmed), ≤ 255 | "City is required" / "…at most 255 characters" |
| Country | required | "Country is required" |
| State | required **only when** `hasStates` | "State is required" |
| Zip Code | required (trimmed), ≤ 20, **no format rule** | "Zip code is required" / "…at most 20 characters" |

`ProfilePage.js`: `*` on the labels, inline `.error-text` under each field, changing Country clears
`state_id` (`handleCountryChange`, as Register does), and State is hidden in place
(`visibility: hidden`, `aria-hidden`) when the chosen country has no states.

☠️ **Three decisions from review — don't undo them:**
1. **Validation runs only when `profileForm.hasChanges`.** A tests-only save (Organization test visibility via
   `bulkUpdateAssignment`) sends no profile request, so it must not be blocked by an incomplete stored address.
   The first commit ran it on every save and broke that for legacy accounts.
2. **Zip is `max:20` with no letters/numbers rule — deliberately looser than signup.** Register,
   `NewUserModal`, `OrganisationModal` and the website `AuthModal` keep letters/numbers ≤ 10, but stored zips
   from admin-created or older accounts (`12345-6789`, `SW1A 1AA`) are valid to the backend. Using the signup
   rule here would block those users from saving even a phone change.
3. **Every address field is checked on each profile save, not only edited ones.** `0eee098` checked edited
   fields only; `c5ecc99` reverted that, because the whole profile is sent and the backend validates all of it
   anyway — skipping unedited fields only swapped an inline error for the opaque 422 popup.

Consequence: a user whose stored address is incomplete must complete it before **any** profile save
(this was already true at the backend; it is now shown inline). Still open (nits, not fixed): values are
trimmed for validation but sent untrimmed (relies on Laravel `TrimStrings`); a backend 422 is still one
popup, not mapped to fields (see [Error handling](#error-handling)). Tests: `utils/validation.test.js`
(pure function only — nothing covers the `ProfilePage` save flow).
