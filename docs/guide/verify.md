---
title: 'Verify Your Copy — Check a Nav0 Download Against Its Release'
description: "Check that your Nav0 download is the file on the GitHub release: compare SHA-256 checksums, trace v0.5.1 to its tag and build, and see what isn't signed."
eyebrow: Transparency
tagline: 'How to check that the Nav0 you installed is the file GitHub Actions built and published, and where that check stops.'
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
            "name": "Are Nav0's downloads signed?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "Not with a publisher certificate. The macOS app is signed ad hoc and isn't notarized by Apple, the build sets no Windows signing certificate, and no signing is configured for the .deb and .rpm packages. Compare the file's SHA-256 checksum with the one GitHub lists for the release instead."
            }
          },
          {
            "@type": "Question",
            "name": "Where do I find the official checksums?",
            "acceptedAnswer": {
              "@type": "Answer",
              "text": "GitHub records a SHA-256 digest for every file attached to a release, and its API returns it. The digests for v0.5.1 are listed on this page. Nav0 doesn't publish a separate checksum file or signature."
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
        "name": "How to verify a Nav0 download against its GitHub release",
        "step": [
          {
            "@type": "HowToStep",
            "position": 1,
            "text": "Download the file from the v0.5.1 release page."
          },
          {
            "@type": "HowToStep",
            "position": 2,
            "text": "Compute its SHA-256. On macOS: shasum -a 256 Nav0-0.5.1-arm64.dmg. On Linux: sha256sum nav0_0.5.1_amd64.deb. On Windows, in PowerShell: Get-FileHash .\\Nav0-0.5.1.Setup.exe -Algorithm SHA256. Get-FileHash prints the hash in capital letters. Case doesn't matter when you compare."
          },
          {
            "@type": "HowToStep",
            "position": 3,
            "text": "Compare the result with the table below, or ask GitHub for the digests of the release. Each file name is followed by its digest, in the form sha256:…. Replace v0.5.1 with the version you downloaded."
          },
          {
            "@type": "HowToStep",
            "position": 4,
            "text": "If the two don't match, don't install the file. Download it again from the release page."
          }
        ]
      }
---

# Verify Your Copy

A SHA-256 checksum tells you whether the Nav0 file you downloaded is the exact file attached to the GitHub release; this page shows how to compare it, and what the check doesn't prove.

::: tip At a glance
- **Official checksums:** GitHub records a SHA-256 digest for every file of a release. The v0.5.1 ones are [below](#v0-5-1-checksums).
- **Check a download:** `shasum -a 256` on macOS, `sha256sum` on Linux, `Get-FileHash` on Windows.
- **Check an install:** the About page shows the SHA-256 of the Nav0 program file.
- **Signing:** macOS builds are signed ad hoc and not notarized. No Windows certificate, no Linux package signing.
- **Build trail:** v0.5.1 was built and uploaded by GitHub Actions from the commit its tag points to.
:::

<figure class="guide-shot">
  <img src="/guide/about.webp" alt="The About Nav0 page at nav0://about. Software: Nav0 Browser v0.5.1 with a 'Release' badge, Electron 41.0.0, Chromium 146.0.7680.65, Node.js 24.14.0, V8 14.6.202.11-electron.0. System: Platform Linux, Architecture x86_64, and the OS version. Integrity: 'Executable checksum SHA-256' followed by a 64-character hash." width="1024" height="678" loading="lazy" decoding="async">
  <figcaption>The About page of v0.5.1 on Linux. Under Integrity is the SHA-256 of the Nav0 program file.</figcaption>
</figure>

## How to use it

### Check a download before you install it

1. Download the file from the [v0.5.1 release page](https://github.com/nav0-org/nav0-browser/releases/tag/v0.5.1).
2. Compute its SHA-256. On macOS:

   ```bash
   shasum -a 256 Nav0-0.5.1-arm64.dmg
   ```

   On Linux:

   ```bash
   sha256sum nav0_0.5.1_amd64.deb
   ```

   On Windows, in PowerShell:

   ```powershell
   Get-FileHash .\Nav0-0.5.1.Setup.exe -Algorithm SHA256
   ```

   `Get-FileHash` prints the hash in capital letters. Case doesn't matter when you compare.

3. Compare the result with the [table below](#v0-5-1-checksums), or ask GitHub for the digests of the release. On macOS or Linux:

   ```bash
   curl -s https://api.github.com/repos/nav0-org/nav0-browser/releases/tags/v0.5.1 | grep -E '"(name|digest)"'
   ```

   Each file name is followed by its digest, in the form `sha256:…`. On Windows, in PowerShell:

   ```powershell
   (Invoke-RestMethod https://api.github.com/repos/nav0-org/nav0-browser/releases/tags/v0.5.1).assets | Select-Object name, digest
   ```

   Replace `v0.5.1` with the version you downloaded.

4. If the two don't match, don't install the file. Download it again from the release page.

### Check an installed copy

1. Open the About page: **⋮ › Help › About Nav0**, or **Help and More › About Nav0** in the macOS menu bar.
2. Under **Integrity**, **Executable checksum** is the SHA-256 of the Nav0 program file. The copy button next to it copies the value.
3. On Linux, compare it with the program file inside the `.deb` you downloaded:

   ```bash
   dpkg-deb -x nav0_0.5.1_amd64.deb nav0-deb
   sha256sum nav0-deb/usr/lib/nav0/nav0
   ```

   For v0.5.1 on x86_64 both show `0cd072f5dbc93fc48fc777a492c9386f54f123bfffdb2c802f5ab729b88b62ce`.

## Details

### v0.5.1 checksums

These are the SHA-256 digests GitHub records for the files of the [v0.5.1 release](https://github.com/nav0-org/nav0-browser/releases/tag/v0.5.1).

| File | For | SHA-256 |
| --- | --- | --- |
| `Nav0-0.5.1-arm64.dmg` | macOS, Apple silicon | `1b8145d3066d757198b88029b53aa40f0628cebe2c115f7e5332be75dcbb61e1` |
| `Nav0-0.5.1-x64.dmg` | macOS, Intel | `9f555fff72175528e187221597f68173666a646875b1156f81cfe8607896cd05` |
| `Nav0-darwin-arm64-0.5.1.zip` | macOS, Apple silicon (used by Homebrew) | `5744ecef02af7274f7801a5b14159b6727cfe4d7cf92c2f08da302c16bf8112a` |
| `Nav0-darwin-x64-0.5.1.zip` | macOS, Intel (used by Homebrew) | `0ecd957e8baf21241c7bfd341f4fac9bfe30cb783a24116de00b201d15a96d18` |
| `Nav0-0.5.1.Setup.exe` | Windows | `df9a47617a0c75c7ddf488b5b16efc44648e80fb444e8a8bc6a2b159d8912ed4` |
| `nav0_0.5.1_amd64.deb` | Debian, Ubuntu and derivatives | `1f495794dbbc990f2146d77c964b7b1acc12e7191fab590e1e1a93bf5d276015` |
| `Nav0-0.5.1-1.x86_64.rpm` | Fedora, openSUSE and other RPM systems | `6801cecca5bfe172fdcb720f8db6353693eb73e2cd0649afff121e020c0a9145` |

### From the release back to the source

| Step | v0.5.1 |
| --- | --- |
| Tag | `v0.5.1`, on commit [`b769fe0`](https://github.com/nav0-org/nav0-browser/commit/b769fe0d9c15bee7919b6f3b8195bcf7d4c0bdca) |
| Build | GitHub Actions workflow `build-electron.yml`, [run 46858656938](https://github.com/nav0-org/nav0-browser/actions/runs/46858656938), started by hand (`workflow_dispatch`), building commit `b769fe0` |
| Upload | The files on the release were uploaded by `github-actions[bot]`, the account the workflow runs as |
| Homebrew | After the release, the same workflow downloads the two macOS `.zip` files from it, computes their SHA-256 and writes them into the Homebrew cask. Homebrew checks a download against that value before installing it. |

The run page shows the commit it built and the log of every step.

### Signing

| Platform | Files | Signature in v0.5.1 |
| --- | --- | --- |
| macOS | `.dmg`, `.zip` | Signed **ad hoc** (no Apple Developer ID) and **not notarized**. The release build is given no Apple signing credentials. |
| Windows | `.exe` | The build sets no signing certificate. |
| Linux | `.deb`, `.rpm` | No package signing is configured. The `.deb` also contains no per-file checksums. |

### What the build locks down

The build turns on two Electron options ("fuses") that concern the app's code:

- **Only load the app from `app.asar`.** Nav0 runs its code only from the packed `app.asar` file, not from loose files placed beside it.
- **Check `app.asar` against an embedded hash.** On macOS the hash is recorded in the app's `Info.plist` (`ElectronAsarIntegrity`), and Electron checks the archive against it. We haven't tested what this option does on Windows or Linux in v0.5.1.

It also turns off running Nav0 as a plain Node.js process and the `NODE_OPTIONS` and `--inspect` debugging switches.

## What it doesn't do

- **No checksum file and no signature from the project.** The release has no `SHA256SUMS` file and no GPG signature. The digests come from GitHub.
- **No build attestation.** The workflow has no attestation step, and GitHub's attestation API returns nothing for the v0.5.1 files, so `gh attestation verify` has nothing to check.
- **No proof the release matches the source.** A matching checksum shows your file is the one on the release. It doesn't show that building commit `b769fe0` yourself gives the same bytes; Nav0 doesn't claim reproducible builds. The build log of the workflow run is the record of what was built.
- **No package-manager check of installed files on Debian.** Because the `.deb` carries no file checksums, `dpkg --verify nav0` has nothing to compare and reports no change even if a file was altered.
- **No update check.** Nav0 doesn't tell you when a new version exists; see [Release Notes](/releases/) and [Everything Nav0 Connects To](/guide/network-requests).

## Privacy notes

- `shasum`, `sha256sum` and `Get-FileHash` run on your computer and send nothing.
- The `curl` and `Invoke-RestMethod` commands contact `api.github.com`, which sees your IP address.
- The About page computes its checksum on your device. Nothing is sent.

## Verify it yourself

- The About page checksum: [`app-window-manager.ts` L1083–L1120](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/src/main/browser/app-window-manager.ts#L1083-L1120)
- macOS signing (ad hoc unless `APPLE_SIGNING_IDENTITY` is set) and notarization (only with Apple credentials): [`forge.config.ts` L37–L41](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/forge.config.ts#L37-L41) and [L62–L81](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/forge.config.ts#L62-L81)
- The installers, with no signing options for Windows, `.deb` or `.rpm`: [`forge.config.ts` L86–L117](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/forge.config.ts#L86-L117)
- The fuses: [`forge.config.ts` L240–L253](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/forge.config.ts#L240-L253)
- The build step's environment, with no Apple or Windows signing secrets: [`build-electron.yml` L180–L184](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/.github/workflows/build-electron.yml#L180-L184)
- The release upload and its notes: [`build-electron.yml` L247–L292](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/.github/workflows/build-electron.yml#L247-L292)
- The Homebrew checksums: [`build-electron.yml` L315–L333](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/.github/workflows/build-electron.yml#L315-L333) and [L353–L366](https://github.com/nav0-org/nav0-browser/blob/v0.5.1/.github/workflows/build-electron.yml#L353-L366)

## FAQ

### Are Nav0's downloads signed?

Not with a publisher certificate. The macOS app is signed ad hoc and isn't notarized by Apple, the build sets no Windows signing certificate, and no signing is configured for the .deb and .rpm packages. Compare the file's SHA-256 checksum with the one GitHub lists for the release instead.

### Where do I find the official checksums?

GitHub records a SHA-256 digest for every file attached to a release, and its API returns it. The digests for v0.5.1 are listed on this page. Nav0 doesn't publish a separate checksum file or signature.

---

_Nav0 is a minimal, privacy-focused browser that collects zero data. It's open source, free, and built on the belief that your browser should do one thing well: let you browse the web. [Get started](/guide/getting-started)._
