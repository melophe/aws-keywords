# キーワード

301語

## CodePipeline

### ステージ / アクション

パイプラインはステージの中にアクションを並べる構造。アクションの種類は Source / Build / Test / Deploy / Approval / Invoke の6つ。

### Approval（手動承認）

アクションの種類は Source / Build / Test / Deploy / Approval / Invoke の6つ。手動承認は Approval アクションで、承認されるまでステージが止まる（最長7日）。

### runOrder

runOrder＝同じステージ内のアクションの順番（小さい順、同じ番号は並列、前の番号が全部成功してから次へ）。1ステージにまとめるなら runOrder 1・2・3、ステージを分けるなら不要。

### 変更セット（CHANGE_SET_REPLACE / EXECUTE）

CHANGE_SET_REPLACE＝変更セット作成、CHANGE_SET_EXECUTE＝実行、CREATE_UPDATE、DELETE_ONLY）で動きを切り替える。

### PutJobSuccessResult / PutJobFailureResult

CodePipeline の API。Lambda の Invoke アクションやカスタムアクションのジョブワーカーが呼び、独自の成否をパイプラインに返す。FIS の StartExperiment は非同期ですぐ返るので、呼ぶだけの CodeBuild や Step Functions はすぐ成功で終わってしまう。Lambda なら状態を確認し、継続トークンで呼び直してもらえる

### 継続トークン

StartExperiment は非同期なので、状態を確認し、実行中は継続トークン付きで PutJobSuccessResult を返す。

### サービスロール / iam:PassRole

CodePipeline のサービスロール＝アーティファクトストア S3 の読み書き（必須）、CMK なら KMS の Decrypt/GenerateDataKey、各アクションの起動権限（codebuild:StartBuild/BatchGetBuilds、codedeploy:CreateDeployment など、cloudformation の変更セット操作と iam:PassRole、ecs:UpdateService、lambda:InvokeFunction）、ソース取得（CodeCommit や codestar-connections:UseConnection）、クロスアカウントの sts:AssumeRole。

## CodeBuild / CodeCommit

### buildspec

トップレベルのセクションは version / env / phases / reports / artifacts / cache。install / pre_build / build / post_build は phases の中に書く。

### artifacts / reports

GitHub は CodeBuild の Webhook とフィルターグループ（PULL_REQUEST_CREATED / PULL_REQUEST_UPDATED / PUSH など）で起動。

### Webhook / フィルターグループ

GitHub は CodeBuild の Webhook とフィルターグループ（PULL_REQUEST_CREATED / PULL_REQUEST_UPDATED / PUSH など）で起動。

### ビルドステータスのレポート

GitHub は CodeBuild の Webhook とフィルターグループ（PULL_REQUEST_CREATED / PULL_REQUEST_UPDATED / PUSH など）で起動。

### カスタムDockerイメージ


### 特権モード（privilegedMode）

特権モード（privilegedMode）をオンにすると可能になる。

### ローカルキャッシュ（LOCAL_SOURCE / DOCKER_LAYER / CUSTOM）

LOCAL_SOURCE_CACHE / LOCAL_DOCKER_LAYER_CACHE（特権モード） / LOCAL_CUSTOM_CACHE。vs S3キャッシュ（保存料・転送）、vs レジストリキャッシュ（ECRからpull、--cache-from、ECR保存料）
- **まぎらわしいもの**: vs S3キャッシュ（保存料・転送）、vs レジストリキャッシュ（ECRからpull、--cache-from、ECR保存料）

### CodeCommitトリガー / 通知ルール

CodeCommit のトリガー＝プッシュ・ブランチ/タグ操作のみ、送信先は SNS と Lambda。通知ルール＝人への通知用、送信先は SNS と Chatbot。

### pullRequestCreated / referenceUpdated

referenceCreated/referenceUpdated/referenceDeleted）に分かれる。

## CodeDeploy / SAM / CDK

### describe-stacks の ParentId / RootId / StackStatusReason（ネストスタックの原因調査）

ParentIdで子を特定→StackStatusReason、必要なら子IDでdescribe-stack-events

### continue-update-rollback / ResourcesToSkip

UPDATE_ROLLBACK_FAILEDから復旧。直せないリソースはスキップ

### アプリケーション / デプロイグループ

アプリケーション＝何を配るか（プラットフォームを EC2/オンプレ・ECS・Lambda から1つ選ぶ）。デプロイグループ＝どこへ・どう配るか（対象の ASG やタグ、ALB のターゲットグループ、デプロイ設定 OneAtATime など、インプレース/Blue-Green、アラームと自動ロールバック）。

### CodeDeployエージェント

EC2/オンプレのデプロイは、各インスタンスの CodeDeploy エージェントが S3 からリビジョンを取得してフックを実行する。Auto Scaling で増えた台は起動テンプレートの AMI から作られるので、AMI にエージェントを入れておけば新しい台も最初からデプロイ対象になる。

### appspec / フック / ValidateService

フックはデプロイ中の決まったタイミング（BeforeInstall、ApplicationStart、ValidateServiceなど）でスクリプトを動かす場所。ValidateServiceが失敗すると配布失敗になり、自動ロールバックが発動する。

### Blue/Green / Canary / Linear


### taskdef.json / imagedefinitions.json

appspec.yaml と taskdef.json が必要。ローリング更新なら標準の Amazon ECS アクションと imagedefinitions.json を使う（CodeDeploy は不要）

### AutoPublishAlias / DeploymentPreference

AutoPublishAlias＝デプロイごとに Lambda の新バージョンを発行し、エイリアスを自動で向け直す（段階移行の前提）。DeploymentPreference＝エイリアスの切り替え方。

### エイリアスの加重（Lambda）

本番は公開したイミュータブルなバージョンをエイリアスで指す（$LATESTは上書きされるので使わない）。加重は、同じエイリアスが新旧2つのバージョンを指し、90%と10%のように割合で流すこと。

### CDK assertions / Aspects

assertions は CDK の単体テスト用モジュール。

### FIS

FIS には専用アクションがないので、Lambda の Invoke アクションを使う。

### Synthetics カナリア

CloudWatch Synthetics の外形監視。

## ECR / CodeArtifact / Image Builder

### imageCountMoreThan（最新N個超で削除）

最新N個超で削除 / push後N日で削除。

### sinceImagePushed（push後N日で削除）

最新N個超で削除 / push後N日で削除。

### ライフサイクルポリシー（tagPrefixList / imageCountMoreThan / sinceImagePushed / rulePriority）

保持世代数 / sinceImagePushed: push後の日数 / rulePriority: 小さい順に評価

### クロスリージョンレプリケーション

設定後に push されたイメージだけが複製される。既存イメージは pull → タグ付け直し → push で一度だけ手動コピーする。プルスルーキャッシュは外部レジストリ（ECR Public、Docker Hub など）向けで、上流が障害中だと取得できない

### プルスルーキャッシュ

Docker Hub や ECR Public を上流に登録し、ECR が自動で取り込む。上流と通信するのは ECR 自身なので、VPC に外への経路は不要。

### ecr.api / ecr.dkr / S3ゲートウェイエンドポイント

ecr.api（認証トークンなどの API）、ecr.dkr（Docker の pull）、S3 ゲートウェイエンドポイント（レイヤー本体は S3 にある）。

### タスク実行ロール / タスクロール


### 外部接続 / アップストリーム

無いパッケージを公開レジストリから自動取得し永続保存

### CodeArtifactドメイン / ドメインポリシー

