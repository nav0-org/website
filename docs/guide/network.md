---
title: 'User Agent & Proxy — How Nav0 Identifies Itself Online'
description: 'Which user agent Nav0 sends and how to change it, the Client Hints it aligns, the Google sign-in exception, and the direct, system, manual and PAC proxy modes.'
eyebrow: Privacy & Security
tagline: 'Nav0 presents itself as Chrome on your operating system, and connects directly unless you set a proxy.'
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
            "name": "What user agent does Nav0 send by default?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "A Chrome user agent for the operating system you run Nav0 on. On Linux in v0.5.1 that is: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36. The Chrome version is the real Chromium version inside Nav0, with everything after the major number set to 0. The words Electron and Nav0 don't appear in it."
            }
          },
          {
            "@type": "Question",
            "name": "Why does Google sign-in see Nav0 as Firefox?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "For requests to accounts.google.com, its subdomains and accounts.youtube.com, Nav0 sends a Firefox 138 user agent and removes the Sec-CH-UA headers. According to Nav0's source, Google serves Firefox a sign-in page that doesn't run its check for embedded Chromium browsers. Nav0 skips this when you have set a custom user agent."
            }
          },
          {
            "@type": "Question",
            "name": "Does the proxy apply to private windows in Nav0?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 applies the proxy setting to normal windows. Private windows use your operating system's proxy settings."
            }
          },
          {
            "@type": "Question",
            "name": "Why do sites show me English when my system uses another language?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Whenever Nav0 applies a user agent, it also sets the language list it sends to sites to en-US,en;q=0.9, whatever your system language is. Chromium builds the Accept-Language header from that list. There is no setting to change it."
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
        "name": "How to change Nav0's user agent or proxy",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Open Settings (⌘, / Ctrl+,) and choose Network in the sidebar."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "User agent: pick an Identity. The Current line shows the string for that preset. For your own string, pick Custom… and type it; it is saved when you leave the field or press Enter."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Proxy: pick one of the four options. Manual proxy configuration and Automatic proxy configuration URL (PAC) open a form below them; each field is saved when you leave it or press Enter."
          }
        ]
      }
---

# User Agent & Proxy

**Settings › Network** decides how Nav0 identifies itself to websites, the user agent, and how it reaches them: directly, through your system's proxy, through a proxy you enter, or through a PAC file.

::: tip At a glance
- **Default identity:** Chrome on your own operating system, with no "Electron" or "Nav0" in the string.
- **Eight presets** (Chrome, Firefox, Safari and Edge) plus **Custom…**.
- **Client Hints** (`Sec-CH-UA` headers) are rewritten to match the user agent.
- **Google sign-in** gets a Firefox user agent unless you set a custom one.
- **Proxy modes:** direct (the default), system, manual, or a PAC file URL.
- **Proxy scope:** the proxy you set applies to normal windows.
:::

<figure class="guide-shot">
  <img src="/guide/settings-network.webp" alt="Settings › Network. Under User Agent, Identity is set to Chrome on Linux and the Current line reads 'Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36'. Under Proxy Configuration, four options are listed with Direct connection (no proxy) selected." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The Network settings on Linux: Identity is Chrome on Linux, and Direct connection is selected.</figcaption>
</figure>

## How to use it

1. Open **Settings** (<kbd>⌘,</kbd> / <kbd>Ctrl+,</kbd>) and choose **Network** in the sidebar.
2. **User agent:** pick an **Identity**. The **Current** line shows the string for that preset. For your own string, pick **Custom…** and type it; it is saved when you leave the field or press <kbd>Enter</kbd>.
3. **Proxy:** pick one of the four options. **Manual proxy configuration** and **Automatic proxy configuration URL (PAC)** open a form below them; each field is saved when you leave it or press <kbd>Enter</kbd>.

Every change is applied straight away, with no restart. A new user agent is also given to every tab that is already open.

## User agent

### The presets

