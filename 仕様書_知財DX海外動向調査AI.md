# 仕様書：SaaS業界動向調査AI（知財DX含む）

## 概要

「SaaSの死（Death of SaaS）」というパラダイムシフトに対して、SaaS業界全体の各社がどのような戦略で対抗しているかを海外情報を中心に継続的にモニタリング・分析・レポートするAIシステム。知財（IP）分野はその中の重点観察セクターの一つとして位置づける。

---

## 背景

### SaaSの死とは

「SaaSの死」とは、生成AIエージェントの台頭により、従来SaaSが担っていた業務（データ管理、ワークフロー自動化、ドキュメント処理など）をAIエージェントが代替できるようになりつつある現象を指す。

- 従来のSaaS：ユーザーがツールを操作して業務を行う
- AIエージェント時代：エージェントが自律的に業務を完結させる
- 結果：ツールとしてのSaaSの価値が相対的に低下し、ビジネスモデルの転換が迫られる

### SaaS業界全体への影響

| 業界セクター | 代表的なSaaS | AIエージェントによる代替圧力 |
|------------|------------|--------------------------|
| CRM / 営業支援 | Salesforce、HubSpot | 顧客対応・商談管理エージェント |
| HR / 採用 | Workday、Greenhouse | 採用スクリーニング・面接調整エージェント |
| カスタマーサポート | Zendesk、Intercom | 自律的な問い合わせ対応エージェント |
| マーケティング | Marketo、Pardot | コンテンツ生成・配信最適化エージェント |
| 法務 / 契約 | DocuSign、Ironclad | 契約レビュー・交渉エージェント |
| 財務 / 経理 | Expensify、Coupa | 経費処理・請求書対応エージェント |
| 開発支援 | Jira、Linear | タスク管理・コードレビューエージェント |
| **知財（IP）** | **Anaqua、PatSnap** | **特許調査・出願管理エージェント** |
| セキュリティ | Splunk、CrowdStrike | 脅威検知・インシデント対応エージェント |
| データ分析 | Tableau、Looker | 自律的なBI・レポート生成エージェント |

---

## システム目標

1. SaaS業界全体における「SaaSの死」への対応戦略を海外情報から継続的に収集・分析する
2. セクター横断的なトレンドを可視化し、共通パターンと業界固有の動きを識別する
3. 知財セクターを含む各業界の具体的な移行事例を追跡する
4. 日本語でのサマリーレポートを定期生成する
5. トレンドの変化をタイムラインで追跡し、日本企業への示唆を導出する

---

## 機能要件

### F-01：情報収集機能

- **対象ソース**
  - テック系ニュース（TechCrunch、The Information、Stratechery、a16z Blog）
  - SaaS専門メディア（SaaStr、G2、Gartner Research）
  - AI/エージェント動向（Import AI、The Batch、VentureBeat AI）
  - 業界別メディア（知財：IAM Media、IP Watchdog / 法務：Above the Law 等）
  - プレスリリース・決算レポート（各社公式サイト、SEC Filing）
  - 学術論文（arXiv、SSRN）
  - SNS（LinkedIn、X/Twitter のSaaS・AI関連インフルエンサー）
  - VC投資動向（Crunchbase、PitchBook、a16z Portfolio）

- **収集頻度**：デイリー（毎朝9時に実行）
- **対象地域**：米国（主）、欧州、イスラエル（スタートアップ集積地）、インド
- **対象言語**：英語（主）、必要に応じて翻訳処理

### F-02：分析・分類機能

- **業界セクタータグ**
  - `#CRM営業` / `#HR採用` / `#カスタマーサポート` / `#マーケティング`
  - `#法務契約` / `#財務経理` / `#開発支援` / `#知財IP`
  - `#セキュリティ` / `#データ分析` / `#その他SaaS`

- **戦略パターンタグ**（SaaSの死への対応分類）
  - `#エージェント統合`：自社製品へのAIエージェント機能埋め込み
  - `#プラットフォーム化`：エージェントが使うAPIプラットフォームへの転換
  - `#AIネイティブ競合`：既存SaaSを置き換えるエージェントファーストな新興企業
  - `#垂直統合`：データ・ワークフローを囲い込み差別化を図る戦略
  - `#コモディティ化対応`：価格競争・バンドル化・フリーミアム戦略
  - `#撤退・ピボット`：SaaSモデルからの転換・サービス終了
  - `#M&A`：AI企業の買収による機能強化
  - `#規制動向`：各国AI規制・データ保護法の影響

- **企業規模タグ**
  - `#BigTech`（Google、Microsoft、Salesforce等）
  - `#ユニコーン`（評価額10億ドル以上のSaaS企業）
  - `#スタートアップ`（シリーズC以前）
  - `#上場企業`

### F-03：レポート生成機能

- **週次サマリーレポート**
  - 主要ニュース TOP10（全セクター）
  - セクター別注目動向（表形式）
  - 投資・M&A情報
  - 注目企業の戦略アップデート

- **月次深堀りレポート**
  - 特集テーマの詳細分析（例：「Salesforceのエージェント戦略の全貌」）
  - セクター別対応成熟度マップ
  - トレンドの変化グラフ
  - 日本企業・日本市場への示唆

- **アラート機能**
  - 重要度「高」のニュース（大型資金調達、主要SaaSのピボット発表等）はリアルタイム通知

