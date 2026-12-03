---
title: 'Keyboard Shortcuts — Nav0 Keys on macOS, Windows, Linux'
description: 'The keyboard shortcuts in Nav0 v0.5.1 for macOS, Windows and Linux: tabs, windows, navigation, find, zoom and tab jump, checked against the source code.'
eyebrow: Find Anything
tagline: 'Tabs, windows, navigation, find and zoom: the keys Nav0 responds to, on each platform.'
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
            "name": "Can I change keyboard shortcuts in Nav0?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. In Nav0 v0.5.1 the list in Settings › Keyboard Shortcuts is read-only, and every key on this page is fixed."
            }
          },
          {
            "@type": "Question",
            "name": "How do I switch to the next or previous tab with the keyboard?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Nav0 v0.5.1 has no next-tab or previous-tab key. Jump to a tab by its position with Option+number on macOS or Alt+number on Windows and Linux, open the Tab Switcher with ⌘O or Ctrl+O, or find a tab with Command K."
            }
          },
          {
            "@type": "Question",
            "name": "Where can I see the shortcuts on Windows and Linux?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Nav0 windows have no menu bar on Windows and Linux. The ⋮ menu shows the keys for its own items, Settings › Keyboard Shortcuts shows a list of 21 actions, and this page lists Nav0's keys for each platform."
            }
          }
        ]
      }
---

# Keyboard Shortcuts

Nav0 v0.5.1 has fixed keyboard shortcuts for tabs, windows, navigation, find and zoom, on macOS and on Windows and Linux; none of them can be remapped.

::: tip At a glance
- **The main modifier:** <kbd>⌘</kbd> on macOS, <kbd>Ctrl</kbd> on Windows and Linux.
- **Where the app shows them:** the menu bar on macOS; the <kbd>⋮</kbd> menu for its own items; **Settings › Keyboard Shortcuts** for a read-only list of 21 actions.
- **Remapping:** not possible in v0.5.1.
- **Leaves your device:** nothing. Shortcuts are handled inside Nav0.
:::

<figure class="guide-shot">
  <img src="/guide/settings-shortcuts.webp" alt="Settings, Keyboard Shortcuts section: a 'Search shortcuts…' box, category chips (All, Tabs, Window, Navigation, Utilities, Bookmarks, and a 'Dev…' chip cut off at the edge) and a table with Action, Category and Shortcut columns: New Tab Ctrl T, Close Tab Ctrl W, Reopen Closed Tab Ctrl Shift T, New Window Ctrl N, New Private Window Ctrl Shift N, Reload Page Ctrl R, Hard Reload Ctrl Shift R, Back Alt Left, Forward Alt Right." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Settings › Keyboard Shortcuts on Linux: a search box, category chips and a table with no control to change a key.</figcaption>
</figure>

## How to use it

- On **macOS**, the menu-bar items show their keys, and the tables below give the same keys as glyphs: <kbd>⌘</kbd> Command, <kbd>⌥</kbd> Option, <kbd>⇧</kbd> Shift, <kbd>⌃</kbd> Control.
- On **Windows and Linux**, Nav0's windows are frameless and have no menu bar. The keys work anyway. The <kbd>⋮</kbd> menu shows the keys for New Tab, New Window, New Private Window, Print, Find in Page, Downloads, Bookmarks, Developer Tools and Settings, and for Show All History in its History submenu. Open PDF File shows no key, but <kbd>Ctrl+Shift+O</kbd> opens it.

<figure class="guide-shot">
  <img src="/guide/options-menu.webp" alt="Nav0's ⋮ menu on Linux: New Tab Ctrl+T, New Window Ctrl+N, New Private Window Ctrl+Shift+N, Open PDF File with no key, Print Ctrl+P, Find in Page Ctrl+F, a Zoom row reading 125% with minus, plus and reset buttons, Downloads Ctrl+Shift+D, History with a submenu arrow, Bookmarks Ctrl+Shift+B, Help with a submenu arrow, Developer Tools Ctrl+Shift+I and Settings Ctrl+,." width="424" height="540" loading="lazy" decoding="async">
  <figcaption>The ⋮ menu on Linux. Open PDF File shows no key.</figcaption>
