---
title: 'Reader Mode — Read Articles Without the Clutter in Nav0'
description: "Nav0's reader mode uses Mozilla's Readability to show an article's text and images in a plain serif layout: which pages qualify, how it looks, its limits."
eyebrow: Reading & Page Tools
tagline: 'The article, its title and byline, in one quiet column. Nothing else from the page.'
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
            "name": "Why is there no reader mode button on this page?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Nav0 only shows the button when Mozilla's Readability judges the page to be an article, and it checks once, about a second after the page's address changes. Pages without a long enough block of text, Nav0's own pages, and pages that put their article on screen later than that get no button. Reloading the page checks it again."
            }
          },
          {
            "@type": "Question",
            "name": "Does reader mode send the page anywhere?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Readability is bundled with Nav0 and runs inside the page on your device. The article is extracted from the page you already loaded, and no service is contacted."
            }
          },
          {
            "@type": "Question",
            "name": "Does reader mode block trackers?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Reader mode hides the page's layout and draws the article on top, but the page underneath stays loaded and its scripts keep running. Blocking is done by Nav0's ad and tracker blocker, which works the same with reader mode on or off."
            }
          },
          {
            "@type": "Question",
            "name": "Can I change the font, text size or colors?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Not in v0.5.1. Reader mode has one layout: a serif font in a column up to 680 pixels wide, light or dark to match your operating system. Page zoom still works to make it larger or smaller."
            }
          },
          {
            "@type": "Question",
            "name": "Is there a keyboard shortcut for reader mode?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Use the reader mode button in the address field, or View › Toggle Reader Mode in the macOS menu bar."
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
        "name": "How to use reader mode in Nav0",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Open an article. If Nav0 judges it readable, the reader mode button (an open book) appears in the address field, next to the bookmark button."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Click it. The page is replaced by the reader view, scrolled to the top, and the button turns blue (\"Exit reader mode\")."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Click the button again to go back. You return to where you were scrolled on the original page."
          }
        ]
      }
---

# Reader Mode

On pages that look like articles, Nav0 offers a reader mode button that redraws the page as just the article (title, byline, text and images) in a plain serif column, light or dark to match your system.

::: tip At a glance
- **Turn it on:** the open-book button at the right of the address field ("Reader mode"), or **View › Toggle Reader Mode** in the macOS menu bar. No keyboard shortcut, and no entry in the ⋮ menu.
- **Shows up on:** pages Mozilla's Readability judges to be articles.
- **Turn it off:** click the button again ("Exit reader mode"), or go to another page.
- **Leaves your device:** nothing. Readability is built into Nav0 and runs locally.
:::

<figure class="guide-shot">
  <img src="/guide/reader-mode.webp" alt="Wikipedia's 'Web browser' article in reader mode on an off-white background. A large serif title 'Web browser' is followed by a grey line reading 'Contributors to Wikimedia projects • Wikimedia Foundation, Inc. • November 2, 2001', a small padlock icon, the line 'From Wikipedia, the free encyclopedia', and the first paragraph in serif text with blue links beside a screenshot of a browser. The reader mode button in the address field is highlighted." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>A Wikipedia article in reader mode: title, then byline, site name and date, then the text. Small images from the page can come along, like the padlock icon here.</figcaption>
</figure>

## How to use it

1. Open an article. If Nav0 judges it readable, the reader mode button (an open book) appears in the address field, next to the bookmark button.
2. Click it. The page is replaced by the reader view, scrolled to the top, and the button turns blue ("Exit reader mode").
3. Click the button again to go back. You return to where you were scrolled on the original page.

On macOS, **View › Toggle Reader Mode** in the menu bar does the same for the current tab, on pages that qualify.

## Details

