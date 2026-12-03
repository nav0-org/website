---
title: 'Page Tools — Find, Zoom, Print and PDFs in Nav0'
description: 'Find in page, zoom, printing, the PDF viewer, the link address bar, the right-click menu, Hard Reload, full screen and developer tools in Nav0 v0.5.1.'
eyebrow: Reading & Page Tools
tagline: 'The everyday tools for the page in front of you: find, zoom, print, PDFs, links and reloading.'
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
            "name": "What is the difference between Reload and Hard Reload?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Reload loads the page again. Hard Reload clears the site's stored data and the browser cache, then reloads."
            }
          },
          {
            "@type": "Question",
            "name": "How far can I zoom?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "From 25% to 500%, in 17 fixed steps: 25, 33, 50, 67, 75, 80, 90, 100, 110, 125, 150, 175, 200, 250, 300, 400 and 500%. Each press of the zoom keys, and each step of a pinch or Ctrl+scroll, moves one step."
            }
          },
          {
            "@type": "Question",
            "name": "Why is there no Inspect item when I right-click?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Nav0's right-click menu doesn't include Inspect or View Page Source. Open the developer tools with ⌥⌘I on macOS or Ctrl+Shift+I on Windows and Linux, or from ⋮ › Developer Tools, as long as Enable developer tools is on in Settings › Developer."
            }
          }
        ]
      }
---

# Page Tools

Find text, zoom, print, read PDFs, see where a link goes before you click it, and reload a page: everything here works on the page in the current tab, and none of it sends anything anywhere.

::: tip At a glance
- **Find:** <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd>. **Zoom:** <kbd>⌘+</kbd> <kbd>⌘−</kbd> <kbd>⌘0</kbd> / <kbd>Ctrl++</kbd> <kbd>Ctrl+−</kbd> <kbd>Ctrl+0</kbd>, or the row in the **⋮** menu.
- **Print:** <kbd>⌘P</kbd> / <kbd>Ctrl+P</kbd>. **Open a PDF from disk:** <kbd>⇧⌘O</kbd> / <kbd>Ctrl+Shift+O</kbd>.
- **Reload:** <kbd>⌘R</kbd> / <kbd>Ctrl+R</kbd>. **Hard Reload:** <kbd>⇧⌘R</kbd> / <kbd>Ctrl+Shift+R</kbd>.
- **Full screen:** <kbd>⌃⌘F</kbd> / <kbd>F11</kbd>. **Developer tools:** <kbd>⌥⌘I</kbd> / <kbd>Ctrl+Shift+I</kbd>.
:::

## How to use it

### Find in page

Press <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd>, or choose **⋮ › Find in Page**. A bar opens under the toolbar with the cursor in its field ("Find in page"). Start typing: matches are highlighted 80 ms after you stop, the current one in orange, and the counter shows "3 of 10", or "No matches".

<figure class="guide-shot">
  <img src="/guide/find-bar.webp" alt="The Wikipedia article 'Web browser' with the find bar open under the toolbar. The field holds 'privacy', the counter reads '1 of 10', and next to it are three option buttons, up and down arrows, and a close button. The 'Privacy' heading on the page is highlighted in orange." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Searching "privacy": the first of 10 matches is highlighted in orange, and marks on the scroll bar show where the others are.</figcaption>
</figure>

| Control | Key | What it does |
| --- | --- | --- |
| **↓** "Next match" | <kbd>Enter</kbd> | Goes to the next match. |
| **↑** "Previous match" | <kbd>Shift+Enter</kbd> | Goes to the previous match. |
| **Aa** "Match case" | <kbd>Alt+C</kbd> on Windows and Linux | Only matches the same upper and lower case. |
| **×** "Close" | <kbd>Esc</kbd> | Closes the bar and clears the highlights. |

Pressing <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> while the bar is open closes it. Closing it also turns **Match case** off again.

Each tab keeps its own search: switch to another tab and the bar closes; come back and it reopens with the same text.

### Zoom

| To | macOS | Windows, Linux |
| --- | --- | --- |
| Zoom in | <kbd>⌘+</kbd> or <kbd>⌘=</kbd> | <kbd>Ctrl++</kbd> or <kbd>Ctrl+=</kbd> |
| Zoom out | <kbd>⌘−</kbd> | <kbd>Ctrl+−</kbd> |
| Back to 100% | <kbd>⌘0</kbd> | <kbd>Ctrl+0</kbd> |

The keys work whether the page or the address bar has the focus. On web pages you can also pinch on a trackpad or hold <kbd>Ctrl</kbd> and turn the scroll wheel; a page that handles that gesture itself, such as a map, keeps it.

Zoom moves in fixed steps from 25% to 500%: 25, 33, 50, 67, 75, 80, 90, **100**, 110, 125, 150, 175, 200, 250, 300, 400, 500.

