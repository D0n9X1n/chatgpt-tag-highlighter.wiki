# Architecture

The extension is **vanilla JavaScript**, no bundler, no framework, no transpiler. Everything in `src/` is loaded by the browser as-is. Two source manifests (`manifest.chrome.json`, `manifest.firefox.json`) feed two output bundles via `publish.sh`.

## Repository layout

```
src/
├── manifest.chrome.json     # MV3 manifest, service_worker background
├── manifest.firefox.json    # MV3 manifest, scripts[] background, gecko id
├── background.js            # Default config seeder + migration + badge handler
├── content.js               # Sidebar highlighter, filter bar, overlay
├── options.html             # Settings page markup
├── options.css              # Settings page styles
├── options.js               # Settings page behaviour
└── icon*.png                # Toolbar icons
publish.sh                   # Build orchestrator (creates dist/chrome, dist/firefox, .zip, .xpi)
tests/
├── unit_test.html           # Pure-function tests (run in any browser, scraped by Playwright)
└── test_extension.py        # E2E tests (Playwright + pytest)
.github/workflows/
├── test.yml                 # Reusable build + test + lint pipeline
├── release.yml              # Tag-driven GitHub Release publisher
└── codeql.yml               # Weekly JS security scan
```

## Three scripts, three responsibilities

### `background.js` (service worker)

- Listens for `runtime.onInstalled` / `runtime.onStartup`.
- Seeds the default config if storage is empty.
- Migrates old configs forward when new fields are added (e.g. `dimUntagged`, `showBadge`).
- Receives `badgeCount` runtime messages from the content script and writes the toolbar badge.

It owns no DOM and never talks to the active page. As an MV3 service worker it can sleep and wake on demand.

### `content.js` (content script, runs on `chatgpt.com`)

The biggest of the three. Responsibilities:

| Concern | How |
|---|---|
| Read config | `chrome.storage.sync` (preferred) → `local` (fallback) |
| Compile config | `compileConfig(rawCfg)` normalises legacy color names, defaults missing fields, returns a sealed object |
| Match titles | `matchRule(title, rules)` — first match wins |
| Apply highlight | Sets CSS custom properties (`--cth-color`, `--cth-bg`, `--cth-bg-strong`) on each anchor; the injected `<style>` block does the actual painting |
| Watch the sidebar | A `MutationObserver` on `#history` triggers a debounced (rAF) rescan; an `itemCache` `WeakMap` skips unchanged items |
| Filter bar | Renders pills, manages selection, persists to `storage.local` (UI state key) |
| Floating overlay | Renders a tag-grouped summary at the top of the page |
| Theme detection | Watches `document.documentElement` class list for `light` / `dark` |
| Turn pruning | Optional — observes the chat thread and removes turns beyond `maxChatTurns` |
| Live config reload | `storage.onChanged` listener for both config and UI-state keys |

### `options.js` (settings page)

- Renders the rules table from a `<template>` element.
- Wires palette swatches and hex input; the hex value is the source of truth.
- Drag-to-reorder via HTML5 DnD.
- Import / export with JSON validation.
- Live rule tester at the bottom.
- Centralised mutation helper `onRulesChanged()` calls `updateRowNumbers + runDebugTest + autoSave` — every rule edit must go through it.

## Storage schema

Two keys, both top-level objects in `chrome.storage`:

```jsonc
// tagHighlighterConfigV1 (sync, fallback to local)
{
  "rules": [
    {
      "tag": "[TODO]",
      "match": "startsWith",     // or "includes"
      "color": "#fabd2f",         // ALWAYS #RRGGBB
      "hide": false,
      "overlay": true
    }
    // …
  ],
  "maxChatTurns": 0,              // 0 = no pruning
  "hideNavBar": true,
  "dimUntagged": false,
  "showBadge": true
}

// tagHighlighterUiStateV1 (local only)
{
  "activeFilters": ["[TODO]", "[DT-Code]"]
}
```

### Why two keys?

| Reason | Detail |
|---|---|
| Avoid clobbering | `options.js` writes the full config object on every save. If filters were inside, every options edit would race-overwrite them. |
| Avoid sync rate limit | `storage.sync` allows ~120 writes/min. Rapid filter pill clicks would breach it. `storage.local` has no such limit. |
| Avoid roaming | Filter selection is workstation-context; you don’t want it following you across devices. |
| Loose coupling | The schemas can evolve independently; a UI-state migration doesn’t require a config-schema bump. |

## Browser-API compatibility shim

The same source runs on both Chrome (`chrome.*`) and Firefox (`browser.*`). Each script starts with:

```js
const API
  = (typeof browser !== 'undefined' && browser?.runtime?.id && browser?.storage)
    ? browser
    : ((typeof chrome !== 'undefined' && chrome?.runtime?.id && chrome?.storage) ? chrome : null);
```

Storage access is wrapped in a promise/callback-compatible helper:

```js
function storageGet(store, key) {
  return new Promise(resolve => {
    try {
      const r = store.get(key);
      if (r && typeof r.then === 'function') r.then(resolve, () => resolve({}));
      else store.get(key, resolve);
    } catch { try { store.get(key, resolve); } catch { resolve({}); } }
  });
}
```

A symmetric `storageSet` exists in `content.js` (added in v1.0.0 for the UI-state writes).

## Performance discipline

- All sidebar rescans and overlay updates are batched via `requestAnimationFrame`.
- An `itemCache` `WeakMap` keyed on the anchor element skips items whose title hasn’t changed.
- CSS custom properties drive the colours, so we never write inline styles in a tight loop.
- Filter pill clicks debounce-save (400 ms) before touching storage.
- The `MutationObserver` on `#history` is `subtree: true, childList: true` only — no attribute watching.

If you’re modifying the content script, please keep these patterns. The sidebar can have hundreds of items in long-running ChatGPT sessions; the difference between an O(n) per-mutation loop and an O(changed) one is real.

## Build & release

```
publish.sh --version X.Y.Z
└─ copies src/ → dist/chrome/ + dist/firefox/
   ├─ injects manifest.json (with version bumped)
   └─ zips → dist/*.zip (chrome) and *.xpi (firefox)
```

The `release.yml` workflow is triggered by a `v*` tag, validates the tag matches both source manifests, runs the full test suite, and creates a GitHub Release with the `.zip` and `.xpi` attached.

See [[Building from Source]] for the detailed flow.

## CI pipeline

```
push / pull_request → test.yml
                       ├─ build (chrome + firefox)
                       ├─ test  (chrome / playwright under Xvfb)
                       └─ lint  (firefox / web-ext)
push tag v*          → release.yml
                       ├─ validate tag vs manifests
                       ├─ uses: ./test.yml (with version override)
                       └─ create GitHub Release + attach artifacts
weekly schedule      → codeql.yml  (JS security scan)
```

All three workflows live in `.github/workflows/`. See `.github/dependabot.yml` for the auto-bump cadence.
