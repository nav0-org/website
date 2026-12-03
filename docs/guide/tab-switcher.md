---
title: 'Tab Switcher — Find Any Tab Across Your Nav0 Windows'
description: 'The Nav0 Tab Switcher (⌘O / Ctrl+O) shows the tabs of all your normal windows, or all your private ones, as one grid to search, switch to, reorder and drag.'
eyebrow: Find Anything
tagline: 'The tabs of all your normal windows, or all your private ones, on one screen: search them, switch, or drag a tab elsewhere.'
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
            "name": "What is the difference between the Tab Switcher and Command K?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "The Tab Switcher shows the open tabs of every window of the same kind, normal or private, and nothing else. Command K lists only the current window's tabs, but also searches your bookmarks, history and downloads and offers a web search."
            }
          },
          {
            "@type": "Question",
            "name": "Does the Tab Switcher show my private windows?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Only when you open it from a private window. Opened from a normal window it lists normal windows only; opened from a private window it lists private windows only. The two never appear together."
            }
          },
          {
            "@type": "Question",
            "name": "Can I close tabs from the Tab Switcher?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. It switches to, reorders and moves tabs. To close a tab, use the tab strip or ⌘W on macOS, Ctrl+W on Windows and Linux."
            }
          },
          {
            "@type": "Question",
            "name": "Why can't I drag a tab to another window?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Moving a tab needs at least two normal windows open. Tabs in private windows can't be moved to another window at all; inside a private window you can only reorder them."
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
        "name": "How to find and switch to a tab with Nav0's Tab Switcher",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Press ⌘O / Ctrl+O. The grid opens over the current page with the cursor in the search box and the first card selected."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Type to filter. The grid updates 100 ms after you stop typing and keeps only the tabs whose title or address contains your text. Windows with no match drop out."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Move the selection with the arrow keys, or Tab / Shift+Tab. The selection stops at the first and last card; it doesn't wrap."
          },
          {
            "@type": "HowToStep",
            "position": 4,
            "text": "Press Enter, or click a card, to switch to that tab. If it is in another window, Nav0 activates it there and focuses its page, which brings that window forward."
          },
          {
            "@type": "HowToStep",
            "position": 5,
            "text": "Esc, a click outside the grid, or ⌘O / Ctrl+O again closes the switcher."
          }
        ]
      }
---

# Tab Switcher

Press <kbd>⌘O</kbd> (macOS) or <kbd>Ctrl+O</kbd> (Windows, Linux) to see the open tabs of all your windows of the same kind, normal or private, as one grid, grouped by window; type to narrow it down and press <kbd>Enter</kbd> to switch.

::: tip At a glance
- **Open it:** <kbd>⌘O</kbd> / <kbd>Ctrl+O</kbd>. It is also **Go To › Tab Switcher** in the macOS menu bar. There is no toolbar button and no entry in the <kbd>⋮</kbd> menu, so on Windows and Linux the key is the only way in.
- **Shows:** every tab in every open window of the same kind: all normal windows, or all private windows.
- **Also does:** reorders tabs, and moves tabs between normal windows, by drag and drop.
- **Leaves your device:** nothing.
:::

<figure class="guide-shot">
  <img src="/guide/tab-switcher.webp" alt="The Tab Switcher open over a page: a 'Ctrl+O' badge, a search box reading 'Search across all tabs…' and '19 tabs' at the right, then three groups headed Window 1, Window 2 and Window 3, each a grid of tab cards. The footer hint reads 'drag to reorder or move between windows'." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Three windows, 19 tabs. Each window gets a header with its tab count, and a dot marks the tab that is active in that window.</figcaption>
</figure>

## How to use it

1. Press <kbd>⌘O</kbd> / <kbd>Ctrl+O</kbd>. The grid opens over the current page with the cursor in the search box and the first card selected.
2. Type to filter. The grid updates 100 ms after you stop typing and keeps only the tabs whose title or address contains your text. Windows with no match drop out.
3. Move the selection with the arrow keys, or <kbd>Tab</kbd> / <kbd>Shift+Tab</kbd>. The selection stops at the first and last card; it doesn't wrap.
4. Press <kbd>Enter</kbd>, or click a card, to switch to that tab. If it is in another window, Nav0 activates it there and focuses its page, which brings that window forward.
5. <kbd>Esc</kbd>, a click outside the grid, or <kbd>⌘O</kbd> / <kbd>Ctrl+O</kbd> again closes the switcher.

<figure class="guide-shot">
  <img src="/guide/tab-switcher-search.webp" alt="The Tab Switcher with 'wiki' typed in the search box. One card remains, 'Web browser - Wikipedia', under the header 'Window 1 — 1 tab'. The counter at the top still reads '19 tabs'." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Typing "wiki" leaves one card. The "19 tabs" counter still counts every open tab, not the matches.</figcaption>
</figure>

### Keys

| Key | What it does |
| --- | --- |
| <kbd>→</kbd> / <kbd>←</kbd> | Next / previous card |
| <kbd>↓</kbd> / <kbd>↑</kbd> | Four cards forward / back |
| <kbd>Tab</kbd> / <kbd>Shift+Tab</kbd> | Next / previous card |
| <kbd>Enter</kbd> | Switch to the selected tab |
| <kbd>Esc</kbd> | Close |

