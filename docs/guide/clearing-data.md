---
title: 'Clearing Your Data — Auto-delete and Clear on Close in Nav0'
description: "What Nav0's Clear Browsing Data dialog, Auto-delete and clear-on-close settings remove in v0.5.1, and what none of them touch."
eyebrow: Your Data
tagline: 'Three ways to delete what Nav0 keeps on your device, and exactly what each one removes.'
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
            "name": "When does clear on close run on macOS?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "When Nav0 quits, for example with ⌘Q. On macOS, closing the last window leaves the app running, so nothing is cleared until you quit. Nav0 also repeats the clean-up when it next starts."
            }
          },
          {
            "@type": "Question",
            "name": "Do I need to clear data after using a private window?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Private windows keep history, bookmarks, download records and cookies in memory, never on disk, and Clear Data does not touch them. Files you download in a private window are the exception: they are saved to your downloads folder and stay there. The private session ends when you close the last private tab, close the last private window with File › Close Window in the macOS menu bar, or quit Nav0."
            }
          }
        ]
      }
---

# Clearing Your Data

Nav0 has three ways to delete what it keeps on your device: the **Clear Browsing Data** dialog, **Auto-delete** and **clear on close**.

::: tip At a glance
- **Where:** **Settings › Privacy & Security › Browsing Data** (and **Cookie Controls** for cookies).
- **Clear Data…** deletes history and download records from the time range you pick, and all cookies, `localStorage` and cache if you tick them.
- **Auto-delete** is off by default. When on, it removes history and download records older than the periods you set.
- **Clear on close** removes history, cookies or cache when Nav0 quits, and again at the next start.
- **Never touched by any of them:** bookmarks, settings, and the files you downloaded.
:::

<figure class="guide-shot">
  <img src="/guide/settings-browsing-data.webp" alt="Settings › Privacy & Security scrolled to the Browsing Data group, 'Automatic cleanup and manual purging.' It has 'Clear browsing data — Remove history, cookies, cache, and other data.' with a 'Clear Data…' button, an 'Auto-delete old browsing data' switch (off), and under 'Clear on Close' two switches, 'Clear browsing history on close' and 'Clear cache on close', both off." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The Browsing Data group in Settings, with every option at its default: off.</figcaption>
</figure>

## Clear Browsing Data

1. Open **Settings** (<kbd>⌘,</kbd> / <kbd>Ctrl+,</kbd>) and choose **Privacy & Security**.
2. Under **Browsing Data**, click **Clear Data…**
3. Pick a **Time range**: Last hour, Last 24 hours, Last 7 days, Last 30 days or All time (the default).
4. Tick what to clear and click **Clear Data**. A "Browsing data cleared" message confirms it.

<figure class="guide-shot">
  <img src="/guide/clear-data-dialog.webp" alt="The Clear Browsing Data dialog over the Settings page. Time range: All time. Ticked: Browsing history, Download history, Cookies & site data, Cached images & files. Unticked: Autofill form data, Saved passwords, Site permissions. Buttons: Cancel and a red Clear Data." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The dialog as it opens, set to All time, with history, download history, cookies and cache ticked.</figcaption>
</figure>

### What each checkbox removes

| Checkbox | What it removes |
| --- | --- |
| **Browsing history** | Every visit in the time range, plus cached site icons nothing else uses. |
| **Download history** | Nav0's records of downloads in the time range. The files on your disk stay. |
| **Cookies & site data** | All cookies and all `localStorage`. |
| **Cached images & files** | The whole HTTP cache and the compiled-script cache. |

