# 仕様書：知財DX海外動向調査AI

## 概要

知的財産（IP）分野におけるデジタルトランスフォーメーション（DX）の海外動向を自動調査・分析するAIシステム。特に「SaaSの死（Death of SaaS）」というパラダイムシフトに対して各社がどのような戦略で対抗しているかを継続的にモニタリング・レポートする。

---

## 背景

### SaaSの死とは

「SaaSの死」とは、生成AIエージェントの台頭により、従来SaaSが担っていた業務（データ管理、ワークフロー自動化、ドキュメント処理など）をAIエージェントが代替できるようになりつつある現象を指す。

- 従来のSaaS：ユーザーがツールを操作して業務を行う
- AIエージェント時代：エージェントが自律的に業務を完結させる
- 結果：ツールとしてのSaaSの価値が相対的に低下

### 知財DX分野への影響

| 領域 | 従来のSaaSアプローチ | AIエージェントによる代替 |
|------|---------------------|----------------------|
| 特許調査 | PatSnap、Derwent等のDB検索ツール | 自然言語による先行技術調査エージェント |
| 出願管理 | Anaqua、CPA Globalのワークフロー | 期限管理・書類生成の自動化エージェント |
| ライセンス管理 | IP管理SaaS | 契約解析・交渉支援エージェント |
| 侵害監視 | ブランド監視SaaS | 自律的なウェブ巡回・侵害検知エージェント |

---

## システム目標

1. 海外の知財DX動向（特許、商標、著作権分野）を定期的に収集・分析する
2. 「SaaSの死」に対する各社（スタートアップ・大手企業・特許庁等）の対応戦略を可視化する
3. 日本語でのサマリーレポートを生成する
4. トレンドの変化をタイムラインで追跡する

---

## 機能要件

### F-01：情報収集機能

- **対象ソース**
  - ニュースサイト（TechCrunch、IAM Media、IP Watchdog 等）
  - 学術論文（arXiv、SSRN）
  - プレスリリース（各社公式サイト）
  - SNS（LinkedIn、X/Twitter のIP関連アカウント）
  - 特許庁・WIPO等の公式発表
  - VC投資動向（Crunchbase、PitchBook）

- **収集頻度**：デイリー（毎朝9時に実行）
- **対象地域**：米国、欧州、中国、韓国、イスラエル（スタートアップ集積地）
- **対象言語**：英語（主）、中国語・韓国語（補助、翻訳して処理）

### F-02：分析・分類機能

- **トレンド分類タグ**
  - `#SaaS対抗策`：既存SaaSのエージェント化・AI統合
  - `#新興エージェント`：SaaSを置き換えるAIネイティブサービス
  - `#APIエコノミー`：エージェント向けAPI提供への転換
  - `#特許戦略`：AI関連特許の取得動向
  - `#規制動向`：各国AI・知財規制の変化
  - `#M&A`：知財AIスタートアップの買収動向

- **企業カテゴリ分類**
  - 従来型IP SaaSベンダー（Anaqua、CPA Global、Dennemeyer等）
  - AI特化スタートアップ（Clarivate AI、Patsnap Eureka等）
  - Big Tech（Google、Microsoft、Amazon）
  - 特許庁・公的機関（USPTO、EPO、JPO）

### F-03：レポート生成機能

- **週次サマリーレポート**
  - 主要ニュース TOP10
  - 注目企業の動き
  - 投資・M&A情報
  - 規制・政策アップデート

- **月次深堀りレポート**
  - テーマ別詳細分析（例：「EPOのAI対応最新状況」）
  - トレンドグラフ・ヒートマップ
  - 日本企業への示唆

- **アラート機能**
  - 重要度「高」のニュースはリアルタイム通知

### F-04：対話型Q&A機能

- 「○○社のSaaS→エージェント移行戦略を教えて」等の質問に回答
- 収集済みデータを基にRAG（Retrieval-Augmented Generation）で回答
- 情報の出典URLを必ず提示

---

## 非機能要件

| 項目 | 要件 |
|------|------|
| レスポンス時間 | Q&A応答：30秒以内 |
| 収集データ保持期間 | 2年間 |
| 言語 | 入出力：日本語。内部処理：英語 |
| セキュリティ | APIキーの環境変数管理、ログの個人情報マスキング |
| コスト上限 | Claude API：月5万円以内 |

---

## システム構成

