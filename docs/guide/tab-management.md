---
title: 'Tab Management — Open, Pin, Mute and Close Tabs in Nav0'
description: 'How tabs work in Nav0 v0.5.1: where new tabs open, pinning and muting, the tab menu, closing and reopening tabs, and hibernation after 72 hours unused.'
eyebrow: Tabs & Windows
tagline: 'Where new tabs open, what the tab menu does, and what happens to tabs you close or leave alone.'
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
            "name": "What happens to tabs I don't look at for a long time?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Nav0 checks once an hour and unloads any tab you haven't switched to for more than 72 hours. The tab keeps its place, title and icon, and loads its page again when you click it. Its back/forward history, scroll position and anything typed into the page are lost. There is no setting to turn this off."
            }
          },
          {
            "@type": "Question",
            "name": "Are pinned tabs saved with the session?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Yes. The saved session records which tabs are pinned, and a restored session puts the pins back. See Sessions & Restore."
            }
          },
          {
            "@type": "Question",
            "name": "Can I close a tab with a middle click?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 has no middle-click action on tabs. Close a tab with its × button, ⌘W / Ctrl+W, or Close Tab in the tab's right-click menu."
            }
          }
        ]
      }
---

# Tab Management

Each Nav0 window has one row of tabs: new tabs open at the end of it or next to the page that opened them, pinned tabs shrink to an icon on the left, and a tab you haven't looked at for 72 hours is unloaded until you come back to it.

::: tip At a glance
- **New tab:** <kbd>⌘T</kbd> / <kbd>Ctrl+T</kbd>, or the **+** button after the last tab ("New tab").
- **Close a tab:** <kbd>⌘W</kbd> / <kbd>Ctrl+W</kbd>, or the **×** on the tab. Closing a window's last tab closes the window.
- **Reopen a closed tab:** a tab closed with its **×** or the tab menu comes back with <kbd>⇧⌘T</kbd> / <kbd>Ctrl+Shift+T</kbd>, or from **⋮ › History › Recently Closed**. See [Sessions & Restore](/guide/sessions).
- **Tab menu:** right-click a tab to pin, reload, duplicate, print, mute, move or close it.
- **Private windows:** the same tab strip, but closed tabs are not remembered.
:::

<figure class="guide-shot">
  <img src="/guide/tabs-pinned-muted.webp" alt="The Nav0 tab strip. At the left, two pinned tabs show only the GitHub and DuckDuckGo icons. They are followed by tabs titled Web browser…, Hacker News, MDN Web Docs, Lobsters, Home - BB… with a muted-speaker icon, and The Verge." width="1024" height="86" loading="lazy" decoding="async">
  <figcaption>Two pinned tabs at the left show only their icons. The "Home - BB…" tab is muted: a speaker with an × sits after its icon.</figcaption>
</figure>

## How to use it

### Open tabs

| How you open it | Where the tab goes | In front or behind |
| --- | --- | --- |
| <kbd>⌘T</kbd> / <kbd>Ctrl+T</kbd>, the **+** button, **⋮ › New Tab** | End of the strip | In front, on the New Tab page |
| A link that opens a new tab (a `target="_blank"` link, <kbd>⌘</kbd>/<kbd>Ctrl</kbd>-click, middle-click) | Right after the page it came from | Behind |
| Right-click a link › **Open link in new tab** | Right after the page it came from | Behind |
| A result in [Command K](/guide/command-k) that isn't an open tab (an open tab is switched to) | End of the strip | In front |

A tab opened from a page always goes immediately to the right of that page, so several links opened one after another end up in reverse order: the newest sits next to the page. New tabs never go in among pinned tabs; they start after the last pinned tab.

When the tabs no longer fit, each one shrinks from 220 px down to 72 px wide. Past that the strip scrolls: arrow buttons ("Scroll tabs left", "Scroll tabs right") appear at its ends and move it 200 px per click. Hover a tab to see its full title.

