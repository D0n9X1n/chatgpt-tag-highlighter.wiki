# ChatGPT Tag Highlighter — Wiki

A small browser extension (Chrome + Firefox) that lets you tag your ChatGPT conversations with `[TODO]`, `[BUG]`, `[CR]`, `[DT-Code]`, … and have the sidebar give them coloured stripes, optional hiding, and a multi-select filter bar.

> 100 % local, 0 telemetry, 0 network calls beyond `chatgpt.com` itself.
> [MIT-licensed](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/LICENSE) source. Vanilla JS, no build tools required for development.

## At a glance

[![Tests](https://github.com/D0n9X1n/chatgpt-tag-highlighter/actions/workflows/test.yml/badge.svg)](https://github.com/D0n9X1n/chatgpt-tag-highlighter/actions/workflows/test.yml)
[![CodeQL](https://github.com/D0n9X1n/chatgpt-tag-highlighter/actions/workflows/codeql.yml/badge.svg)](https://github.com/D0n9X1n/chatgpt-tag-highlighter/actions/workflows/codeql.yml)
[![GitHub release](https://img.shields.io/github/v/release/D0n9X1n/chatgpt-tag-highlighter)](https://github.com/D0n9X1n/chatgpt-tag-highlighter/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/LICENSE)

## Quick links

| Topic | Page |
|---|---|
| Install the extension | [[Installation]] |
| Configure your tag rules | [[Configuration]] |
| Use the multi-select filter bar | [[Filter Bar]] |
| Build from source | [[Building from Source]] |
| Run the test suite | [[Testing]] |
| Understand the code layout | [[Architecture]] |
| Common issues & fixes | [[FAQ]] |
| What we collect (spoiler: nothing) | [[Privacy and Security]] |
| Help & contribute | [[Contributing]] |

## What it does

- **Tag rules** — define a tag (e.g. `[TODO]`), a colour, and a match mode (`startsWith` or `includes`). Conversations whose titles match get a coloured left stripe and tinted background in the sidebar.
- **Filter bar** — clickable pills above the chat list. Pick one or more tags to show only matching chats. The selection now [persists across page refresh and live-syncs across tabs](Filter-Bar) (added in v1.0.0).
- **Hide** — flag a tag as “hide” to keep matching chats out of the sidebar entirely. Toggle them back with `Alt+H`.
- **Dim untagged** — optionally fade chats that don’t match any rule, for laser-focus mode.
- **Floating overlay** — a compact dashboard at the top of the page summarising matched chats per tag.
- **Badge counter** — shows how many tagged chats exist on the toolbar icon.
- **Turn pruning** — optionally trim long conversations to the last *N* turns to lighten the DOM.
- **Theme-aware** — picks up ChatGPT’s light/dark theme automatically.

## What it does NOT do

- It does not read or transmit your conversation contents.
- It does not call any third-party server.
- It does not need any login, account, or API token.
- It does not modify what you send to OpenAI in any way.

See [[Privacy and Security]] for the longer version.

## Install

| Platform | Link |
|---|---|
| Chrome / Edge / Brave | [Chrome Web Store](https://chromewebstore.google.com/detail/chatgpt-tag-highlighter/icbohdklajadeahncipfnldhpalhkgdh) |
| Firefox | [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/chatgpt-tag-highlighter/) |
| Power users | [[Building from Source]] |

## Project status

- **v1.0.0** is the first stable release (2026-05-04). See [Releases](https://github.com/D0n9X1n/chatgpt-tag-highlighter/releases) and [CHANGELOG](https://github.com/D0n9X1n/chatgpt-tag-highlighter/blob/main/CHANGELOG.md).
- Active maintenance. Issue tracker is [here](https://github.com/D0n9X1n/chatgpt-tag-highlighter/issues).
- Releases are automated from a `v*` git tag — see [[Building from Source]].
