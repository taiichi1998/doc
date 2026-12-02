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


## 初めて利用する開発者向け：申請から稼働まで

Backstage 自体が Azure リソースを直接作成するのではなく、Scaffolder がテンプレートを展開し、許可された SCM 操作と Pipeline を起動する。Platform API が依頼・認可・承認状態を管理する。以下は Azure DevOps を CI/CD の例とした提案であり、GitHub Actions に置き換える場合も同じ責任分界を維持する。

```mermaid
flowchart TD
  A["開発者：Entra ID で Backstage にログイン"] --> B["Create 画面：Web アプリのテンプレートを選択"]
  B --> C["アプリ名・所有チーム・環境・認証方式・構成を入力"]
  C --> D["Platform API：認可・命名・構成・重複検証"]
  D --> E{"リポジトリ作成許可済み？"}
  E -->|いいえ| F["SCM 管理者へ申請・承認"]
  E -->|はい| G["Scaffolder：テンプレート展開"]
  F -->|承認| G
  G --> H["Azure Repos または GitHub にリポジトリ生成"]
  H --> I["初期コード・Bicep・Pipeline YAML・catalog-info.yaml"]
  I --> J["CI/CD 登録・実行ID設定・保護ルール適用"]
  J --> K["IaC の PR・build・validate・what-if"]
  K --> L{"中央管理対象の依存関係はある？"}
  L -->|あり| M["CSV バッチまたは手動申請"]
  M --> N["管理部門が審査・承認・構築"]
  N --> O["承認証跡と構築結果を照合"]
  L -->|なし| P["承認済み Pipeline を起動"]
  O --> P
  P --> Q["Bicep で Azure リソース構築"]
  Q --> R["Entra 設定反映・アプリデプロイ"]
  R --> S["疎通・認証認可・監査の検証"]
  S --> T["Backstage Catalog に URL・所有者・状態を登録"]
```

否認、結果不明、構築失敗では依存する後続処理を停止する。独立した処理のみ並行実行可能。リポジトリ作成済みでもアプリ稼働済みとは扱わない。

### 1. リポジトリ生成の詳細

```mermaid
sequenceDiagram
  actor Dev as 開発者
  participant BS as Backstage Scaffolder
  participant API as Platform API
  participant SCM as Azure Repos / GitHub
  participant CI as Azure Pipelines
  participant Cat as Catalog
  Dev->>BS: テンプレート選択・入力
  BS->>API: 作成要求・利用者・構成
  API->>API: 所有者・権限・命名・承認確認
  API-->>BS: 許可された作成要求
  BS->>BS: 標準テンプレートを展開
  BS->>SCM: 限定権限の連携IDでリポジトリ作成・初期 push
  SCM-->>BS: リポジトリURL・ID
  BS->>API: URL・構成版・実行結果
  API->>CI: 許可済みの Pipeline 登録・設定
  CI-->>API: Pipeline ID
  API->>Cat: catalog-info.yaml の登録・構築待ち状態
  API-->>Dev: リポジトリURL・進捗
```

生成物の例:

```text
app-repository/
  src/
  tests/
  infra/
    main.bicep
    dev.bicepparam
    prod.bicepparam
  azure-pipelines.yml
  catalog-info.yaml
  README.md
```

SCM 側では所有チーム、アクセス権、既定ブランチ、PR 必須レビュー、CI チェックを設定する。GitHub では GitHub App 等、Azure DevOps では許可された連携 ID を使用する。作成・push・権限設定・Pipeline 登録の各権限は分離可能とし、既存プロジェクト内での作成を初期の標準とする。Scaffolder の publish/register アクションと、必要に応じたカスタムアクションを使用する。具体的なコネクター対応は PoC で確認する。

### 2. Azure リソース生成の詳細

```mermaid
flowchart TD
  A["開発者：IaC の PR"] --> B["CI：Bicep build / lint / validate / what-if"]
  B --> C["レビュー・Policy・費用・権限確認"]
  C --> D{"必要なネットワーク・ID は利用可能？"}
  D -->|いいえ| E["Platform API：依存申請を生成"]
  E --> F["既存ワークフロー：CSV または手動"]
  F --> G{"承認・構築結果確認"}
  G -->|未完了・否認| H["停止・修正・再申請"]
  G -->|完了| I["既存 subnet / DNS / ID 等の参照を取得"]
  D -->|はい| I
  I --> J["環境別 Pipeline：承認済み IaC を取得"]
  J --> K["Federated Credential で Azure に認証"]
  K --> L["ARM に Bicep デプロイを要求"]
  L --> M["App Service / SQL / Storage / Key Vault / Monitor 等"]
  M --> N["接続・RBAC・アプリ設定を反映"]
  N --> O["アプリデプロイ・スモークテスト"]
  O --> P["リソースID・URL・結果を Catalog / 台帳に反映"]
```

