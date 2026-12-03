---
title: 'Connection Security — HTTPS and Certificate Warnings in Nav0'
description: 'How Nav0 upgrades the addresses you type to HTTPS, what the certificate warning and the lock popover show, what Proceed trusts, and the error pages.'
eyebrow: Privacy & Security
tagline: 'HTTPS for the addresses you type, a full-page stop for an untrusted certificate, and error pages that say what failed.'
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
            "name": "Does Nav0 have an HTTPS-only mode?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 opens the addresses you type over HTTPS, but it doesn't upgrade a link inside a page that points to an http:// address, and the address bar marks a page loaded over plain HTTP as not secure. No setting blocks HTTP pages."
            }
          },
          {
            "@type": "Question",
            "name": "How long does Proceed trust a site with a bad certificate?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "For 24 hours, or until you quit Nav0, whichever comes first. The exception covers the host name on any port and in every window, private windows included. It is kept in memory and never written to disk."
            }
          },
          {
            "@type": "Question",
            "name": "Why doesn't the lock popover show the certificate of a secure site?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "In v0.5.1 Nav0 shows certificate details only for a certificate that failed its check: on the certificate warning, and on the page you proceeded to from it. For a valid certificate the popover shows the protocol and the host."
            }
          },
          {
            "@type": "Question",
            "name": "Can I open a local development server over plain HTTP?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Yes. For localhost, 127.0.0.1, 0.0.0.0, [::1] and names ending in .localhost, .local, .test, .lan, .internal or .home.arpa, Nav0 adds http:// rather than https:// to what you type, so localhost:3000 or app.test opens over HTTP."
            }
          }
        ]
      }
---

# Connection Security

Nav0 opens the addresses you type over HTTPS, replaces a page whose certificate it can't trust with a full-page warning, and shows the state of every connection at the left of the address bar.

::: tip At a glance
- **HTTPS upgrade:** a typed, bookmarked or new-tab `http://` address of a public site opens as `https://`. `localhost`, `127.0.0.1` and `::1` are left on HTTP.
- **Untrusted certificate:** the page is replaced by **This Connection Isn't Safe**. Images, scripts and frames with a bad certificate are blocked without a warning.
- **Proceed:** trusts that host name for 24 hours or until you quit Nav0, in every window.
- **Connection details:** click the icon at the left of the address field.
- **Can't connect:** an error page names the problem and the Chromium error code.
:::

<figure class="guide-shot">
  <img src="/guide/cert-warning.webp" alt="A Nav0 tab showing 'This Connection Isn't Safe' for https://self-signed.test:8443/. Under the label TLS_HANDSHAKE_FAILED the heading reads 'self-signed.test's certificate is not trusted', followed by the code net::ERR_CERT_AUTHORITY_INVALID, a blue 'Go Back to Safety' button and a collapsed 'Advanced' section." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The warning for self-signed.test: a red warning icon in the address bar, and the error code under the explanation.</figcaption>
</figure>

## How to use it

### Read the connection state

The icon at the left of the address field shows the state of the page in the tab. Click it to open a popover with the details.

| Icon | Popover heading | When |
| --- | --- | --- |
| Lock | Connection is secure | An `https://` page whose certificate checked out. |
| Red warning triangle | Connection is not secure | An `http://` page, the certificate warning, or an `https://` page you proceeded to past it. On the warning and after proceeding, the `https` in the address is also struck through while the field doesn't have focus. |
| Magnifying glass | — (not clickable) | Nav0's built-in pages, error pages, and while you are typing in the field. |

<figure class="guide-shot">
  <img src="/guide/lock-https.webp" alt="The connection popover on https://en.wikipedia.org/wiki/Web_browser. Heading: 'Connection is secure'. Text: 'Your connection to en.wikipedia.org is encrypted using TLS.' Below it: 'Protocol: HTTPS (encrypted)' and 'Host: en.wikipedia.org'." width="520" height="270" loading="lazy" decoding="async">
  <figcaption>On an HTTPS page: "Connection is secure", with the protocol and the host.</figcaption>
</figure>

<figure class="guide-shot">
  <img src="/guide/lock-http.webp" alt="The connection popover on http://shop.test:8000/. Heading: 'Connection is not secure'. A red banner reads 'Your connection to this site is not encrypted', then 'Protocol: HTTP (not encrypted)', 'Host: shop.test' and a Risks list: passwords and data are sent in plain text, attackers on your network can see and modify content, the identity of this website cannot be verified." width="560" height="420" loading="lazy" decoding="async">
  <figcaption>On a plain-HTTP page: "Connection is not secure", with the risks of sending data unencrypted.</figcaption>
