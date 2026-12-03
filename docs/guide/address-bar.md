---
title: 'Address Bar & Search — How Nav0 Reads What You Type'
description: "How Nav0's address bar tells addresses from searches, what its suggestions show, how to pick a search engine, and why nothing you type is sent before Enter."
eyebrow: Find Anything
tagline: 'Type an address or a question. Nav0 tells them apart with one plain rule and suggests only from your own tabs, bookmarks and history.'
verifiedIn: 'v0.5.1'
head:
  - - meta
    - property: og:type
      content: article
  - - meta
    - property: article:section
      content: Documentation
  - - script
    - type: application/ld+json
    - |
      {
        "@context": "https://schema.org",
        "@type": "FAQPage",
        "mainEntity": [
          {
            "@type": "Question",
            "name": "Does Nav0 send what I type in the address bar to a search engine?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Not while you type. Nav0 v0.5.1 never fetches search suggestions; the dropdown is built from your own open tabs, bookmarks and history. Your text reaches your search engine only when you press Enter on something that isn't an address, or choose the search row."
            }
          },
          {
            "@type": "Question",
            "name": "Which search engine does Nav0 use by default?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "A fresh install of Nav0 v0.5.1 searches with Google. You can switch to DuckDuckGo, Bing, Brave Search, Startpage or Ecosia, or add your own engine, in Settings › Search."
            }
          },
          {
            "@type": "Question",
            "name": "Why did typing a file name or a number open a website?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Nav0 treats any text without spaces that contains a dot as an address, with no check against a list of real domains. node.js, 3.14 and notes.txt all open as https:// addresses. To search for them instead, add a second word, such as node.js docs, or use the search row in Command K."
            }
          },
          {
            "@type": "Question",
            "name": "Does Nav0 upgrade http:// addresses to https://?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Yes. An address you type with http:// is opened as https://, unless its host is localhost, 127.0.0.1 or [::1]. There is no automatic fall-back to http://: if the site has no working HTTPS you get Nav0's certificate warning or an error page."
            }
          }
        ]
      }
  - - script
    - type: application/ld+json
    - |
      {
        "@context": "https://schema.org",
        "@type": "HowTo",
        "name": "How to open an address or search from Nav0's address bar",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Click the address bar or press ⌘L / Ctrl+L. The address is selected, and the dropdown shows suggestions for what's in the field."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Type. Suggestions update 120 ms after you stop typing."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Press Enter. With no suggestion selected, Nav0 opens your text as an address or searches it, following the rule below."
          },
          {
            "@type": "HowToStep",
            "position": 4,
            "text": "To use a suggestion, move to it with ↓ / ↑ and press Enter, or click it. Moving past the last suggestion (or above the first) returns to your own text with nothing selected."
          },
          {
            "@type": "HowToStep",
            "position": 5,
            "text": "Esc or Tab closes the dropdown, and so does clicking anywhere else."
          }
        ]
      }
---

# Address Bar & Search

The address bar opens what looks like an address and searches everything else with your default search engine; while you type, it suggests your own open tabs, bookmarks and history, and never asks a search engine for suggestions.

::: tip At a glance
- **Focus it:** <kbd>⌘L</kbd> / <kbd>Ctrl+L</kbd>, or click it. The whole address is selected so you can type over it.
- **Suggestions:** this window's other open tabs, your bookmarks and your history, up to 4 of each, all from your device.
- **Default search engine:** Google on a fresh v0.5.1 install. Change it in **Settings › Search**.
- **Leaves your device:** nothing while you type. Only the search or the page you choose to open.
:::

<figure class="guide-shot">
  <img src="/guide/address-bar-suggestions.webp" alt="The address bar with 'wiki' typed. The dropdown lists 'wiki — Search with default search engine', then a bookmark 'Wikipedia' with its address, then four history entries, each showing a time and an address." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Typing "wiki": the search row first, then a bookmark, then history. History rows show the time of your last visit.</figcaption>
</figure>

## How to use it

