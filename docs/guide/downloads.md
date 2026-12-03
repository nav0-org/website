---
title: 'Downloads — Pause, Resume After Restart and Storage in Nav0'
description: 'How downloads work in Nav0: where files are saved, pausing, resuming after you quit, the Downloads page and its storage summary, and private windows.'
eyebrow: Your Data
tagline: 'Files go straight to your downloads folder, and an unfinished one can pick up where it stopped after you quit.'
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
            "name": "Can Nav0 resume a download after I quit?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Yes, in normal windows. When you quit, Nav0 pauses every running download, keeps the part already downloaded and records where it stopped. The download then shows as paused on the Downloads page with a Resume button, and Nav0 asks the server to continue from that point."
            }
          },
          {
            "@type": "Question",
            "name": "Does Nav0 ask where to save a file?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Every download goes straight into your downloads folder, or the folder set in Settings › General › Downloads Location. If a file with the same name is already there, the new one gets a number added, such as report (1).pdf."
            }
          },
          {
            "@type": "Question",
            "name": "Does removing a download from the list delete the file?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Remove and Clear All Downloads delete Nav0's record of a finished download, not the file on your disk. Cancelling a download that is still running does discard its unfinished file."
            }
          },
          {
            "@type": "Question",
            "name": "What happens to downloads in a private window?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "A finished file is saved to your downloads folder like any other and stays there. The record of the download is kept only in the private session's memory. When you close the last private tab, or the last private window with File › Close Window in the macOS menu bar, private downloads still running are cancelled and their unfinished files deleted."
            }
          },
          {
            "@type": "Question",
            "name": "Does Nav0 check downloads for malware?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 v0.5.1 does not scan downloads, does not look them up with any online service, and does not warn about file types such as programs or scripts. Your operating system's own protections still apply when you open the file."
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
        "name": "How to manage files on Nav0's Downloads page",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Type in Search downloads… to filter by file name or the address it came from."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Click a category chip (Archive, Document, Image, Video…) to show one type. The chips are built from the downloads on the page."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "On a running download: Pause, Resume, or Cancel (×)."
          },
          {
            "@type": "HowToStep",
            "position": 4,
            "text": "Click a finished download to open its details: File, Type, Size, Source, Downloaded and Path, with Open File, Show in Folder and Close."
          },
          {
            "@type": "HowToStep",
            "position": 5,
            "text": "× on a finished download removes it from the list. Clear All Downloads empties the list."
          }
        ]
      }
---

# Downloads

Nav0 saves downloads straight to your downloads folder, shows progress around the toolbar's download button, lists everything on a Downloads page with pause, resume and a storage summary, and keeps an unfinished download when you quit so you can resume it where it stopped.

::: tip At a glance
- **Open the page:** click the download button in the toolbar, press <kbd>⇧⌘D</kbd> (macOS) or <kbd>Ctrl+Shift+D</kbd> (Windows, Linux), or use **⋮ › Downloads**, or **Go To › Downloads** in the macOS menu bar. It opens in a new tab.
- **Saved to:** your system's downloads folder, or the one in **Settings › General › Downloads Location**. No "Save as" dialog.
- **Pause and resume:** from the page, and across a restart.
- **Private windows:** the file is saved to disk; the record lives in memory only.
- **Leaves your device:** nothing beyond the download itself. No scanning service, no reputation lookup.
:::

<figure class="guide-shot">
  <img src="/guide/downloads.webp" alt="The Downloads page. A search box and Clear All Downloads button, category chips (All, Archive, Audio, Code, Document, Image, Installer, Spreadsheet, Video), and a Storage panel reading '1.7 GB used · 25 files · 3 paused' with a colored bar and a legend: Video & audio 925.5 MB, Installer 575.4 MB, Archive 267.1 MB, Document 8.0 MB, Image 6.2 MB, Other 290.3 KB. Under 'Today · Thursday, December 3', debian-13.2.0-amd64-netinst.iso is downloading at 3%, 11.3 MB / 400 MB, with pause and cancel buttons and a progress bar; two finished files follow." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The Downloads page with one download running. Finished files show their size; the running one shows its percentage, pause and cancel.</figcaption>
</figure>

## How to use it

### While a file downloads

The download button in the toolbar shows what's going on:

- When a download starts, the arrow dips.
- A blue ring around the button fills as the download progresses. With several downloads running, it shows their combined progress. If no running download has a known size, the ring sits at half.
- When the download finishes, a tick shows for two seconds; if it fails, a cross. Cancelling just clears the ring.

<figure class="guide-shot">
  <img src="/guide/download-ring.webp" alt="The toolbar's download button with a short blue arc around its circle, at the right of the address field." width="464" height="90" loading="lazy" decoding="async">
  <figcaption>A download in progress: the blue arc around the button is how far it has got.</figcaption>
</figure>

For screen readers, the button also announces "Download started", "Download complete" or "Download failed", with the file name.

### On the Downloads page

1. Type in **Search downloads…** to filter by file name or the address it came from.
2. Click a category chip (Archive, Document, Image, Video…) to show one type. The chips are built from the downloads on the page.
3. On a running download: **Pause**, **Resume**, or **Cancel** (**×**).
4. Click a finished download to open its details: File, Type, Size, Source, Downloaded and Path, with **Open File**, **Show in Folder** and **Close**.
5. **×** on a finished download removes it from the list. **Clear All Downloads** empties the list.

<figure class="guide-shot">
  <img src="/guide/downloads-active.webp" alt="The Downloads page with the debian ISO download at 13%, 53 MB / 400 MB, and a longer progress bar under its row than in the picture above. The download button in the toolbar has a short blue arc." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>Further along: the row's percentage, its progress bar and the ring on the toolbar button all show how far the download has got.</figcaption>
