# Timecode — releases

This repository holds the published builds of **Timecode** and nothing else:
the Windows installer, the bare executable, their signatures and their
checksums. The source lives elsewhere and is not public.

**[→ Download the latest version](../../releases/latest)**

## What a release contains

| File | What it is for |
|---|---|
| `Timecode_<version>_x64-setup.exe` | the installer, for a first install |
| `Timecode_<version>_x64.exe` | the bare executable, which is what Timecode uses to update itself |
| `*.sig` | a signature for each — Timecode installs nothing it cannot recognise |
| `SHA256SUMS.txt` | enough to check a download by hand |
| `latest.json` | what a running Timecode reads to find out whether it is behind |

## Checking a download yourself

In PowerShell:

```
Get-FileHash Timecode_<version>_x64-setup.exe
```

The answer should match the matching line in `SHA256SUMS.txt`.

## What Windows will say

**"Windows protected your PC"**, on the first launch, for everybody. The binary
carries no Authenticode certificate — said here rather than left to be
discovered at the moment somebody is deciding whether to trust it. *More info*,
then *Run anyway*.

Timecode itself is stricter than Windows about its own updates: it checks a
signature before installing one, and refuses any file this repository's key did
not sign.
