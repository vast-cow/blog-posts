---
title: "全文検索における N-gram と多言語対応"
description: "日本語や中国語など単語間にスペースがない言語や多言語混在システムでは、文字単位で分割するN-gramが有効であり、辞書に依存せず部分一致や未知語の検索を可能にする。ただし多言語対応はN-gram単独では完結せず、Unicode正規化や言語判定、形態素解析、転置インデックス、スコアリング、同義語対応、セマンティック検索などを組み合わせた設計が必要となる。"
pubDatetime: 2026-12-19T18:30:00+09:00
---

## 1. 概要

全文検索（Full-text Search）における N-gram は、テキストを一定の文字数で分割し、検索インデックスを構築する手法である。

特に日本語や中国語のように単語間に明示的なスペースが存在しない言語や、複数の言語が混在するシステムで有効である。

N-gram を利用することで、言語固有の辞書に依存せず、部分一致検索や未知語の検索を実現できる。

ただし、多言語対応は N-gram だけで完結するものではない。以下の技術を組み合わせて設計する必要がある。

- Unicode 正規化
- トークナイズ
- 形態素解析
- 言語判定
- 転置インデックス
- 検索スコアリング
- 同義語・表記揺れへの対応
- セマンティック検索

## 2. N-gram とは

### 2.1 基本原理

N-gram とは、文字列や単語列を連続する N 個の要素に分割する手法である。

全文検索においては、文字単位の N-gram が部分一致検索などに利用される。

例えば、「全文検索」という文字列を分割すると以下のようになる。

```mermaid
flowchart TD
    A["全文検索"]
    A --> B["Unigram: N=1"]
    A --> C["Bigram: N=2"]
    A --> D["Trigram: N=3"]
    B --> B1["全 / 文 / 検 / 索"]
    C --> C1["全文 / 文検 / 検索"]
    D --> D1["全文検 / 文検索"]
```

| 種類 | N | 分割結果 |
|---|---:|---|
| Unigram | 1 | 全、文、検、索 |
| Bigram | 2 | 全文、文検、検索 |
| Trigram | 3 | 全文検、文検索 |
| 4-gram | 4 | 全文検索 |

### 2.2 トークン数

文字列の長さを L、N-gram の分割サイズを N とした場合、生成されるトークン数 T は以下の式で表される。

```text
T = max(0, L - N + 1)
```

例えば、100文字の連続した文字列を分割した場合は以下のようになる。

| 分割方式 | トークン数 |
|---|---:|
| Unigram | 100 |
| Bigram | 99 |
| Trigram | 98 |
| 1〜3-gram | 297 |
| 1〜5-gram | 490 |

複数の N-gram サイズを併用すると、生成されるトークン数が増加し、インデックス容量や更新コストに影響する。

なお、実際のインデックス容量は、トークンの種類数、出現頻度、位置情報、圧縮効率などにも依存する。

## 3. 全文検索における N-gram の仕組み

### 3.1 転置インデックス

全文検索では、N-gram によって生成されたトークンを転置インデックス（Inverted Index）に登録する。

転置インデックスとは、トークンをキーとして、そのトークンが出現するドキュメントを管理するデータ構造である。

以下のドキュメントを Bigram で分割する。

| ID | ドキュメント | トークン |
|---|---|---|
| 1 | 東京大学 | 東京、京大、大学 |
| 2 | 京都大学 | 京都、都大、大学 |
| 3 | 東京駅 | 東京、京駅 |

生成される転置インデックスは以下のようになる。

```mermaid
flowchart LR
    subgraph Tokens["トークン"]
        T1["東京"]
        T2["京大"]
        T3["大学"]
        T4["京都"]
        T5["都大"]
        T6["京駅"]
    end

    subgraph Documents["ドキュメント"]
        D1["ID:1 東京大学"]
        D2["ID:2 京都大学"]
        D3["ID:3 東京駅"]
    end

    T1 --> D1
    T1 --> D3
    T2 --> D1
    T3 --> D1
    T3 --> D2
    T4 --> D2
    T5 --> D2
    T6 --> D3
```

### 3.2 検索処理

「大学」という検索語が入力された場合、検索エンジンは以下の処理を行う。

