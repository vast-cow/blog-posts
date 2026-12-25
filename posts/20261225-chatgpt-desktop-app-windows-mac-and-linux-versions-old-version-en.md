---
title: "ChatGPT Desktop App Windows/Mac/Linux Versions (Old Versions)"
description: "A table shows that the build numbers of the old version differ across Windows, macOS, and Linux, with only macOS distributing the same 26.1007.30912 for both architectures."
pubDatetime: 2026-12-25T17:16:00+09:00
---
I investigated older versions of the ChatGPT desktop app (formerly the Codex integrated version) for October 2026 on each OS.

`26.1007.30912` has a distribution record for the macOS version, while different version numbers are used for the Windows and Linux versions.

## Supported Version List

| OS | App Version | Package Format |
|---|---|---|
| Windows | 26.1007.21434 | MSIX |
| Windows | 26.1007.71326 | MSIX |
| macOS (Apple Silicon) | **26.1007.30912** | ZIP・DMG |
| macOS (Intel) | **26.1007.30912** | ZIP・DMG |
| Linux (Ubuntu・Debian) | 26.1007.21434 | DEB |
| Linux (Ubuntu・Debian) | 26.1007.71326 | DEB |
| Linux (Fedora) | 26.1007.71326 | RPM |

For the macOS version, there are distribution records for build number `20156` on both architectures. For the Linux version as well, actual usage records can be confirmed on GitHub. [aitopic.com](https://www.aitopic.com/Codex%20Desktop%2026.1007.30912.html?utm_source=chatgpt.com)

---

# 1. Windows Version

## Download Locations for Older Versions

For Windows x64 (Intel・AMD).

| App Version | MSIX Package | Download |
|---|---|---|
| 26.1007.21434 | 26.1007.2314.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.1007.2314.0/ChatGPT-x64.msix) |
| 26.1007.71326 | 26.1007.9446.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.1007.9446.0/ChatGPT-x64.msix) |
| 26.930.61225 | 26.930.7945.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.930.7945.0/ChatGPT-x64.msix) |

**The closest candidate is `26.1007.21434`.**

These are links to the official OpenAI distribution domain listed in the original source material. Current download availability is unconfirmed.

## Downgrade Method

1. Download the MSIX file.
2. Completely quit the ChatGPT app.
3. Back up local data.
4. Launch PowerShell as administrator.
5. Run the following command.

```powershell
Add-AppxPackage -Path "$env:USERPROFILE\Downloads\ChatGPT-x64.msix" -ForceUpdateFromAnyVersion -ForceApplicationShutdown
```

## Checking the Installed Version

```powershell
Get-AppxPackage *ChatGPT* | Select-Object Name, Version
```

---

# 2. Mac Version (macOS)

## Download Locations for Older Versions

**The target version `26.1007.30912` has been confirmed.**

