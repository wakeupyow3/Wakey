# Wakey

Windows x64 build of the Wakey application — single self-contained executable.

## Files

| File | Size |
| --- | --- |
| `Wakey.exe` | 53,870,080 bytes |

`Wakey.exe` packs everything it needs; no extra files required next to it.

## Usage

1. Download `Wakey.exe`.
2. Run it. First launch may show a Windows SmartScreen prompt because the build is not code-signed — choose **More info → Run anyway**.
3. `Wakey.exe --help` lists the command-line flags (`--install-emulator`, `--uninstall-emulator`, `--verify-pack`).

## Checksums

SHA-256 hash for `Wakey.exe` is in [`SHA256SUMS.txt`](SHA256SUMS.txt).

```text
certutil -hashfile Wakey.exe SHA256
```

## Releases

Versioned builds and checksums are published on the
[Releases](https://github.com/wakeupyow3/Wakey/releases) page.

## Requirements

- Windows 10 / 11 x64
