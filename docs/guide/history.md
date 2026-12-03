---
title: 'History — Visits, Time on Page and Activity in Nav0'
description: 'Nav0 records one history row per visit, with how long the page was open and how long it was active. It all stays in a local database on your device.'
eyebrow: Your Data
tagline: 'Every visit, how long you spent on it, and a year of activity at a glance. Kept on your device only.'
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
            "name": "What does \"active time\" mean on the History page?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "It counts while a page is the selected tab in its window. Nav0 does not watch whether the window is focused, minimized or whether you are at the keyboard, so a page left open in the selected tab keeps counting. Total time is how long the page was open at all."
            }
          },
          {
            "@type": "Question",
            "name": "Does Nav0 send my history anywhere?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. History is written to a SQLite database in Nav0's folder on your device. The categories, totals and the activity map are worked out on your device from that database. There is no sync and no account."
            }
          },
          {
            "@type": "Question",
            "name": "Does Clear All History only clear the range I selected?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Clear All History deletes every visit in the window's history, whichever of All, Week or Today is selected, and it does not ask first. To clear only a time range, use Settings › Privacy & Security › Clear Data…"
            }
          },
          {
            "@type": "Question",
            "name": "Is history recorded in private windows?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Only in memory. A private window records visits in the private session's in-memory database, so its History page works while the private session lasts. Nothing is written to disk, and the private history is gone when the private session ends, for example when you close the last private tab or quit Nav0."
            }
          },
          {
            "@type": "Question",
            "name": "Can I turn history off?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Not in v0.5.1. There is no setting to stop recording history in normal windows. The closest options are Clear browsing history on close and Auto-delete old browsing data in Settings › Privacy & Security, or browsing in a private window."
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
        "name": "How to search and delete your history in Nav0",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Open History with ⇧⌘H / Ctrl+Shift+H."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Type in Search history… to filter. The list updates 300 ms after you stop typing."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Pick All, Week or Today to narrow the list and the two summary panels."
          },
          {
            "@type": "HowToStep",
            "position": 4,
            "text": "Click a page's title to open it in a new tab."
          },
          {
            "@type": "HowToStep",
            "position": 5,
            "text": "Click × at the end of a row to delete that one visit."
          }
        ]
      }
---

# History

Nav0 keeps one history row for every visit, with how long the page was open and how long it was active, in a database on your device, and shows it on a History page with a year-long activity map and per-site totals.

::: tip At a glance
- **Open it:** <kbd>⇧⌘H</kbd> (macOS) or <kbd>Ctrl+Shift+H</kbd> (Windows, Linux), **⋮ › History › Show All History**, or **Go To › History** in the macOS menu bar. It opens in a new tab.
- **One row per visit.** Opening the same page twice gives two rows.
- **Time on page:** total time open, and active time as the selected tab.
- **Private windows:** history is kept in memory for that session only.
- **Leaves your device:** nothing. No sync, no account.
:::

<figure class="guide-shot">
  <img src="/guide/history.webp" alt="The History page. A search box, an All / Week / Today switch and a Clear All History button sit above an activity map titled '1,611 pages visited in the last year'. Below it, 'Top Sites by Active Time' lists duckduckgo.com 13h, github.com 9h 7m, en.wikipedia.org 6h 44m, google.com 6h 21m and reddit.com 5h 53m, and 'Time Spent by Category' lists Dev 21h 51m, Search 19h 22m, News 12h 46m, Productivity 10h and Social 9h 13m." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The top of the History page: the activity map for the last year, then the sites and categories you spent the most active time on.</figcaption>
</figure>

## How to use it

1. Open History with <kbd>⇧⌘H</kbd> / <kbd>Ctrl+Shift+H</kbd>.
2. Type in **Search history…** to filter. The list updates 300 ms after you stop typing.
3. Pick **All**, **Week** or **Today** to narrow the list and the two summary panels.
4. Click a page's title to open it in a new tab.
5. Click **×** at the end of a row to delete that one visit.

<figure class="guide-shot">
  <img src="/guide/options-history.webp" alt="The ⋮ options menu open with History highlighted. Its submenu shows 'Show All History Ctrl+Shift+H', a 'Recently Closed' section reading 'No recently closed tabs', and a 'Recently Closed Windows' section listing three windows with their tab counts." width="604" height="545" loading="lazy" decoding="async">
  <figcaption>⋮ › History: Show All History opens this page. The same submenu lists recently closed tabs and windows.</figcaption>
</figure>

### What each part of the page shows

| Part | What it shows |
| --- | --- |
| **Activity map** | One square per day for the last year. The shade is the day's number of visits compared with your busiest day, in five steps from "Less" to "More". Hover a square for the date, its visits and its active time. The title gives the year's total ("1,611 pages visited in the last year"). |
| **Top Sites** | The 10 sites with the most active time in the selected range ("Top Sites by Active Time"). If nothing in the range has any active time yet, it ranks by visits instead ("Top Sites by Visits"). |
| **By category** | The same totals grouped into categories ("Time Spent by Category", or "Visits by Category"), top 10. |
| **The list** | Visits grouped by day, newest first ("Today · Thursday, December 3"). Each row: time, site icon, page title, site, category, active time and total time, and **×**. |

## Details

