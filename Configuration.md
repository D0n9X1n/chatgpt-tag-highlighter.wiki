# Configuration

All configuration happens on the **Options** page. Open it via:

- The browser action — click the toolbar icon, then **Options**, OR
- `chrome://extensions` → ChatGPT Tag Highlighter → **Details** → **Extension options**, OR
- Right-click the toolbar icon → **Options**.

## The rules table

The heart of the options page is the rules table. Each row is one rule.

| Column | What it does |
|---|---|
| `#` | Row number. Rules are matched **top-to-bottom**, so put more-specific tags above more-general ones. |
| `Tag` | The literal substring to look for in chat titles. Case-sensitive. Use brackets if you want them to be visible (`[TODO]` only matches `[TODO]`, not `TODO`). |
| `Match` | `startsWith` (the title must begin with the tag) or `includes` (the tag may appear anywhere). |
| `Colour` | Hex `#RRGGBB`. Pick from the Gruvbox palette swatches or type a custom value. |
| `Hide` | Hide matching chats from the sidebar entirely. Use `Alt+H` to peek at hidden chats. |
| `Overlay` | Whether matching chats appear in the floating dashboard overlay at the top of the page. |
| `🗑` | Delete the rule. |

Rules are autosaved on every change — no Save button to forget.

## Default rules

A fresh install seeds these:

```jsonc
[
  { "tag": "[TODO]", "match": "startsWith", "color": "#fabd2f" },
  { "tag": "[BUG]",  "match": "startsWith", "color": "#fb4934" },
  { "tag": "code",   "match": "includes",   "color": "#83a598" },
  { "tag": "help",   "match": "includes",   "color": "#8ec07c" }
]
```

You can keep, edit, or replace them.

## Suggested tags

There’s no canonical list, but here are tags real users find useful:

| Tag | Use |
|---|---|
| `[TODO]` | Things you owe yourself work on. |
| `[BUG]` | Bugs you’re tracking. |
| `[CR]` | Code reviews. |
| `[DT-Code]` | DT (deep thinking) on code. |
| `[DT-Idea]` | DT on ideas. |
| `[Q]` | Questions you’re still chewing on. |
| `[REF]` | Reference material. |
| `[Travel]`, `[Cook]`, `[Health]` | Personal life buckets. |

Pick what works. The bracket syntax isn’t required — anything you choose to put in your titles will work.

## Reorder

Drag the `≡` handle on the left of each row to reorder. Rules are evaluated top-to-bottom and the first match wins, so order matters when you have overlapping prefixes (`[T` would match `[TODO]` if it sat above it).

## Global settings

Below the rules table:

| Setting | Default | What it does |
|---|---|---|
| **Max chat turns** | `0` (off) | When > 0, prunes long conversations to the last *N* user-assistant turn pairs. Helps with very long chats. |
| **Hide right nav bar** | on | Hides the secondary right-hand panel ChatGPT shows on some pages, giving more horizontal space. |
| **Dim untagged chats** | off | Fades chats in the sidebar that don’t match any rule. Useful for laser-focus mode. |
| **Show toolbar badge** | on | Shows a count of matching chats on the extension icon. Set off if you find it noisy. |

## Import / Export

Power-users can import or export the entire config as JSON.

- **Export** → click *Export*, copy the JSON, paste it into a backup file or a teammate’s browser.
- **Import** → click *Import*, paste a JSON config, click *Apply*. The current config is fully replaced. Validation runs before the swap, so a malformed payload is rejected.

The shared schema is documented in [[Architecture]].

## Rule tester

The bottom of the options page has a tiny live tester. Type a hypothetical chat title, see which (if any) rule matches, with which colour. Useful for debugging overlapping rules.

## Persisted filter selection

Whatever pills you click on the [[Filter Bar]] above the sidebar are persisted to `storage.local` under the `tagHighlighterUiStateV1` key. They’re separate from your config — exporting/importing your rules does **not** export your filter selection.

## Storage backend

The extension prefers `chrome.storage.sync` (so your config follows you across browsers signed into the same Chrome / Firefox account), and falls back to `chrome.storage.local` if sync is unavailable. UI state (active filters) is always in `local`. See [[Architecture]] for the why.
