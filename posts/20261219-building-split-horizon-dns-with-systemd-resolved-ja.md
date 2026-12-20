---
title: "systemd-resolvedによるSplit Horizon DNSの構築"
description: "Hairpin NATが使えない環境で、LAN内から公開FQDNを使って内部サーバーへアクセスするため、systemd-resolvedだけでSplit Horizon DNSを実現する手順。追加のDNSデーモンは導入せず、特定FQDNのみ/etc/hostsでプライベートIPに解決させる。"
pubDatetime: 2026-12-19T15:25:00+09:00
---

## 1. 概要

Hairpin NAT（NAT Loopback）が利用できないネットワーク環境において、LAN内から公開FQDNを使用して内部サーバーにアクセスするため、Split Horizon DNSを構築する。

DNSサーバーにはLinux標準のsystemd-resolvedを使用し、BINDやdnsmasqなどの追加のDNSデーモンは導入しない。

### 要件

- systemd-resolvedをLAN内のDNSサーバーとして動作させる。
- 原則として既存の上流DNSサーバーを使用する。
- 特定のFQDNのみプライベートIPアドレスに書き換える。
- 公開DNS側のレコードは変更しない。
- TCP・UDPの53番ポートでDNS問い合わせを受け付ける。
- DHCPによるクライアントへのDNSサーバー配布に対応する。

### 使用する機能

| 設定項目 | 用途 |
|---|---|
| `DNSStubListenerExtra=` | LAN側IPアドレスでDNS問い合わせを受け付ける |
| `ReadEtcHosts=` | `/etc/hosts` の定義を優先する |
| `DNS=` | 必要に応じて上流DNSを明示的に指定する |

`DNSStubListenerExtra=` を使用するため、systemd v247以上を必要とする。

## 2. ネットワーク構成

以下のネットワーク構成を例とする。IPアドレスおよびFQDNは実際の環境に合わせて変更すること。

| 機器・項目 | 設定値 |
|---|---|
| LANセグメント | `192.168.1.0/24` |
| ルーター | `192.168.1.1` |
| Linux DNSサーバー | `192.168.1.10` |
| Webサーバー | `192.168.1.20` |
| NAS | `192.168.1.21` |
| Gitサーバー | `192.168.1.22` |
| グローバルIP | `203.0.113.10` |
| 公開FQDN | `app.example.com` |

### DNS名前解決の構成

```mermaid
flowchart TD
    subgraph LAN["LAN: 192.168.1.0/24"]
        Client["LANクライアント"]
        Resolved["systemd-resolved<br/>192.168.1.10"]
        Decision{"hostsに<br/>対象FQDNが存在するか"}
        Hosts["/etc/hosts"]
        Router["ルーター・上流DNS<br/>192.168.1.1"]
        InternalIP["プライベートIPを応答"]
        NormalIP["通常のDNSレコードを応答"]

        Client -->|"DNS TCP/UDP 53"| Resolved
        Resolved --> Decision
        Decision -->|Yes| Hosts
        Decision -->|No| Router
        Hosts --> InternalIP
        Router --> NormalIP
    end

    Router <-->|DNS問い合わせ| Upstream["外部DNSサーバー"]
```

### Hairpin NATの回避

```mermaid
flowchart TD
    subgraph Internet["インターネット"]
        ExternalClient["外部クライアント"]
        PublicDNS["公開DNS"]
    end

    subgraph LAN["LAN"]
        InternalClient["内部クライアント"]
        LocalDNS["systemd-resolved<br/>192.168.1.10"]
        WebServer["Webサーバー<br/>192.168.1.20"]
    end

    Router["ルーター / NAT<br/>203.0.113.10"]

    ExternalClient -.->|"DNS問い合わせ"| PublicDNS
    PublicDNS -.->|"203.0.113.10"| ExternalClient
    ExternalClient -->|"HTTPS"| Router
    Router -->|"DNAT"| WebServer

    InternalClient -.->|"DNS問い合わせ"| LocalDNS
    LocalDNS -.->|"192.168.1.20"| InternalClient
    InternalClient -->|"HTTPSで直接接続"| WebServer
```

同一FQDNに対して、問い合わせ元のネットワークによって異なるIPアドレスが返される。

| 名前解決元 | FQDN | 応答 |
|---|---|---|
| LAN内 | `app.example.com` | `192.168.1.20` |
| インターネット | `app.example.com` | `203.0.113.10` |

