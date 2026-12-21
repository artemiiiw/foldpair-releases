# Foldpair: official release downloads

**Foldpair keeps selected folders and the clipboard in sync between Windows, macOS and Linux computers, even on different networks, and sends one-off files to and from Android.** Clipboard items, share links and end-to-end encrypted folders are encrypted on your device with AES-256-GCM before they leave it. Data crosses networks through an authenticated temporary relay, not a cloud drive.

<p>
  <a href="https://foldpair.com">Website</a> ·
  <a href="https://foldpair.com/download">Download</a> ·
  <a href="https://foldpair.com/encryption">How encryption works</a> ·
  <a href="https://foldpair.com/pricing">Pricing</a> ·
  <a href="https://foldpair.com/help/">Help</a> ·
  <a href="https://github.com/artemiiiw/foldpair-releases/releases/latest">Latest release</a>
</p>

<a href="https://apps.microsoft.com/detail/9NHFTWCZ6TNG"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get Foldpair from the Microsoft Store" width="200"></a>

This repository publishes the official installers only. The source code is proprietary and kept private; every binary in [Releases](https://github.com/artemiiiw/foldpair-releases/releases) is listed in that release's `SHA256SUMS.txt`.

![Foldpair Folders screen: three paired folders marked Up to date, each with a device count](assets/folder-sync.webp)

## What it does

| | |
|---|---|
| **Folder pairing** | Pick folders on two or more computers and keep them identical, two-way. Changes made while a computer is asleep wait on the relay (encrypted when the folder is) and arrive when it is back online, within the plan's retention period (24 hours on Free). |
| **Shared clipboard** | Copy formatted text (HTML/RTF styling, up to 1 MiB) or a PNG screenshot/image (up to 8 MiB) on one of your computers and paste it on another (`Ctrl+C` on Windows, `Cmd+V` on Mac). Desktop auto-sync works strictly between your own computers (Android also supports foreground clipboard exchange and local biometric/PIN Protected Saved Clips); each device has its own switch, and people you share folders with never receive your clipboard. |
| **Send and share links** | Send a file or a batch of 2 to 100 files (up to 1 GiB/file, 2 GiB/batch to contacts, 5 GiB/batch across own devices) or create an expiring revocable link whose key stays after `#`, so the recipient's browser decrypts the file locally. The page that decrypts it is served by the relay; for the strongest guarantee, use Send or an encrypted folder. |
| **Android (8.0+ beta)** | One-off inbox/outbox `Send` transfers, foreground clipboard exchange, local Android Keystore biometric/PIN Protected Saved Clips, and Phone-to-PC Remote Browse (Pro/Team). Continuous folder pairing is desktop-only (no Android folder sync yet). |
| **Linux VPS & SSH** | Supports headless Linux VPS server folders (popular for sandboxing `Claude Code` / `Codex` workspaces cleanly on a remote server), plus a built-in SSH tunnel over relay and Encrypted Remote Desktop Bridge. |
| **Works across networks** | Devices only make outbound HTTPS connections, so different Wi-Fi networks, mobile hotspots, CGNAT and an existing VPN need no port forwarding. |
| **Delta sync** | In folders without end-to-end encryption, a changed file of 256 KiB or more is sent as a FastRsync delta when the delta is under 50% of the file. Encrypted folders can send only the changed 64 KiB encrypted frames (TBE1 version 2); see [Encrypted deltas](#encrypted-deltas) for the conditions. |
| **No sign-in wall** | The desktop app opens straight into a working folder and a Launchpad, with no sign-in screen first. From there you can create an encrypted share link or pair a second device by QR code or short code. |

![Foldpair Send files screen with a drop area, target devices on other networks and recent sends](assets/send-across-networks.webp)

## Security model in four lines

1. Clipboard items, share links and folders with end-to-end encryption are encrypted on the device with **AES-256-GCM**; keys stay on your devices (a share link carries its key after `#`, and the decrypting page is served by the relay).
2. The relay stores ciphertext for those payloads and cannot open it. It does see file names and sizes, clipboard item type, source device and time, and for TBE1 version 2 files which 64 KiB regions changed plus a lineage ID. Details: [foldpair.com/encryption](https://foldpair.com/encryption).
3. Transport is additionally protected with TLS.
4. A copy on the relay is deleted once every device confirms delivery or the plan's retention period ends (24 hours on Free), whichever comes first.

End-to-end encryption is on by default for folders the device owns, once every device in the folder supports it. A folder where it was never enabled, or whose devices do not all support it, syncs as plaintext over TLS.

Report vulnerabilities privately: see [SECURITY.md](SECURITY.md).

![Foldpair clipboard sharing panel with a per-device switch](assets/clipboard-sync.webp)

### Encrypted deltas

Since 0.2.894, an end-to-end encrypted folder can upload only the changed 64 KiB encrypted frames of a file, and the relay rebuilds the new ciphertext from the old one without a key. All of these must hold:

- the file is at least 256 KiB and the delta is under 50% of it;
- every device on the folder, phones included, runs 0.2.894 or newer and was online in the last two days;
- no iPhone is in the folder (iOS cannot read version 2 yet);
- the uploading device holds the previous version as its base.

Otherwise, including a file's first upload, the changed file is re-encrypted and sent whole. Trade-off: the relay sees which 64 KiB regions changed between versions and that the versions share a lineage ID.

## Download

The download page picks the right file for your system: **[foldpair.com/download](https://foldpair.com/download)**.

| Platform | File in each release |
|---|---|
| Windows 10/11 (x64) | `Foldpair-Setup-<version>-win-x64.exe`, or the [Microsoft Store](https://apps.microsoft.com/detail/9NHFTWCZ6TNG) |
| macOS, Apple Silicon | `Foldpair-<version>-osx-arm64.dmg` |
| macOS, Intel | `Foldpair-<version>-osx-x64.dmg` |
| Linux x64 / arm64 | `foldpair_<version>_amd64.deb`, `foldpair_<version>_arm64.deb`, or the `.tar.gz` archives |
| Android 8.0+ (beta: Send, clipboard, Protected Clips, Pro Remote Browse) | `Foldpair-<version>-android.apk` ([1-click install with Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.foldpair.app%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fartemiiiw%2Ffoldpair-releases%22%2C%22author%22%3A%22Foldpair%22%2C%22name%22%3A%22Foldpair%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Atrue%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22Foldpair-%5B0-9.%5D%2B-android%5C%5C%5C%5C.apk%24%5C%22%7D%22%7D)) |

Quick terminal installer for macOS & Linux:
```bash
curl -fsSL https://foldpair.com/get.sh | sh
```

iOS is coming soon; there is no public iOS release yet.

### Verify a download

```bash
# compare with SHA256SUMS.txt attached to the same release
sha256sum Foldpair-Setup-0.2.928-win-x64.exe
# or ask the update service for the current version and checksum
curl -s "https://foldpair.com/update/check?platform=win-x64&version=0.0.0"
```

## Plans

| Plan | Price | Own devices / account | Relay buffer (in flight) | Relay retention | Managed members & collaboration |
|---|---|---|---|---|---|
| **Free** | **$0 forever** (no card) | `2` | `1.5 GiB` | `24 hours` | `10` daily sends, up to `2` external folder collaborators |
| **Pro** | **`$4.99/mo`** or **`$39.99/yr`** *(save 33%)* | `5` | `10 GiB` | `7 days` | Unlimited sends, `5` external collaborators, **Phone-to-PC Remote Browse**, `90-day` local version history |
| **Team 10** | **`$29/mo`** or **`$290/yr`** | Up to `10` / user | `30 GiB` | `30 days` | **Up to `10` managed team members** (incl. owner), `Owner/Editor/Reader` roles, Remote Browse |
| **Team 20** | **`$59/mo`** or **`$590/yr`** | Up to `10` / user | `30 GiB` | `30 days` | **Up to `20` managed team members** (incl. owner), centralized folder access |
| **Team 30** | **`$89/mo`** or **`$890/yr`** | Up to `10` / user | `30 GiB` | `30 days` | **Up to `30` managed team members** (incl. owner), centralized folder access |
| **Team 30+ / Enterprise** | Custom | Custom | Custom | Custom | `30+` seats & **Self-Hosted Relay** pilots ([foldpair.com/enterprise](https://foldpair.com/enterprise/)) |

No credit card is needed to download, and there is no login wall on first launch. Plans summary: **Free (`$0`)**, **Pro (`$4.99/mo` or `$39.99/yr`)**, and **Team `10 / 20 / 30` (`$29 / $59 / $89 per mo` or `$290 / $590 / $890 per yr` for `10, 20, or 30` people)**, plus custom `30+` / Self-Hosted Relay. The relay accepts files up to 1 GiB each; in an encrypted folder the original file must be slightly smaller than 1 GiB because the encrypted upload carries a small envelope. See [foldpair.com/pricing](https://foldpair.com/pricing). (First 1,000 early accounts also see the `$99` one-time Founder's Lifetime Pro offer on site.)

For a new setup, check the first transfer with a small test file and keep a separate backup of irreplaceable data.

## How it compares

- [LocalSend over the internet: Foldpair vs LocalSend](https://foldpair.com/compare/localsend-internet-alternative-foldpair/)
- [Syncthing alternative: Foldpair vs Syncthing](https://foldpair.com/compare/syncthing-alternative-foldpair/)
- [Tailscale Taildrop vs Foldpair](https://foldpair.com/compare/tailscale-taildrop-alternative-foldpair/)
- [Private Dropbox alternative without a cloud drive](https://foldpair.com/compare/dropbox-alternative-no-cloud-foldpair/)
- [Keep a folder in sync across two different networks](https://foldpair.com/use-cases/sync-folders-across-separate-networks/)
- [Encrypted shared clipboard for Windows, Mac and Linux](https://foldpair.com/use-cases/encrypted-shared-clipboard-windows-mac-linux/)

## More

- Architecture notes: [encrypted relay, delta sync and what the relay keeps](https://foldpair.com/research/encrypted-relay-delta-sync-architecture/)
- Machine-readable summary: [foldpair.com/llms.txt](https://foldpair.com/llms.txt)
- Help center: [foldpair.com/help](https://foldpair.com/help/)
- Questions and bug reports: open an issue in this repository (no secrets, keys or private file names, please).
