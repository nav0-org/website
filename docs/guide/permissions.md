---
title: 'Site Permissions — Location, Camera and Pop-ups in Nav0'
description: "How Nav0 handles a site's request for your location, camera, microphone or notifications: the prompt, each answer, saved answers, and pop-ups."
eyebrow: Privacy & Security
tagline: "A strip under the toolbar shows a site's request for your location, camera, microphone or notifications."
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
            "name": "How long does Allow Once last in Nav0?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "It applies to that tab only. Nav0 forgets the answer when the tab navigates to a different origin or closes. While the answer holds, the site can use the permission again in that tab without asking."
            }
          },
          {
            "@type": "Question",
            "name": "Where can I see and change the permissions I saved?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "In Settings › Site Permissions. Every Always Allow and Always Deny answer is listed by site. You can switch it between Allow and Deny, remove it, remove all of a site's answers, or clear them all."
            }
          },
          {
            "@type": "Question",
            "name": "Can a site without HTTPS get camera or location permission in Nav0?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 grants location, camera, microphone and screen-sharing permission only to secure origins: HTTPS sites, plus localhost and 127.0.0.1. For a request from an embedded frame, both the page and the frame must be secure. If such a request from an insecure site reaches the strip, it says \"Insecure site — allow blocked\", and only the deny buttons work."
            }
          },
          {
            "@type": "Question",
            "name": "Do saved permissions expire?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "If a site asks for a permission more than 90 days after it last asked, its Always Allow answer is deleted and you're asked again. Always Deny answers don't expire."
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
        "name": "How to answer and review site permission requests in Nav0",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "When a site asks, the strip shows \"site wants to access permission\". A lock icon means the site is on a secure origin; a warning icon means it isn't."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Click an answer. Esc answers Deny Once, but only while Nav0's tab strip or toolbar has the keyboard focus, not the page."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "To review your saved answers, open Settings (⌘, / Ctrl+,) › Site Permissions. Search by site or permission, switch an answer between Allow and Deny, remove one with ×, remove a site's answers with Remove All, or remove everything with Clear All Permissions (Nav0 asks you to confirm)."
          }
        ]
      }
---

# Site Permissions

When a site asks for something sensitive, such as your location, camera or notifications, Nav0 shows a strip under the toolbar with four answers, and keeps the answers you make permanent in **Settings › Site Permissions**.

::: tip At a glance
- **The prompt:** a strip below the address bar with **Allow Once**, **Always Allow**, **Deny Once** and **Always Deny**.
- **"Once"** answers apply to one tab and end when it leaves the site.
- **"Always"** answers are saved on your device and listed in **Settings › Site Permissions**. An Always Allow expires once the site hasn't asked for that permission for 90 days.
- **HTTPS only** for location, camera, microphone and screen sharing (`localhost` and `127.0.0.1` count as secure).
- **Granted without asking:** full screen, writing to the clipboard, protected (DRM) playback and the Storage Access API.
- **Pop-ups:** three policies in **Settings › Privacy & Security › Pop-up Windows**; Smart allow is the default.
:::

<figure class="guide-shot">
  <img src="/guide/perm-location.webp" alt="The permission strip under the address bar, which shows http://localhost:8000/permissions.html. The strip reads 'http://localhost:8000 wants to access location' with the buttons Allow Once, Always Allow, Deny Once and Always Deny." width="1024" height="140" loading="lazy" decoding="async">
  <figcaption>A page asking for your location. The strip sits between the toolbar and the page.</figcaption>
</figure>

## How to use it

1. When a site asks, the strip shows "*site* wants to access *permission*". A lock icon means the site is on a secure origin; a warning icon means it isn't.
2. Click an answer. <kbd>Esc</kbd> answers **Deny Once**, but only while Nav0's tab strip or toolbar has the keyboard focus, not the page.
3. To review your saved answers, open **Settings** (<kbd>⌘,</kbd> / <kbd>Ctrl+,</kbd>) › **Site Permissions**. Search by site or permission, switch an answer between **Allow** and **Deny**, remove one with **×**, remove a site's answers with **Remove All**, or remove everything with **Clear All Permissions** (Nav0 asks you to confirm).