| Identity | User agent sent (v0.5.1) |
| --- | --- |
| Chrome on Windows | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36` |
| Chrome on macOS | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36` |
| Chrome on Linux | `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36` |
| Firefox on Windows | `Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:138.0) Gecko/20100101 Firefox/138.0` |
| Firefox on macOS | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:138.0) Gecko/20100101 Firefox/138.0` |
| Firefox on Linux | `Mozilla/5.0 (X11; Linux x86_64; rv:138.0) Gecko/20100101 Firefox/138.0` |
| Safari on macOS | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/18.4 Safari/605.1.15` |
| Edge on Windows | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36 Edg/146.0.0.0` |

The default is the Chrome preset for the system you run Nav0 on: Chrome on macOS, Chrome on Linux, or Chrome on Windows for everything else.

### What Nav0 adjusts

- **The Chrome version.** For the Chrome and Edge presets, Nav0 replaces the version in `Chrome/…` and `Edg/…` with the real version of the Chromium inside Nav0, keeping the major number and setting the rest to `0`, as Chrome itself does. Nav0 0.5.1 runs Chromium 146, so the result matches the table above. The Firefox and Safari presets are sent as written.
- **Client Hints.** On every request, Nav0 rewrites three headers to match the user agent that request carries:

  | User agent | `sec-ch-ua` | `sec-ch-ua-mobile` | `sec-ch-ua-platform` |
  | --- | --- | --- | --- |
  | Chrome | `"Google Chrome";v="146", "Chromium";v="146", "Not.A/Brand";v="99"` | `?0` | From the user agent, e.g. `"Linux"` |
  | Edge | `"Microsoft Edge";v="146", "Chromium";v="146", "Not.A/Brand";v="99"` | `?0` | From the user agent |
  | Firefox or Safari | removed | removed | removed |

- **Before any setting is read.** At launch, Nav0 removes the `Electron/…` and app-name tokens from Chromium's built-in user agent and reduces its Chrome version the same way. That string is used until Nav0 applies the user agent from Settings.
- **Language.** Whenever it applies a user agent, Nav0 also sets the language list it sends to sites to `en-US,en;q=0.9`, whatever your system language. Chromium builds the `Accept-Language` header from that list. There is no setting for it.

### Google sign-in

For requests to `accounts.google.com`, its subdomains and `accounts.youtube.com`, in normal and private windows, Nav0 sends a Firefox 138 user agent for your operating system and removes every `sec-ch-ua` header. The reason given in the source: Google serves Firefox a sign-in page that doesn't run its check for embedded Chromium browsers, which would otherwise refuse the sign-in. Only the request headers change; the rest of the browsing session keeps your chosen identity. Nav0 skips this when you have set a custom user agent.

### Custom

**Custom…** sends exactly what you type, with no version change. Client Hints still follow it: if it contains `Chrome/N`, the hints say version N; if it is a Firefox or Safari string, they are removed; otherwise Nav0 leaves them as Chromium set them.

## Proxy

| Option | What Nav0 does |
| --- | --- |
| **Direct connection (no proxy)** (default) | Connects directly. |
| **Use system proxy settings** | Asks Chromium to use your operating system's proxy configuration. |
| **Manual proxy configuration** | Builds proxy rules from the form (below). |
| **Automatic proxy configuration URL (PAC)** | Uses the PAC file at the URL you enter. Until the URL field has something in it, Nav0 leaves the previous proxy setting in place. |

The proxy applies to normal windows. Private windows use your operating system's proxy settings.

### The manual form

| Field | Placeholder | Rule Nav0 writes |
| --- | --- | --- |
| HTTP proxy + port | `proxy.example.com`, `8080` | `http=host:port`, used for `http://` pages |
| HTTPS proxy + port | "(optional, falls back to HTTP)", `8443` | `https=host:port`, used for `https://` pages. If either is empty, the HTTP proxy is used for these too. |
| No proxy for | `localhost, 127.0.0.1, *.internal.corp.com` | Passed to Chromium as the bypass list. Default: `localhost, 127.0.0.1`. |

A proxy line is only used when both its host and its port are filled in. The rules are joined with `;`. The **No proxy for** list only applies in manual mode.

### Proxies that need a password

