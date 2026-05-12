# Stripe × AWS リサーチサマリー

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

- Stripe が AWS と連携し、**AgentCore の決済を Privy で実現**
- AI エージェントが Stripe インフラ経由でセキュアに決済処理

### 3.4 Stripe Sessions 2025

- **セッション名**: "Seamless Shopping: AI Agents, AWS, and Stripe"
- AI エージェント × AWS × Stripe によるシームレスなショッピング体験のデモ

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

| BSP ニーズ | Stripe アラインメント |
|-----------|---------------------|
| BNID 3.0 — 決済情報を主軸に | Stripe Connect + Terminal (OMO) |
| 120万ユニーク課金ユーザー / GMV ¥1,000億 | Stripe のスケール（500M metrics/10s）＆ 99.9999% アップタイム |
| マルチチャネルでのファンエンゲージメント | Stripe Connect マルチチャネル分配（Toyota TFS パターン） |
| MACH ベースのコンポーザブルアーキテクチャ | Stripe は API-first / ヘッドレス — ネイティブ MACH コンポーネント |
| AI/エージェント連携 | AWS AgentCore + Stripe Privy（2026年5月最新） |
| 決済データからのデータドリブンインサイト | Stripe Data Pipeline + AWS Redshift/Bedrock |

---

## 8. オープンアイテム / ネクストステップ

- 門屋さんが **ProServe × Stripe 連携のグローバル事例** を追加調査依頼中
- 5/14 に BSP が Stripe 社を訪問予定
- 提案書に「決済中心」の新方針を反映する修正が必要

---

## サマリーテーブル

| # | エンゲージメント | タイプ | 主な成果 |
|---|----------------|--------|----------|
| 1 | Stripe Graviton Adoption | ProServe 直接デリバリー | $10M/年のコスト削減 |
| 2 | Stripe AI Compliance (Bedrock) | テクノロジーコラボレーション | 35%効率改善、2,060ケース処理 |
| 3 | Auto OEM Stripe/SAP | アーキテクチャパターン | 決済-ERP 統合 |
| 4 | AWS AgentCore + Stripe Privy | プロダクトパートナーシップ | AI エージェント決済 |
| 5 | Stripe Sessions 2025 | Joint go-to-market | ソートリーダーシップ |
