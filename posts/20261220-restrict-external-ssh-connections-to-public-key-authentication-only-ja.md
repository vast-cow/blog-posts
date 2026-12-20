---
title: "外部からのSSH接続を公開鍵認証のみに制限する"
description: "LAN内ではパスワード認証を許可し、外部からは公開鍵認証のみを許可する設定方法を解説します。sshd_configのMatch AddressとAuthenticationMethodsを組み合わせ、接続元IPに応じた認証制限を実現します。"
pubDatetime: 2026-12-20T19:18:00+09:00
---

OpenSSHでは、`Match Address` と `AuthenticationMethods` を組み合わせることで、接続元IPアドレスに応じて認証方式を制限できます。

LAN内ではパスワード認証を許可し、外部からは公開鍵認証のみを許可するには、`/etc/ssh/sshd_config` の末尾に以下を追加します。

```ssh_config
Match Address *,!192.168.0.0/16
    AuthenticationMethods publickey
    PubkeyAuthentication yes
    PasswordAuthentication no
    KbdInteractiveAuthentication no

Match Address 192.168.0.0/16
    AuthenticationMethods any
    PasswordAuthentication yes
```

設定ファイルの構文を確認し、SSHサービスをリロードします。

```bash
sudo sshd -t
sudo systemctl reload sshd
```

これにより、接続元に応じて以下の認証方式が適用されます。

| 接続元 | 認証方式 |
|---|---|
| `192.168.0.0/16` | パスワード認証など、有効な認証方式 |
| それ以外 | 公開鍵認証のみ |

`AuthenticationMethods publickey` だけでも認証方式を制限できますが、念のため通常のパスワード認証とキーボード対話認証も明示的に無効化しています。

設定変更前に、公開鍵認証で正常に接続できることを確認しておきましょう。

参考：[sshd_config(5) - OpenBSD manual pages](https://man.openbsd.org/sshd_config)