LAN内からはルーターのグローバルIPを経由せず、内部サーバーへ直接接続するため、Hairpin NATを必要としない。

## 3. 事前確認

### 3.1 systemdのバージョン確認

```bash
systemd --version
```

systemd v247以上であることを確認する。

### 3.2 systemd-resolvedの稼働状況確認

```bash
systemctl status systemd-resolved
```

無効になっている場合は有効化する。

```bash
sudo systemctl enable --now systemd-resolved
```

### 3.3 現在の上流DNS設定の確認

```bash
resolvectl status
```

DNSサーバーの情報のみ確認する場合は、以下を実行する。

```bash
resolvectl dns
```

出力例：

```text
Global:
Link 2 (eth0): 192.168.1.1
```

既存の上流DNS設定が正常に機能していることを確認する。

また、DNSサーバー自身のLAN側IPアドレスは、静的IPアドレスまたはDHCP予約によって固定しておく。

## 4. systemd-resolvedの設定

### 4.1 drop-in設定ファイルの作成

既存の `/etc/systemd/resolved.conf` を直接編集せず、drop-in設定ファイルを使用する。

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d/

sudoedit /etc/systemd/resolved.conf.d/10-split-dns.conf
```

ファイルパス：

`/etc/systemd/resolved.conf.d/10-split-dns.conf`

```ini
[Resolve]
DNSStubListener=yes
DNSStubListenerExtra=192.168.1.10
ReadEtcHosts=yes
```

### 4.2 各設定項目の説明

| 設定 | 説明 |
|---|---|
| `DNSStubListener=yes` | 標準のローカルDNS Stub Listenerを有効化する |
| `DNSStubListenerExtra=192.168.1.10` | 指定したLAN側IPアドレスでもDNS問い合わせを受け付ける |
| `ReadEtcHosts=yes` | `/etc/hosts` に記載されたホスト名とIPアドレスの対応を参照する |

`DNSStubListenerExtra=` はプロトコルを指定しない場合、TCP・UDPの両方で53番ポートを待ち受ける。

`DNSStubListenerExtra=` は標準の `DNSStubListener=` とは独立して設定できる。

### 4.3 上流DNSを自動取得する場合（推奨）

既存の上流DNSサーバーを引き続き使用する場合、`DNS=` の指定は不要である。

systemd-resolvedは既存のネットワーク設定から取得したDNSサーバーを使用する。

主な取得元：

- DHCP
- DHCPv6
- IPv6 RA/RDNSS
- NetworkManager
- systemd-networkd
- 既存のsystemd-resolved設定

```mermaid
flowchart LR
    DHCP["DHCP / DHCPv6 / RA"]
    Manager["NetworkManager<br/>またはsystemd-networkd"]
    Resolved["systemd-resolved"]
    Client["LANクライアント"]
    DNS["取得済みの上流DNS"]

    DHCP -->|"DNS設定を取得"| Manager
    Manager -->|"DNS設定を反映"| Resolved
    Client -->|"DNS問い合わせ"| Resolved
    Resolved -->|"通常の問い合わせ"| DNS
```

### 4.4 上流DNSを明示的に指定する場合（任意）

ルーターを上流DNSとして明示的に指定する場合は、以下のように設定する。

```ini
[Resolve]
DNS=192.168.1.1
DNSStubListener=yes
DNSStubListenerExtra=192.168.1.10
ReadEtcHosts=yes
```

ただし、`DNS=` を指定しても、インターフェース単位で取得したDNS設定が必ず無効になるわけではない。

上流DNSを厳密に固定する場合は、NetworkManagerやsystemd-networkd側の自動DNS取得設定も調整する必要がある。

## 5. 特定FQDNの名前解決の上書き

### 5.1 /etc/hostsの編集

DNSサーバーとして使用するLinuxの `/etc/hosts` を編集する。

```bash
sudoedit /etc/hosts
```

既存の記述を残したまま、以下を追記する。

```text
# Split Horizon DNS
192.168.1.20 app.example.com
192.168.1.21 nas.example.com
192.168.1.22 git.example.com
```

systemd-resolvedは、対象のFQDNに対するアドレス問い合わせに対して、`/etc/hosts` に定義されたIPアドレスを優先して返す。

登録されていないFQDNについては、通常どおり上流DNSを使用する。

### 5.2 名前解決の挙動

| 問い合わせ対象 | 応答元 | 応答 |
|---|---|---|
| `app.example.com` | `/etc/hosts` | `192.168.1.20` |
| `nas.example.com` | `/etc/hosts` | `192.168.1.21` |
| `git.example.com` | `/etc/hosts` | `192.168.1.22` |
| `www.example.com` | キャッシュ・上流DNS | 通常のDNSレコード |
| `google.com` | キャッシュ・上流DNS | 通常のDNSレコード |

### 5.3 DNS問い合わせ処理フロー

```mermaid
flowchart TD
    Start["DNS問い合わせを受信"]
    Local{"ローカル定義で<br/>回答可能か"}
    Cache{"有効なキャッシュが<br/>存在するか"}
    Hosts["ローカル定義から応答"]
    Cached["キャッシュから応答"]
    Upstream["上流DNSへ問い合わせ"]
    Store["必要に応じてキャッシュ"]
    Response["クライアントへ応答"]

    Start --> Local
    Local -->|Yes| Hosts
    Local -->|No| Cache
    Cache -->|Yes| Cached
    Cache -->|No| Upstream
    Upstream --> Store
    Store --> Response
    Hosts --> Response
    Cached --> Response
