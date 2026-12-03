---
title: 'Bookmarks — Reading Queue and Reference Lists in Nav0'
description: 'Nav0 keeps bookmarks in two lists, Reading Queue and Reference, set from one toolbar button. They are stored on your device only: no account, no sync.'
eyebrow: Your Data
tagline: 'Two lists instead of folders: pages to read later, and pages to keep.'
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
            "name": "What is the difference between Reading Queue and Reference?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "They are two lists of the same kind of bookmark. Reference is for pages you want to keep; Reading Queue is for pages you mean to read. The toolbar button saves to Reference first and moves a page to the Reading Queue on the second click. On the Bookmarks page you can move any bookmark between the two."
            }
          },
          {
            "@type": "Question",
            "name": "Can I use folders or tags?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 v0.5.1 has no folders, tags or notes. Each bookmark is in one of the two lists, and the Bookmarks page groups them by a site category that Nav0 works out from the address."
            }
          },
          {
            "@type": "Question",
            "name": "Can I import or export bookmarks?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Not in v0.5.1. There is no import from another browser and no export file. Bookmarks are stored in a SQLite database in Nav0's folder on your device."
            }
          },
          {
            "@type": "Question",
            "name": "Are bookmarks synced or uploaded anywhere?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 has no accounts and no sync. Bookmarks stay in the local database on the device where you saved them."
            }
          },
          {
            "@type": "Question",
            "name": "What happens to a bookmark I save in a private window?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "It goes into the private session's in-memory database, not your normal bookmarks, and it is gone when the private session ends, for example when you close the last private tab or quit Nav0. Private windows don't show your normal bookmarks either."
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
        "name": "How to use Nav0's Bookmarks page",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Open it with ⇧⌘B / Ctrl+Shift+B. It opens on the Reading Queue."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Switch lists with Reading Queue / Reference. Each shows how many bookmarks it holds (while you search, how many match)."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Type in Search bookmarks… to filter by title or address (300 ms after you stop typing)."
          },
          {
            "@type": "HowToStep",
            "position": 4,
            "text": "Click a category chip to show only that category. Click it again, or All, to clear the filter. One category at a time."
          },
          {
            "@type": "HowToStep",
            "position": 5,
            "text": "Click a bookmark to open it in a new tab."
          },
          {
            "@type": "HowToStep",
            "position": 6,
            "text": "Use the buttons at the end of a row: Move to Reference / Move to Queue, or Remove (×)."
          }
        ]
      }
---

# Bookmarks

Nav0 keeps bookmarks on your device only, in two lists instead of folders: **Reference** for pages you want to keep and **Reading Queue** for pages you mean to read, with one toolbar button that moves a page through them.

::: tip At a glance
- **Save a page:** the bookmark button at the right of the address field. Click again to move it to the Reading Queue, a third time to remove it.
- **Open the list:** <kbd>⇧⌘B</kbd> (macOS) or <kbd>Ctrl+Shift+B</kbd> (Windows, Linux), **⋮ › Bookmarks**, or **Go To › Bookmarks** in the macOS menu bar. It opens in a new tab.
- **Find one fast:** [Command K](/guide/command-k) searches both lists.
- **Leaves your device:** nothing. No account, no sync.
:::

<figure class="guide-shot">
  <img src="/guide/bookmarks.webp" alt="The Bookmarks page. A search box sits next to a two-part switch, 'Reading Queue 10' (selected) and 'Reference 35', and a Clear All Bookmarks button. Category chips read All, Dev, Media, Other and Social. The Reading Queue list, '10 saved', shows rows such as 'Why I still self-host my email' (Nov 29, Other), 'A philosophy of software design — talk' on youtube.com (Nov 20, Media) and 'Awesome Electron' on github.com (Jul 8, Dev)." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The Reading Queue: each row shows the date it was saved, the page title, its address and a category. The counts on the switch cover both lists.</figcaption>
</figure>

## How to use it

### The toolbar button

The button sits at the right end of the address field and has three states. Each click moves the page to the next one.

| State | Button (tooltip) | Clicking it |
| --- | --- | --- |
| Not saved | Bookmark outline ("Bookmark this page") | Saves the page to **Reference**. |
| In Reference | Bookmark with a tick, highlighted ("Add to reading list") | Moves it to the **Reading Queue**. |
| In Reading Queue | Open book with a tick, highlighted ("Remove from reading list") | **Removes** the bookmark. |

<figure class="guide-shot">
  <img src="/guide/bookmark-button-states.webp" alt="Three crops of the address field on the same page. In the first the bookmark button is an outline; in the second it is a blue bookmark with a tick on a light-blue background; in the third it is a blue open book with a tick on a light-blue background." width="624" height="148" loading="lazy" decoding="async">
  <figcaption>The three states, top to bottom: not saved, in Reference, in the Reading Queue.</figcaption>
</figure>

The button is hidden on Nav0's own pages (New Tab, Settings, History and the rest) and on blank tabs, which can't be bookmarked. The bookmark's title is the page's title at the moment you save it.