::: info Window boundaries
<kbd>↓</kbd> and <kbd>↑</kbd> move four places through the whole list of cards, across window groups: near the end of a window's group, the jump can carry into the next window's group. Within four cards of either end of the list, they stop on the first or last card.
:::

### Reorder tabs and move them between windows

- **Reorder:** drag a card and drop it before or after another card of the same window. That window's tab strip changes to the new order and the switcher stays open. Pinned tabs always stay in front: an unpinned tab dropped among pinned ones lands after the last pinned tab.
- **Reordering is off while you search.** Clear the search box to drag within a window.
- **Move to another window:** drag a card onto another window's group. The group highlights as a drop target, the tab moves there with its page still running, and the switcher closes. See [Moving Tabs Between Windows](/guide/moving-tabs) for what survives a move.
- **Moving needs two or more normal windows.** With two or more, the footer reads "drag to reorder or move between windows", even while you search. Otherwise it reads "drag to reorder tabs", and it disappears while you search.

## Details

| | |
| --- | --- |
| Grid | 4 cards per row; 3 in a window 768 px wide or less, 2 at 500 px or less. |
| Card | The site's icon, the page title (or the address when there's no title), a pin icon for pinned tabs, and a dot on each window's active tab. |
| Window groups | One per window, in the order the windows were opened, headed "Window 1", "Window 2"… with the tab count. Headers appear only when the switcher lists more than one window. |
| Window names | Positions, not fixed names. Close Window 1 and the next time you open the switcher, the old Window 2 is called Window 1. |
| Card order | The order of the tabs in each window's tab strip, not most recently used. |
| Tab counter | Top right. The total number of tabs in the listed windows. It doesn't change while you filter. |
| Search | Case-insensitive "contains" match on title and address. No fuzzy matching, no limit on results. |
| No matches | "No matching tabs found". |

## In a private window

Opened from a private window, the Tab Switcher lists only private windows, named "Private Window 1", "Private Window 2" and so on, and the footer shows "Private mode". Your normal windows don't appear, and a normal window's switcher never shows private tabs.

Tabs can't be dragged between private windows, or between a private and a normal window. Inside a private window you can still drag to reorder.

## What it doesn't do

- **No closing tabs.** There's no close button and no close key in the grid.
- **No bookmarks, history or downloads.** For those, use [Command K](/guide/command-k).
- **No page previews.** Cards show the icon and title, not a thumbnail of the page.
- **No most-recently-used order.** Cards follow the tab strip. To jump by position without opening anything, see [Tab Jump](/guide/tab-jump).
- **No fuzzy matching.** "gthub" will not find GitHub.

## Privacy notes

- The grid is built from the list of tabs Nav0 already holds in memory for each window. Nothing about it is stored.
- Searching happens inside the panel, on that list. Nothing is sent anywhere.
- Showing the grid can't contact the sites in it. The panel's Content Security Policy only allows images from Nav0 itself and `data:`/`blob:` URLs, so icons come from Nav0's local favicon cache, or a letter tile stands in.

## Verify it yourself

- Rendering, the counter, window headers and the drag hint: [`command-o.ts` L145–L165](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/command-o/command-o.ts#L145-L165)
- Fewer columns in a narrow window: [`command-o.css` L364–L375](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/command-o/command-o.css#L364-L375)
- The search filter and the 100 ms delay: [`command-o.ts` L320–L339](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/command-o/command-o.ts#L320-L339) and [L438–L444](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/command-o/command-o.ts#L438-L444)
- Keys, and the four-card step of <kbd>↓</kbd> and <kbd>↑</kbd> (L22): [`command-o.ts` L357–L405](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/command-o/command-o.ts#L357-L405)
- Reordering with pinned tabs kept first, and moving between windows: [`command-o.ts` L107–L143](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/command-o/command-o.ts#L107-L143) and [L189–L200](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/command-o/command-o.ts#L189-L200)
- Which windows are listed, and how they are named: [`app-window-manager.ts` L788–L829](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L788-L829)
- Private windows can't send or receive tabs: [`app-window-manager.ts` L831–L843](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L831-L843)
- The same key closes it: [`app-window.ts` L979–L991](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L979-L991)
- The panel's image policy: [`overlay/index.html` L5–L8](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/index.html#L5-L8)

## FAQ

### What is the difference between the Tab Switcher and Command K?

The Tab Switcher shows the open tabs of every window of the same kind, normal or private, and nothing else. [Command K](/guide/command-k) lists only the current window's tabs, but also searches your bookmarks, history and downloads and offers a web search.

### Does the Tab Switcher show my private windows?

Only when you open it from a private window. Opened from a normal window it lists normal windows only; opened from a private window it lists private windows only. The two never appear together.

### Can I close tabs from the Tab Switcher?

No. It switches to, reorders and moves tabs. To close a tab, use the tab strip or <kbd>⌘W</kbd> on macOS, <kbd>Ctrl+W</kbd> on Windows and Linux.

### Why can't I drag a tab to another window?

Moving a tab needs at least two normal windows open. Tabs in private windows can't be moved to another window at all; inside a private window you can only reorder them.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
