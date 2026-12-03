---
title: 'New Tab Page — Search, Bookmarks and Frequent Sites in Nav0'
description: "Nav0's New Tab page: one search box for your tabs, bookmarks, history, downloads and the web, plus rows of your bookmarks and most-visited pages. No feeds."
eyebrow: Find Anything
tagline: 'A greeting, a search box and the sites you actually use. No news, no sponsored tiles, nothing from the network.'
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
            "name": "Does the New Tab page load anything from the internet?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Its Content Security Policy blocks every network request: the page may only load scripts, styles and data from Nav0 itself, and images from Nav0 itself or data: URLs. Site icons come from Nav0's local favicon cache."
            }
          },
          {
            "@type": "Question",
            "name": "Can I change what the New Tab page shows?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Not in v0.5.1. There is no setting for the page's content and no option to open a different page in new tabs. The two rows of tiles are built from your bookmarks and history, so they change as you browse."
            }
          },
          {
            "@type": "Question",
            "name": "Why does the same site appear twice under Frequently Visited?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "The row counts visits per exact address. Two pages of the same site, such as its home page and a page you return to often, are counted separately and can both make the top 8."
            }
          },
          {
            "@type": "Question",
            "name": "What does Enter do in the New Tab search box?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "With no result selected, Enter treats your text the way the address bar does: an address such as example.com opens, anything else is searched with your default search engine, in the same tab. To open a result instead, select it with the arrow keys first."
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
        "name": "How to search from Nav0's New Tab page",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Open a new tab. The cursor is already in the search box, and it goes back there whenever the page regains focus."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Type. 180 ms after you stop, results replace the tile rows."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Press Enter with nothing selected and your text goes where the address bar would send it: an address opens, anything else is searched. See Address Bar & Search for the exact rule."
          },
          {
            "@type": "HowToStep",
            "position": 4,
            "text": "To open a result instead, select it with ↓ ↑ or Tab / Shift+Tab (the selection wraps around), then press Enter, or click it."
          },
          {
            "@type": "HowToStep",
            "position": 5,
            "text": "Esc clears the box and brings the tiles back. Clicking anywhere outside the search box and its results does the same."
          }
        ]
      }
---

# New Tab Page

Every new tab opens Nav0's New Tab page: a greeting, a search box that finds your open tabs, bookmarks, history and downloads, and up to two rows of shortcuts built from your own browsing.

::: tip At a glance
- **Opens with:** <kbd>⌘T</kbd> / <kbd>Ctrl+T</kbd>, the <kbd>+</kbd> button on the tab strip, and the first tab of a new window (<kbd>⌘N</kbd> / <kbd>Ctrl+N</kbd>, or <kbd>⇧⌘N</kbd> / <kbd>Ctrl+Shift+N</kbd> for a private one).
- **Search box:** the same sources as [Command K](/guide/command-k), but results open in this tab.
- **Tiles:** up to 8 of your bookmarks, most visited first, and up to 8 of your most-visited pages.
- **Leaves your device:** nothing. The page is not allowed to make network requests.
:::

<figure class="guide-shot">
  <img src="/guide/new-tab.webp" alt="The New Tab page: the greeting 'Rise and shine', a search box, a Bookmarks row of eight site tiles and a Frequently Visited row of eight site tiles." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Both rows come from your own data. Under Frequently Visited, Notion and Figma appear twice and Linear three times, because the row counts visits per exact address, not per site.</figcaption>
</figure>

## How to use it

1. Open a new tab. The cursor is already in the search box, and it goes back there whenever the page regains focus.
2. Type. 180 ms after you stop, results replace the tile rows.
3. Press <kbd>Enter</kbd> with nothing selected and your text goes where the address bar would send it: an address opens, anything else is searched. See [Address Bar & Search](/guide/address-bar) for the exact rule.
4. To open a result instead, select it with <kbd>↓</kbd> <kbd>↑</kbd> or <kbd>Tab</kbd> / <kbd>Shift+Tab</kbd> (the selection wraps around), then press <kbd>Enter</kbd>, or click it.
5. <kbd>Esc</kbd> clears the box and brings the tiles back. Clicking anywhere outside the search box and its results does the same.

### What each result does

| Result | What <kbd>Enter</kbd> or a click does |
| --- | --- |
| **Search row** ("Search with default search engine") | Searches your text with your default search engine **in this tab**. Only offered when your text isn't an address. |
| **Open Tabs** ("Switch to tab") | Switches to that tab. |
| **Bookmarks** | Opens the page in this tab. |
| **Browsing History** | Opens the page in this tab. |
| **Downloads** | Opens the address the file was downloaded **from**, in this tab. |

::: info Different from Command K
Command K selects its search row for you and opens results in a new tab. The New Tab search box selects nothing, so <kbd>Enter</kbd> goes to exactly what you typed, and every result replaces the New Tab page in the same tab.
:::

## Details

### Search

| | |
| --- | --- |
| Open tabs | Every tab in **this window** whose title or address contains your text. No limit. |
| Bookmarks | Up to **5**, from both Bookmarks and Reading Queue. |
| History | Up to **5** visits. |
| Downloads | Up to **5**. |
| Order of groups | Search row, Open Tabs, Bookmarks, Browsing History, Downloads. |
| Address-like text | No search row is offered, and if nothing matches, no results panel opens at all. |

