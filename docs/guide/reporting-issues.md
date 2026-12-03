---
title: "Reporting Issues — What Nav0's In-App Report Sends and Where"
description: 'How to report a bug from inside Nav0, exactly what the report sends (your text, up to 3 images, five lines of system info) and where it is published.'
eyebrow: Transparency
tagline: 'Report a bug from inside Nav0, and know exactly what leaves your device and where it ends up.'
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
            "name": "Is my report public?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Yes. It becomes a public issue in the nav0-org/nav0-browser repository on GitHub, and attached images are added to that repository's issue-attachments folder. Everything you type, including the optional Reported by field, is public."
            }
          },
          {
            "@type": "Question",
            "name": "Do I need a GitHub account to report an issue?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. A service run by the Nav0 project posts the report, and the issue is opened under the maintainer's GitHub account, not yours. To reply on the issue or follow it, you need a GitHub account."
            }
          },
          {
            "@type": "Question",
            "name": "What system information does the report include?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Five lines: the Nav0 version, whether it is an installed or a development build, the operating system family (darwin, win32 or linux), and the Electron and Chromium versions. It includes no page addresses, tabs, history or settings. The form shows the exact text before you submit."
            }
          },
          {
            "@type": "Question",
            "name": "Are my screenshots changed before they are sent?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Yes. Each image is redrawn and saved again as a JPEG, scaled so that its longer side is at most 1280 pixels. Metadata in the original file, such as camera or location data, isn't carried over. Anything visible in the image is published."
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
        "name": "How to report an issue from inside Nav0",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Open the form from ⋮ › Help › Report an Issue, the About page, or, on macOS, Help and More › Report an Issue in the menu bar. It opens over the current page with the cursor in Title."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Fill in Title (required, up to 200 characters) and pick a Type: Bug Report, Feature Request or Other."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Write the Description (required)."
          },
          {
            "@type": "HowToStep",
            "position": 4,
            "text": "Reported by is optional, up to 200 characters. Leave it empty to stay anonymous; whatever you put there is published."
          },
          {
            "@type": "HowToStep",
            "position": 5,
            "text": "To add images, click Click to attach images and choose up to 3 (PNG, JPEG, GIF or WebP, at most 5 MB each). Click the × on a preview to remove it."
          },
          {
            "@type": "HowToStep",
            "position": 6,
            "text": "Read the System info (auto-attached) box. It is exactly what will be added to your report."
          },
          {
            "@type": "HowToStep",
            "position": 7,
            "text": "Press Submit. The button reads Submitting… while the report is sent."
          }
        ]
      }
---

# Reporting Issues

**Report an Issue** sends your title, description, up to three images and five lines of system information to a service run by the Nav0 project, which publishes them as a public issue on GitHub.

