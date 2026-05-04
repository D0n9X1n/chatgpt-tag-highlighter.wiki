# Contributing

We welcome PRs, bug reports, and ideas. The full canonical guide lives in [`CONTRIBUTING.md`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/CONTRIBUTING.md). This wiki page is a quick orientation.

## Where to start

| I want to… | Best starting point |
|---|---|
| Report a bug | [Open an issue](https://github.com/D0n9X1n/chatgpt-tag-highlighter/issues/new?template=bug_report.yml) |
| Request a feature | [Open a feature request](https://github.com/D0n9X1n/chatgpt-tag-highlighter/issues/new?template=feature_request.yml) |
| Find a small task to pick up | Browse [help-wanted issues](https://github.com/D0n9X1n/chatgpt-tag-highlighter/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) |
| Hack on the code | Read [[Architecture]] and [[Building from Source]] |
| Submit a PR | See *Workflow* below |
| Discuss a design before coding | Open an issue and ask — we’re happy to sketch first. |

## Local setup

```sh
git clone https://github.com/D0n9X1n/chatgpt-tag-highlighter.git
cd chatgpt-tag-highlighter

# build
./publish.sh --version 1.0.0

# tests
python3 -m venv .venv
source .venv/bin/activate
pip install -r tests/requirements.txt
playwright install chromium
pytest tests/test_extension.py -v
```

You should see all tests pass before you change anything. If they don’t pass on a fresh clone, that itself is a bug — please file an issue.

## Code conventions

Captured in [`.github/copilot-instructions.md`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/.github/copilot-instructions.md). Highlights:

- **Vanilla JS only.** No bundlers, no transpilers, no framework. We deliberately stay tooling-free for the runtime code.
- **Colors are stored as `#RRGGBB` hex.** Legacy color names (e.g. `"red"`, `"gruvboxYellow"`) are tolerated on read, normalised to hex on write.
- **Gruvbox palette.** The colour scheme uses Gruvbox. The `LEGACY` and `PALETTE` maps are duplicated across `content.js` and `options.js` — keep them in sync.
- **Performance-first DOM work.** Sidebar scans use `requestAnimationFrame` batching and an `itemCache` `WeakMap`. Preserve these patterns when adding DOM operations.
- **CSS custom properties for styling.** Highlight colors are applied as `--cth-*` CSS variables, not inline styles.
- **`DEBUG` flag in `content.js`.** Set `const DEBUG = true` for console logging during development; flip back to `false` before committing.
- **Backward-compatible config migration.** New config fields must default safely. `background.js`, `options.js`, and `content.js` all tolerate missing fields.
- **Centralised mutation in options.js.** All rule mutations must call `onRulesChanged()` — never `updateRowNumbers` / `runDebugTest` / `autoSave` individually.

## Workflow

1. **Branch** from `main`. Use a topical name: `feat/...`, `fix/...`, `chore/...`, `docs/...`, `test/...`.
2. **Commit** in logical units. Always include the co-author trailer:
   ```
   Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>
   ```
   (Many of our changes are AI-assisted; we name the assistant explicitly for honest provenance.)
3. **Push** the branch.
4. **Open a PR.** Use the [PR template](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/.github/PULL_REQUEST_TEMPLATE.md). It asks: what & why, validation, test plan.
5. **CI must be green.** All five checks: build, test (chrome/playwright), lint (firefox/web-ext), CodeQL analyse, and the build pre-flight.
6. **Update CHANGELOG.md.** Add a one-line entry under `## [Unreleased]` so the next release picks it up.
7. **Squash or rebase, your call.** We don’t enforce a strategy; aim for a clean history.

## CHANGELOG entry template

```markdown
## [Unreleased]

### Added
- One-line summary of new feature, with a verb-led sentence. (#NN)

### Changed
- One-line summary of a behaviour change. (#NN)

### Fixed
- One-line summary of a bug fix. (#NN)
```

Reference the PR number when relevant.

## Releasing (maintainer notes)

1. Bump `version` in `src/manifest.chrome.json` and `src/manifest.firefox.json`.
2. Promote the `Unreleased` block in `CHANGELOG.md` to a versioned section, dated.
3. Update the comparison links at the bottom of `CHANGELOG.md`.
4. Open a PR, merge to `main`.
5. Tag: `git tag -a vX.Y.Z -m "Release X.Y.Z" && git push origin vX.Y.Z`.
6. The `release.yml` workflow runs automatically — validates, builds, and creates a GitHub Release with the `.zip` and `.xpi` attached.
7. Manual store uploads:
   - Chrome Web Store: upload the `.zip` from the Release artifacts.
   - Firefox AMO: upload the `.xpi` from the Release artifacts.
   See [`CONTRIBUTING.md`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/CONTRIBUTING.md) for the store-listing copy template.

## Code review philosophy

- **Clarity over cleverness.** The code is read more than written; a 3-line helper that names what’s happening beats a 1-liner with a clever comprehension.
- **Behaviour over implementation.** Tests assert on user-visible state, not internal call counts.
- **Performance is a feature.** The sidebar scan code is on the hot path; benchmark before changing it.
- **No silent behaviour changes.** If a PR touches user-visible defaults, it must update both `CHANGELOG.md` and the relevant wiki page.
- **No new permissions without strong justification.** The current set is minimal on purpose.

## Code of Conduct

We follow the [Contributor Covenant 2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). Be kind, assume good intent, criticise the code not the person.
