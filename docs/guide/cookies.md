---
title: 'Cookies — Third-Party Cookie Blocking and Controls in Nav0'
description: 'How Nav0 v0.5.1 handles cookies: what the third-party setting strips, what Block all cookies does, cookie exceptions, and clearing cookies.'
eyebrow: Privacy & Security
tagline: 'Cookie controls that work on HTTP headers in normal windows, with an exception list and one-click clearing.'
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
            "name": "Does Nav0 block third-party cookies by default?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Block all third-party cookies is the default setting. It removes Set-Cookie headers from third-party responses in normal windows."
            }
          },
          {
            "@type": "Question",
            "name": "What does Block all cookies do?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "It removes the Cookie header from every request and the Set-Cookie header from every response in normal windows. It doesn't delete cookies that are already stored, and it doesn't affect cookies that pages set or read with JavaScript."
            }
          },
          {
            "@type": "Question",
            "name": "What does Clear Cookies remove?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "The cookies and local storage of the normal browsing session, after you confirm. It doesn't clear the cache, and it doesn't touch private windows."
            }
          },
          {
            "@type": "Question",
            "name": "Do the cookie settings apply in private windows?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 filters cookie headers in normal windows. A private window's cookies live in memory and are wiped with the private session."
            }
          },
          {
            "@type": "Question",
            "name": "Why would I add a cookie exception?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "When something embedded in other sites needs its own cookies to work, such as a sign-in provider. Choose Block third-party cookies with exceptions and add the service's domain. Nav0 then keeps Set-Cookie headers from that domain and its subdomains."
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
        "name": "How to set Nav0's cookie options",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Open Settings (⌘, / Ctrl+,) and choose Privacy & Security."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Under Third-Party Cookies, pick one option. It applies as soon as you click it."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "If you picked Block third-party cookies with exceptions, a Cookie Exceptions list appears. Type a domain (for example accounts.google.com) and click Add."
          },
          {
            "@type": "HowToStep",
            "position": 4,
            "text": "Under Cookie Controls, turn on Block all cookies or Clear cookies on browser close if you want them, or click Clear Cookies to delete cookies now. Nav0 asks \"Clear all cookies and site data now?\" before it deletes anything."
          }
        ]
      }
---

# Cookies

Nav0's cookie settings work on HTTP headers: by default Nav0 removes the `Set-Cookie` header from third-party responses in normal windows, and **Block all cookies** removes cookie headers in both directions.

::: tip At a glance
- **Where:** **Settings › Privacy & Security**, under **Third-Party Cookies** and **Cookie Controls**.
- **Default:** Block all third-party cookies.
- **Works on:** HTTP headers, in normal windows. Not on cookies set by JavaScript, not in private windows.
- **Clearing:** a **Clear Cookies** button, and an option to clear when you quit.
- **Leaves your device:** nothing. All of this runs locally.
:::

<figure class="guide-shot">
  <img src="/guide/settings-privacy.webp" alt="Settings › Privacy & Security. Under Third-Party Cookies, 'Block all third-party cookies' is selected and marked Recommended; the other options are 'Block third-party cookies with exceptions' and 'Allow all cookies'. Under Cookie Controls, 'Block all cookies' and 'Clear cookies on browser close' are off, and 'Clear all cookies now' shows '409 cookies stored.' next to a Clear Cookies button." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The cookie settings at the top of <strong>Privacy &amp; Security</strong>, with the defaults selected.</figcaption>
</figure>

## How to use it

1. Open **Settings** (<kbd>⌘,</kbd> / <kbd>Ctrl+,</kbd>) and choose **Privacy & Security**.
2. Under **Third-Party Cookies**, pick one option. It applies as soon as you click it.
3. If you picked **Block third-party cookies with exceptions**, a **Cookie Exceptions** list appears. Type a domain (for example `accounts.google.com`) and click **Add**.
4. Under **Cookie Controls**, turn on **Block all cookies** or **Clear cookies on browser close** if you want them, or click **Clear Cookies** to delete cookies now. Nav0 asks "Clear all cookies and site data now?" before it deletes anything.

## Details

| Setting | What Nav0 does |
| --- | --- |
| **Block all third-party cookies** (default) | Removes `Set-Cookie` from responses to third-party requests. |
| **Block third-party cookies with exceptions** | The same, except for responses from a host in **Cookie Exceptions** or a subdomain of one. |
| **Allow all cookies** | Leaves cookie headers alone. |
| **Block all cookies** (overrides the above) | Removes `Cookie` from every request and `Set-Cookie` from every response. |
| **Clear cookies on browser close** | When you quit, clears the cookies and local storage of normal windows, and clears them again at the next launch. |
| **Clear Cookies** | Clears the cookies and local storage of normal windows, after you confirm. The count beside it is the number of cookies normal windows hold. |