::: tip At a glance
- **Open it:** **⋮ › Help › Report an Issue**, the **Report an Issue** row on the About page, or **Help and More › Report an Issue** in the macOS menu bar.
- **Sends:** what you type, up to 3 images with their file names, and the system info shown in the form. Nothing else.
- **Published:** as a public issue in [nav0-org/nav0-browser](https://github.com/nav0-org/nav0-browser/issues). Images go into the public repository too.
- **GitHub account:** not needed. The issue is opened under the maintainer's account.
- **Sent when:** only when you press **Submit**. Nav0 sends no automatic or crash reports.
:::

<figure class="guide-shot">
  <img src="/guide/issue-report.webp" alt="The 'Report an Issue' dialog over the Bookmarks page. Fields: Title ('Brief summary of the issue'), Type set to 'Bug Report', Description ('Describe the issue or suggestion in detail…'), 'Reported by (optional)' ('Your name, email, or GitHub handle'), an Attachments area reading 'Click to attach images (0/3)', and the top of 'System info (auto-attached)'. Cancel and Submit buttons at the bottom." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The report form. The System info box is partly visible at the bottom of the scrolling area.</figcaption>
</figure>

## How to use it

1. Open the form from **⋮ › Help › Report an Issue**, the About page, or, on macOS, **Help and More › Report an Issue** in the menu bar. It opens over the current page with the cursor in **Title**.
2. Fill in **Title** (required, up to 200 characters) and pick a **Type**: **Bug Report**, **Feature Request** or **Other**.
3. Write the **Description** (required).
4. **Reported by** is optional, up to 200 characters. Leave it empty to stay anonymous; whatever you put there is published.
5. To add images, click **Click to attach images** and choose up to 3 (PNG, JPEG, GIF or WebP, at most 5 MB each). Click the **×** on a preview to remove it.
6. Read the **System info (auto-attached)** box. It is exactly what will be added to your report.
7. Press **Submit**. The button reads **Submitting…** while the report is sent.

When it works, the form clears and shows **Issue submitted successfully!** with **View on GitHub**, which opens the new issue in a tab, and **Copy URL**. If the service doesn't return the issue's address, the message reads **Issue submitted successfully! Thank you for your feedback.** with no link. If something goes wrong, your text stays in the form so you can try again:

| Message | What happened |
| --- | --- |
| Please enter a title. / Please enter a description. | A required field is empty. |
| "*name*" is not an image file. | The file isn't an image. |
| "*name*" exceeds 5MB size limit. | The image is larger than 5 MB. |
| Maximum 3 attachments allowed. | You already have 3 images. |
| Failed to submit: … | The service answered with an error; its message follows the colon. |
| Network error. Please check your connection and try again. | The request got no answer. |

::: info Closing the form discards it
**Cancel**, <kbd>Esc</kbd> and a click outside the dialog all close the form and clear it, attachments included. The form also starts empty each time it opens. Write long reports somewhere else first.
:::

## Details

### What is sent and what is published

| You fill in | Sent as | Shows up on GitHub as |
| --- | --- | --- |
| Title and Type | `[Bug Report] Your title` (or `[Feature Request]`, `[Other]`) | The issue title |
| Type | `**Type:** Bug Report` | The first line of the issue |
| Reported by | `**Reported By:** …`, only if you filled it in | A line under the type |
| Description | `**Description:**` followed by your text | The body |
| System info | A code block under `**System Info:**` | Below the description |
| Images | Up to 3 JPEGs | Files in the repository's `issue-attachments` folder |

Every report ends with the line *Submitted from Nav0 Browser in-app issue reporter*.

The system info for v0.5.1 installed on Linux reads:

```
Nav0 Version: 0.5.1
Build Mode: Installed
Platform: linux
Electron: 41.0.0
Chrome: 146.0.7680.65
```

**Platform** is `darwin` on macOS, `win32` on Windows and `linux` on Linux. **Build Mode** is `Development` for a copy run from source.

### What happens to images

- Each image is drawn onto a canvas and saved as a new JPEG at quality 0.8. If either side is longer than 1280 pixels, it's scaled down so the longer side is 1280.
- Because the image is redrawn, metadata in the original file (camera, location, editing software) isn't sent.
- The file name is sent with its extension changed to `.jpg`. The images published so far are stored under names like `1778542909053-001.jpg` and `1778542910271-002.jpg`.
- On GitHub the images are committed to the public repository, so they stay in its history. The commits so far are by the maintainer's account.

### Where the report goes

1. Nav0 sends the report as one HTTPS request to a Cloudflare Worker (a small web service hosted by Cloudflare) run by the Nav0 project. Its address is in the source: [`issue-report.ts` L4](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/issue-report/issue-report.ts#L4).
2. The request carries the title, the body and the images, plus a key built into Nav0 when the release is made. The key is the same in every copy and doesn't identify you.
3. The service opens the issue on GitHub and stores the images in the repository.

The service's own code isn't part of the browser repository, so what it logs or keeps can't be checked from the source. This page describes the request Nav0 sends and the issues that appear on GitHub.

The request goes through the window's own network session, so it takes the same route as the pages in that window, through the same proxy if there is one.

## What it doesn't do

- **No automatic reports.** Nav0 has no crash reporter and no telemetry. A report is sent only when you press **Submit**.
- **No hidden attachments.** The page you're on, your tabs, history, bookmarks, settings and cookies aren't added. What the form shows is what is sent.
- **No screen capture.** Nav0 doesn't take a screenshot for you; attach images yourself.
- **No drag and drop or paste.** Images can only be added with the file picker.
- **No drafts, and no changes after sending.** Nav0 can't edit or withdraw a report once it's sent; the issue lives on GitHub.
- **No replies in the app.** Follow the issue on GitHub to see answers.

## Privacy notes

- **Everything you type is public**, including **Reported by**. Leave out anything you wouldn't post publicly.
- **Check your images.** Metadata is removed, but anything visible in a screenshot (addresses, names, open tabs) is published.
- **Cloudflare sees the request:** your IP address and the browser's user-agent string, as with any web request. What the service logs isn't public.
- The report isn't linked to you unless you write your name or handle in it. The issue is opened under the maintainer's GitHub account.

## Verify it yourself

- The form, its limits (3 images, 5 MB, 1280 pixels, quality 0.8) and the service address: [`issue-report.ts` L4–L83](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/issue-report/issue-report.ts#L4-L83)
- The five lines of system info: [`issue-report.ts` L85–L112](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/issue-report/issue-report.ts#L85-L112)
- How images are redrawn as JPEG, and the file checks: [`issue-report.ts` L213–L271](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/issue-report/issue-report.ts#L213-L271)
- The report's title and body, the request, and the messages: [`issue-report.ts` L308–L387](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/issue-report/issue-report.ts#L308-L387)
- Cancel, <kbd>Esc</kbd> and a click outside clear the form: [`issue-report.ts` L418–L441](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/issue-report/issue-report.ts#L418-L441)
- The key is read at build time: [`webpack.renderer.config.ts` L20](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/webpack.renderer.config.ts#L20)
- The entry points: [`app-menu-manager.ts` L432–L437](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-menu-manager.ts#L432-L437), [`options-menu.ts` L521–L524](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/overlay/panels/options-menu/options-menu.ts#L521-L524) and [`about/index.ts` L132–L134](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/renderer/pages/about/index.ts#L132-L134)
- The form runs in the window's own session: [`app-window.ts` L96–L98](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L96-L98) and [L177–L180](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L177-L180)
- Published reports and their images: the repository's [issues](https://github.com/nav0-org/nav0-browser/issues) and its [`issue-attachments` folder](https://github.com/nav0-org/nav0-browser/tree/main/issue-attachments)

## FAQ

### Is my report public?

Yes. It becomes a public issue in the nav0-org/nav0-browser repository on GitHub, and attached images are added to that repository's issue-attachments folder. Everything you type, including the optional Reported by field, is public.

### Do I need a GitHub account to report an issue?

No. A service run by the Nav0 project posts the report, and the issue is opened under the maintainer's GitHub account, not yours. To reply on the issue or follow it, you need a GitHub account.

### What system information does the report include?

Five lines: the Nav0 version, whether it is an installed or a development build, the operating system family (darwin, win32 or linux), and the Electron and Chromium versions. It includes no page addresses, tabs, history or settings. The form shows the exact text before you submit.

### Are my screenshots changed before they are sent?

Yes. Each image is redrawn and saved again as a JPEG, scaled so that its longer side is at most 1280 pixels. Metadata in the original file, such as camera or location data, isn't carried over. Anything visible in the image is published.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
