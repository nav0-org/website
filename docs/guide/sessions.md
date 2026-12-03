---
title: 'Sessions & Restore — Reopen Tabs and Windows in Nav0'
description: 'What Nav0 v0.5.1 opens at startup, how to reopen closed tabs and windows, what the saved session holds, and where it is stored.'
eyebrow: Tabs & Windows
tagline: 'What Nav0 opens when it starts, and how to get back a tab or window you closed.'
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
            "name": "How many closed tabs and windows can I reopen?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Up to 10 tabs and 3 windows. The tab list is kept in memory and is empty after Nav0 restarts. The window list is saved on disk and survives a restart."
            }
          },
          {
            "@type": "Question",
            "name": "Are private windows restored?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Private windows are never saved in the session, their closed tabs and windows are not recorded, and the History menu shows Not available in private mode in a private window."
            }
          }
        ]
      }
---

# Sessions & Restore

Nav0 can start with the windows it saved last time, a set of pages you choose, or a New Tab page, and lists recently closed tabs and windows so you can reopen them.

::: tip At a glance
- **On startup:** Settings › On Startup › **Continue where you left off** (the default), **Open the New Tab page**, or **Open a specific page or set of pages**.
- **Reopen a closed tab:** <kbd>⇧⌘T</kbd> / <kbd>Ctrl+Shift+T</kbd>, or **⋮ › History › Recently Closed**.
- **Reopen a closed window:** **⋮ › History › Recently Closed Windows**.
- **Private windows:** never saved, never listed.
:::

<figure class="guide-shot">
  <img src="/guide/settings-startup.webp" alt="Nav0 Settings on the On Startup page. Under Launch Behavior, three choices: Open the New Tab page, Continue where you left off (selected), and Open a specific page or set of pages." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Settings › On Startup, with Continue where you left off selected.</figcaption>
</figure>

## How to use it

### Choose what opens at startup

Open **Settings › On Startup** (<kbd>⌘,</kbd> / <kbd>Ctrl+,</kbd>). Under **Launch Behavior**:

| Option | Shown as | What opens |
| --- | --- | --- |
| **Open the New Tab page** | "Start with a fresh new tab every time." | One window with a New Tab page. |
| **Continue where you left off** (default) | "Restore tabs from your previous browsing session." | The normal windows and tabs in the saved session (see [Details](#details)). If there is nothing saved, a New Tab page. |
| **Open a specific page or set of pages** | "Choose which pages open when the browser starts." | One window with a tab for each page in the **Startup Pages** list, the first one in front. With an empty list, a New Tab page. |

The change is saved when you click an option ("Startup setting updated").

To fill the list for the third option, type an address in the **Startup Pages** field ("e.g., https://example.com") and click **Add**. Pressing <kbd>Enter</kbd> doesn't add it. An address without `http://` or `https://` gets `https://` in front. If the result still isn't a valid URL (for example, it contains a space), Nav0 shows "Please enter a valid URL". Each page has a remove button ("Remove").

Starting Nav0 from a terminal with `-p` or `-u` skips all three: you get only the window you asked for. See [Command Line](/guide/command-line).

### Reopen a closed tab

Tabs you close with the **×** button or the tab's right-click menu (**Close Tab**, **Close Other Tabs**), and tabs a page closes itself, go into **Recently Closed**. Press <kbd>⇧⌘T</kbd> / <kbd>Ctrl+Shift+T</kbd> (**File › Reopen Closed Tab** in the macOS menu bar) to reopen the most recent of them, or pick one from **⋮ › History › Recently Closed**. The tab opens in the window you are in, at the end of the strip, in front. It loads the page fresh: its back/forward history and scroll position don't come back.

The list holds up to **10** tabs from all normal windows, newest first. It lives in memory only, so it is empty after a restart. Nav0's own pages (Settings, History and the rest) and New Tab pages are not added.

### Reopen a closed window

<figure class="guide-shot">
  <img src="/guide/options-history.webp" alt="The ⋮ menu's History submenu: Show All History with Ctrl+Shift+H, a Recently Closed section reading No recently closed tabs, and a Recently Closed Windows section listing 'BBC News - Breaking news, vid…' with 9 tabs, 'Hacker News' with 9 tabs, and a third row cut off at the bottom." width="604" height="545" loading="lazy" decoding="async">
  <figcaption>⋮ › History. Each closed window is shown by its first tab's title and its number of tabs.</figcaption>
</figure>

Open **⋮ › History** and click a window under **Recently Closed Windows**. Each row shows the title of the window's **first** tab and how many tabs it had. The list holds the last **3** normal windows you closed, newest first, and is saved on disk, so it survives a restart. Windows closed by quitting Nav0 are included. A window that closed because you closed its last tab is not added.

A reopened window comes back as a new window with the web pages it had open: the first one loads, and the others show their titles and load only when you click them.

## Details

| | |
| --- | --- |
| When the session is saved | Every **60 seconds** while Nav0 runs, and when you quit Nav0 on macOS. |
| What is saved per window | Each tab's address, title, pinned state and a copy of its site icon (the image itself, not a web address), plus which tab was active. |
| What isn't saved | Private windows; New Tab pages and Nav0's own pages; window size and position; back/forward history; scroll positions; form input; mute. A window with only New Tab or Nav0 pages isn't saved at all. |
| How a session comes back | One window per saved window. The first tab and the active tab load; the other tabs show their saved title and icon and load when you click them. Pins are put back and the active tab is in front. |
| Recently closed tabs | Up to **10**, in memory only. |
| Recently closed windows | Last **3**, on disk: each tab's address and title, the tab count, and when the window closed. |
| Files | `session-state.json` and `closed-windows.json` in Nav0's data folder. |

Nav0's data folder:

| OS | Folder |
| --- | --- |
| Linux | `~/.config/Nav0` |
| macOS | `~/Library/Application Support/Nav0` |
| Windows | `%APPDATA%\Nav0` |

## In a private window

Private windows are left out of all of this. They are never saved in the session, tabs and windows closed in them are not recorded, <kbd>⇧⌘T</kbd> / <kbd>Ctrl+Shift+T</kbd> doesn't reopen tabs there, and **⋮ › History** shows "Not available in private mode" under both Recently Closed lists. See [Private Browsing](/guide/private-browsing).

<figure class="guide-shot">
  <img src="/guide/private-options-history.webp" alt="The History submenu in a private window: under Recently Closed and under Recently Closed Windows, the text Not available in private mode." width="604" height="545" loading="lazy" decoding="async">
  <figcaption>In a private window, both lists read "Not available in private mode".</figcaption>
</figure>

## What it doesn't do

- **No named sessions** and no way to save a set of windows to open later, apart from the Startup Pages list.
- **No sync.** The session lives on this device only.
- **No restore of window size or position.**
- **No crash prompt.** There is no "restore after crash" dialog; with Continue where you left off, Nav0 restores whatever was last saved.

## Privacy notes

- Everything here stays on your device. Nothing is uploaded.
- `session-state.json` and `closed-windows.json` hold the addresses and titles of pages you had open, in plain JSON.

## Verify it yourself

- What opens at startup for each option: [`app-window-manager.ts` L114–L140](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L114-L140)
- Saving every 60 seconds, and what is saved: [`session-manager.ts` L12–L87](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/session-manager.ts#L12-L87)
- How a session is restored: [`session-manager.ts` L109–L157](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/session-manager.ts#L109-L157)
- Saving on quit: [`index.ts` L147–L151](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/index.ts#L147-L151)
- The limits of 10 tabs and 3 windows: [`app-window-manager.ts` L31–L36](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L31-L36), and how closed windows are recorded: [L266–L316](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L266-L316)
- Reopening tabs and windows: [`app-window-manager.ts` L1195–L1253](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L1195-L1253)
- The History submenu: [`options-menu.ts` L323–L427](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/options-menu/options-menu.ts#L323-L427)

## FAQ

### How many closed tabs and windows can I reopen?

Up to 10 tabs and 3 windows. The tab list is kept in memory and is empty after Nav0 restarts. The window list is saved on disk and survives a restart.

### Are private windows restored?

No. Private windows are never saved in the session, their closed tabs and windows are not recorded, and the History menu shows "Not available in private mode" in a private window.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