### What counts as third-party

- **A page you open is never third-party.** The page loaded in a tab can always set its own cookies, even when you arrive from another site (as in a sign-in redirect).
- **Everything else** is compared with the frame that made the request, or the referrer when there is no frame. If the two belong to different sites, the request is third-party. If there is neither a frame nor a referrer, the cookie is kept.
- **"Site" is the last two parts of the host name, roughly:** the last two parts of the host name (`example.com` for `www.example.com`), or the last three when the last two are one of 24 known two-part endings such as `co.uk`, `com.au` or `co.jp`. Endings that aren't on that list are treated as a site of their own, so, for example, every `*.github.io` address counts as the same site.
- **An embedded frame talking to its own site is first-party.** The comparison uses the frame that made the request, not the page in the tab. A cookie set by a request from inside an embedded frame to that frame's own site is kept.

### Cookie Exceptions

An exception names the site that sends the cookie, not the page you're on. Adding `accounts.google.com` keeps `Set-Cookie` headers from `accounts.google.com` and its subdomains wherever they're embedded. The list is used only while **Block third-party cookies with exceptions** is selected.

### Other things that delete cookies

- **Hard Reload** (<kbd>⇧⌘R</kbd> / <kbd>Ctrl+Shift+R</kbd>, Shift-click on the reload button, or **Hard Reload Tab** in a tab's menu) clears the site's stored data, cookies included, and the browser cache, then reloads.
- **Clear Data…**, under **Browsing Data** in the same Settings section, can also clear cookies. See [Clearing Data](/guide/clearing-data).

## What it doesn't do

- **It doesn't filter cookies set or read with JavaScript** (`document.cookie`). Nav0 only edits HTTP headers.
- **The third-party setting works on responses.** It removes `Set-Cookie` from third-party responses and leaves the `Cookie` header on requests alone. Only **Block all cookies** removes that.
- **Block all cookies doesn't delete anything.** Cookies already stored stay stored. Use **Clear Cookies** to delete them.
- **Clear Cookies doesn't empty the cache.** It clears cookies and local storage. The same goes for **Clear cookies on browser close**.
- **Nothing here applies to private windows.** Their cookies are kept in memory and wiped with the private session. See [Private Windows](/guide/private-browsing).
- **No cookie viewer.** You can't list or delete cookies site by site.

## Privacy notes

- Counting and clearing cookies use Electron's session APIs on your device. Nothing is sent anywhere.
- Embedded frames that ask for the Storage Access API are granted it without a prompt. See [Site Permissions](/guide/permissions).
- The [ad blocker](/guide/ad-blocker) blocks requests to many tracking domains before any cookie is exchanged, and it applies in private windows too.

## Verify it yourself

- The third-party test, exceptions and Block all cookies (`Set-Cookie`): [`settings-enforcer.ts` L193–L277](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L193-L277)
- Block all cookies (`Cookie` request header), browsing session only: [`settings-enforcer.ts` L116–L175](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L116-L175)
- How a "site" is worked out: [`settings-enforcer.ts` L279–L287](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L279-L287) and the list of two-part endings: [`app-constants.ts` L382–L407](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/constants/app-constants.ts#L382-L407)
- Clearing and counting: [`settings-enforcer.ts` L665–L692](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L665-L692), on quit and at launch: [L707–L718](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L707-L718) and [L515–L531](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L515-L531)
- Hard Reload clearing the site's data: [`tab.ts` L1955–L1975](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L1955-L1975)
- The settings page: [`browser-settings/index.ts` L397–L472](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/browser-settings/index.ts#L397-L472)

## FAQ

### Does Nav0 block third-party cookies by default?

Block all third-party cookies is the default setting. It removes `Set-Cookie` headers from third-party responses in normal windows.

### What does Block all cookies do?

It removes the `Cookie` header from every request and the `Set-Cookie` header from every response in normal windows. It doesn't delete cookies that are already stored, and it doesn't affect cookies that pages set or read with JavaScript.

### What does Clear Cookies remove?

The cookies and local storage of the normal browsing session, after you confirm. It doesn't clear the cache, and it doesn't touch private windows.

### Do the cookie settings apply in private windows?

No. Nav0 filters cookie headers in normal windows. A private window's cookies live in memory and are wiped with the private session.

### Why would I add a cookie exception?

When something embedded in other sites needs its own cookies to work, such as a sign-in provider. Choose Block third-party cookies with exceptions and add the service's domain. Nav0 then keeps `Set-Cookie` headers from that domain and its subdomains.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