1. Click the address bar or press <kbd>⌘L</kbd> / <kbd>Ctrl+L</kbd>. The address is selected, and the dropdown shows suggestions for what's in the field.
2. Type. Suggestions update 120 ms after you stop typing.
3. Press <kbd>Enter</kbd>. With no suggestion selected, Nav0 opens your text as an address or searches it, following [the rule below](#what-counts-as-an-address).
4. To use a suggestion, move to it with <kbd>↓</kbd> / <kbd>↑</kbd> and press <kbd>Enter</kbd>, or click it. Moving past the last suggestion (or above the first) returns to your own text with nothing selected.
5. <kbd>Esc</kbd> or <kbd>Tab</kbd> closes the dropdown, and so does clicking anywhere else.

### What each suggestion does

| Suggestion | What <kbd>Enter</kbd> or a click does |
| --- | --- |
| **Search row** ("Search with default search engine") | Searches your text in this tab. Only shown when your text isn't an address. |
| **Open tab** ("Switch to tab") | Switches to that tab. The tab you're on is never suggested. |
| **Bookmark** | Opens the page in this tab. |
| **History** (shows a time, "Yesterday", "3d ago" or a date) | Opens the page in this tab. |

::: info Nothing is preselected
Unlike [Command K](/guide/command-k), the address bar never selects a suggestion for you. <kbd>Enter</kbd> always goes to exactly what you typed unless you moved to a suggestion first.
:::

<figure class="guide-shot">
  <img src="/guide/address-bar-search.webp" alt="The address bar with 'how private is my browser' typed. The dropdown has a single row: 'how private is my browser — Search with default search engine'." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Text with spaces and no scheme isn't an address, so <kbd>Enter</kbd> searches it. No local page matched, so the search row is the only suggestion.</figcaption>
</figure>

## What counts as an address

When you press <kbd>Enter</kbd>, Nav0 checks your text against these rules in order and uses the first that matches. The New Tab search box uses the same rules.

| # | You type | What happens |
| --- | --- | --- |
| 1 | `Nav0://history`, `Nav0://bookmarks`, `Nav0://downloads`, `Nav0://browser-settings`, `Nav0://new-tab`, `Nav0://about` | Opens that built-in page. |
| 2 | An app link starting with `mailto:`, `tel:`, `callto:`, `sms:`, `facetime:`, `webcal:`, `slack:`, `zoommtg:`, `zoomus:`, `msteams:`, `discord:`, `spotify:`, `vscode:`, `vscode-insiders:`, `obsidian:`, `notion:`, `figma:`, `linear:` or `raycast:` | Handed to your operating system's default app for it, without asking. The tab doesn't change. |
| 3 | `file://…` | Opens the local file. |
| 4 | `http://…` | Rewritten to `https://…` and opened, unless the host is `localhost`, `127.0.0.1` or `[::1]`. There's no fall-back to `http://`. |
| 5 | `https://…`, or `http://` to `localhost`, `127.0.0.1` or `[::1]` | Opened as typed. |
| 6 | A local name with no scheme: `localhost`, `127.0.0.1`, `0.0.0.0`, `[::1]`, or a name ending in `.localhost`, `.local`, `.test`, `.lan`, `.internal` or `.home.arpa`, with or without a port | Opened over `http://`, because local servers rarely have certificates. `localhost:3000` becomes `http://localhost:3000`. |
| 7 | Anything with no spaces that contains a dot | Opened as `https://` plus your text. `github.com` becomes `https://github.com`. |
| 8 | Everything else | Searched with your default search engine. |

Rule 7 doesn't check against a list of real domains: `node.js`, `3.14` and `notes.txt` all open as web addresses. To search for one of those, add a second word, or use the search row in [Command K](/guide/command-k), which searches whatever you type.

## Search engines

Pick the engine in **Settings › Search**. It is used by the address bar, the New Tab search box and Command K's search row. A fresh install searches with Google.

| Built-in engine | Search address |
| --- | --- |
| DuckDuckGo | `https://duckduckgo.com/?q=…` |
| Google | `https://www.google.com/search?q=…` |
| Bing | `https://www.bing.com/search?q=…` |
| Brave Search | `https://search.brave.com/search?q=…` |
| Startpage | `https://www.startpage.com/search?q=…` |
| Ecosia | `https://www.ecosia.org/search?q=…` |

**Custom engines:** enter a name and a search address with `%s` where the query goes, for example `https://example.com/search?q=%s`, and choose **Add Engine**, then pick it in the **Engine** drop-down. Nav0 refuses an address without `%s`. Your query is URL-encoded before it replaces `%s`.

## Other things in the address bar

- **Left of the address:** a magnifier while you're editing, on Nav0's own pages and after a page fails to load; otherwise the page's connection icon, a lock or a warning. See [Connection Security](/guide/connection-security).
- **Right of the address:** the Reader Mode button on readable pages ([Reader Mode](/guide/reader-mode)), a download button on PDFs, and the bookmark button, which cycles through bookmark → Reading Queue → removed ([Bookmarks](/guide/bookmarks)). The bookmark button doesn't appear on Nav0's own pages or blank tabs, and all of these hide while you're editing the address.
- **At rest**, the address is drawn with the site's main domain emphasized. When the field has focus, it shows the full address exactly as stored.

## What it doesn't do

- **No search suggestions from a search engine**, and no "top sites" or trending searches. Suggestions only come from your own data.
- **No inline completion.** Nav0 doesn't finish the address for you as you type; you choose a suggestion with the arrow keys.
- **No search keywords or shortcuts** (such as typing `w term` to search Wikipedia). Custom engines are picked in Settings, not from the address bar.
- **No Reading Queue items in suggestions.** Only bookmarks from your Bookmarks list are suggested.

## Privacy notes

- **Nothing is sent while you type.** Nav0 v0.5.1 has no code that fetches remote suggestions.
- **Suggestions come from your device:** the tabs Nav0 holds for this window and the local database of bookmarks and history. In a private window, that is the private window's in-memory database.
- **Typed `http://` is upgraded to `https://`**, except for `localhost`, `127.0.0.1` and `[::1]`. Local network names typed without a scheme (rule 6) open over plain HTTP.
- **App links leave Nav0 without asking.** A `mailto:` or `zoommtg:` link you type is handed straight to the app your system has set for it.

## Verify it yourself

- The address rules and the list of app links: [`address-input.ts` L9–L87](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/common/address-input.ts#L9-L87)
- The order they're applied in, and the https upgrade: [`tab.ts` L280–L345](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L280-L345) and [L2231–L2243](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L2231-L2243)
- Built-in page addresses: [`app-constants.ts` L411–L416](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/constants/app-constants.ts#L411-L416)
- Suggestions, the 120 ms delay and the limit of 4: [`url-autocomplete.ts` L31–L32 and L177–L288](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/url-autocomplete.ts#L177-L288)
- Keys and closing: [`url-autocomplete.ts` L140–L151 and L296–L389](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/url-autocomplete.ts#L296-L389)
- Enter with nothing selected: [`browser-manager.ts` L238–L249](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/browser-manager.ts#L238-L249)
- The search engines and the default: [`settings-types.ts` L105–L145 and L389–L392](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/types/settings-types.ts#L389-L392), and how the engine is chosen: [`search-engine.ts` L16–L37](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/web/search-engine.ts#L16-L37)

## FAQ

### Does Nav0 send what I type in the address bar to a search engine?

Not while you type. Nav0 v0.5.1 never fetches search suggestions; the dropdown is built from your own open tabs, bookmarks and history. Your text reaches your search engine only when you press <kbd>Enter</kbd> on something that isn't an address, or choose the search row.

### Which search engine does Nav0 use by default?

A fresh install of Nav0 v0.5.1 searches with Google. You can switch to DuckDuckGo, Bing, Brave Search, Startpage or Ecosia, or add your own engine, in **Settings › Search**.

### Why did typing a file name or a number open a website?

Nav0 treats any text without spaces that contains a dot as an address, with no check against a list of real domains. `node.js`, `3.14` and `notes.txt` all open as `https://` addresses. To search for them instead, add a second word, such as `node.js docs`, or use the search row in [Command K](/guide/command-k).

### Does Nav0 upgrade http:// addresses to https://?

Yes. An address you type with `http://` is opened as `https://`, unless its host is `localhost`, `127.0.0.1` or `[::1]`. There is no automatic fall-back to `http://`: if the site has no working HTTPS you get Nav0's certificate warning or an error page.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
