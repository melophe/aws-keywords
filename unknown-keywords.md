# わからなかったキーワード（要点だけ）

45語

## CodeBuild

### カスタムビルドイメージ
- 標準イメージに無いツールは、ツール入りイメージをECRに置いてビルド環境に指定（サービスロールにECRのpull権限）
- ✗ 毎回installフェーズで入れる → 遅く不安定

## CodeDeploy

### AllowTraffic で止まる
- AllowTrafficはスクリプトを付けられない予約イベント。止まる原因はヘルスチェック不一致
- ログが何も無い＝スクリプトは動いていない

### インプレース＋ロードバランサー指定
- デプロイグループにターゲットグループを指定すると、更新中は自動で登録解除→終わったら再登録。スクリプト不要
- ✗ ASGのライフサイクルフックは起動・終了時だけ。SetInstanceHealthでUnhealthyにするとASGが作り直す

## ECS / ALB

### ALBの加重ターゲットグループ
- 1つのルールに複数のターゲットグループを重み付きで並べる。即反映、重み0で即ロールバック
- ✗ Route 53の加重はTTLで遅れる。パスで分けると割合にならない

## CloudFormation

### Parameters と Fn::ImportValue
- Parametersには組み込み関数を書けない。ImportValueはResourcesで使う。事前確認は変更セット
- ✗ GetAttは同じスタック内だけ。ドリフト検出は今のずれしか見ない

### 稼働中インスタンスへの設定反映
- ユーザーデータは初回起動だけ。継続反映は cfn-hup＋cfn-init か State Manager の関連付け
- ✗ ConfigはOSの中のファイルを見られない

### ネストスタックの失敗原因
- 本当の理由は子スタックに残る。describe-stacksのParentIdで子を探して StackStatusReason を見る
- ✗ NestedStackReason というフィールドは無い

## CDK

### cdk migrate --from-scan
- 既存リソースをスキャンしてCDKアプリを生成。元のリソースは管理下に入らない
- ✗ インポートすると元のリソースがスタック管理になる

### 共通部品と共通タグ
- 共通部分はConstruct、サービスごとに独立スタック、タグは Tags.of(app) で全部に付く
- ✗ NestedStackは親と一緒にしかデプロイできない

## Control Tower / Organizations

### 既存アカウントの登録を自動化
- 既存アカウントに AWSControlTowerExecution ロール → Account Factory（Service Catalog）を ProvisionProduct
- ✗ 招待＋MoveAccountは組織に入るだけで登録にならない

### 検出コントロールの非準拠を通知
- 検出コントロールをOUに有効化 → 準拠変化イベントをEventBridgeで拾ってSNS
- ✗ Security Hubのカスタムアクションは手動で押したときだけ

### 予防と検出をまとめて当てる
- Control TowerのコントロールをOUに有効にするだけ。新アカウントも自動で引き継ぐ

## Systems Manager

### 代替パッチソースと BaselineOverride
- 1回のパッチ処理で使うベースラインは1つ。リポジトリは1つのベースラインにまとめ、BaselineOverrideで指定
- ✗ パッチグループにはOSごとに1つしか関連付けられない

### パッチ適用と自動修復
- 承認範囲＝カスタムベースライン、適用＝メンテナンスウィンドウでInstall、漏れ＝Configルール＋Automationで自動修復
- ✗ Scanは調べるだけ

### GitHubから直接スクリプトを取る
- aws:downloadContent（sourceType GitHub）＋ tokenInfo は {{ssm-secure:名前}}。State Managerで定期実行

### AWS-ApplyChefRecipes
- Chefをローカルモードで実行、cookbookはS3/GitHubから。Chefサーバー不要。State Manager＋Compliance

## 高可用性・DR

### Route 53 の重み0
- 重み0は、ほかが全部異常のときだけ返る → 加重でアクティブ/パッシブ

### Aurora グローバルDB の RPO
- コミットが止まるのは「全部の」セカンダリが遅れたときだけ → 近いリージョンにセカンダリを足す

### オリジングループと Origin Shield
- 冗長化＝オリジングループ、オリジン負荷削減＝Origin Shield
- ✗ リージョナルエッジキャッシュを切るとオリジン負荷は増える

### 両リージョンで書く構成
- ECRレプリケーション＋DynamoDBグローバルテーブル＋S3のMRAPと双方向レプリケーション
- ✗ 片方向のCRRは戻らない

### Global Accelerator
- TCP/WebSocketで最寄り＋即切替。固定エニーキャストIPなのでDNSキャッシュに左右されない
- ✗ Route 53のレイテンシーは名前解決のときだけ

