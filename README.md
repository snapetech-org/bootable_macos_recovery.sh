# macOS recovery USB preparation on Linux

[Inspect the Bash script](bootable_macos_recovery.sh) · [Preflight](#preflight) · [Verification](#verification) · [Security scanning](#security-scanning)

This script attempts to turn an Apple installer disk image into an HFS+ USB volume on a Linux host using DNF. It converts and extracts the image, creates a GPT partition table and copies the installer files.

> **The partitioning step erases the selected drive.** The script also runs a system update and installs packages before checking the input image. Review it on a disposable host with unrelated removable drives disconnected.

## Preflight

- **Image** — Use a trusted `InstallMacOSX.dmg` in an empty working directory. Leave room for both the ISO and extracted files. The script expects `System/Library/CoreServices` in the extracted tree.
- **Tools** — Check availability of `dnf`, `dmg2img`, `7z`, `parted` and `mkfs.hfsplus`. Package names vary by distribution.
- **Destination** — Identify the spare drive by model, serial number and capacity with `lsblk`. The placeholder `/dev/sdX` must identify a whole device. The script assumes its first partition ends in `1` and uses `/mnt/usb_drive` as the mount point.

## Verification

Stop on any conversion, partitioning or mount error. Confirm the mounted filesystem belongs to the spare drive before copying. After a clean unmount, test startup on the intended Mac. A successful copy alone does not establish boot compatibility.

[Licence](LICENSE)

## Security scanning

Run scripts/security-scan-local.sh for local Semgrep Community Edition and applicable Trivy scans. Public GitHub Actions workflows run these scans on changes and weekly, alongside any existing CodeQL workflow. See [the scanning guide](docs/security-scanning.md) for offline setup and updates. Run scripts/install-security-hooks.sh once to enable the staged Semgrep pre-commit hook.
