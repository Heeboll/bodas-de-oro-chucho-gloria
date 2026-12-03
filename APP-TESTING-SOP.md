# SOP: Testing a Google Apps Script Webhook + Sheets-Backed Web App

**Applies to:** single-page apps that store state client-side (localStorage /
`window.appState`) and sync it to a backend made of a Google Apps Script
web app (`doGet`/`doPost`) writing to a Google Sheet (one tab per entity:
Guests, Budget, Tasks, Notes, Memories, Settings, Log, etc.), reached over
HTTP from the browser, often via `fetch(..., {mode: 'no-cors'})`.

**Audience:** this SOP is written to be followed mechanically, by a human
tester or by an AI agent with shell + browser access. Every phase ends with
a pass/fail checklist. Do not skip a phase because "it looks fine" — the
bugs this SOP exists to catch are exactly the ones that look fine in the UI
and are wrong in the data.

**Non-negotiable safety rule:** this is usually a *live, production* app.
Never write real secrets (admin PINs, real API keys, real payment info)
into test payloads. Never leave test/placeholder data in a field a real
user could see (title, dates, names, photos) — always clean up in the same
session, immediately after verifying. Prefer testing during low-traffic
windows. If a field round-trips through client merge logic, confirm whether
empty/falsy values are safe no-ops (see Phase 4) before using them in tests.

---

## Phase 0 — Inventory (do this first, always)

Goal: build a complete map of every client→server action and every
server-side handler, so gaps are visible before you start clicking.

1. In the client code, grep for every call to the sync/webhook function
   (e.g. `saveStandaloneState(`, `fetch(webhook`). List every distinct
   **action name** sent (e.g. `BUDGET_ADD`, `STATUS_CHANGE`,
   `SETTINGS_UPDATE`, `DELETE_ITEM`).
2. In the server code (`Code.gs`), grep for the `doPost` if/else-if chain
   and the `doGet` action switch. List every action name it actually
   handles.
3. **Diff the two lists.** Any client action with no matching server
   branch is a silent no-op bug (the UI will show success; the Sheet will
   never change). Any server branch with no client caller is dead code —
   note it, don't assume it's unused without checking admin/legacy flows.
4. For every entity (Guests, Budget, Tasks, …) confirm all four CRUD verbs
   exist end-to-end: client call → server handler → sheet write → `doGet`
   read-back. A common gap is "create/update/delete exist, but there's no
   `doGet` action to read it back," which makes the write unverifiable
   from outside the browser.
5. Identify the **match key** each update/delete handler uses to find its
   row (e.g. `createdAt`, or a composite key like `phone|name`). Confirm
   the client actually sends the fields that key is built from. This one
   check catches an entire class of bug (see Finding #1 below) — do not
   skip it.
6. Record: webhook deployment URL(s) in use (there may be more than one
   deployment; confirm which one `window.appState.settings.webhookUrl`
   actually points at — don't assume the newest deployment is the live
   one), the Spreadsheet ID, and the Apps Script project ID.

**Phase 0 checklist**
- [ ] Full list of client action names
- [ ] Full list of server-handled action names
- [ ] Diff reviewed, gaps logged as findings
- [ ] Every entity's CRUD path confirmed end-to-end including a `doGet` read-back
- [ ] Every mutating handler's match-key fields confirmed present in the client payload
- [ ] Live webhook URL and Sheet ID confirmed (not assumed)

---

## Phase 1 — Static / code audit

1. Search the server script for `LockService`. If absent, every
   read-modify-write handler (anything that does "find row index, then act
   on that index," e.g. delete, or any multi-step update) is a candidate
   for a concurrency race — flag it now, confirm empirically in Phase 5.
2. Search for input validation on the server: does it trust `p.phone`,
   `p.name`, `p.amount` etc. as-is, or coerce/sanitize? Untrusted numeric
   fields written straight into a Sheet formula-capable cell are a
   spreadsheet-formula-injection risk (a guest named `=IMPORTXML(...)` or
   starting with `=`/`+`/`-`/`@`).
3. Check `doGet`: does any action return the **entire** sheet, including
   columns a browser shouldn't need (e.g. admin PIN, other guests' phone
   numbers)? Apps Script web apps have no per-field auth — anyone with the
   URL can call any `doGet` action. Confirm nothing sensitive is returned
   to an unauthenticated caller.
4. Check how the webhook URL itself is protected. By default there is
   **no authentication** — it's "security by obscurity" (unlisted URL).
   Confirm whether that's an accepted risk or whether a shared secret /
   token check is expected in the payload.
5. Check the deployment's "Execute as" / "Who has access" settings (Apps
   Script → Deploy → Manage deployments). Confirm it matches intent
   (usually "Execute as: me," "Anyone" for a public RSVP-style app).
