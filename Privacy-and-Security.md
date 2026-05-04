# Privacy and Security

## Data we collect

**None.**

Specifically:

- We do not have a server, an API endpoint, or a logging pipeline.
- We do not include any analytics, telemetry, or crash-reporting SDK.
- We do not read, copy, or transmit your conversation contents.
- We do not read your titles for any purpose other than locally matching them against your tag rules to apply colour styling.
- We do not see your OpenAI account, session token, or any other credential.
- We have no third-party dependencies that could exfiltrate data — the runtime code is **plain vanilla JS** with zero npm packages.

You can verify this yourself: the entire shipping bundle is in [`src/`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/tree/main/src) (~4 small files). Search for `fetch(`, `XMLHttpRequest`, `WebSocket`, or any URL — there are none other than the icons referenced from the manifest.

## Data we store

Locally, in your browser, two small JSON objects:

| Key | Storage area | Contents |
|---|---|---|
| `tagHighlighterConfigV1` | `chrome.storage.sync` (preferred) → `local` (fallback) | Your tag rules and global settings (see [[Configuration]]). |
| `tagHighlighterUiStateV1` | `chrome.storage.local` only | Your active filter pill selection. |

Roughly **a few hundred bytes** in total.

If you signed into Chrome or Firefox with the same account on multiple devices, the *config* (not the UI state) syncs through your browser’s built-in sync. That data is encrypted in transit by your browser; the extension never sees it leave your machine.

Uninstalling the extension wipes both keys immediately.

## Permissions explained

From [`src/manifest.chrome.json`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/src/manifest.chrome.json):

| Permission | Why it’s needed |
|---|---|
| `storage` | To persist your tag rules and filter selection. |
| Host: `https://chatgpt.com/*` | To inject the content script that highlights and filters the sidebar. |

That’s it. There is no `tabs`, no `webRequest`, no `cookies`, no `identity`, no `<all_urls>` host permission. The `optional_host_permissions` array is empty.

## Network requests we make

**None initiated by the extension.**

The content script runs on chatgpt.com and observes the DOM that ChatGPT itself renders, but it never originates a network request of its own. The extension does not load any external resource at runtime — all icons, scripts, and styles are bundled.

You can confirm via the DevTools network panel: filter on the extension origin (`chrome-extension://<id>`) — you’ll see only the initial script and stylesheet loads from the bundle, never an outbound `https://` request.

## Code-signing & supply chain

- The published Chrome `.zip` is signed by Google’s Web Store after review.
- The published Firefox `.xpi` is signed by Mozilla AMO after review.
- Releases are tag-driven and built reproducibly by GitHub Actions — see [[Building from Source]] and [.github/workflows/release.yml](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/.github/workflows/release.yml).
- The repository is scanned weekly by GitHub CodeQL ([`.github/workflows/codeql.yml`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/.github/workflows/codeql.yml)). Findings appear in the [Security tab](https://github.com/D0n9X1n/chatgpt-tag-highlighter/security).
- Dependabot opens PRs for any dependency update; we have **zero** runtime dependencies and only test-time dependencies (Playwright + pytest).

## Reporting a vulnerability

Please follow the steps in [`SECURITY.md`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/SECURITY.md) — short version: open a [GitHub Security Advisory](https://github.com/D0n9X1n/chatgpt-tag-highlighter/security/advisories/new). We aim to triage within 72 hours and ship a patch release within a week of confirmation.

## What ChatGPT itself knows

This extension does not change any data ChatGPT receives from you. Your messages, files, and account state remain entirely between you and OpenAI; the extension is downstream of all of that.

## CSP

Both manifests opt into a strict Content Security Policy: `script-src 'self'; object-src 'self'`. There is no `'unsafe-eval'`, no `'unsafe-inline'`, and no remote `script-src` source. We never run dynamically-fetched code.

## TL;DR

> The extension is a tiny piece of vanilla JavaScript that paints stripes on the ChatGPT sidebar based on rules you control. It has no server, no telemetry, no third-party dependencies, no escalated permissions, and stores ~200 bytes of config in your browser’s built-in storage. Source code is fully open and auditable.