```mermaid
flowchart TD
    A["検索クエリ: 大学"]
    B["文字列の正規化"]
    C["Bigram Tokenizer"]
    D["検索トークン: 大学"]
    E["転置インデックス参照"]
    F["候補ドキュメント: ID 1, 2"]
    G["スコアリング"]
    H["検索結果"]

    A --> B --> C --> D --> E --> F --> G --> H
```

すべてのドキュメントを走査する必要がないため、効率的な検索が可能になる。

### 3.3 B-tree インデックスとの違い

一般的な B-tree インデックスは、完全一致や前方一致検索に適している。

一方、N-gram インデックスは中間部分の一致検索にも活用できる。

| 検索条件 | B-tree | N-gram |
|---|---|---|
| `= '東京大学'` | 得意 | 対応可能 |
| `LIKE '東京%'` | 得意 | 対応可能 |
| `LIKE '%大学'` | 苦手 | 得意 |
| `LIKE '%京大%'` | 苦手 | 得意 |
| 類似文字列検索 | 苦手 | 実装によって対応 |
| 全文検索 | 不向き | 対応可能 |

実際に SQL の LIKE 演算子で N-gram インデックスが利用されるかどうかは、データベースの実装に依存する。

## 4. N-gram と形態素解析

### 4.1 分割方法の違い

日本語の全文検索では、N-gram と形態素解析が代表的なアプローチとなる。

「自然言語処理を学習する」という文章を解析した場合、以下のような違いがある。

```mermaid
flowchart TD
    A["自然言語処理を学習する"]

    A --> B["N-gram: Bigram"]
    A --> C["形態素解析"]

    B --> B1["自然 / 然言 / 言語 / 語処 / 処理"]
    B --> B2["理を / を学 / 学習 / 習す / する"]

    C --> C1["自然 / 言語 / 処理"]
    C --> C2["を / 学習 / する"]
```

形態素解析の分割結果は、使用する解析器や辞書によって異なる。

### 4.2 比較

| 比較項目 | N-gram | 形態素解析 |
|---|---|---|
| 分割基準 | 文字数 | 単語・形態素 |
| 言語依存性 | 低い | 高い |
| 辞書依存性 | 原則不要 | 一般に必要 |
| 未知語への対応 | 強い | 解析器に依存 |
| 新語への対応 | 強い | 辞書などに依存 |
| 部分一致 | 得意 | 苦手 |
| 単語単位の検索 | ノイズが発生しやすい | 得意 |
| 再現率 | 高くなりやすい | 分割方法に依存 |
| 適合率 | 低下する場合がある | 高くなりやすい |
| インデックス容量 | 大きくなりやすい | 比較的小さい傾向 |
| 多言語対応 | 比較的容易 | 言語別の対応が必要 |
| 代表的な実装 | Bigram、Trigram | MeCab、Kuromoji、Sudachi |

### 4.3 再現率と適合率

全文検索の品質を評価する代表的な指標として、Recall と Precision がある。

**Recall（再現率）**

検索対象となる正解ドキュメントを、どの程度取得できたかを表す。

```text
Recall = 取得できた正解数 / 全正解数
```

**Precision（適合率）**

取得したドキュメントのうち、どの程度が正解であったかを表す。

```text
Precision = 取得できた正解数 / 全取得数
```

一般に、N-gram は部分一致によって検索漏れを抑えやすい。一方、形態素解析は単語単位で検索するため、意図しない検索結果を抑制しやすい。

両者を併用することで、Recall と Precision のバランスを改善できる。

## 5. 多言語対応における N-gram

### 5.1 言語ごとの特性

言語によって単語境界、文字体系、文法構造、語形変化などが異なる。

そのため、すべての言語に対して同一の解析方式を適用することが最適とは限らない。

| 言語 | 言語特性 | 適した検索方式 |
|---|---|---|
| 日本語 | 単語間に空白がない | Bigram、形態素解析 |
| 中国語 | 単語間に空白がない | Bigram、単語分割 |
| 韓国語 | 空白・語尾変化がある | 形態素解析、N-gram |
| 英語 | 空白・語形変化がある | 単語分割、Stemming |
| ドイツ語 | 長い複合語が多い | 複合語分割、N-gram |
| フランス語 | 語形変化、アクセント記号 | Stemming、正規化 |
| タイ語 | 単語境界が不明瞭 | 辞書ベース分割、N-gram |
| アラビア語 | 語形変化、表記揺れ | 言語別解析、正規化 |

