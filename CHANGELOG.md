# Changelog

## [0.5.2] - 2026-12-22

### Fixed
- **`/review/edit/`:** parse shelf, rating, and reading sessions from the RSC stream (`goodreads_review_page.lua`.
  **Date finished** uses the page’s `Next-Action` submit when the old Rails form is gone; no more “session count unknown” / skipped dates on Read.
- CSRF fetch tries **`/review/list`** before other pages; WAF on one URL does not abort until all candidates are tried.
- Cache CSRF from **`/review/edit/{id}`** when refreshing remote shelf state.

## [0.5.1] - 2026-12-20

### Fixed
- WAF-safe session/CSRF, Test connection UX, review/edit redirect fix


## [0.5.0] - 2026-10-02

### Added
- **Waiting to sync** in Settings: list queued progress/status updates, **Sync now**,
  **Retry failed**, **Clear failed**. Failed items stay after a few attempts instead
  of vanishing.
- Progress POST that still returns **404** after a CSRF refresh adds the book to
  **Currently reading** and retries once (unshelved book).
- Warning when auto-track opens a book whose exclusive shelf on the site is not
  Currently reading, with a one-tap fix.

### Changed
- Queue flush sends a few POSTs per pass so a long burst cannot freeze the reader;
  the rest drain on a timer. Sync and flush do not run at the same time.
- Background work after a Wi-Fi wait ignores the document if that book was closed
  or replaced.

### Fixed
- **Status removed** is no longer radio-selected when a linked book simply has no
  exclusive shelf yet (empty ≠ destroy).
- Finished / status toasts no longer fire twice after Book Status + returning to
  the file manager (Reader and FileManager both received the same event).

## [0.4.0] - 2026-09-18

### Added
- **Test connection** in Settings: `GET /review/list` checks that cookies still
  work and names WAF / expired session instead of a generic network error.
- Offline queue for progress and status. Automatic sync never turns Wi‑Fi on;
  queued writes flush when the device is online again (reconnect or Test
  connection). Closing a book while offline keeps the last percent.

### Changed
- CSRF is fetched from **`GET /review/list`** first (classic Rails, less WAF
  than the homepage). `GET /` is only a fallback.
- Progress POSTs send `authenticity_token` in the form body as well as
  `X-CSRF-Token`.
- Menu actions follow KOReader Network → Wi‑Fi enable action. Background
  auto-track / autolink do not toggle the radio.
- No Goodreads requests until session cookies are saved (no error spam on
  first open).

## [0.3.1] - 2026-09-14

### Fixed
- AWS WAF **HTTP 202** (`x-amzn-waf-action: challenge`) is no longer shown as
  “Network error: 202”. The plugin asks to refresh cookies, including
  `aws-waf-token`, the same way as an expired session.

## [0.3.0] - 2026-09-01

### Fixed
- Stale CSRF: cookie rotation now drops the cached token, and a POST that
  returns **404** (Goodreads’ usual response for a dead authenticity_token)
  retries once after `GET /`. Failed progress posts are throttled so they
  do not fire on every page turn.

## [0.2.0] - 2026-08-27

### Added
- Menu item **Update progress: N%** (and a gesture) to post the current percent
  to Goodreads on demand. Independent of auto-tracking and of **Sync reading
  progress**. Want to read is switched to Currently reading; Finished / DNF /
  ~100% still go through Change status.

### Fixed
- Switching to a custom exclusive shelf (e.g. Paused) no longer leaves a
  leftover Finished/DNF/`-2` in sidecar `status`. Lua omits `status = nil`;
  the write now UNSETs it. Update progress trusts `shelf` when it is set.
- Auto-track sets **Currently reading** as soon as the book is linked (and on
  the first pages). It no longer waits for 1% progress, so a
  new book is not left unshelved after autolink.
- After Kobo resume, do not show a blocking “no network” dialog while Wi-Fi
  is up but DHCP has not finished. Background sync waits for a real
  connection and retries once; a leftover network error is a 3s toast.

## [0.1.0] - 2026-08-27

First public release: link a Goodreads edition to the open KOReader book,
sync exclusive-shelf status, rating, date finished, and reading percent.
Session cookies only (no official API). English / Russian / Ukrainian UI.

### Added
- Search via `GET /book/auto_complete` (JSON) and link to sidecar key `goodreads`.
- Autolink by embedded `GOODREADS` / `goodreads:` identifier (on by default).
- Autolink by ISBN when no GOODREADS id is present (on by default; not by title).
- Status: Want to read / Currently reading / Finished / Status removed.
  Extra exclusive shelves from ShelfChooser (e.g. Did not finish, Paused).
  Non-exclusive tag shelves are not listed.
- Rating 1–5★ from KOReader Book Status (`POST /review/rate/{book_id}`).
- Date finished (today) on Finished via reading sessions; skip if a session
  already exists.
- Reading percent via `POST /user_status.json` (`user_status[percent]`; never
  page and percent together). Auto-tracking posts at most once a minute while
  Currently reading. Toggle: Settings → Sync reading progress.
- Auto-tracking: ≥1% → Currently reading; ~100% / Book Status / EndOfBook →
  Finished (+ rating + date). Abandoned → DNF if that exclusive shelf exists.
- CSRF from `GET /`, cookie rotation from `Set-Cookie`, session-expired
  detection. `jwt_token` is stripped (stale JWT breaks requests).
- Settings: cookies, autolink, sync rating/progress, Wi-Fi on demand, confirm
  dialogs. Dispatcher actions for link / status / rating / auto-tracking.
- i18n (`locale/ru.po`, `locale/uk.po`) and GitHub Release workflow.

### Fixed
- `POST /review/rate` HTTP **204 No Content** treated as success.
- Status removed uses `POST /review/destroy/{book_id}` (exclusive `a=remove`
  is 404). Sidecar `shelf` is actually cleared after remove (no double radio).
- GET without `Origin` (avoids self-redirect hangs). Comma-folded `Set-Cookie`
  merged on redirect hops.
- `add_to_shelf` success parsing when `read_status` is JS-string-escaped.
- HTTP 429/5xx retried twice; parse errors surface instead of failing silently.
