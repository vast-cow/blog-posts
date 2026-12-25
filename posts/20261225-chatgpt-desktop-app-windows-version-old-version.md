---
title: "ChatGPT デスクトップアプリ Windows版（旧バージョン）"
description: "Windows x64向けの旧バージョンMSIXパッケージの入手先と、PowerShellを使ったダウングレード手順を紹介しています。"
pubDatetime: 2026-12-25T16:56:00+09:00
---

2026年10月のWindows版ChatGPTデスクトップアプリ（旧Codex統合版）が見つかりました。

`26.1007.30912` はmacOS版での使用記録があり、Windows版では異なるバージョン番号が使われています。

## 旧バージョンのダウンロード先

Windows x64（Intel・AMD）向けです。

| アプリバージョン | MSIXパッケージ | ダウンロード |
|---|---|---|
| 26.1007.21434 | 26.1007.2314.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.1007.2314.0/ChatGPT-x64.msix) |
| 26.1007.71326 | 26.1007.9446.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.1007.9446.0/ChatGPT-x64.msix) |
| 26.930.61225 | 26.930.7945.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.930.7945.0/ChatGPT-x64.msix) |

**最も近い候補は `26.1007.21434` です。**

リンクはOpenAI公式配布ドメインのものですが、現時点でダウンロード可能かまでは確認できていません。なお、`26.930.7945.0` は過去にダウンロードとダウングレードに成功した報告があります。

## ダウングレード方法

1. MSIXファイルをダウンロードする。
2. ChatGPTアプリを完全に終了する。
3. ローカルデータをバックアップする。
4. PowerShellを管理者として起動する。
5. 以下のコマンドを実行する。

```powershell
Add-AppxPackage -Path "$env:USERPROFILE\Downloads\ChatGPT-x64.msix" -ForceUpdateFromAnyVersion -ForceApplicationShutdown
```

## 注意事項

- 自動更新によって最新版に戻る可能性があります。
- 旧版では最新のセキュリティ修正が適用されていない可能性があります。

## 参考資料

- [OpenAI公式 Windowsアプリ配布ガイド](https://learn.chatgpt.com/docs/enterprise/windows-deployment)
- [GitHub：旧バージョンへのダウングレード成功報告](https://github.com/openai/codex/issues/51965)
- [GitHub：26.1007.30912の使用記録](https://github.com/openai/codex/issues/53192)
- [GitHub：Windows版 26.1007.21434の使用記録](https://github.com/openai/codex/issues/52945)
