---
title: "ChatGPT デスクトップアプリ Windows・Mac・Linux版（旧バージョン）"
description: "Windows・macOS・Linuxそれぞれで旧バージョンのビルド番号が異なり、macOSのみ両アーキテクチャで同一の26.1007.30912が配布されていることを一覧表で示す。"
pubDatetime: 2026-12-25T17:16:00+09:00
---

2026年10月のChatGPTデスクトップアプリ（旧Codex統合版）について、各OSの旧バージョンを調査しました。

`26.1007.30912` はmacOS版での配布記録があり、Windows版とLinux版では異なるバージョン番号が使われています。

## 対応バージョン一覧

| OS | アプリバージョン | パッケージ形式 |
|---|---|---|
| Windows | 26.1007.21434 | MSIX |
| Windows | 26.1007.71326 | MSIX |
| macOS（Apple Silicon） | **26.1007.30912** | ZIP・DMG |
| macOS（Intel） | **26.1007.30912** | ZIP・DMG |
| Linux（Ubuntu・Debian） | 26.1007.21434 | DEB |
| Linux（Ubuntu・Debian） | 26.1007.71326 | DEB |
| Linux（Fedora） | 26.1007.71326 | RPM |

macOS版は両アーキテクチャともビルド番号 `20156` の配布記録があります。Linux版についてもGitHubで実際の使用記録が確認できます。 [aitopic.com](https://www.aitopic.com/Codex%20Desktop%2026.1007.30912.html?utm_source=chatgpt.com)

---

# 1. Windows版

## 旧バージョンのダウンロード先

Windows x64（Intel・AMD）向けです。

| アプリバージョン | MSIXパッケージ | ダウンロード |
|---|---|---|
| 26.1007.21434 | 26.1007.2314.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.1007.2314.0/ChatGPT-x64.msix) |
| 26.1007.71326 | 26.1007.9446.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.1007.9446.0/ChatGPT-x64.msix) |
| 26.930.61225 | 26.930.7945.0 | [MSIX](https://persistent.oaistatic.com/codex-app-prod/releases/26.930.7945.0/ChatGPT-x64.msix) |

**最も近い候補は `26.1007.21434` です。**

元の資料に記載されていたOpenAI公式配布ドメインのリンクです。現在のダウンロード可否は未確認です。

## ダウングレード方法

1. MSIXファイルをダウンロードする。
2. ChatGPTアプリを完全に終了する。
3. ローカルデータをバックアップする。
4. PowerShellを管理者として起動する。
5. 以下のコマンドを実行する。

```powershell
Add-AppxPackage -Path "$env:USERPROFILE\Downloads\ChatGPT-x64.msix" -ForceUpdateFromAnyVersion -ForceApplicationShutdown
```

## インストール済みバージョンの確認

```powershell
Get-AppxPackage *ChatGPT* | Select-Object Name, Version
```

---

# 2. Mac版（macOS）

## 旧バージョンのダウンロード先

**目的のバージョン `26.1007.30912` が確認できました。**

2026年10月10日（UTC）にApple Silicon版とIntel版が公開された記録があります。 [aitopic.com](https://www.aitopic.com/Codex%20Desktop%2026.1007.30912.html?utm_source=chatgpt.com)

### OpenAI公式配布ドメイン

| アプリバージョン | CPU | ダウンロード |
|---|---|---|
| 26.1007.30912 | Apple Silicon（M1以降） | [ZIP](https://persistent.oaistatic.com/codex-app-prod/ChatGPT-darwin-arm64-26.1007.30912.zip) |
| 26.1007.30912 | Intel（x64） | [ZIP](https://persistent.oaistatic.com/codex-app-prod/ChatGPT-darwin-x64-26.1007.30912.zip) |

Apple Silicon版はGitHub上のパッケージ定義にも同じURLの使用記録があります。Intel版のURLは既存の命名規則から推定しています。いずれも現在のダウンロード可否は未確認です。 [GitHub](https://github.com/0xcaff/codex-web/blob/main/default.nix?utm_source=chatgpt.com)

### GitHubミラー（非公式）

公式配布先から取得できない場合の候補です。

| アプリバージョン | CPU | ダウンロード |
|---|---|---|
| 26.1007.30912 | Apple Silicon | [DMG](https://github.com/Wangnov/codex-app-mirror/releases/download/codex-app-26.1007.30912/Codex-mac-arm64.dmg) |
| 26.1007.30912 | Intel | [DMG](https://github.com/Wangnov/codex-app-mirror/releases/download/codex-app-26.1007.30912/Codex-mac-x64.dmg) |

- [GitHub リリース一覧（26.1007.30912）](https://github.com/Wangnov/codex-app-mirror/releases/tag/codex-app-26.1007.30912)

第三者が管理するミラーのため、インストール前に開発元の署名を確認してください。 [GitHub](https://github.com/Wangnov/codex-app-mirror/releases/tag/codex-app-26.1007.30912?utm_source=chatgpt.com)

## CPUアーキテクチャの確認

ターミナルで以下を実行します。

```bash
uname -m
```

| 結果 | 対応版 |
|---|---|
| `arm64` | Apple Silicon版 |
| `x86_64` | Intel版（Rosetta使用時を除く） |

## ダウングレード方法

1. 対応するZIPまたはDMGファイルをダウンロードする。
2. ChatGPTアプリを `Command + Q` で完全に終了する。
3. ローカルデータをバックアップする。
4. 現在の `ChatGPT.app` を別の場所に退避する。
5. ZIPを展開、またはDMGを開く。
6. 旧バージョンの `ChatGPT.app` を「アプリケーション」フォルダにコピーする。
7. 署名とバージョンを確認して起動する。

## 署名の確認

```bash
codesign --verify --deep --strict --verbose=2 /Applications/ChatGPT.app
```

```bash
spctl --assess --type execute --verbose=4 /Applications/ChatGPT.app
```

署名の検証に失敗した場合は、起動を中止してください。

## インストール済みバージョンの確認

```bash
defaults read /Applications/ChatGPT.app/Contents/Info CFBundleShortVersionString
```

ビルド番号の確認は以下です。

```bash
defaults read /Applications/ChatGPT.app/Contents/Info CFBundleVersion
```

期待される値は以下のとおりです。

| 項目 | 値 |
|---|---|
| バージョン | `26.1007.30912` |
| ビルド番号 | `20156` |

---

# 3. Linux版

Linux版のChatGPTデスクトップアプリも公式に提供されています。

Ubuntu・Debian向けのDEBパッケージ、Fedora向けのRPMパッケージ、Arch Linux向けのインストール方法が用意されています。 [OpenAI Developer Community](https://community.openai.com/t/codex-in-chatgpt-desktop-app-for-linux-is-now-in-preview/1390027/?utm_source=chatgpt.com)

## 旧バージョンのダウンロード先

### Ubuntu・Debian（amd64）

| アプリバージョン | ダウンロード | 確認状況 |
|---|---|---|
| 26.1007.21434 | [DEB](https://persistent.oaistatic.com/codex-app-prod/linux/deb/pool/main/c/chatgpt/chatgpt_26.1007.21434_amd64.deb) | 使用記録あり・URL推定 |
| 26.1007.71326 | [DEB](https://persistent.oaistatic.com/codex-app-prod/linux/deb/pool/main/c/chatgpt/chatgpt_26.1007.71326_amd64.deb) | 使用記録あり・URL推定 |
| 26.924.20706 | [DEB](https://persistent.oaistatic.com/codex-app-prod/linux/deb/pool/main/c/chatgpt/chatgpt_26.924.20706_amd64.deb) | 過去の取得成功報告あり |

**最も近い候補は `26.1007.21434` です。**

`26.1007.21434` と `26.1007.71326` は公式APTリポジトリ経由での使用記録があります。直接ダウンロードURLは過去の配布規則から推定したものです。 [GitHub](https://github.com/openai/codex/issues/53551?utm_source=chatgpt.com)

## ダウングレード方法（Ubuntu・Debian）

### 方法1. APTリポジトリからインストール

利用可能なバージョンを確認します。

```bash
sudo apt update
apt-cache madison chatgpt
```

目的のバージョンが表示された場合は、以下を実行します。

```bash
sudo apt install --allow-downgrades chatgpt=26.1007.21434
```

または、

```bash
sudo apt install --allow-downgrades chatgpt=26.1007.71326
```

### 方法2. DEBファイルを直接ダウンロード

```bash
wget https://persistent.oaistatic.com/codex-app-prod/linux/deb/pool/main/c/chatgpt/chatgpt_26.1007.21434_amd64.deb
```

パッケージ情報を確認します。

```bash
dpkg-deb -I chatgpt_26.1007.21434_amd64.deb
```

ChatGPTを完全に終了し、ローカルデータをバックアップしてからインストールします。

```bash
sudo apt install --allow-downgrades ./chatgpt_26.1007.21434_amd64.deb
```

## 自動アップデートの停止

旧バージョンを維持したい場合は、以下を実行します。

```bash
sudo apt-mark hold chatgpt
```

固定状態の確認はこちらです。

```bash
apt-mark showhold
```

自動アップデートを再開する場合は、以下を実行します。

```bash
sudo apt-mark unhold chatgpt
```

OpenAI Developer Communityでも、過去のDEBパッケージを使用したダウングレード方法が紹介されています。 [OpenAI Developer Community](https://community.openai.com/t/codex-chats-stuck-loading-in-linux-desktop-app-26-924-22138/1401249?utm_source=chatgpt.com)

## インストール済みバージョンの確認

```bash
dpkg-query -W chatgpt
```

---

## Fedora（RPM版）

Fedoraでは、以下のパッケージの使用記録があります。 [GitHub](https://github.com/openai/codex/issues/54187?utm_source=chatgpt.com)

| アプリバージョン | RPMパッケージ |
|---|---|
| 26.1007.71326 | `chatgpt-26.1007.71326-1.x86_64` |

旧版の直接ダウンロードURLは確認できていません。

### ダウングレード方法

利用可能なバージョンを確認します。

```bash
dnf list --showduplicates chatgpt
```

目的のバージョンがリポジトリに残っている場合は、以下を実行します。

```bash
sudo dnf downgrade chatgpt-26.1007.71326-1.x86_64
```

### インストール済みバージョンの確認

```bash
rpm -q chatgpt
```

---

# 4. 注意事項（全OS共通）

- 自動更新によって最新版に戻る可能性があります。
- 旧版には最新のセキュリティ修正が適用されていない可能性があります。
- ダウングレード前にローカルデータや作業中のプロジェクトをバックアップしてください。
- 新しいバージョンで作成された設定やデータとの互換性がない場合があります。
- サーバー側の仕様変更によって、旧版でも以前と同じ機能が利用できない場合があります。
- 今回は各インストーラーの実際のダウンロードおよびインストール動作までは検証していません。

# 5. 参考資料

### OpenAI公式

- [ChatGPTデスクトップアプリ](https://learn.chatgpt.com/docs/app)
- [Windowsアプリ配布ガイド](https://learn.chatgpt.com/docs/enterprise/windows-deployment)
- [Linuxアプリインストールガイド](https://learn.chatgpt.com/docs/linux/linux-app)
- [Linux版プレビュー公開のお知らせ](https://community.openai.com/t/codex-in-chatgpt-desktop-app-for-linux-is-now-in-preview/1390027)
- [Linux版のダウングレード事例](https://community.openai.com/t/codex-chats-stuck-loading-in-linux-desktop-app-26-924-22138/1401249)

### GitHub・配布記録

- [Windows版 ダウングレード成功報告 #51965](https://github.com/openai/codex/issues/51965)
- [Windows版 26.1007.21434 #52945](https://github.com/openai/codex/issues/52945)
- [macOS版 26.1007.30912 #53192](https://github.com/openai/codex/issues/53192)
- [macOS版 26.1007.30912 非公式ミラー](https://github.com/Wangnov/codex-app-mirror/releases/tag/codex-app-26.1007.30912)
- [Linux版 26.1007.21434 #53551](https://github.com/openai/codex/issues/53551)
- [Linux版 26.1007.71326 #53869](https://github.com/openai/codex/issues/53869)
- [Fedora版 26.1007.71326 #54187](https://github.com/openai/codex/issues/54187)