</figure>

## All shortcuts

### Tabs and windows

| Action | macOS | Windows & Linux | Notes |
| --- | --- | --- | --- |
| New tab | <kbd>⌘T</kbd> | <kbd>Ctrl+T</kbd> | Opens the [New Tab page](/guide/new-tab). |
| Close tab | <kbd>⌘W</kbd> | <kbd>Ctrl+W</kbd> | |
| Reopen closed tab | <kbd>⇧⌘T</kbd> | <kbd>Ctrl+Shift+T</kbd> | Reopens the newest entry in **⋮ › History › Recently Closed**, a list shared by all normal windows, as a new tab in this window. Normal windows only. |
| New window | <kbd>⌘N</kbd> | <kbd>Ctrl+N</kbd> | |
| New private window | <kbd>⇧⌘N</kbd> | <kbd>Ctrl+Shift+N</kbd> | See [Private Browsing](/guide/private-browsing). |
| Close window | — | — | No key. **File › Close Window** in the macOS menu bar closes the window. |
| Jump to tab by number | <kbd>⌥1</kbd>, <kbd>⌥2</kbd>… | <kbd>Alt+1</kbd>, <kbd>Alt+2</kbd>… | Hold the modifier and type the number, even two digits. See [Tab Jump](/guide/tab-jump). |
| Tab Switcher | <kbd>⌘O</kbd> | <kbd>Ctrl+O</kbd> | Every tab in every normal window, or in every private one. See [Tab Switcher](/guide/tab-switcher). |
| Full screen | <kbd>⌃⌘F</kbd> | <kbd>F11</kbd> | |

### Navigation and the page

| Action | macOS | Windows & Linux | Notes |
| --- | --- | --- | --- |
| Back | <kbd>⌘[</kbd> | <kbd>Alt+←</kbd> | |
| Forward | <kbd>⌘]</kbd> | <kbd>Alt+→</kbd> | |
| Reload | <kbd>⌘R</kbd> | <kbd>Ctrl+R</kbd> | |
| Hard reload | <kbd>⇧⌘R</kbd> | <kbd>Ctrl+Shift+R</kbd> | Clears the site's stored data and the browser cache, then reloads. |
| Focus the address bar | <kbd>⌘L</kbd> | <kbd>Ctrl+L</kbd> | Selects the whole address. See [Address Bar & Search](/guide/address-bar). |
| Print | <kbd>⌘P</kbd> | <kbd>Ctrl+P</kbd> | |
| Open a PDF file | <kbd>⇧⌘O</kbd> | <kbd>Ctrl+Shift+O</kbd> | Opens a file picker for `.pdf` files, to open one in a new tab. |
| Reader mode | — | — | No key. Use the Reader Mode button in the address bar ([Reader Mode](/guide/reader-mode)), or **View › Toggle Reader Mode** in the macOS menu bar. |

### Finding things

| Action | macOS | Windows & Linux | Notes |
| --- | --- | --- | --- |
| Command K | <kbd>⌘K</kbd> | <kbd>Ctrl+K</kbd> | Tabs, bookmarks, history and downloads. See [Command K](/guide/command-k). |
| Find in page | <kbd>⌘F</kbd> | <kbd>Ctrl+F</kbd> | See [Page Tools](/guide/page-tools). |
| Bookmarks | <kbd>⇧⌘B</kbd> | <kbd>Ctrl+Shift+B</kbd> | Opens the Bookmarks page in a new tab, every time. |
| History | <kbd>⇧⌘H</kbd> | <kbd>Ctrl+Shift+H</kbd> | Opens the History page in a new tab. |
| Downloads | <kbd>⇧⌘D</kbd> | <kbd>Ctrl+Shift+D</kbd> | Opens the Downloads page in a new tab. |
| Settings | <kbd>⌘,</kbd> | <kbd>Ctrl+,</kbd> | Opens Settings in a new tab. |

### Zoom

