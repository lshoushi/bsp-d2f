# Stripe ProServe（Amazon，AWS）関連事例調査結果

## 1. AWS × Stripe パートナーシップ概要

| 項目 | 詳細 |
|------|------|
| 基盤 | Stripe ソリューションは **100% AWS 上で稼働** |
| SCA | 2025年5月に Strategic Collaboration Agreement (戦略的協業契約) 締結 |
| Co-sell | AWS セラーは直接 Stripe 販売でも SaaS Co-sell Benefits (SCB) を獲得可能 |
| パートナーシップサイクル | (1) Stripe as AWS Customer → (2) Co-innovation → (3) Co-sell Motion |
| MACH Alliance | Stripe は Mindcurv の MACH Accelerator（AWS Marketplace）にパートナーとして登録 |

---

## 2. カスタマーリファレンス

### 2.1 Toyota Financial Services (TFS)

- **概要**: "One Platform for Global Money Movement" — Stripe Connect を活用し、複数チャネル（オンライン、ディーラー、Toyotaアプリ、車載）での顧客決済を実現。グローバル（AU, US, UK 銀行）の Toyota 関連エンティティ・パートナーへの決済分配を実施。
- **引用**: *"Stripe is taking the entire complexity of moving money around and solving this in a very future safe way. This is one of those partnerships that is fairly rare in technology, but it's deep."* — Tobi Lütke, CEO, Shopify

### 2.2 Splunk（Stripe + SAP 連携）

- カスタム開発のタイムラインを **75% 短縮**
- B2B Payments with SAP Digital Payments & Stripe によるリファンド処理の自動化

### 2.3 Kobalt（音楽パブリッシャー）

- **概要**: ニューヨーク拠点の独立系音楽パブリッシャー Kobalt が、AWS パートナー Stripe と連携し、音楽ビジネス向けの信頼性高いデジタルプラットフォームを構築。

### 2.4 Auto OEM（JLR）

- Stripe 決済処理を SAP BTP/ERP と統合
- 自動照合（reconciliation）・精算（settlement）を実現
- Stripe + SAP + AWS アーキテクチャパターンのデモンストレーション

### 2.5 MAN SimplePay（商用車デジタル決済プラットフォーム）

**概要**: MAN Truck & Bus（TRATON SE 傘下、売上€109億）が Stripe および bp と連携して開発した、**商用車向け初のデジタル決済プラットフォーム**。車両のテレマティクスおよびインフォテインメントシステムを通じて、現金・物理カード不要の自動決済を実現。

| 項目 | 詳細 |
|------|------|
| **顧客** | MAN Truck & Bus（TRATON SE）— ミュンヘン、ドイツ |
| **業界** | 自動車 / 商用車 |
| **コネクテッドフリート** | ~300,000 台 |
| **パートナー** | Stripe（決済処理・オーケストレーション）、bp（燃料決済） |
| **リファレンスステータス** | Public（Referenceable Statement、2022年） |
| **リージョン** | AWSI（International） |

#### Stripe の役割

Stripe は SimplePay の**決済処理・オーケストレーション層**として機能：
- 車両テレマティクスによってトリガーされるトランザクション処理（給油、サービシング）
- フリートマネージャーとサービスプロバイダー間の決済承認ワークフロー
- 燃料ステーション（bp 連携）およびワークショップでのキャッシュレス・カードレス決済

#### 主な成果

- ✅ 決済承認・処理の完全自動化
- ✅ より高速・効率的かつセキュアな決済
- ✅ TCO（総保有コスト）の可視化向上
- ✅ 修理の迅速化
- ✅ ドライバーの現金・物理カード不要化

#### 顧客の声

> *"ドライバーの唯一のタスクはトラックに給油することで、ポンプのロック解除と決済に関するすべてはシステムが自動的に処理します。"*
> — **Johannes Huber**, Project Lead for MAN SimplePay at MAN

#### 公開リファレンス

