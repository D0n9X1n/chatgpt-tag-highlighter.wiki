# Filter Bar

The filter bar sits above the conversation list in the ChatGPT sidebar. It’s a row of clickable pills — one per visible tag rule, plus an `All` pill — that lets you filter the sidebar to show only chats matching one or more tags.

## Behaviour

- **`All` pill** — clears the selection. Sidebar shows everything.
- **Tag pill** — toggles that tag in/out of the active filter set.
- **Multi-select** — click any number of tag pills. The sidebar shows chats matching **any** active tag (set union, not intersection).
- **Hidden rules** — a rule with `hide: true` does not get a pill (it’s already hidden by another mechanism — see [[Configuration]]).
- **Auto-hide** — the filter bar hides itself if you have fewer than 2 visible-tag rules. With one or zero pills there’s nothing meaningful to filter.

## Persistence (new in v1.0.0)

Your selection now survives:

| Action | Behaviour |
|---|---|
| **Page refresh** | Selection restored from `storage.local`. |
| **SPA navigation** within ChatGPT | In-memory; nothing to do. |
| **Closing the tab and reopening** | Selection restored. |
| **Two tabs open** | Click in tab A → tab B updates within ~500 ms via `storage.onChanged`. |
| **Editing rules** in Options | Selection is **pruned** to the new visible-tag set, not cleared. Tags you delete drop silently. |
| **Deleting a tag** that was in your selection | Pruned silently on the next page load (or immediately on live-sync). |
| **Reducing rules to fewer than 2 visible** | Filter bar hides; selection clamps to empty. |

## Storage location

| Key | Where | Why |
|---|---|---|
| `tagHighlighterConfigV1` | `storage.sync` (preferred) / `local` (fallback) | Your rules; roams across signed-in browsers. |
| `tagHighlighterUiStateV1` | `storage.local` only | Your filter selection; intentionally device-local, immune to options-page writes. |

The two are kept in **separate keys** so that:

1. The Options page can write the full config object without clobbering your live filter selection.
2. Rapid pill clicks don’t hit `storage.sync`’s 120 writes/min rate limit.
3. Filter selection doesn’t roam across devices (which would be confusing — a different machine has a different working context).

## Performance

- Pill clicks are debounced 400 ms before writing to storage; that means rapid clicks coalesce into a single write.
- The pending write is force-flushed on `pagehide` and `visibilitychange→hidden`, so a click + immediate refresh never loses data.
- Cross-tab live-sync compares the new set to the current set before re-rendering, so storage echo events from your own writes are no-ops.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Alt + F` | Focus the first filter pill (use `Tab` / arrow keys to navigate). |
| `Alt + H` | Toggle visibility of hidden chats (chats in `hide: true` rules). |

## Implementation notes

The filter set is an in-memory `Set<string>` of tag names in `src/content.js`. On every toggle, [`scheduleSaveActiveFilters()`](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/src/content.js) debounces a write to `chrome.storage.local` under the `tagHighlighterUiStateV1` key.

A `bootReady` flag guards the cross-tab live-sync handler against firing before `main()` has loaded the config — events that arrive during boot are stashed and replayed once.

See the [PR that introduced persistence](https://github.com/D0n9X1n/chatgpt-tag-highlighter/pull/13) for the full design discussion.

## Resetting

If you want to clear your saved selection without clicking the `All` pill, you can:

1. Click `All` — it persists `[]` and live-syncs.
2. Or in `chrome://extensions` → details → **Inspect views: chatgpt.com** → run `chrome.storage.local.remove('tagHighlighterUiStateV1')` in the console.

Either way, the next page load comes up with no filter active.