| Action | macOS | Windows & Linux |
| --- | --- | --- |
| Zoom in | <kbd>⌘=</kbd> or <kbd>⌘+</kbd> | <kbd>Ctrl+=</kbd> or <kbd>Ctrl++</kbd> |
| Zoom out | <kbd>⌘-</kbd> | <kbd>Ctrl+-</kbd> |
| Actual size (100%) | <kbd>⌘0</kbd> | <kbd>Ctrl+0</kbd> |

Zoom keys work whether the page or the toolbar has focus. A trackpad pinch zooms in the same steps.

### Editing

| Action | macOS | Windows & Linux |
| --- | --- | --- |
| Undo | <kbd>⌘Z</kbd> | <kbd>Ctrl+Z</kbd> |
| Cut | <kbd>⌘X</kbd> | <kbd>Ctrl+X</kbd> |
| Copy | <kbd>⌘C</kbd> | <kbd>Ctrl+C</kbd> |
| Paste | <kbd>⌘V</kbd> | <kbd>Ctrl+V</kbd> |

In the macOS menu bar, the Edit menu also has Paste and Match Style, Delete and Select All. Nav0 doesn't assign keys to these; they come with the menu item types it uses.

### Developer

| Action | macOS | Windows & Linux | Notes |
| --- | --- | --- | --- |
| Developer tools | <kbd>⌥⌘I</kbd> | <kbd>Ctrl+Shift+I</kbd> | Opens or closes the tools for the current page, while **Enable developer tools** is on in **Settings › Developer** (it's on by default). |

### Inside panels and bars

| Where | Keys |
| --- | --- |
| [Command K](/guide/command-k) | <kbd>↑</kbd> <kbd>↓</kbd> or <kbd>Tab</kbd> / <kbd>Shift+Tab</kbd> move (and wrap around), <kbd>Enter</kbd> opens, <kbd>Esc</kbd> closes. |
| [Tab Switcher](/guide/tab-switcher) | <kbd>←</kbd> <kbd>→</kbd> one card, <kbd>↑</kbd> <kbd>↓</kbd> four cards, <kbd>Tab</kbd> / <kbd>Shift+Tab</kbd> one card, <kbd>Enter</kbd> switches, <kbd>Esc</kbd> closes. |
| <kbd>⋮</kbd> menu | <kbd>↑</kbd> <kbd>↓</kbd> move (and wrap around), <kbd>→</kbd> opens a submenu, <kbd>←</kbd> goes back to its row, <kbd>Enter</kbd> chooses, <kbd>Esc</kbd> closes. |
| [Address bar](/guide/address-bar) suggestions | <kbd>↑</kbd> <kbd>↓</kbd> move, <kbd>Enter</kbd> opens, <kbd>Esc</kbd> or <kbd>Tab</kbd> closes. |
| [New Tab](/guide/new-tab) search box | <kbd>↑</kbd> <kbd>↓</kbd> or <kbd>Tab</kbd> / <kbd>Shift+Tab</kbd> move (and wrap around), <kbd>Enter</kbd> opens, <kbd>Esc</kbd> clears. |
| Find bar | <kbd>Enter</kbd> next match, <kbd>Shift+Enter</kbd> previous match, <kbd>Esc</kbd> closes. On Windows and Linux, <kbd>Alt+C</kbd> turns **Match case** on or off. |
| [Permission](/guide/permissions) strip | <kbd>Esc</kbd> answers **Deny Once** while focus is in the browser's toolbar area rather than in the page. |

### macOS menu items without Nav0 keys

The macOS app menu (About, Services, Hide, Hide Others, Show All, Quit) and the Window menu (Minimize, Zoom, Bring All to Front) use Electron's standard menu items. Nav0's code doesn't set their keys; they behave like the same items in other Mac apps.

## Details

| | |
| --- | --- |
| Zoom steps | 25%, 33%, 50%, 67%, 75%, 80%, 90%, 100%, 110%, 125%, 150%, 175%, 200%, 250%, 300%, 400%, 500%. |
| Zoom modifier | <kbd>⌘</kbd> on macOS, <kbd>Ctrl</kbd> elsewhere, with <kbd>=</kbd> or <kbd>+</kbd> (in), <kbd>-</kbd> or <kbd>_</kbd> (out), <kbd>0</kbd> (reset). A combination that also includes <kbd>Alt</kbd> / <kbd>⌥</kbd> doesn't zoom. |
| Tab jump | <kbd>Alt</kbd> / <kbd>⌥</kbd> plus digits from the number row or the number pad, read when you release <kbd>Alt</kbd> or 700 ms after the last digit. |
| Settings list | 21 actions, in 7 categories: Tabs, Window, Navigation, Utilities, Bookmarks, Developer, View. |
| Remapping | Not available. |

## What it doesn't do

- **No remapping.** The Settings list is read-only.
- **No next-tab / previous-tab key.** There is no <kbd>Ctrl+Tab</kbd>, <kbd>Ctrl+PageDown</kbd> or equivalent in v0.5.1. Use [Tab Jump](/guide/tab-jump), the [Tab Switcher](/guide/tab-switcher) or [Command K](/guide/command-k).
- **No <kbd>⌘1</kbd>–<kbd>⌘9</kbd> / <kbd>Ctrl+1</kbd>–<kbd>Ctrl+9</kbd>.** Jumping to a tab uses <kbd>⌥</kbd> / <kbd>Alt</kbd> with the number instead.
- **No "bookmark this page" key.** Use the bookmark button in the address bar ([Bookmarks](/guide/bookmarks)).
- **No system-wide shortcuts.** Nav0's keys only work while a Nav0 window is focused.

## Privacy notes

- Nav0 looks at key presses inside pages for exactly two things: the zoom keys and <kbd>Alt</kbd> / <kbd>⌥</kbd> plus a digit. Those presses are used and not passed on to the page; everything else goes to the page untouched.
- No key press is recorded, stored or sent anywhere.

## Verify it yourself

- The menu keys: [`app-menu-manager.ts` L19–L363](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-menu-manager.ts#L19-L363)
  - Reopen Closed Tab, in normal windows only: [L84–L95](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-menu-manager.ts#L84-L95)
  - What Hard Reload clears: [L139–L160](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-menu-manager.ts#L139-L160)
  - Close Window: [L172–L177](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-menu-manager.ts#L172-L177)
- Zoom keys and steps: [`zoom-manager.ts` L12–L15 and L57–L79](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/zoom-manager.ts#L57-L79)
- Zoom and tab jump from the toolbar and from the page: [`app-window.ts` L200–L216](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L200-L216) and [`tab.ts` L520–L534](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L520-L534)
- Tab jump: [`tab-switch-manager.ts`](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab-switch-manager.ts)
- The Settings list and its read-only renderer: [`settings-types.ts` L226–L377](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/types/settings-types.ts#L226-L377) and [`browser-settings/index.ts` L1011–L1024](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/browser-settings/index.ts#L1011-L1024)
- Keys shown in the ⋮ menu: [`options-menu.ts` L193–L220](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/options-menu/options-menu.ts#L193-L220); keys inside it: [L274–L316](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/options-menu/options-menu.ts#L274-L316)
- Find bar keys: [`find-in-page.ts` L94–L125](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/find-in-page.ts#L94-L125)
- Permission strip <kbd>Esc</kbd>: [`permission-prompt.ts` L116–L123](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/permission-prompt.ts#L116-L123)

## FAQ

### Can I change keyboard shortcuts in Nav0?

No. In Nav0 v0.5.1 the list in **Settings › Keyboard Shortcuts** is read-only, and every key on this page is fixed.

### How do I switch to the next or previous tab with the keyboard?

Nav0 v0.5.1 has no next-tab or previous-tab key. Jump to a tab by its position with <kbd>Option</kbd>+number on macOS or <kbd>Alt</kbd>+number on Windows and Linux, open the [Tab Switcher](/guide/tab-switcher) with <kbd>⌘O</kbd> or <kbd>Ctrl+O</kbd>, or find a tab with [Command K](/guide/command-k).

### Where can I see the shortcuts on Windows and Linux?

Nav0 windows have no menu bar on Windows and Linux. The <kbd>⋮</kbd> menu shows the keys for its own items, **Settings › Keyboard Shortcuts** shows a list of 21 actions, and this page lists Nav0's keys for each platform.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
