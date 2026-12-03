---
title: 'Private Windows — How Private Browsing Works in Nav0'
description: 'Nav0 private windows keep history, cookies and cache in memory and wipe them when you close the last private tab or quit. What they keep, and where.'
eyebrow: Privacy & Security
tagline: 'A separate session held in memory, wiped when you close the last private tab or quit.'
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
            "name": "Does Nav0 save anything from a private window to disk?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "History, bookmarks, the downloads list, cookies, cache and site data from a private window are kept in memory only. Files you download are saved to your disk like any other download. Nav0 never records private tabs in Recently Closed or in the session it restores at launch."
            }
          },
          {
            "@type": "Question",
            "name": "When is my private browsing data deleted?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "When you close the last private tab, when you choose File › Close Window in the macOS menu bar on the last private window, and when you quit Nav0."
            }
          },
          {
            "@type": "Question",
            "name": "Do two private windows share data?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Yes. All private windows use one in-memory session and one in-memory database, so they share cookies, logins and history. Nothing is wiped while any of them is still open."
            }
          },
          {
            "@type": "Question",
            "name": "Do my cookie and proxy settings apply in private windows?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. The third-party cookie policy, Block all cookies and the proxy from Settings › Network apply to normal windows. The ad blocker and the user agent apply to private windows too."
            }
          },
          {
            "@type": "Question",
            "name": "Can I move a tab between a private and a normal window?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Private and normal windows use separate sessions, so Nav0 doesn't move tabs between them, and a tab in a private window can't be moved to another private window either. You can reorder tabs within a private window."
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
        "name": "How to open and end a private session in Nav0",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Press ⇧⌘N / Ctrl+Shift+N, or choose New Private Window from the ⋮ menu (also File › New Private Window in the macOS menu bar)."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Browse. Every tab you open in that window, by ⌘T / Ctrl+T or from a link, belongs to the private session too."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "To end the session, close the window's tabs (⌘W / Ctrl+W on the last one), choose File › Close Window in the macOS menu bar, or quit Nav0."
          }
        ]
      }
---

# Private Windows

A private window runs on its own browsing session and its own database, both held in memory, and Nav0 wipes them when you close the last private tab or quit.

