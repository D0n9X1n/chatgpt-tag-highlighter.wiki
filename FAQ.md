# FAQ

## Why aren’t my chats coloured?

In order, check:

1. **Is the extension enabled?** `chrome://extensions` → ChatGPT Tag Highlighter → toggle on.
2. **Is the host permission granted?** Click the extension card → **Site access**. The default is *On click* / *On chatgpt.com*. Some browsers default to *On click* — switch to allowing chatgpt.com always.
3. **Does the chat title actually contain the tag?** Tags are case-sensitive. `[TODO]` matches `[TODO] foo` but not `[todo] foo`.
4. **Does your match mode fit?** A `startsWith` rule requires the tag at the very beginning of the title. Most ChatGPT auto-titles don’t start with brackets — switch the rule to `includes`, or rename the chat to start with the tag.
5. **Did you reload the page after install/edit?** ChatGPT is a single-page app — sometimes the existing tab needs a hard reload after editing rules.
6. **Open the DevTools console on chatgpt.com.** Errors from the extension are prefixed with `[CTH]`.

## I edited a rule but the sidebar doesn’t update

The Options page autosaves on every change. The content script listens to `storage.onChanged` and re-renders within ~100 ms. If it doesn’t:

- Hard-refresh the chatgpt.com tab (`Cmd/Ctrl+Shift+R`).
- Open the inspector for the extension at `chrome://extensions` → **Inspect views** → service worker, and check for errors.
- Verify the rule is actually saved: in the Options page, switch tabs, come back, the rule should still be there.

## My filter selection still resets on refresh

This is fixed in **v1.0.0** (storage key `tagHighlighterUiStateV1` in `storage.local`). If you’re on v1.0.0 and still seeing it:

- Browsers can sometimes cache an older copy of the extension. Force a reload: `chrome://extensions` → click the **reload** arrow on the card.
- Verify `chrome.storage.local` is writable: in the chatgpt.com console, run
  ```js
  chrome.storage.local.set({ test: 1 }, () => chrome.storage.local.get('test', console.log));
  ```
  Should log `{test: 1}`.
- Some privacy extensions (e.g., extreme content blockers) interfere with storage. Try with them disabled.

If it still doesn’t work, [open an issue](https://github.com/D0n9X1n/chatgpt-tag-highlighter/issues/new?template=bug_report.yml) with browser version + console errors.

## How do I sync rules across devices?

The extension prefers `chrome.storage.sync`. If you’re signed into Chrome / Firefox with the same account on both machines, your rules sync automatically — give it ~30 seconds after a change.

The persisted **filter selection** is intentionally device-local — see [[Filter Bar]] for the rationale.

## Can I export/import my settings?

Yes. Options page → **Import / Export**. The full config is JSON; paste between browsers. Note: filter selection is **not** included in the export (it’s a separate storage key, by design).

## A tag I deleted is still showing up in the filter bar

Filter pills are derived from current visible rules. If you see a stale pill:

- Reload the chatgpt.com tab.
- Verify the rule is actually deleted in the Options page.
- If it’s still there, the on-disk config may be out of sync — try **Export**, paste it elsewhere, **Import** it back in. This re-canonicalises the storage.

If the filter bar pills look fresh but a deleted tag is still in your *active selection* (i.e. it’s coloured-in), the next page load will prune it silently — that’s the expected behaviour.

## Does this work on chatgpt.com only?

Yes. The host permission in both manifests is `https://chatgpt.com/*`. We do not match `https://chat.openai.com/*` (deprecated) and we do not match third-party UIs. This is intentional — narrower permissions is safer.

## Will it slow down my browser?

The content script is performance-tuned: rAF-batched DOM scans, an `itemCache` `WeakMap`, mutation-observer debouncing. On a sidebar with hundreds of items, the per-frame cost is sub-millisecond. If you observe regressions, please file an issue with a profile.

## How do I disable the floating overlay?

Per-rule: in the Options page, untick the **Overlay** checkbox for any rule whose chats you don’t want to appear in the overlay summary. To kill the overlay entirely, untick it on every rule.

## How do I disable the toolbar badge?

Options page → **Show toolbar badge** → off.

## How do I disable rule X without deleting it?

There’s no “disabled” checkbox; the practical equivalent is:

- Set **Hide** off and remove the colour. Untick **Overlay**. The rule still matches but renders nothing visible.
- Or, simpler: delete and re-add later. Drag-to-reorder lets you stash unused rules at the bottom.

We may add a real disable toggle later — see the open issues.

## Hidden chats — how do I see them?

`Alt+H` toggles visibility of hidden chats. They re-appear (with a slightly dimmer style) until you press `Alt+H` again or reload.

## I’m on Firefox and the badge counter doesn’t show

Firefox’s `browserAction.setBadgeText` works, but Firefox respects badge colour from the manifest differently than Chrome. The behaviour is on our radar; tracking issue welcome.

## Where does the data go?

It doesn’t. The extension reads and writes only its own storage (`chrome.storage.sync`/`local`). It does not call any server. See [[Privacy and Security]].

## Can I contribute?

Yes! Read [[Contributing]].