<figure class="guide-shot">
  <img src="/guide/options-menu.webp" alt="The ⋮ menu: New Tab Ctrl+T, New Window Ctrl+N, New Private Window Ctrl+Shift+N, Open PDF File, Print Ctrl+P, Find in Page Ctrl+F, a Zoom row reading 125% between minus and plus buttons with a reset button, Downloads Ctrl+Shift+D, History, Bookmarks Ctrl+Shift+B, Help, Developer Tools Ctrl+Shift+I and Settings Ctrl+,." width="424" height="540" loading="lazy" decoding="async">
  <figcaption>The ⋮ menu on a page zoomed to 125%. The Zoom row is the only place Nav0 shows the zoom level.</figcaption>
</figure>

The **Zoom** row in the **⋮** menu has **−** ("Zoom out"), the current level, **+** ("Zoom in") and **↺** ("Reset zoom"). The menu stays open while you click them, so you can watch the page change. Nav0 doesn't show the zoom level anywhere else, and has no setting for a default zoom or a list of per-site levels.

### Print

Press <kbd>⌘P</kbd> / <kbd>Ctrl+P</kbd>, choose **⋮ › Print**, or right-click the page › **Print…**. Nav0 opens your system's print dialog for the page. If that dialog can save to a PDF file, that is the way to make a PDF of a page. The tab menu's **Print…** prints that tab.

### PDFs

A PDF opens in the tab, in Chromium's PDF viewer, with its own toolbar for pages, zoom, rotating, annotating, downloading and printing.

<figure class="guide-shot">
  <img src="/guide/pdf-viewer.webp" alt="RFC 8890 open as a PDF in Nav0. The viewer's toolbar shows the document's title, page 1 of 10, 88% zoom, and buttons for rotating, annotating, downloading and printing, with page thumbnails along the left. In the address bar, a download icon sits next to the bookmark icon." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>A PDF in the built-in viewer. The icon next to the bookmark star is Nav0's Download PDF button.</figcaption>
</figure>

- **Shown or downloaded:** Nav0 shows PDFs in the tab. A PDF the site explicitly sends as a download (`Content-Disposition: attachment`) is downloaded instead.
- **Download PDF button:** an icon in the address bar ("Download PDF") appears when the address ends in `.pdf` or contains `.pdf?`, `.pdf#` or `content-type=application/pdf`. It saves the PDF to your download folder without asking where. A PDF whose address doesn't look like that gets no button; use the viewer's own download button. See [Downloads](/guide/downloads).
- **Open a PDF from your computer:** <kbd>⇧⌘O</kbd> / <kbd>Ctrl+Shift+O</kbd> (**File › Open PDF File**) or **⋮ › Open PDF File**. Pick a file ("PDF Files") to open it in a new tab.

### See where a link goes

Point at a link, or move to it with <kbd>Tab</kbd>, and its full address appears in a small bar at the bottom left of the page. Addresses longer than 120 characters are cut short with "…", and the bar is never wider than 60% of the page. It doesn't block clicks, and it isn't shown for `javascript:` links.

<figure class="guide-shot">
  <img src="/guide/hover-status.webp" alt="A page listing three links: RFC 8890, Local-first software and Web browser (Wikipedia). In the bottom-left corner, a small bar reads https://www.rfc-editor.org/rfc/rfc8890.html." width="700" height="428" loading="lazy" decoding="async">
  <figcaption>The bar in the bottom-left corner shows the first link's address.</figcaption>
</figure>

The bar works for links in the page itself, not for links inside frames embedded in the page.

### The right-click menu

What appears depends on what you right-click. The groups are shown in this order:

| You right-click | Items |
| --- | --- |
| A text field | **Cut** and **Delete** (with text selected), **Paste**, **Select All**. There is no Undo here; use <kbd>⌘Z</kbd> / <kbd>Ctrl+Z</kbd>. |
| A link | **Open link in new tab** (opens behind, next to the page), **Copy link address**. |
| A link to an app (`mailto:`, `tel:`, `slack:`, `zoommtg:` and 15 other kinds) | **Open in default app**, **Copy link address**. Clicking such a link opens it in the app your system has for it. |
| An image | **Save Image As…**, **Copy Image**. |
| Selected text | **Copy**, and **Search *engine* for "*text*"**, with the text cut to 30 characters. It opens a new tab in front of the page. |
| Anywhere | **Back**, **Forward**, **Reload**, **Hard Reload**, **Print…**. |

### Reload and Hard Reload