- [AWS Case Study — MAN Trucks](https://aws.amazon.com/solutions/case-studies/man-trucks-case-study/)

---

## 3. Stripe × ProServe コラボレーション

### 3.1 Stripe Graviton Adoption（PCSR 2023, AMER US West）

| 項目 | 内容 |
|------|------|
| **課題** | パンデミック中に EC2 フットプリントが **5倍に増加**。コスト抑制と顧客体験向上のため Graviton 導入が必要だが、数百のワークロードにスケールする方法がなかった |
| **ソリューション** | ProServe がチームを配置し、マルチアーキテクチャパイプライン自動化を構築。x86 と Graviton の EC2/コンテナイメージの両方をシームレスにビルド・デプロイ可能に |
| **成果** | 年間 **$10M のコスト削減** を予測 |

### 3.2 Stripe AI Compliance（AWS Bedrock）

- **タイトル**: "StripeがAWS Bedrockで実現したAIエージェント活用のコンプライアンス業務革新"（IND3300）
- **規模**: 2,060件のコンプライアンスケースを処理
- **効率化**: **35% の改善**
- **課題**: リスクファクターレビューワークフローにおける手動プロセスのボトルネック
- **技術**: AWS Bedrock による AI エージェント実装

### 3.3 AWS AgentCore + Stripe Privy（2026年5月）

**概要**: AWS が Amazon Bedrock AgentCore の新機能として「AgentCore Payments」を発表（2026年5月7日）。Stripe 傘下の Privy（ウォレットインフラ企業）が決済基盤を提供し、AI エージェントが自律的にオンライン決済を実行可能にする。

> *"For agents to become meaningful economic actors, they need a way to hold and spend money."*
> — Henri Stern, CEO, Privy (a Stripe company)

#### アーキテクチャ・仕組み

```
[エンドユーザー]
    │  (1) ウォレットに資金補充（フィアット or ステーブルコイン）
    │  (2) セッション単位の支出上限を設定
    ▼
[Stripe Privy Wallet]
    │
    │  ※ 支出上限内ではユーザー介入(Interruption)不要
    │    → エージェントが自律的に決済を実行
    ▼
[AI Agent (Bedrock AgentCore)]
    │
    ▼  有料リソースへアクセス → HTTP 402 "Payment Required" を受信
[x402 Protocol Handler]
    │
    ▼  ウォレット認証 & 支出制限チェック（自動・ユーザー確認なし）
[Stripe Privy Wallet から USDC 送金]
    │
    ▼  Settlement（Base / Solana チェーン上）
[コンテンツ/API/MCP Server/他エージェント]
```

#### ユーザー介入（Interruption）モデル

| フェーズ | 誰が行うか | ユーザー介入 | 説明 |
|---------|-----------|:----------:|------|
| ウォレット接続・設定 | **開発者** | — | AgentCore SDK またはコンソールからエージェントに Stripe Privy ウォレットを接続 |
| ウォレットへの資金補充 | **エンドユーザー** | ✅ 必要 | クレジットカード（フィアット）またはステーブルコイン（USDC）でウォレットに入金 |
| 支出上限の設定 | **開発者 or エンドユーザー** | ✅ 必要 | セッション単位の支出上限を事前に設定 |
| 個別取引の実行 | **AI エージェント** | ❌ 不要 | 支出上限内であればエージェントが自律的に決済。**都度のユーザー承認は不要** |
| 支出上限超過時 | — | ✅ 必要 | 上限に達した場合はエージェントの取引が停止し、ユーザーの再承認または上限引き上げが必要 |

> **ポイント**: AgentCore Payments の設計思想は「事前に支出上限を設定し、その範囲内ではエージェントが自律的に取引する」というモデル。個別取引ごとの Human-in-the-Loop 確認は不要であり、これによりエージェントの即時性・スケーラビリティを確保している。

#### 主要特徴

| 項目 | 詳細 |
|------|------|
| **決済トリガー** | HTTP 402 "Payment Required" レスポンスを受信すると、x402 プロトコルが自動で決済フローを処理 |
| **ウォレット接続** | **開発者**が AgentCore SDK またはコンソールからエージェントに Stripe Privy ウォレットを接続（※設定は開発者、資金補充はエンドユーザー） |
| **ファンディング** | **エンドユーザー**がステーブルコイン（USDC）またはクレジットカード（フィアット）経由で資金補充 |
| **支出制御** | セッションレベルの支出上限設定により、エージェントの暴走を防止（上限内は自律動作） |
| **決済対象** | Web コンテンツ、API、MCP サーバー、他の AI エージェントへのアクセス＆決済 |
| **Settlement** | Base および Solana チェーン上で USDC ステーブルコイン決済 |
| **プロトコル** | x402（HTTP 402 ベースのオープン決済プロトコル）を初期サポート |
| **パートナー** | Coinbase（CDP ウォレット）も代替オプションとして提供 |

#### 早期採用事例

- **Warner Bros. Discovery**: Bedrock AgentCore をテスト中。エージェント主導のトランザクションによるプレミアムコンテンツ（ライブスポーツ、大型エンタメリリース）の収益化を検討。

#### BSP への示唆

- ファンコミュニティ向け AI エージェントが、限定コンテンツや商品の購入を自律的に代行する未来の可能性
- MCP サーバー間の決済により、パートナーエコシステムとのマイクロトランザクション基盤を構築可能

---

### 3.5 MAN SimplePay（DI → PACE → ProServe パイプライン）

**概要**: MAN Truck & Bus 向けに、AWS Digital Innovation → PACE → ProServe の3段階パイプラインで商用車デジタル決済プラットフォームを構築。Stripe が ISV パートナーとして決済インフラを提供。

#### エンゲージメントタイムライン

| フェーズ | 時期 | 内容 |
|---------|------|------|
| **1. Digital Innovation (DI)** | 2021年6月〜 | Working Backwards で顧客課題をフレーミング。MAN VP of Digital Services がスポンサー |
| **2. PACE (Prototyping)** | 2021〜2022年 | ラピッドプロトタイプ構築（コードネーム: "Jupiter — Seamless Vehicle Servicing"）。フィージビリティ検証 |
| **3. IAA 発表** | 2022年9月 | International Motor Show で SimplePay を初公開 |
| **4. ProServe Build** | 2022〜2023年 | **$1M** の ProServe エンゲージメントでプロダクション構築 |
| **5. ローンチ** | 2023年〜 | UK市場でベータ版、新規コネクテッドサービスのオンボーディング計画 |

#### 商業インパクト

| 指標 | 値 |
|------|-----|
| ProServe 収益 | **$1M** |
| 生成 ARR | **$1.1M** |

#### 再現可能なエンゲージメントモデル

```
[1. Digital Innovation]  Working Backwards で顧客課題をフレーミング
        │
        ▼
[2. PACE]  ラピッドプロトタイプで De-risk & Trust 獲得
        │
        ▼
[3. ProServe]  プロダクション構築（$1M）
        │
        ▼
[4. ISV Partner (Stripe)]  決済インフラ提供
        │
        ▼
[Result]  新規 AWS ワークロード + 継続 ARR ($1.1M)
```

> *"The rapid prototyping phase was one of the project's highlights. Working with the AWS team gave us the confidence to move ahead and build the product."*
> — Kashif, MAN team member

#### BSP への示唆

- **DI → PACE → ProServe** モデルは、BSP のような大規模エンタープライズ案件で再現可能
- IoT/テレマティクスによる自動決済トリガーは、BSP のイベント・物販・デジタルコンテンツ購入にも応用可能
- Stripe を ISV パートナーとして組み込み、ProServe がシステム構築を担当する協業パターンを提案材料に活用可能

---

### 3.6 Stripe Sessions 2025 — "Seamless Shopping: AI Agents, AWS, and Stripe"

**概要**: Stripe の年次カンファレンス「Stripe Sessions 2025」における AWS との共同セッション。小売業界における AI エージェントのライブデモを通じて、エージェントコマースの具体的な統合手法と実装アーキテクチャを紹介。

#### セッション情報

| 項目 | 詳細 |
|------|------|
| **セッション名** | "Seamless Shopping: AI Agents, AWS, and Stripe" |
| **スピーカー** | Kalyani Koppisetti (Principal Partner Solutions Architect, Payments, AWS) ほか |
| **テーマ** | AI エージェントによる小売業のフリクションレスな購買体験の実現 |
| **対象業界** | リテール（小売） |

#### デモアーキテクチャ

セッションで披露されたライブデモの構成：

```
[ユーザー] → [AI Agent]
                │
                ├── Amazon Bedrock (Knowledge Base)
                │     └── 商品カタログ → ベクトル化 → 商品レコメンド
                │
                ├── AWS Lambda
                │     └── Stripe Checkout API 呼び出し
                │
                └── Stripe Checkout Sessions API
                      └── 配送・税計算・決済処理
```

1. **商品カタログの知識ベース化**: Amazon Bedrock を使用して商品情報をナレッジベースに変換し、エージェントがアクセス可能に
2. **エージェントによる商品提案**: ユーザーとの対話から最適な商品を絞り込み・提案
3. **Stripe API 経由のチェックアウト**: AWS Lambda から Stripe Checkout Sessions API を呼び出し、配送・税金計算を含む決済を完了

#### Agentic Commerce Suite との関連

このセッションの内容は、2025年12月に Stripe が正式発表した **Agentic Commerce Suite** の基盤となった：

| コンポーネント | 説明 |
|--------------|------|
| **Agentic Commerce Suite** | AI エージェント経由で商品を販売するための完全ソリューション（2025年12月発表） |
| **Agent Commerce Protocol (ACP)** | エージェントコマースのオープン標準仕様 |
| **Checkout Sessions API** | 配送・税金・決済を一括処理するエージェント対応チェックアウト |
| **Link Agent Wallet** | エージェントが安全に決済資格情報を保持するウォレット |
| **Stripe Radar (エージェント対応)** | 信頼できるエージェントとボットを区別する不正検知 |
| **パートナー** | Google, commercetools 等と連携。4大 AI プラットフォームでエージェントチェックアウトを展開 |

#### BSP への示唆

- BSP 商品カタログを Bedrock ナレッジベース化し、ファン向け AI コンシェルジュとして活用可能
- Stripe Checkout Sessions API により、エージェント経由でもセキュアな決済フローを実現
- Agentic Commerce Suite を活用すれば、AI エージェント経由の新規販売チャネルを迅速に構築可能

---

## 4. Stripe + SAP on AWS — エンタープライズ決済変革

**出典**: APN Blog, 2026年4月

### ユースケース

1. **B2B Payments with SAP Digital Payments & Stripe** — Splunk が開発タイムラインを 75% 短縮、リファンド処理を自動化
2. **Modern Business Models** — サブスクリプション/従量課金をエンタープライズ財務システムと統合
3. **Data-Driven Insights** — Stripe 決済データと SAP ビジネスデータを AWS 上で統合（Amazon Redshift, Amazon Bedrock）

### インパクト

- Stripe 導入企業は平均 **11.9% の収益増加**（決済受入率の向上）
- **99.9999% のアップタイム信頼性**

---

## 5. Stripe 技術ケイパビリティ

| ケイパビリティ | 説明 |
|--------------|------|
| **Stripe Connect** | マーケットプレイス向け — 売り手/サービスプロバイダーへの決済受入・支払い（スケーラブル、プログラマブル、コンプライアンス対応） |
| **Stripe Terminal** | オンライン + オフライン（OMO）の統合決済管理 |
| **Stripe Billing** | サブスクリプション/従量課金 + エンタープライズシステム統合 |
| **Stripe Data Pipeline** | 決済データとビジネスデータの統合（Amazon Redshift, Bedrock） |
| **Stripe Identity** | オンライン本人確認 |

---

## 6. Stripe Observability at Scale

- ~3,000 エンジニア / 360 チーム
- 10秒ごとに **5億メトリクス** を生成
- Amazon Managed Service for Prometheus / Amazon Managed Grafana を活用
- スケーラブルなモニタリングソリューションを AWS 上に構築

---

## 7. BSP（バンダイスピリッツ）プロジェクトとの関連性

BSP の新方針は **「決済（payments）」を中心** に据える方向（5/11 顧客 MTG より）：

| BSP ニーズ | Stripe アラインメント | 参考事例 |
|-----------|---------------------|---------|
| BNID 3.0 — 決済情報を主軸に | Stripe Connect + Terminal (OMO) | Toyota TFS |
| 120万ユニーク課金ユーザー / GMV ¥1,000億 | Stripe のスケール（500M metrics/10s）＆ 99.9999% アップタイム | Stripe Observability |
| マルチチャネルでのファンエンゲージメント | Stripe Connect マルチチャネル分配 | Toyota TFS |
| MACH ベースのコンポーザブルアーキテクチャ | Stripe は API-first / ヘッドレス — ネイティブ MACH コンポーネント | — |
| AI/エージェント連携 | AWS AgentCore + Stripe Privy（2026年5月最新） | Warner Bros. Discovery |
| 決済データからのデータドリブンインサイト | Stripe Data Pipeline + AWS Redshift/Bedrock | Splunk + SAP |
| IoT/デバイス連動の自動決済 | Stripe 決済オーケストレーション + テレマティクス連携 | **MAN SimplePay** |
| ProServe エンゲージメントモデル | DI → PACE → ProServe + Stripe（ISV） | **MAN SimplePay** ($1M PS / $1.1M ARR) |

---

## サマリーテーブル

| # | エンゲージメント | タイプ | 主な成果 |
|---|----------------|--------|----------|
| 1 | Stripe Graviton Adoption | ProServe 直接デリバリー | $10M/年のコスト削減 |
| 2 | Stripe AI Compliance (Bedrock) | テクノロジーコラボレーション | 35%効率改善、2,060ケース処理 |
| 3 | Auto OEM Stripe/SAP | アーキテクチャパターン | 決済-ERP 統合 |
| 4 | AWS AgentCore + Stripe Privy | プロダクトパートナーシップ | AI エージェント決済 |
| 5 | **MAN SimplePay** | **DI → PACE → ProServe** | **ProServe $1M / ARR $1.1M** |
| 6 | Stripe Sessions 2025 | Joint go-to-market | ソートリーダーシップ |

---

## 付録: Stripe 機能・サービス概要

本ドキュメントで参照されている Stripe の主要機能・サービスの概要を以下にまとめる。

### Stripe Payments（コア決済プラットフォーム）

Stripe の中核となるグローバル決済処理プラットフォーム。100 以上の決済手段（クレジットカード、デビットカード、Apple Pay、Google Pay、コンビニ決済、銀行振込等）をサポートし、最適化されたチェックアウト体験を提供する。

| 特徴 | 詳細 |
|------|------|
| 決済手段 | 100+ のグローバル決済手段に対応 |
| 決済最適化 | 動的な決済手段の表示順最適化、ワンクリック決済（Link） |
| 統合ペイアウト | 複数の決済手段・通貨をまたいだ統合入金 |
| セキュリティ | PCI DSS Level 1 準拠、3D Secure、Stripe Radar による不正検知 |
| グローバル対応 | 135+ 通貨、46+ カ国で利用可能 |

---

### Stripe Connect

マーケットプレイスやプラットフォームビジネス向けの決済インフラ。売り手・サービスプロバイダーのオンボーディングから決済受入、分配・支払いまでをエンドツーエンドで処理する。

| 特徴 | 詳細 |
|------|------|
| マルチパーティ決済 | 購入者からの集金 → プラットフォーム手数料控除 → 売り手への自動分配 |
| グローバルペイアウト | 50+ カ国への送金、135+ 通貨対応 |
| オンボーディング | KYC/AML コンプライアンスを含む売り手の自動審査・登録 |
| 柔軟なアカウントタイプ | Standard / Express / Custom の3種類から選択可能 |
| スケーラビリティ | プログラマブル API によるマルチチャネル分配（Toyota TFS パターン） |
| 税務対応 | 米国 1099 自動生成、グローバル税計算 |

---

### Stripe Terminal

オンラインとオフライン（対面）の決済を単一のプラットフォームで統合管理するための SDK・ハードウェアソリューション。OMO（Online Merges with Offline）戦略の実現に最適。

| 特徴 | 詳細 |
|------|------|
| 統合管理 | オンライン決済と対面決済を1つの Stripe アカウントで一元管理 |
| 対応デバイス | 事前認証済みカードリーダー、Tap to Pay（iPhone / Android） |
| SDK | JavaScript, iOS, Android, React Native SDK を提供 |
| セキュリティ | エンドツーエンド暗号化（E2EE）または ポイントツーポイント暗号化（P2PE）、EMV 認証 |
| カスタマイズ | スプラッシュスクリーン、顧客入力収集、POS アプリの直接実行 |
| 統合レポート | オンライン・オフライン横断のレポーティングと照合（reconciliation） |

---

### Stripe Billing

サブスクリプションおよび従量課金のライフサイクルを管理する請求プラットフォーム。15 以上のプリビルト料金モデルに対応し、ノーコードでの設定も可能。

| 特徴 | 詳細 |
|------|------|
| 料金モデル | 定額、従量課金、段階制、ハイブリッド等 15+ のプリビルトモデル |
| サブスクリプション管理 | 作成、トライアル、請求書生成、決済回収、更新、解約の全ライフサイクル |
| 請求書 | Stripe ホスト型インボイスのノーコード作成・カスタマイズ・送付 |
| Revenue Recovery | Smart Retries、督促メール、自動回収による収益リテンション |
| エンタープライズ統合 | SAP 等の基幹システムとの連携、営業主導契約への対応 |
| 分析 | MRR、チャーン、LTV 等のサブスクリプション分析ダッシュボード |

---

### Stripe Data Pipeline

Stripe の決済データを自社のデータウェアハウスやクラウドストレージに直接同期するマネージドデータパイプライン。サードパーティ ETL ツール不要で、セキュアかつ完全なデータ連携を実現。

| 特徴 | 詳細 |
|------|------|
| 直接同期 | Stripe → データウェアハウス / クラウドストレージへの直接パイプライン（ETL 不要） |
| 対応先 | Amazon Redshift, Snowflake, Google BigQuery, Amazon S3 等 |
| データセット | 決済、サブスクリプション、顧客、請求書等の構造化データ |
| 鮮度 | テーブルごとに最適化されたスケジュールで自動更新 |
| セキュリティ | Stripe 直営パイプラインによるデータの完全性・セキュリティ保証 |
| ユースケース | BI ダッシュボード、AI/ML モデル学習、財務レポート、クロスシステム分析 |

---

### Stripe Identity

Stripe の KYC インフラ上に構築されたオンライン本人確認サービス。ユーザーの身元をリアルタイムで検証し、不正アクセスや規制要件への対応を支援する。

| 特徴 | 詳細 |
|------|------|
| 検証方式 | 身分証明書（パスポート、運転免許証等）の撮影 + セルフィー照合 |
| AI/ML | 機械学習による文書真正性判定、顔照合、第三者データベースとのクロスチェック |
| ホスト型フロー | Stripe ホスト型の検証 UI（開発工数の削減） |
| グローバル対応 | 33+ カ国の身分証明書に対応 |
| ユースケース | 高リスク操作前の追加認証、アカウント登録時の KYC、不審行為検知時の再認証 |
| 統合 | Stripe Payments / Connect との連携で決済フローにシームレスに組込み可能 |

---

### Stripe Privy（AWS AgentCore 連携）

AI エージェントが自律的に決済を行うためのウォレットインフラストラクチャ。2026年5月に AWS AgentCore Payments の一部として発表された最新サービス。

| 特徴 | 詳細 |
|------|------|
| 概要 | AI エージェントが自律的にオンライン決済を実行するためのウォレット基盤 |
| 仕組み | 開発者が Stripe Privy ウォレットを資金源として接続 → セッション単位の利用上限設定 → エージェントが自律的に取引 |
| 対応決済 | ステーブルコイン、クレジットカード（フィアット）経由のファンディング |
| セキュリティ | セッションレベルの支出制限、Stripe のセキュリティインフラ上で動作 |
| ユースケース | Web コンテンツ・API・MCP サーバー・他エージェントへの即時アクセス＆決済 |
| パートナー | AWS Amazon Bedrock AgentCore との統合（プレビュー） |