```
┌─────────────────────────────────────────────────────┐
│                   ユーザーインターフェース              │
│              （CLI / Slack Bot / Web UI）             │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│                  オーケストレーター                    │
│              Claude claude-opus-4-6 (Agent)          │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────────┐ │
│  │収集Agent  │ │分析Agent  │ │レポート生成Agent      │ │
│  └──────────┘ └──────────┘ └──────────────────────┘ │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│                    ツール層                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────────┐ │
│  │Web検索    │ │URL取得    │ │ベクトルDB (RAG)       │ │
│  │(Tavily等) │ │(Scraping)│ │(ChromaDB/Pinecone)   │ │
│  └──────────┘ └──────────┘ └──────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

### 使用技術スタック

| 役割 | 技術 |
|------|------|
| AIモデル | Claude claude-opus-4-6（オーケストレーター）、Claude claude-haiku-4-5（分類・要約） |
| エージェントフレームワーク | Anthropic Agent SDK（Python） |
| Web検索 | Tavily API または Brave Search API |
| ベクトルDB | ChromaDB（ローカル）または Pinecone（クラウド） |
| スケジューラー | APScheduler または Celery |
| データストア | SQLite（メタデータ）+ ベクトルDB（埋め込み） |
| 通知 | Slack Webhook |
| 言語 | Python 3.11+ |

---

## エージェント設計

### 収集エージェント（Collector Agent）

```
役割：指定ソースからIP/DX関連ニュースを収集
ツール：
  - web_search(query, date_range)
  - fetch_url(url)
  - save_article(title, content, source, date, tags)
実行タイミング：毎日 09:00 JST
```

### 分析エージェント（Analyst Agent）

```
役割：収集記事を分析・分類・重要度スコアリング
ツール：
  - get_unanalyzed_articles()
  - classify_article(article_id, tags)
  - score_importance(article_id, score: 1-5)
  - extract_companies(article_id)
実行タイミング：収集完了後に自動実行
```

### レポートエージェント（Reporter Agent）

```
役割：分析済みデータからレポートを生成
ツール：
  - get_articles(date_range, tags, min_score)
  - generate_report(articles, report_type)
  - send_notification(channel, report)
実行タイミング：週次（月曜 08:00）、月次（月初 08:00）
```

### Q&Aエージェント（Q&A Agent）

```
役割：ユーザーの質問に収集データを基に回答
ツール：
  - vector_search(query, top_k)
  - get_article_detail(article_id)
実行タイミング：ユーザーリクエスト時
```

---

## データモデル

### articles テーブル

```sql
CREATE TABLE articles (
    id          TEXT PRIMARY KEY,
    title       TEXT NOT NULL,
    url         TEXT UNIQUE NOT NULL,
    source      TEXT,
    published_at DATETIME,
    collected_at DATETIME,
    content     TEXT,
    summary_ja  TEXT,           -- 日本語要約
    importance  INTEGER,        -- 1-5
    tags        TEXT,           -- JSON配列
    companies   TEXT,           -- JSON配列
    embedding_id TEXT           -- ベクトルDB参照ID
);
```

---

## 調査対象：主要動向テーマ

### テーマ1：SaaSベンダーのエージェント化戦略

各社が自社SaaSをどのようにエージェント対応させているか
- 例）Anaquaが特許管理ワークフローをAIエージェント化
- 例）Clarivateが検索APIをエージェント向けに再設計

### テーマ2：AIネイティブの知財スタートアップ

SaaSを最初から使わないエージェントファーストなサービス
- 例）特許調査を完全自動化するスタートアップ
- 例）商標監視をエージェントが自律実行

### テーマ3：Big Techの知財AI戦略

- Google：特許DBのAI統合、Gemini×Google Patents
- Microsoft：Copilot×知財業務
- Amazon：AWS上の知財AI基盤提供

### テーマ4：特許庁・公的機関の対応

- USPTO（米国特許商標庁）のAI活用方針
- EPO（欧州特許庁）のAIツール導入
- WIPO（世界知的所有権機関）のデジタル戦略

### テーマ5：投資・M&A動向

- VCの知財AI投資先
- 大手企業による知財AIスタートアップ買収

---

## 開発フェーズ

### フェーズ1（MVP）：基本収集・レポート機能
- 収集エージェント実装
- 週次レポート生成
- CLIインターフェース

### フェーズ2：分析強化
- 分析エージェント実装
- RAGによるQ&A機能
- ベクトルDB統合

### フェーズ3：通知・UI整備
- Slack通知統合
- Webダッシュボード（オプション）
- アラート機能

---

## 成果物

1. `collector_agent.py` — 収集エージェント
2. `analyst_agent.py` — 分析エージェント
3. `reporter_agent.py` — レポート生成エージェント
4. `qa_agent.py` — Q&Aエージェント
5. `scheduler.py` — 定期実行スケジューラー
6. `database.py` — データストア管理
7. `config.py` — 設定管理
8. `requirements.txt` — 依存ライブラリ
9. `.env.example` — 環境変数テンプレート

---

*作成日：2026-03-11*
*ブランチ：claude/ip-dx-trends-research-PJVnO*