6. Check for idempotency: if the same `createdAt`-keyed create request is
   sent twice (double-click, retry after timeout), does the server create
   a duplicate row or update in place? Confirm the intended behavior and
   test it in Phase 2.
7. Check client-side optimistic-update code for "merge from remote"
   functions (`fetchAndMergeX`, `syncXFromCloud`). For each, confirm:
   - it has a way to distinguish "I just deleted this locally" from "this
     is a genuinely new remote row" (otherwise: delete-resurrection race,
     see Finding #2);
   - it has a way to avoid overwriting a field the user *just* changed
     locally with stale data from a sync that was already in flight
     (otherwise: toggle-overwrite race, see Finding #3);
   - it only overwrites a local field when the remote value is non-empty/
     meaningfully different, not unconditionally (otherwise a blank/partial
     remote record can wipe out good local data).

**Phase 1 checklist**
- [ ] LockService presence checked; all read-modify-write handlers flagged if absent
- [ ] Server-side input validation / formula-injection risk checked
- [ ] `doGet` reviewed for over-sharing of sensitive columns
- [ ] Webhook auth model confirmed (none / shared secret / other) and accepted
- [ ] Deployment "Execute as" / access settings confirmed
- [ ] Idempotency behavior on duplicate create confirmed
- [ ] Every merge function checked for: delete-race guard, override-window guard, truthy-before-overwrite guard

---

## Phase 2 — Functional round-trip testing (per entity, per verb)

Do this for **every** entity × **every** verb (Create, Read, Update,
Delete, plus any entity-specific action like a status-change or a
toggle). Never trust the UI alone — the UI shows the *optimistic* local
state. The Sheet is the source of truth.

For each (entity, verb) pair:

1. Note the entity's current state via a direct `GET` (curl or browser) —
   this is your "before."
2. Perform the action through the real UI (click the real button).
3. Confirm the UI shows the expected optimistic result.
4. **Independently** re-fetch via `GET` (curl, bypassing the browser) and
   confirm the Sheet actually changed as expected. This step is what
   catches "UI says success, Sheet never updated" bugs — they are common
   and otherwise invisible.
5. Open the Sheet UI directly (reload the tab) and visually confirm the
   same thing a third way. Three independent confirmations (UI, API read,
   spreadsheet UI) for anything you're about to sign off on.
6. Clean up any test data you created (delete it, confirm via `GET` that
   it's gone).

Repeat for every entity-specific quirk, e.g.:
- A "quick status change" control that might not be the same code path as
  the full edit form — test both separately, they can diverge (this is
  exactly how a real bug was found: the quick-change control sent a
  different, incomplete payload than the full edit form did).
- Any admin-only action vs. the public-facing equivalent.
- Settings-style single-row config (title/date/location/webhook/PIN):
  confirm a real save populates every field and that a `GET` returns the
  saved object, not a stale/empty default.

**Phase 2 checklist** (repeat the row-set below per entity)
- [ ] Create verified via UI + direct GET + Sheet UI
- [ ] Update verified via UI + direct GET + Sheet UI
- [ ] Delete verified via UI + direct GET + Sheet UI
- [ ] Every entity-specific/secondary action (status change, toggle, etc.) verified separately from the main edit path
- [ ] All test data cleaned up and confirmed removed

---

## Phase 3 — Client/server consistency & optimistic-UI audit

1. For every action that updates `window.appState` optimistically before
   the network call resolves (or when using `no-cors`, where the response
   is opaque and unreadable), confirm there's a reconciliation path: a
   periodic or on-focus sync that will catch a failed write and correct
   the local state. If there isn't one, a failed write is invisible to
   the user forever — log this as a finding.
2. Deliberately break the network mid-action (see Phase 6) and confirm the
   UI doesn't end up permanently out of sync with the Sheet.
3. Confirm toasts/success messages are tied to something real (a resolved
   promise with a parsed, checked response) and not just "the fetch call
   didn't throw" — with `no-cors`, a fetch "succeeding" tells you almost
   nothing about whether the server accepted the request.

**Phase 3 checklist**
- [ ] Every optimistic update has a reconciliation/resync path
- [ ] A simulated failed write is eventually corrected, not permanently stuck
- [ ] Success feedback is tied to a real confirmed response where possible

---

## Phase 4 — Sync/merge race-condition testing

These are the subtle bugs: a background sync interval racing against a
just-submitted user action.

1. **Delete-then-sync race:** delete an item through the UI, then
   *immediately* force a sync (don't wait for the interval — call the
   sync function directly, e.g. from the browser console) before the
   server could plausibly have processed the delete. Confirm the item
   does **not** reappear locally or get re-pushed to the server as "new."
2. **Toggle-then-sync race:** toggle a boolean field (paid/completed),
   then immediately force a sync. Confirm the toggled value holds and
   isn't overwritten by the stale pre-toggle value the sync fetched.
3. **Stale-partial-data race:** force a sync where the remote payload has
   some fields empty/null (e.g. Settings before it was first saved).
   Confirm the merge does not use the empty remote value to clobber a
   good local value — it should only overwrite with non-empty remote
   data.
4. Repeat each of the above with multiple browser tabs/devices open
   simultaneously if the app is meant to support multi-device use.

**Phase 4 checklist**
- [ ] Delete-then-immediate-sync does not resurrect the item
- [ ] Toggle-then-immediate-sync does not revert the value
- [ ] Partial/empty remote data does not overwrite good local data
- [ ] Multi-tab/multi-device scenario re-tested if relevant

---

## Phase 5 — Concurrency / "N users at once" testing

Do this with direct HTTP requests (curl, or a small script), not through
the browser — browser testing can't reliably fire N truly simultaneous
requests, and `no-cors` responses are opaque anyway. See the Appendix for
command templates.

1. **N simultaneous creates, distinct keys:** fire N (e.g. 5–10) create
   requests at once, each with a unique idempotency key (`createdAt`).
   `GET` afterward and confirm exactly N new rows exist, all with correct
   data, no corruption, no loss.
2. **N simultaneous updates, same row:** fire N requests that all target
   the *same* existing row (e.g. toggling the same field back and forth).
   Confirm: exactly one row remains (no duplication), every request was
   accepted (no errors), and the final value is a deterministic
   last-write-wins outcome (acceptable) rather than a corrupted/partial
   write (not acceptable).
3. **N simultaneous deletes, distinct rows:** create N rows, then fire N
   simultaneous delete requests, one per row. `GET` afterward and confirm
   **all N** rows are gone. This is the single most likely place to find a
   real bug if `LockService` is absent (see Phase 1.1) — a
   read-row-index-then-delete-by-index pattern will drop deletes under
   true concurrency because row indices shift between the read and the
   delete. If you find dropped deletes, this is a genuine robustness bug;
   confirm with the stakeholder whether to fix it (add `LockService`
   around the read-index-then-mutate section) or accept the risk (common
   acceptable rationale: this only affects simultaneous admin actions, not
   guest-facing flows, and admins rarely act concurrently).
4. **Mixed-type concurrency:** if time allows, fire a mix of creates,
   updates and deletes across different entities simultaneously, and
   confirm no cross-entity interference (e.g. a Tasks write should never
   affect the Budget sheet).
5. Record exact numbers: requests sent vs. rows confirmed correct. "Mostly
   worked" is not a pass — quantify the failure rate.

**Phase 5 checklist**
- [ ] N simultaneous distinct-key creates: all N present and correct
- [ ] N simultaneous same-row updates: no duplication, no errors, deterministic final value
- [ ] N simultaneous distinct-row deletes: all N actually removed (flag any shortfall)
- [ ] Mixed concurrent load across entities causes no cross-entity interference
- [ ] Exact pass/fail counts recorded, not just "seemed fine"

---

## Phase 6 — Network error & failure-mode testing

Simulate each of these and confirm the app degrades gracefully (clear
error to the user where appropriate, no silent data loss, no permanently
stuck UI state):

- **Offline / DNS failure:** disable network, perform an action, confirm
  the UI either queues/retries or clearly tells the user it failed —
  never silently "succeeds" locally and never syncs.
- **Slow network / timeout:** throttle to a very slow connection, confirm
  there's a reasonable timeout and the UI doesn't hang indefinitely.
- **Double-submit on timeout:** simulate a request that times out
  client-side but actually succeeds server-side, then the client retries.
  Confirm this doesn't create a duplicate (this is why idempotency keys
  matter — re-check Phase 1.6).
- **Malformed/unexpected server response:** confirm the client's
  `res.json()` / parsing code doesn't throw unhandled and crash the sync
  loop if the server ever returns HTML (e.g. a Google login/consent page
  instead of JSON — this happens if the deployment's access level is
  misconfigured).
- **CORS / opaque-response handling:** if using `fetch(..., {mode:
  'no-cors'})`, confirm the team understands the response body is
  genuinely unreadable client-side, and that "success" there only means
  "the browser was allowed to send the request," not "the server accepted
  it." Confirm the app doesn't make correctness-critical decisions based
  on a no-cors fetch not throwing.
- **Redirects:** Apps Script web app execution responses are served via a
  302 redirect to a generated content URL. Confirm any server-side
  scripts/tools used for testing follow redirects correctly (`curl -L`)
  and that this is expected, not treated as an error.
- **Apps Script quota/rate limits:** Apps Script web apps have daily
  execution-time and URL-fetch quotas depending on the Google account
  type. Under sustained load or many retries, confirm the app surfaces a
  clear failure rather than hanging if a quota is hit.
- **Stale cached response:** browsers/Google Sheets UI can show a cached
  view after a server-side change. When verifying a fix, always do a hard
  reload of any tab you're reading state from before concluding "still
  broken."

**Phase 6 checklist**
- [ ] Offline behavior confirmed non-silent
- [ ] Timeout behavior confirmed bounded (no infinite hang)
- [ ] Timeout-then-retry does not duplicate data
- [ ] Malformed/HTML response doesn't crash the sync loop
- [ ] `no-cors` opacity understood and not relied on for correctness
- [ ] Redirect handling confirmed correct in all test tooling
- [ ] Quota/rate-limit failure mode surfaces clearly, doesn't hang
- [ ] Verification reads are done after a hard reload, not from cache

---

## Phase 7 — Configuration & robustness audit (common holes)

Go through this list explicitly; each item is a real, commonly-missed
configuration gap in this class of app:

1. **No `LockService`** on multi-step read/write handlers → concurrent
   request corruption (see Phase 5.3).
2. **Match key built from fields the client doesn't always send** → silent
   no-op updates (the exact bug class found in Phase 0.5 — a quick-action
   button that omits fields the full form includes).
3. **`appendRow` with an all-blank row used as a "seed" placeholder** →
   can fail to register via `getLastRow()`, making "is this the first
   save?" logic non-idempotent. Prefer: don't pre-seed; let the natural
   `getLastRow() < 2` check mean "nothing saved yet," and let the first
   real write (with real, non-empty data) be what populates row 2.
4. **Merge/sync functions that unconditionally overwrite local state from
   remote** → delete-resurrection and toggle-overwrite races (Phase 4).
5. **No distinction between "new remote row" and "row I just deleted
   locally"** → same as above.
6. **Webhook URL has no auth/secret and returns full-entity data on
   `doGet`** → anyone with the URL can read everything (PII exposure) and
   write anything (no write-protection). Decide and document the accepted
   risk level.
7. **Deployment/version drift** — multiple deployments exist, and it's not
   obvious which one is "live." Always confirm the live URL against
   `window.appState.settings.webhookUrl` (or equivalent) before testing a
   fix, not just "the newest version I deployed."
8. **Client trusts its own clock/timestamp as the idempotency key** with
   no server-side collision handling — two clients creating an item in
   the same millisecond (rare but possible, e.g. scripted/bulk use) could
   collide.
9. **No input sanitization** → spreadsheet formula injection via
   leading `=`/`+`/`-`/`@` in free-text fields written to Sheets.
10. **No server-side validation of enums/types** (e.g. `newStatus` accepted
    as any string) → malformed data can enter the Sheet and break any
    downstream logic that assumes a fixed set of values.
11. **Periodic sync intervals with no backoff** — if the webhook is down
    or quota-limited, a 30–60s interval sync retrying forever can both
    spam errors and burn quota faster. Confirm there's at least minimal
    backoff or error-rate awareness.
12. **Admin secrets (PIN) stored/synced in plaintext** in a Sheet column
    reachable by the same unauthenticated `doGet` as public data. Flag this
    explicitly as a risk to the stakeholder even if out of scope to fix.

**Phase 7 checklist** — go through items 1–12 above and mark each:
`OK / RISK ACCEPTED / FIX NEEDED`, with one line of justification each.

---

## Phase 8 — Sign-off

1. Compile all findings from Phases 0–7 into a single list, each tagged
   with: severity, reproduction steps, and current status (Fixed &
   verified / Risk accepted by stakeholder / Open).
2. For every "Fixed" item, confirm it was verified using the three-way
   check from Phase 2 (UI + direct API read + Sheet UI), not just
   re-reading the code.
3. Confirm all test/placeholder data created during testing has been
   deleted and verified gone.
4. Report to the stakeholder: what was tested, what was found, what was
   fixed and verified, what was explicitly left as an accepted risk (with
   their sign-off quoted/recorded), and what — if anything — remains open.

---

## Appendix A — curl command templates

```bash
WEBHOOK="https://script.google.com/macros/s/XXXXXXXX/exec"

# Read (GET) — always use -L, Apps Script responds via 302 redirect
curl -s -L "$WEBHOOK?action=tasks"

# Write (POST) — use --data (not --data-raw with -L; that combination
# has been observed to trigger a spurious HTTP 411 "Length Required").
curl -s -X POST "$WEBHOOK" \
  -H "Content-Type: application/json" \
  --data '{"action":"TASK_ADD","payload":{"createdAt":1700000000000,"title":"test","completed":false},"timestamp":1700000000000}' \
  -o /dev/null -w "HTTP %{http_code}\n"

# N simultaneous requests (concurrency test) — fire in background, wait, collect
for i in $(seq 1 10); do
  curl -s -X POST "$WEBHOOK" -H "Content-Type: application/json" \
    --data "{\"action\":\"TASK_ADD\",\"payload\":{\"createdAt\":$((1700000000000+i)),\"title\":\"concurrent-$i\",\"completed\":false},\"timestamp\":$((1700000000000+i))}" &
done
wait
curl -s -L "$WEBHOOK?action=tasks"   # then count/verify rows
```

Notes:
- Capture output via shell variable/pipe, not `-o /tmp/...`, in sandboxed
  environments where `/tmp` may not resolve where you expect.
- Always clean up any rows created by these tests via a matching
  `DELETE_ITEM` call, and re-`GET` to confirm removal.

## Appendix B — Finding log template

| # | Phase | Entity/Action | Severity | Description | Repro steps | Status |
|---|-------|----------------|----------|--------------|--------------|--------|
| 1 | 2 | Guests / quick status change | High | Payload omits match-key fields, update silently no-ops | 1) create guest 2) use quick-change control 3) GET guests — status unchanged | Fixed & verified |
| 2 | 4 | All entities / delete | Medium | Delete can be resurrected by an immediately-following sync | 1) delete item 2) force sync before server processes 3) item reappears | Fixed & verified |
| 3 | 5 | Any / delete | Medium (accepted) | Concurrent deletes without LockService drop some rows | Fire 10 simultaneous deletes, 2/10 remain | Risk accepted by stakeholder |
