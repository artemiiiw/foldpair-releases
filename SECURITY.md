# Security policy

## Reporting a vulnerability

Please do **not** open a public issue for a security problem.

Email **support@foldpair.com** with the subject line `SECURITY: <short title>` and include:

- the Foldpair version (Settings → About, or the installer file name) and your operating system;
- steps to reproduce, and what an attacker gains;
- whether the issue is already public.

We acknowledge every report, keep you updated while we fix the issue, and credit you in the release notes if you want. Please give us reasonable time to ship a fix before you disclose details.

## Supported versions

Security fixes go into the latest release published in [Releases](https://github.com/artemiiiw/foldpair-releases/releases) and on [foldpair.com/download](https://foldpair.com/download). Older versions are not patched; the app offers updates in place.

## Cryptographic model (summary)

The full description, including what the relay can and cannot see, is at **[foldpair.com/encryption](https://foldpair.com/encryption)**.

- **Clipboard**: clipboard items (text and images) are encrypted on the device with AES-256-GCM before they reach the relay. Clipboard sync runs only between your own desktop devices; people you share folders with never receive your clipboard.
- **Folders**: in a folder with end-to-end encryption enabled, file contents are encrypted on the device with AES-256-GCM before relay transport. The desktop app turns this on by default for folders the device owns, once every device in the folder supports it. A folder where it was never enabled, or whose devices do not all support it, syncs as plaintext over TLS.
- **Share links**: the file is encrypted on the sending device. The key travels in the part of the link after `#`, which browsers do not send to the server, and the recipient's browser decrypts the file locally. Anyone holding the full link can open the file, so share it like a password. The page that decrypts it is served by the relay, so a share link is only as safe as that page; links created before end-to-end encryption was added are not end-to-end encrypted. Paired encrypted folders and direct Send give stronger guarantees.
- **Keys** stay on participating devices. The relay stores ciphertext for protected payloads and cannot open it.
- **Metadata the relay does see**: file names and sizes; for clipboard items the item type, source device and time; for delta-friendly encrypted files (TBE1 version 2), which 64 KiB regions changed between versions and that the versions share a lineage ID.
- **Encrypted deltas (TBE1 version 2, since 0.2.894)**: only changed 64 KiB encrypted frames are uploaded, and the relay rebuilds the ciphertext without a key. This applies only to files of at least 256 KiB when the delta is under 50% of the file, every device on the folder runs 0.2.894 or newer and was online in the last two days, no iPhone is in the folder (iOS cannot read version 2 yet), and the uploading device holds the previous version. Otherwise the file is re-encrypted and sent whole.
- **Transport** is additionally protected with TLS.
- **Retention**: a copy on the relay is removed once every device confirms delivery or the plan's retention period ends (24 hours on Free, 7 days on Pro, 30 days on Team), whichever comes first.

## Verifying downloads

Each release attaches `SHA256SUMS.txt`. Compare it with `sha256sum <file>` (Linux), `shasum -a 256 <file>` (macOS) or `Get-FileHash <file>` (PowerShell) before installing a file you did not get from [foldpair.com/download](https://foldpair.com/download) or the [Microsoft Store](https://apps.microsoft.com/detail/9NHFTWCZ6TNG).