- **Reload** (<kbd>⌘R</kbd> / <kbd>Ctrl+R</kbd>, the toolbar's refresh button, or the right-click menu) loads the page again.
- **Hard Reload** (<kbd>⇧⌘R</kbd> / <kbd>Ctrl+Shift+R</kbd>, **File › Hard Reload**, <kbd>Shift</kbd>-clicking the refresh button, the right-click menu, or **Hard Reload Tab** in the tab menu) clears the site's stored data and the browser cache, then reloads.

### Full screen

Press <kbd>⌃⌘F</kbd> on macOS or <kbd>F11</kbd> on Windows and Linux (**View › Toggle Full Screen**). The window fills the screen and Nav0 keeps its tab strip and toolbar. On macOS, the tab strip draws its own window buttons in full screen: close, a greyed-out minimize, and one that leaves full screen. Press the same key to leave.

### Developer tools

Press <kbd>⌥⌘I</kbd> on macOS or <kbd>Ctrl+Shift+I</kbd> on Windows and Linux, or choose **⋮ › Developer Tools**, to open Chromium's developer tools for the page.

They are on by default. **Settings › Developer › Enable developer tools** turns them off: any open developer tools close, the **⋮** item disappears, and the shortcut no longer opens them.

## Details

| | |
| --- | --- |
| Find delay | 80 ms after you stop typing. |
| Zoom steps | 17, from 25% to 500%. |
| Zoom setting | None: no default zoom, no per-site list. |
| PDF viewer | Chromium's built-in viewer. |
| Download PDF button | Shown for addresses ending in `.pdf` or containing `.pdf?`, `.pdf#` or `content-type=application/pdf`. |
| Link address bar | Up to 120 characters; at most 60% of the page wide; main page only. |
| Selected-text search | Text shown in the menu cut to 30 characters. |
| Developer tools | On by default. |

## In a private window

Everything on this page works the same in a private window. Hard Reload there clears only the private session's data and cache. See [Private Browsing](/guide/private-browsing).

## What it doesn't do

- **No Inspect, View Page Source or Save Page As** in the right-click menu.
- **No find across tabs.** The find bar searches the current tab only; [Command K](/guide/command-k) searches tab titles and addresses.
- **No zoom indicator** in the address bar, and no zoom settings.
- **No screenshot tool**, no translation and no "read aloud". For a cleaner page to read, see [Reader Mode](/guide/reader-mode).
- **No AI summary of the page.** See [Un-features](/guide/un-features).

## Privacy notes

- Find, zoom, printing and the PDF viewer all run inside Nav0. Nothing you search for on a page leaves your device.
- Selected-text search sends nothing until you choose it. The search engine it names is the one set in **Settings › Search**; see [Address Bar & Search](/guide/address-bar).
- The link address bar is drawn inside the page: Nav0 runs a small script in each page when it loads, which marks the page's `window` and adds an element the first time you point at a link. A page's own scripts can see both, and so could tell that the page is open in Nav0.

## Verify it yourself

- The find bar and its 80 ms delay: [`find-in-page.ts` L7 and L43–L70](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/find-in-page.ts#L43-L70); its keys: [L111–L125](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/find-in-page.ts#L111-L125)
- Find toggles open and closed: [`app-window.ts` L1308–L1341](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L1308-L1341); and is kept per tab: [L617–L659](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L617-L659)
- The zoom steps and keys: [`zoom-manager.ts` L13–L15 and L62–L79](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/zoom-manager.ts#L13-L15); pinch and Ctrl+scroll: [`web-content-preload.ts` L86–L135](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/preload/web-content-preload.ts#L86-L135)
- How PDFs are shown or downloaded: [`tab.ts` L433–L492](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L433-L492); when the Download PDF button shows: [`browser-manager.ts` L676–L691](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/browser-manager.ts#L676-L691)
- Open PDF File: [`app-menu-manager.ts` L97–L110](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-menu-manager.ts#L97-L110)
- The link address bar: [`hover-status-bar-script.ts`](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/hover-status-bar-script.ts)
- The right-click menu and what Hard Reload clears: [`tab.ts` L2246–L2438](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L2246-L2438)
- The developer tools switch: [`settings-enforcer.ts` L44–L55](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L44-L55)

## FAQ

### What is the difference between Reload and Hard Reload?

Reload loads the page again. Hard Reload clears the site's stored data and the browser cache, then reloads.

### How far can I zoom?

From 25% to 500%, in 17 fixed steps: 25, 33, 50, 67, 75, 80, 90, 100, 110, 125, 150, 175, 200, 250, 300, 400 and 500%. Each press of the zoom keys, and each step of a pinch or <kbd>Ctrl</kbd>+scroll, moves one step.

### Why is there no Inspect item when I right-click?

Nav0's right-click menu doesn't include Inspect or View Page Source. Open the developer tools with <kbd>⌥⌘I</kbd> on macOS or <kbd>Ctrl+Shift+I</kbd> on Windows and Linux, or from **⋮ › Developer Tools**, as long as **Enable developer tools** is on in **Settings › Developer**.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
