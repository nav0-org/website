---
title: 'Settings Reference — Nav0 Settings, Defaults and Effects'
description: 'The settings in Nav0 v0.5.1: each label, its default, what it does, and whether it also applies to private windows.'
eyebrow: Transparency
tagline: 'The Settings page section by section: each setting, its default, and what it does in v0.5.1.'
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
            "name": "Do Nav0's settings apply to private windows?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Some do. The proxy, the third-party cookie policy, Block all cookies and the options for clearing data apply to normal windows only; private windows use your operating system's proxy settings. The search engine, ad blocking, pop-ups, user agent, download location and developer tools apply to private windows too."
            }
          },
          {
            "@type": "Question",
            "name": "What is Nav0's default search engine?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Google, on a fresh install of v0.5.1. Change it in Settings › Search. If the engine you chose can't be found, for example a custom engine you deleted, Nav0 uses DuckDuckGo."
            }
          },
          {
            "@type": "Question",
            "name": "Do I need to save or restart after changing a setting?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Each change is saved and applied as soon as you make it; there is no Save button. The startup setting is used the next time Nav0 starts, and Auto-delete runs on its own schedule: at startup and every 6 hours."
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
        "name": "How to change a setting in Nav0",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Open Settings with ⌘, / Ctrl+, or from ⋮ › Settings."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Pick a section in the sidebar, or type a word in Search settings… to show only the sections whose keywords contain it."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Change it. There is no Save button: the setting is stored and applied as soon as you change it."
          },
          {
            "@type": "HowToStep",
            "position": 4,
            "text": "Use the tables below to check what each setting does. Private windows says whether it also acts on private windows."
          }
        ]
      }
---

# Settings Reference

This page goes through Nav0's settings in v0.5.1, with each one's default, what it does, and whether it also acts on private windows.

::: tip At a glance
- **Open Settings:** <kbd>⌘,</kbd> (macOS) or <kbd>Ctrl+,</kbd> (Windows, Linux), **⋮ › Settings**, or, on macOS, **Nav0 › Settings…** or **Go To › Settings** in the menu bar. The address is `Nav0://browser-settings`.
- **Saving:** automatic. Each change applies immediately.
- **One set for all windows:** normal and private windows share the same settings, but some only act on normal windows (marked below).
:::

<figure class="guide-shot">
  <img src="/guide/settings-general.webp" alt="Nav0 Settings with the sidebar listing General, On Startup, Search, Privacy &amp; Security, Site Permissions, Network, Keyboard Shortcuts and Developer, and a 'Search settings...' box. The General section shows 'Downloads Location' set to /home/alex/Downloads with Change and Reset buttons." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The Settings page. The sidebar follows the same sections as this reference.</figcaption>
</figure>

## How to use it

1. Open Settings with <kbd>⌘,</kbd> / <kbd>Ctrl+,</kbd> or from **⋮ › Settings**.
2. Pick a section in the sidebar, or type a word in **Search settings…** to show only the sections whose keywords contain it.
3. Change it. There is no Save button: the setting is stored and applied as soon as you change it.
4. Use the tables below to check what each setting does. **Private windows** says whether it also acts on [private windows](/guide/private-browsing).

## Details

### General

| Setting | Default | What it does in v0.5.1 | Private windows |
| --- | --- | --- | --- |
| **Downloads Location** (Change, Reset) | Empty: your system's Downloads folder | Every download is saved to this folder without asking. If the folder no longer exists, Nav0 uses the system Downloads folder. **Reset** goes back to it. See [Downloads](/guide/downloads). | Yes |

### On Startup

| Setting | Default | What it does in v0.5.1 | Private windows |
| --- | --- | --- | --- |
| **Launch Behavior: Open the New Tab page** | | Starts with one window and a [New Tab](/guide/new-tab). | Not applicable |
| **Launch Behavior: Continue where you left off** | Selected | Reopens the normal windows and tabs Nav0 last saved. If nothing is saved, opens a new window. See [Sessions](/guide/sessions). | Private windows are never saved, so they never come back |
| **Launch Behavior: Open a specific page or set of pages** | | Opens one window with the **Startup Pages** as tabs and the first one selected. With an empty list, Nav0 opens a New Tab instead. | Not applicable |
| **Startup Pages** | None | The pages used by the option above. | Not applicable |

