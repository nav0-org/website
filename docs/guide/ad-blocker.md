---
title: 'Ad Blocker — How Nav0 Blocks Ads and Trackers'
description: "Nav0's built-in blocker cancels requests to 280 ad and tracker domains and 39 URL patterns, then hides ad elements. What it does in v0.5.1, and what it doesn't."
eyebrow: Privacy & Security
tagline: 'A built-in list of ad and tracker domains, URL patterns and page clean-up, on by default.'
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
            "name": "Does the ad blocker work in private windows?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Yes. The request filter runs on both the normal and the private session, and the page clean-up runs in tabs of both kinds of window."
            }
          },
          {
            "@type": "Question",
            "name": "How do I turn the ad blocker off for one site?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Add the site under Settings › Privacy & Security › Ad & Tracker Blocking › Allowed Sites. Requests made by pages on that site or its subdomains are no longer filtered, and no clean-up scripts run there. Reload the page to see the change."
            }
          },
          {
            "@type": "Question",
            "name": "Why do I still see ads on YouTube?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "On YouTube, Spotify, Netflix, Twitch and the other streaming sites in Nav0's list, the URL-pattern check and the page clean-up are switched off so that video and audio play normally. Only the domain list applies there."
            }
          },
          {
            "@type": "Question",
            "name": "Does the ad blocker send anything anywhere?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. The lists are built into Nav0, nothing is downloaded to update them, and Nav0 doesn't count or report what it blocks."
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
        "name": "How to turn off Nav0's ad blocker everywhere or for one site",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "To switch it off everywhere, open Settings (⌘, / Ctrl+,) › Privacy & Security and turn off Ad & Tracker Blocking. Requests stop being filtered at once; pages already open keep their clean-up until you reload them."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "To switch it off for one site, type the site under Allowed Sites (for example example.com) and click Add Site. It also covers the site's subdomains. Reload the page."
          }
        ]
      }
---

# Ad Blocker

Nav0's ad blocker is a fixed list built into the browser: it cancels third-party requests to 280 ad and tracking domains or to addresses that match 39 ad-related patterns, and then cleans ad elements out of the page.

::: tip At a glance
- **On by default,** in normal and private windows.
- **Where:** **Settings › Privacy & Security › Ad & Tracker Blocking**.
- **Blocks:** third-party requests to 280 listed domains and their subdomains, and third-party requests whose address matches one of 39 patterns.
- **Per site:** add a site to **Allowed Sites** to switch the blocker off there.
- **Leaves your device:** nothing. No list downloads, no counters.
:::

## How to use it

There's nothing to set up: the blocker is on when you install Nav0.

1. To switch it off everywhere, open **Settings** (<kbd>⌘,</kbd> / <kbd>Ctrl+,</kbd>) › **Privacy & Security** and turn off **Ad & Tracker Blocking**. Requests stop being filtered at once; pages already open keep their clean-up until you reload them.
2. To switch it off for one site, type the site under **Allowed Sites** (for example `example.com`) and click **Add Site**. It also covers the site's subdomains. Reload the page.

## How it works

### 1. Requests

Every request made in a normal or private window goes through Nav0's request filter. It decides in this order:

1. **Captcha and bot checks are never blocked.** Any address containing `hcaptcha.com`, `recaptcha`, `challenges.cloudflare.com`, `arkoselabs.com`, `funcaptcha.com` or `geetest.com` goes through.
2. **Allowed Sites.** If the frame making the request (or, without a frame, the referrer) is on an allowed site or its subdomain, the request goes through.
3. **Pages you open and first-party requests are never blocked.** The page loaded in the tab goes through, and so does anything from the same site as the frame that asked for it.
4. **Domain list.** A request to one of the 280 listed domains, or a subdomain of one, is cancelled.
5. **Streaming sites stop here.** On YouTube, youtu.be, youtube-nocookie.com, Spotify, Netflix, Hulu, Disney+, Twitch, Vimeo, Dailymotion, Crunchyroll, Prime Video, Peacock, Apple Music and Apple TV, the next step is skipped.
6. **URL patterns.** A request whose address matches one of 39 patterns is cancelled. Examples: `/ads/`, `/advert`, `/banner/`, `/sponsor`, `/pixel/`, `/tracking/`, `/beacon/`, `?ad_`, `/pagead/`, `/vast/`, `/vpaid/`, `/preroll`, `/ima3/`.

The domain list covers ad networks and exchanges, analytics and tracking services, data-management platforms, retargeting, content-recommendation widgets, social widgets, video-ad networks, affiliate tracking and pop-under networks. Examples: `doubleclick.net`, `googlesyndication.com`, `google-analytics.com`, `amazon-adsystem.com`, `scorecardresearch.com`, `taboola.com`, `outbrain.com`, `criteo.com`, `hotjar.com`, `mixpanel.com`.