<figure class="guide-shot">
  <img src="/guide/settings-permissions.webp" alt="Settings › Site Permissions with a search box 'Search by site or permission type…'. One site, http://localhost:8000, is listed with a Remove All button, and two rows: Location set to Deny and Notifications set to Allow, each with an × button. A 'Clear All Permissions' button is below." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Saved answers, grouped by site. Each can be switched between Allow and Deny or removed.</figcaption>
</figure>

## What each answer does

| Answer | In a normal window | In a private window |
| --- | --- | --- |
| **Allow Once** | Allowed in this tab; forgotten when the tab goes to another site or closes. While it holds, repeat requests are allowed without asking. | The same |
| **Always Allow** | Saved for the site, in every normal window. Deleted if the site doesn't ask for it for more than 90 days. | Works like Allow Once. Nothing is saved. |
| **Deny Once** | Denied in this tab; forgotten when the tab goes to another site or closes. | The same |
| **Always Deny** | Saved for the site until you remove it. | Works like Deny Once. Nothing is saved. |

"Site" here means the origin: scheme, host and port. `https://example.com` and `https://www.example.com` are asked about, and saved, separately. A request from an embedded frame is asked about, and saved, under the page in the tab.

In a private window the strip adds "Private mode — not saved", and answers you saved in normal windows are not used.

<figure class="guide-shot">
  <img src="/guide/private-permission.webp" alt="A private window with the lavender Private label. The strip reads 'http://localhost:8000 wants to access location' with the four buttons and the note 'Private mode — not saved'." width="1024" height="140" loading="lazy" decoding="async">
  <figcaption>The same request in a private window.</figcaption>
</figure>

## Details

| | |
| --- | --- |
| Need a secure site | Location, camera and microphone, screen sharing. If such a request from another site reaches the strip, it says "Insecure site — allow blocked" and only the deny buttons work. For a request from an embedded frame, both the page and the frame must be secure. |
| Granted without a prompt | Full screen, writing to the clipboard, protected-content (DRM) playback, and the Storage Access API (which embedded sign-in and captcha widgets use). |
| One prompt at a time | Each tab shows one request at a time; others wait. When you answer, waiting requests that your answer already covers are settled without asking. |
| Camera and microphone together | Camera and microphone requests from the same site that arrive in a tab while its prompt is still waiting are merged into one prompt: "camera and microphone". |
| Flood protection | When a site, in any tab, has made 3 requests within 10 seconds that no earlier answer covered, its next one appears with every button disabled and is denied after 1.5 seconds, as if you had chosen Deny Once. |
| Expiry | Always Allow: deleted on the site's next request if it last asked more than 90 days earlier. Always Deny: never. |
| Notifications | Shown as system notifications, only while the site has permission. Clicking one brings you to its tab; they are removed when the tab closes. |
| macOS camera and microphone | When you allow them, Nav0 also asks macOS if macOS hasn't decided yet. If macOS has refused, the site is refused too. |

### Screen sharing

When a site asks to share your screen and you allow the request, a **Choose What to Share** window lists your screens and windows with a preview of each. Click one and **Share** (or double-click it, or select it and press <kbd>Enter</kbd>). **Cancel** or <kbd>Esc</kbd> refuses. Nav0 shares video only, never system audio.

## Pop-ups

Pop-up rules are in **Settings › Privacy & Security › Pop-up Windows**. A pop-up here is a new tab or window that a page opens, for example with `window.open()`.

| Policy | What it does |
| --- | --- |
| **Block pop-ups** | Refuses a pop-up unless the page or the destination is on **Allowed Sites** (a subdomain counts). |
| **Smart allow** (default) | Lets a page open up to 3 pop-ups within 60 seconds, then refuses more until the 60 seconds have passed. |
| **Allow all pop-ups** | Lets a page open up to 3 pop-ups within 60 seconds, as Smart allow does, and refuses a pop-up when the page or the destination is on **Blocked Sites** (a subdomain counts). |

