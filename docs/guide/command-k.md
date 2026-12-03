---
title: 'Command K — Search Tabs, Bookmarks and History in Nav0'
description: "Command K searches this window's tabs, your bookmarks, history and downloads from one box in Nav0. It runs on your device: nothing is sent while you type."
eyebrow: Find Anything
tagline: 'One box for your open tabs, bookmarks, history and downloads, with a web search at the top.'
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
            "name": "Does Command K search tabs in my other windows?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Command K lists the open tabs of the window you opened it in. To see and search the tabs of every window, use the Tab Switcher (⌘O on macOS, Ctrl+O on Windows and Linux)."
            }
          },
          {
            "@type": "Question",
            "name": "Does typing in Command K send my keystrokes to a search engine?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 v0.5.1 never fetches remote search suggestions. Command K searches the tabs, bookmarks, history and downloads stored on your device. Your query reaches your search engine only when you open the search row at the top of the results."
            }
          },
          {
            "@type": "Question",
            "name": "How many results does Command K show?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Every open tab in the window whose title or address contains your text, plus up to 5 bookmarks, 5 history entries and 5 downloads, newest first. With an empty box it shows the window's open tabs and your 10 most recent history entries."
            }
          },
          {
            "@type": "Question",
            "name": "Does Command K work in private windows?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Yes. In a private window it searches only that private session: its tabs and the bookmarks, history and downloads kept in the private window's in-memory database. Your normal history and bookmarks are not searched."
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
        "name": "How to search tabs, bookmarks and history with Command K in Nav0",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Press ⌘K / Ctrl+K. The box opens over the current page with the cursor in it."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Before you type, it lists this window's open tabs and your 10 most recent history entries."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Type. Results update 200 ms after you stop typing."
          },
          {
            "@type": "HowToStep",
            "position": 4,
            "text": "Move with ↑ ↓, or Tab / Shift+Tab. The selection wraps from the last result to the first."
          },
          {
            "@type": "HowToStep",
            "position": 5,
            "text": "Press Enter to open the selected result, or click it. Esc or a click outside the box closes it."
          }
        ]
      }
---

# Command K

Press <kbd>⌘K</kbd> (macOS) or <kbd>Ctrl+K</kbd> (Windows, Linux) and type: Nav0 searches the window's open tabs, your bookmarks, your history and your downloads together, and offers a web search at the top.

::: tip At a glance
- **Open it:** <kbd>⌘K</kbd> / <kbd>Ctrl+K</kbd>, the <code>&gt;_</code> button in the toolbar ("Super search with Command K"), or **Go To › Command K Interface** in the macOS menu bar.
- **Searches:** open tabs in this window, bookmarks (both lists), history, downloads.
- **Private windows:** works, and searches only that private session.
- **Leaves your device:** nothing, until you choose the web-search row.
:::

<figure class="guide-shot">
  <img src="/guide/command-k-search.webp" alt="Command K open over the New Tab page with the query 'data'. The first row reads 'data — Search with default search engine', followed by a Bookmarks group with three saved pages and a Browsing History group." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Typing "data": the web-search row comes first, then matching bookmarks and history. Each history row is one visit, so a page you opened twice can appear twice.</figcaption>
</figure>

## How to use it

1. Press <kbd>⌘K</kbd> / <kbd>Ctrl+K</kbd>. The box opens over the current page with the cursor in it.
2. Before you type, it lists this window's open tabs and your 10 most recent history entries.
3. Type. Results update 200 ms after you stop typing.
4. Move with <kbd>↑</kbd> <kbd>↓</kbd>, or <kbd>Tab</kbd> / <kbd>Shift+Tab</kbd>. The selection wraps from the last result to the first.
5. Press <kbd>Enter</kbd> to open the selected result, or click it. <kbd>Esc</kbd> or a click outside the box closes it.

<figure class="guide-shot">
  <img src="/guide/command-k-empty.webp" alt="Command K with an empty search box, listing the window's open tabs under 'Open Tabs' (each marked 'Switch to tab') and recent pages under 'Browsing History'." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>With nothing typed: the window's open tabs, then your most recent history.</figcaption>
</figure>

### What each result does

| Result | What <kbd>Enter</kbd> or a click does |
| --- | --- |
| **Search row** (always first once you type) | Opens a **new tab** with your text searched on your default search engine. |
| **Open Tabs** ("Switch to tab") | Switches to that tab. Nothing new opens. |
| **Bookmarks** | Opens the page in a new tab. |
| **Browsing History** | Opens the page in a new tab. |
| **Downloads** | Opens the address the file was downloaded **from** in a new tab. It does not open the file on your disk; use the [Downloads page](/guide/downloads) for that. |