### Search

| Setting | Default | What it does in v0.5.1 | Private windows |
| --- | --- | --- | --- |
| **Default Search Engine › Engine** | **Google** | The engine used for searches from the address bar and [Command K](/guide/command-k). Choices: DuckDuckGo, Google, Bing, Brave Search, Startpage, Ecosia, and any custom engines. If the chosen engine can't be found, DuckDuckGo is used. | Yes, the same engine |
| **Custom Search Engines** (name, URL, Add Engine) | None | Adds an engine to the Engine list. The URL must contain `%s`, which is replaced by your search. | Yes |

<figure class="guide-shot">
  <img src="/guide/settings-search.webp" alt="Settings, Search section. Engine is set to Google. Below is a Custom Search Engines form with name and URL fields and an Add Engine button." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Search settings: the engine and the form for custom engines.</figcaption>
</figure>

### Privacy & Security: cookies

| Setting | Default | What it does in v0.5.1 | Private windows |
| --- | --- | --- | --- |
| **Third-Party Cookies: Block all third-party cookies** | Selected | Removes the `Set-Cookie` header from responses to requests that go to a different site than the page or frame making them. The page you navigate to can always set cookies. See [Cookies](/guide/cookies). | **No** |
| **Third-Party Cookies: Block third-party cookies with exceptions** | | The same, except that sites in **Cookie Exceptions** (and their subdomains) may set cookies as third parties. | **No** |
| **Third-Party Cookies: Allow all cookies** | | Leaves `Set-Cookie` headers alone. | **No** |
| **Cookie Exceptions** | None | Used only by the "with exceptions" option above. | **No** |
| **Block all cookies** | Off | Removes the `Cookie` header from every request and every `Set-Cookie` header from every response, overriding the option above. | **No** |
| **Clear cookies on browser close** | Off | Deletes the cookies and local storage of normal windows when you quit, and again the next time Nav0 starts. | Private cookies are kept in memory and never written to disk |
| **Clear all cookies now** (Clear Cookies) | | After you confirm, deletes the cookies and local storage of normal windows. The line under the label counts the cookies stored. | **No** |

<figure class="guide-shot">
  <img src="/guide/settings-cookies.webp" alt="Settings, Privacy &amp; Security. Third-Party Cookies offers three options: 'Block all third-party cookies' (selected, marked Recommended), 'Block third-party cookies with exceptions' and 'Allow all cookies'. Cookie Controls has switches for 'Block all cookies' and 'Clear cookies on browser close', both off, and 'Clear all cookies now' with '409 cookies stored.' and a Clear Cookies button. Below, the Ad &amp; Tracker Blocking switch is on." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Cookie settings at their defaults, with Ad &amp; Tracker Blocking switched on below them.</figcaption>
</figure>

### Privacy & Security: ads and trackers

| Setting | Default | What it does in v0.5.1 | Private windows |
| --- | --- | --- | --- |
| **Ad & Tracker Blocking** | On | Blocks requests to ad and tracking servers using a list of domains and URL patterns built into Nav0. See [Ad Blocker](/guide/ad-blocker). | Yes |
| **Allowed Sites** | None | Requests made by pages on these sites (and their subdomains) aren't blocked. | Yes |

### Privacy & Security: pop-ups

Every tab may open at most **3** new windows or tabs in **60 seconds**, in all three modes. Links you open with a middle-click or <kbd>⌘</kbd>/<kbd>Ctrl</kbd>-click, which open in a background tab, aren't counted or blocked.

| Setting | Default | What it does in v0.5.1 | Private windows |
| --- | --- | --- | --- |
| **Pop-up Windows: Block pop-ups** | | Blocks every new window or tab a page opens, unless the page or the destination is in **Allowed Sites**. | Yes |
| **Pop-up Windows: Smart allow** | Selected | Allows pop-ups up to the limit of 3 per 60 seconds per tab. | Yes |
| **Pop-up Windows: Allow all pop-ups** | | Allows pop-ups up to the limit of 3 per 60 seconds per tab, except from or to pages in **Blocked Sites**. | Yes |
| **Allowed Sites** | None | Used by **Block pop-ups**. Matches the site and its subdomains. | Yes |
| **Blocked Sites** | None | Used by **Allow all pop-ups**. Matches the site and its subdomains. | Yes |