### 5.2 言語非依存のトークナイズ

N-gram は文字列の意味や文法を解析せず、文字数に基づいて分割する。

そのため、同一のアルゴリズムを複数の言語に適用できる。

以下は文字種の境界を考慮しない単純な Bigram の例である。

| 言語 | 入力 | Bigram |
|---|---|---|
| 日本語 | 全文検索 | 全文、文検、検索 |
| 英語 | search | se、ea、ar、rc、ch |
| 中国語 | 全文检索 | 全文、文检、检索 |
| 韓国語 | 검색엔진 | 검색、색엔、엔진 |
| 混在 | AI検索 | AI、I検、検索 |

```mermaid
flowchart TD
    A["日本語: 全文検索"]
    B["英語: search"]
    C["中国語: 全文检索"]
    D["韓国語: 검색엔진"]
    E["混在: AI検索"]

    A --> F["共通 Bigram Tokenizer"]
    B --> F
    C --> F
    D --> F
    E --> F

    F --> G["トークン生成"]
    G --> H[("共通検索インデックス")]
```

### 5.3 N-gram が適しているデータ

- グローバル EC サイトの商品名
- 多言語の社内文書
- SNS やチャットメッセージ
- 人名・企業名
- 製品名・ブランド名
- 型番・製品コード
- 日本語と英語が混在する技術文書
- 言語判定が困難な短い文字列

特に、固有名詞や未知語を多く含むデータでは、辞書に依存しない N-gram の特性が有効である。

## 6. Unicode 正規化

### 6.1 正規化の必要性

多言語検索では、人間にとって同じ文字に見えても、コンピューター上では異なる文字コードとして表現される場合がある。

例えば、以下の文字列はそのままでは異なる文字列として扱われる可能性がある。

- ABC
- abc
- ＡＢＣ
- ａｂｃ

これらを同一の検索対象として扱うために、文字列の正規化を行う。

### 6.2 正規化の種類

| 処理方式 | 入力例 | 出力例 |
|---|---|---|
| NFKC | ＡＢＣ | ABC |
| NFKC | ｶﾀｶﾅ | カタカナ |
| Case Folding | Apple | apple |
| アクセント除去 | Café | Cafe |
| NFKC | ① | 1 |
| NFKC | ㍿ | 株式会社 |
| かな変換 | りんご | リンゴ |
| 異体字変換 | 國際 | 国際 |
| 繁体字・簡体字変換 | 搜尋引擎 | 搜寻引擎 |

### 6.3 Unicode 正規化形式

| 形式 | 概要 |
|---|---|
| NFC | 正準分解後に正準合成 |
| NFD | 正準分解 |
| NFKC | 互換分解後に正準合成 |
| NFKD | 互換分解 |

一般的な検索用途では、全角・半角などの表記揺れを吸収できる NFKC が有効な場合が多い。

ただし、NFKC は意味のある文字の区別まで失わせる場合があるため、原文を別途保持することが望ましい。

また、アクセント除去、かな変換、繁体字・簡体字変換などは Unicode 正規化とは別の処理である。

### 6.4 文字の分割単位

多言語検索では、文字列を UTF-8 のバイト単位で分割してはならない。

以下の単位を区別する必要がある。

| 単位 | 概要 |
|---|---|
| Byte | エンコードされたバイト |
| Code Unit | UTF-16 などの符号単位 |
| Code Point | Unicode の符号位置 |
| Grapheme Cluster | 人間が認識する文字に近い単位 |

一般的な N-gram 実装では Unicode コードポイントを基準とする。

絵文字、結合文字、複雑な文字体系を扱う場合は、書記素クラスタ単位での処理も検討する。

## 7. テキスト解析パイプライン

全文検索エンジンでは、一般的に以下のような解析パイプラインを構成する。

```mermaid
flowchart TD
    A["入力テキスト: ＡＩ全文検索"]

    B["Character Filter"]
    B1["Unicode正規化"]
    B2["全角・半角統一"]

    C["正規化結果: AI全文検索"]

    D["Tokenizer"]
    D1["Bigram分割"]

    E["AI / I全 / 全文 / 文検 / 検索"]

    F["Token Filter"]
    F1["Case Folding"]
    F2["必要に応じた追加処理"]

    G["ai / i全 / 全文 / 文検 / 検索"]

    H[("Inverted Index")]

    A --> B
    B --- B1
    B --- B2
    B --> C --> D
    D --- D1
    D --> E --> F
    F --- F1
    F --- F2
    F --> G --> H
```

