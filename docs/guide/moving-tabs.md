---
title: 'Moving Tabs Between Windows — Drag, Tab Menu or Tab Switcher'
description: 'Move a tab to another Nav0 window or into a new one by dragging it, from the tab menu, or in the Tab Switcher. The page keeps running: nothing reloads.'
eyebrow: Tabs & Windows
tagline: 'Drag a tab out of its window and the page goes with it, still running.'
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
            "name": "Does a tab reload when I move it to another window?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. The page keeps running: its back/forward history, scroll position, form input and any playing audio or video carry over. Only Nav0's own pages, such as Settings or the New Tab page, load again in the new window."
            }
          },
          {
            "@type": "Question",
            "name": "Can I move a tab into or out of a private window?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Private windows use a separate session that is kept in memory only, so tabs never move between private and normal windows. Inside a private window you can still drag tabs to reorder them."
            }
          },
          {
            "@type": "Question",
            "name": "Why can't I drop a tab onto another window on Linux?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "On a native Wayland session a window can't learn where the pointer is on the screen, so Nav0 shows no drag preview there and can't drop a tab onto another window. A tab dropped outside its strip still opens in a new window. Use Move to Another Window in the tab's right-click menu, or the Tab Switcher, to move a tab into a window that is already open."
            }
          },
          {
            "@type": "Question",
            "name": "What happens when I drag out the only tab of a window?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "It can only join another window: drop it on that window's tab strip. The window it came from then closes. Dropped anywhere else, the tab stays where it was."
            }
          }
        ]
      }
---

# Moving Tabs Between Windows

Drag a tab out of its strip, use **Move to Another Window** in the tab's right-click menu, or drag it between windows in the Tab Switcher: the page moves with its history, scroll position and form input, and nothing reloads.

::: tip At a glance
- **Drag:** pull a tab out of the strip and drop it on another window's tabs, or anywhere else for a new window. <kbd>Esc</kbd> during the drag puts it back (on macOS, only over its own strip).
- **Tab menu:** right-click a tab › **Move to Another Window** › **New Window** or the window you want.
- **Tab Switcher:** <kbd>⌘O</kbd> / <kbd>Ctrl+O</kbd>, then drag a tab onto another window's group.
- **Private windows:** tabs can only be reordered, never moved in or out.
:::

## How to use it

### Drag a tab