### Privacy & Security: browsing data

| Setting | Default | What it does in v0.5.1 | Private windows |
| --- | --- | --- | --- |
| **Clear browsing data** (Clear Data…) | History, download history, cookies and cache ticked; time range **All time** | Deletes what you tick from normal windows: browsing history and download records from the time range, all cookies and local storage, and the whole cache. See [Clearing Data](/guide/clearing-data). | **No**; private data is never written to disk |
| **Auto-delete old browsing data** | Off | When on, runs at startup and every 6 hours, using the periods below. | **No** |
| **Browsing history** (retention) | 30 days | Deletes history entries older than the period. | **No** |
| **Download history** (retention) | 90 days | Deletes download records older than the period. Downloaded files stay on disk. | **No** |
| **Cookies & site data** (retention) | 30 days | Deletes cookies whose expiry date passed more than this long ago. | **No** |
| **Cached images & files** (retention) | 30 days | Set to **1 day**, empties the whole cache each time Auto-delete runs. | **No** |
| **Clear browsing history on close** | Off | Deletes all history when you quit, and again at the next start. Download history isn't touched. | **No** |
| **Clear cache on close** | Off | Empties the cache when you quit, and again at the next start. | **No** |

The retention lists offer 1 day, 7 days, 30 days, 90 days, 6 months, 1 year and Never.

<figure class="guide-shot">
  <img src="/guide/clear-data-dialog.webp" alt="The Clear Browsing Data dialog over the Settings page. Time range: All time. Ticked: Browsing history, Download history, Cookies &amp; site data, Cached images &amp; files. Not ticked: Autofill form data, Saved passwords, Site permissions. Cancel and a red Clear Data button." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Clear Browsing Data with its default choices and the time range set to All time.</figcaption>
</figure>

### Site Permissions

Lists the sites you chose **Always Allow** or **Always Deny** for, with **Clear All Permissions** at the bottom. These choices are stored separately from the settings above; see [Permissions](/guide/permissions).

### Network

| Setting | Default | What it does in v0.5.1 | Private windows |
| --- | --- | --- | --- |
| **User Agent › Identity** | Chrome on your operating system (macOS, Windows or Linux) | The browser identity sent to sites: Chrome, Firefox, Safari or Edge on the listed systems, or **Custom…**. Chrome and Edge identities carry Nav0's real Chromium major version. **Current** shows the string in use. | Yes |
| **Custom user agent string** | Empty | Used when Identity is **Custom…** and the string isn't empty. | Yes |
| **Proxy: Direct connection (no proxy)** | Selected | No proxy. See [Network settings](/guide/network). | **No** |
| **Proxy: Use system proxy settings** | | Uses your operating system's proxy settings. | **No** |
| **Proxy: Manual proxy configuration** | | Sends `http://` requests through the HTTP proxy and `https://` requests through the HTTPS proxy, or through the HTTP proxy when the HTTPS one is empty. Addresses in **No proxy for** go direct. | **No** |
| **No proxy for** | `localhost, 127.0.0.1` | Addresses that skip the manual proxy. | **No** |
| **Proxy: Automatic proxy configuration URL (PAC)** | | Uses the PAC file at **PAC file URL**. With an empty URL, the proxy in use stays as it was. | **No** |

Two things in this area aren't settings but affect what sites see. Google's sign-in pages (`accounts.google.com` and `accounts.youtube.com`) are always sent a Firefox identity unless you set a custom one. And Nav0 sets the language list it sends to sites to US English (`en-US,en;q=0.9`), whatever your system language.

<figure class="guide-shot">
  <img src="/guide/settings-proxy.webp" alt="Settings, Network. User Agent Identity is 'Chrome on Linux', and Current shows 'Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36'. Proxy Configuration has four options with 'Direct connection (no proxy)' selected. The switch 'Bypass proxy for Nav0 internal traffic' is on." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Network settings on Linux: the user agent, and the four proxy options with Direct connection selected.</figcaption>
</figure>

### Keyboard Shortcuts

A read-only table of 21 actions, with a search box and category filters. For the keys Nav0 uses, see [Keyboard Shortcuts](/guide/keyboard-shortcuts).