```

上記は今回の用途における概念的な処理フローであり、systemd-resolvedの内部処理全体を厳密に表現したものではない。

## 6. 設定の反映

systemd-resolvedを再起動する。

```bash
sudo systemctl restart systemd-resolved
sudo resolvectl flush-caches
```

設定の確認：

```bash
systemd-analyze cat-config systemd/resolved.conf
```

待ち受けポートの確認：

```bash
sudo ss -lntup 'sport = :53'
```

期待する出力例（抜粋）：

```text
udp  UNCONN  127.0.0.53:53
udp  UNCONN  192.168.1.10:53
tcp  LISTEN  127.0.0.53:53
tcp  LISTEN  192.168.1.10:53
```

systemdのバージョンによっては、追加のローカルStub Listenerが表示される場合がある。

`192.168.1.10:53` がTCP・UDPの両方で待ち受けていることを確認する。

エラーログの確認：

```bash
journalctl -u systemd-resolved -b --no-pager
```

## 7. ファイアウォールの設定

DNSサービスへのアクセスは、信頼できるLANセグメントのみに制限する。

### UFWを使用する場合

```bash
sudo ufw allow from 192.168.1.0/24 \
    to 192.168.1.10 port 53 proto udp

sudo ufw allow from 192.168.1.0/24 \
    to 192.168.1.10 port 53 proto tcp
```

設定確認：

```bash
sudo ufw status verbose
```

既存のファイアウォールルールやデフォルトポリシーも確認し、LAN外からのDNS問い合わせが許可されていないことを確認する。

```mermaid
flowchart LR
    LAN["信頼済みLAN"]
    WAN["インターネット"]
    FW["ファイアウォール"]
    DNS["systemd-resolved<br/>TCP/UDP 53"]

    LAN -->|許可| FW
    FW --> DNS
    WAN -->|拒否| Block["DROP / REJECT"]
```

インターネットにDNSサービスを公開すると、オープンリゾルバとしてDNS Amplification Attackなどに悪用される可能性がある。

ルーター側でも53番ポートのポートフォワーディングを設定しないこと。

## 8. DNSサーバーの動作確認

LAN内の別のクライアントから `dig` を使用して確認する。

### 8.1 上書きしたAレコードの確認

```bash
dig @192.168.1.10 app.example.com A +short
```

期待する結果：

```text
192.168.1.20
```

### 8.2 上書きしていないレコードの確認

```bash
dig @192.168.1.10 google.com A +short
```

通常のDNS名前解決結果が返ることを確認する。

### 8.3 上流DNSとの比較

```bash
dig @192.168.1.1 app.example.com A +short

dig @192.168.1.10 app.example.com A +short
```

期待する結果：

```text
203.0.113.10
192.168.1.20
```

### 8.4 TCPによるDNS問い合わせの確認

```bash
dig @192.168.1.10 app.example.com A +tcp
```

TCPでも正常に応答することを確認する。

### 8.5 IPv6およびHTTPS/SVCBレコードの確認

```bash
dig @192.168.1.10 app.example.com AAAA

dig @192.168.1.10 app.example.com HTTPS