### AWS Backup のクロスアカウントコピー
- コピー先ボールトのポリシーで CopyIntoBackupVault 許可＋コピー元のCMKのキーポリシーで相手に許可
- ✗ AWSマネージドキーは共有できない。ボールトもキーもRAMでは共有できない

## EKS

### EBS CSI ドライバーと IRSA
- UnauthorizedOperation＝IAM側。OIDCプロバイダー → ebs-csi-controller-sa を信頼するロール → アドオンに指定
- ✗ defaultのSAに付けても届かない

### EKS のログ横断
- APIや監査はコントロールプレーンのログ、ノードはContainer Insights → Logs Insightsで横断
- ✗ CloudTrailにKubernetes内部のAPIは入らない

### Fargate 上の EKS
- インスタンスプロファイルもDaemonSetも無い → IRSAでPodに権限。APIサーバー等はコントロールプレーンのログ

### Pod ごとのメモリ
- ノードロールに CloudWatchAgentServerPolicy → Container Insights → pod_memory_utilization
- ✗ Metrics ServerはCloudWatchへ送らない

## 監視・ログ

### ロググループ別の取り込み量
- AWS/Logs の IncomingBytes（LogGroupName別）を合計・1日で見る。スキャン課金なし
- ✗ Logs Insightsはスキャン課金

### メトリクスフィルター＋ディメンション
- 常時数えてアラームにするならメトリクスフィルター。JSONのフィールドをディメンションにして分ける

### メトリクスストリーム
- メトリクスをFirehose経由でS3へ流し続ける。フィルターなしなら新しいメトリクスも自動
- ✗ サブスクリプションフィルターはログ用

### Contributor Insights
- キーごとのランキング。INSIGHT_RULE_METRIC＋異常検出アラームで「いつもと違う」を検知

### アラームの欠損データ
- notBreaching＝正常扱い、breaching＝違反扱い、ignore＝今の状態のまま、missing＝数えない
- ✗ ignoreは正常扱いではない

### EC2 の recover
- StatusCheckFailed_System＋復旧アクション。同じインスタンスID・IP・EBSのまま別ホストへ
- ✗ インスタンスステータスチェックはOS側

### Prometheus のメトリクスでスケール
- スケーリングのトリガーはCloudWatchアラームだけ → CloudWatchエージェントでカスタムメトリクスにする

### StatsD
- ローカルのCloudWatchエージェントがUDPで受けてCloudWatchへ送る
- ✗ CloudWatchのAPIは署名付きHTTPSだけ

### アカウントレベルのサブスクリプションフィルター
- PutAccountPolicy 1つで既存も今後のロググループも全部。Firehose→S3

### SQS バックログでスケール
- 可視メッセージ数÷タスク数をカスタムメトリクスにしてターゲット追跡
- ✗ CPUは滞留量に比例しない

### Config の準拠変化を通知
- Compliance ChangeイベントをEventBridgeで絞り、入力トランスフォーマーで整形してSNS

### Lambda を呼ぶ許可
- 呼ばれる許可は関数のリソースベースポリシー（add-permission）。ログが無い＝呼び出しで拒否
- ✗ 実行ロールは逆向き

## イベントソース

### SQS FIFO と Lambda の並列度
- 並列度＝アクティブなメッセージグループの数。順序を守る単位をMessageGroupIdにする

## X-Ray

### アノテーションとメタデータ
- 検索できるのはアノテーション。Lambdaではサブセグメントに付ける
- ✗ メタデータは検索に使えない

## セキュリティ・IAM

### API Gateway のリソースポリシーで組織を絞る
- 認可NONEだと呼び出し元が分からない → AWS_IAM＋SigV4署名
- ✗ SCPは組織外を止められない

### Network Firewall
- 全プロトコル・VPC全体・IP単位で遮断できるのはこれ
- ✗ WAFはHTTPだけ、SGに拒否ルールは無い

### API Gateway の mTLS
- 発行はプライベートCA、検証はカスタムドメインのトラストストア（S3）
- ✗ ステージのクライアント証明書はバックエンド向き

### 暗号化AMIを別アカウントで起動
- CMKで暗号化 → キーポリシーで許可＋AMIとスナップショットを共有 → 使う側でASGのサービスリンクロールにグラント
- ✗ aws/ebsは共有できない

### EC2 の ABAC
- 作成時はRequestTag、作成後はResourceTag。CreateTagsは起動時だけ許可、それ以外のタグ操作は拒否