</figure>

### When a certificate isn't trusted

1. Nav0 replaces the page with **This Connection Isn't Safe**. Nothing from the site has loaded.
2. **Go Back to Safety** returns to the page you were on before. If there was none, the tab opens the New Tab page.
3. To continue anyway, open **Advanced**. It lists the **Risks of Proceeding**; below them is **Proceed to *host* (unsafe) →**.
4. If you proceed, the page loads. The address bar keeps the red warning icon and, while the field doesn't have focus, strikes through `https`.

<figure class="guide-shot">
  <img src="/guide/cert-warning-advanced.webp" alt="The same warning with 'Advanced' expanded. A grey panel headed 'Risks of Proceeding — Read these before overriding the warning' lists: the site's identity cannot be verified, it may be impersonating another site; an attacker may have intercepted your connection (man-in-the-middle attack); any data you send could be captured or altered by a third party." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Advanced, expanded: the first three Risks of Proceeding.</figcaption>
</figure>

<figure class="guide-shot">
  <img src="/guide/cert-proceeded.webp" alt="The page at https://self-signed.test:8443/ after proceeding: a page titled 'Corner Shop' with Email and Password fields. The address bar still shows the red warning icon." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>After Proceed: the page loads, and the red warning icon stays in the address bar.</figcaption>
</figure>

<figure class="guide-shot">
  <img src="/guide/lock-bypassed.webp" alt="The connection popover after proceeding, with 'https' struck through in red in the address. Heading: 'Connection is not secure'. Banner: 'Certificate error — you bypassed the warning'. Below: 'Protocol: HTTPS (certificate invalid)', 'Host: self-signed.test', a 'Certificate (untrusted)' section with Subject self-signed.test, Issuer self-signed.test, Valid from 12/3/2026, Valid until 1/2/2027, and a Risks list." width="560" height="530" loading="lazy" decoding="async">
  <figcaption>The popover for a page you proceeded to: the untrusted certificate's subject, issuer and validity dates.</figcaption>
</figure>

## Details

### Which addresses are upgraded to HTTPS

Nav0 upgrades the addresses it opens itself: what you type in the address bar, and pages it opens in a tab for you (bookmarks, history, [Command K](/guide/command-k) results, links you open in a new tab, restored tabs).

| You open | Nav0 loads |
| --- | --- |
| `http://example.com` | `https://example.com` |
| `example.com` | `https://example.com` |
| `http://localhost:3000`, `http://127.0.0.1`, `http://[::1]` | Unchanged, over HTTP |
| `localhost:3000`, `0.0.0.0:8080`, `printer.local`, `nas.lan`, `app.test`, `db.internal`, `router.home.arpa` | `http://` + what you typed |
| A link to an `http://` page, clicked inside a page | Not changed by Nav0 |

If the HTTPS version of a site doesn't exist, you get an error page or a certificate warning. Nav0 doesn't fall back to HTTP.

### Certificate warning

| | |
| --- | --- |
| Shown for | Any certificate error on the page itself (the top-level document). |
| Images, scripts, frames | A sub-resource with a bad certificate is blocked silently, as in Chrome. |
| Exception scope | The **host name**. Every port, every tab and every window, normal and private. |
| Exception lifetime | 24 hours from the moment you proceed, or until you quit Nav0. |
| Where it is kept | In memory only. Nothing about the exception is written to disk. |
| Removing an exception early | Quit Nav0. There is no list of exceptions to edit. |

::: info An exception covers the host name, not the certificate
After you proceed to `self-signed.test`, Nav0 accepts **any** certificate from `self-signed.test` until the exception ends, not only the one you saw. Proceed only on networks and hosts you control.
:::

### Error pages

When a page can't load at all, Nav0 shows its own error page with the Chromium error code, a **Reload** button, a **Go Back** button and, for most errors, a numbered **Try This** checklist.