::: info From the toolbar, removing goes through the Reading Queue
A page in Reference can't be removed from the toolbar in one click: the first click moves it to the Reading Queue, the second removes it. To delete a Reference bookmark directly, use **×** on the Bookmarks page.
:::

### The Bookmarks page

1. Open it with <kbd>⇧⌘B</kbd> / <kbd>Ctrl+Shift+B</kbd>. It opens on the **Reading Queue**.
2. Switch lists with **Reading Queue** / **Reference**. Each shows how many bookmarks it holds (while you search, how many match).
3. Type in **Search bookmarks…** to filter by title or address (300 ms after you stop typing).
4. Click a category chip to show only that category. Click it again, or **All**, to clear the filter. One category at a time.
5. Click a bookmark to open it in a new tab.
6. Use the buttons at the end of a row: **Move to Reference** / **Move to Queue**, or **Remove** (**×**).

## Details

| | |
| --- | --- |
| Lists | Reading Queue and Reference. Every bookmark is in exactly one. |
| What's stored | The address, the title, the date saved and the list. |
| Matching a page | Exact address. `https://example.com/page` and `https://example.com/page#top` are different bookmarks, and so are `http://` and `https://`. |
| Order | Newest saved first. There is no other sort order. |
| Categories | Worked out from the address with Nav0's built-in site list: the host without `www.`, or its parent domain one level up. Anything else is **Other**. The chips list only the categories present in the current list. |
| Search | Plain "contains" match on title or address, within the current list. |
| Clear All Bookmarks | Deletes **both** lists at once, with no confirmation and no undo. |
| Icons | Site icons come from Nav0's local favicon cache, or a letter tile. The page can't load images from the web. |

## In a private window

Bookmarks you save in a private window go into the private session's **in-memory** database. They don't appear in your normal bookmarks, they're never written to disk, and they're gone when the private session ends, for example when you close the last private tab or quit Nav0. In a private window, the Bookmarks page and Command K show only that session's bookmarks. See [Private Browsing](/guide/private-browsing#when-the-private-session-is-wiped).

## What it doesn't do

- **No folders, tags or notes.** Two lists and an automatic category are all there is.
- **No renaming.** A bookmark keeps the title the page had when you saved it.
- **No bookmarks bar.**
- **No import or export**, from or to another browser or a file.
- **No sync** between devices, and no account.
- **No keyboard shortcut** to bookmark the current page. <kbd>⇧⌘B</kbd> / <kbd>Ctrl+Shift+B</kbd> opens the Bookmarks page.

## Privacy notes

- Bookmarks are stored in `database.db`, a SQLite file in Nav0's user-data folder on your device. Nothing is uploaded: Nav0 has no sync service and no telemetry.
- The categories are looked up in a list built into Nav0. No address is sent anywhere to classify it.
- The Bookmarks page's Content Security Policy only allows images from Nav0 itself and `data:` URLs, so listing your bookmarks can't contact the sites in it.
- Clearing browsing data in Settings never touches bookmarks. Only **Remove** and **Clear All Bookmarks** delete them.

## Verify it yourself

- The three button states: [`browser-manager.ts` L197–L226](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/browser-manager.ts#L197-L226) and [L630–L658](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/browser-manager.ts#L630-L658); their tooltips: [`browser-layout/index.html` L146–L169](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/index.html#L146-L169)
- Exact-address matching and the private-window database: [`bookmark-manager.ts` L10–L14 and L214–L222](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/bookmark-manager.ts#L214-L222)
- Clear All Bookmarks: [`bookmarks/index.ts` L169–L175](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/bookmarks/index.ts#L169-L175) and [`bookmark-manager.ts` L205–L212](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/bookmark-manager.ts#L205-L212)
- The category lookup: [`bookmarks/index.ts` L14–L27](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/bookmarks/index.ts#L14-L27)

## FAQ

### What is the difference between Reading Queue and Reference?

They are two lists of the same kind of bookmark. Reference is for pages you want to keep; Reading Queue is for pages you mean to read. The toolbar button saves to Reference first and moves a page to the Reading Queue on the second click. On the Bookmarks page you can move any bookmark between the two.

### Can I use folders or tags?

No. Nav0 v0.5.1 has no folders, tags or notes. Each bookmark is in one of the two lists, and the Bookmarks page groups them by a site category that Nav0 works out from the address.

### Can I import or export bookmarks?

Not in v0.5.1. There is no import from another browser and no export file. Bookmarks are stored in a SQLite database in Nav0's folder on your device.

### Are bookmarks synced or uploaded anywhere?

No. Nav0 has no accounts and no sync. Bookmarks stay in the local database on the device where you saved them.

### What happens to a bookmark I save in a private window?

It goes into the private session's in-memory database, not your normal bookmarks, and it is gone when the private session ends, for example when you close the last private tab or quit Nav0. Private windows don't show your normal bookmarks either.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
