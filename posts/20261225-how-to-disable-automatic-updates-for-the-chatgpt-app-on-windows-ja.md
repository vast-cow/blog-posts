---
title: "Windows版ChatGPTアプリの自動更新を無効化する方法"
description: "Microsoft Storeの設定変更やレジストリ操作、アプリ独自の設定ファイル編集により、Windows版ChatGPTの自動更新を停止する手順を説明します。"
pubDatetime: 2026-12-25T16:53:00+09:00
---

Windows版ChatGPTの自動更新を止める方法は、アプリのバージョンによって異なります。

## 1. Microsoft Storeの自動更新を無効化する

Windows 10・11共通です。

1. Microsoft Storeを開く
2. 右上のプロフィールアイコンをクリック
3. 「ストア設定」を開く
4. 「アプリの更新」をオフ、または一時停止する

最新版のMicrosoft Storeでは、完全にオフにする設定が最長5週間の一時停止に置き換えられています。

## 2. レジストリで自動更新を無効化する

長期的に停止したい場合は、管理者権限でPowerShellを開き、以下を実行します。

```powershell
reg add "HKLM\SOFTWARE\Policies\Microsoft\WindowsStore" /v AutoDownload /t REG_DWORD /d 2 /f
```

実行後、Windowsを再起動してください。

元に戻す場合：

```powershell
reg delete "HKLM\SOFTWARE\Policies\Microsoft\WindowsStore" /v AutoDownload /f
```

これは主にWindows Pro以上で利用できるポリシーで、ChatGPT以外のMicrosoft Storeアプリの自動更新も停止します。

## 3. ChatGPTアプリ自体の更新を無効化する

新しいChatGPTアプリには独自のアップデーターもあります。

以下のファイルを作成、または編集します。

```text
C:\ProgramData\OpenAI\Codex\requirements.toml
```

設定内容：

```toml
[features]
in_app_updates = false
```

ChatGPTを完全に終了してから再起動します。

既にファイルや `[features]` セクションが存在する場合は、既存の設定を消さずに追記してください。

これは公式の管理者向け設定です。個人アカウントでも機能するかは未確認であり、Microsoft Store経由の更新は別途停止する必要があります。

**ChatGPTだけの更新を止めたい場合は、まず方法3を試すのがおすすめです。**

なお、更新を停止するとセキュリティ修正も適用されなくなるほか、サーバー側で行われる機能やUIの変更までは防げません。

## 参考資料

- [Microsoft公式：Microsoft Storeのアプリ更新](https://support.microsoft.com/ja-jp/accounts-billing/get-updates-for-apps-and-games-in-microsoft-store)
- [Microsoft公式：Windowsの管理ポリシー](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-ApplicationManagement)
- [OpenAI公式：アプリの更新管理](https://learn.chatgpt.com/docs/enterprise/manage-app-updates)
- [OpenAI公式：管理構成](https://learn.chatgpt.com/docs/enterprise/managed-configuration)