### 7.1 Character Filter

トークナイズ前の文字列を変換する。

主な処理は以下のとおり。

- Unicode 正規化
- 全角・半角変換
- HTML タグ除去
- 不要な制御文字の除去
- 文字列の置換

### 7.2 Tokenizer

文字列を検索可能なトークンに分割する。

代表的な方式は以下のとおり。

- N-gram Tokenizer
- Standard Tokenizer
- ICU Tokenizer
- 形態素解析 Tokenizer

### 7.3 Token Filter

生成されたトークンに対して追加処理を行う。

- Lowercase
- Case Folding
- Stemming
- Stop Words 除去
- Synonym 展開
- アクセント除去

実際にどの処理を Character Filter と Token Filter のどちらで実行できるかは、検索エンジンの実装によって異なる。

### 7.4 インデックス時と検索時の解析

```mermaid
flowchart LR
    subgraph Indexing["インデックス生成時"]
        A["ドキュメント"]
        B["Index Analyzer"]
        C["トークン"]
        A --> B --> C
    end

    subgraph Searching["検索時"]
        D["検索クエリ"]
        E["Search Analyzer"]
        F["検索トークン"]
        D --> E --> F
    end

    C --> G[("Inverted Index")]
    F --> H["検索処理"]
    G --> H
    H --> I["検索結果"]
```

インデックス生成時と検索時では、互換性のある解析ルールを使用する必要がある。

ただし、必ずしも完全に同一の Analyzer を使用する必要はない。オートコンプリートなどでは、インデックス時と検索時で異なる解析方式を使用することがある。

## 8. N-gram の課題

### 8.1 意図しない検索結果

N-gram のトークンを単純な AND 条件で検索すると、元の文字列が連続していないドキュメントも検索結果に含まれる場合がある。

例えば、「東京都」を Bigram で分割すると以下のようになる。

```text
東京都 → 東京、京都
```

| ドキュメント | 東京 | 京都 | 連続した文字列として一致 |
|---|---|---|---|
| 東京都庁 | ○ | ○ | ○ |
| 東京と京都 | ○ | ○ | × |
| 東京駅 | ○ | × | × |
| 京都駅 | × | ○ | × |

```mermaid
flowchart TD
    A["検索語: 東京都"]
    A --> B["東京 AND 京都"]

    B --> C["東京都庁"]
    B --> D["東京と京都"]

    C --> E["位置情報による検証"]
    D --> E

    E --> F["東京都庁: 一致"]
    E --> G["東京と京都: 不一致"]
```

対策としては以下が挙げられる。

- トークンの位置情報を利用したフレーズ検索
- 原文に対する部分一致の再検証
- 完全一致へのスコア加算
- 形態素解析との併用

### 8.2 短い検索語への対応

Bigram のみでインデックスを作成した場合、1文字の検索語からはトークンが生成されない。

```text
猫 → トークンなし
車 → トークンなし
検索 → 検索
```

対策として、以下の方式が考えられる。

- Unigram の併用
- 短い検索語専用インデックス
- 検索語の最小文字数制限
- 短い検索語に対する別の検索方式へのフォールバック

Unigram を併用する場合は、検索結果のノイズやインデックス容量の増加に注意する必要がある。

### 8.3 インデックス容量の増大

複数サイズの N-gram を使用すると、生成されるトークン数が増加する。

```mermaid
flowchart TD
    A["100文字のテキスト"]

    A --> B["Bigramのみ"]
    A --> C["1〜3-gram"]
    A --> D["1〜5-gram"]

    B --> B1["99トークン"]
    C --> C1["297トークン"]
    D --> D1["490トークン"]
```

インデックス容量の増大は、以下の項目に影響する。

- ストレージ使用量
- メモリ使用量
- インデックス生成時間
- 更新処理の負荷
- 検索レイテンシ
- レプリケーションコスト

固定長 N-gram では N を大きくしても生成トークン数自体は増えない。複数サイズの併用やトークンの種類数などが容量に影響する。

### 8.4 意味的な検索への非対応

N-gram は文字列の共通性に基づく検索方式であり、意味的な関連性を直接理解するものではない。