| | |
| --- | --- |
| What a row stores | The address (without any `#fragment`), the page title, the time of the visit, the site's host, total seconds and active seconds, and the time the visit's times were last saved. |
| When a visit is recorded | Half a second after a navigation, if no other navigation follows in that time. A burst of redirects gives one row, not several, and a page you leave within half a second gets none. An address change inside the page also counts as a visit: clicking a link to a section (`#…`), or a web app changing its address as you move around in it, adds a row. The `#fragment` is dropped from what's stored. |
| Built-in pages | Never recorded (New Tab, Settings, History itself and the rest). |
| Total time | From the visit until you navigate away or close the tab or its window. |
| Active time | Counts while the page is the **selected tab in its window**. Switching to another tab pauses it; coming back resumes it. |
| Saving the times | Written to the database every 60 seconds and when the visit ends, so a crash loses at most a minute. |
| Search | Plain "contains" match on the title or the address. |
| Week / Today | Week is the last 7 × 24 hours. Today starts at your local midnight. |
| Loading | 100 visits at a time; more load as you scroll. |
| Categories | A list built into Nav0 of 1,684 sites in 18 categories (Dev, Reference, Jobs, Travel, Productivity, Tools, Shopping, News, Finance, Health, Gaming, Design, Media, Entertainment, Education, Lifestyle, Social, Search). A subdomain without its own entry takes its parent's category (`gist.github.com` counts as `github.com`, Dev), while `mail.google.com` has its own (Productivity). Anything not on the list is **Other**. The lookup happens on your device. |
| Site icons | Shown from Nav0's local favicon cache, or a letter tile. The page cannot load images from the web. |

### Active time is a rough measure

Active time follows the selected tab, not whether you were reading. Nav0 v0.5.1 does not check whether the window is focused, minimized or hidden behind another app, and it has no idle detection. Leave a page as the selected tab overnight and that's a night of active time.

## Deleting history

| Where | What it deletes |
| --- | --- |
| **×** on a row | That one visit. |
| **Clear All History** | Every visit in this window's history (normal or private), whichever of All, Week or Today is selected. It does not ask for confirmation. There is no undo. |
| **Settings › Privacy & Security › Clear Data…** | Visits in a time range you pick: last hour, 24 hours, 7 days, 30 days or all time. Normal history only. See [Clearing Your Data](/guide/clearing-data). |
| **Clear browsing history on close** | All normal history when Nav0 quits, and again at the next start. |
| **Auto-delete old browsing data** (off by default) | Visits older than the period you choose (30 days by default). |

Deleting visits also removes cached site icons that no remaining visit or bookmark uses. The activity map is drawn when the page opens, so it shows deletions the next time you open History.

## In a private window

A private window records history the same way, into the private session's **in-memory** database. Its History page shows only that session's visits. Your normal history isn't shown there, and nothing from the private window is written to disk. The private history is dropped when the private session ends, for example when you close the last private tab or quit Nav0. See [Private Browsing](/guide/private-browsing#when-the-private-session-is-wiped).

## What it doesn't do

- **No way to turn history off** in normal windows. Use a private window, clear-on-close or auto-delete instead.
- **No sync** between devices, and no export.
- **No "visited N times" merging.** Each visit is its own row.
- **No per-site delete.** You can delete one visit or all of them, not "everything from this site".
- **No full-text search** of page contents. Search looks at titles and addresses only.
- **The range switch doesn't change the activity map.** The map always covers the last year.

## Privacy notes

- History is stored in `database.db`, a SQLite file in Nav0's user-data folder on your device. Nothing about your history is sent anywhere: there is no sync, account or telemetry.
- The time tracking is for you. The numbers never leave the database, and Nav0 has no code that reports them.
- The History page's Content Security Policy only allows images from Nav0 itself and `data:` URLs, so showing the list can't contact any of the sites in it.

## Verify it yourself

- How a visit is recorded (no built-in pages, fragment stripped, one row per visit): [`tab.ts` L1475–L1517](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L1475-L1517), with the 500 ms delay at [L168](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L168)
- Active and total time, saved every 60 s: [`tab.ts` L1828–L1891](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L1828-L1891) and [L252](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L252); paused and resumed only on tab switches: [`app-window.ts` L631–L648](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L631-L648)
- Search, the summary totals and the activity-map query: [`browsing-history-manager.ts` L66–L87 and L194–L256](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/browsing-history-manager.ts#L66-L87)
- Clear All History: [`history/index.ts` L96–L101](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/history/index.ts#L96-L101) and [`browsing-history-manager.ts` L140–L147](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/browsing-history-manager.ts#L140-L147)
- The Week / Today ranges and the row layout: [`history/index.ts` L176–L186 and L268–L317](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/history/index.ts#L176-L186)
- The activity map: [`history/index.ts` L320–L390](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/history/index.ts#L320-L390)
- The category lookup: [`data-constants.ts` L1732–L1741](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/constants/data-constants.ts#L1732-L1741)

## FAQ

### What does "active time" mean on the History page?

It counts while a page is the selected tab in its window. Nav0 does not watch whether the window is focused, minimized or whether you are at the keyboard, so a page left open in the selected tab keeps counting. Total time is how long the page was open at all.

### Does Nav0 send my history anywhere?

No. History is written to a SQLite database in Nav0's folder on your device. The categories, totals and the activity map are worked out on your device from that database. There is no sync and no account.

### Does Clear All History only clear the range I selected?

No. Clear All History deletes every visit in the window's history, whichever of All, Week or Today is selected, and it does not ask first. To clear only a time range, use **Settings › Privacy & Security › Clear Data…**

### Is history recorded in private windows?

Only in memory. A private window records visits in the private session's in-memory database, so its History page works while the private session lasts. Nothing is written to disk, and the private history is gone when the private session ends, for example when you close the last private tab or quit Nav0.

### Can I turn history off?

Not in v0.5.1. There is no setting to stop recording history in normal windows. The closest options are **Clear browsing history on close** and **Auto-delete old browsing data** in **Settings › Privacy & Security**, or browsing in a private window.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