ドメイン＝リポジトリをまとめる箱。

### aws:PrincipalOrgID


### Published / Unlisted / Archived / Disposed

Unlisted：一覧に出ないだけで、バージョンを指定すれば取れる。Archived：ダウンロードを拒否するが、アセットは残り、Published に戻せる。Disposed：アセットを消す。

### オリジン制御

パッケージ名ごとに publish（社内から公開）と upstream（外部から取り込み）を別々に ALLOW/BLOCK できる。依存関係の混同（dependency confusion）攻撃の対策になる。

### IAM Roles Anywhere

Roles AnywhereはCRLを取り込んで1台だけ失効できる

### CA（認証局）

Roles Anywhereでは社内CAを信頼アンカーにする

### CRL（証明書失効リスト）

Roles AnywhereはCRLを取り込んで1台だけ失効できる

### OCSP（失効をその都度問い合わせ）

証明書が失効しているかを、その都度CAに問い合わせる方式

### aud / sub（OIDCトークンの条件キー）

OIDC IDトークンのクレーム。aud=クライアント（トークン使い回し防止）、sub=ユーザー。

### AssumeRoleWithWebIdentity


### Image Builder / Parameter Store

AMI工場。レシピ（ベースAMI＋コンポーネント）、インフラ設定（ビルド環境）、ディストリビューション設定（OU/アカウント共有・起動テンプレート更新・SSMパラメータ書き込み）、パイプライン（cron or 依存更新時）。ゴールデンAMIの定期パッチ＆組織配布の定番

## 高可用性・DR

### 加重ルーティング / TTL

加重ルーティングで重み0はふだん返さない。

### オリジングループ

指定ステータス/タイムアウトでセカンダリへ同じリクエストを再送。DNS不要、オリジン2つまで

### Origin Shield


### マルチリージョンアクセスポイント


### S3 RTC / 双方向レプリケーション


### Batch Replication


### DynamoDB グローバルテーブル

Kinesis/DynamoDB Streamsでバッチ失敗時に半分ずつ分割して再試行し、不正レコードだけをDLQへ。

### ARCゾーンシフト / ゾーンオートシフト

ALBは「ゾーンシフトの統合」を有効化）。自動化はゾーンオートシフト

### ゾーンシフトの前提 / 統合

対応リソース（ALB/NLB/ASG/EKS等。ALBは「ゾーンシフトの統合」を有効化）。複数AZで稼働し、残りのAZに外したAZ分の余裕容量があること。（推奨・必須ではない）ALBはターゲットグループでクロスゾーンをオフにしておくと、障害AZのターゲットへの送信も止まる。オンのままだと健全AZのノードが障害AZのターゲットへ送り続ける。一時的（最大3日で自動失効）。自動化はゾーンオートシフト

### ARCルーティングコントロール

Route 53 ARCの手動On/Offスイッチ。

### アサーションルール

アサーションルール＝対象コントロール自身の状態を条件に（例: 最低1つOn）→全断防止。

### ゲーティングルール

ゲーティングルール＝別の門番コントロールの状態で変更可否を決める

### クロスゾーン負荷分散（既定：ALB有効／NLB無効）

ON: 各AZのALBノードが他AZのターゲットにも配る（均等化）。ALBはLB側で常にON、TG属性 load_balancing.cross_zone.enabled=false でのみOFF可。

### load_balancing.cross_zone.enabled

止められるのはターゲットグループ属性 load_balancing.cross_zone.enabled（true/false/use_load_balancer_configuration＝継承＝ALBでは実質有効）。

### ターゲットグループ属性

止められるのはターゲットグループ属性 load_balancing.cross_zone.enabled（true/false/use_load_balancer_configuration＝継承＝ALBでは実質有効）。ターゲットグループ属性＝ヘルスチェック・スティッキー・登録解除の遅延などTG単位の設定

### スティッキーセッション（ALB＝Cookie／NLB＝送信元IP）

ALBがCookieで同じユーザーを同じインスタンスへ。

### ElastiCache for Redis（セッション外出し）/ Memcached


### Global Accelerator（Anycast静的IP）

Aurora Global DBのRPO上限（秒）。

### API Gateway エッジ最適化 / リージョナルエンドポイント

Private CAでクライアント証明書を発行し、CAのルート証明書をS3のトラストストアに置いてカスタムドメインで指定する。ステージのクライアント証明書は、API Gatewayがバックエンドに自分を証明するもので方向が逆。

### パイロットライト

DB層だけ継続複製（クロスリージョンリードレプリカ）、アプリ層は最小台数で待機。障害時: レプリカ昇格→ASG希望容量アップ→Route 53フェイルオーバー＋HC。バックアップ復元（B）はRPO大、Global DatabaseはAurora限定、加重/レイテンシーは障害切替の仕組みではない

### RTO / RPO

覚え方: T=Time（時間）、P=Point（時点）

### クロスリージョンリードレプリカ

DB層だけ継続複製（クロスリージョンリードレプリカ）、アプリ層は最小台数で待機。

### RDS Proxy（読み取り専用エンドポイント）

接続プール。Lambda同VPC。既定EPは常にライター行き → 読み取り専用EPでリーダーへ。リーダーEP直結はプーリング無効。コード側でもハンドラー外で接続を作り再利用

### SnapMirror

FSx for ONTAPのボリューム単位リージョン間複製。前提: クラスターピアリング→SVMピアリング。差分ブロック転送で短い間隔OK。breakで宛先が書き込み可能に

## スケーリング・サーバーレス・ストリーム

### maxReceiveCount（超えたらDLQ）

受信回数がこの値を超えたらSQSがDLQへ移す（3なら3回処理を試して4回目でDLQ）

### バッチサイズ（SQS→Lambdaのまとめ受信数）

1回の呼び出しでまとめて受け取る最大メッセージ数。ランダム選択ではなくキューから取れた分

### ReportBatchItemFailures

SQS→Lambdaで失敗したメッセージIDだけbatchItemFailuresで返し、成功分は削除・失敗分だけ再配信。バッチサイズ維持

### ASGヘルスチェックタイプ（EC2 / ELB）

TGのヘルスチェックでunhealthy→ASGも異常扱い→終了して起動テンプレートから新規起動。EC2タイプはステータスチェックのみ

### スケーラブルターゲット（Application Auto Scaling）

Application Auto Scalingに「増減してよい値」を登録する対象。

### タスクあたりのバックログ（キュー長÷タスク数）


### ウォームプール（Stopped待機）


### 予約済み同時実行数（専用枠＋上限）vs プロビジョニング済み同時実行（事前起動）

事前起動はプロビジョニング済み同時実行（別物）

### スケジュールされたスケーリング（Lambda PC）


### SQSイベントソースマッピング（最大同時実行数）

LambdaがSQSをポーリングしバッチで渡す。最大同時実行数で並列数の上限

### ApproximateAgeOfOldestMessage ⇔ IteratorAgeMilliseconds（セットで）

IteratorAgeMilliseconds上昇＋書き込み余裕＝読み取り・処理側が遅い→コンシューマー追加（KCLリース分散）。SQSのApproximateAgeOfOldestMessageと同じ見方

### WriteThrottleEvents


### DAX（読み取りキャッシュ）


### IncreaseStreamRetentionPeriod

IteratorAgeMilliseconds上昇＋書き込み余裕＝読み取り・処理側が遅い→コンシューマー追加（KCLリース分散）。保持期間デフォルト24h、IncreaseStreamRetentionPeriodで最大365日。

