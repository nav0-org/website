---
title: 'Privacy & Security Overview — Every Protection in Nav0'
description: 'Every privacy and security protection in Nav0 v0.5.1, whether it is on by default, and whether it applies in normal and private windows.'
eyebrow: Privacy & Security
tagline: 'Every protection in Nav0, whether it is on by default, and where it applies.'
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
            "name": "Are all of Nav0's protections active in private windows?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Private windows get the ad and tracker blocker, the user agent setting, HTTPS upgrades, certificate warnings, permission prompts and the pop-up policy. The third-party cookie policy, Block all cookies and the proxy you set in Nav0 apply to normal windows; private windows use your operating system's proxy settings."
            }
          },
          {
            "@type": "Question",
            "name": "Does Nav0 protect against browser fingerprinting?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 v0.5.1 has no fingerprinting protection. Its user agent presets change how Nav0 identifies itself, but that is not fingerprinting resistance. If that is what you need, use Tor Browser or Mullvad Browser."
            }
          },
          {
            "@type": "Question",
            "name": "Does Nav0 send any data about me anywhere?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Nav0 has no telemetry, analytics, crash reporting or automatic updates. The few requests Nav0 itself makes, such as fetching a site's icon or sending an issue report you submit, are listed on the page Everything Nav0 Connects To."
            }
          },
          {
            "@type": "Question",
            "name": "Is my browsing data encrypted on disk?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Your history, bookmarks, downloads list and settings are stored unencrypted in Nav0's folder on your device. Use your operating system's disk encryption to protect them."
            }
          }
        ]
      }
---

# Privacy & Security Overview

Most of Nav0's protections are on by default, but they don't all apply everywhere: this page lists each one, its default, and whether it covers normal windows, private windows or both.

::: tip At a glance
- **On by default:** ad and tracker blocking, third-party cookie blocking, HTTPS upgrades for typed addresses, certificate warnings, permission prompts, the pop-up limit.
- **Never present:** telemetry, analytics, crash reporting, automatic updates, accounts, sync.
- **Not included:** fingerprinting protection, malicious-site lists, download scanning.
- **Where it's set:** <code>Nav0://browser-settings</code> › Privacy & Security, Site Permissions and Network.
:::

<figure class="guide-shot">
  <img src="/guide/settings-privacy.webp" alt="Nav0 Settings, Privacy & Security section. Third-Party Cookies offers three choices with 'Block all third-party cookies' selected and marked Recommended. Below, Cookie Controls has 'Block all cookies' and 'Clear cookies on browser close' switched off, and '409 cookies stored.' beside a Clear Cookies button." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Settings › Privacy & Security, with the default cookie options.</figcaption>
</figure>

## The protection matrix

Defaults are those of a fresh v0.5.1 install. "Private" means a private window (<kbd>⇧⌘N</kbd> / <kbd>Ctrl+Shift+N</kbd>).

