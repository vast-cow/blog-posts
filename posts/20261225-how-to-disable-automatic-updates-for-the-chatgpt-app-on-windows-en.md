---
title: "How to Disable Automatic Updates for the Windows Version of the ChatGPT App"
description: "This explains the procedure for stopping automatic updates of the Windows version of ChatGPT by changing Microsoft Store settings, editing the registry, or editing the app's own configuration files."
pubDatetime: 2026-12-25T16:53:00+09:00
---
The method for stopping automatic updates of the Windows version of ChatGPT differs depending on the app version.

## 1. Disable automatic updates in the Microsoft Store

This is the same for Windows 10 and 11.

1. Open the Microsoft Store
2. Click the profile icon in the upper right
3. Open "Store settings"
4. Turn off or pause "App updates"

In the latest version of the Microsoft Store, the setting to turn it off completely has been replaced with a pause of up to 5 weeks.

## 2. Disable automatic updates via the registry

If you want to stop it long-term, open PowerShell with administrator privileges and run the following.

```powershell
reg add "HKLM\SOFTWARE\Policies\Microsoft\WindowsStore" /v AutoDownload /t REG_DWORD /d 2 /f
```

After running it, restart Windows.

To revert:

```powershell
reg delete "HKLM\SOFTWARE\Policies\Microsoft\WindowsStore" /v AutoDownload /f
```

This is a policy that is mainly available on Windows Pro and above, and it also stops automatic updates for Microsoft Store apps other than ChatGPT.

## 3. Disable updates for the ChatGPT app itself

The new ChatGPT app also has its own updater.

Create or edit the following file.

```text
C:\ProgramData\OpenAI\Codex\requirements.toml
```

Settings:

```toml
[features]
in_app_updates = false
```

Completely quit ChatGPT, then restart it.

If the file or the `[features]` section already exists, add the setting without deleting the existing configuration.

This is an official setting for administrators. Whether it works with personal accounts is unconfirmed, and updates via the Microsoft Store must be stopped separately.

**If you want to stop updates only for ChatGPT, we recommend trying method 3 first.**

Note that stopping updates also means security fixes will no longer be applied, and it cannot prevent feature or UI changes made on the server side.

## References

- [Microsoft official: App updates in the Microsoft Store](https://support.microsoft.com/ja-jp/accounts-billing/get-updates-for-apps-and-games-in-microsoft-store)
- [Microsoft official: Windows management policies](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-ApplicationManagement)
- [OpenAI official: Managing app updates](https://learn.chatgpt.com/docs/enterprise/manage-app-updates)
- [OpenAI official: Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration)