There are records of the Apple Silicon and Intel versions being released on October 10, 2026 (UTC). [aitopic.com](https://www.aitopic.com/Codex%20Desktop%2026.1007.30912.html?utm_source=chatgpt.com)

### OpenAI Official Distribution Domain

| App Version | CPU | Download |
|---|---|---|
| 26.1007.30912 | Apple Silicon (M1 and later) | [ZIP](https://persistent.oaistatic.com/codex-app-prod/ChatGPT-darwin-arm64-26.1007.30912.zip) |
| 26.1007.30912 | Intel (x64) | [ZIP](https://persistent.oaistatic.com/codex-app-prod/ChatGPT-darwin-x64-26.1007.30912.zip) |

The Apple Silicon version has a usage record of the same URL in a package definition on GitHub. The Intel version URL is estimated from the existing naming convention. Current download availability is unconfirmed for both. [GitHub](https://github.com/0xcaff/codex-web/blob/main/default.nix?utm_source=chatgpt.com)

### GitHub Mirror (Unofficial)

Candidates in case the files cannot be obtained from the official distribution source.

| App Version | CPU | Download |
|---|---|---|
| 26.1007.30912 | Apple Silicon | [DMG](https://github.com/Wangnov/codex-app-mirror/releases/download/codex-app-26.1007.30912/Codex-mac-arm64.dmg) |
| 26.1007.30912 | Intel | [DMG](https://github.com/Wangnov/codex-app-mirror/releases/download/codex-app-26.1007.30912/Codex-mac-x64.dmg) |

- [GitHub Release List (26.1007.30912)](https://github.com/Wangnov/codex-app-mirror/releases/tag/codex-app-26.1007.30912)

Because this is a third-party-managed mirror, verify the developer's signature before installing. [GitHub](https://github.com/Wangnov/codex-app-mirror/releases/tag/codex-app-26.1007.30912?utm_source=chatgpt.com)

## Checking the CPU Architecture

Run the following in Terminal.

```bash
uname -m
```

| Result | Compatible Version |
|---|---|
| `arm64` | Apple Silicon version |
| `x86_64` | Intel version (excluding when using Rosetta) |

## Downgrade Method

1. Download the corresponding ZIP or DMG file.
2. Completely quit the ChatGPT app with `Command + Q`.
3. Back up local data.
4. Move the current `ChatGPT.app` to another location.
5. Extract the ZIP or open the DMG.
6. Copy the older version of `ChatGPT.app` to the "Applications" folder.
7. Verify the signature and version, then launch.

## Verifying the Signature

```bash
codesign --verify --deep --strict --verbose=2 /Applications/ChatGPT.app
```

```bash
spctl --assess --type execute --verbose=4 /Applications/ChatGPT.app
```

If signature verification fails, abort the launch.

## Checking the Installed Version

```bash
defaults read /Applications/ChatGPT.app/Contents/Info CFBundleShortVersionString
```

To check the build number, use the following.

```bash
defaults read /Applications/ChatGPT.app/Contents/Info CFBundleVersion
```

The expected values are as follows.

| Item | Value |
|---|---|
| Version | `26.1007.30912` |
| Build Number | `20156` |

---

# 3. Linux Version

The Linux version of the ChatGPT desktop app is also officially provided.

DEB packages for Ubuntu・Debian, RPM packages for Fedora, and installation methods for Arch Linux are available. [OpenAI Developer Community](https://community.openai.com/t/codex-in-chatgpt-desktop-app-for-linux-is-now-in-preview/1390027/?utm_source=chatgpt.com)

## Download Locations for Older Versions

### Ubuntu・Debian (amd64)

| App Version | Download | Verification Status |
|---|---|---|
| 26.1007.21434 | [DEB](https://persistent.oaistatic.com/codex-app-prod/linux/deb/pool/main/c/chatgpt/chatgpt_26.1007.21434_amd64.deb) | Usage record exists・URL estimated |
| 26.1007.71326 | [DEB](https://persistent.oaistatic.com/codex-app-prod/linux/deb/pool/main/c/chatgpt/chatgpt_26.1007.71326_amd64.deb) | Usage record exists・URL estimated |
| 26.924.20706 | [DEB](https://persistent.oaistatic.com/codex-app-prod/linux/deb/pool/main/c/chatgpt/chatgpt_26.924.20706_amd64.deb) | Past successful download reports exist |

**The closest candidate is `26.1007.21434`.**

`26.1007.21434` and `26.1007.71326` have usage records via the official APT repository. The direct download URLs are estimated from past distribution conventions. [GitHub](https://github.com/openai/codex/issues/53551?utm_source=chatgpt.com)

## Downgrade Method (Ubuntu・Debian)

### Method 1. Install from the APT Repository

Check the available versions.

```bash
sudo apt update
apt-cache madison chatgpt
```

If the target version is displayed, run the following.

```bash
sudo apt install --allow-downgrades chatgpt=26.1007.21434
```

Or,

```bash
sudo apt install --allow-downgrades chatgpt=26.1007.71326
```

### Method 2. Download the DEB File Directly

```bash
wget https://persistent.oaistatic.com/codex-app-prod/linux/deb/pool/main/c/chatgpt/chatgpt_26.1007.21434_amd64.deb
```

Check the package information.

```bash
dpkg-deb -I chatgpt_26.1007.21434_amd64.deb
```

Completely quit ChatGPT, back up local data, and then install.

```bash
sudo apt install --allow-downgrades ./chatgpt_26.1007.21434_amd64.deb
```

## Stopping Automatic Updates

If you want to keep the older version, run the following.

```bash
sudo apt-mark hold chatgpt
```

To check the held status, use this.

```bash
apt-mark showhold
```

To resume automatic updates, run the following.

```bash
sudo apt-mark unhold chatgpt
```

The OpenAI Developer Community also introduces a downgrade method using a past DEB package. [OpenAI Developer Community](https://community.openai.com/t/codex-chats-stuck-loading-in-linux-desktop-app-26-924-22138/1401249?utm_source=chatgpt.com)

## Checking the Installed Version

```bash
dpkg-query -W chatgpt
```

---

## Fedora (RPM Version)

On Fedora, there are usage records for the following package. [GitHub](https://github.com/openai/codex/issues/54187?utm_source=chatgpt.com)

| App Version | RPM Package |
|---|---|
| 26.1007.71326 | `chatgpt-26.1007.71326-1.x86_64` |

A direct download URL for the older version has not been confirmed.

### Downgrade Method

Check the available versions.

```bash
dnf list --showduplicates chatgpt
```

If the target version remains in the repository, run the following.

```bash
sudo dnf downgrade chatgpt-26.1007.71326-1.x86_64
```

### Checking the Installed Version

```bash
rpm -q chatgpt
```

---

# 4. Notes (Common to All OSes)

- Automatic updates may revert the app to the latest version.
- Older versions may not have the latest security fixes applied.
- Back up local data and any projects in progress before downgrading.
- There may be incompatibility with settings or data created in newer versions.
- Due to server-side specification changes, older versions may not be able to use the same features as before.
- This investigation did not verify the actual download and installation behavior of each installer.

# 5. References

### OpenAI Official

- [ChatGPT Desktop App](https://learn.chatgpt.com/docs/app)
- [Windows App Distribution Guide](https://learn.chatgpt.com/docs/enterprise/windows-deployment)
- [Linux App Installation Guide](https://learn.chatgpt.com/docs/linux/linux-app)
- [Announcement of Linux Version Preview Release](https://community.openai.com/t/codex-in-chatgpt-desktop-app-for-linux-is-now-in-preview/1390027)
- [Linux Version Downgrade Example](https://community.openai.com/t/codex-chats-stuck-loading-in-linux-desktop-app-26-924-22138/1401249)

### GitHub・Distribution Records

- [Windows Version Downgrade Success Report #51965](https://github.com/openai/codex/issues/51965)
- [Windows Version 26.1007.21434 #52945](https://github.com/openai/codex/issues/52945)
- [macOS Version 26.1007.30912 #53192](https://github.com/openai/codex/issues/53192)
- [macOS Version 26.1007.30912 Unofficial Mirror](https://github.com/Wangnov/codex-app-mirror/releases/tag/codex-app-26.1007.30912)
- [Linux Version 26.1007.21434 #53551](https://github.com/openai/codex/issues/53551)
- [Linux Version 26.1007.71326 #53869](https://github.com/openai/codex/issues/53869)
- [Fedora Version 26.1007.71326 #54187](https://github.com/openai/codex/issues/54187)