Where an allowed pop-up opens:

- A pop-up that asks for a tab opens as a **new tab next to the page**. If the tab's own page opened it, the new tab opens in the background; if a pop-up window opened it, the new tab comes to the front.
- A request for a separate window, such as a "Continue with Google" sign-in, opens a **500 × 700 window** without Nav0's tab strip and toolbar, so the sign-in can report back to the page.
- A blank window (`about:blank`) opens as a frameless black window.

## What it doesn't do

- **No per-site page for live permissions.** Allow Once and Deny Once answers aren't listed anywhere; they end when the tab leaves the site.
- **No prompt before opening another app.** Links to `mailto:`, `tel:`, `sms:`, `facetime:`, `webcal:`, `slack:`, `zoommtg:`, `zoomus:`, `msteams:`, `discord:`, `spotify:`, `vscode:`, `obsidian:`, `notion:`, `figma:`, `linear:`, `raycast:` and a few similar schemes are handed to your operating system straight away.
- **No audio in screen sharing.**
- **No default answers per permission type.** You can't set "never ask for notifications" globally; each site asks and you answer.

## Privacy notes

- Saved answers are rows in the `site_permission` table of Nav0's local database: the origin, the permission, the answer and two dates. Answers given in private windows are never written.
- Nothing about your permissions leaves your device.
- When a site asks for your location, Nav0 uses your operating system's location service. If that fails, it falls back to IP-based lookup services; see [Network Requests](/guide/network-requests) for which ones and when.

## Verify it yourself

- What is granted without asking, what needs a secure site, and the limits (3 requests, 10 seconds, 90 days): [`permission-manager.ts` L77–L100](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L77-L100)
- How a request is handled: [`permission-manager.ts` L124–L244](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L124-L244)
- What each answer stores: [`permission-manager.ts` L522–L580](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L522-L580); the queue and merging: [L422–L498](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L422-L498); flood protection: [L584–L605](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L584-L605)
- When "once" answers are forgotten: [`permission-manager.ts` L613–L635](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L613-L635) and [`tab.ts` L1270–L1280](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L1270-L1280)
- Expiry: [`permission-manager.ts` L671–L701](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L671-L701) and [L731–L742](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L731-L742); secure origins: [`permission-manager.ts` L924–L933](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L924-L933); labels: [L943–L998](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L943-L998)
- The strip: [`browser-layout/index.html` L231–L270](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/index.html#L231-L270) and [`permission-prompt.ts` L60–L123](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/permission-prompt.ts#L60-L123)
- Screen sharing and the picker: [`permission-manager.ts` L255–L269 and L342–L397](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L255-L269), [`display-capture-picker/index.ts`](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/display-capture-picker/index.ts); macOS camera and microphone: [L278–L323](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/permission-manager.ts#L278-L323)
- Pop-ups: [`tab.ts` L176–L178, L986–L1108](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L986-L1108)
- Links handed to other apps: [`address-input.ts` L16–L17](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/common/address-input.ts#L16-L17) and [`tab.ts` L511–L518](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L511-L518)

## FAQ

### How long does Allow Once last in Nav0?

It applies to that tab only. Nav0 forgets the answer when the tab navigates to a different origin or closes. While the answer holds, the site can use the permission again in that tab without asking.

### Where can I see and change the permissions I saved?

In Settings › Site Permissions. Every Always Allow and Always Deny answer is listed by site. You can switch it between Allow and Deny, remove it, remove all of a site's answers, or clear them all.

### Can a site without HTTPS get camera or location permission in Nav0?

No. Nav0 grants location, camera, microphone and screen-sharing permission only to secure origins: HTTPS sites, plus `localhost` and `127.0.0.1`. For a request from an embedded frame, both the page and the frame must be secure. If such a request from an insecure site reaches the strip, it says "Insecure site — allow blocked", and only the deny buttons work.

### Do saved permissions expire?

If a site asks for a permission more than 90 days after it last asked, its Always Allow answer is deleted and you're asked again. Always Deny answers don't expire.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