When a proxy asks for a username and password, Nav0 shows a dialog titled **Proxy Authentication Required**: "The proxy *host:port* requires a username and password." The dialog has no option to remember them. **Cancel** cancels the request.

## What it doesn't do

- **No per-site user agent.** One identity applies everywhere, except the Google sign-in exception above.
- **No other identity changes in JavaScript.** Nav0 changes the `User-Agent` and `sec-ch-ua*` request headers and the user agent the page reads. It has no code that changes `navigator.userAgentData` or `navigator.platform`, so a script can still compare them with the user agent you chose. The one addition: on `google.com` and its subdomains, except Hangouts and Drive, Nav0 defines a stub `window.chrome.runtime`, which Google's pages check for.
- **No language setting.** Nothing in Settings changes the language list Nav0 sends to sites.
- **No per-site proxy** apart from the **No proxy for** list and what a PAC file decides.
- **No built-in VPN or proxy service.** Nav0 only uses a proxy you give it.

## Privacy notes

- The user agent presets make Nav0 look like a common browser: by default, Chrome on the system you're using. Nav0's name and version are not in it.
- With every user agent it applies, Nav0 sets the same language list, `en-US,en;q=0.9`, so the `Accept-Language` header doesn't vary with your system language, and sites can't use it to pick your language either.
- Proxy settings, including the proxy hosts, are stored with your other settings on your device. Proxy passwords are not stored by Nav0.

## Verify it yourself

- The presets: [`settings-types.ts` L182–L224](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/types/settings-types.ts#L182-L224); the defaults: [L406–L416](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/types/settings-types.ts#L406-L416) and [L433–L440](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/types/settings-types.ts#L433-L440)
- How the user agent and language are applied: [`settings-enforcer.ts` L328–L376](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L328-L376)
- Version alignment, the launch-time string and Client Hints: [`ua-switcher.ts`](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/ua-switcher.ts) (L23–L50, L70–L109, L135–L141), called at [`index.ts` L43](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/index.ts#L43)
- Request headers and the Google sign-in exception: [`settings-enforcer.ts` L116–L190](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L116-L190); the `window.chrome.runtime` stub on Google pages: [`web-content-preload.ts` L496–L538](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/preload/web-content-preload.ts#L496-L538)
- The proxy, set on the normal-window session: [`settings-enforcer.ts` L289–L326](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L289-L326)
- Settings are applied on every change: [`settings-enforcer.ts` L63–L73](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L63-L73) and [`browser-settings/index.ts` L70–L73](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/browser-settings/index.ts#L70-L73)
- The settings page: [`browser-settings/index.html` L693–L888](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/browser-settings/index.html#L693-L888) and [`browser-settings/index.ts` L855–L1004](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/browser-settings/index.ts#L855-L1004)
- Proxy sign-in: [`index.ts` L195–L230](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/index.ts#L195-L230) and [`basic-auth.ts` L110–L120](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/basic-auth/basic-auth.ts#L110-L120)

## FAQ

### What user agent does Nav0 send by default?

A Chrome user agent for the operating system you run Nav0 on. On Linux in v0.5.1 that is: `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36`. The Chrome version is the real Chromium version inside Nav0, with everything after the major number set to 0. The words Electron and Nav0 don't appear in it.

### Why does Google sign-in see Nav0 as Firefox?

For requests to `accounts.google.com`, its subdomains and `accounts.youtube.com`, Nav0 sends a Firefox 138 user agent and removes the `Sec-CH-UA` headers. According to Nav0's source, Google serves Firefox a sign-in page that doesn't run its check for embedded Chromium browsers. Nav0 skips this when you have set a custom user agent.

### Does the proxy apply to private windows in Nav0?

No. Nav0 applies the proxy setting to normal windows. Private windows use your operating system's proxy settings.

### Why do sites show me English when my system uses another language?

Whenever Nav0 applies a user agent, it also sets the language list it sends to sites to `en-US,en;q=0.9`, whatever your system language is. Chromium builds the `Accept-Language` header from that list. There is no setting to change it.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