::: info The search row is selected by default
Once you have typed something, the search row sits at the top and is selected. Pressing <kbd>Enter</kbd> straight away searches the web. To open a bookmark or switch to a tab, move down to it first.
:::

## Details

| | |
| --- | --- |
| Open tabs | Every tab in **this window** whose title or address contains your text (not case-sensitive). No limit. |
| Bookmarks | Up to **5**, newest first. Matches the title or the address. Both lists are searched: Bookmarks and Reading Queue. |
| History | Up to **5** visits, newest first. Matches the title or the address. |
| Downloads | Up to **5**, newest first. Matches the file name or the download address. Cancelled downloads are left out. |
| Order of groups | Search row, Open Tabs, Bookmarks, Browsing History, Downloads. |
| Empty box | This window's open tabs, then your **10** most recent history entries. |
| Matching | Plain "contains" matching on your text. No fuzzy matching, no ranking beyond newest first. |

Which search engine the search row uses is set in **Settings › Search**. In v0.5.1 a fresh install uses **Google** until you change it. See [Address Bar & Search](/guide/address-bar).

## In a private window

Command K works the same way in a private window, with one difference: it only sees that private session. Bookmarks, history and downloads come from the private window's in-memory database, so your normal history never shows up there, and nothing you find there was written to disk.

<figure class="guide-shot">
  <img src="/guide/private-command-k.webp" alt="Command K in a private window with the query 'wiki'. The only result is the row 'wiki — Search with default search engine'." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>"wiki" in a private window whose session has no history: nothing local matches, so only the web-search row is offered.</figcaption>
</figure>

## What it doesn't do

- **No tabs from other windows.** Command K lists the current window's tabs only. The [Tab Switcher](/guide/tab-switcher) shows every window.
- **No commands.** There are no actions to run (no "close tab", no "open settings"). It finds things; it doesn't run things.
- **No search suggestions** from your search engine, and no "top hits" from the web. See [Address Bar & Search](/guide/address-bar).
- **No filter by type.** All five kinds of result always appear together.
- **No fuzzy matching.** "gthub" will not find GitHub.

## Privacy notes

- The search runs against data already on your device: the tab list held by Nav0 and the local SQLite database that stores bookmarks, history and downloads.
- **Nothing is sent while you type.** Nav0 v0.5.1 has no code path that fetches remote search suggestions. Your query reaches your search engine only when you open the search row.
- Showing results can't contact the sites in them. The panel's Content Security Policy only allows images from Nav0 itself and `data:`/`blob:` URLs, so icons come from Nav0's local favicon cache, or a letter tile stands in for them.

## Verify it yourself

- How results are gathered, the limits of 5 and 10, and the 200 ms delay: [`command-k.ts` L214–L337](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/command-k/command-k.ts#L214-L337) and [L404](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/command-k/command-k.ts#L404)
- What opening each kind of result does: [`command-k.ts` L141–L154](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/command-k/command-k.ts#L141-L154)
- The bookmark query, and why a private window searches its own database: [`bookmark-manager.ts` L10–L14 and L82–L103](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/bookmark-manager.ts#L10-L14)
- The panel's image policy: [`overlay/index.html` L6–L8](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/index.html#L6-L8)

## FAQ

### Does Command K search tabs in my other windows?

No. Command K lists the open tabs of the window you opened it in. To see and search the tabs of every window, use the [Tab Switcher](/guide/tab-switcher) (<kbd>⌘O</kbd> on macOS, <kbd>Ctrl+O</kbd> on Windows and Linux).

### Does typing in Command K send my keystrokes to a search engine?

No. Nav0 v0.5.1 never fetches remote search suggestions. Command K searches the tabs, bookmarks, history and downloads stored on your device. Your query reaches your search engine only when you open the search row at the top of the results.

### How many results does Command K show?

Every open tab in the window whose title or address contains your text, plus up to 5 bookmarks, 5 history entries and 5 downloads, newest first. With an empty box it shows the window's open tabs and your 10 most recent history entries.

### Does Command K work in private windows?

Yes. In a private window it searches only that private session: its tabs and the bookmarks, history and downloads kept in the private window's in-memory database. Your normal history and bookmarks are not searched.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