| 検索語 | ドキュメント | N-gram のみでの対応 |
|---|---|---|
| 検索 | 全文検索 | 可能 |
| search | Elasticsearch | 可能 |
| 自動車 | 車 | 固定 Bigram では困難 |
| 自動車 | automobile | 不可 |
| 人工知能 | AI | 不可 |
| スマートフォン | 携帯電話 | 困難 |

同義語や翻訳語を検索対象に含めるためには、以下の技術が必要となる。

- 同義語辞書
- クエリ拡張
- 機械翻訳
- 多言語 Embedding
- ベクトル検索

## 9. N-gram と Edge N-gram

### 9.1 分割方式の違い

通常の N-gram は文字列のすべての位置からトークンを生成する。

Edge N-gram は文字列の先頭からトークンを生成する。

```mermaid
flowchart TD
    A["search"]

    A --> B["N-gram: 2〜3"]
    A --> C["Edge N-gram: 2〜3"]

    B --> B1["se / ea / ar / rc / ch"]
    B --> B2["sea / ear / arc / rch"]

    C --> C1["se / sea"]
```

### 9.2 用途の違い

| 比較項目 | N-gram | Edge N-gram |
|---|---|---|
| 前方一致 | 対応 | 得意 |
| 中間一致 | 得意 | 非対応 |
| 後方一致 | 対応 | 非対応 |
| オートコンプリート | 対応可能 | 得意 |
| トークン数 | 多い | 比較的少ない |
| 主な用途 | 全文検索・部分一致 | 入力補完 |

Edge N-gram は、検索ボックスのオートコンプリートやサジェスト機能に適している。

## 10. 多言語検索と異言語間検索

### 10.1 Multilingual Search

多言語検索とは、複数の言語で記述されたドキュメントを検索できる仕組みである。

```mermaid
flowchart LR
    A["検索語: 検索"] --> D["日本語文書"]
    B["検索語: search"] --> E["英語文書"]
    C["検索語: 检索"] --> F["中国語文書"]
```

N-gram や言語別 Analyzer によって実現できる。

### 10.2 Cross-lingual Search

異言語間検索とは、検索語と異なる言語で記述されたドキュメントを検索できる仕組みである。

```mermaid
flowchart TD
    A["検索語: 自然言語処理"]

    A --> B["翻訳・多言語Embedding"]

    B --> C["日本語: 自然言語処理"]
    B --> D["英語: Natural Language Processing"]
    B --> E["中国語: 自然语言处理"]
    B --> F["韓国語: 자연어 처리"]
```

N-gram のみでは異言語間検索を実現できない。

### 10.3 比較

| 検索方式 | 文字列一致 | 意味一致 | 異言語間検索 |
|---|---|---|---|
| N-gram | 強い | 弱い | 非対応 |
| 形態素解析 | 強い | 限定的 | 非対応 |
| 同義語辞書 | 対応 | 限定的 | 辞書に依存 |
| 機械翻訳 | 対応可能 | 対応可能 | 対応 |
| 多言語 Embedding | 限定的 | 強い | 対応 |
| Hybrid Search | 強い | 強い | 構成に依存 |

## 11. データベース・検索エンジン別の実装

### 11.1 対応状況

| エンジン | 実装方式 | 主な用途 |
|---|---|---|
| MySQL | ngram FULLTEXT Parser | CJK 全文検索 |
| PostgreSQL | pg_trgm | 部分一致・類似文字列検索 |
| Elasticsearch | N-gram、ICU、言語別 Analyzer | 多言語全文検索 |
| OpenSearch | N-gram、言語別 Analyzer | 多言語全文検索 |
| Apache Lucene | NGramTokenizer、各種 Analyzer | 検索エンジン基盤 |

### 11.2 MySQL

MySQL では、ngram FULLTEXT Parser を使用して全文検索インデックスを構築できる。

```sql
CREATE TABLE documents (
    id BIGINT PRIMARY KEY,
    content TEXT NOT NULL,
    FULLTEXT INDEX ft_content (content)
        WITH PARSER ngram
);
```

検索処理：

```sql
SELECT *
FROM documents
WHERE MATCH(content)
      AGAINST('全文検索' IN BOOLEAN MODE);
```

MySQL の `ngram_token_size` のデフォルト値は 2 である。

変更する場合はサーバー設定の変更と対象インデックスの再構築が必要になる。