### Developer

| Setting | Default | What it does in v0.5.1 | Private windows |
| --- | --- | --- | --- |
| **Enable developer tools** | On | Allows Chromium's Developer Tools (<kbd>⌥⌘I</kbd> / <kbd>Ctrl+Shift+I</kbd>, **⋮ › Developer Tools**, and on macOS **View › Toggle Developer Tools**). Turning it off closes any open Developer Tools, hides the ⋮ menu item and turns off the shortcut and the macOS menu item. | Yes |

<figure class="guide-shot">
  <img src="/guide/settings-developer.webp" alt="Settings, Developer section, with the switch 'Enable developer tools' turned on and a note to use Ctrl+Shift+I to toggle." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The Developer section.</figcaption>
</figure>

## What it doesn't do

- **No sync.** Settings are kept on your device only; there's no account to sync them to.
- **No per-window settings.** Normal and private windows read the same settings.
- **No import or export** of settings.
- **No per-site settings** beyond the site lists shown above and [site permissions](/guide/permissions).

## Privacy notes

- Settings are stored on your device in Nav0's settings file and are never sent anywhere.
- The defaults that matter most for privacy: **Block all third-party cookies** selected, ad and tracker blocking on, and no proxy. The default search engine is Google; change it in **Settings › Search** if you'd rather not use it.
- The user agent and the fixed `en-US` language are sent to every site, in normal and private windows.
- See [Privacy Protection](/guide/privacy-protection) for how these fit together.

## Verify it yourself

- The settings and their types: [`settings-types.ts` L31–L103](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/types/settings-types.ts#L31-L103); their defaults: [L379–L447](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/types/settings-types.ts#L379-L447)
- Changes are saved and applied at once: [`browser-settings/index.ts` L70–L73](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/browser-settings/index.ts#L70-L73) and [`settings-enforcer.ts` L63–L74](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L63-L74)
- Cookie stripping, normal windows only, and the Google sign-in identity: [`settings-enforcer.ts` L116–L175](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L116-L175) and [L193–L277](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L193-L277)
- The proxy, normal windows only: [`settings-enforcer.ts` L290–L327](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L290-L327)
- The user agent and `Accept-Language`, both sessions: [`settings-enforcer.ts` L329–L377](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L329-L377)
- The ad blocker and its allowed sites, both sessions: [`settings-enforcer.ts` L381–L499](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L381-L499)
- Auto-delete, Clear Browsing Data and clear on close: [`settings-enforcer.ts` L502–L719](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L502-L719), called on quit from [`index.ts` L165–L168](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/index.ts#L165-L168)
- Developer tools: [`settings-enforcer.ts` L44–L55](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L44-L55), [`app-window-manager.ts` L1280–L1295](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L1280-L1295), [`app-menu-manager.ts` L299–L310](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-menu-manager.ts#L299-L310) and [`options-menu.ts` L560–L570](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/options-menu/options-menu.ts#L560-L570)
- Pop-ups: [`tab.ts` L177–L178](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L177-L178) and [L986–L1108](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L986-L1108); download location: [L1110–L1118](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L1110-L1118)
- Startup: [`app-window-manager.ts` L100–L137](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L100-L137)
- The search engine and the DuckDuckGo fallback: [`search-engine.ts` L15–L37](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/web/search-engine.ts#L15-L37)
- Shortcuts are read-only: [`browser-settings/index.ts` L1011–L1029](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/browser-settings/index.ts#L1011-L1029)

## FAQ

### Do Nav0's settings apply to private windows?

Some do. The proxy, the third-party cookie policy, Block all cookies and the options for clearing data apply to normal windows only; private windows use your operating system's proxy settings. The search engine, ad blocking, pop-ups, user agent, download location and developer tools apply to private windows too.

### What is Nav0's default search engine?

Google, on a fresh install of v0.5.1. Change it in Settings › Search. If the engine you chose can't be found, for example a custom engine you deleted, Nav0 uses DuckDuckGo.

### Do I need to save or restart after changing a setting?

No. Each change is saved and applied as soon as you make it; there is no Save button. The startup setting is used the next time Nav0 starts, and Auto-delete runs on its own schedule: at startup and every 6 hours.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