### KPL集約

IteratorAgeMilliseconds上昇＋書き込み余裕＝読み取り・処理側が遅い→コンシューマー追加（KCLリース分散）。シャード追加・KPL集約は書き込み側の対策。

### KCLリース

IteratorAgeMilliseconds上昇＋書き込み余裕＝読み取り・処理側が遅い→コンシューマー追加（KCLリース分散）。

### 拡張ファンアウト

コンシューマーごとに専用2MB/秒・HTTP/2プッシュで低遅延。読み取り帯域を増やすもので再試行・エラー切り分けとは無関係

### IteratorAge（Kinesis読み出しの遅れ）

Kinesis/DynamoDB Streamsの読み出し遅れ（最後に読んだレコードの経過時間）。

### ParallelizationFactor（1シャード最大10並列）

対策はシャード増・ParallelizationFactor・拡張ファンアウト

### イベントソースマッピング（ESM）

LambdaがSQS/Kinesis/DynamoDB Streams/MSKをポーリングする設定。バッチサイズ・最大同時実行数・ParallelizationFactor等

### EKS Auto Mode


### IRSA（ebs-csi-controller-sa）


### EBS CSIドライバー


### CompleteLifecycleAction（ライフサイクルフックの待機を終わらせる合図、CONTINUE／ABANDON）

**CompleteLifecycleAction**：ライフサイクルフックで止めているインスタンス（Pending:Wait／Terminating:Wait／Warmed:Pending:Wait）の待機を終わらせ、Auto Scalingに処理を再開させるAPI。結果はCONTINUE（続行）かABANDON（起動時は破棄して終了、終了時はどちらでも終了）。呼ばないとハートビートタイムアウト（既定3600秒）まで待ち、DefaultResultで進む。延長はRecordLifecycleActionHeartbeat。こういうときに使う: 終了前のログ退避や起動時の初期化が終わったことを知らせる。
- **こういうときに使う**: 終了前のログ退避や起動時の初期化が終わったことを知らせる。

## 分析・データ収集

### AppFlow（対応SaaS→S3）/ EventBridgeスケジュール＋Lambda

SaaSからS3へ定期でデータを運ぶノーコードのサービス。対応SaaSならAppFlow、それ以外のREST APIはEventBridgeスケジュール＋Lambda

### Glueクローラー / Athena / QuickSight（SPICE）

Athenaのテーブル定義は常にGlueデータカタログに入る。クローラーは任意。スキーマ自動追従が要るならクローラー、定型ログ（S3アクセスログ/ALBログ）は手でCREATE TABLE

## 監視・ログ

### S3サーバーアクセスログ（認証失敗も記録）

バケットへのすべてのリクエストをベストエフォートで残す。無効な認証情報や署名不一致も送信元IPとオブジェクトキー付きで残る。CloudTrailのデータイベントは認証に成功したリクエストが中心。

### EventBridgeターゲットのDLQ（SQS標準キューのみ。配信失敗分だけ残す。アーカイブとは別）

SQS標準キューのみ。

### X-Ray トレース／セグメント／サブセグメント


### X-Ray サンプリングルール（リザーバー＋固定レート）


### 注釈（annotation）／メタデータ

cfn-initはメタデータの設定を当てる。cfn-hupは常駐してメタデータの変更を見張り、cfn-initを再実行する。

### X-Rayデーモン（UDP 2000）


### ADOT（AWS Distro for OpenTelemetry）


### OpsWorks（2024年終了→SSMへ）


### 入力トランスフォーマー（EventBridgeで整形）

独自Webhookへ直接POSTするならAPI宛先かLambda

### API宛先（EventBridgeからWebhookへ直接POST）

独自Webhookへ直接POSTするならAPI宛先かLambda

### RevokeSecurityGroupIngress / AuthorizeSecurityGroupIngress

SGのインバウンドルールを削除するAPI（追加はAuthorizeSecurityGroupIngress）

### ASG通知（SNSへ4種）とEventBridge（細かく絞れる）

EventBridge＝PR の状態変化まで取れ、CodeBuild を直接起動できる

### TriggeredRules（ルール一致回数）

EventBridgeルールがイベントに一致した回数のメトリクス（0ならパターン不一致を疑う）

### FailedInvocations（ターゲット呼び出し失敗）

一致したがターゲット呼び出しに失敗した回数（IAMロールや権限を疑う）

### EventBridgeルールはイベントパターンかスケジュールのどちらか一方

EventBridge＝PR の状態変化まで取れ、CodeBuild を直接起動できる

### RegisterTaskWithMaintenanceWindow（ウィンドウにタスク予約）

SSMのAPI。メンテナンスウィンドウにタスク（Run Command/SSM Automation/Lambda/Step Functions）を登録

### EventBridgeはイベントJSONを丸ごとLambdaへ渡せる（メトリクスは数字だけ）

メトリクスは数字だけで中身が消える

### AWS Health（aws.healthイベント / DescribeEvents / DescribeEventsForOrganization）

自動化はEventBridge(aws.health)で受ける。APIはDescribeEvents(Business以上)、組織はDescribeEventsForOrganization

### Fleet Manager

Fleet Manager＝SSMコンソールのマネージドノード管理画面（DHMCの設定場所）。DHMC＝デフォルトのホスト管理設定。シークレット保管/ローテーションはSecrets Manager。
- **まぎらわしいもの**: 2026-11-27 | ASG通知 vs EventBridge | | ASGネイティブ通知はSNSへ4種(起動/終了/起動失敗/終了失敗)のみ

### DHMC（デフォルトのホスト管理設定）

Fleet Manager＝SSMコンソールのマネージドノード管理画面（DHMCの設定場所）。DHMC＝デフォルトのホスト管理設定。シークレット保管/ローテーションはSecrets Manager。
- **まぎらわしいもの**: 2026-11-27 | ASG通知 vs EventBridge | | ASGネイティブ通知はSNSへ4種(起動/終了/起動失敗/終了失敗)のみ

### サブスクリプションフィルター

ロググループ（またはアカウントレベル）に一致するログをリアルタイムで Kinesis / Firehose / Lambda / OpenSearch へ転送する仕組み。メトリクスフィルター（数値メトリクス化）との違いに注意。
- **まぎらわしいもの**: メトリクスフィルター（数値メトリクス化）との違いに注意

### アカウントレベルのサブスクリプションフィルター（PutAccountPolicy / SUBSCRIPTION_FILTER_POLICY）

PutAccountPolicy でタイプを SUBSCRIPTION_FILTER_POLICY にする。

### PutSubscriptionFilter

特定のロググループにサブスクリプションフィルターを付ける API。新規ロググループ作成（CreateLogGroup）を EventBridge で検知した Lambda がこれを呼び、監査アカウントなどへの転送を人手なしで開始する。

### クロスアカウント送信先

他アカウントのサブスクリプションフィルターの宛先。監査アカウントに Firehose→S3 を置き、それを指す送信先を作る。アクセスポリシーに組織IDを書けば複数アカウントをまとめて許可。S3は直接指定できない。

### アカウントレベルのサブスクリプションフィルターは組織一括適用できない

アカウントレベルは「そのアカウント内の既存＋新規ロググループ」に効く。管理アカウントから組織全体へ一括適用する仕組みは無い。

### メトリクスフィルター（ディメンション／遡れない）

JSONフィールド（例 { $.statusCode = 5* }）で数え、serviceなどのディメンションでサービス別に分ける。

