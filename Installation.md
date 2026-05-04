# Installation

ChatGPT Tag Highlighter ships through the official Chrome Web Store and Firefox Add-ons site, and can also be installed manually for development or for users who prefer side-loading.

## Chrome / Edge / Brave / any Chromium browser

1. Open the [Chrome Web Store listing](https://chromewebstore.google.com/detail/chatgpt-tag-highlighter/icbohdklajadeahncipfnldhpalhkgdh).
2. Click **Add to Chrome** (or your browser’s equivalent).
3. Confirm the permission prompt — the extension only requests `storage` plus access to `https://chatgpt.com/*`.
4. Open [chatgpt.com](https://chatgpt.com). The extension is active immediately; default rules already cover `[TODO]`, `[BUG]`, plus two demo `includes` rules.

After install, click the toolbar icon → **Options** to customise rules.

## Firefox

1. Open the [Firefox Add-ons listing](https://addons.mozilla.org/firefox/addon/chatgpt-tag-highlighter/).
2. Click **Add to Firefox**.
3. Approve the permission prompt.

## Manual install (Chrome unpacked)

For development, pre-release testing, or any time you want to run a build of `main`:

1. Clone the repo and build:
   ```sh
   git clone https://github.com/D0n9X1n/chatgpt-tag-highlighter.git
   cd chatgpt-tag-highlighter
   ./publish.sh --version 1.0.0
   ```
   This produces `dist/chrome/` and `dist/firefox/` directories plus packaged `.zip` and `.xpi` archives. See [[Building from Source]] for prerequisites.
2. Open `chrome://extensions` (or `edge://extensions`).
3. Enable **Developer mode** in the top-right.
4. Click **Load unpacked** and select the `dist/chrome/` directory.
5. Open chatgpt.com and verify the extension is active.

To pick up code changes you must re-build (`./publish.sh --version <ver>`) and click the **reload** arrow on the extension card. Chrome does **not** hot-reload `--load-extension`/unpacked extensions on file change.

## Manual install (Firefox temporary add-on)

For development only — temporary add-ons disappear when Firefox restarts.

1. Build:
   ```sh
   ./publish.sh --version 1.0.0
   ```
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…**.
4. Select `dist/firefox/manifest.json` (NOT the `.xpi` — pick the manifest inside the directory).

For permanent install, sign and submit to AMO; see the publishing notes in [`CONTRIBUTING.md`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/CONTRIBUTING.md).

## Verifying it’s working

Open chatgpt.com after install. The four default rules should colour any matching chat title:

| Tag | Match | Colour | Description |
|---|---|---|---|
| `[TODO]` | startsWith | Bright yellow | Highest-priority tag |
| `[BUG]` | startsWith | Bright red | Issues to triage |
| `code` | includes | Soft blue | Demo `includes` rule |
| `help` | includes | Aqua | Demo `includes` rule |

If you see no colour, see [[FAQ]].

## Permissions explained

| Permission | Why |
|---|---|
| `storage` | Saves your tag rules and persisted filter selection to `chrome.storage.sync`/`local`. |
| Host access to `https://chatgpt.com/*` | Lets the content script colour the sidebar. The script does **not** run on any other site. |

The extension declares **no other permissions**. There is no host access to `*://*/*`, no `tabs`, no `webRequest`, no `cookies`, no `identity`. See the [manifest sources](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/src/manifest.chrome.json).

## Uninstalling

`chrome://extensions` → click **Remove** on the card. Your stored rules are wiped from sync storage immediately. There is no leftover state.
