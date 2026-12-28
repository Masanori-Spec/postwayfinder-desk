# PostWayfinder Desk — v1.0.0

[Download the formal ZIP](PostWayfinderDesk-v1.0.0.zip) · [SHA-256 sidecar](PostWayfinderDesk-v1.0.0.zip.sha256)

[日本語](README.md) · [MIT License](LICENSE) · [Successful Chromium CI](https://github.com/Masanori-Spec/postwayfinder-desk/actions/runs/52280564570)

An independent local research workspace for source URLs, personal notes, scoped searching and citation organization. Japanese is the default; the interface switches to English. v1.0.0 is the first formal local-workspace release after all 10 real Chromium acceptance checkpoints passed. All runtime, tests and synthetic content are byte-identical to the passing development archive. **No real X body retrieval, full articles, global anonymous X search, remote profile data or embeds are provided.** An authorized free anonymous route was not established, and the X Developer Agreement restricts using Licensed Material to create a substitute or similar service. This tool is not an X client, alternative service, scraper or access bypass.

## What works within the product scope

- Capture a narrow supported direct HTTPS X/Twitter post, i/article or profile URL. Strip queries/fragments, retain string IDs, prevent duplicate keys. Save only the URL and your personal label, notes, tags and folder. No remote availability check.
- Local keyword AND/quoted phrase search over saved personal metadata; filter by type, folder, tag, URL-derived handle and user-reported availability. No global X indexing or search.
- Prepare a human-clicked Google site:x.com search URL, showing the outbound query and destination before clicking. Search indexing is incomplete and may not include current, deleted, protected, or restricted content. Search results are not collected or imported. Do not enter secrets or personal data in an outbound query.
- Explicitly open the official original URL. Access may require login and visibility is unknown; respect restrictions. Mark unavailable manually, never as a provider-confirmed status. Group references by URL handle, not a verified remote profile.
- Keep optional local history of original-link requests (not successful visits), clear or disable future recording. Export plain-text source references and your own notes. Organize folders, export integrity-checked workspace backups, recover a previous snapshot, or save unsaved work after an IndexedDB revision conflict.
- A separate visibly synthetic demo contains six entirely original invented references, fictional articles, local search, simulated failure/retry and cancellation. No demo body is stored in the reference library or presented as actual X content.

## Start locally

Extract this archive and run inside PostWayfinderDesk (or a complete source checkout). Compare the external SHA-256 archive checksum and the internal RELEASE-MANIFEST.sha256 file for byte integrity, not a digital signature.

~~~sh
python3 tools/serve.py --port 8764
~~~

Open http://127.0.0.1:8764/ in a supported preinstalled Chromium browser. Windows can use python tools/serve.py --port 8764. The server binds to localhost only. No npm installation, account, API keys, payments or external requests are needed by the app. Opening file:// is unsupported due to browser module/secure-origin/storage requirements.

## Scenario

1. Capture an original direct official URL you already have. Add your own reading purpose or question, tags and an optional folder. A URL expresses a reference, not a confirmed public source.
2. Search the library using keywords or quoted phrases such as research "color study". All matches are your local saved URL metadata. Adjust filters or group by URL-derived handle.
3. To discover additional public results, prepare an external Google search link and inspect the exact query. Only your intentional click opens the external search page. For the actual source, open the official original. No authentication or access workarounds.
4. Edit your personal label/note and mark unavailable if you have observed that. Export selected references or all filtered results as citation-organizing text. Do not copy the original post/article body into your notes.
5. Use Settings to manage folders, backup/restore and recovery. Restore prompts before replacement and retains the previous local snapshot. Backups may include your personal notes: review before sharing.

## Verified / not yet verified

- **48 Node tests pass**: strict canonical reference parsing and unsupported guesses refused, key dedupe, metadata-only schema, folders/tags/history, backup integrity and conflict contract, 2,000 references compared against independent local substring expectations, disabled real providers and zero fetch calls, synthetic retry/cancellation, seven JA/EN view constructors in empty and populated states, safe text and link scope isolation.
- **11 localhost HTTP files** match bytes and MIME; restrictive identical CSP on both module pages (script/connect self, frame none), no-referrer and DNS prefetch off headers.
- **Actual Chromium 151.0.7922.34 PASS (10/10 checkpoints).** Canonical fabricated references and duplicate/host refusal, local keyword/phrase/folder/handle search and citation text, displayed human-click-only external query, original synthetic article/search and simulated failure/retry/cancel, local open-request history opt-out/clear, independently hash-checked metadata backup and separate-context restore/previous snapshot, actual two-tab IndexedDB conflict with unsaved export and first-writer reload all passed.
- **42/42 responsive cases** (seven routes × JA/EN × 320/390/768 CSS pixels) had content width exactly equal to viewport, all root overflow visible. 14 390px accessible-name views and keyboard tested. Real 2,000-reference browser corpus and 50/50 independent oracle searches passed; build/validate 38 ms, total 50 searches 1248 ms (single synthetic CI observation, not a performance guarantee).
- Zero external requests sent, unexpected outbound attempts and page errors. Two deliberate fabricated-original click attempts were intercepted and aborted before network; no real X or Google page was accessed or retrieved.
- CI screenshots were captured but not manually inspected. Physical iPhone, other browsers, real touch, manual screen-reader checks, real customer/maximum workloads remain untested. Live X retrieval and global search are deliberately excluded, not merely untested features.

Actual browser result (ZIP: PostWayfinderDesk/docs/evidence/browser-e2e-verified.json) · CI gate (ZIP: PostWayfinderDesk/docs/CI-BROWSER-GATE.md) · Byte-identical runtime/test comparison (ZIP: PostWayfinderDesk/docs/evidence/formal-runtime-match.json)

~~~sh
node --test tests/*.test.js
python3 tools/check_http.py
POSTWAYFINDER_CHROMIUM=/path/to/preinstalled/chromium python3 tests/browser_e2e.py --out ../new-browser-e2e
~~~

No automatic install in the browser script. The official public standard runner workflow uses Ubuntu 24.04, timeout 20 minutes, contents:read, no caches, paid/larger runners or uploaded artifacts. It installs only the official Playwright test dependency and its official Chromium for test execution; runtime has no dependencies. The development runtime/test suite passed. The new formal-distribution workflow prioritizes the formal ZIP and verifies its SHA-256 sidecar and manifest without falling back to an older dev ZIP. Its packaging-specific rerun is prepared.

## Research and architecture

Scope and primary sources (ZIP: PostWayfinderDesk/docs/SCOPE.md) · Architecture (ZIP: PostWayfinderDesk/docs/ARCHITECTURE.md) · [CI workflow](.github/workflows/browser-ci.yml)

The documented X Developer Agreement restriction, API pricing, oEmbed and Articles audience controls, and Google site: indexing limitations drive the separation of metadata and content. No paid, unofficial guest-restriction workaround, legacy free agent API, or unverified embed is integrated. Any future real provider would need explicit authorization, clear applicable terms and verified privacy/access behavior; this release does not contain one.

MIT for original code and synthetic materials only; not affiliated with X. Limits: 2,000 references, 100 folders, 300 history events, label 160 chars, note 2,000 chars, 12 tags, backup 12 MiB. Local browser storage can fail or be cleared; export backups. No market demand or universal device/accessibility guarantee.
