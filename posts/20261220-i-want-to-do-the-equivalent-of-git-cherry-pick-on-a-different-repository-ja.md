---
title: "`git cherry-pick` 相当を別のレポジトリに対して行いたい"
description: "移植元リポジトリをgit fetchしてからgit cherry-pickする方法が最も簡単で、共通のコミット履歴がなくても実行できます。"
pubDatetime: 2026-12-20T15:47:00+09:00
---

別リポジトリに対しても、通常の `git cherry-pick` が使えます。

**移植元のリポジトリを&#x20;**`git fetch`**&#x20;してから&#x20;**`git cherry-pick`**&#x20;する方法が最も簡単です。** 共通のコミット履歴を持たないリポジトリ間でも実行できます。

## **方法1：git fetch + cherry-pick（推奨）**

以下のディレクトリ構成を想定します。

```
workspace/
├── repo-A/  # 移植元
└── repo-B/  # 移植先
```

```
cd repo-B

# 移植元のブランチを取得
git fetch ../repo-A main

# 特定のコミットを取り込む
git cherry-pick -x <commit-hash>
```

移植元がGitHub上にある場合も同様です。

```
git fetch https://github.com/user/repo-A.git main
git cherry-pick -x <commit-hash>
```

`-x` を指定すると、移植元のコミットハッシュをコミットメッセージに記録できます。

`git remote add` は必須ではありません。

## **方法2：パッチ経由で適用する**

移植元のリポジトリを `fetch` したくない場合は、パッチを使う方法もあります。

```
cd repo-A

git format-patch -1 <commit-hash> --stdout > /tmp/change.patch

cd ../repo-B

git am /tmp/change.patch
```

中間ファイルを生成せず、パイプで直接実行することも可能です。

```
git -C repo-A format-patch -1 <commit-hash> --stdout \
  | git -C repo-B am
```

## **方法の比較**

| 項目               | fetch + cherry-pick | format-patch + am |
| ---------------- | ------------------- | ----------------- |
| 共通のコミット履歴        | 不要                  | 不要                |
| コミットメッセージの維持     | ○                   | ○                 |
| Author情報の維持      | ○                   | ○                 |
| 移植元のGitオブジェクトの取得 | あり                  | 不要                |
| コンフリクト解消         | 容易                  | 状況による             |
| コミットハッシュの維持      | ×                   | ×                 |
| オフラインでのパッチ受け渡し   | 不向き                 | ○                 |

## **コンフリクトが発生した場合**

通常の `cherry-pick` と同様に解消できます。

```
# コンフリクトを手動で修正した後
git add .
git cherry-pick --continue
```

取り消す場合：

```
git cherry-pick --abort
```

基本的には、以下の2行で目的を達成できます。

```
git fetch ../repo-A main
git cherry-pick -x <commit-hash>
```

リポジトリ間でディレクトリ構造やファイルパスが異なる場合は、パスの変換が可能な `git format-patch` + `git am` の方が適しています。