dig @192.168.1.10 app.example.com SVCB
```

IPv4アドレスのみを `/etc/hosts` に登録した場合、AAAAレコードの問い合わせには通常NODATAが返る。

一方、HTTPS/SVCBなどの非アドレスレコードについては、上流DNSへの問い合わせが行われる場合がある。

公開DNSにIPv6アドレスやHTTPS/SVCBレコードが存在する場合、実際のクライアントの接続先も確認すること。

## 9. DHCPによるDNSサーバーの配布

ルーターまたはDHCPサーバーの設定を変更し、LAN内のクライアントにLinux DNSサーバーを配布する。

| DHCP配布項目 | 設定値 |
|---|---|
| デフォルトゲートウェイ | `192.168.1.1` |
| プライマリDNS | `192.168.1.10` |
| セカンダリDNS | 未設定 |
| サブネットマスク | `255.255.255.0` |

IPv4ではDHCP Option 6（Domain Name Server）を変更する。

```mermaid
sequenceDiagram
    participant C as LANクライアント
    participant R as DHCPサーバー
    participant D as systemd-resolved
    participant U as 上流DNS

    C->>R: DHCP Discover
    R-->>C: DHCP Offer
    C->>R: DHCP Request
    R-->>C: DHCP ACK / DNS: 192.168.1.10

    C->>D: app.example.com A
    D-->>C: 192.168.1.20

    C->>D: google.com A
    D->>U: google.com A
    U-->>D: DNS応答
    D-->>C: DNS応答
```

### 9.1 セカンダリDNSに関する注意

セカンダリDNSに以下のようなSplit Horizon DNSに対応していないサーバーを指定しないこと。

- ルーター自身のDNS
- Google Public DNS（8.8.8.8）
- Cloudflare DNS（1.1.1.1）

クライアントは必ずしもプライマリDNSを優先するとは限らないため、Split Horizon DNSを迂回する可能性がある。

冗長化する場合は、同じローカル定義を持つDNSサーバーを別途構築する。

### 9.2 IPv6環境に関する注意

IPv6が有効な環境では、以下の経路から配布されるDNSサーバーも確認する。

- Router Advertisement / RDNSS
- DHCPv6

IPv4側のDHCP設定のみを変更しても、クライアントがIPv6経由で配布された別のDNSサーバーを使用する可能性がある。

必要に応じて、IPv6側でもSplit Horizon DNSサーバーを配布する。

### 9.3 DNSの循環参照に関する注意

Linux DNSサーバー自身がDHCPでDNS設定を取得している場合、自分自身が上流DNSとして設定されないようにする。

正常な構成：

```mermaid
flowchart LR
    Client["クライアント"]
    Linux["Linux DNS<br/>192.168.1.10"]
    Router["ルーター<br/>192.168.1.1"]
    External["外部DNS"]

    Client --> Linux
    Linux --> Router
    Router --> External
```

誤った構成：

```mermaid
flowchart LR
    Client["クライアント"]
    Linux["Linux DNS<br/>192.168.1.10"]
    Router["ルーター<br/>192.168.1.1"]

    Client --> Linux
    Linux -->|"上流DNS"| Router
    Router -->|"上流DNS"| Linux

    style Linux stroke:#dc2626,stroke-width:2px
    style Router stroke:#dc2626,stroke-width:2px
```

ルーターがDHCPでクライアントに配布するDNSサーバーと、ルーター自身が参照する上流DNSサーバーは区別する必要がある。

DNSサーバー自身については、DHCPから取得するDNS設定を無効化し、適切な上流DNSを個別に設定する方法もある。

## 10. Linux自身の名前解決設定（任意）

Linux自身の名前解決もsystemd-resolvedに統一する場合は、`/etc/resolv.conf` の状態を確認する。

```bash
ls -l /etc/resolv.conf
```

既存のネットワーク管理設定を確認したうえで、必要に応じてシンボリックリンクを作成する。

```bash
sudo ln -sf \
    /run/systemd/resolve/stub-resolv.conf \
    /etc/resolv.conf
```

確認：

```bash
cat /etc/resolv.conf
```

期待する記述：

```text
nameserver 127.0.0.53
```

```mermaid
flowchart TD
    App["Linux上のアプリケーション"]
    Conf["/etc/resolv.conf"]
    Stub["DNS Stub Listener<br/>127.0.0.53:53"]
    Resolved["systemd-resolved"]
    Hosts["/etc/hosts"]
    Upstream["上流DNS"]

    App --> Conf
    Conf --> Stub
    Stub --> Resolved
    Resolved --> Hosts
    Resolved --> Upstream