### フィルターパターン（メトリクスフィルター／サブスクリプションフィルター）

フィルターパターンは、CloudWatch Logsに入ってきたログのうち「どれを拾うか」を決める条件式。メトリクスフィルターやサブスクリプションフィルターで使う。

### Metric Math（SORT など。既存メトリクスを数式で加工）

CloudWatchの既存メトリクスを数式で加工して、新しい時系列を作る機能。SORTはメトリクスを大きい順などに並べて上位だけ残せる。ロググループごとのIncomingBytesをSORTすれば、料金急増の原因になりそうな上位だけダッシュボードに出せる。

### Logs Insights（アラーム不可）

その都度クエリする仕組み。表示はできるが結果にアラームは作れない

### メトリクスストリーム

CloudWatchメトリクスを外へ押し出し続けるプッシュ型の仕組み。フィルターなしなら、そのアカウント・リージョンの全メトリクスが対象になり、新しい名前空間やカスタムメトリクスも自動で流れる。

### mem_used_percent / disk_used_percent

メモリやディスクはOS内の情報で標準メトリクスに無い。設定はParameter Store

### 詳細モニタリング

間隔が1分になるだけ。メモリなどのメトリクスは増えない

### ASGヘルスチェックタイプ ELB

ALBのヘルスチェック失敗でUnhealthy→ASGが置き換え。

### Container Insights

EKSのノード・PodのCPU/メモリをメトリクス化

### Fluent Bit / FireLens

コンテナのログをCloudWatch Logsへ転送。保管の土台で、通知はしない

### ALBアクセスログ（約5分ごとにS3）

約5分ごとにS3へまとめて書き出す。

### WAFのログ（送信先: CloudWatch Logs / S3 / Firehose）

ウェブACLが処理したリクエスト1件ずつの記録。ALLOW/BLOCK/COUNTと当たったルールが含まれる。通知だけならCloudWatch Logs＋メトリクスフィルター（BLOCK）＋アラーム＋SNS。

### ec2:AssociateAddress（Elastic IPをEC2/ENIに関連付けるAPI。Allocate=取得、Associate=関連付け、Disassociate=外す、Release=返す。公開を止めるならSCPでAssociateAddressをDeny）

Elastic IPをEC2やENIに関連付けるAPI。AllocateAddress=取得、AssociateAddress=関連付け、DisassociateAddress=外す、ReleaseAddress=返す。公開されるのは関連付けた瞬間なので、SCPでこれをDenyする。

### s3-bucket-ssl-requests-only（Configマネージドルール。バケットポリシーにaws:SecureTransport=falseのDenyがあるか検査。Deny自体はバケットポリシーに書く）

S3バケットがHTTPSのみ許可かを検査するConfigマネージドルール。バケットポリシーにaws:SecureTransportがfalseのリクエストをDenyする条件があるかを見て、なければ違反。Deny条件自体はバケットポリシーに書くもので、Configはその中身を検査する側。

### Firewall Managerの自動修復（WAFポリシーで有効化→ウェブACL未関連付けのALB/API Gatewayに自動で関連付け。Configは見張り役。WAF・SG・Shield・Network Firewallのポリシーにも）

Firewall ManagerはWAF・Shield・セキュリティグループ・Network Firewallなどの防火壁ポリシーを組織全体で一元管理するサービス。自動修復は、ポリシーから外れたリソース（例: WAFの関連付けが外されたALB）を検知して、ポリシーを自動で再適用する。Configの自動修復（SSM Automation/Lambdaで違反を直す）とは別物なので混同しない。
- **まぎらわしいもの**: Configの自動修復（SSM Automation/Lambdaで違反を直す）とは別物なので混同しない

### WAFの終端アクション（Allow／Blockは一致した時点で評価終了、マネージドルールのSQLiはBlock側、許可リストはIPセット一致Allow＋デフォルトBlock）

AllowもBlockも一致したらそこで評価終了。SQLiマネージドルールは一致したらBlock。許可リスト型はSQLi検査の後にIPセット一致→Allow、デフォルトアクションBlock。

### CloudTrail 証跡 / 整合性検証

長期保存は証跡を作り S3 に配信（管理イベント、全リージョン、組織の証跡）。改ざん検知はログファイルの整合性検証、削除防止は S3 オブジェクトロック、暗号化は SSE-KMS、期間管理はライフサイクルルール、検索は Athena（または CloudTrail Lake）

### S3 オブジェクトロック

長期保存は証跡を作り S3 に配信（管理イベント、全リージョン、組織の証跡）。改ざん検知はログファイルの整合性検証、削除防止は S3 オブジェクトロック、暗号化は SSE-KMS、期間管理はライフサイクルルール、検索は Athena（または CloudTrail Lake）

### ECR Image Action（EventBridge）

ECR にコンテナイメージの push が成功したときに EventBridge へ自動で飛ぶイベント。

### CloudWatchエージェントが要るメトリクス（メモリ・ディスク使用率・スワップ・procstat）

メモリやディスクはOS内の情報で標準メトリクスに無い。設定はParameter Store

## 分析（Athena / Glue）

### Glueデータカタログ（Athenaと常にセット）

Athenaのテーブル定義は常にGlueデータカタログに入る。

### Glueクローラー（任意・スキーマ自動追従）

Athenaのテーブル定義は常にGlueデータカタログに入る。クローラーは任意。スキーマ自動追従が要るならクローラー、定型ログ（S3アクセスログ/ALBログ）は手でCREATE TABLE

### Athenaワークグループ

Athenaのテーブル定義は常にGlueデータカタログに入る。

### QuickSight（SPICE）


### X-Ray（デーモンのサイドカー / SDK）


### procstat（プロセス単位のメトリクス）


## ドリフト検知

### ドリフト

テンプレートと実リソースのずれ（直接変更で発生）

### DetectStackDrift

ドリフト検出API。呼ばれたときだけ動く

### cloudformation-stack-drift-detection-check

Configがドリフト検出を動かしNON_COMPLIANTに→EventBridge→SNS。アグリゲーター/Security Hubで組織横断の結果を1か所で見る

### NON_COMPLIANT

Configルール違反状態

### Config → EventBridge → SNS

評価・検知・通知の分担。Configに通知機能なし

## Configルール（よく出る）

### cloudformation-stack-drift-detection-check（CFnドリフト）

Configがドリフト検出を動かしNON_COMPLIANTに→EventBridge→SNS。

### Configアグリゲーター（組織横断で結果を集約）

アグリゲーター/Security Hubで組織横断の結果を1か所で見る

### approved-amis-by-id / approved-amis-by-tag（承認済みAMI）

承認済みAMI IDリスト（またはタグ）に無いAMIから起動したEC2を非準拠にする。

### encrypted-volumes（EBS暗号化）


### ec2-imdsv2-check（IMDSv2必須）


### restricted-ssh（SSHの全開放禁止）


### alb-waf-enabled（ALBにWAF）


### s3-bucket-logging-enabled（S3アクセスログ）


### 組織コンフォーマンスパック（メンバーが消せない）

管理アカウントを日常作業に使わず、セキュリティ用などのメンバーアカウントから組織コンフォーマンスパック/組織ルールを展開するための設定

### 委任管理者（管理アカウント以外から組織展開）

管理アカウントを日常作業に使わず、セキュリティ用などのメンバーアカウントから組織コンフォーマンスパック/組織ルールを展開するための設定

## 設定・シークレット

### /aws/reference/secretsmanager/