</figure>

## Details

| | |
| --- | --- |
| Where files go | Your system's downloads folder, or the folder chosen in **Settings › General › Downloads Location** (**Change** / **Reset**). If that folder no longer exists, Nav0 falls back to the system downloads folder. |
| Same name already there | The new file gets a number: `report.pdf` becomes `report (1).pdf`, then `report (2).pdf`. Nothing is overwritten. |
| Asking first | Never. There is no "Save as" dialog and no prompt to open the file. |
| Closing the window | A download carries on when the tab or window it started in closes. It belongs to the normal or private session, not to the window. On Windows and Linux, closing the last window quits Nav0. |
| Quitting | Running downloads are paused, and their progress and resume details are saved. See below. |
| Day groups | "Today", "Yesterday", then the date, each with its file count and total size. |
| Storage panel | Adds up the recorded sizes of the downloads loaded on the page, in six groups: Video & audio, Installer, Archive, Document, Image, Other. Also counts files and paused downloads. |
| Loading | 50 downloads at first; more load as you scroll. The Storage panel and the chips cover only what has loaded. |
| Search | Plain "contains" match on the file name or the download address. |
| PDFs | The **Download PDF** button that appears while you view a PDF saves it through the same path. |

The Storage panel works from the sizes Nav0 recorded, not from your disk: a file you've since moved or deleted still counts until you remove it from the list.

### Resuming after a restart

When you quit with downloads running in normal windows, Nav0:

1. pauses each one,
2. saves how far it got, the chain of addresses it came from and the server's file identifiers (ETag and last-modified date),
3. keeps the part already downloaded by making a hard link to it named `<file>.nav0resume` next to it.

Next time, the download shows as **paused** with **Resume** and **Remove** buttons. Resume puts the partial file back and asks the server for the rest, starting where it stopped. The `.nav0resume` link is removed once the download finishes. **Remove** only deletes the record: the `.nav0resume` file stays in the folder until you delete it yourself.

Making that hard link is best effort. If the download folder is on a drive that can't make hard links, there is no backup copy, and the unfinished part may be lost on quit.

## In a private window

- The **file** is saved to your downloads folder like any other download, and it stays there after the private session ends. Delete it yourself if you don't want it kept.
- The **record** of the download (name, address, size) goes into the private session's in-memory database, never to disk. Only private windows show it, and the toolbar ring of a private download shows only in private windows.
- When you close the last private tab, or the last private window with **File › Close Window** in the macOS menu bar, private downloads still running are **cancelled** and their unfinished files deleted. See [Private Browsing](/guide/private-browsing#when-the-private-session-is-wiped) for more on when the private session ends.

## What it doesn't do

- **No "Save as" dialog** and no per-download choice of folder.
- **No malware scanning, reputation lookups or warnings** for programs, scripts or other risky file types. Your operating system's protections still apply when you open a file.
- **No automatic opening** of downloaded files.
- **No deleting finished files from disk.** For a finished download, Remove and Clear All Downloads delete only Nav0's record.
- **No download speed or time-left estimate.**
- **No confirmation** before Clear All Downloads.

## Privacy notes

- Nav0 contacts nothing on its own when you download: no scanning service, no reputation lookup, no telemetry. The only connection is the download itself.
- Download records (file name, source address, size, where it was saved, status and resume details) are kept in `database.db`, the SQLite file in Nav0's user-data folder, for normal windows. Private windows keep them in memory.
- Download records can be removed by hand, with **Clear Data…** in Settings (by time range), or automatically with **Auto-delete old browsing data** (90 days by default when it's on). See [Clearing Your Data](/guide/clearing-data).

## Verify it yourself

- Where files are saved, the " (n)" naming and that nothing asks first: [`tab.ts` L1110–L1143](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L1110-L1143) and [`utils.ts` L11–L26](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/utils.ts#L11-L26)
- What happens when a download finishes, fails or is cancelled: [`tab.ts` L1221–L1259](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L1221-L1259)
- Pausing on quit and the `.nav0resume` link: [`download-manager.ts` L136–L190](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/download-manager.ts#L136-L190); resuming: [L193–L234](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/download-manager.ts#L193-L234)
- Private downloads cancelled with the private session: [`download-manager.ts` L120–L125](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/download-manager.ts#L120-L125) and [`app-window.ts` L358–L363](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L358-L363)
- The Storage panel: [`downloads/index.ts` L441–L498](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/downloads/index.ts#L441-L498); the toolbar ring: [`browser-manager.ts` L801–L821](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/browser-layout/browser-manager.ts#L801-L821)

## FAQ

### Can Nav0 resume a download after I quit?

Yes, in normal windows. When you quit, Nav0 pauses every running download, keeps the part already downloaded and records where it stopped. The download then shows as paused on the Downloads page with a Resume button, and Nav0 asks the server to continue from that point.

### Does Nav0 ask where to save a file?

No. Every download goes straight into your downloads folder, or the folder set in **Settings › General › Downloads Location**. If a file with the same name is already there, the new one gets a number added, such as `report (1).pdf`.

### Does removing a download from the list delete the file?

No. Remove and Clear All Downloads delete Nav0's record of a finished download, not the file on your disk. Cancelling a download that is still running does discard its unfinished file.

### What happens to downloads in a private window?

A finished file is saved to your downloads folder like any other and stays there. The record of the download is kept only in the private session's memory. When you close the last private tab, or the last private window with **File › Close Window** in the macOS menu bar, private downloads still running are cancelled and their unfinished files deleted.

### Does Nav0 check downloads for malware?

No. Nav0 v0.5.1 does not scan downloads, does not look them up with any online service, and does not warn about file types such as programs or scripts. Your operating system's own protections still apply when you open the file.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
