# 未来キーワード（これから覚える）

8語

## CI/CD・アーティファクト

### QUEUED / PARALLEL

CodePipeline V2 のパイプライン実行モード。パイプライン単位の設定で、ステージごとには変えられない。
- QUEUED＝実行を到着順に並べ、1件ずつ最後まで終わらせる
- PARALLEL＝複数の実行が互いに待たずに同時に進み、置き換わらない
- SUPERSEDED＝新しい実行が古い実行を追い越して置き換える（V1 の動き）

## IAM・SCP・条件キー

### BoolIfExists

条件演算子。キーがあれば値で判定し、キーがなければ「一致した」扱いにする。
- Bool はキーがないと一致しない → Deny 文なら素通りする
- 例：aws:MultiFactorAuthPresent を BoolIfExists で false の Deny にすると、長期アクセスキー（キーなし）も MFA なしのコンソール（false）も止められる
- Null はキーがあるかだけを見る

### iam:PermissionsBoundary（条件キー）

CreateRole や AttachRolePolicy のとき、指定した境界の ARN が付いているときだけ許可する条件キー。
- 境界付きのロールしか作らせないことで、開発者にロール作成を任せても権限昇格を防げる
- 境界に使えるのは管理ポリシーだけ。最終的な権限は、境界と権限ポリシーの共通部分

### 混乱した代理（aws:SourceAccount）

AWS のサービスが、他のアカウントに頼まれて自分の権限で操作してしまう問題（confused deputy）。
- S3 などのサービスプリンシパルが Lambda を呼ぶ許可では、aws:SourceArn だけでなく aws:SourceAccount も付ける
- バケット削除後に別アカウントで同じ名前のバケットが作られても、アカウント ID が違うので呼べない

## セキュリティ

### Malware Protection for S3

GuardDuty が、S3 に新しくアップロードされたオブジェクトをマルウェアスキャンする。
- 保護プランでバケット（プレフィックス）、サービスロール、タグ付けのオン / オフを指定する
- 結果は GuardDutyMalwareScanStatus タグに付く。StringNotEquals で NO_THREATS_FOUND 以外を Deny すると、安全なものだけ読ませられる（未スキャンも拒否）
- GuardDuty S3 Protection（API 操作の異常検知）や Macie（機密データ検出）とは別

## EKS（あとで）

### Amazon Detective（EKS監査ログ）

CloudTrail・フローログ・EKS 監査ログなどを自動で取り込み、エンティティの関係と時系列をグラフで見せる調査サービス。
- GuardDuty の検出結果から Detective へ移動して調べられる
- 検知・通知は GuardDuty、調査は Detective

### AMP の Alertmanager（sns_configs）

Amazon Managed Service for Prometheus で、アラートルールから出たアラートを振り分ける仕組み。
- sns_configs を書くと SNS トピックへ送れる
- SNS トピックのリソースポリシーで aps.amazonaws.com からの Publish を許可する
- ルールは namespace ごとに分けて登録する

### HPA / Cluster Autoscaler / Metrics Server

Pod 数は HPA、ノード数は Cluster Autoscaler で増減する。
- HPA は Metrics Server が集めた CPU 使用率などで Pod 数を増減する
- Cluster Autoscaler は Pending の Pod を見て ASG のノードを増やす
- EKS では Karpenter もノードの自動追加に使える