Parameter Storeの予約パス。この配下の名前で参照すると、Parameter StoreのAPIのままSecrets Managerの値が読める。自動ローテーション自体はSecrets Managerの機能。

### AppConfig（設定・機能フラグを段階デプロイ）

Fleet Manager＝SSMコンソールのマネージドノード管理画面（DHMCの設定場所）。DHMC＝デフォルトのホスト管理設定。2026-11-27 | AppConfig | (復習中) | アプリ設定・機能フラグを環境別に管理し段階デプロイ。
- **まぎらわしいもの**: 2026-11-27 | ASG通知 vs EventBridge | | ASGネイティブ通知はSNSへ4種(起動/終了/起動失敗/終了失敗)のみ

### AppConfigベイク時間（配布後もアラーム監視→自動ロールバック）

Fleet Manager＝SSMコンソールのマネージドノード管理画面（DHMCの設定場所）。DHMC＝デフォルトのホスト管理設定。2026-11-27 | AppConfig | (復習中) | アプリ設定・機能フラグを環境別に管理し段階デプロイ。
- **まぎらわしいもの**: 2026-11-27 | ASG通知 vs EventBridge | | ASGネイティブ通知はSNSへ4種(起動/終了/起動失敗/終了失敗)のみ

### Fleet Manager（マネージドノードをGUIで操作）

Fleet Manager＝SSMコンソールのマネージドノード管理画面（DHMCの設定場所）。DHMC＝デフォルトのホスト管理設定。シークレット保管/ローテーションはSecrets Manager。
- **まぎらわしいもの**: 2026-11-27 | ASG通知 vs EventBridge | | ASGネイティブ通知はSNSへ4種(起動/終了/起動失敗/終了失敗)のみ

### SSMマネージドノードの前提（SSMエージェント＋IAMロール＋エンドポイント）

アプリは署名なしのUDPで、同じEC2上のCloudWatchエージェント（既定ポート8125）へ StatsD 形式（名前:値|種類。エージェントが署名付きHTTPSのPutMetricDataに変換し、既定の名前空間CWAgentへ出す。

## Inspector（脆弱性スキャン）

### 拡張スキャン（Enhanced scanning）

InspectorによるECRスキャン（OS＋言語パッケージ）。頻度はプッシュ時/継続、対象はリポジトリフィルター（ECR側 PutRegistryScanningConfiguration）。

### プッシュ時スキャン / 継続スキャン


### リポジトリフィルター（スキャンフィルター）

頻度はプッシュ時/継続、対象はリポジトリフィルター（ECR側 PutRegistryScanningConfiguration）。

### ECR再スキャン期間


### 委任管理者＋自動有効化

委任管理者＋自動有効化。

### EC2スキャンモード（エージェントベース / ハイブリッド）

スキャンモード（エージェントベース/ハイブリッド=エージェントレス併用）。

### InspectorEc2Exclusion タグ

除外は InspectorEc2Exclusion タグ。

### ディープインスペクション

ディープインスペクションで言語パッケージ。

### Lambda標準スキャン / Lambdaコードスキャン

標準スキャン（依存）とコードスキャン。

### InspectorExclusion タグ

除外は InspectorExclusion タグ（値 LambdaStandardScanning / LambdaCodeScanning）。

### 抑制ルール

結果を非表示にするだけで範囲は変えない。

## CloudWatchエージェント設定

### append_dimensions（全体／メトリクスごと）

自由なキー可。diskはVolumeId（drop_device=false）。

### aggregation_dimensions

ASG単位などで集計値も送る。drop_original_metricsで元を送らない。

### drop_original_metrics

drop_original_metricsで元を送らない。

### omit_hostname


### CloudWatchAgentServerPolicy


### エージェント設定をParameter Storeに置く（ユーザーデータから適用）

エージェントの設定（mem_used_percentを取る、など）をParameter Storeに1か所置く。

### StatsD（エージェントがUDP 8125で受信し、CWAgentへ出す）

アプリは署名なしのUDPで、同じEC2上のCloudWatchエージェント（既定ポート8125）へ StatsD 形式（名前:値|種類。エージェントが署名付きHTTPSのPutMetricDataに変換し、既定の名前空間CWAgentへ出す。

## CodeDeploy フック

### EC2/オンプレ: DownloadBundle・Install（LBありならBlockTraffic・AllowTrafficも）はエージェント専用、それ以外にスクリプトを挟める

DownloadBundle・Install（LBありならBlockTraffic・AllowTrafficも）はエージェント専用、それ以外にスクリプトを挟める

### ApplicationStop は前回成功したリビジョンのスクリプトが動く


### ECS/Lambda のフックはスクリプトではなく Lambda 関数を挟む（Lambda: BeforeAllowTraffic/AfterAllowTraffic、ECS: BeforeInstall/AfterInstall/AfterAllowTestTraffic/BeforeAllowTraffic/AfterAllowTraffic）

BeforeAllowTraffic/AfterAllowTraffic、ECS: BeforeInstall/AfterInstall/AfterAllowTestTraffic/BeforeAllowTraffic/AfterAllowTraffic）

### ログ: スクリプトの出力は deployment-root/<デプロイグループID>/<デプロイID>/logs/scripts.log、エージェント自体の動作は /var/log/aws/codedeploy-agent/codedeploy-agent.log

**CodeDeploy scripts.log と codedeploy-agent.log**：scripts.log＝/opt/codedeploy-agent/deployment-root/<デプロイグループID>/<デプロイID>/logs/scripts.log。フックで実行したスクリプトの標準出力・標準エラーを全部残す（ScriptFailedでどのコマンドが失敗したか見る）。codedeploy-agent.log＝/var/log/aws/codedeploy-agent/。エージェント自体の動作（ポーリング等）。まぎらわしい: コンソールのView events（出力の末尾約2,048文字だけ）。

## CodeDeploy AppSpec files

### files = リビジョン内のファイルをサーバーのどこに置くか（EC2/オンプレのみ。ECS/Lambdaには無い）

files = リビジョン内のファイルをサーバーのどこに置くか（EC2/オンプレのみ。ECS/Lambdaには無い）。

### 複数書ける。同じファイルが重なってもそれぞれの場所に置かれる

複数書ける。同じファイルが重なってもそれぞれの場所に置かれる。

### ディレクトリ指定は構造ごと、ファイル指定は宛先の直下

ディレクトリ指定は構造ごと、ファイル指定は宛先の直下。

### permissions は権限付与だけで配置しない


## ECS ヘルスチェック

### healthCheckGracePeriodSeconds = ECSサービスの設定。起動直後の一定時間だけALBのヘルスチェック失敗を無視する（猶予後は普通に判定）

healthCheckGracePeriodSeconds = ECSサービスの設定。起動直後の一定時間だけALBのヘルスチェック失敗を無視する（猶予後は普通に判定）。コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別
- **まぎらわしいもの**: コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別

### 起動が遅くなってタスクが起動・停止を繰り返す → これを延ばす

起動が遅くなってタスクが起動・停止を繰り返す → これを延ばす。
- **まぎらわしいもの**: コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別

### コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別

起動直後の一定時間だけALBのヘルスチェック失敗を無視する（猶予後は普通に判定）。コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別
- **まぎらわしいもの**: コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別

## イミュータブルデプロイ

### イミュータブル（一度作ったものは書き換えず、新しい完成品と入れ替える）

イミュータブル＝一度作ったものはあとから書き換えない。

