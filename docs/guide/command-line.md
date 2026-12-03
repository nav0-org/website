---
title: 'Command Line — Open Pages and Private Windows with nav0'
description: 'Start Nav0 from a terminal: nav0 -u opens addresses as tabs in a new window and nav0 -p opens a private window. How to install the command.'
eyebrow: Tabs & Windows
tagline: 'Two flags, -u for addresses and -p for a private window, from any terminal.'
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
            "name": "Why doesn't nav0 example.com open the page?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Nav0 only opens addresses that follow -u or --url. An address on its own isn't opened: Nav0 starts or comes to the front as usual. Run nav0 -u example.com instead."
            }
          },
          {
            "@type": "Question",
            "name": "Does running nav0 again start a second copy of the browser?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Only one copy of Nav0 runs at a time. With -u or -p, the running copy opens a new window. Without them, it brings one of its windows to the front."
            }
          },
          {
            "@type": "Question",
            "name": "Can I make Nav0 my default browser?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "No. Nav0 doesn't register itself with the system as a browser and doesn't open addresses passed to it without -u, so links from other apps can't open in it."
            }
          }
        ]
      }
---

# Command Line

The `nav0` command starts Nav0, or talks to the copy that is already running: `-u` opens addresses as tabs in a new window, and `-p` makes that window private.

::: tip At a glance
- **Open pages:** `nav0 -u example.com en.wikipedia.org` opens a new window with one tab per address.
- **Private window:** `nav0 -p`, or `nav0 -p -u example.com`.
- **Already running:** with `-u` or `-p`, the command opens a new window in the running Nav0; it never starts a second copy.
- **Install:** included in the `.deb` package; on macOS, from the **Nav0** menu.
:::

<figure class="guide-shot">
  <img src="/guide/cli-private-window.webp" alt="A Nav0 private window with a lavender tab strip and a Private label, holding two tabs: 'DuckDuckGo - Protection. Pri…' (active) and 'Private browsing - Wikipedia'." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The window opened by <code>nav0 -p -u duckduckgo.com en.wikipedia.org/wiki/Private_browsing</code>: a private window with both pages as tabs, the first one in front.</figcaption>
</figure>

## How to use it

### Flags

| Flag | What it does |
| --- | --- |
| `-u <address> [<address> …]`, `--url <address> […]` | Opens a new window with one tab per address. Takes every address that follows, up to the next flag. |
| `-u=<address>`, `--url=<address>` | The same, for one address. |
| `-p`, `--private` | Makes the new window a [private window](/guide/private-browsing). On its own, opens a private window with a New Tab page. |

`-p` applies to the whole window.

```bash
nav0 -u example.com
```

```bash
nav0 -u https://developer.mozilla.org en.wikipedia.org/wiki/Web_browser
```

```bash
nav0 -p -u duckduckgo.com
```

```bash
nav0 --private
```

### What counts as an address

- An address with a scheme (`https://…`, `http://…`, `file://…`) is passed on unchanged, and the tab opens it as it would an address typed in the address bar. See [Address Bar & Search](/guide/address-bar).
- Without a scheme, a value counts as an address if it contains a dot before any `/`, `?` or `#`: `example.com`, `en.wikipedia.org/wiki/Nav`. Nav0 puts `https://` in front.
- Anything else, such as a single word, ends the list: Nav0 doesn't open that value or any address after it, up to the next `-u`.
- If no address is left and there is no `-p`, the command acts as if you gave no flags.
- The same address given twice opens once.
- Quote addresses that contain `&` or `?` so your shell passes them on unchanged.

### Where the pages open

Every `nav0` call with `-u` or `-p` opens a **new window**. The first address loads in the window's first tab, the others load in tabs behind it, and the first tab is in front.

| Situation | Result |
| --- | --- |
| Nav0 isn't running, with `-u` or `-p` | Nav0 starts with only the window you asked for. Your startup setting (and session restore) is skipped. See [Sessions & Restore](/guide/sessions). |
| Nav0 isn't running, no flags | Nav0 starts as usual. |
| Nav0 is running, with `-u` or `-p` | The running Nav0 opens a new window. The command returns at once. |
| Nav0 is running, no flags | The running Nav0 brings one of its windows to the front (restoring it if it was minimized), or opens a new window if none is open. |

## Install the command

### Linux

The `.deb` package installs the command for you: `nav0` is `/usr/bin/nav0`, a link to `/usr/lib/nav0/nav0`. There is no menu item to install or remove it.

### macOS

Open the **Nav0** menu in the menu bar and choose **Install 'nav0' Command in PATH…**. A dialog asks "Install the 'nav0' command in PATH?" and shows the path; click **Install**.

- Nav0 creates `/usr/local/bin/nav0`, a link to the Nav0 app's own executable.
- If your account can't write to `/usr/local/bin`, macOS asks for an administrator password with the message "Nav0 needs administrator access to install the nav0 command line tool."
- When it works: "'nav0' command installed", with "Try: nav0 -p -u https://example.com".

Once installed, the menu item reads **Manage 'nav0' Command in PATH…**. Its dialog ("The 'nav0' command is already installed.") offers **Update** (point the link at the current Nav0), **Uninstall** and **Cancel**. The menu item's label is decided when Nav0 starts, so it changes after a restart.

## What it doesn't do

- **No addresses without `-u`.** `nav0 example.com` starts Nav0 (or brings it forward) as usual, without opening the address.
- **No default browser.** Nav0 doesn't register itself with the system as a web browser, and doesn't open addresses passed without `-u`, so links clicked in other apps can't open in it.
- **No search from the terminal.** Words that aren't addresses aren't searched; there is no `nav0 -s`.
- **No other options of its own.** Nav0 has no flags for a profile, a window size, a new tab in an existing window, or quitting.

## Privacy notes

- The command works entirely on your computer: a running Nav0 receives the arguments locally from the command you ran, and nothing goes over the network until the pages load.
- `nav0 -p` opens a real private window, with the same in-memory session as **New Private Window**.
- Your shell may save the command line, addresses included, in its history file (for example `~/.bash_history` or `~/.zsh_history`). That happens outside Nav0, so a private window opened from a terminal can still leave its addresses there.

## Verify it yourself

- The flags and the address rule: [`cli-args.ts` L6–L94](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/cli/cli-args.ts#L6-L94)
- One copy at a time, and what a second `nav0` call does: [`index.ts` L81–L104](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/index.ts#L81-L104)
- Skipping the startup setting, and how the new window is filled: [`index.ts` L107–L145](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/index.ts#L107-L145)
- The macOS link and its dialogs: [`cli-installer.ts`](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/cli/cli-installer.ts)
- The `.deb` package and its `nav0` command: [`forge.config.ts` L92–L100](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/forge.config.ts#L92-L100)
- The macOS menu item: [`app-menu-manager.ts` L38–L46](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-menu-manager.ts#L38-L46)

## FAQ

### Why doesn't nav0 example.com open the page?

Nav0 only opens addresses that follow `-u` or `--url`. An address on its own isn't opened: Nav0 starts or comes to the front as usual. Run `nav0 -u example.com` instead.

### Does running nav0 again start a second copy of the browser?

No. Only one copy of Nav0 runs at a time. With `-u` or `-p`, the running copy opens a new window. Without them, it brings one of its windows to the front.

### Can I make Nav0 my default browser?

No. Nav0 doesn't register itself with the system as a browser and doesn't open addresses passed to it without `-u`, so links from other apps can't open in it.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