- 開発部門の Pipeline は許可された RG・環境だけにデプロイする。共有 VNet、Private Endpoint、DNS、Gateway、Firewall などは管理部門の責任範囲に従い、手動または管理部門 Pipeline で構築する。
- Bicep は Azure Resource Manager の宣言的構成。承認済みのパラメーター、コミット SHA、実行 ID を紐付ける。what-if は権限や実行時制約を完全には保証しない。
- 開発・本番で実行 ID と承認を分離し、本番は手動承認を基本とする。秘密情報は Key Vault を使用し、可能な限り Managed Identity でデータ面へアクセスする。
- 再実行前に既存状態を照合し、部分失敗を記録する。自動的な全削除によるロールバックは行わない。

### 3. Entra ID 設定の詳細

Entra ID の設定は (a) Backstage 利用者のログイン、(b) 新規業務アプリのユーザー認証、(c) CI/CD の Azure 実行 ID、(d) 実行時 Managed Identity の4用途を区別する。Backstage 用のアプリ登録は基盤管理者が初期構築時に設定するもので、業務アプリごとに再作成しない。

```mermaid
flowchart TD
  A["基盤管理者：Backstage 用 Entra アプリ登録"] --> B["Redirect URI・認証設定・利用者割当"]
  B --> C["Backstage：OIDC ログイン・利用者マッピング"]
  C --> D["開発者：業務アプリ作成申請"]
  D --> E["認証方式・環境・必要 API 権限を指定"]
  E --> F{"標準登録を委譲・事前承認済み？"}
  F -->|いいえ| G["ID 管理部門に申請・審査"]
  F -->|はい| H["限定 Graph 権限の ID 管理処理"]
  G -->|承認| H
  H --> I["業務アプリ登録・Service Principal 作成"]
  I --> J["Redirect URI・API Scope・App Role 等を設定"]
  J --> K{"管理者同意が必要？"}
  K -->|はい| L["権限管理者が別途審査・同意"]
  K -->|いいえ| M["Client ID・Tenant ID 等を構成管理へ返却"]
  L -->|同意済み| M
  M --> N["App Service Easy Auth / BFF / API の設定"]
  N --> O["ログイン・トークン検証・業務認可テスト"]
  P["CI/CD 用 ID：環境別の Federation と Azure RBAC"] --> N
  Q["実行時 Managed Identity：必要なデータアクセス権"] --> N
```

| 設定対象 | 設定内容 | 責任主体（案） |
|---|---|---|
| Backstage ログイン | アプリ登録、OIDC、Redirect URI、ユーザーと Catalog の対応付け | 基盤・ID管理者 |
| 業務アプリ | 環境別のアプリ登録、Service Principal、Redirect URI、必要な Scope / App Role、利用者割当 | ID管理者または委譲済み自動処理 |
| API | 必要な場合のみ API 公開、Audience、Issuer、Scope / Role の検証 | アプリ・ID管理者 |
| 管理者同意 | 必要権限とリスクの独立審査 | 正式な同意権限者 |
| CI/CD | Service Principal または対応する Managed Identity、Federated Credential、環境別 Azure RBAC | 基盤・インフラ管理者 |
| 実行時 ID | Managed Identity、Key Vault・DB・Storage などの最小権限 | インフラ・データ管理者 |

Entra アプリ登録は Microsoft Graph API 等による別の管理処理とし、通常の ARM/Bicep デプロイ権限だけで自動的に実行できると仮定しない。Graph 対応 IaC の採用も別途検証する。Graph 権限は最小化し、登録・管理者同意・Azure RBAC の権限を分離する。未委譲の場合は CSV/手動申請で登録し、正式な結果を受け取ってから後続処理を実行する。クライアントシークレットが必要な構成では Key Vault 等の保護された経路を利用する。Client ID と Tenant ID は秘密情報ではないが、設定変更は管理する。

認証成功は業務認可の成功を意味しない。BFF/Cookie と API/Bearer の構成を採用する場合は Cookie 保護・CSRF・API のトークン検証・業務権限を個別に確認する。Redirect URI は実際の公開 URL と一致させ、URL 確定前は設定完了としない。

### 4. 移行期と目標状態の違い

| 作業 | 現行制約を維持する移行期 | 制約解消後 |
|---|---|---|
| リポジトリ | 許可範囲内で自動生成、未委譲なら申請 | 標準構成はセルフサービス |
| Azure リソース | RG 内は許可済み Pipeline、共有基盤は申請 | 標準構成の事前承認・自動構築 |
| Entra | ID 管理部門へ CSV/手動申請、結果を照合 | 標準登録のみ限定 Graph 権限で自動化 |
| 管理者同意 | 必要に応じ独立した審査 | 独立審査を維持 |
| 進捗 | バッチ結果または手動証跡 | API/Event 等で同期可能 |

詳細は [ボトルネック解消戦略](bottleneck-resolution-strategy.md) を参照。CSV 入出力、代理申請、権限委譲、リポジトリ作成権限、Pipeline 登録権限、Graph 権限は未確認のため、実装済みとは扱わない。

参考: https://backstage.io/docs/features/software-templates/ / https://learn.microsoft.com/entra/identity-platform/quickstart-register-app / https://learn.microsoft.com/azure/devops/pipelines/release/configure-workload-identity / https://learn.microsoft.com/azure/azure-resource-manager/bicep/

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