### Elastic BeanstalkのImmutableデプロイポリシー（新しいASGで試し、失敗したら一時グループを捨てる）

Elastic Beanstalkのデプロイポリシー Immutable は、動いているインスタンスをその場で書き換えない。新しいASGを別に作り、新規インスタンスで新版のヘルスチェックをする。

## CloudFormation の CodeDeploy blue/green

### AWS::CodeDeployBlueGreen（Transform）

CloudFormationで管理しているECSのblue/greenは、テンプレート先頭のTransformにAWS::CodeDeployBlueGreenを宣言し、HooksにAWS::CodeDeploy::BlueGreenを足す。

### AWS::CodeDeploy::BlueGreen（Hooks）

CloudFormationで管理しているECSのblue/greenは、テンプレート先頭のTransformにAWS::CodeDeployBlueGreenを宣言し、HooksにAWS::CodeDeploy::BlueGreenを足す。

### TrafficRoutingConfig の Linear


## ALB

### ALBの加重ターゲットグループ

ALBは1台のまま、ドメインも証明書もそのまま。

## ECS デプロイと監視

### CloudWatch Synthetics Canary（監視スクリプト。CodeDeployのCanaryとは別）

CloudWatch SyntheticsのCanaryは、ログインのような本物のAPI呼び出しを定期実行する監視スクリプト。デプロイコントローラーはECSサービスの入れ替え方式（既定はECS＝ローリング更新、CODE_DEPLOY＝CodeDeployのblue/green。

### デプロイコントローラー（ECS＝ローリング / CODE_DEPLOY＝blue/green）

CloudWatch SyntheticsのCanaryは、ログインのような本物のAPI呼び出しを定期実行する監視スクリプト。デプロイコントローラーはECSサービスの入れ替え方式（既定はECS＝ローリング更新、CODE_DEPLOY＝CodeDeployのblue/green。

### デプロイサーキットブレーカー

CloudWatch SyntheticsのCanaryは、ログインのような本物のAPI呼び出しを定期実行する監視スクリプト。デプロイコントローラーはECSサービスの入れ替え方式（既定はECS＝ローリング更新、CODE_DEPLOY＝CodeDeployのblue/green。

### デプロイアラーム

CloudWatch SyntheticsのCanaryは、ログインのような本物のAPI呼び出しを定期実行する監視スクリプト。デプロイコントローラーはECSサービスの入れ替え方式（既定はECS＝ローリング更新、CODE_DEPLOY＝CodeDeployのblue/green。

## API Gateway のカナリアリリース

### API Gatewayのカナリアリリース（本番ステージの中で有効化）

API Gatewayのカナリアリリースは、別ステージではなく本番用の同じステージの中で有効にする。コンソールでは API Gateway → API → ステージ → 対象のステージ → カナリアの設定。

### カナリア用のステージ変数

API Gatewayのカナリアリリースは、別ステージではなく本番用の同じステージの中で有効にする。コンソールでは API Gateway → API → ステージ → 対象のステージ → カナリアの設定。割合（何%を新しいデプロイへ流すか）と、カナリア用のステージ変数（新しいLambdaエイリアスを指す）を指定する。

## Kinesis Data Firehose

### Firehoseのデータ変換（S3に書く前にLambdaで加工。必須ではない）

FirehoseにLambdaを付けるのは必須ではない。データ変換を使うときだけ、S3に書く前にLambdaでレコードを加工する。加工が要らなければFirehoseから直接S3で足りる。VPCフローログ／Network Firewallフローログの送信先はS3、CloudWatch Logs、Firehoseの3つ。

### 動的パーティショニング

FirehoseにLambdaを付けるのは必須ではない。加工が要らなければFirehoseから直接S3で足りる。VPCフローログ／Network Firewallフローログの送信先はS3、CloudWatch Logs、Firehoseの3つ。動的パーティショニングのインライン解析はパーティションキーを取り出すだけで、レコード本体は書き換えられない

## CloudFormation

### CreationPolicy（ResourceSignal / cfn-signal）

CreationPolicy:。ResourceSignal:。インスタンス側: `/opt/aws/bin/cfn-signal -e $? --stack ${AWS::StackName} --resource WebASG --region ${AWS::Region}`

### 変更セット（CreateChangeSet / ExecuteChangeSet）


### Export / Fn::ImportValue（Resourcesの中で書く）


### IaCジェネレーター（既存リソース→テンプレート / CDK）

cdk importは結び付けのみ、synthはコード→テンプレート。

### cdk import / cdk synth

cdk importは結び付けのみ、synthはコード→テンプレート。

### Git同期（CodeConnections・リポジトリリンク）


### CloudFormation Hooks（プロアクティブ・FailureMode FAIL）

作成前に検査しFAILで止める。

### CloudFormationモジュール（レジストリ）

レジストリに登録するリソース定義の部品。
- **まぎらわしいもの**: ネストスタック＝別スタックを子で作る、Service Catalog製品＝丸ごと起動、との違い

### カスタムリソース（Lambda）


### SAM の CodeUri（ローカルパス→sam deploy でS3キーが変わる）


### CloudFormation Guard


### RetainExceptOnCreate

**RetainExceptOnCreate**：DeletionPolicyの値の一つ。作成に失敗したときだけ消し、それ以外は残す。中身を空にする動作はどの値にも無い（空にするならカスタムリソース）。

## CloudFormation StackSets

### サービスマネージド / セルフマネージド

Organizationsの信頼されたアクセスで実行ロールをAWS側が用意。OU/ルート指定、自動デプロイで新規・OU移動アカウントに追従。管理アカウントには配られない→個別スタック。委任管理者から操作可。

### 信頼されたアクセス（Organizations）

Organizationsの信頼されたアクセスで実行ロールをAWS側が用意。

### OU指定・ルート指定

OU/ルート指定、自動デプロイで新規・OU移動アカウントに追従。

### 自動デプロイ

OU/ルート指定、自動デプロイで新規・OU移動アカウントに追従。

### 管理アカウントは対象外（個別スタック）

管理アカウントには配られない→個別スタック。

### 委任管理者

管理アカウントを日常作業に使わず、セキュリティ用などのメンバーアカウントから組織コンフォーマンスパック/組織ルールを展開するための設定

### スタックインスタンス


### AWSCloudFormationStackSetExecutionRole

各アカウントに実行ロール（AWSCloudFormationStackSetExecutionRole）を手で作り、アカウントIDを並べる。

## CloudWatchアラーム

### データポイント

評価期間＝直近何個を見るか、アラームにするデータポイント数＝そのうち何個違反で鳴るか（M of N）

### 評価期間 / アラームにするデータポイント数（M of N）

評価期間＝直近何個を見るか、アラームにするデータポイント数＝そのうち何個違反で鳴るか（M of N）

### 欠損データの扱い（notBreaching / breaching / ignore / missing）


## ネットワーク（IPv6）

### ALBのdualstack

表はIPv6、裏はIPv4のままでOK。サブネットにIPv6 CIDRが必要。

### AAAAエイリアスレコード


## セルフサービス配布

### Service Catalog（ポートフォリオ・起動制約・テンプレート制約）


### CDKカスタムコンストラクト（CodeArtifactで共有）

標準部品を社内パッケージで共有。

### Tags.of(scope).add()

CDKのAspectsによるタグ付け。指定したスコープ（app/stack/construct）配下のタグ付け可能な全リソースに一括でタグを付与。remove()やexcludeResourceTypesで除外。全リソースにコスト配分タグを漏れなく付ける定番

