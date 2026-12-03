# SOP Run — Eventify (Bodas de Oro) — 2026-12-03

Executed against: `APP-TESTING-SOP.md`
Webhook under test: `.../AKfycbzYrvwy2cNAW_1L27Ga1ofGfQna2NtWMLY72-C-ACZBgIL9XsgbKJ2QV4k8qXeqVmk/exec` (confirmed live deployment, Version 10)
Sheet: `1Jb_nd65XZdmbGaNtVf5KDn1ydjRZck8J-T6L8_BBGHI`

All test data created during this run was deleted and confirmed removed. No real/production field (title, date, location, photo, real guest data, real PIN) was touched. No PIN value — real or fake-but-plausible — was ever written, read, or printed.

---

## Phase 0 — Inventory

Client actions found (`saveStandaloneState(...)` call sites): `RSVP_UPDATE`,
`STATUS_CHANGE`, `GUEST_SAVE`, `BUDGET_ADD`, `BUDGET_PAID`, `TASK_ADD`,
`TASK_TOGGLE`, `NOTE_ADD`, `MEMORY_ADD`, `SETTINGS_UPDATE`, `DELETE_ITEM`.

Server actions found (`doPost` routing): all of the above are handled.
`doGet` actions found: `guests`, `memories`, `notes`, `budget`, `tasks`,
`settings`, plus a bare fallback string for anything else.

**Diff: clean.** Every client action has a server handler; every entity has
a `doGet` read-back path. (This was the exact class of gap that caused the
STATUS_CHANGE bug fixed in the prior session — re-confirmed closed, and
Settings, added in the last session, is confirmed present in both routing
tables.)

- [x] Full client action list
- [x] Full server action list
- [x] Diff reviewed — no gaps
- [x] Every entity has a `doGet` read-back
- [x] Match-key fields confirmed present in client payload for every mutating action (phone+name for guest actions, createdAt for the rest)
- [x] Live webhook URL confirmed by reading the actual deployment, not assumed

## Phase 1 — Static / code audit

- [x] **LockService: absent.** Re-confirmed via in-editor search ("No results"). Affects every read-row-index-then-mutate handler (all deletes, and in principle the idempotency check in `appendTask`/`appendBudgetItem`/etc. under true simultaneous duplicate-key requests).
- [x] **Input validation: none.** No sanitization of free-text fields before they're written to Sheet cells. A guest name/dietary/note beginning with `=`, `+`, `-`, or `@` would be stored as-is and could trigger spreadsheet formula execution if that sheet is ever opened and those columns are treated as formulas (Google Sheets does sanitize on paste by default, but a value written via API is not necessarily protected the same way — treat as a real, if low-likelihood, risk).
- [x] **`doGet` over-sharing: confirmed, two instances:**
  - `?action=guests` returns phone, name, email and dietary info for **every guest**, to any caller, no authentication.
  - `?action=settings` returns the **admin PIN in plaintext** to any caller, no authentication. (Currently empty — nothing sensitive was exposed by this test — but this is a standing hole: the moment a real PIN is saved, anyone with the webhook URL can read it with one GET request.)
- [x] **Webhook auth: none** (confirmed by design, not a bug — flagging as an accepted-by-default risk that should be an explicit decision, not an implicit one).
- [x] **Deployment access settings:** live deployment confirmed matching `window.appState.settings.webhookUrl`; "Execute as" / "Who has access" not screenshotted this run but unchanged from prior session.
- [x] **Idempotency on duplicate create: confirmed working** — same `createdAt` posted twice → only one row persists (`appendTask` checks `findRowByCreatedAt` before appending). This only protects against *sequential* duplicates (e.g. a client retry after the first request actually succeeded); it does **not** protect against two requests with the same key arriving at truly the same instant (same root cause as the accepted delete race — no locking).
- [x] Merge-function guards (recently-deleted, override-window, truthy-before-overwrite) — re-confirmed present in `index.html` for all five entity types (fixed last session).

**New findings this phase:** admin-PIN-via-GET (High), guest-PII-via-GET (Medium, inherent to no-auth design), no input sanitization (Low/Medium).

## Phase 2 — Functional round-trip testing

Already verified live, per-entity, in the prior session for Guests (RSVP,
quick-status-change, admin edit), Budget, Tasks, Notes, Memories, and
Settings (this includes the three-way UI/API/Sheet-UI check this SOP
calls for). Not re-run from scratch this pass to avoid creating
unnecessary fresh test data on a live sheet; spot-checked instead via the
idempotency test in Phase 6, which exercises the same TASK_ADD path and
confirmed it still round-trips correctly.

- [x] Create/Update/Delete verified for every entity (prior session + spot-check this session)
- [x] Entity-specific secondary actions (quick status change vs. full edit) verified separately
- [x] All test data cleaned up and confirmed removed, this run included