::: tip At a glance
- **Open one:** <kbd>⇧⌘N</kbd> (macOS) / <kbd>Ctrl+Shift+N</kbd> (Windows, Linux), **New Private Window** in the <kbd>⋮</kbd> menu, or `nav0 -p` in a terminal.
- **How to tell:** a lavender tab strip with a **Private** label at its left.
- **Kept in memory only:** history, bookmarks, the downloads list, cookies, cache, site data and permission answers.
- **Wiped:** when you close the last private tab, and when you quit Nav0. See [when the private session is wiped](#when-the-private-session-is-wiped).
- **Applied to private windows:** the ad blocker and the user agent. Your cookie settings and your proxy apply to normal windows.
:::

<figure class="guide-shot">
  <img src="/guide/private-window.webp" alt="A Nav0 private window showing the Wikipedia article 'Private browsing'. The tab strip is lavender, with an eye-off icon and the label 'Private' at its left." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>A private window: a lavender tab strip, with the <strong>Private</strong> label at its left.</figcaption>
</figure>

## How to use it

1. Press <kbd>⇧⌘N</kbd> / <kbd>Ctrl+Shift+N</kbd>, or choose **New Private Window** from the <kbd>⋮</kbd> menu (also **File › New Private Window** in the macOS menu bar).
2. Browse. Every tab you open in that window, by <kbd>⌘T</kbd> / <kbd>Ctrl+T</kbd> or from a link, belongs to the private session too.
3. To end the session, close the window's tabs (<kbd>⌘W</kbd> / <kbd>Ctrl+W</kbd> on the last one), choose **File › Close Window** in the macOS menu bar, or quit Nav0.

From a terminal, once the `nav0` command is installed ([Command Line](/guide/command-line)):

```bash
nav0 -p
```

```bash
nav0 -p -u duckduckgo.com en.wikipedia.org/wiki/Private_browsing
```

The first opens a private window on a new tab. The second opens one with each address in its own tab.

<figure class="guide-shot">
  <img src="/guide/cli-private-window.webp" alt="A private window with two tabs, 'DuckDuckGo - Protection. Pri…' and 'Private browsing - Wikipedia', showing duckduckgo.com." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>A private window with two tabs, DuckDuckGo and the Wikipedia article, with duckduckgo.com showing.</figcaption>
</figure>

## What a private window keeps, and where

| | Normal window | Private window |
| --- | --- | --- |
| History | `database.db` in your Nav0 profile | An in-memory database |
| Bookmarks and Reading Queue | On disk | In memory. Your saved bookmarks don't appear, and a bookmark you add here is lost when the session ends. |
| Downloads list | On disk | In memory. The **files** you download are saved to disk as usual and stay there. |
| Cookies, cache, local storage, other site data | The `persist:browsertabs` session, stored in your profile | The `private` session, held in memory |
| Site icons | Cached in `database.db` | Cached in the in-memory database |
| Permission answers | **Always Allow** / **Always Deny** are saved | Every answer lasts only for that tab. Answers saved from normal windows are not used. See [Site Permissions](/guide/permissions). |
| Recently Closed tabs and windows | Recorded | Not recorded: the menu says "Not available in private mode" |
| Session restore at launch | Saved every 60 seconds | Never saved |
| Ad blocker, user agent | Applied | Applied |
| Third-party cookie policy, Block all cookies, proxy | Applied | Not applied |

<figure class="guide-shot">
  <img src="/guide/private-options-history.webp" alt="The ⋮ menu in a private window with the History submenu open. Under 'Recently Closed' and 'Recently Closed Windows' it reads 'Not available in private mode'." width="604" height="545" loading="lazy" decoding="async">
  <figcaption>The History submenu in a private window: no recently closed tabs or windows.</figcaption>
</figure>

<figure class="guide-shot">
  <img src="/guide/private-new-tab.webp" alt="A new tab in a private window, with the greeting 'The day is young' and a search box reading 'Search tabs, bookmarks, history, downloads or the web...'." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>A new tab in a private window, under the lavender strip.</figcaption>
</figure>

## When the private session is wiped

All private windows share **one** session and **one** in-memory database. Nothing is wiped while any private window is still open.

The session is wiped when:

- you close the **last** tab of the last private window;
- you choose **File › Close Window** in the macOS menu bar on the last private window;
- you **quit** Nav0 while a private window is open.

The wipe cancels downloads still in progress in the private session, forgets the permission answers Nav0 holds in memory, closes the session's open connections, clears its login (HTTP auth) cache, DNS cache, HTTP cache, code caches, cookies and site storage, and replaces the in-memory database with an empty one.

## What it doesn't do

- **It doesn't hide you from websites or your network.** Sites still see your IP address, and anything you sign in to works as usual until the session ends. Your network, ISP or employer can see the connections as with any window.
- **It doesn't delete files you download.** Only the record of the download is in memory.
- **It doesn't give each private window its own session.** Two private windows share cookies and logins.
- **No moving tabs in or out.** Tabs can't move between a private and a normal window, or between two private windows. You can reorder them within the window. See [Moving Tabs](/guide/moving-tabs).
- **No Reopen Closed Tab** for private tabs, and private windows are never restored at launch.
- **No extra protection.** The ad blocker and user agent work as in normal windows; there is no stricter mode.

## Privacy notes

- The private database is SQLite opened as `:memory:`. When the session is wiped, Nav0 closes it and opens a fresh, empty one.
- The private session is the Electron partition named `private`. It has no `persist:` prefix, which is what makes Electron keep it in memory instead of under your profile folder.
- Older Nav0 builds kept private data on disk. At every launch, v0.5.1 deletes a leftover `private-database.db` (with its `-wal` and `-shm` files) and a leftover `Partitions/private/` folder from the profile, if they exist.
- Private windows are skipped when Nav0 saves the session it restores at launch, and their tabs are never recorded as closed tabs.

## Verify it yourself

- One partition per kind of window: [`app-window.ts` L94–L99](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L94-L99), and the partition names: [`app-constants.ts` L435–L442](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/constants/app-constants.ts#L435-L442)
- The in-memory database and the deletion of the old on-disk file: [`database-manager.ts` L28–L74](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/database/database-manager.ts#L28-L74)
- What the wipe clears: [`app-window.ts` L339–L385](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L339-L385)
- When it runs: [`app-window-manager.ts` L279–L306](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L279-L306) (last private window) and [`index.ts` L170–L178](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/index.ts#L170-L178) (quit)
- Cookie policy and proxy, set on the browsing session: [`settings-enforcer.ts` L193–L195](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L193-L195) and [L290–L291](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L290-L291)
- Leftover private partition removed at launch: [`app-window-manager.ts` L148–L161](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L148-L161)
- No moving tabs to or from private windows: [`app-window-manager.ts` L207–L242](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L207-L242)

## FAQ

### Does Nav0 save anything from a private window to disk?

History, bookmarks, the downloads list, cookies, cache and site data from a private window are kept in memory only. Files you download are saved to your disk like any other download. Nav0 never records private tabs in Recently Closed or in the session it restores at launch.

### When is my private browsing data deleted?

When you close the last private tab, when you choose **File › Close Window** in the macOS menu bar on the last private window, and when you quit Nav0.

### Do two private windows share data?

Yes. All private windows use one in-memory session and one in-memory database, so they share cookies, logins and history. Nothing is wiped while any of them is still open.

### Do my cookie and proxy settings apply in private windows?

No. The third-party cookie policy, **Block all cookies** and the proxy from **Settings › Network** apply to normal windows. The ad blocker and the user agent apply to private windows too.

### Can I move a tab between a private and a normal window?

No. Private and normal windows use separate sessions, so Nav0 doesn't move tabs between them, and a tab in a private window can't be moved to another private window either. You can reorder tabs within a private window.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