## Control Tower

### ライフサイクルイベント（CreateManagedAccount / UpdateManagedAccount / UpdateLandingZone）

CreateManagedAccount（新規登録・作成）/ UpdateManagedAccount（個別更新・再登録）/ UpdateLandingZone（LZ更新）。Control Towerが設定を既定値に書き戻すタイミングで出る→EventBridgeで拾いLambdaで上書きし直す。

### PutConfigurationRecorder（Config設定レコーダー）

Configの設定レコーダー（アカウント×リージョンに1つ）の設定を変えるAPI。

### Account Factory

Terraformでアカウント作成＋アカウント内カスタマイズ（グローバル/アカウント別）。SCP配布の仕組みではない（SCPはOrganizations側、CTコントロール/CfCT deploy_method: scp/管理アカウントのTerraformで）

### AFC（Account Factoryのカスタマイズ）

ハブアカウントのService Catalog製品をブループリントにし、AWSControlTowerBlueprintAccessロールで管理アカウントから参照。作成時に選ぶ。

### CfCT（Customizations for Control Tower）

Control Towerに後から足す別の仕組み。

### CDK Aspects

synth時に全コンストラクトをたどって検査・変更する仕組み。エラー注釈でsynthを失敗させ、デプロイ前に違反を止める。デプロイ後のコンソール変更はConfigルール＋自動修復で直す

### CfCT manifest（deploy_method: stack_set / scp）

manifest.yaml＝何をどのOU/アカウントに当てるかの一覧。deploy_method: stack_set → テンプレートをStackSetsで配布、deploy_method: scp → SCPをOrganizations APIで直接アタッチ。1つのmanifestでテンプレートとSCPを両方管理

### 選択可能な検出コントロール

必須・強く推奨以外の、OUごとに有効にする検出系コントロール。

### 検出コントロール（Config）

OUに有効化するだけ。中身はCT管理のConfigルール。非準拠イベントをEventBridge→SNSで自動通知。

### Security Hubカスタムアクション（手動トリガー）

人がコンソールで押したときだけEventBridgeにイベント→自動通知には使えない。

## コスト最適化

### Trusted Advisor

使用率の低いEC2など「無駄・リスク」をチェックして指摘する（ベストプラクティス点検）。どのサイズにすべきかの細かい提案はしない。

### Compute Optimizer

CloudWatchメトリクスを機械学習で分析し、EC2・ASG・EBS・Lambda・ECS on Fargateの最適なサイズ/タイプを具体的に提案（ライトサイジング）。

## Organizations

### ABAC（アクセス制御の属性 / aws:PrincipalTag）

Identity CenterでSAMLの値をteamなどにマッピングし、PrincipalTagとリソースタグの一致で判定する。許可セットは1つで足り、チームが増えても属性値が増えるだけ。

### OrganizationAccountAccessRole

組織内で新規作成したアカウントには自動でできる。招待で入れた既存アカウントにはできないので自分で作り、管理アカウントを信頼させる。

### SCP（拒否リスト／許可リスト）

基本は拒否リスト（FullAWSAccessを残してDenyを足す）。

### SCPのDeny 2つの書き方（これをDeny／これ以外をDeny）

①「これをDeny」（Action指定で特定操作を禁止）②「これ以外をDeny」（NotAction や 条件 StringNotEquals/ArnNotLike で、例外以外を禁止。例：aws:RequestedRegionが承認リージョン以外ならDeny、aws:PrincipalArnがデプロイロール以外ならDeny）。試験は「FullAWSAccessを残してDeny」が定番。

### CreateAccount（管理アカウントのみ）

Organizationsで「AWSアカウントそのもの」を新しく作るAPI。管理アカウントの認証情報でしか呼べない（委任管理者も不可）。IAMユーザー/ロールはアカウントの中に作るもので別物。別アカウントから呼ぶなら管理アカウントのロールにAssumeRole。実務例：クラスメソッドなど上位の管理者にアカウント発行を頼むのはこのため

### 信頼ポリシー（管理アカウントを信頼するロール）

他のアカウント（メンバー側）にロールを作り、信頼ポリシーに「管理アカウントからのスイッチロールOK」と書く。

### SCPのNull条件（lambda:VpcIds）

例：lambda:VpcIdsがNull=trueならCreateFunction/UpdateFunctionConfigurationをDeny → VPCにつながないLambdaを作成前に禁止

### SCPは管理アカウントに効かない

Control Towerの予防的コントロールも中身はSCPなので、管理アカウントには効かない。

### 同じ階層のSCPはOR、階層間はAND

同じOU（やルート）に付いたSCPは和集合。許可リストにするときは、同じ階層のFullAWSAccessを外す。

### aws:Ec2InstanceSourceVpc / aws:SourceVpc / aws:Ec2InstanceSourcePrivateIPv4 / aws:VpcSourceIp

一時認証情報に埋め込まれた発行元のVPC・IPと、今の呼び出しのVPC・IPを突き合わせる条件キー。外から呼ぶとSourceVpcがなく、不一致でDenyできる。

### ec2:RoleDelivery

認証情報そのものの属性（IMDSv1なら1.0、v2なら2.0）。どのAPI呼び出しにも付くので、盗まれた認証情報でのS3呼び出しなどにもSCPが効く。ec2:MetadataHttpTokensは起動時のパラメータ用で、後から呼ぶAPIにはキー自体がない。

### lambda:VpcIds（条件キー）

Lambdaの条件キー。

### AWS::ControlTower::EnabledControl

Control TowerのコントロールをOU単位でCloudFormationで宣言するリソースタイプ。Git管理＋パイプラインで適用状態をレビュー・自動反映できる

### AFT（Account Factory for Terraform）

Terraformでアカウント作成＋アカウント内カスタマイズ（グローバル/アカウント別）。SCP配布の仕組みではない（SCPはOrganizations側、CTコントロール/CfCT deploy_method: scp/管理アカウントのTerraformで）

### プロアクティブコントロール（CloudFormation Hooks）

Control TowerのコントロールでCloudFormation Hooksとして動く。予防=SCP、検出=Config、プロアクティブ=Hooks

## Systems Manager（パッチ・インベントリ）

### SSM Inventory

マネージドノードのインストール済みアプリなどを定期収集する機能。Configのマネージドルールの入力になる。

### ec2-managedinstance-applications-blacklisted

Inventoryのアプリ名（完全一致）を見て、禁止ソフトが入っていないかを判定するConfigマネージドルール。

### 代替パッチソース

パッチベースラインで、Linux のパッチの取得元 yum リポジトリを差し替える設定（既定のリポジトリを置き換える。ベンダーと社内の両方を入れることも可。Linux のみ）

### BaselineOverride

AWS-RunPatchBaselineのパラメータ。関連付けを変えずに、その実行だけ別のベースラインを使える。

### ハイブリッドアクティベーション

オンプレにSSM Agentを入れ、コードとIDでEC2と同じマネージドノードとして登録する仕組み。

### State Manager

「この状態を保て」という関連付けを、マネージドノードにスケジュールで繰り返し適用する機能。

## CloudFormation（設定の反映）

### cfn-init / cfn-hup

cfn-initはメタデータの設定を当てる。cfn-hupは常駐してメタデータの変更を見張り、cfn-initを再実行する。

### AWS::CloudFormation::Init

cfn-initはメタデータの設定を当てる。cfn-hupは常駐してメタデータの変更を見張り、cfn-initを再実行する。

## Route 53（ルーティング）