The dialog always works on your **normal** profile. Private windows keep their data in memory, so there is nothing of theirs on disk to clear (see [In private windows](#in-private-windows)).

## Auto-delete

Turn on **Auto-delete old browsing data** and pick how long to keep each kind of data. The choices are 1 day, 7 days, 30 days, 90 days, 6 months, 1 year or Never.

| Setting | Default | What it does |
| --- | --- | --- |
| Browsing history | 30 days | Deletes visits older than the period. |
| Download history | 90 days | Deletes download records older than the period. The files stay. |
| Cookies & site data | 30 days | Deletes cookies whose expiry date passed more than that long ago. |
| Cached images & files | 30 days | Set to **1 day**, empties the whole cache each time Auto-delete runs. |

**When it runs:** when Nav0 starts, and then every 6 hours while it's running.

## Clear on close

| Switch | Where | What it removes |
| --- | --- | --- |
| **Clear browsing history on close** | Browsing Data › Clear on Close | All browsing history (not download records). |
| **Clear cache on close** | Browsing Data › Clear on Close | The whole HTTP cache and compiled-script cache. |
| **Clear cookies on browser close** | Cookie Controls | All cookies and `localStorage`. |

<figure class="guide-shot">
  <img src="/guide/settings-privacy.webp" alt="The top of Settings › Privacy & Security. Third-Party Cookies offers 'Block all third-party cookies' (selected, Recommended), 'Block third-party cookies with exceptions' and 'Allow all cookies'. Cookie Controls has 'Block all cookies' (off), 'Clear cookies on browser close' (off), and 'Clear all cookies now — 409 cookies stored.' with a Clear Cookies button." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Cookie Controls holds the cookie switch for clear on close, and a Clear Cookies button with the number of cookies stored.</figcaption>
</figure>

These run when Nav0 **quits**, and Nav0 runs the same clean-up again the next time it starts, which also catches anything a crash left behind.

On **Windows and Linux**, closing the last window quits Nav0. On **macOS**, closing the last window leaves the app running; the clean-up happens when you quit Nav0 (<kbd>⌘Q</kbd>).

## Other places that delete data

| Where | What it deletes | Asks first? |
| --- | --- | --- |
| History page: **×** / **Clear All History** | One visit / every visit in this window's history. See [History](/guide/history). | No |
| Downloads page: **×** / **Clear All Downloads** | Download records, not files. Clear All also cancels running downloads. See [Downloads](/guide/downloads). | No |
| Bookmarks page: **Remove** / **Clear All Bookmarks** | One bookmark / both lists. See [Bookmarks](/guide/bookmarks). | No |
| Settings: **Clear Cookies** | All cookies and `localStorage`. | Yes: "Clear all cookies and site data now?" |
| **Hard Reload** (<kbd>⇧⌘R</kbd> / <kbd>Ctrl+Shift+R</kbd>) | The current site's stored data, cookies included, and the browser cache, then reloads the page. See [Cookies](/guide/cookies). | No |

## What none of these remove

- **Bookmarks.** Only the Bookmarks page deletes them.
- **Your settings.**
- **Downloaded files.** Clearing download history removes Nav0's records; the files stay in your downloads folder.

## In private windows

Private windows keep history, bookmarks, download records and site data in memory, never on disk, and the Clear Data dialog never touches them. They're wiped when the private session ends: when you close the last private tab, close the last private window with **File › Close Window** in the macOS menu bar, or quit Nav0. Files you download in a private window are the exception: they're saved to your downloads folder and stay there. See [Private Browsing](/guide/private-browsing).

## Privacy notes

- All of this data lives only on your device: history, bookmarks and download records in `database.db`, cookies and cache in Nav0's normal browsing profile. Nav0 has no server copy to delete, because it never sends any.
- Clearing is done locally. Nothing is reported anywhere when you clear data.

## Verify it yourself

- The Clear Data dialog, and what each option does: [`settings-enforcer.ts` L588–L653](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L588-L653); what "cookies" and "cache" clear: [L665–L682](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L665-L682)
- Auto-delete, its 6-hour timer and its rules: [`settings-enforcer.ts` L502–L586](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L502-L586)
- Clear on close, on quit and again at start-up: [`settings-enforcer.ts` L515–L531 and L707–L719](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L707-L719) and [`index.ts` L159–L168](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/index.ts#L159-L168)
- The defaults: [`settings-types.ts` L398 and L419–L426](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/types/settings-types.ts#L419-L426)
- The dialog's labels: [`browser-settings/index.html` L974–L1020](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/browser-settings/index.html#L974-L1020)

## FAQ

### When does clear on close run on macOS?

When Nav0 quits, for example with <kbd>⌘Q</kbd>. On macOS, closing the last window leaves the app running, so nothing is cleared until you quit. Nav0 also repeats the clean-up when it next starts.

### Do I need to clear data after using a private window?

No. Private windows keep history, bookmarks, download records and cookies in memory, never on disk, and Clear Data does not touch them. Files you download in a private window are the exception: they are saved to your downloads folder and stay there. The private session ends when you close the last private tab, close the last private window with **File › Close Window** in the macOS menu bar, or quit Nav0.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