また、Natural Language Mode と Boolean Mode では、N-gram に対する検索条件の解釈が異なる。

### 11.3 PostgreSQL

PostgreSQL では、pg_trgm 拡張を利用することで、Trigram に基づく部分一致検索や類似度検索を実現できる。

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX idx_documents_trgm
ON documents
USING GIN (content gin_trgm_ops);
```

部分一致検索：

```sql
SELECT *
FROM documents
WHERE content LIKE '%全文検索%';
```

類似度検索：

```sql
SELECT
    id,
    content,
    similarity(content, '全文検索') AS score
FROM documents
WHERE content % '全文検索'
ORDER BY score DESC;
```

pg_trgm は PostgreSQL の tsvector を使用した全文検索とは異なる仕組みである。

検索語から抽出可能な Trigram が少ない場合、インデックスによる検索効率が低下する可能性がある。

### 11.4 Elasticsearch

Elasticsearch では、N-gram Tokenizer、ICU Analyzer、言語別 Analyzer などを組み合わせることができる。

| Analyzer・Plugin | 対応内容 |
|---|---|
| ngram | 汎用的な部分一致検索 |
| edge_ngram | 前方一致・入力補完 |
| cjk | CJK 向け Bigram 解析 |
| icu_analyzer | Unicode・多言語解析 |
| kuromoji | 日本語形態素解析 |
| nori | 韓国語形態素解析 |
| smartcn | 中国語の単語分割 |
| english | 英語の語幹処理 |
| arabic | アラビア語解析 |

ICU、Kuromoji、Nori、Smart Chinese などは、利用環境に応じてプラグインの導入が必要になる。

以下は Bigram と標準 Analyzer を併用するインデックス設定例である。

```json
PUT /documents
{
  "settings": {
    "analysis": {
      "tokenizer": {
        "bigram_tokenizer": {
          "type": "ngram",
          "min_gram": 2,
          "max_gram": 2,
          "token_chars": [
            "letter",
            "digit"
          ]
        }
      },
      "analyzer": {
        "bigram_analyzer": {
          "type": "custom",
          "tokenizer": "bigram_tokenizer",
          "filter": [
            "lowercase"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "content": {
        "type": "text",
        "analyzer": "standard",
        "fields": {
          "ngram": {
            "type": "text",
            "analyzer": "bigram_analyzer"
          },
          "raw": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      }
    }
  }
}
```

検索クエリ例：

```json
GET /documents/_search
{
  "query": {
    "multi_match": {
      "query": "全文検索",
      "fields": [
        "content^3",
        "content.ngram"
      ],
      "type": "best_fields",
      "operator": "and"
    }
  }
}
```

この設定は基本的な実装例であり、Unicode 正規化や言語別 Analyzer、厳密な部分一致の検証は別途追加する必要がある。

## 12. 多言語検索アーキテクチャ

### 12.1 基本方針

本格的な多言語検索システムでは、単一の解析方式に統一するのではなく、同じ原文を複数の方式でインデックス化する構成が有効である。

```mermaid
flowchart TD
    A["多言語ドキュメント"]

    A --> B["Unicode正規化"]
    B --> C["言語判定"]

    B --> D["N-gram解析"]
    C --> E["言語別Analyzer"]
    B --> F["Keyword解析"]
    B --> G["多言語Embedding"]

    D --> H[("N-gram Index")]
    E --> I[("Lexical Index")]
    F --> J[("Keyword Index")]
    G --> K[("Vector Index")]

    H --> L["検索・ランキング"]
    I --> L
    J --> L
    K --> L

    L --> M["検索結果"]
```

### 12.2 フィールド設計

| フィールド | 解析方式 | 用途 |
|---|---|---|
| content.raw | Keyword | フィールド全体の完全一致 |
| content.ngram | Bigram | 部分一致・検索漏れ防止 |
| content.ja | Kuromoji | 日本語の単語検索 |
| content.en | English Analyzer | 英語の単語検索 |
| content.zh | Smart Chinese | 中国語の単語検索 |
| content.ko | Nori | 韓国語の単語検索 |
| content.icu | ICU Analyzer | 汎用多言語検索 |
| content.vector | Multilingual Embedding | 意味・異言語間検索 |

これらは論理的なフィールド構成であり、実際には対象言語やデータ特性に応じて必要なフィールドのみを構築する。

すべての言語別 Analyzer を全ドキュメントに適用すると、不要なインデックスが増加するため、言語判定による振り分けも検討する。

### 12.3 言語判定とフォールバック

```mermaid
flowchart TD
    A["入力ドキュメント"]
    B["Unicode正規化"]
    C["言語判定"]

    A --> B --> C

    C -->|"日本語"| D["Kuromoji"]
    C -->|"英語"| E["English Analyzer"]
    C -->|"中国語"| F["Chinese Analyzer"]
    C -->|"韓国語"| G["Nori"]
    C -->|"その他・判定困難"| H["ICU Analyzer"]

    B --> I["共通N-gram Analyzer"]

    D --> J[("Lexical Index")]
    E --> J
    F --> J
    G --> J
    H --> J

    I --> K[("N-gram Index")]
```

短い検索語、固有名詞、多言語混在テキストでは、言語判定が正確に機能しない場合がある。

そのため、言語判定の結果にかかわらず、共通の N-gram フィールドを利用できる構成が有効である。

## 13. スコアリングとランキング

### 13.1 BM25

全文検索では、BM25 が代表的なランキングアルゴリズムとして利用される。

BM25 は主に以下の情報に基づいて関連度を算出する。

- TF：ドキュメント内でのトークン出現頻度
- IDF：トークンの希少性
- Document Length：ドキュメント長
- Average Document Length：平均ドキュメント長

N-gram による検索では、自然言語の単語ではなく文字列の断片がスコアリング対象となる。

そのため、単語単位の BM25 と比較して、検索意図と関連度スコアが一致しない場合がある。

### 13.2 Boosting

複数の検索フィールドを使用する場合、検索方式ごとに重みを設定する。

| 一致方式 | Boost 値の例 |
|---|---:|
| 完全一致 | 10.0 |
| フレーズ一致 | 5.0 |
| 形態素・単語一致 | 3.0 |
| N-gram 一致 | 1.0 |

```mermaid
flowchart TD
    A["検索クエリ"]

    A --> B["完全一致"]
    A --> C["フレーズ一致"]
    A --> D["単語一致"]
    A --> E["N-gram一致"]

    B --> B1["Boost: 10.0"]
    C --> C1["Boost: 5.0"]
    D --> D1["Boost: 3.0"]
    E --> E1["Boost: 1.0"]

    B1 --> F["スコア統合"]
    C1 --> F
    D1 --> F
    E1 --> F

    F --> G["ランキング"]
```

これらの値は初期設計の例であり、完全一致の結果が必ず上位になることを保証するものではない。

実際の重みは、検索ログや評価データを用いて調整する必要がある。

### 13.3 Hybrid Search

文字列検索とベクトル検索を組み合わせる方式を Hybrid Search と呼ぶ。

```mermaid
flowchart TD
    A["検索クエリ"]

    A --> B["Lexical Search"]
    A --> C["Semantic Search"]

    B --> D["N-gram・形態素解析"]
    C --> E["多言語Embedding"]

    D --> F["BM25 Ranking"]
    E --> G["Vector Similarity Ranking"]

    F --> H["Rank Fusion"]
    G --> H

    H --> I["必要に応じてReranking"]
    I --> J["最終検索結果"]
```

BM25 とベクトル類似度は異なるスコア体系を持つ。

そのため、単純にスコアを加算するのではなく、スコア正規化や RRF（Reciprocal Rank Fusion）による順位統合を検討する。

RRF は各検索方式における順位を基準として結果を統合する。

```text
RRF(d) = Σ 1 / (k + rank_i(d))
```

- d：対象ドキュメント
- k：順位の影響を調整する定数
- rank_i(d)：検索方式 i におけるドキュメント d の順位

## 14. 要件別の推奨構成

| 要件 | 推奨方式 |
|---|---|
| シンプルな日英全文検索 | Bigram＋Unicode 正規化 |
| 日本語の高精度検索 | 形態素解析＋Bigram |
| 多数の言語への対応 | ICU＋N-gram＋言語別解析 |
| 商品名検索 | N-gram＋単語検索 |
| 型番・製品コード検索 | N-gram＋Keyword |
| オートコンプリート | Edge N-gram |
| スペルミスへの対応 | Trigram 類似度・Fuzzy Search |
| 同義語検索 | Synonym Dictionary |
| 異言語間検索 | 多言語 Embedding・翻訳 |
| 大規模な文書検索 | BM25＋言語別解析 |
| 意味的な文書検索 | Vector Search |
| 総合的な検索品質向上 | Hybrid Search |

### 14.1 構成の選択

```mermaid
flowchart TD
    A["検索要件"]

    A --> B{"部分一致が必要か"}
    B -->|"Yes"| C["N-gramを導入"]
    B -->|"No"| D["単語ベース検索"]

    C --> E{"単語単位の精度が重要か"}
    D --> E

    E -->|"Yes"| F["言語別Analyzerを併用"]
    E -->|"No"| G["現在の構成を維持"]

    F --> H{"異言語間・意味検索が必要か"}
    G --> H

    H -->|"Yes"| I["多言語Embeddingを追加"]
    H -->|"No"| J["Lexical Search"]

    I --> K["Hybrid Search"]
```

## 15. 検索品質の評価

N-gram のサイズや Analyzer の構成は、理論上の特性だけで決定するのではなく、実際の検索データを用いて評価する必要がある。

### 15.1 評価指標

| 指標 | 評価内容 |
|---|---|
| Precision@K | 上位 K 件における適合率 |
| Recall@K | 上位 K 件における再現率 |
| MRR | 最初の正解ドキュメントの順位 |
| NDCG@K | 順位と関連度を考慮した検索品質 |
| Zero Result Rate | 検索結果が0件となる割合 |
| P95 Latency | 検索レイテンシの95パーセンタイル |
| Index Size | インデックス容量 |
| Indexing Throughput | インデックス生成性能 |

### 15.2 評価プロセス

```mermaid
flowchart LR
    A["検索ログ収集"]
    B["評価データセット作成"]
    C["Analyzer・N-gram設定"]
    D["検索品質・性能評価"]
    E["パラメータ調整"]
    F["本番適用"]

    A --> B --> C --> D
    D --> E --> C
    D -->|"基準達成"| F
    F --> A
```

多言語検索では、全体の平均値だけではなく、言語別、検索語の長さ別、固有名詞別、混在テキスト別などの評価も重要になる。

## 16. まとめ

N-gram は、言語固有の辞書に依存せず、文字列の部分一致検索を実現できるため、多言語全文検索における有効な基盤技術である。

一方で、以下の課題が存在する。

- 意図しない検索結果の発生
- 短い検索語への対応
- インデックス容量の増大
- 単語単位の検索精度
- 同義語・翻訳語への非対応
- 意味的な関連性の評価

そのため、多言語全文検索では以下のような役割分担が望ましい。

```mermaid
flowchart TD
    A["多言語全文検索"]

    A --> B["Unicode正規化"]
    B --> C["N-gram: 再現率の確保"]
    B --> D["言語別Analyzer: 適合率の向上"]
    B --> E["Keyword: 完全一致"]
    B --> F["Embedding: 意味・異言語間検索"]

    C --> G["ランキング・スコア統合"]
    D --> G
    E --> G
    F --> G

    G --> H["検索品質の最適化"]
```

**N-gram を検索漏れ防止の共通基盤として利用し、言語別 Analyzer によって単語検索の精度を補完する。さらに、必要に応じて多言語 Embedding を導入することで、文字列検索と意味検索を両立する。**

ただし、すべての技術を最初から導入する必要はない。対象言語、データ量、検索精度、レイテンシ、運用コストなどの要件に応じて段階的に構成を拡張することが望ましい。

## 17. 参考資料

- Unicode Standard Annex #15: Unicode Normalization Forms
  https://unicode.org/reports/tr15/

- Unicode Standard Annex #29: Unicode Text Segmentation
  https://unicode.org/reports/tr29/

- MySQL: ngram Full-Text Parser
  https://dev.mysql.com/doc/refman/8.4/en/fulltext-search-ngram.html

- PostgreSQL: pg_trgm
  https://www.postgresql.org/docs/current/pgtrgm.html

- Elasticsearch: N-gram Tokenizer
  https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-ngram-tokenizer.html

- Elasticsearch: Edge N-gram Tokenizer
  https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-edgengram-tokenizer.html

- Elasticsearch: Language Analyzers
  https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-lang-analyzer.html

- ICU: International Components for Unicode
  https://icu.unicode.org/
