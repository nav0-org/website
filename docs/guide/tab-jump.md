---
title: 'Tab Jump — Switch Tabs by Number with Alt or Option in Nav0'
description: "Hold Alt (Option on macOS) and type a tab's number to jump to it in Nav0, two-digit numbers included: how tabs are counted and the timing."
eyebrow: Find Anything
tagline: "Hold Alt, type the tab's number, let go. Tab 12 is Alt, 1, 2."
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
            "name": "How do I go to tab 12 in Nav0?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Hold Alt (Option on macOS), press 1, then 2, and let go of Alt. Nav0 reads the digits as one number and switches to the twelfth tab in the window."
            }
          },
          {
            "@type": "Question",
            "name": "Does Alt+9 jump to the last tab?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Alt+9 goes to the ninth tab, and doesn't switch tabs if fewer than nine are open. To reach a later tab, type its full number."
            }
          },
          {
            "@type": "Question",
            "name": "Do pinned tabs count?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Yes. Tab Jump counts the tabs in the order of the tab strip, and pinned tabs always sit at its start, so they take the lowest numbers."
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
        "name": "How to jump to a tab by its number in Nav0",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Hold Alt (⌥ on macOS)."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Type the tab's number: 3 for the third tab, 1 then 2 for the twelfth."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Let go of Alt. Nav0 switches to that tab."
          }
        ]
      }
---

# Tab Jump

Hold <kbd>Alt</kbd> (<kbd>⌥ Option</kbd> on macOS), type a tab's position in the tab strip, one digit or more, and Nav0 switches to that tab when you let go of <kbd>Alt</kbd>.

::: tip At a glance
- **Keys:** <kbd>⌥</kbd> + number on macOS, <kbd>Alt</kbd> + number on Windows and Linux. The number row and the number pad both work.
- **Counts:** the tabs of the current window, left to right as they appear in the tab strip, starting at 1.
- **Two digits:** hold <kbd>Alt</kbd>, press <kbd>1</kbd> then <kbd>2</kbd>, release: tab 12.
- **Leaves your device:** nothing.
:::

<figure class="guide-shot">
  <img src="/guide/tab-jump.webp" alt="A Nav0 window with more tabs than fit in the strip, which shows scroll arrows at both ends. The active tab is 'Tor…', and the page is torproject.org." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The active tab is Tor Project. The strip holds more tabs than fit, so it shows scroll arrows at both ends.</figcaption>
</figure>

## How to use it

1. Hold <kbd>Alt</kbd> (<kbd>⌥</kbd> on macOS).
2. Type the tab's number: <kbd>3</kbd> for the third tab, <kbd>1</kbd> then <kbd>2</kbd> for the twelfth.
3. Let go of <kbd>Alt</kbd>. Nav0 switches to that tab.

If you keep holding <kbd>Alt</kbd> and pause for 700 ms, Nav0 switches straight away, and any digits you type after that start a new number.

A number higher than the number of open tabs doesn't switch tabs, and neither does <kbd>Alt+0</kbd>. If the number is the tab you're already on, nothing changes.

## Details

| | |
| --- | --- |
| Which tabs | Only the current window's tabs. Each window counts separately, and digits typed in one window never carry into another. |
| Order | The order of the tab strip, starting at 1. Pinned tabs are always at the start of the strip, so they get the lowest numbers. Tabs scrolled out of view in the strip still count. |
| Digits | From the number row or the number pad. |
| When it switches | When you release <kbd>Alt</kbd>, or 700 ms after the last digit, whichever comes first. |
| Holding a digit down | Key repeat doesn't add digits: holding <kbd>Alt+1</kbd> is still tab 1. |
| Other modifiers | With <kbd>Ctrl</kbd> or <kbd>⌘</kbd> also held, the press isn't treated as a Tab Jump. |
| Where it works | While the page or Nav0's toolbar has focus, including the address bar and the New Tab page. Not while Command K or the Tab Switcher is open: their panel doesn't pass the keys to Tab Jump. |
| Private windows | Works the same way. |

## What it doesn't do

- **No "last tab" key.** <kbd>Alt+9</kbd> goes to the ninth tab, not the last one.
- **No next / previous tab.** v0.5.1 has no key for the tab to the left or right. Use the [Tab Switcher](/guide/tab-switcher) or [Command K](/guide/command-k).
- **No numbers on the tabs.** The strip doesn't label tabs with their numbers; you count them yourself.
- **No <kbd>⌘</kbd> / <kbd>Ctrl</kbd> + number.** Those combinations don't switch tabs in Nav0.
- **No jumping into another window.** The number always refers to the window you're in.

## Privacy notes

- Tab Jump runs in Nav0's main process, on the key presses Electron reports before they reach the page.
- An <kbd>Alt</kbd>+digit press is used for Tab Jump and not passed on to the page. Other keys go through untouched.
- The digits are held only until the switch happens. Nothing is recorded or sent.

## Verify it yourself

- How digits are collected, the 700 ms delay and the release of <kbd>Alt</kbd>: [`tab-switch-manager.ts` L17–L81](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab-switch-manager.ts#L17-L81)
- One counter per window: [`app-window.ts` L66–L67](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L66-L67)
- Out-of-range numbers: [`app-window.ts` L696–L704](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L696-L704)
- Pinned tabs are kept first in the order counted: [`app-window.ts` L776–L784](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L776-L784)
- Works from the toolbar and from the page, and the press is kept from the page: [`app-window.ts` L203–L209](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window.ts#L203-L209) and [`tab.ts` L520–L527](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/tab.ts#L520-L527)

## FAQ

### How do I go to tab 12 in Nav0?

Hold <kbd>Alt</kbd> (<kbd>Option</kbd> on macOS), press <kbd>1</kbd>, then <kbd>2</kbd>, and let go of <kbd>Alt</kbd>. Nav0 reads the digits as one number and switches to the twelfth tab in the window.

### Does Alt+9 jump to the last tab?

No. <kbd>Alt+9</kbd> goes to the ninth tab, and doesn't switch tabs if fewer than nine are open. To reach a later tab, type its full number.

### Do pinned tabs count?

Yes. Tab Jump counts the tabs in the order of the tab strip, and pinned tabs always sit at its start, so they take the lowest numbers.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