### 重み0のレコード

加重ルーティングで重み0はふだん返さない。重み>0が全部異常のときだけ候補に入る（自身が正常なら）。アクティブ/パッシブを加重で作る。マルチバリューは正常なら全部返すので別物

## Aurora グローバルデータベース

### rds.global_db_rpo

Aurora Global DBのRPO上限（秒）。全セカンダリのラグが超えたときだけプライマリのコミットが止まる。近いセカンダリを足すと書き込みが続く

## ECR

### ECRプルスルーキャッシュ

初回pull時に上流イメージをキャッシュ。push毎の自動コピーではないのでDRはクロスリージョンレプリケーション

### AMI起動許可（Launch Permission：アカウントID／組織ARN／OU ARN）

**AMI起動許可（Launch Permission）**: AMIの実体は所有アカウントに置いたまま、ModifyImageAttributeで「起動していい」権限を付ける＝共有。対象はアカウントID／組織ARN／OU ARN（OUに後から入ったアカウントも自動）。RAMではAMIは共有できない。暗号化AMIはCMKのキーポリシーも共有が必要（aws/ebsは不可）。別リージョンはCopyImage。

### Image Builder ディストリビューション設定


### CopyPackageVersions（同一ドメイン内で昇格）

**CopyPackageVersions**: CodeArtifactで開発用→本番用へテスト合格版を昇格コピー。同じドメイン内のみ。本番用にアップストリームをつながない。

### リポジトリ作成テンプレート（ECR）


### cdk migrate（--from-scan／--from-stack／--from-path）

**cdk migrate**: 既存からCDKアプリ（L1）を作る。--from-scan＝IaCジェネレーターのスキャン結果から（スタック外の手作りリソース、読み取りのみ、--filterで絞れる）／--from-stack＝既存スタックから（インポートが必要→管理下に入る）／--from-path＝テンプレートファイルから。CfnIncludeはコード化しない。

### IaCジェネレーター（既存リソースのスキャン）


### CloudFormation Git sync


## CloudFront

### オリジングループ（オリジンフェイルオーバー）

指定ステータス/タイムアウトでセカンダリへ同じリクエストを再送。DNS不要、オリジン2つまで

## EC2

### EBS-backed

停止→起動で別ホストへ（ID・データ維持）。再起動は同じホスト

## Kinesis

### BisectBatchOnFunctionError

Kinesis/DynamoDB Streamsでバッチ失敗時に半分ずつ分割して再試行し、不正レコードだけをDLQへ。設定のみ・ストリーム系だけ

### RegisterStreamConsumer（拡張ファンアウト）

Kinesis Data Streamsに拡張ファンアウトのコンシューマーを登録するAPI。コンシューマーごとに1シャードあたり専用2MB/秒・プッシュ配信。
- **こういうときに使う**: 同じストリームを読むLambdaやアプリが増えてIteratorAgeが伸びたとき。LambdaではイベントソースマッピングのEventSourceArnにコンシューマーARNを指定する。
- **まぎらわしいもの**: ParallelizationFactor（読み取り枠は増えない）。UpdateShardCount（シャードを増やしてストリーム構成を変える）。

## セキュリティ

### GuardDuty Lambda Protection

関数の実行時のネットワークの動き（不審な通信やマイニング）を見る。VPC外の関数も対象。Inspectorはデプロイ済みコードの静的な脆弱性検査で、実行時の挙動は見ない。

### Macie カスタムデータ識別子

一般的な個人情報の型にない独自形式（製品IDなど）を、正規表現とキーワードで定義して検出する。

### API Gateway の mTLS（トラストストア）

Private CAでクライアント証明書を発行し、CAのルート証明書をS3のトラストストアに置いてカスタムドメインで指定する。ステージのクライアント証明書は、API Gatewayがバックエンドに自分を証明するもので方向が逆。

### CreateGrant（AWSServiceRoleForAutoScaling）

CMKで暗号化したAMIを他アカウントのAuto Scalingが起動するには、共有先アカウントがサービスリンクロール向けにグラントを作る必要がある。AWS管理キーのキーポリシーは編集できないので共有できない。

## S3

### S3バケットキー（SSE-KMSのKMS呼び出し削減）

SSE-KMSで、S3がバケット単位のデータキーを一定時間使い回す → KMSリクエストが最大99%減、コストとスロットリング対策。CloudTrailのKMSイベントはバケットARN単位になる（暗号化コンテキストもバケットARN）。
- **まぎらわしいもの**: SSE-S3（KMSを使わない）、SSE-KMS単体（オブジェクトごとにKMS呼び出し）

## KMS

### kms:ViaService（指定サービス経由だけキー使用を許可）

KMSキーポリシー/IAMの条件キー。指定サービス（例 s3.<region>.amazonaws.com）経由のリクエストだけキー使用を許可。KMS APIの直接呼び出しは拒否できる。
- **まぎらわしいもの**: kms:CallerAccount（呼び出し元アカウントで絞る）

## ACM

### ACM 期限近接イベント（ACM Certificate Approaching Expiration）

ACMが期限の近い証明書についてEventBridgeへ「ACM Certificate Approaching Expiration」を毎日送る（既定45日前、DaysToExpiryで変更可）。
- **まぎらわしいもの**: Configマネージドルール acm-certificate-expiration-check、AWS Health のイベント

## CodeDeploy

### MinimumHealthyHosts（FLEET_PERCENT / HOST_COUNT）

デプロイ中に正常な状態で残すホストの割合または台数を指定する。FLEET_PERCENT 75なら40台のうち30台が残り、一度に最大10台を更新する。
- **こういうときに使う**: 「常にN台以上は正常に」という条件のもとで、いちばん速くデプロイしたいとき。
- **まぎらわしいもの**: HOST_COUNT（value は残す台数）、HalfAtATime（半分を残す）、OneAtATime（1台ずつ）

## Systems Manager

### {{ssm-secure:名前}}

**{{ssm-secure:名前}}**：SSMドキュメント（例: aws:downloadContent）でSecureStringを実行時だけ復号して参照する書き方。平文に残さない。

### MaxConcurrency / MaxErrors

**MaxConcurrency / MaxErrors**：Run Command／State Managerの実行制御。MaxConcurrency＝同時に実行する台数（数か％）、MaxErrors＝この数を超えて失敗したら残りを止める（3なら4台目の失敗で停止）。数百台に少しずつ流したいときに使う。

### OpsCenter / OpsItem

**OpsCenter / OpsItem**：Systems Managerの運用問題管理。OpsCenter＝問題を集めて管理する場所（チケット管理）、OpsItem＝1件の問題（重要度・カテゴリ・ステータスOpen/In progress/Resolved・関連リソース・関連ランブック）。CloudWatchアラームのアクション／EventBridge／Security Hubから自動作成でき、画面からAutomationランブックを実行。まぎらわしい: Explorer（OpsItem等の集計ダッシュボード）、EventBridge→LambdaでCreateOpsItem（コード保守が要る）。

## CloudWatch SLO

### CloudWatch Application Signals

アプリのリクエスト数・可用性・レイテンシーを自動で集めてSLIにし、SLOを作れるCloudWatchの機能。集計Lambdaやダッシュボードの自作が不要。

### SLO / エラーバジェット / バーンレート

SLOは目標（例: カレンダー月でリクエストの99.9%）。エラーバジェット＝残りの許容失敗量、バーンレート＝それを使う速さ。バーンレートにアラームを付けて違反の前に通知。