| | |
| --- | --- |
| Engine | Mozilla's Readability 0.6.0, bundled in Nav0. |
| Which pages qualify | Readability's "probably readerable" test: it scores the page's visible paragraphs and other text blocks of **140** characters or more, and Nav0 requires a score above **60** (Readability's own default is 20). Nav0's own pages never qualify. |
| When it's checked | Once, **1 second** after the page's address changes (a new page, or an address change inside the page). |
| What's shown | Title; then byline, site name and publication date where the page provides them; then the article body as Readability extracts it. |
| Layout | A column up to **680 px** wide. Georgia (or another serif) at **19 px**, line height 1.7; title at 32 px; headings in your system font. Below 720 px of window width: 17 px text and a 26 px title. |
| Colors | Off-white background with dark text, or dark navy with light text when your operating system is in dark mode. |
| Leaving | The button, the menu item, going to another page, or an address change inside the page all leave reader mode. |
| Settings | None. |

::: info Clicking a link to a spot on the same page leaves reader mode
An address change inside the page counts as a new page. Clicking a footnote or a table-of-contents link (`#…`) in the reader view takes you out of reader mode, back to the original page.
:::

### When the button doesn't appear

- **The page isn't article-shaped.** Home pages, search results, web apps and short pages usually fail the test.
- **The article arrived late.** Nav0 checks once, a second after the address changes. A page that puts its text on screen after that gets no button. Reload it to have it checked again.
- **It's one of Nav0's own pages**, such as New Tab or Settings.

## How it works

Reader mode works inside the page you've loaded:

1. Readability reads a copy of the page and returns the article.
2. Nav0 hides the page's own content and adds the reader view on top of it, with its own styles.
3. Turning reader mode off removes the reader view and shows the page's content again. The article is kept for that page, so turning it on again doesn't extract it a second time.

The title, byline and site name are inserted as plain text, never as markup. The article body is HTML that Readability rebuilt from the page's own content.

## What it doesn't do

- **No font, size, width or color settings.** Use page zoom (**⋮ › Zoom**) to make the text bigger or smaller.
- **No keyboard shortcut.**
- **No "always use reader mode" for a site.** You turn it on each time.
- **No saving for offline** and no read-aloud.
- **It doesn't stop the page.** The original page stays loaded underneath, its scripts keep running, and images in the article load from the same addresses the page used.

## Privacy notes

- Readability is bundled with Nav0. Nothing is sent to any service to extract or format the article.
- Reader mode is not a privacy filter. It hides the page; it doesn't unload it. Trackers on the page are handled by the [Ad Blocker](/guide/ad-blocker), which works the same with reader mode on or off.
- Reader mode works the same in private windows, and keeps nothing after you leave the page.

## Verify it yourself

- The eligibility test (minimum score 60, 140 characters) and the extraction: [`reader-mode-manager.ts` L34–L70](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/reader-mode-manager.ts#L34-L70)
- How the reader view is put in and taken out, text inserted as text: [`reader-mode-manager.ts` L72–L157](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/reader-mode-manager.ts#L72-L157)
- The layout and the light and dark colors: [`reader-mode-manager.ts` L159–L376](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/reader-mode-manager.ts#L159-L376)
- The one check, 1 second after an address change, and leaving on any address change: [`tab.ts` L2075–L2109](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L2075-L2109) and [L1359–L1383](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L1359-L1383)
- The button's two tooltips: [`browser-manager.ts` L660–L674](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/browser-manager.ts#L660-L674); the menu item, with no shortcut: [`app-menu-manager.ts` L350–L361](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-menu-manager.ts#L350-L361)

## FAQ

### Why is there no reader mode button on this page?

Nav0 only shows the button when Mozilla's Readability judges the page to be an article, and it checks once, about a second after the page's address changes. Pages without a long enough block of text, Nav0's own pages, and pages that put their article on screen later than that get no button. Reloading the page checks it again.

### Does reader mode send the page anywhere?

No. Readability is bundled with Nav0 and runs inside the page on your device. The article is extracted from the page you already loaded, and no service is contacted.

### Does reader mode block trackers?

No. Reader mode hides the page's layout and draws the article on top, but the page underneath stays loaded and its scripts keep running. Blocking is done by Nav0's ad and tracker blocker, which works the same with reader mode on or off.

### Can I change the font, text size or colors?

Not in v0.5.1. Reader mode has one layout: a serif font in a column up to 680 pixels wide, light or dark to match your operating system. Page zoom still works to make it larger or smaller.

### Is there a keyboard shortcut for reader mode?

No. Use the reader mode button in the address field, or **View › Toggle Reader Mode** in the macOS menu bar.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
