# Building from Source

The extension is plain JavaScript with no bundler — “building” is just file-copying with a templated `manifest.json`. The only requirements are `python3`, `zip`, and a POSIX shell.

## Prerequisites

| Tool | Why | macOS | Linux | Windows |
|---|---|---|---|---|
| `bash` 4+ | Run `publish.sh` | preinstalled | preinstalled | WSL or Git Bash |
| `python3` | Manifest templating | preinstalled | `apt install python3` | from python.org |
| `zip` | Pack `.zip` / `.xpi` | preinstalled | `apt install zip` | via WSL |

You do **not** need Node.js, npm, webpack, esbuild, TypeScript, or any compiler. We deliberately avoid the build-tools rabbit hole.

## One-shot build

```sh
git clone https://github.com/D0n9X1n/chatgpt-tag-highlighter.git
cd chatgpt-tag-highlighter
./publish.sh --version 1.0.0
```

That single command produces:

```
dist/
├── chrome/                                       # unpacked chrome bundle
│   ├── manifest.json                             # generated from manifest.chrome.json
│   ├── background.js, content.js, options.html, options.js, options.css
│   └── icon-128.png, icon.png
├── firefox/                                      # unpacked firefox bundle
│   ├── manifest.json                             # generated from manifest.firefox.json
│   ├── … (same source files)
│   └── icon-128.png, icon.png
├── chatgpt-tag-highlighter-chrome-1.0.0.zip      # for Chrome Web Store upload
└── chatgpt-tag-highlighter-firefox-1.0.0.xpi     # for Firefox AMO upload
```

## Loading your build

### Chrome / Edge / Brave

1. `chrome://extensions`
2. Toggle **Developer mode** (top-right).
3. **Load unpacked** → select `dist/chrome/`.

### Firefox

1. `about:debugging#/runtime/this-firefox`
2. **Load Temporary Add-on…** → select `dist/firefox/manifest.json`.
3. The add-on disappears on Firefox restart. For permanent install, the AMO-signed `.xpi` is required.

## Iterating on the source

Vanilla JS means you can simply edit a file in `src/` and reload. **However, Chrome does not hot-reload `--load-extension` extensions on file change.** The cycle is:

1. Edit a file in `src/`.
2. Re-build: `./publish.sh --version 1.0.0`. This regenerates `dist/chrome/`.
3. Click the **reload arrow** on the extension card at `chrome://extensions`.
4. Refresh `chatgpt.com`.

Tip: bump the version on every dev iteration so you can tell at a glance which build you’re running.

## Version conventions

The `version` field of both source manifests must match the `--version` argument to `publish.sh`. Chrome enforces an even stricter rule: the version string must be 1–4 dot-separated unsigned integers, each ≤ 65535, **no `-prerelease` suffix**.

`publish.sh` regex:

```
^[0-9]+\.[0-9]+\.[0-9]+(-[A-Za-z0-9.-]+)?$
```

So `1.0.0` and `1.2.3-beta.4` parse, but `v1.0.0` (with the `v`) and `1.0` (only two parts) don’t.

## Releasing

The release pipeline is **fully automated from a git tag**:

```sh
# Bump src/manifest.{chrome,firefox}.json and CHANGELOG, merge.
git pull origin main
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0
```

`.github/workflows/release.yml` then:

1. Checks the tag matches both source manifests (fails fast if drift).
2. Reuses `test.yml` to build + test + lint at exactly that version.
3. Creates a GitHub Release with the `.zip` and `.xpi` attached.

Store-side publishing (Chrome Web Store, Firefox AMO) is **not** automated — both sides require manual review queues and store-API tokens. See [`CONTRIBUTING.md`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/CONTRIBUTING.md) for the manual upload checklist.

## Reproducible builds

Both bundles are deterministic given the source tree and a version string. The CI builds at `version="0.0.${GITHUB_RUN_NUMBER}"` for PRs (which keeps the version legal under Chrome rules), and at `version="$TAG"` for releases.

## Troubleshooting build failures

| Error | Fix |
|---|---|
| `python3: command not found` | Install Python 3.x and ensure it’s on `$PATH`. |
| `zip: command not found` | Install zip (macOS/Linux: usually preinstalled; Windows: use WSL). |
| `version "v1.0.0" rejected` | Drop the `v`. The tag is `v1.0.0`; the manifest version is `1.0.0`. |
| `manifest.chrome.json version (X.Y.Z) does not match tag (...)` | Bump both source manifests to the same version as the tag, commit, push, then re-tag. |
| Linux: build looks fine but tests fail | The Playwright tests need Xvfb on a headless box — `xvfb-run -a pytest tests/test_extension.py -v`. See [[Testing]]. |
