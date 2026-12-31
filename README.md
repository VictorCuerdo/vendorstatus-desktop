# VendorStatus Desktop

Is it down? Find out.

VendorStatus Desktop runs from the menu bar or tray and requests status feeds directly from providers. Free, no account.

## Download

| System | File |
| --- | --- |
| macOS 13 or later, Apple silicon | `VendorStatus-0.1.1-macOS-arm64.zip` |
| Windows, x64 | `VendorStatus-0.1.1-Windows-x64.exe` |
| Debian 13, amd64 | `vendorstatus-desktop_0.1.1-1_amd64.deb` |

Get them from the [latest release](../../releases/latest). The macOS app is notarized by Apple and the Windows installer is signed. `SHA256SUMS` lists the checksum of every file.

Using something else? Open the [web app](https://app.vendorstatus.dev).

## Good to know

- Updates itself on Mac and Windows. Some Windows updates need the installer again, and the app tells you. On Debian, it tells you when there is a new version.
- If you have version 0.1.0, quit it first: open its Settings and press Quit VendorStatus. Then install this one by hand. Your services stay.
- On a Mac, drag VendorStatus to your Applications folder before you open it. If you open it straight from Downloads, it can't update itself or start at login.
- It never contacts our servers. Your data stays in a local profile. Read the [privacy notice](https://vendorstatus.dev/privacy#desktop-app).

Need help? Visit [support](https://vendorstatus.dev/support).

This repository only hosts the installers and `releases.json`, the file where the app looks for a newer version. It doesn't contain source code.

The apps include open-source components. Their notices are in `THIRD-PARTY-NOTICES.txt` and `LICENSES.chromium.html`, next to the installers.

© 2026 VendorStatus. All rights reserved.
