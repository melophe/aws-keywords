# 未来キーワード（これから覚える）

8語

## CI/CD・アーティファクト

### QUEUED / PARALLEL

CodePipeline V2の実行モード。
- **重要ポイント**:
  - CodePipeline V2 のパイプライン実行モード
  - QUEUED＝実行を到着順に並べ、1件ずつ最後まで終わらせる
  - PARALLEL＝複数の実行が互いに待たずに同時に進む。後から来た実行が前の実行を置き換えることはない
  - SUPERSEDED＝同じステージで新しい実行が古い実行を追い越すと、古い実行は置き換えられる（V1 の動き）
  - パイプライン単位の設定で、ステージごとには変えられない
- **メモ**: パイプライン単位の設定でステージごとには変えられない。QUEUEDは到着順に1件ずつ完了、PARALLELは互いに待たず置き換わらない。

## IAM・SCP・条件キー

### BoolIfExists

条件演算子。
- **重要ポイント**:
  - BoolIfExists は条件演算子。「キーがあれば値で判定、キーがなければ一致した」扱い
  - Bool はキーがリクエストにないと一致しない → Deny 文なら素通りする
  - 例：aws:MultiFactorAuthPresent を BoolIfExists で false の Deny にすると、長期アクセスキー（キーなし）も MFA なしのコンソール（false）も止められる
  - Null はキーがあるかだけを見る
- **メモ**: 「キーがなければ一致」とみなす。Boolはキーがないと一致しないので素通りする。例: aws:MultiFactorAuthPresent を BoolIfExists で見ることで、長期アクセスキー（キーなし）もMFAなしコンソール（false）も止められる。

### iam:PermissionsBoundary（条件キー）

CreateRoleやAttachRolePolicyのとき、指定した境界のARNが付いているときだけ許可する条件。
- **重要ポイント**:
  - iam:PermissionsBoundary は条件キー。CreateRole や AttachRolePolicy などのリクエストで、指定したアクセス許可の境界（ARN）が付いているときだけ許可する
  - 境界付きのロールしか作らせないことで、開発者にロール作成を任せても権限昇格を防げる
  - 境界は管理ポリシーで、最終的な権限は境界と権限ポリシーの共通部分
  - iam:PermissionsBoundary はロールの境界を見る条件キーで、ポリシーの種類ではない
- **メモ**: 境界は管理ポリシーでもインラインでも最終的な上限になる。

### 混乱した代理（aws:SourceAccount）

S3などサービスプリンシパルがLambdaを直接呼ぶとき、SourceArnだけでなくSourceAccountも付ける。
- **重要ポイント**:
  - 混乱した代理（confused deputy）＝AWS のサービスが、他のアカウントに頼まれて自分の権限で操作してしまう問題
  - S3 などのサービスプリンシパルが Lambda を呼ぶ許可では、aws:SourceArn だけでなく aws:SourceAccount も条件に付ける
  - バケットを削除したあと、別のアカウントで同じ名前のバケットが作られても、アカウント ID が違うので呼べない
  - aws:SourceArn はリソースの ARN で絞り、aws:SourceAccount はアカウントで絞る
- **メモ**: バケット削除後に他アカウントで同名が作られるのを防ぐ。

## セキュリティ

### Malware Protection for S3

GuardDutyのS3マルウェアスキャン。
- **重要ポイント**:
  - GuardDuty Malware Protection for S3 は、S3 バケットに新しくアップロードされたオブジェクトをマルウェアスキャンする
  - 保護プランでバケット（プレフィックス）、サービスロール、タグ付けのオン / オフを指定する
  - 結果は GuardDutyMalwareScanStatus タグ（NO_THREATS_FOUND / THREATS_FOUND など）に付く
  - タグを条件にしたバケットポリシーの Deny（StringNotEquals で NO_THREATS_FOUND 以外を拒否）で、スキャン済みで安全なものだけ読ませられる（未スキャンも拒否）
  - GuardDuty S3 Protection（API 操作の異常検知）や Macie（機密データ検出）とは別
- **メモ**: 結果はGuardDutyMalwareScanStatusタグに付き、タグを条件にしたDenyで「クリーン以外は読めない」にできる（未スキャンもStringNotEqualsで拒否）。

## EKS（あとで）

### Amazon Detective（EKS監査ログ）

CloudTrail・フローログ・EKS監査ログを自動で取り込み、エンティティの関係と時系列をグラフで見せる調査サービス。
- **重要ポイント**:
  - Amazon Detective は、CloudTrail、VPC フローログ、EKS 監査ログ、GuardDuty の検出結果などを自動で取り込み、分析用のグラフを作る
  - エンティティ（ユーザー、IP、リソースなど）の関係と時系列を可視化し、原因調査を助ける
  - GuardDuty の検出結果から Detective へ移動して調べられる
  - 検知・通知は GuardDuty、調査は Detective

### AMP の Alertmanager（sns_configs）

Amazon Managed Service for Prometheusのアラート振り分け。
- **重要ポイント**:
  - Amazon Managed Service for Prometheus（AMP）の Alertmanager は、Prometheus のアラートルールで発生したアラートを振り分ける
  - sns_configs を書くと SNS トピックへ送れる
  - SNS トピックのリソースポリシーで aps.amazonaws.com からの Publish を許可する必要がある
  - ルールは namespace ごとに分けて登録する
- **メモ**: sns_configsでSNSへ送り、トピックのリソースポリシーでaps.amazonaws.comを許可する。

### HPA / Cluster Autoscaler / Metrics Server

Pod数はHPA（Metrics ServerのCPU使用率）、ノードはCluster Autoscaler（PendingのPodを見てASGを増やす）。
- **重要ポイント**:
  - HPA（Horizontal Pod Autoscaler）は Pod の数を増減する。Metrics Server が集めた CPU 使用率などを使う
  - Cluster Autoscaler は、リソース不足で Pending になった Pod を見て、ASG のノードを増やす
  - EKS では Karpenter もノードの自動追加に使える
  - Pod を増やす＝HPA、ノードを増やす＝Cluster Autoscaler、と役割を分ける