### F-04：対話型Q&A機能

- 「Salesforceはエージェント化にどう対応しているか」等の質問に回答
- 「HR系SaaSの対応戦略を横断比較して」等のセクター分析クエリに対応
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
役割：指定ソースからSaaS/AI関連ニュースをセクター横断で収集
ツール：
  - web_search(query, date_range, sector)
  - fetch_url(url)
  - save_article(title, content, source, date, sector_tags, strategy_tags)
実行タイミング：毎日 09:00 JST
```

### 分析エージェント（Analyst Agent）

```
役割：収集記事を分析・分類・重要度スコアリング
ツール：
  - get_unanalyzed_articles()
  - classify_article(article_id, sector_tags, strategy_tags)
  - score_importance(article_id, score: 1-5)
  - extract_companies(article_id)
  - identify_strategy_pattern(article_id)  -- 戦略パターン識別
実行タイミング：収集完了後に自動実行
```

### レポートエージェント（Reporter Agent）

```
役割：分析済みデータからレポートを生成
ツール：
  - get_articles(date_range, sector_tags, strategy_tags, min_score)
  - generate_report(articles, report_type)
  - generate_sector_comparison(sectors, date_range)  -- セクター横断比較
  - send_notification(channel, report)
実行タイミング：週次（月曜 08:00）、月次（月初 08:00）
```

### Q&Aエージェント（Q&A Agent）

```
役割：ユーザーの質問に収集データを基に回答（セクター横断分析も対応）
ツール：
  - vector_search(query, top_k, sector_filter)
  - get_article_detail(article_id)
  - compare_sectors(sector_list, aspect)  -- セクター比較クエリ対応
実行タイミング：ユーザーリクエスト時
```

---

## データモデル

### articles テーブル

```sql
CREATE TABLE articles (
    id           TEXT PRIMARY KEY,
    title        TEXT NOT NULL,
    url          TEXT UNIQUE NOT NULL,
    source       TEXT,
    published_at DATETIME,
    collected_at DATETIME,
    content      TEXT,
    summary_ja   TEXT,            -- 日本語要約
    importance   INTEGER,         -- 1-5
    sector_tags  TEXT,            -- JSON配列（業界セクター）
    strategy_tags TEXT,           -- JSON配列（戦略パターン）
    companies    TEXT,            -- JSON配列
    embedding_id TEXT             -- ベクトルDB参照ID
);
```

---

## 調査対象：主要動向テーマ

### テーマ1：SaaSベンダーのエージェント統合戦略（全業界横断）

各セクターの主要SaaSが自社製品をどのようにエージェント対応させているか
- 例）Salesforce：Agentforce発表、CRMエージェントへの転換
- 例）Zendesk：AIエージェントによるチケット自動解決
- 例）Workday：HR業務の自律エージェント化

### テーマ2：AIネイティブ競合の台頭

SaaSを最初から使わないエージェントファーストな新興企業の動向
- 例）営業：AI SDR（Sales Development Rep）ツールによるSalesforceの代替脅威
- 例）カスタマーサポート：Sierra、Decagon等によるZendeskへの挑戦
- 例）知財：特許調査・出願管理のフルオートメーション化

### テーマ3：Big Techのプラットフォーム化戦略

- Microsoft：Copilot Studio / Azure AI Foundry でSaaSのエージェント基盤に
- Google：Workspace AI Agentsによる業務SaaS代替
- Salesforce：Agentforce Platformでエージェント開発基盤の提供へ

### テーマ4：VC・投資家の見方

- エージェントファースト企業への投資集中トレンド
- 既存SaaSバリュエーションの変化
- a16z、Sequoia等の主要VCのSaaS vs エージェント見解

### テーマ5：規制・標準化の動向

- EU AI Act のSaaSビジネスへの影響
- エージェント間通信プロトコルの標準化（MCP、A2A等）
- データプライバシー規制とエージェントのデータアクセス問題

### テーマ6：知財（IP）セクター詳細（重点観察領域）

- 特許管理SaaS（Anaqua、CPA Global等）のAI対応状況
- 特許調査AIスタートアップの動向
- USPTO・EPO等公的機関のデジタル戦略

---

## 開発フェーズ

### フェーズ1（MVP）：基本収集・レポート機能
- 収集エージェント実装（全セクター対応）
- 週次レポート生成
- CLIインターフェース

### フェーズ2：分析強化
- 分析エージェント実装（セクター分類・戦略パターン識別）
- RAGによるQ&A機能（セクター横断比較対応）
- ベクトルDB統合

### フェーズ3：通知・UI整備
- Slack通知統合
- セクター別ダッシュボード（オプション）
- アラート機能

---

## 成果物

1. `collector_agent.py` — 収集エージェント
2. `analyst_agent.py` — 分析エージェント（セクター分類・戦略パターン識別）
3. `reporter_agent.py` — レポート生成エージェント
4. `qa_agent.py` — Q&Aエージェント（セクター横断分析対応）
5. `scheduler.py` — 定期実行スケジューラー
6. `database.py` — データストア管理
7. `config.py` — 設定管理
8. `requirements.txt` — 依存ライブラリ
9. `.env.example` — 環境変数テンプレート

---

*作成日：2026-03-11*
*最終更新：2026-03-11（スコープを知財専門からSaaS業界全体に拡張）*
*ブランチ：claude/ip-dx-trends-research-PJVnO*
