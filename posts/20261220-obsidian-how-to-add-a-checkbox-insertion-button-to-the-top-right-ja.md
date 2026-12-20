---
title: "Obsidian：右上にチェックボックス挿入ボタンを追加する方法"
description: "ObsidianのCommanderプラグインを使い、タブバーにチェックボックス切り替えボタンを配置する手順を解説。アイコンの選び方や編集モードでの使い方も紹介します。"
pubDatetime: 2026-12-20T17:21:00+09:00
---

## 1. Commanderのインストール

1. Obsidianの設定を開く
2. コミュニティプラグイン → 閲覧
3. 「Commander」を検索
4. インストールして有効化

## 2. ボタンの配置

1. Commanderの設定画面を開く
2. 「Tab Bar」タブを選択
3. 「Add command」をクリック
4. 「Toggle checkbox status（チェックボックスの状態を切り替える）」を検索して選択
5. アイコンを選択して保存

## 3. 推奨アイコン

- `square`：未チェック
- `square-check`：チェック済み
- `list-checks`：チェックリスト

## 4. 使用方法

ノートの編集モードで、チェックボックスを挿入したい行にカーソルを置き、右上のボタンをクリックする。

- チェックボックスがない行：チェックボックスを挿入
- 未チェックの行：チェック済みに変更
- チェック済みの行：未チェックに変更

標準ショートカットの `Ctrl + L` と同じ機能。

## 5. 補足

- CSSやJavaScriptは不要。
- 縦三点リーダー（⋮）の左側に配置できる。
- 日本語のコマンド名はバージョンによって異なる場合がある。
- 動作確認は新規タブではなく、ノートの編集モードで行う。

## 参考リンク

- [Commander公式ページ](https://community.obsidian.md/plugins/cmdr)
- [Commander GitHub](https://github.com/jsmorabito/obsidian-commander)