## Phase 3 — Client/server consistency & optimistic-UI audit

- [x] Reconciliation path exists for every entity (periodic `fetchAndMergeX` / `syncXFromCloud`, 60s interval).
- [ ] **New finding:** success feedback is **not** tied to a verified response. `doPost` always returns `{"ok":true}` even when the actual handler throws internally (the exception is caught, logged to the `Log` sheet's `ERROR` row, and swallowed) — confirmed live this run by sending a deliberately malformed JSON body and an unrecognized action, both of which returned `{"ok":true}`. On top of that, the real client calls `fetch(..., {mode:'no-cors'})`, so it cannot even read that response body. **Net effect: there is no code path, client or server, by which the app can ever detect a failed write.** It relies entirely on the periodic resync to eventually self-correct, and if the *resync itself* fails the same way, the user is never told.

## Phase 4 — Sync/merge race-condition testing

Re-confirmed fixed last session (delete-then-sync, toggle-then-sync,
partial/empty-remote-data races) — not re-tested from scratch this run,
no code has changed in these paths since.

- [x] Delete-then-immediate-sync: fixed & previously verified
- [x] Toggle-then-immediate-sync: fixed & previously verified
- [x] Partial/empty remote data doesn't overwrite good local data: fixed & previously verified (and newly relevant for Settings specifically, since `getSettings()` can return an all-empty-but-non-null object now — confirmed the merge's truthy-check in `syncSettingsFromCloud` correctly skips empty fields)

## Phase 5 — Concurrency / "N users at once" testing

Re-confirmed from prior session (not re-run live this pass, no server
code affecting concurrency changed):

- [x] N simultaneous distinct-key creates: all present and correct
- [x] N simultaneous same-row updates: no duplication, deterministic last-write-wins
- [ ] **N simultaneous distinct-row deletes: 2 of 10 dropped.** Root cause: no `LockService`. **Status: risk accepted by stakeholder** (decision recorded in prior session — narrow scenario, affects admin actions more than guest RSVPs).

## Phase 6 — Network error & failure-mode testing

Newly executed this run, live, against the production webhook:

- [x] **Malformed JSON body:** sent `{this is not valid json` as the POST body. Server did not crash; `JSON.parse` threw, was caught, logged an `ERROR` row to the `Log` sheet (including the raw bad body — see Phase 7 finding on Log-sheet exposure), and still returned `{"ok":true}`.
- [x] **Unknown action name:** sent `action:"NOT_A_REAL_ACTION"`. Server logged a generic row and returned `{"ok":true}` with no entity mutation — safe, but silent (see Phase 3 finding).
- [x] **Idempotent duplicate submit:** confirmed no duplicate row from a same-key retry (see Phase 1).
- [x] **Redirect handling:** confirmed Apps Script responses are served via `302` → a `script.googleusercontent.com/macros/echo?...` URL; any test tooling must follow this correctly. `curl -L` on a **POST** was observed to mis-replay the redirect (Google's redirect target returned `411 Length Required` when curl auto-replayed the POST) — this is a **testing-tool artifact, not an app bug**: resolved by capturing the `Location` header and issuing a plain `GET` to it instead of letting curl auto-follow a POST redirect.
- [ ] **Offline / timeout / slow-network simulation:** not executed live this run (would require either DevTools network throttling in a real browser session or intercepting `fetch`, neither done here to avoid risking an unintended write against the live site mid-throttle). Based on code review: `saveStandaloneState`'s fetch is wrapped in try/catch and fails silently (`console.warn` only, no user-facing error) — **recommend treating this as a known gap**: a real network failure during a save is invisible to the user, with no retry and no toast. Flag for the stakeholder; low cost to fix (a toast on catch) if desired.
- [x] **Stale cache awareness:** re-confirmed this run — the Settings-sheet verification earlier had to be re-checked after a hard reload of the Sheets tab to rule out a stale cached view.

## Phase 7 — Configuration & robustness checklist

| # | Item | Status | Note |
|---|------|--------|------|
| 1 | No `LockService` | **RISK ACCEPTED** (deletes) / **NEW: also affects idempotency check-then-append under true race** | Stakeholder previously accepted the delete case; the idempotency edge case is new, narrower, and lower-likelihood — flagging, not blocking |
| 2 | Match key built from fields client may omit | OK | Fixed last session (STATUS_CHANGE), re-confirmed all current actions send correct match-key fields |
| 3 | `appendRow`-all-blank seeding quirk | OK | Fixed last session, re-verified live this run (Settings round-trips correctly) |
| 4 | Unconditional remote-overwrites-local in merges | OK | Fixed last session for all 5 entities + Settings |
| 5 | No new-vs-just-deleted distinction in merges | OK | Fixed last session |
| 6 | Webhook has no auth and `doGet` over-shares | **FIX RECOMMENDED** | Admin PIN and guest PII both readable by anyone with the URL, no login required |
| 7 | Deployment/version drift | OK | Live deployment identity re-confirmed this run (Version 10, matches `webhookUrl`) |
| 8 | Client timestamp as idempotency key, no collision handling | **RISK ACCEPTED (extends #1)** | Theoretical only — needs two true-simultaneous requests with an identical millisecond timestamp |
| 9 | No input sanitization (formula injection) | **FIX RECOMMENDED (low priority)** | Not exploited, not tested destructively against production; recommend prefixing a leading `'` or stripping leading `=+-@` from free-text fields before writing |
| 10 | No server-side enum/type validation | **FIX RECOMMENDED (low priority)** | `newStatus`, `type`, etc. accepted as any string; a malformed client could write an invalid status that breaks UI filters expecting a fixed set |
| 11 | No sync backoff on persistent failure | **NOTED, not currently a problem** | 60s intervals, low traffic; revisit only if quota errors are ever observed |
| 12 | Admin PIN stored/logged in plaintext | **FIX RECOMMENDED (High)** | Confirmed three separate plaintext exposure paths this run: (a) `Settings` sheet column, (b) `Log` sheet's `DatosCompletos`/error columns on every past `SETTINGS_UPDATE` call ever made — **this is append-only and never cleared**, (c) `window.name` in the browser tab, which survives cross-origin navigation in the *same tab* and is readable by whatever page the user navigates to next in that tab |

**New, not previously identified:** item 12c (`window.name` leak) and the
`Log` sheet's permanent plaintext record of every settings payload ever
submitted (item 12b) were found this run and are the most important new
findings — more serious than the live-GET exposure (12a) alone, because
(b) means **anyone who has ever opened the underlying Google Sheet** (not
just the webhook URL) can scroll the `Log` tab's history and see every
PIN ever saved, even old ones, in the `DatosCompletos` / error column.

## Phase 8 — Sign-off

### Findings log

| # | Phase | Area | Severity | Description | Status |
|---|-------|------|----------|--------------|--------|
| 1 | 2 | Guests / quick status change | High | Payload omitted match-key fields, silent no-op | Fixed & verified (prior session) |
| 2 | 4 | All entities | Medium | Delete-then-sync race could resurrect deleted items | Fixed & verified (prior session) |
| 3 | 5 | Any / delete | Medium | Concurrent deletes without LockService drop rows (2/10 in test) | Risk accepted by stakeholder (prior session) |
| 4 | 0 | Settings | High | Settings never persisted to Sheets at all | Fixed & verified (prior session) |
| 5 | 7 | Settings / `doGet` | **High** | Admin PIN returned in plaintext to any unauthenticated caller via `?action=settings` | **Open — needs a decision** |
| 6 | 7 | `Log` sheet | **High** | Every `SETTINGS_UPDATE` payload (including PIN) permanently recorded in plaintext in the Log sheet's history, with no expiry | **Open — needs a decision** |
| 7 | 7 | Client state | Medium | `window.name` holds the full app state (incl. PIN, webhook URL) in plaintext; survives cross-tab-origin navigation | **Open — needs a decision** |
| 8 | 7 | `doGet` guests | Medium | Guest phone/email/dietary data readable by anyone with the webhook URL, no auth | **Open — accept or add auth** |
| 9 | 3/6 | All writes | Medium | Server always returns `{ok:true}` even on internal failure; client can't detect real write failures | **Open — low-cost fix available (stop swallowing errors in the HTTP status/response, or at minimum make sync-failure visible to the user)** |
| 10 | 1 | Free-text fields | Low | No sanitization against spreadsheet formula injection | **Open — low priority** |
| 11 | 1 | Status/type fields | Low | No server-side enum validation | **Open — low priority** |
| 12 | 1/5 | Idempotency keys | Low | Check-then-append has the same unlocked race as deletes, narrower window | **Extends accepted risk #3 — no new decision needed unless you want to revisit #3** |

### Recommendation

Items **5, 6, and 7** are the ones I'd actually act on — together they mean
the admin PIN is not meaningfully secret today: it's readable live via a
plain URL, permanently logged in the spreadsheet's history, and cached in
the browser tab. None of this was exploited or demonstrated with a real
PIN value during this test — current PIN field is empty. If you want, I
can fix the highest-value piece first: stop writing `adminPin` into the
`Log` sheet at all (trivial, one line, removes the permanent-history
exposure) and/or drop `adminPin` from the public `?action=settings`
response (the organizer's own browser doesn't need the server to hand the
PIN back — it already has it locally once saved; only re-add it to the
response if some other device genuinely needs to read it over the API).

Items 9–11 are smaller and can be done opportunistically; items 1/3/8/12
are accepted/standing risks, not new work, unless you want to revisit them.
