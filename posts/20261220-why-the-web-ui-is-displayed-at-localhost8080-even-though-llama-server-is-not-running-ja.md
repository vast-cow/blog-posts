---
title: "llama-serverを起動していないのにlocalhost:8080でWeb UIが表示される原因"
description: "ポート8080に待受プロセスがないのにブラウザでWeb UIが表示される場合、curlで直接HTTPリクエストを送って切り分けると、ブラウザ側のService Workerキャッシュが原因だと特定できる。"
pubDatetime: 2026-12-20T17:22:00+09:00
---

## はじめに

Windows環境で、llama-serverを起動した覚えがないにもかかわらず、ブラウザで以下のURLにアクセスすると、llama.cppのWeb UIが表示される現象に遭遇した。

```
http://127.0.0.1:8080/
```

バックグラウンドでサーバーが起動しているのかと思い調査したところ、原因はブラウザのService Workerによるキャッシュと考えられることが判明した。

今回は、その調査方法と対処方法をまとめる。

## 1. ポートの使用状況を確認する

まず、PowerShellで8080番ポートの使用状況を確認する。

```powershell
netstat -ano | findstr :8080
```

通常、llama-serverが8080番ポートで待ち受けていれば、`LISTENING` 状態のプロセスが表示される。

しかし、今回は何も表示されなかった。

念のため、PowerShellのコマンドレットでも確認できる。

```powershell
Get-NetTCPConnection -LocalPort 8080 -ErrorAction SilentlyContinue
```

待受プロセスが確認できないにもかかわらず、ブラウザではWeb UIが表示されるという状況である。

## 2. HTTPリクエストを直接送信する

ブラウザ固有の挙動を切り分けるため、curlを使用して直接HTTPリクエストを送信する。

```powershell
curl.exe --noproxy "*" -v --max-time 5 http://127.0.0.1:8080/
```

curlでは、ブラウザのService WorkerやCache Storageを経由せずにHTTP通信が行われる。

ここで接続に失敗するにもかかわらず、ブラウザではWeb UIが表示される場合、ブラウザ側のキャッシュが原因である可能性が高い。

## 3. 原因はService Workerによるキャッシュ

Service Workerとは、Webページとは独立して動作するJavaScriptベースの仕組みである。

主に以下の用途で使用される。

- オフラインアクセス
- ネットワークリクエストの傍受
- 静的リソースのキャッシュ
- PWA（Progressive Web Apps）の実現
- バックグラウンド同期

Service Workerは、ネットワークリクエストに対して、サーバーから取得したレスポンスの代わりにキャッシュ済みのレスポンスを返すことができる。

今回の現象は、以下のような仕組みで説明できる。

```
【通常時】

ブラウザ
    ↓
Service Worker
    ↓
llama-server（127.0.0.1:8080）


【サーバー停止時】

ブラウザ
    ↓
Service Worker
    ↓
Cache Storage
    ↓
キャッシュされたWeb UIを表示
```

HTML、JavaScript、CSSなどのリソースがキャッシュされていれば、llama-serverが停止していてもWeb UIを表示できる。

ただし、サーバー側での処理が必要な推論やモデル一覧の取得などは、通常実行できない。

つまり、**Web UIが表示されることと、Webサーバーが稼働していることは同義ではない。**

## 4. Service Workerの登録状態を確認する

ChromeまたはMicrosoft Edgeで、以下の手順を実行する。

1. `http://127.0.0.1:8080/` にアクセスする。
2. `F12` キーで開発者ツールを開く。
3. `Application` タブを選択する。
4. `Service Workers` を開く。
5. `Cache Storage` の内容を確認する。

Service Workerが登録されており、Web UIのリソースがCache Storageに保存されていれば、今回の現象を説明できる。

また、Consoleから登録状態を確認することも可能である。

```javascript
await navigator.serviceWorker.getRegistrations()
```

Cache Storageの一覧は、以下のコードで取得できる。

```javascript
await caches.keys()
```

## 5. Service Workerとキャッシュを削除する

開発者ツールから削除する場合は、以下の操作を行う。

1. `Application → Service Workers` を開く。
2. `Unregister` をクリックする。
3. `Application → Storage` を開く。
4. `Clear site data` をクリックする。
5. ページを再読み込みする。

なお、`Clear site data` はキャッシュ以外のローカルストレージなども削除する可能性があるため、保存済みの設定やチャット履歴が必要な場合は注意が必要である。

Service WorkerとCache Storageのみを削除したい場合は、Consoleで以下のJavaScriptを実行する。

```javascript
// Service Workerの登録解除
for (const registration of await navigator.serviceWorker.getRegistrations()) {
    await registration.unregister();
}

// Cache Storageの削除
for (const key of await caches.keys()) {
    await caches.delete(key);
}
```

その後、対象ページを閉じて開き直す。

llama-serverが起動していなければ、通常は以下のエラーが表示される。

```
ERR_CONNECTION_REFUSED
```

## 6. ハードリロードだけでは解決しない場合がある

ブラウザのキャッシュを疑った際、一般的には `Ctrl + F5` によるハードリロードを試すことが多い。

しかし、ハードリロードはService Workerの登録そのものやCache Storageの内容を削除する操作ではない。

そのため、恒久的にキャッシュによる表示を解消したい場合は、Service Workerの登録解除とCache Storageの削除が必要になる。

## まとめ

llama-serverを起動していないにもかかわらず、localhostでWeb UIが表示される場合、Service Workerによるキャッシュが原因である可能性がある。

同様の現象に遭遇した場合は、以下の順序で調査すると効率的である。

1. netstatでポートの待受状態を確認する。
2. curlでHTTP接続を確認する。
3. Service Workerの登録状態を確認する。
4. Cache Storageの内容を確認する。
5. 必要に応じてService Workerとキャッシュを削除する。

Service Workerを利用したWebアプリケーションでは、サーバーの稼働状態とブラウザ上の表示状態が必ずしも一致しない。

ローカルLLMに限らず、PWAやローカル開発環境のトラブルシューティングにおいても、覚えておきたい挙動である。