### The tile rows

| | |
| --- | --- |
| **Bookmarks** | Takes your newest 100 bookmarks and newest 100 Reading Queue items, counts how often each address appears in your history, and shows the 8 most visited. |
| **Frequently Visited** | Groups your history by exact address, leaves out Nav0's own pages, and shows the 8 addresses with the most visits; ties go to the most recent visit. |
| Each tile | The site's icon, the page title (or the domain when there's no title), and the domain without `www.`. |
| Clicking a tile | Opens it in this tab. |
| Empty rows | A row with nothing to show is hidden. A fresh profile shows only the greeting and the search box. |

Because Frequently Visited counts exact addresses, `example.com/` and `example.com/inbox` are two entries, and the same site can take two tiles.

### The greeting

The heading is picked at random from 10 phrases for the time of day on your computer's clock, each time the page loads.

| Time | Example phrases |
| --- | --- |
| 05:00–07:59 | "Good morning", "Rise and shine", "Quiet mornings are the best" |
| 08:00–11:59 | "Good morning", "Morning", "Hope your morning's going well" |
| 12:00–13:59 | "Good afternoon", "Lunchtime already?", "Midday check-in" |
| 14:00–16:59 | "Good afternoon", "Afternoon", "Hope your day's going well" |
| 17:00–20:59 | "Good evening", "Evening", "Winding down?" |
| 21:00–23:59 | "Good evening", "Getting late", "Cozy hours" |
| 00:00–04:59 | "Burning the midnight oil?", "Night owl mode", "The small hours" |

## In a private window

In a private window the page works the same way, but it only sees the private session: searches and both tile rows read the private session's in-memory database, which every open private window shares. A private session starts with no bookmarks or history, so its first New Tab page shows just the greeting and the search box.

<figure class="guide-shot">
  <img src="/guide/private-new-tab.webp" alt="The New Tab page in a private window: the tab strip carries a lavender 'Private' label, and the page shows the greeting 'The day is young' and the search box, with no tile rows." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>A private window whose session has no bookmarks or history: both tile rows are hidden.</figcaption>
</figure>

## What it doesn't do

- **No news, sponsored tiles, weather or wallpapers.** Nothing on the page comes from the internet.
- **No editing the tiles.** You can't pin, remove or reorder a tile. To drop one, delete the bookmark on the [Bookmarks page](/guide/bookmarks) or its visits on the [History page](/guide/history).
- **No setting for the page.** There's no option to hide a row or to open a different page in new tabs.
- **No search suggestions from your search engine.** See [Address Bar & Search](/guide/address-bar).

## Privacy notes

- **The page can't reach the network.** Its Content Security Policy is `default-src 'self'`, with images limited to `'self'` and `data:`. Fetches, remote scripts and remote images are all blocked, so drawing the tiles contacts none of the sites on them. Icons come from Nav0's local favicon cache, or a letter tile stands in.
- **Search runs on your device**, against the tabs Nav0 holds and the local database of bookmarks, history and downloads.
- **What you type stays local** until you open the search row or press <kbd>Enter</kbd> on text that isn't an address; only then does your query go to your search engine.

## Verify it yourself

- The page's Content Security Policy: [`new-tab/index.html` L5–L8](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/new-tab/index.html#L5-L8)
- The greetings and how one is picked: [`new-tab/index.ts` L10–L124](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/new-tab/index.ts#L10-L124)
- What the search box searches, and when the search row is offered: [`new-tab/index.ts` L297–L405](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/new-tab/index.ts#L297-L405)
- Keys, the 180 ms delay, and Enter with nothing selected: [`new-tab/index.ts` L420–L470](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/new-tab/index.ts#L420-L470)
- Results open in this tab: [`new-tab/index.ts` L217–L229](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/new-tab/index.ts#L217-L229)
- The two tile rows: [`new-tab/index.ts` L485 and L557–L607](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/new-tab/index.ts#L557-L607), [`browsing-history-manager.ts` L169–L192](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/browsing-history-manager.ts#L169-L192), [`bookmark-manager.ts` L105–L139](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/bookmark-manager.ts#L105-L139)
- New tabs and new windows open this page: [`app-menu-manager.ts` L62–L68](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-menu-manager.ts#L62-L68) and [`app-window.ts` L260](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L260)

## FAQ

### Does the New Tab page load anything from the internet?

No. Its Content Security Policy blocks every network request: the page may only load scripts, styles and data from Nav0 itself, and images from Nav0 itself or `data:` URLs. Site icons come from Nav0's local favicon cache.

### Can I change what the New Tab page shows?

Not in v0.5.1. There is no setting for the page's content and no option to open a different page in new tabs. The two rows of tiles are built from your bookmarks and history, so they change as you browse.

### Why does the same site appear twice under Frequently Visited?

The row counts visits per exact address. Two pages of the same site, such as its home page and a page you return to often, are counted separately and can both make the top 8.

### What does Enter do in the New Tab search box?

With no result selected, <kbd>Enter</kbd> treats your text the way the address bar does: an address such as `example.com` opens, anything else is searched with your default search engine, in the same tab. To open a result instead, select it with the arrow keys first.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