| Protection | On by default | Normal windows | Private windows | Details |
| --- | --- | --- | --- | --- |
| Ad and tracker blocking | Yes | Yes | Yes | [Ad & Tracker Blocking](/guide/ad-blocker) |
| Third-party cookie blocking | Yes | Yes | No | [Cookies](/guide/cookies) |
| Block all cookies | No | Yes | No | [Cookies](/guide/cookies) |
| Proxy set in Nav0 | Direct (no proxy) | Yes | No: the OS proxy settings are used | [User Agent & Proxy](/guide/network) |
| User agent preset | Chrome for your OS | Yes | Yes | [User Agent & Proxy](/guide/network) |
| HTTPS upgrade for typed `http://` addresses | Yes | Yes | Yes | [Connection Security](/guide/connection-security) |
| Certificate warnings | Yes | Yes | Yes | [Connection Security](/guide/connection-security) |
| Permission prompts (camera, location, …) | Yes | Yes, Always Allow and Always Deny saved | Yes, decisions **never** saved | [Site Permissions](/guide/permissions) |
| Pop-up policy | Smart allow | Yes | Yes | [Site Permissions & Pop-ups](/guide/permissions) |
| Local IP hidden from WebRTC | Yes | In tabs | In tabs | [below](#also-on-everywhere) |
| History, bookmarks, downloads list | Stored | On disk | **In memory only** | [Private Windows](/guide/private-browsing) |
| Cookies, cache, site storage | Stored | On disk | **In memory only** | [Private Windows](/guide/private-browsing) |
| Auto-delete and clear-on-close | Off | Yes | No (data is in memory) | [Clearing Data](/guide/clearing-data) |
| Session saved for restore | Yes | Yes | **No** | [Sessions & Restore](/guide/sessions) |

Downloaded files are saved to disk in both kinds of window. A private window keeps its record of them in memory only, but the files stay where they were saved.

## Also on everywhere

- **Your local IP address is hidden from WebRTC in tabs.** Every tab uses Chromium's `default_public_interface_only` policy, so video-call and peer-to-peer code in a page can't read your LAN address. Nav0 also turns off Chromium's Cast, DIAL and media-router discovery, so it doesn't scan your local network for TVs and speakers.
- **Web pages run sandboxed.** Every tab's page runs with Chromium's sandbox on and no access to Node.js.
- **No remote search suggestions.** Nothing you type in the address bar or Command K is sent anywhere until you choose to search. See [Address Bar & Search](/guide/address-bar).

## What Nav0 does not protect against

Stated plainly, so you can choose the right tool:

- **Fingerprinting.** Nav0 v0.5.1 has no fingerprinting protection. A user agent preset changes what Nav0 calls itself; it does not make you look like everyone else. If you need that, use Tor Browser or Mullvad Browser.
- **Malicious sites and downloads.** There is no Safe Browsing service and no malicious-site list, and downloads are not scanned.
- **Your network.** Nav0 doesn't hide your IP address. Use a VPN or Tor for that, and see [User Agent & Proxy](/guide/network) for using a proxy.
- **Someone with access to your computer.** History, bookmarks, the downloads list and settings are stored unencrypted in Nav0's folder. Turn on your operating system's disk encryption.
- **Updates.** Nav0 doesn't update itself. You get Chromium's security fixes when a Nav0 release moves to a newer Electron and you install that release. Check the [release notes](/releases/).

## Privacy notes

- Nav0 has no telemetry, analytics, crash reporter or auto-updater. The source has none of them.
- The requests Nav0 itself makes, apart from loading the pages you visit, are listed one by one on [Everything Nav0 Connects To](/guide/network-requests).

## Verify it yourself

- Cookie and header rules, and which session each applies to: [`settings-enforcer.ts` L116–L287](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L116-L287)
- The proxy, set on the normal session: [`settings-enforcer.ts` L289–L326](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L289-L326)
- The ad blocker and user agent are applied to both sessions: [`settings-enforcer.ts` L340–L499](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L340-L499)
- WebRTC policy and sandboxing per tab: [`tab.ts` L390–L414](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L390-L414); network discovery switched off: [`index.ts` L61–L69](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/index.ts#L61-L69)
- Private windows' in-memory database: [`database-manager.ts` L28–L38](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/database/database-manager.ts#L28-L38)

## FAQ

### Are all of Nav0's protections active in private windows?

No. Private windows get the ad and tracker blocker, the user agent setting, HTTPS upgrades, certificate warnings, permission prompts and the pop-up policy. The third-party cookie policy, Block all cookies and the proxy you set in Nav0 apply to normal windows; private windows use your operating system's proxy settings.

### Does Nav0 protect against browser fingerprinting?

No. Nav0 v0.5.1 has no fingerprinting protection. Its user agent presets change how Nav0 identifies itself, but that is not fingerprinting resistance. If that is what you need, use Tor Browser or Mullvad Browser.

### Does Nav0 send any data about me anywhere?

Nav0 has no telemetry, analytics, crash reporting or automatic updates. The few requests Nav0 itself makes, such as fetching a site's icon or sending an issue report you submit, are listed on the page [Everything Nav0 Connects To](/guide/network-requests).

### Is my browsing data encrypted on disk?

Your history, bookmarks, downloads list and settings are stored unencrypted in Nav0's folder on your device. Use your operating system's disk encryption to protect them.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