1. Press on a tab and move the pointer. After 5 px the tab follows it along the strip; drop it there to reorder.
2. Pull it more than 24 px above or below the strip, or more than 24 px past either side of the window, and the tab comes out: it waits, dimmed, in its old place, and a small copy of it follows the pointer.
3. Let go:
   - **Over another normal window's tab strip:** the tab joins that window where the strip marks it, and that window comes to the front.
   - **Anywhere else** (over the page, the desktop, another window's page area, or a private window): the tab opens in a new window, the same size as the one it came from, placed so the tab sits under the pointer and kept on the screen.

Press <kbd>Esc</kbd> before letting go to cancel: the tab goes back where it was.

<figure class="guide-shot">
  <img src="/guide/tab-drag-preview.webp" alt="A Nav0 tab strip with the MDN Web… tab dimmed in its place. Below the strip, over the page, a small tile with the MDN icon reads 'MDN We…'." width="1024" height="200" loading="lazy" decoding="async">
  <figcaption>The MDN Web Docs tab pulled out of the strip: dimmed in its place, with a small copy of it over the page.</figcaption>
</figure>

A pinned tab stays pinned and goes among the pinned tabs of the window it joins.

**The only tab of a window** can only join another window: drop it on that window's strip, and the window it left closes. Dropped anywhere else it stays put, and no copy follows the pointer unless it is over another window's strip.

### On macOS

In normal windows on macOS, Nav0 drags tabs with the system's own drag and drop, because that is the only kind of drag that survives swiping to another Space or a full-screen window. It looks a little different:

- The system draws the tab under the pointer, and the tab waits dimmed in its place.
- Every normal window's strip marks where the tab would land while you drag over it, the tab's own strip included.
- Let go over a normal window's strip and the tab goes there (over its own strip, that reorders it). Let go over nothing within 24 px of its own strip and it stays where it was; over nothing anywhere else, it opens in a new window.
- macOS reports <kbd>Esc</kbd> the same way as a drop on nothing: <kbd>Esc</kbd> away from the tab's own strip opens the tab in a new window. Move back over the strip first to cancel.
- If you let go over a page or another app that accepts the drop, the tab stays where it was.

### On Linux under Wayland

When Nav0 runs as a native Wayland app, a window can't learn where the pointer is on the screen or place itself, so there is no drag preview and no dropping onto another window. A tab pulled out of the strip opens in a new window, wherever the compositor puts it. To move a tab into a window that is already open, use **Move to Another Window** in the tab menu, or the [Tab Switcher](/guide/tab-switcher).

### Move to Another Window

Right-click a tab and open **Move to Another Window**:

<figure class="guide-shot">
  <img src="/guide/move-to-window-menu.webp" alt="A tab's right-click menu with Move to Another Window highlighted. Its submenu lists New Window, a separator, then two windows by title: 'Local-first software: You own your data, in spite of the cloud' and 'Electronic Frontier Foundation | Defending your rights in the digital world'." width="830" height="370" loading="lazy" decoding="async">
  <figcaption>The submenu lists New Window, then the other open windows by title.</figcaption>
</figure>

- **New Window** opens the tab in a window of its own. It is greyed out when the tab is the only one in its window.
- Below the separator, every other **normal** window is listed by the title of its active tab (or "Window 1", "Window 2" … when that tab has no title). Private windows are not listed.

The tab goes to the end of the chosen window's strip (the end of the pinned tabs, if it is pinned), becomes its active tab, and that window comes to the front, restored if it was minimized.

### In the Tab Switcher

Open the [Tab Switcher](/guide/tab-switcher) with <kbd>⌘O</kbd> / <kbd>Ctrl+O</kbd>. When two or more normal windows are open its footer reads "drag to reorder or move between windows": drag a tab onto another window's group to move it there. The tab goes to the end of that window and the switcher closes.

<figure class="guide-shot">
  <img src="/guide/tab-switcher.webp" alt="The Tab Switcher listing three windows, Window 1, Window 2 and Window 3, with 8, 6 and 5 tabs. The footer reads 'drag to reorder or move between windows'." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>With three windows open, the Tab Switcher shows each window as a group, and its footer reads "drag to reorder or move between windows".</figcaption>
</figure>

## Details

| | |
| --- | --- |
| What moves with the tab | The running page: back/forward history, scroll position, form input, playing audio and video, mute, reader mode. Nothing reloads. |
| What doesn't | The find bar closes. Nav0's own pages (Settings, History, Bookmarks, Downloads, New Tab and the rest) load again in the new window. |
| Permission prompts | A prompt waiting for an answer (camera, location and so on) moves with the tab and shows in the new window. |
| Recently Closed | A moved tab is not a closed tab: it isn't added to the list. |
| The window it left | If the tab was its active one, switches to the tab on its left (or the next one, if it was the first) without coming to the front. Closes if that was its last tab, and isn't added to Recently Closed Windows. |
| Drag distances | 5 px to start a drag; 24 px outside the strip to pull the tab out; the strip scrolls when the pointer is within 32 px of either end. |
| Drop target | On Windows and on Linux under X11: the top 40 px (the tab strip) of another normal window, with the pointer outside the window the tab came from. Where windows overlap, the most recently focused one takes it. |

## In a private window

Tabs in a private window can be dragged along the strip to reorder them, and that's all. They can't be pulled out of the strip, the tab menu has no **Move to Another Window**, and the Tab Switcher only offers "drag to reorder tabs". Private windows never take tabs from normal windows either: drop a normal window's tab on a private window and it opens in a new normal window instead. The two kinds of window use separate sessions, and the private one is kept in memory only. See [Private Browsing](/guide/private-browsing).

## What it doesn't do

- **No moving several tabs at once.** Tabs move one at a time.
- **No merging windows.** There is no "move all tabs to this window".
- **No moving between private and normal windows**, in either direction.

## Privacy notes

- Moving a tab happens inside Nav0 on your device. The page isn't reloaded, so the site gets no new request because of the move.
- On macOS the system drag carries one marker of the type `application/x-nav0-tab` and nothing else: no address, no title, no tab or window id. A page the pointer passes over during the drag can see that such a drag is happening, as it can for any drag.

## Verify it yourself

- Moving a tab with its page running, and why private windows are left out: [`app-window-manager.ts` L211–L242](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L211-L242)
- What the old window gives up (find bar, permission prompt, next active tab) and how the new one takes the tab in: [`app-window.ts` L792–L893](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L792-L893)
- The 5, 24 and 32 px distances: [`tab-drag.ts` L48–L57](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/tab-drag.ts#L48-L57)
- Where a drop lands, the 40 px strip, and the new window's size: [`tab-drag-manager.ts` L207–L241 and L337–L389](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab-drag-manager.ts#L337-L389)
- No drag preview and no dropping onto windows under Wayland: [`tab-drag-manager.ts` L90–L99](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab-drag-manager.ts#L90-L99)
- The Move to Another Window submenu: [`app-window-manager.ts` L1429–L1468](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L1429-L1468)

## FAQ

### Does a tab reload when I move it to another window?

No. The page keeps running: its back/forward history, scroll position, form input and any playing audio or video carry over. Only Nav0's own pages, such as Settings or the New Tab page, load again in the new window.

### Can I move a tab into or out of a private window?

No. Private windows use a separate session that is kept in memory only, so tabs never move between private and normal windows. Inside a private window you can still drag tabs to reorder them.

### Why can't I drop a tab onto another window on Linux?

On a native Wayland session a window can't learn where the pointer is on the screen, so Nav0 shows no drag preview there and can't drop a tab onto another window. A tab dropped outside its strip still opens in a new window. Use **Move to Another Window** in the tab's right-click menu, or the [Tab Switcher](/guide/tab-switcher), to move a tab into a window that is already open.

### What happens when I drag out the only tab of a window?

It can only join another window: drop it on that window's tab strip. The window it came from then closes. Dropped anywhere else, the tab stays where it was.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
