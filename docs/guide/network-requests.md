---
title: 'Everything Nav0 Connects To — Every Network Request, Listed'
description: "Every request Nav0 v0.5.1's own code makes besides the pages you open: search, site icons, IP location, issue reports and downloads. No telemetry."
eyebrow: Transparency
tagline: "Every request Nav0's own code can make, what starts it, and what it sends."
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
            "name": "Does Nav0 check for updates?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 v0.5.1 contains no update check and never asks a server whether a new version exists. New releases are listed at nav0.org/releases and on GitHub."
            }
          },
          {
            "@type": "Question",
            "name": "Does Nav0 send telemetry or crash reports?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0's code contains no analytics, no telemetry and no crash reporter. Every request Nav0's own code can make is listed on this page."
            }
          },
          {
            "@type": "Question",
            "name": "Does Nav0 download ad-block filter lists?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 blocks with a list of domains and URL patterns built into the app, so blocking needs no downloads, and the list changes only when Nav0 is updated."
            }
          },
          {
            "@type": "Question",
            "name": "Which services see my IP address because of Nav0?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "The sites you visit and your search engine, as with any browser. Beyond those: ipapi.co, ipwho.is or freeipapi.com when a page's location request falls back to an IP lookup, and Cloudflare, which runs the issue-report service, when you submit a report."
            }
          }
        ]
      }
---

# Everything Nav0 Connects To

Besides the pages you open, Nav0 v0.5.1's own code makes requests for your searches, the icons of the sites you visit, an IP-location lookup when a page's location request can't get a position from the system, the issue reports you submit and the downloads you start, and none of them runs on a timer.

::: tip At a glance
- **On its own:** Nav0's code sends nothing. No update check, no telemetry, no crash report, no filter-list download.
- **Search:** your query reaches your search engine only when you run a search. Nothing is sent while you type.
- **Site icons:** fetched from the address the page gives for them, in the tab's session.
- **Location fallback:** an IP-geolocation service, when a page's location request can't get a position from the system.
- **Issue reports:** sent only when you press **Submit**.
:::

## How to use it

Use this page as a checklist, and check it against your own copy:

1. Read the table in [Details](#details). It is every request Nav0's own code can make.
2. To see what a page loads, open Developer Tools (<kbd>⌥⌘I</kbd> on macOS, <kbd>Ctrl+Shift+I</kbd> on Windows and Linux) and use the **Network** panel. It shows the page's requests. It does not show the requests Nav0 makes from outside the page: site icons, the location lookup and issue reports.
3. A network monitor at the operating-system level sees every request, Nav0's own included.
4. Search the source for addresses yourself: see [Verify it yourself](#verify-it-yourself).

## Details

| Request | Starts when | Goes to | Carries |
| --- | --- | --- | --- |
| **Web search** | You run a search: from the address bar, the New Tab page, Command K, or **Search … for "…"** in a page's right-click menu. | Your default search engine (**Google** on a fresh install), or a custom engine you added. | Your query, inside the search address. |
| **Site icon** | A page in a tab lists its icons. | The server in the icon's address, usually the site itself. | A GET request for the icon, with no referrer. Cookies go only with an icon on the page's own origin. Nav0 tries the listed icons best first and stops at the first that loads. At most 1 MB is accepted. |
| **IP-location lookup** | A page asks for your location and the system can't give a position (the request fails with "position unavailable" or times out). | `ipapi.co`, then `ipwho.is`, then `freeipapi.com`: the first that answers. | A GET request with nothing added by Nav0: no page address and no data from the page. The service sees your IP address and answers with a latitude and longitude, which go to the page. |
| **Issue report** | You press **Submit** in [Report an Issue](/guide/reporting-issues). | A Cloudflare Worker run by the Nav0 project, which opens a public issue on GitHub. | What you typed, up to 3 images, and the system info shown in the form. |
| **Downloads you start** | **Save Image As…** in a page's right-click menu, or **Download PDF** in the address bar on a PDF. | The file's own address. | A normal download. |
| **Links in Nav0's menus and pages** | You click them. | `nav0.org` or `github.com`, in a new tab. | A normal page load. |

### Requests that use the page's session

| Request | Session | What follows from that |
| --- | --- | --- |
| Web search, site icons, downloads | The tab's own session | The same proxy, cookies and ad blocking as the page. In a [private window](/guide/private-browsing), that session is held in memory. |
| Issue report | The window's session | As above. |

### What Nav0 never requests

- **Updates.** There is no update check. Nav0 never tells you a new version exists; see [Release Notes](/releases/).
- **Telemetry, analytics, crash reports.** None of them exists in the code.
- **Filter lists.** Nav0 downloads no filter lists. The [ad blocker](/guide/ad-blocker) uses rules built into the app.
- **Search suggestions.** Nothing you type is sent while you type.
- **Remote icons in Nav0's own interface.** The tab strip and Nav0's built-in pages show the local copies kept in Nav0's icon cache, never an icon loaded from the web.

### Listening ports

Nav0 opens no listening port. The one exception is a test server for the performance tests, which starts only when Nav0 is launched with the `REMOTE_DEBUGGING_PORT` environment variable set, and listens on `127.0.0.1` only.

::: info Scope of this page
This list covers Nav0's own code. Electron and Chromium, which Nav0 is built on, may make other requests of their own. We haven't measured those for v0.5.1, so this page makes no claim about them.
:::

## What it doesn't do

- **No background traffic of its own.** Nothing on this page runs on a timer. Each request follows from a page you open or something you do: a search, a download or a report.
- **No account, no sync server.** Nav0 has no account to sign in to and keeps your data on your device. See [Un-features](/guide/un-features).
- **No reputation lookups.** Nav0 doesn't send the addresses you visit to any checking service.

## Privacy notes

- The search engine sees your query and your IP address, as with any browser. Pick the engine in **Settings › Search**; see [Settings](/guide/settings).
- The IP-geolocation services see your IP address, the time of the request and its standard headers, such as the user agent. Nav0 adds nothing from the page.
- An issue report is published as a public GitHub issue. Anything you type in it, including the optional **Reported by** field, becomes public.
- Proxy settings apply to normal windows; see [User Agent & Proxy](/guide/network).

## Verify it yourself

Search the v0.5.1 source for every hard-coded address, leaving out the three files that hold only lists (search engines, site categories, ad-block rules):

```bash
git clone --depth 1 --branch v0.5.1 https://github.com/nav0-org/nav0-browser.git
cd nav0-browser
grep -rnoE "https?://[a-zA-Z0-9.-]+" src --include=*.ts | grep -v -e settings-types.ts -e data-constants.ts -e ad-block-lists.ts
```

- How a site icon is fetched, in the tab's session: [`tab.ts` L760–L800](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L760-L800) and [`favicon-fetch.ts` L106–L130](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/favicon-fetch.ts#L106-L130)
- The IP-location services, in the order Nav0 tries them: [`permission-manager.ts` L1068–L1090](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L1068-L1090)
- The proxy and the ad blocker, set on the tab sessions: [`settings-enforcer.ts` L290–L295](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L290-L295) and [L381–L383](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L381-L383)
- The issue report request: [`issue-report.ts` L346–L358](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/issue-report/issue-report.ts#L346-L358)
- The search address: [`search-engine.ts` L15–L37](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/web/search-engine.ts#L15-L37); the right-click search: [`tab.ts` L2384–L2389](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L2384-L2389)
- Downloads you start: [`tab.ts` L2163–L2168](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L2163-L2168) and [L2356–L2362](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L2356-L2362)
- Address-bar suggestions come from your open tabs, bookmarks and history only: [`url-autocomplete.ts` L177–L195](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/url-autocomplete.ts#L177-L195)
- Only local icon copies in the interface: [`tab.ts` L803–L810](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L803-L810)
- The test server and its condition: [`index.ts` L116–L122](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/index.ts#L116-L122)

## FAQ

### Does Nav0 check for updates?

No. Nav0 v0.5.1 contains no update check and never asks a server whether a new version exists. New releases are listed at [nav0.org/releases](/releases/) and on [GitHub](https://github.com/nav0-org/nav0-browser/releases).

### Does Nav0 send telemetry or crash reports?

No. Nav0's code contains no analytics, no telemetry and no crash reporter. Every request Nav0's own code can make is listed on this page.

### Does Nav0 download ad-block filter lists?

No. Nav0 blocks with a list of domains and URL patterns built into the app, so blocking needs no downloads, and the list changes only when Nav0 is updated.

### Which services see my IP address because of Nav0?

The sites you visit and your search engine, as with any browser. Beyond those: `ipapi.co`, `ipwho.is` or `freeipapi.com` when a page's location request falls back to an IP lookup, and Cloudflare, which runs the issue-report service, when you submit a report.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
