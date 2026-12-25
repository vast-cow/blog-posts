---
title: "ChatGPT Desktop App Windows Version (Old Version)"
description: "This introduces where to obtain old-version MSIX packages for Windows x64 and the downgrade procedure using PowerShell."
pubDatetime: 2026-12-25T16:56:00+09:00
---
The October 2026 Windows version of the ChatGPT desktop app (formerly the Codex integrated version) has been found.

`26.1007.30912` has a record of use on the macOS version, and a different version number is used for the Windows version.

## Download locations for older versions

For Windows x64 (Intel/AMD).

| App version | MSIX package | Download |
|---|---|---|
| 26.1007.21434 | 26.1007.2314.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.1007.2314.0/ChatGPT-x64.msix) |
| 26.1007.71326 | 26.1007.9446.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.1007.9446.0/ChatGPT-x64.msix) |
| 26.930.61225 | 26.930.7945.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.930.7945.0/ChatGPT-x64.msix) |

**The closest candidate is `26.1007.21434`.**

The links are on OpenAI's official distribution domain, but it has not been confirmed whether they are currently downloadable. In addition, there are reports that `26.930.7945.0` was successfully downloaded and downgraded in the past.

## How to downgrade

1. Download the MSIX file.
2. Completely close the ChatGPT app.
3. Back up your local data.
4. Launch PowerShell as administrator.
5. Run the following command.

```powershell
Add-AppxPackage -Path "$env:USERPROFILE\Downloads\ChatGPT-x64.msix" -ForceUpdateFromAnyVersion -ForceApplicationShutdown
```

## Notes

- It may return to the latest version due to automatic updates.
- Older versions may not have the latest security fixes applied.

## References

- [OpenAI official Windows app deployment guide](https://learn.chatgpt.com/docs/enterprise/windows-deployment)
- [GitHub: Report of successful downgrade to an older version](https://github.com/openai/codex/issues/51965)
- [GitHub: Record of use of 26.1007.30912](https://github.com/openai/codex/issues/53192)
- [GitHub: Record of use of Windows version 26.1007.21434](https://github.com/openai/codex/issues/52945)
