# Testing

Two layers:

1. **Unit tests** — pure-function logic in `tests/unit_test.html`, runs in any browser.
2. **End-to-end tests** — Playwright + pytest, drives a real Chrome with the unpacked extension loaded.

CI runs both on every push and pull request. See [`.github/workflows/test.yml`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/.github/workflows/test.yml).

## One-time setup

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r tests/requirements.txt   # pinned playwright + pytest
playwright install chromium
```

The pinned versions are in [`tests/requirements.txt`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/tests/requirements.txt). Use the same versions as CI to avoid spurious skews.

## Unit tests

Open `tests/unit_test.html` directly in a browser:

```sh
open tests/unit_test.html             # macOS
xdg-open tests/unit_test.html         # Linux
```

You’ll see a coloured pass/fail report. Tests cover:

- `toHex` (hex normalisation, 3-digit expansion, legacy color names)
- `hexToRgba`
- `compileConfig` (defaults, edge cases, overlay, dimUntagged, showBadge)
- `matchRule` (`startsWith` vs `includes`, order-matters, edge cases)
- `buildPrunedFilterSet` (stale-tag pruning, hidden-rule exclusion, the “< 2 visible rules” clamp)

The same file is loaded headlessly by the Playwright suite (see below); the report’s pass/fail counts are exposed on `window.__testResults`.

## End-to-end tests

Build the extension first (the e2e harness loads `dist/chrome/`):

```sh
./publish.sh --version 1.0.0
source .venv/bin/activate
pytest tests/test_extension.py -v
```

The suite covers:

- The unit-tests file (loaded headlessly, results scraped from `window.__testResults`).
- The Options page (rendering, save persistence, add/delete/reorder rows, color normalisation, import-export, rule tester).
- Storage migration (default seeding, missing-field migration for `hideNavBar`, `hide`, `dimUntagged`, `showBadge`).

23 tests at the time of v1.0.0; new features should add cases.

### Local dev profile

The fixture launches a **persistent** Chrome profile at `tests/.test-profile/` so:

- Extension state is reused between runs.
- Login cookies for `chatgpt.com` (when running live tests) survive across sessions.

> ⚠️ **Never `rm -rf tests/.test-profile/`.** It holds your ChatGPT login session, and ChatGPT cookies don’t survive a fresh login on every run.

### CI dev profile

When `CI=true` (set automatically by GitHub Actions), the fixture switches to a **throwaway temp profile** under `tempfile.mkdtemp(prefix='cth-ci-profile-')`. Each CI run gets a clean state. You can do the same locally if you want a sterile run:

```sh
CI=true pytest tests/test_extension.py -v
```

This is also what to do if you want to run the e2e suite while a separate live browser is using `tests/.test-profile/` (Chrome locks the profile against concurrent use).

### Headless and Xvfb

Chrome MV3 service workers + `--load-extension` do **not** initialise reliably in `--headless=new` across all Chromium builds. The fixture therefore uses `headless=False`. CI compensates with Xvfb:

```sh
xvfb-run -a --server-args="-screen 0 1280x900x24" \
  pytest tests/test_extension.py -v
```

Locally on macOS/Linux desktop you don’t need Xvfb — the test browser appears briefly and goes away.

### Extension-ID discovery

The fixture derives the extension ID from the loaded MV3 service-worker URL, not by scraping the `chrome://extensions` shadow DOM. The latter breaks every few Chrome releases. Pattern:

```python
sw = next(iter(context.service_workers), None) \
     or context.wait_for_event('serviceworker', timeout=10_000)
m = re.match(r'chrome-extension://([a-p]{32})/', sw.url)
ext_id = m.group(1)
```

This survives Chrome UI churn and works in all supported channels.

## Live ChatGPT testing (optional, opt-in)

There’s no automated suite that drives chatgpt.com (it requires a real login and OpenAI’s anti-automation defenses). For manual verification, the workflow is:

1. Build: `./publish.sh --version 1.0.0`.
2. Run a small Playwright launcher script that opens chatgpt.com with the extension loaded:
   ```python
   from playwright.sync_api import sync_playwright
   pw = sync_playwright().start()
   ctx = pw.chromium.launch_persistent_context(
       'tests/.test-profile', headless=False,
       args=[
           '--disable-extensions-except=dist/chrome',
           '--load-extension=dist/chrome',
           '--disable-blink-features=AutomationControlled',
       ],
       ignore_default_args=['--enable-automation', '--disable-extensions'])
   ctx.new_page().goto('https://chatgpt.com')
   ```
3. Log in once. The session is then cached in `tests/.test-profile/` for future runs.

Critical Playwright tip: **run all live tests in a single browser session**. ChatGPT issues short-lived cookies that don’t survive a browser close → re-open → automation will trip the bot wall.

## Lint

CI also runs `web-ext lint` against the Firefox bundle:

```sh
npx web-ext lint --source-dir=dist/firefox --pretty --no-config-discovery
```

Errors fail the build. Warnings are surfaced but allowed. Today there is one tolerated warning at `options.js:530` (`UNSAFE_VAR_ASSIGNMENT` for an `innerHTML` write of fully-controlled content).

## Static analysis

`.github/workflows/codeql.yml` runs CodeQL’s `javascript-typescript` query suite weekly and on every push. Findings appear in the GitHub Security tab.

## Test coverage philosophy

- Cover **logic**, not DOM gymnastics. Pure functions go in `unit_test.html`.
- Cover **behaviour**, not implementation. The e2e suite asserts on user-visible state (storage contents, rendered DOM) — never on internal call counts.
- Avoid sleeps. Use `page.wait_for_*`. The two existing `time.sleep(0.5)` calls in `test_extension.py` are cap-locked workarounds for ChatGPT-style auto-save debouncing and would be replaced by event-based waits if a clean hook existed.
