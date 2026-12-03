---
title: 'Tour of Nav0 — What the Browser Does, Page by Page'
description: 'A map of everything Nav0 v0.5.1 does: what sets it apart and the standard browser features it has, each linked to a detailed page.'
eyebrow: Start Here
tagline: 'Everything Nav0 does and what sets it apart, with a page for each.'
verifiedIn: 'v0.5.1'
head:
  - - meta
    - property: og:type
      content: article
  - - meta
    - property: article:section
      content: Documentation
---

# Tour of Nav0

Nav0 is a Chromium-based browser that keeps everything it knows about you on your device, and this page is the map of what it does.

Every feature has its own page. Each one says how the feature works, gives the exact limits, says what it doesn't do, and links to the source code behind the page's statements. Each page shows the Nav0 release it was checked against at the top.

Screenshots in this guide were taken on Linux. On macOS the window controls sit on the left and shortcuts use ⌘ instead of Ctrl.

<figure class="guide-shot">
  <img src="/homepage-screenshot.webp" alt="The Nav0 New Tab page: the greeting 'Quiet mornings are the best', a search field, a row of bookmarks and a row of frequently visited sites, with other tabs open in the strip." width="1280" height="796" loading="lazy" decoding="async">
  <figcaption>The New Tab page of Nav0 v0.5.1 on Linux: a greeting, the search field, bookmarks and frequently visited sites.</figcaption>
</figure>

## What Nav0 does that most browsers don't

| Feature | In one line |
| --- | --- |
| [Command K](/guide/command-k) | One box that searches the window's open tabs, your bookmarks, history and downloads, with a web search at the top. |
| [Tab Switcher](/guide/tab-switcher) | <kbd>⌘O</kbd> / <kbd>Ctrl+O</kbd> shows the tabs of all your normal windows (or, from a private window, all private windows) in one grid that you can search and rearrange. |
| [Tab Jump](/guide/tab-jump) | Hold <kbd>Alt</kbd> (<kbd>⌥</kbd> on macOS) and type a tab's number: <kbd>Alt</kbd> + <kbd>1</kbd> <kbd>2</kbd> goes to tab 12. |
| [Moving Tabs Between Windows](/guide/moving-tabs) | Move a tab to another window and the page keeps running: nothing reloads. |
| [History](/guide/history) | Shows where your time went, with active time per site, measured and stored only on your device. |
| [Bookmarks & Reading Queue](/guide/bookmarks) | Two lists instead of folders: pages to keep, and pages to read later. |
| [Downloads](/guide/downloads) | Storage used by file type, and downloads you can pause and resume. |
| [Command Line](/guide/command-line) | `nav0 -p` opens a private window; `nav0 -u` opens addresses as tabs in a new window, even when Nav0 is already running. |
| [Everything Nav0 Connects To](/guide/network-requests) | Every network request Nav0 itself makes, by name. This is how you check "zero data" instead of taking our word for it. |
| [Verify Your Copy](/guide/verify) | Check that the Nav0 you installed is the build GitHub Actions published for a release. |
| [Settings Reference](/guide/settings) | Nav0's settings, their defaults, and what each one does. |

## Everything else, by area

**Find anything.** [Address Bar & Search](/guide/address-bar) gives the exact rule for when Nav0 opens a site and when it searches. Also: the [New Tab Page](/guide/new-tab) and [Keyboard Shortcuts](/guide/keyboard-shortcuts).

**Tabs and windows.** [Tabs](/guide/tab-management) covers pinning, muting, hibernation and recently closed tabs. [Sessions & Restore](/guide/sessions) covers what Nav0 opens at startup and how to reopen closed tabs and windows.

**Your data.** [History](/guide/history), [Bookmarks](/guide/bookmarks) and [Downloads](/guide/downloads) are stored in a database on your device. [Clearing Data](/guide/clearing-data) says what the clear and auto-delete options remove.

**Privacy and security.** Start with the [overview](/guide/privacy-protection). Then: [Private Windows](/guide/private-browsing), [Ad & Tracker Blocking](/guide/ad-blocker), [Cookies](/guide/cookies), [Site Permissions & Pop-ups](/guide/permissions), [Connection Security](/guide/connection-security), and [User Agent & Proxy](/guide/network).

**Reading and page tools.** [Reader Mode](/guide/reader-mode) has its own page. [Page Tools](/guide/page-tools) covers find in page, zoom, the PDF viewer, printing, hard reload, full screen and the bar in the corner that shows where a link goes.

**Transparency.** [Reporting an Issue](/guide/reporting-issues) says exactly what the in-app report sends and where it ends up: a public GitHub issue.

## What Nav0 leaves out on purpose

No accounts, no sync, no AI features, no news feed, no crypto wallet, no telemetry. The full list, including what we'd still like to build, is on [What Nav0 Doesn't Do](/guide/un-features).

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
