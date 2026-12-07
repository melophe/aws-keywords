# 未来キーワード（これから覚える）

13語

## 高可用性・DR・スケーリング

### スイッチオーバー

セカンダリが最新まで同期してから役割を入れ替える計画切替。
- **メモ**: RPOゼロで、旧プライマリは自動でセカンダリになる（障害時のフェイルオーバーとは別）。

### 静的安定性

AZがN個なら各AZに必要量の1/(N-1)をあらかじめ置く考え方。
- **メモ**: 1つ落ちても残りで足り、障害後の起動やスケールアウトを待たない。

### CapacityProviderReservation

ECSマネージドスケーリングが出す予約率。
- **メモ**: PROVISIONING中のタスクも数えてインスタンスを足す。セットで覚えるのはマネージド終了保護（タスクが乗っているインスタンスだけスケールイン保護）。

## 監視・ログ・イベント

### Contributor Insights

メトリクスをキー単位の上位ランキングにする機能。
- **メモ**: DynamoDBのホットパーティション調査の定番（GSIごとにも有効化できる）。

## CI/CD・アーティファクト

### QUEUED / PARALLEL

CodePipeline V2の実行モード。
- **メモ**: パイプライン単位の設定でステージごとには変えられない。QUEUEDは到着順に1件ずつ完了、PARALLELは互いに待たず置き換わらない。

## IAM・SCP・条件キー

### BoolIfExists

条件演算子。
- **メモ**: 「キーがなければ一致」とみなす。Boolはキーがないと一致しないので素通りする。例: aws:MultiFactorAuthPresent を BoolIfExists で見ることで、長期アクセスキー（キーなし）もMFAなしコンソール（false）も止められる。

### iam:PermissionsBoundary（条件キー）

CreateRoleやAttachRolePolicyのとき、指定した境界のARNが付いているときだけ許可する条件。
- **メモ**: 境界は管理ポリシーでもインラインでも最終的な上限になる。

### 交代ユーザー戦略 / AWSPREVIOUS

Secrets Managerがユーザーを2つ使い、使っていない側のパスワードだけを変えるローテーション。
- **メモ**: 古い値を持つ接続はAWSPREVIOUS側のままで切れない。

### 混乱した代理（aws:SourceAccount）

S3などサービスプリンシパルがLambdaを直接呼ぶとき、SourceArnだけでなくSourceAccountも付ける。
- **メモ**: バケット削除後に他アカウントで同名が作られるのを防ぐ。

## セキュリティ

### Malware Protection for S3

GuardDutyのS3マルウェアスキャン。
- **メモ**: 結果はGuardDutyMalwareScanStatusタグに付き、タグを条件にしたDenyで「クリーン以外は読めない」にできる（未スキャンもStringNotEqualsで拒否）。

## EKS（あとで）

### Amazon Detective（EKS監査ログ）

CloudTrail・フローログ・EKS監査ログを自動で取り込み、エンティティの関係と時系列をグラフで見せる調査サービス。

### AMP の Alertmanager（sns_configs）

Amazon Managed Service for Prometheusのアラート振り分け。
- **メモ**: sns_configsでSNSへ送り、トピックのリソースポリシーでaps.amazonaws.comを許可する。

### HPA / Cluster Autoscaler / Metrics Server

Pod数はHPA（Metrics ServerのCPU使用率）、ノードはCluster Autoscaler（PendingのPodを見てASGを増やす）。