To switch tabs, click one, use [Tab Jump](/guide/tab-jump) (<kbd>⌥</kbd> / <kbd>Alt</kbd> + the tab's number), the [Tab Switcher](/guide/tab-switcher) (<kbd>⌘O</kbd> / <kbd>Ctrl+O</kbd>), or [Command K](/guide/command-k).

### Reorder tabs

Drag a tab along the strip. The other tabs slide out of its way, and the strip scrolls when you hold the tab near either end. Press <kbd>Esc</kbd> during the drag to put it back. Pinned tabs only move among pinned tabs, and unpinned among unpinned. Dragging a tab out of the strip moves it to another window: see [Moving Tabs Between Windows](/guide/moving-tabs).

In normal windows on macOS the drag is the system's own: the tab stays dimmed in its place, a marker shows where it will land, and it moves when you let go. See [On macOS](/guide/moving-tabs#on-macos).

### The tab menu

Right-click any tab:

<figure class="guide-shot">
  <img src="/guide/tab-context-menu.webp" alt="The right-click menu of a tab: Pin Tab; Reload Tab, Hard Reload Tab, Duplicate Tab, Print…; Mute Tab; Move to Another Window with a submenu arrow, Close Tab, Close Other Tabs." width="340" height="360" loading="lazy" decoding="async">
  <figcaption>The tab menu of an unpinned tab in a normal window.</figcaption>
</figure>

| Item | What it does |
| --- | --- |
| **Pin Tab** / **Unpin Tab** | Pins the tab: it shrinks to a 36 px icon with no title and no × button, and moves to the end of the pinned group at the left. Unpinning puts it first among the unpinned tabs. |
| **Reload Tab** | Reloads the page. On a tab that hasn't loaded yet (restored or hibernated), loads it, without switching to it. |
| **Hard Reload Tab** | Clears the site's stored data and the browser cache, then reloads the page. |
| **Duplicate Tab** | Opens the same web address in a new tab at the end of the strip, in front. The copy starts fresh: no back/forward history, and it isn't pinned. |
| **Print…** | Opens the print dialog for that tab's page. Greyed out while the tab has no page loaded. |
| **Mute Tab** / **Unmute Tab** | Silences the tab. A speaker with an × (tooltip "Muted") appears after its icon. The mark is only a sign: to unmute, use this menu again. |
| **Move to Another Window** | Moves the tab, page still running, to a new window or another open window. Not in private windows. See [Moving Tabs Between Windows](/guide/moving-tabs). |
| **Close Tab** | Closes the tab. It goes into **Recently Closed**. |
| **Close Other Tabs** | Closes every other tab in the window, **pinned tabs included**. Greyed out when the tab is the only one. |

<figure class="guide-shot">
  <img src="/guide/tab-context-menu-pinned.webp" alt="The right-click menu of a pinned tab. The first item reads Unpin Tab, and Print… is greyed out." width="340" height="360" loading="lazy" decoding="async">
  <figcaption>The tab menu of a pinned tab: the first item reads Unpin Tab, and Print… is greyed out.</figcaption>
</figure>

### Close and reopen tabs

- Click the **×** on a tab (its tooltip reads "Close tab (⌘W)" on macOS, "Close tab (Ctrl+W)" elsewhere), press <kbd>⌘W</kbd> / <kbd>Ctrl+W</kbd>, or use **Close Tab** in the tab menu. Pinned tabs have no × button: use the shortcut or the menu.
- When you close the tab you are on, Nav0 switches to the tab on its left, or to the next one if it was the first.
- Closing a window's last tab closes the window.
- Tabs closed with the **×** button or the tab menu, and tabs a page closes itself, go into **Recently Closed**. <kbd>⇧⌘T</kbd> / <kbd>Ctrl+Shift+T</kbd> (**File › Reopen Closed Tab** in the macOS menu bar) reopens the most recent of them in the current window, at the end of the strip. **⋮ › History › Recently Closed** lists up to 10 so you can pick one. Details in [Sessions & Restore](/guide/sessions).

### Hibernation

Once an hour Nav0 looks at every open tab. Any tab you haven't switched to for more than **72 hours** is unloaded: its page is closed to free memory, but the tab keeps its place, title and icon. Click it and the page loads again from its address.

- The active tab of each window, the New Tab page and Nav0's own pages (Settings, History and so on) are never unloaded.
- Pinned tabs and tabs playing audio are **not** exempt.
- What is lost: the tab's back/forward history, its scroll position, and anything you had typed into the page. Mute stays.
- There is no setting to change the 72 hours or turn hibernation off.

Most tabs restored from your last session start out the same way: they show their saved title and icon and load only when you click them. See [Sessions & Restore](/guide/sessions).

## Details

| | |
| --- | --- |
| Tab width | 220 px, shrinking to 72 px (82 px for a muted tab). Pinned tabs are 36 px (56 px when muted). |
| Strip scrolling | Arrow buttons at the ends, 200 px per click. |
| New tab placement | End of the strip, or right after the opening page for tabs opened from a page. Never among pinned tabs. |
| Recently closed tabs | Up to **10**, from all normal windows: tabs closed with the × button, the tab menu or by the page. Kept in memory only, so the list is empty after Nav0 restarts. Nav0's own pages and New Tab pages are not added. |
| Hibernation | Checked every **hour**; tabs not switched to for more than **72 hours**. Not the active tab, not Nav0's own pages. |
| Mute | Kept when the tab navigates, moves to another window or is hibernated. Not kept across a restart. |
| Pinned state | Saved with the session and put back when the session is restored. See [Sessions & Restore](/guide/sessions). |

## In a private window

The tab strip, the tab menu, pinning, muting and reordering work the same. The differences:

- Closed tabs are **not** remembered: <kbd>⇧⌘T</kbd> / <kbd>Ctrl+Shift+T</kbd> doesn't reopen tabs there, and **⋮ › History** shows "Not available in private mode" under Recently Closed.
- The tab menu has no **Move to Another Window**, and tabs can't be dragged out of the strip. See [Private Browsing](/guide/private-browsing).

## What it doesn't do

- **No tab groups and no vertical tabs.** One horizontal strip per window.
- **No sound indicator.** Nav0 doesn't mark tabs that are playing audio; it only marks tabs you muted.
- **No middle-click or double-click actions on tabs.**
- **No "close tabs to the right"**, no "bookmark all tabs" and no "reload all tabs".
- **No per-tab memory or CPU readout.**

## Privacy notes

- Everything about your tabs stays on your device. The Recently Closed tab list lives in memory and is gone when Nav0 quits.
- Your open normal windows and their tabs are saved to a file in Nav0's data folder every 60 seconds, for session restore. Private windows are never saved. See [Sessions & Restore](/guide/sessions).
- A hibernated tab makes a fresh request to its site when you open it again, as any page load does.

## Verify it yourself

- Where new tabs are inserted (after the opener, never among pinned tabs): [`app-window.ts` L492–L538](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L492-L538)
- Links that open a new tab open it in the background, next to the page: [`tab.ts` L1033–L1038](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L1033-L1038)
- The tab menu and its items: [`app-window-manager.ts` L1339–L1471](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L1339-L1471)
- How the × button and the tab menu add a closed tab to Recently Closed: [`app-window-manager.ts` L423–L435](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L423-L435) and [L1403–L1424](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L1403-L1424)
- The limit of 10 closed tabs and the 72-hour, hourly hibernation check: [`app-window-manager.ts` L31–L36 and L244–L264](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L244-L264)
- Which tab becomes active when you close one, and closing the window with its last tab: [`browser-manager.ts` L353–L378](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/browser-manager.ts#L353-L378)
- Tab sizes: [`index.css` L250–L259 and L329–L387](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/index.css#L250-L259)

## FAQ

### What happens to tabs I don't look at for a long time?

Nav0 checks once an hour and unloads any tab you haven't switched to for more than 72 hours. The tab keeps its place, title and icon, and loads its page again when you click it. Its back/forward history, scroll position and anything typed into the page are lost. There is no setting to turn this off.

### Are pinned tabs saved with the session?

Yes. The saved session records which tabs are pinned, and a restored session puts the pins back. See [Sessions & Restore](/guide/sessions).

### Can I close a tab with a middle click?

No. Nav0 has no middle-click action on tabs. Close a tab with its × button, <kbd>⌘W</kbd> / <kbd>Ctrl+W</kbd>, or Close Tab in the tab's right-click menu.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
