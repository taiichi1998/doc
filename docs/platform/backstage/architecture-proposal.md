# Backstage を活用した社内開発基盤 — 構成案

状態: 提案（未承認・未検証） / 2026-12-02

本書は一般化した参考アーキテクチャであり、特定組織の現状、固有情報、内部設定を記載しない。

## 目的
- 開発者の認知負荷、申請待ち、手作業を削減する。
- 中央管理部門の統制を維持しながら、標準構成をセルフサービス化する。
- 人間とAIが共通の開発標準・認可・監査を利用する。

## 想定課題と対策（一般的な例）
| 課題 | 対策 |
|---|---|
| ネットワーク・IDの変更申請 | 標準入力、申請書生成、承認後の実行 |
| IP割当競合 | IPAMによる正式な予約・割当 |
| 進捗不透明 | 申請IDと状態管理 |
| 部門間の情報分離 | サーバー側認可、検索・文書・APIにも適用 |
| 開発標準のばらつき | Golden Pathとバージョン管理したテンプレート |

## 全体構成
```mermaid
flowchart TD
  U[開発者] --> B[Backstage]
  A[AI / CLI] --> M[MCP / API]
  B --> P[Platform API]
  M --> P
  P --> W[申請・承認・監査]
  W --> D[開発用 Pipeline]
  W --> C[中央管理用 Pipeline]
  D --> I[Bicep / Azure]
  C --> N[Bicep / Azure / Graph API]
  N --> IP[IPAM]
```
認証は Entra ID。Backstage は UI とカタログの入口であり、実行権限の境界は Platform API と Pipeline に置く。

## 技術構成
Backstage (Catalog / Scaffolder / TechDocs / Search / Permission)、Azure App Service、Azure Database for PostgreSQL、Key Vault、Azure Repos / GitHub、Azure Pipelines、Bicep、Azure Policy、Azure Monitor、Application Insights。IPAM は Azure Virtual Network Manager 等を候補とし、既存アドレス管理との整合性を検証する。MCP は将来拡張とする。

## 処理フロー
1. 標準テンプレート選択、所有者・環境・構成入力。
2. APIで認可、命名、タグ、SKU、ポリシー、予算条件を検証。
3. リポジトリ・CI/CD・IaCを生成し、PRでレビュー。Bicep build/validate/what-ifを実施。
4. 中央管理対象の変更は申請書またはPRとして生成。API連携が存在しない場合は手動提出し、承認結果を記録する。
5. 承認済みの変更のみ、担当部門の限定権限IDで適用。Entra アプリ登録は別の Graph 権限境界で実施する。
6. デプロイ後に検証し、カタログ・監査記録を更新。失敗時は再試行・担当者対応・復旧手順へ移行する。

## ガバナンス
- 開発部門と中央管理部門の実行IDを分離。可能な限り Workload Identity Federation、最小権限、環境別IDを利用。
- Backstageの認可ポリシーとAPIの認可を実装し、カタログ・検索・TechDocs・ログ・外部サービスのアクセスを個別に検証。UI非表示だけでは保護としない。
- テンプレート変更者と実行者を分離し、許可されたアクションだけを実行する。秘密情報はリポジトリに保存しない。
- 本番・高リスク・標準外変更は承認必須。承認は変更内容に紐付け、変更後は再承認する。
- AIは承認済み操作の提案・申請を行う。自由な管理者権限を付与せず、監査と人間の承認を迂回させない。
- 共通モジュールを推奨するが、個別構成はレビュー付きで許容する。

## 導入ロードマップ
1. 既存基盤の再利用可否確認、Catalog、TechDocs、標準テンプレート、申請書生成。
2. 申請状態管理と承認連携、部門別認可の検証。
3. 中央管理部門との共同運用による承認後の自動デプロイ。
4. 低リスク標準構成の事前承認・セルフサービス。
5. MCP連携、AI支援、コスト・リソース可視化。

## 評価指標
申請から完了までの中央値/P90、手戻り率、手作業時間、標準テンプレート採用率、構築成功率、監査記録の充足率。目標は現状測定後に合意する。

## 未決事項
既存Backstageの再利用、ホスティング・ネットワーク、承認システム連携、IPAMの適合性、Graph権限、部門別情報分離、運用責任、可用性・復旧目標、費用。具体的な製品機能と実装可能性はPoCで確認する。

参考: https://backstage.io/docs/ / https://learn.microsoft.com/azure/azure-resource-manager/bicep/ / https://learn.microsoft.com/azure/governance/policy/