```

LAN内の他のクライアントにDNSサービスを提供するだけであれば、この変更は必須ではない。

## 11. 機能と制約

| 機能 | 対応状況 |
|---|---|
| 特定FQDNのIPv4上書き | 対応 |
| 特定FQDNのIPv6上書き | 対応 |
| 上流DNSの自動取得 | 対応 |
| 上流DNSの明示的な指定 | 対応 |
| DNSキャッシュ | 対応 |
| hostsに基づくPTR応答 | 対応 |
| TCP・UDPによるDNS問い合わせ | 対応 |
| ワイルドカードによる上書き | 非対応 |
| hostsによる任意のMX・TXTレコード定義 | 非対応 |
| 問い合わせ元IPアドレス別の応答制御 | 非対応 |
| 権威DNSサーバーとしての運用 | 非対応 |

### 11.1 ワイルドカードの制約

`/etc/hosts` はワイルドカードに対応していない。

以下のような指定はできない。

```text
192.168.1.20 *.example.com
```

対象となるFQDNを個別に記述する必要がある。

```text
192.168.1.20 app.example.com
192.168.1.20 api.example.com
192.168.1.20 www.example.com
```

### 11.2 静的DNSレコード機能

systemd v261以降では、`ReadStaticRecords=` および `/etc/systemd/resolve/static.d/*.rr` による静的DNSレコード定義機能も利用できる。

利用可能な機能やレコード種別については、導入済みのsystemdのバージョンおよびマニュアルを確認すること。

本手順では、より広いバージョンで利用可能な `/etc/hosts` を使用する。

### 11.3 既存のhostsエントリへの影響

`ReadEtcHosts=yes` を使用すると、Split Horizon DNS用に追加したエントリだけでなく、既存の `/etc/hosts` のエントリも名前解決に影響する。

専用のレコード定義ファイルではないため、既存のエントリとの競合に注意する。

### 11.4 DNSの透過性

systemd-resolvedは単純なDNSパケットの透過プロキシではなく、キャッシュ機能やローカル名前解決機能を備えたDNSリゾルバである。

そのため、上流DNSの応答を常にバイト単位でそのまま返すことを保証するものではない。

## 12. Hairpin NATの代替として使用する際の注意事項

### 12.1 DNS over HTTPS（DoH）

ブラウザやOSが独自のDoH、DoT、VPN経由のDNSを使用している場合、LAN内のDNSサーバーを迂回する可能性がある。

```mermaid
flowchart TD
    Browser["ブラウザ"]
    Decision{"独自DoHを使用するか"}
    Local["LAN内DNS"]
    Public["外部DoHサーバー"]
    PrivateIP["192.168.1.20"]
    GlobalIP["203.0.113.10"]
    Success["内部サーバーへ直接接続"]
    Failure["Hairpin NATが必要になる可能性"]

    Browser --> Decision
    Decision -->|No| Local
    Decision -->|Yes| Public
    Local --> PrivateIP
    Public --> GlobalIP
    PrivateIP --> Success
    GlobalIP --> Failure
```

必要に応じてクライアント側のSecure DNS設定を変更する。

### 12.2 DNSキャッシュ

設定変更直後は、クライアント側に古いDNSレコードがキャッシュされている場合がある。

Linux：

```bash
sudo resolvectl flush-caches
```

Windows：

```powershell
ipconfig /flushdns
```

macOS：

```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

ブラウザ独自のDNSキャッシュについても必要に応じてクリアする。

### 12.3 NATによるポート変換

Split Horizon DNSはIPアドレスの名前解決を変更するものであり、ポート番号の変換は行わない。

例えば、以下のNAT設定が存在する場合：

```text
203.0.113.10:443
    ↓ DNAT
192.168.1.20:8443
```

Split Horizon DNSによる直接接続では以下のようになる。

```text
app.example.com:443
    ↓ DNS
192.168.1.20:443
```

内部サーバーが443番ポートで待ち受けていなければ接続できない。

この場合は、内部サーバーの待ち受けポートの変更、リバースプロキシの導入などが必要になる。

### 12.4 HTTPS証明書

アクセス時のFQDNは変更されないため、通常は既存のTLS証明書をそのまま利用できる。

```mermaid
flowchart TD
    URL["https://app.example.com"]
    DNS["Split Horizon DNS"]
    IP["192.168.1.20"]
    TLS["TLS接続<br/>SNI: app.example.com"]
    Cert["証明書<br/>SAN: app.example.com"]
    Result["証明書検証成功"]

    URL --> DNS
    DNS --> IP
    IP --> TLS
    TLS --> Cert
    Cert --> Result
```

内部サーバーまたは内部リバースプロキシが、対象FQDNに対応する有効な証明書を提示することが前提となる。

## 13. トラブルシューティング

| 症状 | 主な原因・確認項目 |
|---|---|
| DNS問い合わせがタイムアウトする | ファイアウォール、待ち受けIP、経路 |
| 53番ポートで待ち受けない | ポート競合、systemdのバージョン、設定エラー |
| グローバルIPが返る | hostsの記述、ReadEtcHosts、問い合わせ先DNS |
| 通常のドメインを解決できない | 上流DNS設定、DNSループ |
| 一部の端末のみ動作しない | DoH、VPN、IPv6 DNS、セカンダリDNS |
| DNSは正常だが接続できない | ポート変換、内部サーバーのFW、ルーティング |
| HTTPS証明書エラーが発生する | 内部サーバーの証明書、SNI、仮想ホスト |
| 設定変更が反映されない | クライアント・ブラウザのDNSキャッシュ |

診断コマンド：

```bash
# サービス状態
systemctl status systemd-resolved

# 有効な設定
systemd-analyze cat-config systemd/resolved.conf

# 上流DNS設定
resolvectl status
resolvectl dns

# 待ち受けポート
sudo ss -lntup 'sport = :53'

# DNS問い合わせ
dig @192.168.1.10 app.example.com A
dig @192.168.1.10 google.com A

# DNS通信のキャプチャ
sudo tcpdump -ni any 'port 53'

# ログ
journalctl -u systemd-resolved -b --no-pager
```

## 14. 最小構成

既存のsystemd-resolvedおよび上流DNS設定が正常に機能している場合、基本的に以下の2ファイルの設定で実現できる。

### /etc/systemd/resolved.conf.d/10-split-dns.conf

```ini
[Resolve]
DNSStubListenerExtra=192.168.1.10
ReadEtcHosts=yes
```

### /etc/hosts（追記）

```text
# Split Horizon DNS
192.168.1.20 app.example.com
192.168.1.21 nas.example.com
192.168.1.22 git.example.com
```

### 設定反映

```bash
sudo systemctl restart systemd-resolved
```

### 動作確認

```bash
dig @192.168.1.10 app.example.com A +short
dig @192.168.1.10 google.com A +short
```

### クライアント設定

DHCPまたは静的設定によって、LAN内のクライアントが使用するDNSサーバーを以下に変更する。

```text
192.168.1.10
```

必要に応じてファイアウォールの設定、IPv6 DNS配布設定、DNSサーバー自身の上流DNS設定も変更する。

## 15. 参考資料

- systemd公式マニュアル：[resolved.conf(5)](https://www.freedesktop.org/software/systemd/man/latest/resolved.conf.html)
- systemd公式マニュアル：[systemd-resolved.service(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html)
- systemd公式マニュアル：[resolvectl(1)](https://www.freedesktop.org/software/systemd/man/latest/resolvectl.html)
- systemd実装ソース：[systemd/systemd — src/resolve](https://github.com/systemd/systemd/tree/main/src/resolve)

インストール済みのバージョンに対応するマニュアルは、以下のコマンドで参照できる。

```bash
man resolved.conf
man systemd-resolved
man resolvectl
```

## 16. まとめ

systemd-resolvedの `DNSStubListenerExtra=` と `ReadEtcHosts=` を組み合わせることで、追加のDNSデーモンを導入することなく、特定FQDNの名前解決を上書きできる。

```mermaid
flowchart LR
    Client["LANクライアント"]
    DNS["systemd-resolved"]
    Hosts["/etc/hosts"]
    Upstream["既存の上流DNS"]

    Client --> DNS
    DNS -->|"特定FQDN"| Hosts
    DNS -->|"その他の問い合わせ"| Upstream
```

この構成には以下の利点がある。

- 追加のDNSデーモンが不要
- 既存の上流DNS設定を維持できる
- 設定ファイルが少なく管理が容易
- 公開DNSレコードの変更が不要
- Hairpin NATに依存しない内部アクセスが可能
- systemd-resolvedのキャッシュ機能を利用できる

少数のFQDNのアドレス解決を上書きする用途に適した、依存関係の少ないSplit Horizon DNS構成である。

なお、本手順は例示したネットワーク構成を前提としており、実機での動作検証は実施していない。導入時はsystemdのバージョン、既存のネットワーク設定およびファイアウォール設定を確認すること。