| Chromium error | Page title | Label |
| --- | --- | --- |
| `ERR_INTERNET_DISCONNECTED` (−106), `ERR_ADDRESS_UNREACHABLE` (−109) | No Internet Connection | `NETWORK_OFFLINE` |
| `ERR_NAME_NOT_RESOLVED` (−105) | Site Can't Be Reached | `DNS_LOOKUP_FAILED` |
| `ERR_TIMED_OUT` (−7), `ERR_CONNECTION_TIMED_OUT` (−118) | Connection Timed Out | `CONNECTION_TIMED_OUT` |
| `ERR_CONNECTION_REFUSED` (−102) | Connection Refused | `CONNECTION_REFUSED` |
| `ERR_CONNECTION_CLOSED` (−100), `ERR_CONNECTION_RESET` (−101), `ERR_CONNECTION_FAILED` (−104) | Connection Lost | `CONNECTION_INTERRUPTED` |
| Certificate errors (−200 to −299) | Connection Is Not Private | `CERTIFICATE_UNTRUSTED` |
| Other errors | This Page Can't Be Reached | `UNKNOWN_ERROR` |

A certificate error on a page normally gets the certificate warning above, not an error page. The certificate error page and the "other errors" page have no checklist.

<figure class="guide-shot">
  <img src="/guide/error-dns.webp" alt="The 'Site Can't Be Reached' page for http://no-such-host.test/. Label DNS_LOOKUP_FAILED, heading 'no-such-host.test's server can't be found', the code ERR_NAME_NOT_RESOLVED, Reload and Go Back buttons, and a 'Try This' panel with four numbered steps: check the URL for a typo, check your internet connection, check your DNS settings, disable any VPN or proxy." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>A host name that doesn't resolve: the error code, Reload, Go Back, and a checklist in order of likelihood.</figcaption>
</figure>

## What it doesn't do

- **No HTTPS-only mode.** HTTP pages still load; they are marked "not secure". Nothing asks before you send a form over HTTP.
- **No HTTP fallback.** If `https://` fails for an address Nav0 upgraded, it does not retry over HTTP.
- **No certificate viewer for valid certificates.** The popover shows certificate details only for a certificate that failed its check.
- **No list of exceptions.** You can't see or remove the hosts you proceeded to, except by quitting Nav0.
- **No certificate settings.** Nav0 has no setting to pin a certificate or to add a root certificate.

## Privacy notes

- The HTTPS upgrade, the warning and the error pages run on your device. Nav0 doesn't send the addresses you visit to any checking service.
- Certificate exceptions live in memory and are gone when you quit. Because they are shared by all windows, an exception you make in a [private window](/guide/private-browsing) also applies in normal windows until it ends, and the other way round.

## Verify it yourself

- The HTTPS upgrade and the addresses left on HTTP: [`tab.ts` L318–L337](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L318-L337), [`tab.ts` L2231–L2243](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L2231-L2243) and [`address-input.ts` L35–L68](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/common/address-input.ts#L35-L68)
- Certificate errors, and why sub-resources get no warning: [`tab.ts` L877–L917](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L877-L917)
- What Go Back and Proceed do: [`tab.ts` L926–L976](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L926-L976)
- The 24-hour, per-host, in-memory exception: [`ssl-manager.ts` L4–L33](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/ssl-manager.ts#L4-L33)
- The warning's label and text: [`ssl-warning-page.ts` L40–L56](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/ssl-warning-page.ts#L40-L56)
- Which icon the address field shows: [`browser-manager.ts` L1021–L1073](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/browser-manager.ts#L1021-L1073); the struck-through `https`: [L762–L791](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/browser-manager.ts#L762-L791)
- The popover's states: [`ssl-info.ts` L52–L119](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/ssl-info/ssl-info.ts#L52-L119), and why a valid certificate shows no details: [`tab.ts` L1442–L1472](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L1442-L1472)
- The error pages: [`error-page.ts` L95–L165](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/error-page/error-page.ts#L95-L165)

## FAQ

### Does Nav0 have an HTTPS-only mode?

No. Nav0 opens the addresses you type over HTTPS, but it doesn't upgrade a link inside a page that points to an `http://` address, and the address bar marks a page loaded over plain HTTP as not secure. No setting blocks HTTP pages.

### How long does Proceed trust a site with a bad certificate?

For 24 hours, or until you quit Nav0, whichever comes first. The exception covers the host name on any port and in every window, private windows included. It is kept in memory and never written to disk.

### Why doesn't the lock popover show the certificate of a secure site?

In v0.5.1 Nav0 shows certificate details only for a certificate that failed its check: on the certificate warning, and on the page you proceeded to from it. For a valid certificate the popover shows the protocol and the host.

### Can I open a local development server over plain HTTP?

Yes. For `localhost`, `127.0.0.1`, `0.0.0.0`, `[::1]` and names ending in `.localhost`, `.local`, `.test`, `.lan`, `.internal` or `.home.arpa`, Nav0 adds `http://` rather than `https://` to what you type, so `localhost:3000` or `app.test` opens over HTTP.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