Some domains are left off on purpose, with the reason noted in the source: `googletagmanager.com` (some sites load their configuration through it), `facebook.net` and `connect.facebook.net` ("Login with Facebook"), `onesignal.com` (push notifications) and `cdn.cookielaw.org` (sites that need it to start).

### 2. Page clean-up

In each tab, unless the page is on an allowed site, a streaming site, a `Nav0://` page or a `file://` page, Nav0 adds two scripts to the page:

- **When a page starts loading:** a stand-in for Google's IMA video-ad library, so players that use it skip their ads; a hook on video playback that pauses and mutes videos that look like ads (an ad-like address, or inside an ad-like container), except videos served from the page's own host; and a check that drops scripts a page creates from 12 ad-serving hosts, such as `securepubads.g.doubleclick.net` and `cdn.taboola.com`, and points frames it creates from those hosts, or from six more ad networks such as `adnxs.com`, at a blank page.
- **When the page's content is ready:** a style sheet that hides common ad elements, a watcher that hides ads and ad videos the page adds later, and, for about 30 seconds, a check once a second for full-screen overlays (z-index above 999999, wider than 40% and taller than 25% of the window). It hides those unless they look like a cookie, consent, login, sign-up or paywall dialog.

## Details

| | |
| --- | --- |
| Domains | **280**, each matched exactly or as a parent domain (`doubleclick.net` also blocks `ad.doubleclick.net`) |
| URL patterns | **39** regular expressions, tested against the whole address, third-party requests only |
| Page-script hosts | **12** for scripts; frames: those 12 and 6 more |
| "Same site" | The last two parts of the host name, or the last three for 24 known two-part endings such as `co.uk`. The same rule as [Cookies](/guide/cookies). |
| Private windows | Same filter, same clean-up |
| Updates | Only with a new Nav0 version |
| Switching off | Network filter: at once. Page clean-up: from the next page load. |

## What it doesn't do

- **No blocking of first-party ads.** Ads served from the site's own domain, or its subdomains, are never blocked by the request filter.
- **No blocking of pages you open.** Typing or clicking through to a listed domain loads it.
- **No counter or badge.** Nav0 doesn't show or record how much it blocked.
- **No custom rules or element picker.** The only per-site control is **Allowed Sites**.
- **Little on streaming sites.** Only the domain list applies there; the patterns and page clean-up are off.
- **No guarantee against detection.** The clean-up scripts run inside the page, so a page can see that functions such as `document.createElement` and `HTMLMediaElement.prototype.play` have been replaced.

## Privacy notes

- Everything is local. The lists are compiled into Nav0, nothing is fetched to update them, and blocked requests are not logged or reported.
- Cookies are handled separately; see [Cookies](/guide/cookies).

## Verify it yourself

- The request filter and its order: [`settings-enforcer.ts` L381–L499](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/settings/settings-enforcer.ts#L381-L499)
- Captcha markers: [`ad-block-lists.ts` L19–L26](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/ad-blocker/ad-block-lists.ts#L19-L26); domains, with the notes on what was removed: [L42–L381](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/ad-blocker/ad-block-lists.ts#L42-L381); URL patterns: [L384–L424](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/ad-blocker/ad-block-lists.ts#L384-L424)
- The page scripts: [`ad-block-lists.ts` L427](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/ad-blocker/ad-block-lists.ts#L427) (style sheet), [L697](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/ad-blocker/ad-block-lists.ts#L697) (on load), [L1060](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/ad-blocker/ad-block-lists.ts#L1060) (on content ready)
- When the page scripts are added, and when not: [`tab.ts` L1282–L1338](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L1282-L1338)
- The streaming sites: [`app-constants.ts` L335–L351](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/constants/app-constants.ts#L335-L351)

## FAQ

### Does the ad blocker work in private windows?

Yes. The request filter runs on both the normal and the private session, and the page clean-up runs in tabs of both kinds of window.

### How do I turn the ad blocker off for one site?

Add the site under Settings › Privacy & Security › Ad & Tracker Blocking › Allowed Sites. Requests made by pages on that site or its subdomains are no longer filtered, and no clean-up scripts run there. Reload the page to see the change.

### Why do I still see ads on YouTube?

On YouTube, Spotify, Netflix, Twitch and the other streaming sites in Nav0's list, the URL-pattern check and the page clean-up are switched off so that video and audio play normally. Only the domain list applies there.

### Does the ad blocker send anything anywhere?

No. The lists are built into Nav0, nothing is downloaded to update them, and Nav0 doesn't count or report what it blocks.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
