# キーワード

490語

## CodePipeline

### ステージ / アクション

パイプラインは「ステージ＞アクション」の2階層。アクションの種類は Source / Build / Test / Deploy / Approval / Invoke の6つ。
- ステージ内のアクションは runOrder で順番を決め、同じ runOrder なら並列に動く
- 承認は専用ステージにせず、同じステージ内の Approval アクションにもできる
- 承認は PutApprovalResult で行うので、IAM で承認できる人を限定できる

### runOrder

同じステージ内のアクションの実行順。小さい番号から、同じ番号は並列。
- 前の番号のアクションが全部成功してから次の番号へ進む
- 「作成→承認→実行」を1ステージにまとめるなら 1・2・3。ステージを分ければ不要

### 変更セット（CHANGE_SET_REPLACE / EXECUTE）

CloudFormation の Deploy アクションは、モードで動きを切り替える。
- CHANGE_SET_REPLACE＝変更セット作成、CHANGE_SET_EXECUTE＝実行、CREATE_UPDATE＝直接作成/更新、DELETE_ONLY＝削除
- 1アクションは1モードだけ。承認を挟むなら「作成→手動承認→実行」の3アクション
- CloudFormation へ渡すロールは iam:PassRole が必要

### PutJobSuccessResult / PutJobFailureResult

ジョブワーカー（Lambda の Invoke アクションやカスタムアクション）が、独自処理の成否をパイプラインに返す API。
- FIS の StartExperiment は非同期ですぐ返るので、呼ぶだけの CodeBuild や Step Functions はすぐ成功で終わる
- Lambda なら状態を確認し、継続トークンを付けて返せば、パイプラインが後で呼び直してくれる

### 継続トークン

PutJobSuccessResult に continuationToken を付けると、そのジョブは「まだ実行中」のままになる。
- CodePipeline が時間をおいて同じワーカーを呼び直し、トークンを渡してくる
- 非同期の処理（FIS の実験など）の完了を待ってから成否を返すのに使う

### サービスロール / iam:PassRole

CodePipeline のサービスロールに要る権限の一覧。
- アーティファクトストア S3 の読み書きは必須。CMK なら KMS の Decrypt / GenerateDataKey
- 各アクションの起動権限（codebuild:StartBuild、codedeploy:CreateDeployment、ecs:UpdateService、lambda:InvokeFunction など）とソース取得（codestar-connections:UseConnection など）
- CloudFormation にロールを渡すなら iam:PassRole、クロスアカウントなら sts:AssumeRole

## CodeBuild / CodeCommit

### buildspec

トップレベルは version / env / phases / reports / artifacts / cache。install / pre_build / build / post_build は phases の中に書く。
- env には variables / parameter-store / secrets-manager を書ける
- phases には commands のほか finally（成否に関係なく実行）も書ける

### ビルドステータスのレポート

CodeBuild のビルドの成否を、GitHub や Bitbucket のコミットや PR に表示する機能。
- PR をマージする前にビルド結果を確認させたいときの決め手
- Webhook と組み合わせると、PR ごとにビルドを走らせて結果を PR に出せる

### カスタムDockerイメージ

CodeBuild のビルド環境に、自分で用意した Docker イメージ（ECR や Docker Hub）を使うこと。
- ECR ならリポジトリポリシーで CodeBuild のサービスロールに pull を許可する
- ビルドのたびに依存ツールを install する時間を減らし、環境を固定できる

### 特権モード（privilegedMode）

CodeBuild のビルドコンテナの中で docker build するために、Docker デーモンを使えるようにする設定。
- Windows 環境と Lambda コンピュートでは使えない
- ECR の認証エラーは解決しない（認証は aws ecr get-login-password と docker login）

### CodeCommitトリガー / 通知ルール

トリガーはプッシュやブランチ作成で、送信先は SNS と Lambda。通知ルールは人への通知用で、送信先は SNS と Chatbot。
- EventBridge なら PR の状態変化まで取れ、CodeBuild を直接ターゲットにできる

### pullRequestCreated / referenceUpdated

CodeCommit の EventBridge イベントは、Pull Request State Change と Repository State Change の2種類。
- Repository State Change の detail.event は referenceCreated / referenceUpdated / referenceDeleted（ブランチ・タグ）
- Pull Request State Change の detail.event は pullRequestCreated / pullRequestSourceBranchUpdated / pullRequestStatusChanged / pullRequestMergeStatusUpdated

## CodeDeploy / SAM / CDK

### アプリケーション / デプロイグループ

アプリケーション＝何を配るか（EC2/オンプレ、ECS、Lambda から1つ）。デプロイグループ＝どこへ・どう配るか。
- デプロイグループにはタグや ASG、ターゲットグループ、デプロイ設定、インプレース/Blue-Green、アラームと自動ロールバックを設定する
- フリート（同じ役割のサーバー群）ごとにデプロイグループを作る

### CodeDeployエージェント

EC2/オンプレでは、各インスタンスのエージェントが S3（または GitHub）からリビジョンを取り、フックを実行する。
- ASG で増えた台も対象にするには、起動テンプレートの AMI にエージェントを入れておく
- S3 から取る権限はインスタンスプロファイルに付ける
- ECS / Lambda のデプロイにはエージェントは不要

### taskdef.json / imagedefinitions.json

CodeDeploy で ECS の Blue/Green をするなら appspec.yaml と taskdef.json が必要。
- ローリング更新なら、標準の Amazon ECS デプロイアクションと imagedefinitions.json（コンテナ名とイメージ URI）で足り、CodeDeploy は不要
- appspec の Resources に置き換え用タスク定義、Hooks に検証用の Lambda を書く

### CDK assertions / Aspects

assertions は synth したテンプレートの単体テスト用モジュール。Aspects は synth 時にコンストラクトツリーを全部たどって検査・変更する仕組み。
- assertions は Template.fromStack、hasResourceProperties などで検証する
- Aspects でエラー注釈を付けると synth が失敗し、デプロイ前に止められる
- デプロイ後のコンソール変更は Config ルール＋自動修復で直す

### FIS

障害注入の実験サービス。CodePipeline には FIS 専用のアクションがない。
- パイプラインから呼ぶなら Lambda の Invoke アクション（または Step Functions）
- StartExperiment は非同期なので、完了を待つなら継続トークン付きで返す Lambda にする
- 停止条件（CloudWatch アラーム）で、影響が大きくなったら自動で止められる

### Synthetics カナリア（監視スクリプト）

CloudWatch Synthetics の外形監視。ログインなど本物の API 呼び出しを定期実行するスクリプト。
- 応答の中身の異常にも気づける。デプロイ後の検証として Lambda や CodeBuild から実行する
- CodeDeploy の Canary デプロイ（トラフィックを段階的に移す）とは別物

## ECR / CodeArtifact / Image Builder

### imageCountMoreThan（最新N個超で削除）

ECR ライフサイクルポリシーの countType。countNumber を超えた古いイメージが期限切れになる。
- tagStatus（tagged / untagged / any）で対象を絞る。tagged なら tagPrefixList か tagPatternList が必要
- countUnit は使わない（sinceImagePushed のときだけ days）

### sinceImagePushed（push後N日で削除）

countType が sinceImagePushed のとき、push から指定日数（countUnit は days）を過ぎたイメージが期限切れになる。
- 「最新N個を残す」は imageCountMoreThan、「N日たったら消す」は sinceImagePushed
- tagStatus で、タグなしイメージだけを期限切れにする使い方ができる

### ライフサイクルポリシー（tagPrefixList / imageCountMoreThan / sinceImagePushed / rulePriority）

ECR のイメージを自動で期限切れにするルール。rulePriority の小さい順に評価し、1ルールに countType は1つ。
- アクションは expire のみ。期限切れにしてから削除される
- 期限切れの予定は GetLifecyclePolicyPreview で事前に確認できる

### クロスリージョンレプリケーション

ECR のレプリケーション設定で、リージョンやアカウントをまたいでイメージを複製する。
- 設定後に push されたイメージだけが複製される。既存は pull → タグ付け直し → push で手動コピー
- プルスルーキャッシュは上流が障害中だと取れないので、DR には向かない

### ecr.api / ecr.dkr / S3ゲートウェイエンドポイント

閉じた VPC から ECR のイメージを pull するのに要る3つのエンドポイント。
- ecr.api＝認証トークンなどの API、ecr.dkr＝Docker の pull / push
- イメージレイヤーの本体は S3 にあるので、S3 ゲートウェイエンドポイントも必要

### タスク実行ロール / タスクロール

ECS の2種類のロール。実行ロールは ECS エージェントが、タスクロールはコンテナの中のアプリが使う。
- 実行ロール＝ECR からの pull、CloudWatch Logs への送信、Secrets Manager / Parameter Store の値の取得
- イメージを取れない・ログが出ない → 実行ロール、アプリが AWS API を呼べない → タスクロール

### aws:PrincipalOrgID

リクエスト元のプリンシパルが属する組織の ID を表す条件キー。
- リソースポリシーで、組織内の全アカウントをアカウント ID を並べずに許可できる
- 仲間：aws:PrincipalOrgPaths（OU のパス）、aws:ResourceOrgID

### Published / Unlisted / Archived / Disposed

CodeArtifact のパッケージバージョンの状態。
- Unlisted＝一覧に出ないだけで、バージョンを指定すれば取れる
- Archived＝ダウンロードを拒否するが、アセットは残り、Published に戻せる
- Disposed＝アセットを消す。元に戻せない

### オリジン制御

CodeArtifact で、パッケージごとに publish（社内から公開）と upstream（外部から取り込み）を別々に ALLOW / BLOCK する設定。
- 社内パッケージは upstream を BLOCK すれば、公開レジストリの同名パッケージを取り込まない
- 依存関係の混同（dependency confusion）攻撃の対策

### IAM Roles Anywhere

オンプレなどのサーバーが、X.509 証明書で IAM ロールの一時認証情報を取る仕組み。
- 信頼アンカーに社内 CA（または ACM Private CA）を登録し、プロファイルでロールを指定する
- CRL を取り込んで、特定の証明書だけ失効できる

### CA（認証局）

証明書を発行し、「この証明書は本物」と保証する機関。
- IAM Roles Anywhere では、社内 CA や ACM Private CA を信頼アンカーとして登録する
- ACM Private CA はプライベート証明書用で、ACM のパブリック証明書とは別

### CRL（証明書失効リスト）

CA が失効させた証明書の一覧をまとめて配る方式。
- IAM Roles Anywhere は CRL をインポートでき、失効した証明書からの認証を拒否できる
- 1台だけ止めたいときは CRL に載せる

### OCSP（失効をその都度問い合わせ）

証明書が失効しているかを、接続のたびに CA に問い合わせる方式。
- CRL は一覧をまとめて配るので、更新の間隔ぶん反映が遅れることがある
- IAM Roles Anywhere の失効は CRL のインポートで行う

### aud / sub（OIDCトークンの条件キー）

OIDC ID トークンのクレーム。aud＝トークンの対象（クライアント ID）、sub＝ユーザーや主体。
- 信頼ポリシーでは IdP のドメイン名を前に付けたキー（例 token.actions.githubusercontent.com:sub）を使う
- aud で「自分向けのトークンか」を確かめ、sub でリポジトリやブランチを絞る

## 高可用性・DR

### オリジングループ（オリジンフェイルオーバー）

CloudFront でプライマリとセカンダリの2つのオリジンを持ち、失敗時に同じリクエストをセカンダリへ再送する。
- 指定ステータス（500/502/503/504 など）やタイムアウトで切り替わる。オリジンは2つまで
- DNS の切り替えが不要で、リクエスト単位。優先順位で選ぶので、レイテンシーでの振り分けはしない

### Origin Shield

CloudFront のエッジとオリジンの間に置く、追加のキャッシュ層。
- 複数のエッジからのリクエストをまとめてオリジンへ行くので、オリジンの負荷とコストを減らせる
- オリジンに近いリージョンを選ぶ。オリジングループ（フェイルオーバー）とは目的が違う

### DynamoDB グローバルテーブル

複数リージョンにレプリカを持ち、どのリージョンでも読み書きできるマルチアクティブなテーブル。
- 変更は他のリージョンへ自動で複製される
- 同じ項目を複数リージョンで同時に更新すると、最後の書き込みが勝つ

### ARCゾーンシフト / ゾーンオートシフト

障害のある AZ から、ロードバランサーなどのトラフィックを外す ARC の機能。
- ゾーンシフト＝手動で外す。ゾーンオートシフト＝AWS が AZ の障害を検知して自動で外す
- 一時的な措置で、最大3日で自動的に失効する

### ゾーンシフトの前提 / 統合

ゾーンシフトを使うための条件。
- 対応リソースは ALB、NLB、ASG、EKS など。ALB は「ゾーンシフトの統合」を有効にする
- 残りの AZ に、外した AZ ぶんの余裕容量があることが前提（推奨）
- ALB はターゲットグループのクロスゾーン負荷分散をオフにしておくと、障害 AZ のターゲットへの送信も止まる

### ARCルーティングコントロール

Route 53 ARC の、人が明示的に切り替える On / Off スイッチ。クラスターの5つのエンドポイントで管理される。
- Route 53 のヘルスチェックと組み合わせて、リージョンやセル単位でトラフィックを切り替える
- ヘルスチェックの自動判定ではなく、手動で切り替えるのが特徴

### アサーションルール

対象のコントロール自身の状態を条件にするセーフティールール。
- 例：「最低1つのコントロールが On」→ 全部 Off にして全断するのを防ぐ
- ゲーティングルールは、別の門番コントロールの状態で変更できるかを決める

### ゲーティングルール

別の門番（ゲーティング）コントロールの状態で、対象を変更できるかを決めるセーフティールール。
- 例：門番が Off のときだけ、対象を切り替えられる
- アサーションルールは、対象コントロール自身の状態を条件にする

### クロスゾーン負荷分散（既定：ALB有効／NLB無効）

オンだと、各 AZ の LB ノードが他の AZ のターゲットにも配る。NLB と GWLB は既定でオフ。
- ALB は常にオンで、ターゲットグループ属性 load_balancing.cross_zone.enabled=false でだけオフにできる
- 属性の値は true / false / use_load_balancer_configuration（LB の設定を継承）
- ゾーンシフトと組み合わせるとき、オフにしておくと障害 AZ のターゲットへ送らない

### ターゲットグループ属性

ターゲットグループ単位の設定。ヘルスチェック、スティッキー、登録解除の遅延（deregistration_delay）、クロスゾーン負荷分散など。
- LB 単位の属性（アクセスログ、削除保護など）とは置き場所が違う

### スティッキーセッション（ALB＝Cookie／NLB＝送信元IP）

同じクライアントを同じターゲットへ振り続ける、ターゲットグループの機能。
- ALB は Cookie（AWSALB、またはアプリの Cookie）、NLB は送信元 IP で判断する
- セッション情報を ElastiCache などに出せば、スティッキーに頼らなくてよい

### ElastiCache for Redis（セッション外出し）/ Memcached

セッション情報などを置くインメモリのキャッシュ。
- セッションを外に置くと、どのインスタンスでも処理でき、スケールインや障害でログアウトしない
- Redis はレプリケーション・永続化・フェイルオーバーがある。Memcached は単純なキャッシュ向けで、それらがない

### Global Accelerator（Anycast静的IP）

2つの Anycast の静的 IP で受け、AWS のグローバルネットワーク経由でエンドポイント（ALB、NLB、EC2、EIP）へ届けるサービス。
- トラフィックダイヤルやヘルスチェックで、リージョン間の切り替えができる
- CloudFront は HTTP のキャッシュ向け、Global Accelerator は TCP/UDP 全般で静的 IP が要るとき

### パイロットライト

DB 層だけ継続して複製し（クロスリージョンリードレプリカ）、アプリ層は最小構成で待機する DR 戦略。
- 障害時：レプリカを昇格 → ASG の希望容量を増やす → Route 53 のフェイルオーバーで切り替える
- バックアップ＆リストアは RPO/RTO が大きく、ウォームスタンバイはアプリも縮小して動かす

### RTO / RPO

RTO＝復旧までにかかってよい時間（T＝Time）、RPO＝失ってよいデータの時点（P＝Point）。
- バックアップ＆リストア → パイロットライト → ウォームスタンバイ → マルチサイトの順に小さくなり、コストが上がる

### クロスリージョンリードレプリカ

別リージョンに読み取り専用の複製を置き、非同期で複製する。
- DR では障害時に昇格して書き込み可能にする（昇格すると複製は止まる）
- パイロットライトの「DB 層だけ継続複製」の部分にあたる

### RDS Proxy（読み取り専用エンドポイント）

接続をプールして使い回し、Lambda などからの大量接続をさばく。
- 既定のエンドポイントは常にライター行き。読み取りをリーダーへ分けるなら読み取り専用エンドポイントを作る
- 認証情報は Secrets Manager で管理でき、IAM 認証も使える。フェイルオーバー時も接続を維持しやすい

### 静的安定性

障害が起きても、新しいリソースの起動やスケーリングに頼らず動き続けられる設計。
- AZ が N 個なら、各 AZ にあらかじめ必要量の 1/(N-1) を置いておく
- 1つの AZ が落ちても残りで足り、障害後の起動を待たない

### スイッチオーバー

セカンダリが最新まで同期してから役割を入れ替える、計画的な切り替え。
- RPO はゼロで、旧プライマリは自動でセカンダリになる
- 障害時に強制的に切り替えるフェイルオーバーとは別

## スケーリング・サーバーレス・ストリーム

### バッチサイズ（SQS→Lambdaのまとめ受信数）

SQS をイベントソースとする Lambda が、1回の呼び出しで受け取る最大メッセージ数（標準は最大10,000、FIFO は最大10）。
- キューから取れた分だけ渡される。選んで取るわけではない
- 1つでも失敗すると既定ではバッチ全体が再配信される → ReportBatchItemFailures

### ReportBatchItemFailures

Lambda が失敗したメッセージの ID だけを batchItemFailures で返す設定（FunctionResponseTypes）。
- 成功したメッセージは削除され、失敗したものだけ再配信される
- 全部やり直す無駄と、成功分の重複処理を減らせる

### ASGヘルスチェックタイプ（EC2 / ELB）

EC2 タイプはステータスチェックだけ、ELB タイプはターゲットグループのヘルスチェック結果も見る。
- ELB で異常になると、ASG がそのインスタンスを終了し、起動テンプレートから新しい台を作る
- EC2 タイプのままだと、アプリが応答しなくてもステータスチェックが正常なら置き換えない

### スケーラブルターゲット（Application Auto Scaling）

Application Auto Scaling に登録する「増減してよい値」。リソース ID＋スケーラブルディメンション＋最小/最大容量。
- 登録したあとにターゲット追跡やステップスケーリングのポリシーを付ける
- 対象は ECS サービス、DynamoDB、Lambda のプロビジョンド同時実行、Aurora レプリカなど（EC2 は ASG）

### ウォームプール（Stopped待機）

初期化済みのインスタンスを Stopped（または Running / Hibernated）で待機させ、スケールアウトを速くする ASG の機能。
- Stopped なら課金は EBS 分だけ
- ReuseOnScaleIn を有効にすると、スケールインで終了せずウォームプールへ戻す

### 予約済み同時実行数（専用枠＋上限）vs プロビジョニング済み同時実行（事前起動）

予約済みは関数専用の枠で、同時実行数の上限にもなる（事前起動はしない）。プロビジョニング済みは実行環境を事前に起動しておく。
- プロビジョニング済みはコールドスタートをなくす。バージョンかエイリアスに設定する
- どちらも Application Auto Scaling のスケジュールで調整できる

### スケジュールされたスケーリング（Lambda PC）

Application Auto Scaling で、決まった時刻に最小/最大容量を変えるスケーリング。
- Lambda のプロビジョニング済み同時実行にも使える（朝のピーク前に増やすなど）
- 予測できない急増には向かず、ターゲット追跡などと組み合わせる

### SQSイベントソースマッピング（最大同時実行数）

Lambda が SQS をポーリングし、まとめて関数に渡す設定。
- 最大同時実行数（ScalingConfig の MaximumConcurrency、2〜1,000）で、そのイベントソースの並列数の上限を決められる
- 下流の DB を守るとき、関数全体の予約済み同時実行ではなくキュー単位で絞れる

### ApproximateAgeOfOldestMessage ⇔ IteratorAgeMilliseconds（セットで）

どちらも「読み取り・処理側が追いついていない」サイン。
- ApproximateAgeOfOldestMessage＝SQS でいちばん古いメッセージがキューにある時間
- IteratorAgeMilliseconds＝Kinesis / DynamoDB Streams で、最後に読んだレコードが書き込まれてからの時間
- 対策は処理側の並列度を上げる（コンシューマー追加、ParallelizationFactor など）

### WriteThrottleEvents

DynamoDB で、書き込みが制限（スロットリング）された回数のメトリクス。
- 読み取り側は ReadThrottleEvents
- オンデマンドでも、テーブルやパーティションの上限を超えると発生しうる

### DAX（読み取りキャッシュ）

DynamoDB 専用のインメモリキャッシュ。結果整合性の読み取りをマイクロ秒単位で返す。
- 強い整合性の読み取りは DynamoDB へ直接行く
- アプリは DAX クライアントを使う。DynamoDB の API と互換

### IncreaseStreamRetentionPeriod

Kinesis Data Streams の保持期間を延ばす API。既定24時間、最大365日。
- 保持期間内なら読み直し（再処理）ができる。短くするのは DecreaseStreamRetentionPeriod
- コンシューマーが遅れて保持期間を過ぎるとデータが失われる

### KPL集約

KPL（Kinesis Producer Library）で、複数のユーザーレコードを1つの Kinesis レコードにまとめること。
- 1シャードあたり1,000レコード/秒の上限を、まとめた後の数で数えられるので効率が上がる
- 集約したレコードは KCL など対応したコンシューマーで展開する
- シャード追加や KPL 集約は書き込み側の対策。読み取りの遅れには読み取り側の対策

### KCLリース

KCL（Kinesis Client Library）は、シャードごとのリースを DynamoDB テーブルに記録して、ワーカー間で分担する。
- ワーカーを増やすとリースが再分配され、読み取りが並列になる
- IteratorAge が伸びていて書き込みに余裕があるなら、ワーカーを増やす

### 拡張ファンアウト（RegisterStreamConsumer）

登録したコンシューマーごとに、1シャードあたり専用の 2MB/秒 を HTTP/2 のプッシュで配る。
- 同じストリームを読む Lambda やアプリが増えて IteratorAge が伸びたときに使う
- Lambda ではイベントソースマッピングの EventSourceArn にコンシューマーの ARN を指定する
- 読み取り帯域を増やすもので、ParallelizationFactor では帯域は増えない

### IteratorAge（Kinesis読み出しの遅れ）

最後に読んだレコードが、ストリームに書き込まれてからの経過時間（ミリ秒）。
- 0 に近いほど追いついている。上がり続けるなら読み取り側が遅い
- 対策はシャードを増やす、ParallelizationFactor を上げる、拡張ファンアウト

### ParallelizationFactor（1シャード最大10並列）

Lambda のイベントソースマッピングで、1シャードを同時に処理するバッチ数（1〜10）。
- 同じパーティションキーの順番は保たれる
- シャードを増やさずに処理の並列度を上げられる。読み取り帯域そのものは増えない

### イベントソースマッピング（ESM）

Lambda が SQS、Kinesis、DynamoDB Streams、MSK などをポーリングして、バッチで関数に渡す設定。
- バッチサイズ、ParallelizationFactor、BisectBatchOnFunctionError、最大再試行回数、失敗時の送信先などを設定できる
- S3 や SNS からの起動はプッシュ型で、ESM ではない

### EKS Auto Mode

ノードの用意・スケーリング・更新や、ロードバランサー、ブロックストレージを AWS が管理する EKS のモード。
- Karpenter ベースで、Pod の要求に合わせてノードを自動で用意する
- ノードは AWS 管理で、SSH でのログインはできない

### IRSA（ebs-csi-controller-sa）

Kubernetes のサービスアカウントに IAM ロールを結び付ける仕組み。例は EBS CSI ドライバーの ebs-csi-controller-sa。
- クラスターの OIDC プロバイダーを IAM に登録し、ロールの信頼ポリシーでサービスアカウントを条件にする
- ノードのインスタンスロールにまとめるより、Pod 単位で最小権限にできる

### EBS CSIドライバー

EBS ボリュームを、Kubernetes の PersistentVolume として動的に作成・アタッチするドライバー。
- EKS のアドオンとして入れられ、IRSA か Pod Identity で権限を渡す
- StorageClass で gp3 などの種類や暗号化を指定できる

### CompleteLifecycleAction（ライフサイクルフックの待機を終わらせる合図、CONTINUE／ABANDON）

ライフサイクルフックで待機しているインスタンスの待機を終わらせ、Auto Scaling に処理を再開させる API。
- **こういうときに使う**: 終了前のログ退避や起動時の初期化が終わったことを知らせる。
- 結果は CONTINUE か ABANDON（起動時は破棄して終了、終了時はどちらでも終了）
- 呼ばないとハートビートタイムアウト（既定3600秒）まで待ち、DefaultResult で進む。延長は RecordLifecycleActionHeartbeat

### CapacityProviderReservation

ECS のキャパシティープロバイダーのマネージドスケーリングが使う予約率のメトリクス。
- PROVISIONING 中（置き場待ち）のタスクも数えるので、必要な分だけインスタンスが増える。CPUReservation は配置済みだけ
- マネージド終了保護と ASG のスケールイン保護をセットにすると、タスクが動いているインスタンスは消されない

## 分析・データ収集

### AppFlow（対応SaaS→S3）/ EventBridgeスケジュール＋Lambda

AppFlow は SaaS（Salesforce、ServiceNow など）と AWS（S3、Redshift など）の間でデータを転送するノーコードのサービス。
- スケジュール、イベント、オンデマンドで実行できる
- 対応していない独自の REST API なら、EventBridge スケジュール＋Lambda で取得する

## 監視・ログ

### S3サーバーアクセスログ（認証失敗も記録）

S3 バケットへのリクエストをベストエフォートで記録する（遅れる・欠けることがある）。
- 無効な認証情報や署名不一致で失敗したリクエストも、送信元 IP とオブジェクトキー付きで残る
- CloudTrail のデータイベントは、認証に成功した API 呼び出しが中心

### EventBridgeターゲットのDLQ（SQS標準キューのみ。配信失敗分だけ残す。アーカイブとは別）

ターゲットへの配信に失敗したイベントだけを、SQS の標準キューに残す設定。FIFO キューは DLQ にできない。
- 再試行は再試行ポリシー（MaximumRetryAttempts、MaximumEventAgeInSeconds）で決める
- アーカイブ（イベントの保存と再生）とは別物

### X-Ray トレース／セグメント／サブセグメント

X-Ray のデータの単位。トレース＝リクエスト全体、セグメント＝サービスごとの処理、サブセグメント＝その中の下流呼び出し。
- サービスマップで、サービス間の呼び出しと遅延・エラーを見られる

### X-Ray サンプリングルール（リザーバー＋固定レート）

どのリクエストをトレースするかを、リザーバー（毎秒必ず記録する件数）＋固定レート（残りの割合）で決めるルール。
- サービス名、HTTP メソッド、URL パスなどで対象を絞れる
- 既定は毎秒1リクエスト＋5%

### X-Rayデーモン（UDP 2000）

SDK から UDP の2000番でセグメントを受け取り、まとめて X-Ray へ送るプロセス。
- EC2、ECS（サイドカー）、Elastic Beanstalk などで動かし、アプリは SDK（または ADOT）で計装する
- Lambda ではアクティブトレースを有効にするだけで、デーモンは自動で動く
- デーモンには X-Ray への書き込み権限（インスタンスロールやタスクロール）が必要

### ADOT（AWS Distro for OpenTelemetry）

OpenTelemetry の AWS 向けディストリビューション。トレースやメトリクスを X-Ray、CloudWatch、AMP などへ送る。
- ベンダーに依存しない計測にしたいときに使う
- CloudWatch Application Signals は ADOT で計装して使える

### OpsWorks（2024年終了→SSMへ）

Chef / Puppet のマネージドサービス。2024年5月に終了した。
- 代わりは Systems Manager での構成管理（State Manager、Automation）

### 入力トランスフォーマー（EventBridgeで整形）

EventBridge で、イベントの一部を取り出してターゲットへ渡す内容を作り替える機能。
- 入力パスで変数を定義し、入力テンプレートに埋め込む
- SNS 経由だと SNS の形式で包まれる。整形した本文をそのまま送るなら Lambda や API 送信先

### API宛先（EventBridgeからWebhookへ直接POST）

EventBridge から外部の HTTP エンドポイント（Webhook など）へ直接 POST する仕組み。
- 接続（Connection）に認証情報（API キー、Basic、OAuth）を持たせる。呼び出しレートの上限も設定できる
- Lambda を書いて転送する必要がなくなる

### RevokeSecurityGroupIngress / AuthorizeSecurityGroupIngress

セキュリティグループのインバウンドルールを削除する API（追加は Authorize、アウトバウンドの削除は RevokeSecurityGroupEgress）。
- 0.0.0.0/0 の SSH を開けられたら、EventBridge（CloudTrail のイベント）→ Lambda で Revoke を呼んで自動で閉じるのが定番

### ASG通知（SNSへ4種）とEventBridge（細かく絞れる）

ASG の通知は SNS へ、起動・終了・起動失敗・終了失敗の4種類だけ送れる。
- EventBridge なら ASG 名や理由で絞れ、Lambda・SSM Automation・Step Functions へ直接送れる
- ライフサイクルフックのイベントも EventBridge で拾える

### TriggeredRules（ルール一致回数）

EventBridge ルールがイベントに一致した回数のメトリクス。
- 0 のままなら、イベントパターンの書き間違い（source や detail-type）を疑う
- 一致しているのに動かないなら FailedInvocations を見る

### FailedInvocations（ターゲット呼び出し失敗）

ルールに一致したが、ターゲットの呼び出しに失敗した回数のメトリクス。
- ターゲットへの権限（EventBridge のロールやリソースポリシー）を疑う
- 失敗したイベントを残したいなら、ターゲットに DLQ を付ける

### EventBridgeルールはイベントパターンかスケジュールのどちらか一方

1つの EventBridge ルールが持てるのは、イベントパターンかスケジュールのどちらか一方だけ。
- 「イベントが来たら深夜2時に実行」は、イベントで Lambda を起動し、RegisterTaskWithMaintenanceWindow でタスクを予約する
- スケジュールは cron 式か rate 式で書く

### RegisterTaskWithMaintenanceWindow（ウィンドウにタスク予約）

SSM のメンテナンスウィンドウにタスク（Run Command、Automation、Lambda、Step Functions）を登録する API。
- 優先度、同時実行数、エラーの上限、ターゲットを指定できる
- 決まった時間帯にだけ実行したい処理を、イベントから予約するのに使う

### EventBridgeはイベントJSONを丸ごとLambdaへ渡せる（メトリクスは数字だけ）

EventBridge はイベント JSON を丸ごと（または整形して）ターゲットへ渡せる。CloudWatch メトリクスは数値だけ。
- detail.userIdentity.arn（誰が）や responseElements（作られたリソース）を Lambda で読める
- CloudTrail の管理イベントの API 呼び出しは、EventBridge にイベントとして届く

### Fleet Manager（マネージドノードをGUIで操作）

Systems Manager のコンソールで、マネージドノードを GUI で見たり操作したりする画面。
- OS の情報、ファイルシステム、ログ、パフォーマンス、プロセスなどを見られる
- DHMC（デフォルトのホスト管理設定）の設定場所でもある
- シークレットの保管やローテーションは Secrets Manager の役割

### DHMC（デフォルトのホスト管理設定）

インスタンスプロファイルがなくても、EC2 を SSM のマネージドノードにする設定。
- 既存のインスタンスプロファイルとは共存できる。リージョンごとに1回設定
- 前提は IMDSv2 と新しい SSM Agent

### アカウントレベルのサブスクリプションフィルター（PutAccountPolicy / SUBSCRIPTION_FILTER_POLICY）

ロググループごとではなく、アカウント（そのリージョン）に置くサブスクリプションフィルター。
- PutAccountPolicy で policyType を SUBSCRIPTION_FILTER_POLICY にする。送信先は Kinesis Data Streams、Firehose、Lambda
- 今あるロググループも、これから作られるロググループも対象
- 組織全体への一括適用はできないので、StackSets や各アカウントで設定する

### PutSubscriptionFilter

特定のロググループにサブスクリプションフィルターを付ける API。
- 新しいロググループの作成（CreateLogGroup）を EventBridge で検知し、Lambda がこれを呼ぶと、転送を自動で始められる
- 送信先にクロスアカウントの送信先を指定できる

### クロスアカウント送信先

他アカウントのサブスクリプションフィルターからの転送を受ける、CloudWatch Logs の送信先（destination）。
- 監査アカウントに Firehose → S3 を置き、それを指す送信先を作る
- アクセスポリシーに組織 ID を書けば、複数アカウントをまとめて許可できる
- S3 はサブスクリプションフィルターの送信先に直接指定できない

### メトリクスフィルター（ディメンション／遡れない）

フィルターパターンに一致したログを数えて、CloudWatch メトリクスにする。
- JSON なら { $.statusCode = 5* } のようにフィールドを指定でき、ディメンションでサービス別に分けられる
- 作った後のログだけが対象で、過去分にはさかのぼらない

### フィルターパターン（メトリクスフィルター／サブスクリプションフィルター）

CloudWatch Logs に入ってきたログのうち、どれを拾うかを決める条件式。
- JSON は { $.status = "success" }、スペース区切りのログは [...] 形式、文字列は "ERROR" のように書く
- Logs Insights のクエリ構文とは違う

### Metric Math（SORT など。既存メトリクスを数式で加工）

既存のメトリクスを数式で加工して、新しい時系列を作る機能。
- SORT で大きい順に並べ、SLICE で上位だけ残せる（ロググループごとの IncomingBytes の上位をダッシュボードに出すなど）
- ログ本文を読まないので、Logs Insights のようなスキャン料金はかからない

### Logs Insights（アラーム不可）

ログをその都度クエリして調べる機能。スキャンしたデータ量で課金される。
- クエリ結果にアラームは作れない
- 継続して監視・通知したいなら、メトリクスフィルターでメトリクスを作ってアラームを付ける

### メトリクスストリーム

CloudWatch メトリクスを、Firehose 経由で S3 や外部の監視サービスへ押し出し続けるプッシュ型の仕組み。
- フィルターなしなら、そのアカウント・リージョンの全メトリクスが対象で、新しい名前空間も自動で流れる
- GetMetricData の定期取得はプル型で、メトリクスが増えるたびに保守が要る

### 詳細モニタリング

EC2 の基本メトリクスの間隔を、5分から1分にするだけの設定。
- メモリやディスク使用率のメトリクスは増えない
- 1分間隔のアラームで、より早く反応できる

### Fluent Bit / FireLens

コンテナのログを CloudWatch Logs、Firehose、OpenSearch などへ送る仕組み。保管の土台で、通知はしない。
- FireLens は ECS のログドライバーで、Fluent Bit（または Fluentd）をサイドカーとして使う
- 通知はメトリクスフィルター＋アラームなどで行う

### ALBアクセスログ（約5分ごとにS3）

ALB のリクエストごとに、送信元 IP、ターゲット、応答コード、処理時間などを記録するログ。
- S3 に約5分ごとにまとめて書き出され、Athena で分析するのが定番
- リアルタイム性はないので、すぐ検知したいならメトリクスや CloudWatch Logs

### WAFのログ（送信先: CloudWatch Logs / S3 / Firehose）

ウェブ ACL が処理したリクエスト1件ずつの記録。ALLOW / BLOCK / COUNT と当たったルールが入る。
- Firehose の名前は aws-waf-logs- で始まる必要がある
- BLOCK を通知したいだけなら、CloudWatch Logs＋メトリクスフィルター＋アラーム＋SNS

### ec2:AssociateAddress（Elastic IPをEC2/ENIに関連付けるAPI。Allocate=取得、Associate=関連付け、Disassociate=外す、Release=返す。公開を止めるならSCPでAssociateAddressをDeny）

Elastic IP を EC2 や ENI に関連付ける API。
- AllocateAddress＝取得、DisassociateAddress＝外す、ReleaseAddress＝返す
- 公開されるのは関連付けた瞬間なので、公開を禁止したいなら SCP で AssociateAddress を Deny する

### s3-bucket-ssl-requests-only（Configマネージドルール。バケットポリシーにaws:SecureTransport=falseのDenyがあるか検査。Deny自体はバケットポリシーに書く）

S3 バケットが HTTPS のみを許可しているかを検査する Config マネージドルール。
- バケットポリシーに aws:SecureTransport=false のリクエストを Deny する条件があるかを見る。Deny 自体はバケットポリシーに書く
- 組織コンフォーマンスパックで配り、自動修復（SSM Automation など）で Deny を足す構成が定番

### Firewall Managerの自動修復（WAFポリシーで有効化→ウェブACL未関連付けのALB/API Gatewayに自動で関連付け。Configは見張り役。WAF・SG・Shield・Network Firewallのポリシーにも）

Firewall Manager のポリシーから外れたリソース（WAF の関連付けが外れた ALB など）を検知して、自動で再適用する機能。
- Firewall Manager は WAF、Shield Advanced、セキュリティグループ、Network Firewall などのポリシーを組織全体で一元管理する
- Config の自動修復（SSM Automation や Lambda で違反を直す）とは別の仕組み
- Organizations と Config が有効になっていることが前提

### WAFの終端アクション（Allow／Blockは一致した時点で評価終了、マネージドルールのSQLiはBlock側、許可リストはIPセット一致Allow＋デフォルトBlock）

WAF の Allow と Block は終端アクションで、一致した時点で評価が終わる。Count は次のルールへ進む。
- ルールは優先度の小さい順に評価される
- 許可リスト型は、マネージドルール（SQLi など）を先に置き、IP セット一致で Allow、デフォルトアクションを Block にする

### S3 オブジェクトロック

WORM で、保持期間のあいだオブジェクトの削除や上書きを防ぐ S3 の機能。バージョニングが前提。
- ガバナンスモード＝特別な権限があれば解除できる。コンプライアンスモード＝root でも解除できない
- 既存のバケットでも後から有効にできる

### ECR Image Action（EventBridge）

ECR へのイメージの push が成功したときに、EventBridge に届くイベント。
- detail に action-type（PUSH）、result（SUCCESS）、repository-name、image-tag などが入る
- EventBridge ルールで拾って CodePipeline を起動すると、パイプライン同士を疎結合でつなげる

### CloudWatchエージェントが要るメトリクス（mem_used_percent / disk_used_percent）

メモリ、ディスク使用率、スワップ、procstat（プロセス単位）は OS の中の情報なので、CloudWatch エージェントが要る。
- エージェントの設定は Parameter Store に置ける。ログの収集や StatsD / collectd の受信もエージェント
- 標準で取れるのは CPU、ネットワーク、ディスク I/O、ステータスチェックなど

## 分析（Athena / Glue）

### Glueデータカタログ（Athenaと常にセット）

テーブル定義（スキーマ、S3 の場所、形式）を持つメタデータの置き場。Athena のテーブル定義は常にここにある。
- Glue ETL や Redshift Spectrum、EMR からも使える

### Glueクローラー（任意・スキーマ自動追従）

S3 などのデータを読み、スキーマを推測してデータカタログのテーブルを作る・更新する。
- 定期実行すれば、スキーマの変化に自動で追従できる
- 任意で、形式が決まったログ（S3 アクセスログ、ALB ログ）は CREATE TABLE で手で作ってもよい

### Athenaワークグループ

Athena のクエリの実行を分けて管理する単位。
- クエリ結果の出力先、暗号化、スキャン量の上限（クエリ単位・ワークグループ単位）を設定できる
- チームごとのコスト管理や CloudWatch メトリクスの確認に使える

### QuickSight（SPICE）

QuickSight は BI の可視化サービス。SPICE は取り込んだデータをメモリに持ち、高速に集計するエンジン。
- Athena で S3 のログをテーブル化し、QuickSight でダッシュボードにする組み合わせが定番

### procstat（プロセス単位のメトリクス）

指定したプロセスの CPU・メモリ・ファイルディスクリプタなどを集める、CloudWatch エージェントのプラグイン。
- プロセス名、PID ファイル、実行ファイルのパターンで対象を指定する
- 特定のプロセスが落ちていないか、暴走していないかの監視に使う

## ドリフト検知

### ドリフト

スタックのテンプレート（期待する状態）と、実際のリソースの設定のずれ。
- コンソールや CLI でリソースを直接変更すると発生する
- ドリフト検出は対応しているリソースタイプだけが対象

### DetectStackDrift

スタックのドリフト検出を始める API。呼ばれたときだけ動く。
- 結果は DescribeStackDriftDetectionStatus と DescribeStackResourceDrifts で確認する
- 定期的に検知したいなら、Config ルールや EventBridge スケジュール＋Lambda で呼ぶ

### cloudformation-stack-drift-detection-check

Config が CloudFormation スタックのドリフト検出を定期実行し、ドリフトがあれば NON_COMPLIANT にするマネージドルール。
- 通知は Config にないので、EventBridge で拾って SNS へ送る
- 組織全体なら、Config の組織ルールや組織コンフォーマンスパックで配る

### NON_COMPLIANT

Config ルールの評価で、リソースがルールに違反している状態。
- 準拠は COMPLIANT、評価対象外は NOT_APPLICABLE
- 変化は EventBridge の「Config Rules Compliance Change」で拾える

### Config → EventBridge → SNS

評価・検知・通知の分担。Config 自体には通知機能がない。
- Config＝準拠 / 非準拠の判定、EventBridge＝コンプライアンス変化の検知と振り分け、SNS＝メールなどで通知

## Configルール（よく出る）

### Configアグリゲーター（組織横断で結果を集約）

複数アカウント・複数リージョンの Config の結果を1か所に集める。
- Organizations 連携なら組織内の全アカウントを対象にできる（委任管理者からも可）
- Security Hub も検出結果を集約できるが、Config のリソース設定履歴までは見ない

### approved-amis-by-id / approved-amis-by-tag（承認済みAMI）

承認済み AMI の ID リスト（またはタグ）にない AMI から起動した EC2 を非準拠にする Config マネージドルール。
- 組織コンフォーマンスパックで全アカウントに配れる
- 自動修復で AWS-StopEC2Instance を実行して止める構成が定番

### encrypted-volumes（EBS暗号化）

アタッチされている EBS ボリュームが暗号化されているかを検査する Config マネージドルール。
- 特定の KMS キー ID を指定して、そのキーでの暗号化だけを準拠にできる
- アカウント単位で EBS の既定暗号化を有効にすると、新しいボリュームは自動で暗号化される

### ec2-imdsv2-check（IMDSv2必須）

EC2 が IMDSv2 を必須にしているか（HttpTokens が required）を検査する Config マネージドルール。
- IMDSv2 はセッショントークンが必要なので、SSRF で認証情報が盗まれにくい
- 起動テンプレートで HttpTokens: required を既定にする

### restricted-ssh（SSHの全開放禁止）

セキュリティグループが SSH（22番）を 0.0.0.0/0 に開いていないかを検査する Config マネージドルール。
- 見つけたら自動修復や EventBridge → Lambda で RevokeSecurityGroupIngress を呼ぶ
- restricted-common-ports は 3389 などほかのポートも検査する

### alb-waf-enabled（ALBにWAF）

ALB に WAF（WAF Classic または WAF）のウェブ ACL が関連付いているかを検査する Config マネージドルール。
- パラメータ wafWebAclIds で、関連付けるべきウェブ ACL を指定できる
- 組織で WAF を強制したいなら Firewall Manager の WAF ポリシーもある

### s3-bucket-logging-enabled（S3アクセスログ）

S3 バケットでサーバーアクセスログが有効かを検査する Config マネージドルール。
- 出力先バケットを指定して、決まった場所に集めているかも確認できる
- 出力先のバケットポリシーで、logging.s3.amazonaws.com からの書き込みを許可しておく

### 組織コンフォーマンスパック（メンバーが消せない）

管理アカウントか Config の委任管理者から、組織の全アカウントにまとめて配る Config ルールのセット。
- メンバーアカウントからは削除や変更ができない
- Organizations との信頼されたアクセスと、各アカウントで Config が有効なことが前提

### 委任管理者（管理アカウント以外から組織展開）

管理アカウント以外のメンバーアカウントに、特定サービスの組織管理を任せる仕組み。
- 管理アカウントを日常作業に使わず、セキュリティ用アカウントなどから組織ルールや組織コンフォーマンスパックを展開できる
- RegisterDelegatedAdministrator（Organizations）で登録する

## 設定・シークレット

### AppConfig（設定・機能フラグを段階デプロイ）

アプリの設定や機能フラグを環境ごとに管理し、段階的に配る Systems Manager の機能。
- JSON スキーマや Lambda のバリデーターで、誤った設定を配る前に止められる
- デプロイ戦略で、何%ずつ・何分かけて配るかを決める

### SSMマネージドノードの前提（SSMエージェント＋IAMロール＋エンドポイント）

SSM のマネージドノードになるには、SSM Agent、権限（AmazonSSMManagedInstanceCore など）、SSM への通信経路の3つが要る。
- 閉じた VPC なら、ssm、ssmmessages、ec2messages の VPC エンドポイントを作る
- インスタンスプロファイルがない EC2 は DHMC でもマネージドノードにできる

### 交代ユーザー戦略 / AWSPREVIOUS

Secrets Manager がユーザーを2つ使い、使っていない側のパスワードだけを変えるローテーション。
- 古いパスワードを持つ接続は、AWSPREVIOUS 側のユーザーのままで切れない
- 単一ユーザー戦略は、古い接続が切れることがある

## Inspector（脆弱性スキャン）

### 拡張スキャン（Enhanced scanning）

Amazon Inspector による ECR のスキャン。OS パッケージと言語パッケージの脆弱性を検出する。
- 頻度はプッシュ時か継続、対象はリポジトリフィルターで決める
- 結果は ECR、Inspector、Security Hub で見られる。基本スキャンは OS パッケージだけで、プッシュ時のみ

### プッシュ時スキャン / 継続スキャン

ECR のスキャンの頻度。プッシュ時スキャンは push のときだけ、継続スキャンは新しい CVE が出るたびに再スキャンする。
- 継続スキャンでも、ECR の再スキャン期間を過ぎたイメージは再スキャンされない

### リポジトリフィルター（スキャンフィルター）

リポジトリ名のワイルドカードで、スキャン頻度（プッシュ時 / 継続）をリポジトリごとに変える設定。
- PutRegistryScanningConfiguration（ECR 側）で設定する
- フィルターに合わないリポジトリは既定の頻度になる

### ECR再スキャン期間

継続スキャンで、push からどのくらいの期間イメージを再スキャンし続けるかの設定。
- 長くすると古いイメージも CVE の更新を拾えるが、コストは増える

### 委任管理者＋自動有効化

Inspector の委任管理者は、組織全体の Inspector を管理するメンバーアカウント。
- 自動有効化を設定すると、新しく組織に入ったアカウントでも Inspector が自動で有効になる
- EC2、ECR、Lambda などのスキャン対象ごとに有効化できる

### EC2スキャンモード（エージェントベース / ハイブリッド）

Inspector の EC2 スキャンのやり方。
- エージェントベース＝SSM Agent が入っている EC2 をスキャンする
- ハイブリッド＝SSM Agent がない台は EBS スナップショットでエージェントレスにスキャンする。漏れなく検査したいならこちら

### InspectorEc2Exclusion タグ

EC2 に付けると、Inspector の EC2 スキャンから除外されるタグ。
- スキャン対象を減らしてコストを抑えたいときに使う
- Lambda の除外は InspectorExclusion タグ

### ディープインスペクション

Linux EC2 のアプリの言語パッケージ（Python、Java など）の脆弱性も検出する Inspector の機能。
- カスタムパスで、既定以外の場所にあるパッケージも見られる
- Windows は対象外

### Lambda標準スキャン / Lambdaコードスキャン

標準スキャンは関数の依存パッケージ、コードスキャンは関数のコード自体（インジェクション、機密情報の埋め込みなど）を見る。
- コードスキャンは標準スキャンと一緒に有効にする

### InspectorExclusion タグ

Lambda 関数に付けると、Inspector のスキャンから除外されるタグ。
- 値で LambdaStandardScanning / LambdaCodeScanning を指定し、どちらから外すかを選ぶ
- EC2 の除外は InspectorEc2Exclusion タグ

### 抑制ルール

条件に合う Inspector の検出結果を非表示にするルール。スキャンの範囲は変えない。
- 対応済み・許容済みの脆弱性を一覧から隠したいときに使う

## CloudWatchエージェント設定

### append_dimensions（全体／メトリクスごと）

CloudWatch エージェントで、メトリクスにディメンションを追加する設定。
- 全体の append_dimensions は ImageId / InstanceId / InstanceType / AutoScalingGroupName の4つだけ
- メトリクスごとなら自由なキーを付けられる。disk は VolumeId（drop_device=false のとき）

### aggregation_dimensions

指定したディメンションの組み合わせで集計したメトリクスも送る設定。
- 例：[["AutoScalingGroupName"]] で ASG 単位の平均などが見られる

### drop_original_metrics

aggregation_dimensions と一緒に使い、集計前の元のメトリクスを送らない設定。
- カスタムメトリクスの数を減らし、CloudWatch の料金を抑えられる

### omit_hostname

CloudWatch エージェントのメトリクスから、ディメンションの host を外す設定。
- append_dimensions で InstanceId を付けると、host は消える
- ホスト名が変わるたびに別のメトリクスになるのを避けたいときに使う

### CloudWatchAgentServerPolicy

CloudWatch エージェントがメトリクスやログを送るための AWS マネージドポリシー。
- EC2 のインスタンスロールや、オンプレ用の IAM ユーザーに付ける
- Parameter Store から設定を読むなら、AmazonSSMManagedInstanceCore なども必要

### エージェント設定をParameter Storeに置く（ユーザーデータから適用）

CloudWatch エージェントの設定を Parameter Store に1か所置き、ユーザーデータで取得して適用する。
- ユーザーデータは、パラメータを取得して amazon-cloudwatch-agent-ctl で適用するだけにする
- ASG で増えた台も同じ設定を取りに行け、設定変更はパラメータを直すだけで済む

### StatsD（エージェントがUDP 8125で受信し、CWAgentへ出す）

アプリは署名なしの UDP で、同じ EC2 上の CloudWatch エージェント（既定ポート 8125）へ StatsD 形式で送る。
- エージェントが署名付き HTTPS の PutMetricData に変換し、名前空間 CWAgent へ出す
- CloudWatch の API は署名付き HTTPS しか受けないので、UDP を直接は送れない

## CodeDeploy フック

### ApplicationStop は前回成功したリビジョンのスクリプトが動く

ApplicationStop では、新しく配るリビジョンではなく、前回成功したリビジョンの appspec のスクリプトが動く。
- 初回のデプロイでは実行されない
- 停止処理を変えたら、2回デプロイして初めて新しい停止スクリプトが使われる

### ECS/Lambda のフックはスクリプトではなく Lambda 関数を挟む（Lambda: BeforeAllowTraffic/AfterAllowTraffic、ECS: BeforeInstall/AfterInstall/AfterAllowTestTraffic/BeforeAllowTraffic/AfterAllowTraffic）

ECS / Lambda のフックはスクリプトではなく Lambda 関数。
- Lambda は BeforeAllowTraffic / AfterAllowTraffic、ECS は BeforeInstall / AfterInstall / AfterAllowTestTraffic / BeforeAllowTraffic / AfterAllowTraffic
- フックの Lambda は PutLifecycleEventHookExecutionStatus で成否を CodeDeploy に返す

### ログ: スクリプトの出力は deployment-root/<デプロイグループID>/<デプロイID>/logs/scripts.log、エージェント自体の動作は /var/log/aws/codedeploy-agent/codedeploy-agent.log

CodeDeploy のログの置き場所。
- scripts.log＝/opt/codedeploy-agent/deployment-root/<デプロイグループID>/<デプロイID>/logs/scripts.log。フックのスクリプトの出力を全部残す
- codedeploy-agent.log＝/var/log/aws/codedeploy-agent/。エージェント自体の動作
- コンソールの「イベントの表示」はスクリプト出力の末尾（約2,048文字）だけ

## CloudFormation の CodeDeploy blue/green

### AWS::CodeDeployBlueGreen（Transform）

CloudFormation で管理している ECS を CodeDeploy の blue/green にするとき、テンプレート先頭の Transform に書く宣言。
- Hooks セクションに AWS::CodeDeploy::BlueGreen を書く
- スタック更新の中で CodeDeploy に切り替えさせるので、ドリフトが起きにくい

### AWS::CodeDeploy::BlueGreen（Hooks）

Hooks セクションに書く、ECS の blue/green デプロイの詳細。Transform の AWS::CodeDeployBlueGreen とセットで使う。
- TrafficRoutingConfig（AllAtOnce / TimeBasedCanary / TimeBasedLinear）、ターゲットグループ、リスナー、置き換え用のタスクセットなどを指定する

### TrafficRoutingConfig の Linear

TimeBasedLinear は、一定間隔で同じ割合ずつトラフィックを新環境へ移す設定。
- LinearPercentage（1回に移す割合）と LinearInterval（次へ進むまでの分数）で決める
- TimeBasedCanary は CanaryPercentage だけ先に移し、CanaryInterval のあと残りを移す

## ECS デプロイと監視

### デプロイコントローラー（ECS＝ローリング / CODE_DEPLOY＝blue/green）

ECS サービスの入れ替え方式。ECS（既定）＝ローリング更新、CODE_DEPLOY＝CodeDeploy の blue/green、EXTERNAL＝外部の仕組み。
- サービスの作成後にコントローラーは変えられないので、作り直しになる

### デプロイサーキットブレーカー

ECS のローリング更新中にタスクの起動失敗を数え、デプロイを失敗にする機能。
- rollback を true にすると、直前の正常なデプロイ（COMPLETED）へ自動で戻す
- CodeDeploy の blue/green では、デプロイグループの自動ロールバックを使う

### デプロイアラーム

ECS サービスの alarmConfiguration。指定した CloudWatch アラームが ALARM になるとデプロイを失敗にする。
- サーキットブレーカーの rollback が有効なら、自動ロールバックされる
- エラー率やレイテンシーなど、タスクの起動失敗以外の異常でも止められる

## Kinesis Data Firehose

### Firehoseのデータ変換（S3に書く前にLambdaで加工。必須ではない）

Firehose の Lambda によるデータ変換は任意。S3 に書く前にレコードを加工したいときだけ付ける。
- 加工が要らなければ Firehose から直接 S3 へ書けばよい
- VPC フローログや Network Firewall のフローログの送信先は S3、CloudWatch Logs、Firehose の3つ

### 動的パーティショニング

Firehose で、レコードの中の値（JQ のインライン解析や Lambda）によって S3 のプレフィックスを分けて書き出す機能。
- インライン解析はパーティションキーを取り出すだけで、レコード本体は書き換えられない
- レコードを加工したいなら Lambda のデータ変換を使う

## CloudFormation

### CreationPolicy（ResourceSignal / cfn-signal）

リソースの作成完了を、cfn-signal の成功の合図が届くまで待たせる設定。
- ResourceSignal の Count（必要な合図の数）と Timeout（ISO 8601 形式）
- 失敗の合図やタイムアウトで CREATE_FAILED になる。更新時の合図待ちは UpdatePolicy

### 変更セット（CreateChangeSet / ExecuteChangeSet）

スタックを更新する前に、どのリソースが追加・変更・削除・置換されるかを確認する仕組み。
- CreateChangeSet で作り、ExecuteChangeSet で実行する
- CodePipeline では CHANGE_SET_REPLACE → 手動承認 → CHANGE_SET_EXECUTE

### IaCジェネレーター（既存リソース→テンプレート / CDK）

CloudFormation で管理していない既存リソースを、読み取りのみでスキャンして、テンプレートや CDK アプリを作る機能。
- 生成したテンプレートからスタックを作り、リソースをインポートして管理下に入れる
- cdk migrate --from-scan は、このスキャン結果から CDK アプリを作る
- cdk import は既存リソースを CDK のスタックに結び付けるだけで、コードは生成しない

### cdk import / cdk synth

cdk import は既存リソースを CDK のスタックの管理下に入れる（コードは自分で書く）。cdk synth はコードからテンプレートを生成する。
- 既存リソースからコードを作るのは cdk migrate

### CloudFormation Git sync（Git同期）

Git リポジトリのテンプレートを、スタックに自動で反映する CloudFormation の機能。
- CodeConnections の接続、リポジトリリンク、デプロイファイル（stack-name や parameters など）を設定する
- 同期するブランチにマージすると自動で反映され、CodePipeline は不要。戻すなら Git で revert

### CloudFormation Hooks（プロアクティブ・FailureMode FAIL）

リソースの作成・更新・削除の前に検査を実行する仕組み。
- FailureMode が FAIL なら、検査に失敗した操作を止める。WARN なら警告だけ
- CloudFormation 経由の操作が対象で、コンソールで直接作ったリソースは止められない

### CloudFormationモジュール（レジストリ）

レジストリに登録するリソース定義の部品。タイプ名（例 MyOrg::S3::Bucket::MODULE）で呼ぶと、自分のスタックの中に展開される。
- ネストスタック＝別のスタックを子として作る、Service Catalog 製品＝テンプレートを丸ごと起動する、との違い

### SAM の CodeUri（ローカルパス→sam deploy でS3キーが変わる）

CodeUri にローカルパスを書くと、sam package / sam deploy がコードを S3 に上げて、S3 の場所に書き換える。
- CodeUri に S3 の場所を直接書くこともできる

### CloudFormation Guard

テンプレートがルール（暗号化必須、タグ必須など）に合っているかを検査する、宣言的なポリシー言語とツール。
- cfn-guard validate でテンプレートとルールを照らし合わせる
- CloudFormation Hooks の検査ルールにしたり、CI/CD のデプロイ前検査に使ったりできる

### RetainExceptOnCreate

DeletionPolicy の値の一つ。スタックの作成に失敗したときだけリソースを削除し、それ以外では残す。
- ほかの値は Delete（既定）、Retain、Snapshot
- リソースの中身を空にする動作はどの値にもない。空にするならカスタムリソース

## CloudFormation StackSets

### サービスマネージド / セルフマネージド

StackSets の権限モデル。
- サービスマネージド＝Organizations の信頼されたアクセスで、実行ロールを AWS が用意する。OU やルートの指定、自動デプロイが使える
- セルフマネージド＝管理者と対象アカウントに IAM ロールを手で作り、アカウント ID を並べる
- サービスマネージドは管理アカウントには配られない（個別のスタックで対応）

### 信頼されたアクセス（Organizations）

有効にすると、StackSets が組織内のアカウントにスタックを配るための権限を AWS 側で用意する。
- サービスマネージド権限の前提。Organizations の全機能が有効になっている必要がある

### OU指定・ルート指定

サービスマネージド権限では、StackSets の対象を OU やルートで指定できる。
- 自動デプロイを有効にしていれば、OU に後から追加されたアカウントにも自動で配られる
- セルフマネージド権限ではアカウント ID を並べる

### 自動デプロイ

サービスマネージド権限の StackSet で、対象の OU に新しく入ったアカウントへ自動でスタックインスタンスを作る機能。
- OU から外れたアカウントのスタックを残すかは RetainStacksOnAccountRemoval で決める

### 管理アカウントは対象外（個別スタック）

サービスマネージド権限の StackSets は、管理アカウントにはスタックインスタンスを作らない。
- 管理アカウントにも同じリソースが要るなら、個別のスタックを作る

### 委任管理者

StackSets を、管理アカウント以外のメンバーアカウントから管理できるようにする設定。
- 管理アカウントを日常作業に使わないための設定。サービスマネージド権限で使える

### スタックインスタンス

StackSet が対象アカウント・リージョンに作る、個々のスタックへの参照。
- StackSet のテンプレートやパラメータを更新すると、スタックインスタンスが更新される
- 失敗したスタックインスタンスだけ再試行できる

### AWSCloudFormationStackSetExecutionRole

セルフマネージド権限で、対象アカウントに手で作る実行ロール。
- 管理者アカウントの AWSCloudFormationStackSetAdministrationRole を信頼する
- サービスマネージド権限では、AWS が用意する

## CloudWatchアラーム

### データポイント

CloudWatch メトリクスを期間ごとに集計した1つの値（期間1時間なら1時間平均が1個）。
- 評価期間とアラームにするデータポイント数で「M of N」を決め、一時的なスパイクで鳴らさないようにする

### 評価期間 / アラームにするデータポイント数（M of N）

評価期間（EvaluationPeriods）＝直近何個を見るか、DatapointsToAlarm＝そのうち何個違反でアラームにするか。
- 例：5個中3個で ALARM なら、瞬間的な異常では鳴らない
- 期間（Period）×評価期間が、判定に使う時間の長さ

### 欠損データの扱い（notBreaching / breaching / ignore / missing）

CloudWatch アラームで、データが欠けたときの扱い（TreatMissingData）。
- missing（既定）＝全部欠損なら INSUFFICIENT_DATA。notBreaching＝しきい値内、breaching＝しきい値超過として扱う
- ignore＝欠損を無視して、今のアラーム状態を保つ

## ネットワーク（IPv6）

### ALBのdualstack

ALB が IPv4 と IPv6 の両方でクライアントからの通信を受ける設定。
- 表側（クライアント→ALB）が IPv6 でも、裏側（ALB→ターゲット）は IPv4 のままでよい
- ALB のサブネットに IPv6 CIDR が必要

### AAAAエイリアスレコード

IPv6 アドレス用の AAAA レコードを、ALB や CloudFront などに向ける Route 53 のエイリアスレコード。
- IPv4 の A レコードと両方置くと、dualstack の LB に両方から届く

## セルフサービス配布

### Service Catalog（ポートフォリオ・起動制約・テンプレート制約）

承認済みの CloudFormation テンプレートを製品として登録し、ポートフォリオで利用者に公開するサービス。
- 起動制約＝起動時に使う IAM ロール。利用者自身に権限がなくても起動できる
- テンプレート制約＝利用者が選べるパラメータの値を制限する（インスタンスタイプなど）

### CDKカスタムコンストラクト（CodeArtifactで共有）

複数のリソースと社内標準の設定をまとめた CDK の部品。
- CodeArtifact などの社内パッケージリポジトリで配ると、チーム間で同じ標準部品を使える
- CloudFormation モジュールや Service Catalog と並ぶ「標準化して配る」手段

## Control Tower

### ライフサイクルイベント（CreateManagedAccount / UpdateManagedAccount / UpdateLandingZone）

Control Tower が設定を既定値に書き戻すタイミングで出るイベント。
- CreateManagedAccount＝アカウントの作成・登録、UpdateManagedAccount＝個別の更新・再登録、UpdateLandingZone＝ランディングゾーンの更新
- EventBridge で拾って Lambda で上書きし直すと、カスタム設定を維持できる

### PutConfigurationRecorder（Config設定レコーダー）

Config の設定レコーダー（アカウント×リージョンに1つ）の設定を変える API。
- 記録対象（全リソース、グローバルリソースを含むか）と記録頻度（継続的 / 日次）を指定する
- リソース自体ではなく「録画設定」を変える

### Account Factory

Control Tower でアカウントを作る仕組み（Service Catalog ベース）。作成時に OU や SSO ユーザーなどを指定する。
- 作成時のカスタマイズは AFC（ブループリント）。後から足すカスタマイズは CfCT

### AFC（Account Factoryのカスタマイズ）

ハブアカウントの Service Catalog 製品をブループリントにして、アカウント作成時に選んで適用する。
- Control Tower は AWSControlTowerBlueprintAccess ロールでブループリントを参照する
- 作成後の一括変更は CfCT

### CfCT（Customizations for Control Tower）

Control Tower に後から追加するカスタマイズの仕組み。
- ライフサイクルイベントや、CodeCommit / S3 の変更を合図にパイプラインが動く
- manifest に書いたテンプレートを StackSets で配り、SCP も配れる

### CfCT manifest（deploy_method: stack_set / scp）

manifest.yaml は、何をどの OU・アカウントに当てるかの一覧。1つでテンプレートと SCP を両方管理できる。
- deploy_method: stack_set → テンプレートを StackSets で配る
- deploy_method: scp → SCP を Organizations の API で直接アタッチする

### 検出コントロール（Config）

リソースがルールに合っているかを検出する（止めはしない）コントロール。OU に有効化するだけで、中身は Control Tower が管理する Config ルール。
- コントロールには必須・強く推奨・選択可能があり、選択可能は OU ごとに必要な分だけ有効にする
- 非準拠のイベントを EventBridge で拾い、SNS で自動通知する
- 予防コントロール＝SCP、プロアクティブコントロール＝CloudFormation Hooks

### Security Hubカスタムアクション（手動トリガー）

人がコンソールで検出結果を選んで押したときだけ、EventBridge にイベントを送る機能。
- 自動通知や自動修復には使えない
- 自動で反応したいなら、Security Hub Findings - Imported イベントを EventBridge ルールで拾う

## コスト最適化

### Compute Optimizer

CloudWatch メトリクスを機械学習で分析し、最適なサイズやタイプを具体的に提案する（ライトサイジング）。
- 対象は EC2、ASG、EBS、Lambda、ECS on Fargate など

## Organizations

### ABAC（アクセス制御の属性 / aws:PrincipalTag）

タグなどの属性でアクセスを制御する方式。
- Identity Center で SAML の属性をセッションタグに対応させ、aws:PrincipalTag/team と aws:ResourceTag/team を StringEquals で比べる
- 許可セットは1つで済み、チームが増えても属性値が増えるだけ

### OrganizationAccountAccessRole

組織内で新しく作ったアカウントに自動でできる、管理アカウントを信頼するロール。
- 管理アカウントからスイッチロールできる
- 招待して入れた既存アカウントには作られないので、自分で作って管理アカウントを信頼させる

### CreateAccount（管理アカウントのみ）

Organizations で新しい AWS アカウントを作る API。管理アカウントの認証情報でしか呼べない（委任管理者も不可）。
- IAM ユーザーやロールはアカウントの中に作るもので別物
- 別アカウントから呼ぶなら、管理アカウントのロールに AssumeRole する

### 信頼ポリシー（管理アカウントを信頼するロール）

ロールを引き受けてよい相手（プリンシパル）を書く、ロール側の設定。
- メンバーアカウントのロールの信頼ポリシーに管理アカウントを書けば、管理アカウントからスイッチロールできる
- 招待したアカウントには OrganizationAccountAccessRole がないので、自分で作る

### SCPは管理アカウントに効かない

SCP は管理アカウント（の root にも IAM にも）には効かない。
- Control Tower の予防コントロールも中身は SCP なので、管理アカウントには効かない
- 管理アカウントを日常作業に使わないことが前提

### 同じ階層のSCPはOR、階層間はAND

同じ階層（同じ OU やルート）の複数の SCP は和集合、ルート → OU → アカウントの階層をまたぐと共通部分になる。
- 許可リスト方式にするときは、同じ階層の FullAWSAccess を外さないと制限にならない

### aws:Ec2InstanceSourceVpc / aws:SourceVpc / aws:Ec2InstanceSourcePrivateIPv4 / aws:VpcSourceIp

一時認証情報を発行した EC2 の VPC・IP と、今の呼び出し元の VPC・IP を突き合わせる条件キー。
- aws:Ec2InstanceSourceVpc / aws:Ec2InstanceSourcePrivateIPv4＝発行元、aws:SourceVpc / aws:VpcSourceIp＝今の呼び出し元
- 持ち出された認証情報を拒否できる。外から呼ぶと aws:SourceVpc がないので、条件の書き方に注意

### ec2:RoleDelivery

ロールの認証情報が IMDSv1（1.0）か IMDSv2（2.0）のどちらで取られたかを表す条件キー。
- 認証情報そのものの属性なので、その認証情報で S3 などを呼ぶときにも付き、盗まれた認証情報にも SCP が効く
- ec2:MetadataHttpTokens は起動時のパラメータ用で、後から呼ぶ API には付かない

### lambda:VpcIds（条件キー）

Lambda の作成・設定変更リクエストに VPC 設定があれば、VPC ID が入る条件キー。
- VPC 設定がなければキーがないので、Null=true で判定できる
- 仲間：lambda:SubnetIds、lambda:SecurityGroupIds

### AWS::ControlTower::EnabledControl

Control Tower のコントロールを OU に対して有効にする CloudFormation リソース。
- TargetIdentifier（OU の ARN）と ControlIdentifier（コントロールの ARN）を指定する
- Git で管理し、パイプラインで適用すれば、コントロールの状態をレビューして自動反映できる

### AFT（Account Factory for Terraform）

Terraform でアカウントの作成とアカウント内のカスタマイズを行う、Control Tower 向けの仕組み。
- グローバルカスタマイズとアカウント別カスタマイズのパイプラインがある
- SCP を配る仕組みではない（SCP は Organizations、Control Tower のコントロール、CfCT の deploy_method: scp で）

### プロアクティブコントロール（CloudFormation Hooks）

CloudFormation Hooks として動き、スタックの作成・更新前にテンプレートを検査して、非準拠のリソース作成を失敗させる。
- 予防＝SCP（API を拒否）、検出＝Config（作った後に検出）、プロアクティブ＝Hooks（作る前に検査）
- CloudFormation 経由でない操作は止められない

## Systems Manager（パッチ・インベントリ）

### SSM Inventory

マネージドノードのインストール済みアプリ、ネットワーク設定、ファイルなどを定期的に集める機能。
- S3 に同期して Athena で分析したり、Resource Data Sync で集約したりできる
- Config のマネージドルール（ec2-managedinstance-applications-blacklisted など）の入力になる

### ec2-managedinstance-applications-blacklisted

SSM Inventory のアプリ名（完全一致）を見て、禁止ソフトが入っていないかを判定する Config マネージドルール。
- 前提として SSM Inventory を有効にしておく

### 代替パッチソース

パッチベースラインで、Linux のパッチ取得元の yum リポジトリを差し替える設定（Linux のみ）。
- 既定のリポジトリを置き換える。ベンダーと社内のリポジトリを両方入れることもできる

### BaselineOverride

AWS-RunPatchBaseline のパラメータ。関連付けを変えずに、その実行だけ別のパッチベースラインを使える。
- S3 に置いた JSON ファイルでベースラインを指定する

### ハイブリッドアクティベーション

オンプレのサーバーや他クラウドの VM を、SSM のマネージドノードとして登録する仕組み。
- アクティベーションコードと ID を作り、SSM Agent に渡して登録する
- 登録されたノードは mi- で始まる ID になる

## CloudFormation（設定の反映）

### cfn-init / cfn-hup

cfn-init はメタデータの AWS::CloudFormation::Init の設定を適用する。cfn-hup は常駐してメタデータの変更を見張り、cfn-init を再実行する。
- スタック更新で設定を変えたとき、インスタンスを作り直さずに反映できる

### AWS::CloudFormation::Init

EC2 などのメタデータに書く設定のセクション。適用するのは cfn-init（ユーザーデータから呼ぶ）。
- configsets で順番を決め、packages、users、files、commands、services などを書ける

## Aurora グローバルデータベース

### rds.global_db_rpo

Aurora Global Database の RPO の上限を秒で指定するクラスターパラメータ。
- すべてのセカンダリの複製ラグがこの値を超えたときだけ、プライマリのコミットが止まる
- ラグの小さいセカンダリが1つでもあれば、書き込みは続く

## ECR

### AMI起動許可（Launch Permission：アカウントID／組織ARN／OU ARN）

AMI の実体を所有アカウントに置いたまま、起動してよいアカウントを許可する共有。ModifyImageAttribute で設定する。
- 対象はアカウント ID、組織 ARN、OU ARN（OU に後から入ったアカウントも自動で対象）。RAM では AMI は共有できない
- 暗号化 AMI は CMK のキーポリシーでも共有先を許可する（aws/ebs は共有できない）
- 別リージョンで使いたいなら CopyImage

## EC2

### EBS-backed

停止→起動で別の正常なホストへ移ることがあり、インスタンス ID と EBS のデータは維持される。
- 再起動（reboot）は同じホストのまま。基盤の障害は停止→起動で回復できることがあり、自動なら recover アクション
- instance store-backed は停止できず、停止するとデータが消える

## Kinesis

### BisectBatchOnFunctionError

Lambda のイベントソースマッピング（Kinesis / DynamoDB Streams）で、失敗したバッチを半分に分けて再試行し、原因のレコードを絞り込む。
- 見つけた不正レコードは、失敗時の送信先（SQS / SNS）へ送れる
- SQS のイベントソースでは使えない

## セキュリティ

### GuardDuty Lambda Protection

Lambda 関数の実行時のネットワーク通信（不審な通信、暗号資産マイニングなど）を監視する。VPC の外の関数も対象。
- Inspector はコードや依存パッケージの脆弱性を調べるもので、実行時の挙動は見ない

### Macie カスタムデータ識別子

一般的な個人情報の型にない独自の形式（製品 ID、社員番号など）を、正規表現とキーワードで定義して検出する設定。
- 無視する語や、キーワードとの最大一致距離も指定できる

## S3

### S3バケットキー（SSE-KMSのKMS呼び出し削減）

SSE-KMS で、バケット単位のデータキーを S3 側で一定時間使い回す仕組み。暗号化の強さは変わらない。
- KMS へのリクエストが最大99%減り、コストとスロットリングを抑えられる
- CloudTrail の KMS イベントは、バケット ARN 単位で記録される

## KMS

### kms:ViaService（指定サービス経由だけキー使用を許可）

KMS へのリクエストを「どの AWS サービスが代わりに送ったか」で絞る条件キー。値は AWS が付けるので偽れない。
- 例：s3.ap-northeast-1.amazonaws.com、EBS は ec2.region.amazonaws.com
- 指定サービス経由だけ許可すれば、CLI で KMS を直接呼んで復号することを止められる
- kms:CallerAccount（呼び出し元アカウント）や aws:CalledVia（連鎖呼び出し）と区別

## ACM

### ACM の EventBridge イベント（期限接近）

ACM は証明書の状態を EventBridge に出す（source: aws.acm）。期限接近は、インポートした証明書でも毎日出る。
- ACM Certificate Approaching Expiration は既定45日前から。日数は PutAccountConfiguration の DaysBeforeExpiry（アカウント単位）で変える
- ルール1本 → SNS で、あとから増えた証明書も対象になる。ほかに Expired、Available がある
- DaysToExpiry メトリクスのアラームは証明書ごとに要る。Health の AWS_ACM_RENEWAL_STATE_CHANGE はマネージド更新だけ

## Systems Manager

### {{ssm-secure:名前}}

SSM ドキュメントで、Parameter Store の SecureString を実行時だけ復号して参照する書き方。平文に残さない。
- 通常の {{ssm:パラメータ名}} は String 型のパラメータ用

### MaxConcurrency / MaxErrors

Run Command や State Manager の実行制御。
- MaxConcurrency＝同時に実行する台数（数か%）
- MaxErrors＝この数を超えて失敗したら、残りへの実行を止める（3なら4台目の失敗で停止）

### OpsCenter / OpsItem

OpsCenter＝運用上の問題を集めて管理する場所。OpsItem＝1件の問題（重要度、ステータス、関連リソース、関連ランブック）。
- CloudWatch アラームのアクション、EventBridge、Security Hub から自動で作れる
- OpsItem の画面から Automation ランブックを実行して対応できる。Explorer は集計ダッシュボード

### Bool / BoolIfExists（キーがないときの扱いの違い、MFA強制）

Bool はキーがないと一致しない（Deny 文なら素通り）。BoolIfExists はキーがなければ「一致した」扱い（Deny 文なら止まる）。
- MFA 強制：長期アクセスキーの CLI には aws:MultiFactorAuthPresent が付かない → BoolIfExists で止める
- Null はキーがあるかだけを見る

### NotAction（書いたアクション以外の全部が対象、Denyと組み合わせる、MFA強制）

書いたアクション以外のすべてが対象になる要素。
- Deny と組み合わせると「これ以外は拒否」になる
- Allow と組み合わせると、書いていないアクションをすべて許可してしまうので注意

### GuardDuty Malware Protection for S3 保護プラン（バケット単位、サービスロール、結果タグGuardDutyMalwareScanStatus）

スキャンするバケット（プレフィックス）、サービスロール、タグ付けのオン / オフを指定する設定。
- 新しくアップロードされたオブジェクトをスキャンし、結果を GuardDutyMalwareScanStatus タグで付ける
- StringNotEquals で NO_THREATS_FOUND 以外を Deny すると、安全なものだけ読ませられる

### CloudTrail イベントセレクター／高度なイベントセレクター（eventCategory・resources.type・resources.ARN StartsWith・readOnlyで記録対象を絞る）

CloudTrail の証跡が何を記録するかを決めるフィルター。1つの証跡ではどちらか片方だけ。
- 高度なイベントセレクターは eventCategory、resources.type、resources.ARN（StartsWith など）、readOnly、eventName を組み合わせて細かく絞れる
- S3 の特定プレフィックスの読み取りだけを記録してコストを抑えるのに使う

## CloudWatch SLO

### CloudWatch Application Signals

アプリのリクエスト数・可用性・レイテンシーを自動で集めて SLI にし、SLO を作れる CloudWatch の機能。
- ADOT などでコードを変えずに計装できる（ECS、EKS、EC2、Lambda）
- Synthetics のカナリア（合成リクエスト）や X-Ray（個別のトレース）とは目的が違う

### SLO / エラーバジェット / バーンレート

SLO＝目標（例：カレンダー月でリクエストの99.9%が成功）。エラーバジェット＝許される失敗の量。バーンレート＝それを使う速さ。
- バーンレートにアラームを付けると、SLO 違反になる前に通知できる

## 最近追加

### Image Builder パイプラインの実行方法（スケジュール / 依存関係の更新）

パイプラインの起動は、手動・スケジュール・依存関係の更新の3通り。毎週パッチ済みの AMI を作るなら、cron 式のスケジュール。
- EXPRESSION_MATCH_ONLY は cron に合えば必ず実行、EXPRESSION_MATCH_AND_DEPENDENCY_UPDATES_AVAILABLE は新しい版があるときだけ実行する（無駄なビルドが減る）
- 外から起動したいときは、EventBridge や CodePipeline から StartImagePipelineExecution を呼ぶ
- レシピ・コンポーネント・イメージは RAM で共有できるが、できあがった AMI の共有は起動許可

### ECS on Fargate と EC2＋AMI の使い分け（実行環境の差の吸収 / サーバー保守の排除）

アプリごとに実行環境が違い、サーバー保守もなくしたいなら、コンテナにして Fargate で動かす。
- ライブラリや OS の差は、Dockerfile でイメージに閉じ込めて吸収する（ビルドは CodeBuild、置き場は ECR）
- Fargate はサーバーを持たないので、ホストのパッチ適用や容量の管理が要らない
- Image Builder で AMI を作って Auto Scaling グループで動かす方法は、EC2 の保守が残り、AMI もアプリの数だけ増える

### Macie の組織展開（委任管理者 / 自動有効化 / Security Hub への集約）

複数アカウント・複数リージョンの S3 の機密データを、手間をかけずに見張る方法。管理アカウントが委任管理者を指定し、委任管理者から組織全体を有効化する。
- Macie はリージョン単位のサービスなので、委任管理者の指定は使うリージョンごとに行う
- 委任管理者の側で組織のアカウントを自動で有効にすると、あとから増えたアカウントも自動で対象になる
- 検出結果は Security Hub へ送り、クロスリージョン集約で1か所にまとめて見る

### EKS から EFS を使う（マウントターゲット・SG・IRSA）

Pod から EFS を使うには、通り道・通信の許可・API の権限の3つが要る。
- ノードのある各サブネットにマウントターゲットを作る
- マウントターゲットの SG で、ノードの SG から NFS（TCP 2049）を許可する
- EFS CSI ドライバーのサービスアカウントに、EFS の API を呼べるロールを IRSA で付ける

### FSx for NetApp ONTAP（SMB と NFS の両方）

1つのボリュームを SMB と NFS の両方で共有できる。マルチ AZ 配置なら、AZ の障害にも耐える。
- FSx for Windows File Server は SMB だけなので、Linux から NFS ではマウントできない
- マウント処理は起動テンプレートのユーザーデータに書き、インスタンスリフレッシュで今ある台を入れ替える

### カーネルパラメータを変えるなら EC2

App Runner・Fargate・Lambda は、サーバーのカーネルを AWS が管理していて、利用者は変えられない。
- EC2 Auto Scaling ＋ CodeDeploy なら、BeforeInstall フックでミドルウェアの導入とカーネルの設定ができる
- Fargate はタスク定義の systemControls で、一部のパラメータだけ変えられる

### S3 のオブジェクト所有者「バケット所有者強制」

ACL を無効にして、全オブジェクトをバケット所有者のものにする設定。誰が読めるかはバケットポリシーだけで決まる。
- authenticated-read は、AWS アカウントを持つ人なら誰でも読める ACL
- 特定のアカウントだけに読ませるなら、バケットポリシーの Principal に相手のロールの ARN を書く

### AWSSupport-TroubleshootEKSWorkerNode（ノードがクラスターに参加しない）

ワーカーノードが EKS クラスターに参加しないとき、よくある原因をまとめて調べる SSM Automation のランブック。クラスター名とインスタンス ID を渡して動かす。
- IAM ロール、サブネットのタグ、セキュリティグループ、クラスターエンドポイントへの DNS 解決と到達性を一度に確かめ、レポートを出す
- Reachability Analyzer はネットワークの経路しか見ない。IAM やタグの不備は分からない

### healthCheckGracePeriodSeconds（起動が遅くてタスクが起動・停止を繰り返す）

ECS サービスの設定。タスクが起動してから決めた時間のあいだ、ALB のヘルスチェックに落ちても無視する。アプリの起動が遅くなったら、この値を起動にかかる時間より長くする。
- 猶予の時間が過ぎたら、ふつうに判定する
- コンテナ定義の healthCheck と startPeriod は、コンテナの中で動くチェック用で、ALB の判定には効かない
- ターゲットグループのしきい値や間隔を延ばすと、全部のタスクで本当の異常に気づくのが遅れる

### CodeDeploy エージェントの通り道と権限（BeforeInstall 以降がスキップされる）

エージェントは、自分から CodeDeploy のエンドポイントに指示を取りに行き、リビジョンを S3 から取ってくる。**通り道と権限の2つとも**そろわないと、ライフサイクルイベントが進まずスキップになる。
- 通り道：プライベートサブネットなら、NAT ゲートウェイか、codedeploy-commands-secure などのインターフェイスエンドポイントと、S3 のゲートウェイエンドポイントを用意する
- 権限：インスタンスプロファイルに、リビジョンのバケットへの s3:Get* と s3:List* を付ける
- サービスロール（AWSCodeDeployRole）は CodeDeploy 側が使う権限で、エージェントの取得とは関係ない

### エージェント専用のフック（DownloadBundle・Install・BlockTraffic・AllowTraffic）

EC2 とオンプレのフックのうち、DownloadBundle と Install は CodeDeploy 自身が動かすので、スクリプトを書けない。ロードバランサーがあるときは BlockTraffic と AllowTraffic も同じ。
- AllowTraffic は、インスタンスをターゲットグループに登録して、ヘルスチェックを通るのを待つだけ。スクリプトがないのでログは出ない。ここで止まってタイムアウトしたら、ヘルスチェックのパス・ポート・正常のしきい値と、セキュリティグループを確かめる
- スクリプトを書けるのは ApplicationStop、BeforeInstall、AfterInstall、ApplicationStart、ValidateService など
- 前提ソフトの導入は BeforeInstall に書く（ファイルが置かれる前に動く）

### API Gateway のカナリアリリース（本番ステージ・ステージ変数）

本番のステージの中で有効にする。URL は変わらず、一部のリクエストだけが新しいデプロイへ行く。
- カナリアへ流す割合を少しずつ上げる。カナリア用のステージ変数で新しい Lambda エイリアスを指し、統合の URI では ${stageVariables.変数名} として使う
- 異常があればカナリアを消すと、全部が元のデプロイに戻る。問題がなければ昇格（promote）して本番にする
- 別のステージを作って Route 53 で分けると URL が変わる。CodeDeploy で Lambda を段階的に切り替えるときは、$LATEST ではなくエイリアスを使う

### Elastic Beanstalk の Immutable デプロイ（一時的な ASG で試す）

今動いている台は書き換えず、一時的な ASG に新しい台を立ててヘルスチェックする。通れば本番に入れ、失敗すれば一時的な ASG を捨てるだけで、今の台は無傷のまま。
- Rolling with additional batch は追加の台を使うが、今動いている台も順に置き換えていく
- 環境を作り直しても DB を残すなら、RDS は環境の外に作り、接続先は環境プロパティで渡す
- デプロイ結果やヘルスの変化は、環境の通知メール設定（SNS 経由）で届く

### CodePipeline のクロスアカウントデプロイ（AssumeRole・KMS キー）

ツール用アカウント A のパイプラインから、本番アカウント B にデプロイする構成。長期のアクセスキーは使わず、B のロールを引き受ける。
- B にロールを作り、信頼ポリシーで A を許可する。A のパイプラインのサービスロールには、そのロールへの sts:AssumeRole を付ける
- アーティファクトはカスタマー管理の KMS キーで暗号化し、バケットポリシーとキーポリシーで B のロールに読み取りと復号を許可する
- aws/s3 のマネージドキーはキーポリシーを変えられないので、別アカウントに復号させられない

### CodePipeline のファイルパスフィルター（同じリポジトリで別々にリリース）

同じリポジトリの中身を別々にリリースするなら、パイプラインを分けて、それぞれのトリガーにファイルパスのフィルターを付ける。自分のディレクトリが変わったときだけ動く。
- フィルターはパイプラインを起動するかを決めるだけで、ステージは選べない
- ブランチフィルターは、同じブランチなら両方が起動する
- CodeBuild で変更を判定してビルドを省いても、後ろのデプロイアクションは動く

### CodeBuild の成果物をカスタマー管理キーで暗号化

「企業が管理する鍵」で暗号化するなら、KMS のカスタマー管理キーを CodeBuild プロジェクトの暗号化キーに指定する。サービスロールにはそのキーの使用権限を付ける。
- 指定しないと、AWS マネージドキー（aws/s3）が使われる。SSE-S3 も aws/s3 も AWS 側の管理
- Jenkins の OS パッチやアップグレードをなくすなら、CodeBuild のマネージドイメージを使う

### /aws/reference/secretsmanager/

Parameter Store の参照の形のまま、Secrets Manager の値を読める予約パス。
- タスク定義や buildspec のパラメータ参照に、そのまま書ける
- 自動ローテーションは Secrets Manager の機能（Parameter Store にはない）
- ECS は起動時に読むので、反映にはタスクの入れ替えが必要

### Canary / Linear / AllAtOnce（段階的な切り替え）

新しい版へのトラフィックの移し方。「段階的に」は Canary と Linear のどちらも当てはまる。
- 「まず10%で様子を見て、残りを全部」＝ Canary（Canary10Percent5Minutes）
- 「10%ずつ、一定の間隔で」＝ Linear（Linear10PercentEvery1Minute）
- 「一度に全部切り替え」＝ AllAtOnce（段階的ではない）

### ValidateService（動作を確かめて自動ロールバック）

appspec の最後のフックで、起動した新しい版にテスト用のリクエストを送って確かめる。
- 失敗したら 0 以外の終了コードで終わる。ログに ERROR と書いても、終了コード 0 なら成功扱い
- デプロイグループで「デプロイが失敗したとき」の自動ロールバックを有効にすると、前の版に戻る
- BeforeInstall は新しい版が置かれる前なので、動作の確認はできない

### CodeDeploy の自動ロールバックのきっかけ

「デプロイ失敗時」と「アラームのしきい値に達したとき」の2つを、別々に有効にできる。
- デプロイ失敗時＝フックのスクリプトが 0 以外で終了した、など
- アラーム＝デプロイグループに関連付けた CloudWatch アラーム（エラー率など）
- ロールバックは、最後に成功したリビジョンを再デプロイする

### MinimumHealthyHosts（FLEET_PERCENT / HOST_COUNT）

デプロイ中に正常なまま残すホストの数。割合（FLEET_PERCENT）か台数（HOST_COUNT）で指定する。
- value は「残す数」で、一度に更新する数ではない
- 40台で30台残すなら、FLEET_PERCENT 75（HOST_COUNT なら 30）。一度に最大10台
- HalfAtATime は半分、OneAtATime は1台ずつ更新する

### BeforeInstall と AfterInstall（キャッシュを消すのはどっち）

BeforeInstall は新しいファイルを置く前、AfterInstall は置いた後に動く。
- 配置の前にやる片付け（キャッシュの消去など）は BeforeInstall
- 置いた後の設定（権限の変更など）は AfterInstall
- 各段階の進み具合をまとめて追うなら、CodePipeline でソース → ビルド → デプロイと並べる

### artifacts / reports

artifacts はファイルを S3 に保存するだけ、reports は中身を読んでコンソールに表示する。
- テストの合否は JUNITXML、カバレッジは COBERTURAXML などで、レポートを分けて定義する
- reports ならカバレッジ（行・ブランチ・ファイルの行ごと）とビルドをまたいだ推移が見られる
- 表示の仕組みを自分で作らなくてよい

```yaml
reports:
  test-results:            # テストの合否
    files:
      - results.xml
    file-format: JUNITXML
  coverage:                # カバレッジ
    files:
      - coverage.xml
    file-format: COBERTURAXML
```

### パイプラインで負荷テスト（CodeBuild）

ステージングへのデプロイの後に CodeBuild のステージを置き、buildspec で負荷テストツールを実行する。
- 応答時間が基準値を超えたら 0 以外の終了コードで終わると、本番デプロイに進まない
- 応答時間は CloudWatch のカスタムメトリクスに送れる
- Lambda は最長15分まで。EC2 や ECS（EC2 起動タイプ）はサーバーの世話が要る

### CloudFormation で最新の AMI を参照（SSM パラメータ型）

テンプレートのパラメータの型を AWS::SSM::Parameter::Value<AWS::EC2::Image::Id> にして、既定値に Parameter Store の名前を書く。
- Image Builder の配信設定で、新しい AMI ID を同じパラメータに書き込む
- テンプレートを直さず、スタックを更新するたびに最新の AMI が使われる
- AMI ID をマッピングに直接書くと、AMI が変わるたびに書き換えが要る

### Image Builder / Parameter Store

AMI を作る工場。パッチ適用・テスト・配布までを自動化する。
- レシピ（ベース AMI＋コンポーネント）にパッチやエージェントを入れ、テストコンポーネントで確かめる
- パイプラインは cron で月次などに実行する
- ディストリビューション設定で、他アカウントへの共有と SSM パラメータへの AMI ID の書き込みができる

### Auto Scaling グループは起動テンプレートを参照する

Auto Scaling グループが参照するのは起動テンプレートだけで、パラメータは直接参照しない。パラメータは起動テンプレートの ImageId から参照する。

```
Auto Scaling グループ → 起動テンプレート → パラメータ
```

### 外部接続 / アップストリーム

CodeArtifact が無いパッケージを公開レジストリから取ってきて、保存しておく仕組み。
- 外部接続＝PyPI や npmjs につなぐ設定。一度取ったパッケージは残るので、公開側の障害や削除に影響されない
- アップストリーム＝別の CodeArtifact リポジトリをつなぐ。外部接続は末端の1か所でよい
- 社内ライブラリは twine で公開するとバージョンで指定できる。pip と twine の接続先は CodeArtifact にする

### CopyPackageVersions（開発用から本番用へ昇格）

テストに合格したパッケージの版を、開発用リポジトリから本番用リポジトリへコピーする API。
- コピーできるのは同じドメインの中だけ
- 開発用を本番用のアップストリームにすると、未テストの版が本番に届くので、つながない
- 公開できる人は、開発用のリポジトリポリシーで開発チームのロールだけにする

### リポジトリ作成テンプレート（ECR）

プルスルーキャッシュなどで ECR が自動で作るリポジトリに、設定を当てるひな形。プレフィックスで対象を決める。
- KMS の暗号化、タグ、ライフサイクル、リポジトリポリシーを指定できる（適用先は PULL_THROUGH_CACHE など）
- 暗号化は作った後に変えられないので、既存のリポジトリは削除して作り直す
- 次に pull したとき、テンプレートの設定で作り直される

### Webhook / フィルターグループ

GitHub への push などで CodeBuild のビルドを起動する仕組み（CodeCommit は EventBridge）。
- フィルターグループで PUSH や PULL_REQUEST_CREATED などのイベントとブランチを絞る。どれか1つのグループに一致すれば起動する
- GitHub のトークンは Secrets Manager に置き、プロジェクトのソース認証に指定する（buildspec に平文で書かない）
- 定期実行で変更を調べる方法は、push がトリガーにならない

### CodeDeploy のタググループ（中は OR、外は AND）

デプロイグループの EC2 タグの指定。同じグループの中のタグは OR（どちらか）、グループ同士は AND（両方）。
- 「Production かつ Web」は、グループを2つに分けて1つずつ書く
- 1つのグループに2つ書くと、Production 全部と Web 全部が対象になる

### ネットに出られない VPC から CodeArtifact を使う

インターネットに出られない VPC からは、通り道と権限の2つが要る。
- 通り道：codeartifact.api と codeartifact.repositories のインターフェイスエンドポイント（プライベート DNS 有効）と、S3 のゲートウェイエンドポイント
- 権限：GetAuthorizationToken、GetRepositoryEndpoint、ReadFromRepository と sts:GetServiceBearerToken
- KMS キーの指定や HTTPS の全開放では、つながらないのは直らない

### エイリアスの加重（Lambda）

エイリアスが新旧2つの発行済みバージョンを指し、90%:10% のように割合で流すこと。
- $LATEST を直接指すと、段階的な切り替えもロールバックも効かない（上げた瞬間に全員が新しいコードになる）
- 流れは API Gateway → エイリアス → 版1 / 版2。エイリアスの加重に $LATEST は指定できない
- CodeDeploy（SAM の DeploymentPreference）で割合を自動で動かし、アラームで自動ロールバックできる

### ALBの加重ターゲットグループ

1つのリスナールールの転送先に複数のターゲットグループを置き、それぞれに重みを付ける。
- 95:5 のように割合で分けられる。重みを変えるとすぐ効き、0 にすれば戻せる
- ドメイン、証明書、ALB はそのまま。パスベースのルールは URL で分けるだけで、割合では分けられない
- Route 53 の加重はレコードが増え、TTL の分だけ反映が遅れる

### ALB のパスベースのルール

URL のパスで行き先を分けるもので、割合では分けられない。

```
/api/*  → 新バージョン     ← そのパスへのアクセスは全部（100%）新しいほうへ
それ以外 → 旧バージョン
```

### Parameter Store の別アカウント共有

アドバンストパラメータは、RAM で別のアカウントに共有できる。
- SecureString はカスタマー管理キーで暗号化し、キーの使用も許可する
- 参照する側にも IAM の権限が要る

### 本番に近いデータで統合テストする（一時 RDS）

本番のスナップショットから一時的な RDS を復元し、テストが終わったら消す。
- 本番の DB には負荷も変更もかからない

### 別の台へ一括で切り替える（新しい ASG＋リスナールール）

新しい ASG とターゲットグループを用意し、ALB のリスナールールの転送先を切り替える。
- 戻すときは、転送先を元のターゲットグループにするだけ

### 負荷テスト中だけ Aurora のレプリカを増やす

buildspec の pre_build でレプリカの最小数を上げ、post_build で元に戻す。
- テストをしない間は、増やした分の料金がかからない

### レイテンシールーティング＋ヘルスチェック

Route 53 が、応答の速いリージョンへ案内する。異常なリージョンは外す。
- DB を両方のリージョンで書くなら、DynamoDB グローバルテーブルなどと組み合わせる

### フェイルオーバールーティング

ふだんはプライマリへ、ヘルスチェックに落ちたらセカンダリへ案内する。
- 加重 100 対 0 を手で切り替える運用を、自動にできる

### EC2 の自動復旧（recover アクション）

StatusCheckFailed_System のアラームに recover を付け、ハードウェア障害から戻す。
- インスタンス ID、プライベート IP、Elastic IP、EBS はそのまま。メモリの中身は消える
- 同じアラームで SNS にも通知できる

### 異常検出アラーム

過去の傾向から「ふつうの幅」を作り、外れたらアラームにする。
- 時間帯で値が大きく変わり、固定のしきい値が決められないときに使う

### DevOps Guru

機械学習で運用の異常を見つけ、原因の候補と対処を示すサービス。
- 対象は CloudFormation のスタックかタグで決め、SNS に通知できる

### GuardDuty（脅威の継続検出）

CloudTrail、VPC フローログ、DNS ログを見て、不審な動きを検出する。
- 自分でログを有効にしなくても使える
- 検出結果は EventBridge から SNS や Lambda へ送る

### Detective（検出結果の調査）

GuardDuty の検出結果などから、何が起きたかを時系列とグラフで追うサービス。
- 検出するのは GuardDuty、影響範囲を調べるのは Detective

### Security Hub の組織展開

委任管理者を決め、全アカウントの検出結果を1か所に集める。
- 新しいアカウントは自動有効化し、複数リージョンはクロスリージョン集約でまとめる

### 侵害が疑われる EC2 を止めずに隔離する

ルールのないセキュリティグループに差し替えて、通信を止める。
- 台は動いたままなので、調査できる
- すでに追跡されている接続は残ることがある

### 漏れたアクセスキーを自動で無効にする

AWS Health の AWS_RISK_CREDENTIALS_EXPOSED を EventBridge で拾う。
- Lambda でキーを Inactive にして通知する

### Config の自動修復

非準拠になったら、SSM Automation のランブックで直す仕組み。
- 修復用のロールと再試行の回数を設定できる
- 例：全開放の SSH を閉じる、公開された S3 をブロックする

### CloudFormation のサービスロールと PassRole

スタックの更新は、CloudFormation に渡したロールの権限で行う。
- 開発者には EC2 や RDS の権限を持たせず、スタックの操作だけにする
- iam:PassRole は iam:PassedToService で CloudFormation に絞る

### API Gateway のリソースポリシー（aws:SourceVpce）

特定の VPC エンドポイントから来た呼び出しだけを通す。
- 条件のキーは aws:SourceVpce

### API Gateway の IAM 認可と組織の条件

PrincipalOrgPaths などの条件を効かせるには、呼び出し元が誰か分かる必要がある。
- メソッドの認可を AWS_IAM にし、呼び出し側は SigV4 で署名する

### API Gateway の AWS サービス統合（S3）

Lambda を挟まず、API Gateway から S3 の PutObject などを直接呼ぶ。
- サーバーも関数も管理しないで、アップロードの API を作れる

### EC2 の ABAC（起動時のタグ）

同じタグを持つ人とリソースだけ操作を許可する。
- 起動するときは aws:RequestTag、操作するときは aws:ResourceTag で絞る
- タグ付けは ec2:CreateAction で起動時だけに限る

### RDS の接続で TLS を強制する

DB のパラメータグループで、暗号化していない接続を断る。
- PostgreSQL と SQL Server は rds.force_ssl=1、MySQL は require_secure_transport

### 取り込み量が増えたロググループを探す（IncomingBytes）

AWS/Logs の IncomingBytes を、ロググループごとに見る。
- SORT などの数式で、多い順に並べられる
- Logs Insights と違い、クエリの料金がかからない

### EKS のコントロールプレーンのログ

API や監査のログは、クラスターの設定で有効にすると CloudWatch Logs に出る。
- 既定では無効
- コンテナのログとメトリクスは、Container Insights などで別に集める

### Amazon Managed Prometheus のアラート通知

ルールグループで条件を決め、Alertmanager の sns_configs で SNS に送る。
- SNS のトピックポリシーで aps.amazonaws.com を許可する

### EKS で kubectl が Unauthorized（aws-auth / アクセスエントリ）

IAM で認証できても、クラスター側の権限に対応付けないと操作できない。
- aws-auth ConfigMap かアクセスエントリで、IAM ロールを Kubernetes の権限に結び付ける

### ECS のマネージド終了保護

キャパシティープロバイダーが、タスクが動いている台をスケールインで消さないようにする。
- マネージドスケーリングと、ASG のスケールイン保護を有効にする

### ローテーション後に ECS へ反映する

タスク定義の secrets は、タスクの起動時にだけ値を読む。
- ローテーション成功のイベントを拾い、forceNewDeployment で入れ替える

### 別アカウントの EFS を Lambda から使う

通り道と権限の両方を用意する。
- VPC ピアリングなどで結び、NFS（2049）を許可する
- ファイルシステムポリシーと、実行ロールの両方で許可する

### SNS → SQS のファンアウト

1つの出来事を、複数の SQS に配って別々に処理する。
- 並列の数や再試行、DLQ を処理ごとに決められる
- SQS にたまるので、処理側が止まっても失われない

### スタックの更新が成功したら Lambda を動かす

CloudFormation Stack Status Change を EventBridge で拾う。
- 条件は UPDATE_COMPLETE

### State Manager でドメイン参加や事前準備を続ける

関連付けをタグで指定すると、あとから増えた台にも自動で実行される。
- AWS-JoinDirectoryServiceDomain でドメインに参加させる
- 大きなコンテナイメージの事前取得にも使える

### SSM の aws:downloadContent

GitHub や S3 からファイルを取ってきて実行する、SSM ドキュメントの部品。
- GitHub のトークンは ssm-secure のパラメータで渡す

### AWS-ApplyChefRecipes

Chef サーバーなしで、cookbook を SSM から適用するドキュメント。
- State Manager と組み合わせて定期的に実行する

### Automation をアラームで止める（AlarmConfiguration）

SSM の Automation や Run Command は、アラームが鳴ったら実行を止められる。
- 例：ディスクの空きが少なくなったら中断する

### Patch Manager の Scan と Install

Scan は不足を調べるだけ、Install はパッチを当てる。
- 承認するパッチはパッチベースラインで決める
- 不足の台は、Config ルールと自動修復で直せる

### AFT の機能フラグ

Account Factory for Terraform は、フラグで初期設定を足せる。
- aft_feature_enterprise_support を true にすると、新しいアカウントに Enterprise Support が付く

### 既存アカウントを Control Tower に登録する

対象のアカウントに AWSControlTowerExecution ロールを用意して登録する。
- プログラムからは、Account Factory の ProvisionProduct を呼ぶ

### CodePipeline の変数の名前空間（前のステージの出力を渡す）

CloudFormation の Outputs を、後ろのアクションへパラメータとして渡す。
- 出す側のアクションに名前空間を付け、受ける側は ParameterOverrides で #{名前空間.出力キー} と書く
- Export / Fn::ImportValue はスタック同士が結び付き、参照中は削除や変更ができなくなる

### ECR への docker push（get-login-password → docker login）

IAM の権限と Docker のログインは別。権限があっても、ログインしないと push は認証エラーになる。
- pre_build で aws ecr get-login-password の出力を docker login --password-stdin に渡す
- build でビルドとタグ付け、post_build で push
- ロールの権限追加、特権モード、イメージの取得用の認証情報（ビルド環境用）では直らない

### appspec の files（source と destination・複数指定・permissions）

リビジョンの中のファイル（source）を、サーバーのどこ（destination）に置くかを書く。EC2 とオンプレだけで使う。
- 何行でも書けて、同じファイルを別の場所にも置ける（例：/ → /var/www/html と、config/settings.json → /etc/app）
- source を / にするとフォルダの構造ごと置かれ、ファイルを指定すると destination の直下に置かれる
- permissions は権限と所有者を付けるだけで、ファイルは置かない

### デプロイ中のスケールアウトで古いリビジョンが混ざる

デプロイの途中で起動した台には、前回成功したリビジョンが入る。デプロイは成功と出るが、古いコードの台が残る。

| プロセス | やること |
|---|---|
| Launch | 台を増やす（スケールアウト、異常な台の入れ替えで新しい台を立てる） |
| Terminate | 台を減らす（スケールイン、異常な台を消す） |

- デプロイ前に Launch と Terminate を一時停止し（SuspendProcesses）、終わったら再開する（ResumeProcesses）
- 止めるのははじめのフック、戻すのは最後のフックのスクリプトに組み込める
- OneAtATime にするとデプロイが長くなり、かえって起きやすい

### Export / Fn::ImportValue（Resourcesの中で書く）

Outputs の値を Export して、別のスタックから Fn::ImportValue で参照する。
- Parameters には組み込み関数を書けない。Fn::ImportValue は Resources の中に書く
- Fn::GetAtt は同じスタックの中だけで使える
- 参照しているスタックがある間は、エクスポートした値を削除・変更できない

### State Manager（稼働中の EC2 に設定を反映してずれを戻す）

「この状態を保て」という関連付けを、タグで指定した台にスケジュールで繰り返し適用する。
- ユーザーデータは初回の起動でしか動かないので、稼働中の台には届かない
- CloudFormation で管理するなら、AWS::CloudFormation::Init＋cfn-init＋cfn-hup でもできる
- Run Command は1回だけの実行。Config は OS の中のファイルの中身を調べられない

### cdk migrate（--from-scan／--from-stack／--from-path）

既存のリソースやテンプレートから、CDK アプリ（L1 コンストラクト）を作るコマンド。
- --from-scan はアカウントを読み取るだけなので、元のリソースはスタックの管理下に入らない（インポートすると入る）。--filter で絞れる
- 別のアカウントへ移すときは、Lambda のコードの置き場所（s3Bucket / s3Key）を確認してからデプロイする
- --from-stack は既存スタックから、--from-path はテンプレートファイルから

### CDK の共通構成とタグ（カスタム Construct / Tags.of）

共通の構成はカスタム Construct のライブラリにして、サービスごとの独立したスタックから使う。
- Tags.of(app).add() で、App 配下のタグ付けできる全リソースにタグが付く（excludeResourceTypes で除外できる）
- NestedStack は親と一緒にデプロイされるので、サービスごとの個別デプロイにならない

### 2つのリージョンで読み書きする（コンテナの構成）

イメージ、データベース、ファイルの3層を、それぞれ両方のリージョンにそろえる。
- ECR のレプリケーション（パイプラインは変えない）と、DynamoDB グローバルテーブル
- S3 はマルチリージョンアクセスポイント＋双方向レプリケーション
- 片方向のレプリケーションや CloudFront のオリジンフェイルオーバー（読み取り向け）では、両方で書けない

### VPC フローログで接続を数える

フローログを CloudWatch Logs に送り、メトリクスフィルターで数えてアラームから SNS へ通知する。
- RDP は dstport=3389 と action=ACCEPT で絞る。サーバーにエージェントは要らない
- Windows のイベント 4624 はログオン成功だけで、取るにはエージェントも要る
- CloudTrail は API の記録なので、接続は残らない

### Contributor Insights

ログやメトリクスから、キーごとの上位（トップ N）を出す機能。
- JSON ログなら、キーを instanceId、フィルターを ERROR にすると、エラーが多い台の順位が出る
- INSIGHT_RULE_METRIC（MaxContributorValue）に異常検出アラームを付けると、ふだんより多いときに通知できる
- DynamoDB の多く呼ばれるキー（ホットパーティション）を見つけるのにも使う

### Container Insights

ECS・EKS のクラスター、サービス、タスク、Pod の CPU やメモリを集める機能。
- EKS はノードのロールに CloudWatchAgentServerPolicy を付け、CloudWatch エージェントと Fluent Bit を DaemonSet で入れる（アドオンでもよい）
- Pod のメモリは pod_memory_utilization にアラームを付ける
- コントロールプレーンのログには、Pod のリソース使用量は入らない

### Lambda のリソースポリシー（add-permission）

S3 や Config が関数を呼ぶには、関数の側で呼び出しを許可する。ないと一度も呼ばれず、ログも出ない。
- Config のカスタムルールは、config.amazonaws.com に lambda:InvokeFunction を許可する
- config:PutEvaluations は結果を返すための権限で、呼び出しの許可とは別
- SourceArn と SourceAccount で、呼べる元を絞る

### タスクあたりのバックログ（キュー長÷タスク数）

見えているメッセージ数 ÷ 実行中のタスク数を、カスタムメトリクスにする。
- Application Auto Scaling のターゲット追跡で、この値を目標にする
- SQS のワーカーは I/O 待ちが多く、CPU はたまった量に比例しない

### Config の非準拠通知を絞って整える

今ある配信は変えず、EventBridge で別の通知を作る。
- Config Rules Compliance Change を、ルール名と NON_COMPLIANT で絞る
- 入力トランスフォーマーで読める文にして、新しい SNS トピックへ送る
- SNS のフィルターポリシーは絞るだけで、文章は整えられない

### describe-stacks の ParentId / RootId / StackStatusReason（ネストスタックの原因調査）

ネストスタックの本当の失敗原因は、子スタックに残る。
- describe-stacks の結果から、ParentId が親と同じ子スタックを抜き出す
- 子の StackStatusReason を見る。足りなければ子で describe-stack-events
- NestedStackReason という項目はない

### SQS FIFO の MessageGroupId

順番の保証と並列処理は、グループごと。
- 固定の値だと1つずつしか処理されないので、注文 ID などを MessageGroupId にする
- 同時実行の上限を上げても、グループが1つなら並列は1のまま
- 重複排除 ID は、並列の数には関係ない

### 注釈（annotation）／メタデータ

X-Ray のサブセグメントに付ける追加情報。検索できるのは注釈だけ。
- 顧客 ID などは addAnnotation で記録し、annotation.customer_id = "値" で絞り込む
- メタデータは索引が作られないので、検索に使えない

### AssumeRoleWithWebIdentity

外部の OIDC の ID トークンと引き換えに、IAM ロールの一時認証情報を取る STS の API。
- IAM に OIDC ID プロバイダーを作り、ロールの信頼ポリシーで Federated と aud を確かめる
- ユーザー専用の S3 の場所は、ポリシー変数の sub で分ける
- OIDC の IdP は SAML として登録できない。GetFederationToken は長期キーが要る

### API Gateway の mTLS（トラストストア）

カスタムドメインで相互 TLS を有効にし、許可したクライアントだけに呼ばせる。
- Private CA で相手ごとのクライアント証明書を発行して配る
- CA のルート証明書を PEM のトラストストアとして S3 に置く
- ステージのクライアント証明書は API Gateway → バックエンド向けで、向きが逆

### CreateGrant（AWSServiceRoleForAutoScaling）

暗号化した AMI を、別アカウントの Auto Scaling で起動するための手順。
- aws/ebs キーは共有できないので、カスタマー管理キーで暗号化する
- キーポリシーで相手アカウントに復号と CreateGrant などを許可し、AMI を共有する
- 相手アカウントで AWSServiceRoleForAutoScaling 向けの KMS グラントを作る

### インプレースデプロイ＋ロードバランシング

デプロイグループでロードバランサーを有効にしてターゲットグループを指定すると、CodeDeploy が更新中の台を ALB から外し、終わったら戻す。
- appspec の hooks に、登録解除と再登録のスクリプトは要らない
- OneAtATime や登録解除の遅延だけでは、台は ALB から外れない
- 新しい台は起動しない（起動して入れ替えるのは Blue/Green）

### スポットで中断できるバッチ処理を安く回す

中断されても再開できる処理は、スポットインスタンスがいちばん安い。
- 途中経過（チェックポイント）は EFS などの共有の場所に保存する。インスタンスストアは中断で消える
- 導入に時間がかかるソフトは、カスタム AMI に入れておく

### ec2:MetadataHttpTokens（起動時に IMDSv2 を必須にする）

起動のリクエストで指定した HttpTokens の値を表す条件キー。
- ec2:RunInstances を、値が required でなければ Deny すると、IMDSv1 を使える台は起動できない
- すでに起動している台には効かない。認証情報を使うときを絞るのは ec2:RoleDelivery

### ECS タスクの停止理由を残す

停止したタスクの情報はすぐ消えるので、EventBridge で拾って CloudWatch Logs に残す。
- aws.ecs の ECS Task State Change で lastStatus が STOPPED のものを拾う。停止理由と終了コードが入る
- awslogs はコンテナの出力、Container Insights はメトリクスで、停止理由は残らない
- CloudTrail の StopTask は API で止めた分だけ

### サービス固有の条件キー（サービス名: で始まる）

そのサービスの操作にだけ付く条件。IAM ポリシーや SCP の Condition で使う（どのサービスでも使えるのは aws: で始まるキー）。

| 条件キー | 何を絞れるか |
|---|---|
| ec2:MetadataHttpTokens | 起動時に IMDSv2 を必須にする |
| ec2:RoleDelivery | 認証情報が IMDSv1 と v2 のどちらで取られたか |
| ec2:InstanceType | 起動できるインスタンスタイプ |
| ec2:Encrypted | 暗号化していない EBS ボリュームを作らせない |
| ec2:CreateAction | タグ付けを、リソースの作成と同時だけ許可する |
| iam:PassedToService | ロールを渡せるサービス |
| iam:PermissionsBoundary | 境界を付けないとロールやユーザーを作れないようにする |
| sts:ExternalId | 外部の会社に AssumeRole させるときの合言葉 |
| s3:x-amz-server-side-encryption | アップロードの暗号化方式 |
| s3:prefix | 一覧で見られるプレフィックス |
| kms:ViaService | 指定したサービス経由だけ鍵を使わせる |
| kms:GrantIsForAWSResource | AWS のサービスが使うグラントだけ作らせる |
| lambda:VpcIds | VPC につながない関数を作らせない |
| lambda:FunctionUrlAuthType | 認証なしの関数 URL を作らせない |
| codecommit:References | main など特定のブランチへの直接 push を止める |
| sns:Protocol | 購読で使えるプロトコル（HTTPS だけ、など） |
| cloudformation:TemplateURL | 決めた場所のテンプレートだけでスタックを作らせる |
| cloudformation:RoleArn | 指定したサービスロールを使うときだけ許可する |
| ssm:resourceTag/キー名 | タグが合う台にだけ Session Manager で入れる |

### CodePipeline で別のリージョンへ配る

配り先のリージョンにアーティファクトストア（S3）を登録し、region を指定したアクションを足す。
- 成果物のコピーは CodePipeline がやるので、自分で複製しなくてよい
- CMK で暗号化するなら、リージョンごとのキーも指定する

### CodePipeline の Step Functions 呼び出し（待ってから判定する）

ステートマシンをパイプラインの1つのアクションとして実行し、失敗ならそこで止める。
- 「一定時間待ってからアラームを確かめる」のように、待ちと判定を組める
- デプロイグループのアラーム連携は、デプロイしている間しか効かない

### CodePipeline V2 のトリガーと実行モード

V2 はタグ・ブランチ・ファイルパスで起動を絞れて、実行モードを選べる。
- SUPERSEDED（既定）は待っている実行が新しいもので置き換わる
- QUEUED は順番に1つずつ、PARALLEL は同時に走る（順番は保証されない）

### CodeCommit にプッシュしてもパイプラインが動かない

変更の検知は EventBridge ルールがする。実行の履歴がないときは起動の入口を調べる。
- ルールが有効か、ターゲットが正しいかを確かめる
- ルールのロールに codepipeline:StartPipelineExecution があるかを確かめる

### CodeBuild から Git タグを付ける

テストに通ったコミットに、post_build で git tag して push する。
- 既定の浅いクローンではなく、完全なクローンを有効にする

### Device Farm

実機のスマホやタブレットで、アプリのテストを並列に実行するサービス。
- CodePipeline のテストステージに組み込める
- 端末を自分で管理しなくてよい

### Blue/Green で元の環境を残す時間（terminationWaitTimeInMinutes）

切り替えたあと、古いインスタンスを終了するまで待つ時間。
- この間に問題が出れば、トラフィックを戻すだけで済む

### Elastic Beanstalk の Blue/Green（環境の URL スワップ）

別の環境に新しい版を配り、2つの環境の CNAME を入れ替える。
- 一部の利用者だけに流す A/B は、Route 53 の加重ルーティングでする
- DB は環境の外に置く（環境を消しても残る）

### Aurora のエンドポイント（クラスター / リーダー）

クラスターエンドポイントはいまの書き込み先、リーダーエンドポイントはレプリカを指す。
- フェイルオーバーしても、クラスターエンドポイントは新しい書き込み先を指す
- 参照をリーダーに分けると、書き込み先の負荷が下がる

### NAT ゲートウェイは AZ ごとに置く

NAT ゲートウェイは1つの AZ に属するので、1つだけだとその AZ の障害で外に出られなくなる。
- AZ ごとに NAT とルートテーブルを用意する

### Aurora Serverless v2

負荷に合わせて容量（ACU）が自動で増減する Aurora。
- MySQL・PostgreSQL 互換なので、接続先を変えるだけで移れる
- 夜間などに負荷が下がると、容量も小さくなる

### クロスリージョンのレプリカを自動で昇格する

RDS の障害イベントを EventBridge で拾い、Lambda で別リージョンのレプリカを昇格する。
- Aurora は PromoteReadReplicaDBCluster を使う
- 新しい接続先は Parameter Store などに書き、アプリはそこから読む

### Trusted Advisor

コスト、性能、セキュリティ、耐障害性、サービスの上限を点検するサービス。
- 上限（クォータ）に近づくと警告になるので、EventBridge → SNS で知らせる（比較の処理を自作しなくてよい）
- どのサイズにすべきかの提案は Compute Optimizer

### AWS Health（aws.healthイベント / DescribeEvents / DescribeEventsForOrganization）

AWS 側の障害やメンテナンスのうち、自分のアカウントに影響するものを知らせる。
- EventBridge の aws.health イベントは、どのサポートプランでも受けられる（予定は scheduledChange）
- API の DescribeEvents は Business サポート以上。組織全体は DescribeEventsForOrganization

### Session Manager（踏み台と SSH の代わり）

SSM Agent 経由で、ポートを開けずにインスタンスへ入る。
- 必要なのは Agent、インスタンスプロファイル、SSM への通り道（閉じた VPC ならエンドポイント）
- 操作のログは S3 や CloudWatch Logs に残せる

### Step Functions の Retry / Catch と Express

どこまで終わったかを覚えているので、失敗した段階だけやり直せる。
- Retry はエラーの種類ごとに再試行、Catch は失敗したときの分岐
- 大量で短い処理は Express、分岐して全部の終了を待つのは Parallel

### SCIM（外部の IdP とユーザーを自動で同期）

社内の IdP のユーザーとグループを、IAM Identity Center へ自動で反映する仕組み。
- SAML はサインインだけで、ユーザーの同期はしない

### アクセス許可の境界（Permissions Boundary）

ロールやユーザーが持てる権限の上限。実際の権限は、ポリシーと境界の両方で許可した分だけ。
- iam:PermissionsBoundary の条件で、境界を付けないと作れないようにする
- CDK が作るロールには、cdk bootstrap --custom-permissions-boundary で付ける
- 境界を外す操作（DeleteRolePermissionsBoundary など）は別に Deny する

### efs-utils の TLS マウント

EFS をマウントするときに -o tls を付けると、通信が暗号化される。
- ファイルシステムポリシーで aws:SecureTransport が false なら Deny する
- VPN の暗号化は、VPN の出口から EFS までは守らない

### credential_process（IAM Roles Anywhere の認証情報を使う）

AWS CLI や SDK の設定に、認証情報を取るコマンドを書く仕組み。
- aws_signing_helper を指定すると、証明書で一時認証情報が取れる（長期キーを置かない）

### AMI が登録解除されてスケールアウトに失敗する

起動テンプレートの AMI がなくなると、新しい台が起動できない。登録解除は取り消せない。
- 動いている台から AMI を作り直し、テンプレートの新しいバージョンを ASG に指定する

### EKS Pod Identity

OIDC プロバイダーを作らずに、Pod ごとに IAM ロールを渡す仕組み。
- Pod Identity エージェントのアドオンを入れ、ロールは pods.eks.amazonaws.com を信頼する
- サービスアカウントとロールの関連付け（Association）を作る。コードは変えない

### S3 RTC / 双方向レプリケーション

RTC はオブジェクトの99.99%を15分以内に複製し、SLA が付く。双方向は2つのバケットで互いに複製する。
- 15分を超えた分は s3:Replication:OperationMissedThreshold のイベントで通知できる
- 双方向レプリケーションは、マルチリージョンアクセスポイントと組み合わせる

### Redshift の監査ログ

接続やユーザーの変更、実行した SQL を記録して、CloudWatch Logs か S3 に出す。
- SQL の本文（ユーザーアクティビティログ）は、パラメータの有効化が別に要る
- CloudTrail に残るのは AWS の API だけで、SQL は残らない

### CDK の L1 / L2 / L3 コンストラクト

L1 は CloudFormation のリソースそのまま、L2 は既定値とヘルパー付き、L3 は複数をまとめた部品。
- 社内で配る共通の構成は L3 にして、違いは props で受け取る

### ログを長く安く保管する

よく見る期間は CloudWatch Logs、残りは S3 の安いクラスに置く。
- サブスクリプションフィルター → Firehose → S3 → ライフサイクルで Glacier Deep Archive
- ロググループの保持期間は短くする

### Site-to-Site VPN の冗長化

VPN 1本にはトンネルが2つあるが、オンプレ側の機器が1台だと、そこが単一障害点になる。
- オンプレ側の機器（カスタマーゲートウェイ）を2台にして、VPN を2本張る
- Direct Connect は回線の手配に時間がかかる

### シークレットを決まったロールだけが読めるようにする

値を取るには GetSecretValue の許可と、KMS の復号の両方が要る。
- シークレットのリソースポリシーで呼べるロールを絞り、CMK のキーポリシーでも復号を絞る
- aws/secretsmanager キーはキーポリシーを編集できない

### AutoPublishAlias / DeploymentPreference

AutoPublishAlias はデプロイごとに Lambda の新バージョンを発行し、エイリアスを向け直す。DeploymentPreference はその切り替え方（裏で CodeDeploy が動く）。
- DeploymentPreference は Type（Canary / Linear / AllAtOnce）、Alarms、Hooks（PreTraffic / PostTraffic）
- PreTraffic は切り替え前に1回動くだけ。移行中のエラー急増は Alarms で見て戻す
- AllAtOnce は一気に切り替わるので、段階的な移行にならない

### ECR プルスルーキャッシュ

上流レジストリ（ECR Public、Docker Hub など）を登録し、初回 pull のときに自分の ECR へ取り込む。
- 上流と通信するのは ECR 自身なので、閉じた VPC に外への経路は不要
- 認証が要る上流は、名前が ecr-pullthroughcache/ で始まる Secrets Manager のシークレットを使う
- 上流が落ちると未キャッシュ分は取れない。DR にはクロスリージョンレプリケーション

### CodeArtifactドメイン / ドメインポリシー

ドメイン＝リポジトリをまとめる箱。同じドメイン内ではパッケージの保存が重複せず、認証もまとまる。KMS キーで暗号化される。
- 他アカウントの利用はドメインポリシーで許可する（aws:PrincipalOrgID で組織全体にできる）。RAM では共有しない
- アップストリームにできるのは同じドメインのリポジトリだけ
- 組織で共通化するなら、ドメインは1つにして各チームがリポジトリを持つ

### SnapMirror

FSx for NetApp ONTAP のボリュームを、別のファイルシステム（別リージョンも可）へ差分だけ複製する仕組み。
- 前提はクラスターピアリング → SVM ピアリング。break すると宛先が書き込み可能になる
- 最短5分間隔にできる。AWS Backup や DataSync の定期実行は最短1時間
- FlexCache は読まれた分だけのキャッシュで、DR の複製にはならない

### カスタムリソース（Lambda）

CloudFormation が対応していない処理を、スタックの作成・更新・削除に組み込む仕組み。結果は ResponseURL へ返す。
- 成功でも例外でも SUCCESS / FAILED を返さないと、CREATE_IN_PROGRESS のまま止まる（cfn-signal は使えない）
- Conditions では既存リソースがあるかを調べられない。今の状態で処理を分けるならカスタムリソース
- 削除のときもイベントが来るので、後片付けも書ける

### 加重ルーティング / TTL

同じ名前・種類のレコードに重みを付けて、割合で振り分ける Route 53 のルーティング。
- 重み 0 はふだん返さないが、0 より大きいレコードが全部異常なときだけ候補になる（アクティブ / パッシブを作れる）
- 重みを 0 にしても、キャッシュは変更前の TTL が切れるまで残る。古い環境はそれを待ってから止める
- TTL を短くするなら、切り替えより前（古い TTL の分以上）に下げておく

### マルチリージョンアクセスポイント

複数リージョンの S3 バケットを、1つのグローバルエンドポイントで扱う機能。同期は双方向レプリケーションで行う。
- ふだんはレイテンシーが低いバケットへ振り分ける。アクティブ / パッシブの切り替えは、ルート変更の API（SubmitMultiRegionAccessPointRoutes）で行う
- アクセスポイント自体には複製の機能がない
- DNS の CNAME で別名のバケットに向けても、S3 はバケット名で処理するので動かない

### Batch Replication

レプリケーション設定より前からある既存オブジェクトや、複製に失敗したオブジェクトを複製する S3 のジョブ。
- 通常のレプリケーションは設定後の新しいオブジェクトだけが対象
- ロールの信頼ポリシーは、s3.amazonaws.com（通常の複製）と batchoperations.s3.amazonaws.com（ジョブ）の両方

### API Gateway エッジ最適化 / リージョナルエンドポイント

API Gateway のエンドポイントの種類。エッジ最適化＝CloudFront 経由、リージョナル＝そのリージョンで直接、プライベート＝VPC エンドポイント経由だけ。
- 同じカスタムドメインを複数リージョンに置くならリージョナル（エッジ最適化は重複して登録できない）
- カスタムドメインの証明書は、エッジ最適化なら us-east-1、リージョナルなら同じリージョンの ACM

### AWS Backup のクロスアカウントコピー

別のアカウントのボールトへ、バックアップをコピーする。
- コピー先ボールトのアクセスポリシーと、KMS キーポリシーの両方で許可する
- AWS マネージドキーは別アカウントに使わせられないので、カスタマー管理キーを使う
- ボールトの暗号化キーは後から変えられないので、作り直す。ボールトは RAM で共有できない

### サブスクリプションフィルター

ロググループのうちパターンに一致するログを、リアルタイムで Kinesis Data Streams、Firehose、Lambda、OpenSearch へ転送する仕組み。
- SNS や S3 は送信先に直接指定できない（通知はメトリクスフィルター＋アラーム、S3 は Firehose 経由）
- メトリクスフィルターは数値にするだけで、本文は転送しない

### SCPのDeny 2つの書き方（これをDeny／これ以外をDeny）

①「これを Deny」＝Action で特定の操作を禁止。②「これ以外を Deny」＝NotAction や条件で例外以外を禁止。
- リージョン制限では、IAM などのグローバルサービスを NotAction で外す
- 特定のロールだけ例外にするなら aws:PrincipalArn（引き受けたセッションでもロールの ARN で判定される）
- 緊急対応チームには、例外のロールを引き受けさせれば、SCP を外さずに済む

### SCPのNull条件（lambda:VpcIds）

Null 条件演算子は、条件キーがリクエストに含まれているかを調べる。
- lambda:VpcIds が Null=true なら CreateFunction / UpdateFunctionConfiguration を Deny → VPC につながない Lambda を作成前に禁止
- S3 の暗号化を強制するときも、ヘッダーが違う場合の Deny とは別に、ヘッダーがない場合（Null）も Deny する
- 作った後の検査なら Config、作る前に止めるなら SCP

### SCP（拒否リスト／許可リスト）

権限を与えず、使える権限の上限（ガードレール）を決めるポリシー。
- 拒否リスト＝FullAWSAccess を残して Deny を足す。許可リスト＝FullAWSAccess を外して許可分だけ Allow（新サービスも自動で拒否）
- 許可リストは sts:AssumeRole や iam:PassRole など周辺の操作の書き忘れで、EC2 の操作まで失敗する
- SCP で Allow しても、IAM 側の許可がなければ実行できない

### CloudTrail 証跡 / 整合性検証

イベント履歴は90日だけ。長期保存は証跡を作って S3 に配信する。
- 組織の証跡は全メンバー（新規も）に当たり、メンバー側からは止められない
- 改ざん検知はログファイルの整合性検証、削除防止は S3 オブジェクトロックやバケットポリシー、暗号化は SSE-KMS、検索は Athena か CloudTrail Lake
- StopLogging / DeleteTrail / UpdateTrail を SCP で拒否すると、メンバーのルートユーザーも止められる

### CodeBuild のキャッシュ（カスタム・Docker レイヤー・ソース）

毎回同じものを取り直さないように、ビルドで使ったものを残す仕組み。カスタムキャッシュは buildspec の cache の paths に書いたフォルダを残す。

| ビルド | 残すフォルダの例 |
|---|---|
| Node.js | node_modules |
| Java（Maven） | /root/.m2 |
| Python | pip のキャッシュ |

- モードは LOCAL_SOURCE_CACHE / LOCAL_DOCKER_LAYER_CACHE（特権モードが必要）/ LOCAL_CUSTOM_CACHE
- ローカルは追加の保存料がないが、同じサーバーが使われる保証はない。S3 キャッシュはどのサーバーでも使える

### maxReceiveCount（超えたらDLQ）

SQS のリドライブポリシーの設定。受信回数がこの値を超えたメッセージを DLQ へ移す。
- 可視性タイムアウト内に削除されないと受信回数が増える。DLQ は元のキューと同じ種類にする。原因を直したら DLQ リドライブで元のキューへ戻せる
- Lambda の失敗時の送信先や MaximumRetryAttempts は非同期呼び出しやストリーム用で、SQS には効かない
- 1 にすると、一時的なエラーでもすぐ DLQ に行く

### continue-update-rollback / ResourcesToSkip

UPDATE_ROLLBACK_FAILED のスタックを UPDATE_ROLLBACK_COMPLETE に戻す API。原因を手で直してから実行する。
- この状態では update-stack できない。cancel-update-stack は更新中だけ
- 直せないリソースは ResourcesToSkip に論理 ID で指定し（ネストは「子スタックの論理ID.リソースの論理ID」）、あとでドリフトを確認する

### AD Connector と Identity Center

AD Connector は、オンプレの AD をそのまま認証に使うための中継（データは AWS にコピーしない）。
- Identity Center の組織のインスタンスは、管理アカウントで有効化する
- 日常の管理は委任管理者のアカウントに任せる（権限は AWSSSOMemberAccountAdministrator）

### StackSets の失敗を1か所で知らせる

StackInstance Status Change のイベントは、StackSet を管理するアカウントの EventBridge に届くので、SNS トピックは1つで済む。
- 作る順番は、親テンプレートにネストスタックを並べて DependsOn で持たせる（StackSet を分けると順番は保証されない）
- スタックの NotificationARNs は同じリージョンのトピックが要るので、リージョンごとに必要になる

### CodePipeline のステージ失敗を通知する（EventBridge）

パイプライン・ステージ・アクションの状態変化は、EventBridge のイベントになる。
- ステージの失敗は Stage Execution State Change の FAILED
- 承認の拒否だけなら Action Execution State Change の category=Approval かつ FAILED
- 相手の形式が決まっているなら、Lambda や入力トランスフォーマーで整えて送る

### HPA と Cluster Autoscaler

HPA は Pod の数、Cluster Autoscaler はノードの数を増減する（置けない Pending の Pod を見て ASG を増やす）。
- HPA の CPU 指標には Metrics Server が要る
- VPA は Pod のリクエスト値を変えるもので、Pod の数は増えない

### Macie の料金を下げる

検出の範囲を落とさずに、調べる量を減らす。
- 機密データのないバケット（ログ用など）を自動検出の対象から外す
- 毎回全部ではなく、増えた・変わったオブジェクトだけを定期ジョブで調べる
- サンプリングの割合を下げると安くなるが、検出の範囲も落ちる

### AppConfigベイク時間（配布後もアラーム監視→自動ロールバック）

AppConfig で設定を配り終えたあとも、CloudWatch アラームを監視し続ける時間。
- アラームは環境のモニターに登録する（DescribeAlarms できるロールも指定する）
- 配布中と監視中に ALARM になると、自動で前の設定に戻る

### CodeCommit を別のリージョンへ複製する

自動の複製機能はないので、変更のイベントで CodeBuild を動かし、git clone --mirror して git push --mirror する。
- CodeCommit は EventBridge ルールのターゲットにできない
- AWS Backup の対象外

### RDS のマルチ AZ 配置

別の AZ に同期レプリカを持ち、障害時は自動でフェイルオーバーする。データを失わず、エンドポイントも変わらない。
- スタンバイには接続できない（テストや読み取りには使えない）
- 読み取り分散が目的のリードレプリカ（非同期）とは別

### CloudWatch Logs のデータ保護ポリシー

ログの中の機密データを、見るときに伏せる設定。保存と検索はそのまま。
- 独自の形式は、正規表現のカスタムデータ識別子で指定する
- 伏せた値を見るには logs:Unmask が要る。logs:* を持つ人には含まれるので、明示的に Deny する

### Network Firewall

VPC の出入りを検査して止めるファイアウォール。HTTP 以外の通信も扱える。
- 出る側はサブネットのルートテーブル、入る側は IGW に付けたゲートウェイルートテーブルをエンドポイントへ向ける
- ゲートウェイルートテーブルの送信先は VPC 内の CIDR だけ
- 悪意のある IP は、EventBridge → Lambda でルールに足せる

### EventBridge で別アカウントのイベントを集める

AWS のイベントは起きたアカウント・リージョンのデフォルトバスにしか届かないので、送る側のルールで中央のバスへ転送する。
- 中央のバスのリソースベースポリシーで events:PutEvents を許可する（バスは RAM で共有できない）
- aws:PrincipalOrgID を条件にすると、アカウントが増えても設定を変えなくてよい

### CloudWatch クロスアカウントオブザーバビリティ

監視用アカウントから、ほかのアカウントのログやメトリクスを直接見る仕組み。
- 監視側にシンク、ソース側にリンクを作る（組織単位で配れる）
- データはコピーしないので、設定前の分も横断して検索できる

### 作成した人をタグに付ける・作られたら止める

CloudTrail のイベントを EventBridge で拾い、Lambda で対処する。
- RunInstances の userIdentity を使い、起動した人の ARN をタグに付ける（状態変化のイベントには起動者がない）
- CreateUser を拾ったら、アクセスキーを Inactive にし、DeleteLoginProfile でパスワードも消す

### Image Builder ディストリビューション設定

作った AMI を、どのリージョン・アカウントへ配るかを決める設定。
- 共有は起動許可（アカウント ID、OU や組織の ARN）。AMI は RAM で共有できない
- 起動テンプレートを指定すると新しいバージョンが作られる。ASG は $Latest を参照しておく
- SSM パラメータへの AMI ID の書き込みもできる

### S3 デプロイアクション（静的サイト）

CodePipeline の標準アクションで、ビルドの成果物を S3 バケットに配置する。
- CodeDeploy の配り先は EC2 とオンプレ、ECS、Lambda で、S3 は指定できない
- buildspec で aws s3 sync するより、ビルドと配置が分かれて、間に検証や承認を挟める

### 承認の記録を長く残す（CloudTrail）

誰がいつ承認したかは、PutApprovalResult の呼び出しとして CloudTrail に残る。
- 証跡で S3 に配信し、ライフサイクルとオブジェクトロックで保管、Athena で検索する
- 承認依頼の通知やステージの状態変化イベントには、承認した人が入らない

### CodeConnections（GitHub などとの接続）

CodePipeline や CodeBuild、CloudFormation の Git sync が、GitHub などのリポジトリにつなぐための接続。
- 作ったあと、接続先（GitHub 側）で承認して使えるようになる
- リージョンごとのリソースなので、使うリージョンで作る

### スキャン結果でパイプラインを止める（ECR → 承認アクション）

ECR や Inspector はパイプラインに合否を返せないので、間に Lambda を入れる。
- スキャン完了のイベントを EventBridge で拾い、Lambda が DescribeImageScanFindings で件数を見る
- PutApprovalResult で、デプロイ前の承認アクションを承認か却下にする

### Inspector の検出結果を通知（EventBridge）

検出結果は aws.inspector2 のイベントになるので、重大度で絞って SNS へ送れる。
- CRITICAL だけ、fixAvailable が YES だけ、のようにイベントパターンで絞れる
- Image Builder のパイプラインを起動して、直したイメージを作り直すこともできる

### 別アカウントの ECR から pull する

持ち主側のリポジトリポリシーと、使う側のタスク実行ロールの両方で許可する。
- リポジトリポリシーで BatchGetImage と GetDownloadUrlForLayer を許可する
- GetAuthorizationToken はレジストリ全体の操作なので、ロールの IAM ポリシーに付ける

### aws codeartifact login（pip や npm の認証）

一時トークンを取って、pip や npm の接続先と認証を設定するコマンド。
- トークンは最大12時間なので、ビルドのたびに実行する
- 呼ぶロールに GetAuthorizationToken と sts:GetServiceBearerToken などが要る

### CloudFront のキャッシュ無効化（CreateInvalidation）

S3 のファイルを差し替えても、TTL が切れるまで古い内容が配られるので、無効化する。
- CodePipeline に専用のアクションはないので、Lambda 呼び出しアクションか buildspec で実行する
- API Gateway の SDK は GetSdk で取り出して S3 に置ける

### CodeDeploy の事前定義のデプロイ設定

名前は CodeDeployDefault. で始まる。配り先の種類で使えるものが違う。

| 配り先 | 例 |
|---|---|
| EC2 / オンプレ | OneAtATime、HalfAtATime、AllAtOnce |
| Lambda | LambdaCanary10Percent5Minutes、LambdaLinear10PercentEvery1Minute、LambdaAllAtOnce |
| ECS | ECSCanary10Percent5Minutes、ECSLinear10PercentEvery1Minutes、ECSAllAtOnce |

### CodeDeployLambdaAliasUpdate（UpdatePolicy）

CloudFormation の AWS::Lambda::Alias に付けて、エイリアスの切り替えを CodeDeploy にさせる設定。
- ECS サービスには使えない（ECS は AWS::CodeDeployBlueGreen の Transform と Hooks）

### ネストスタックと Export の使い分け

一緒に更新するならネストスタック、チームごとに別々に更新するなら独立したスタックと Export / Fn::ImportValue。
- ネストの子はルートから更新するので、変更セットにほかの部分の差分も出る
- Parameter Store 経由の受け渡しは、参照中でも元を消せる

### スタックポリシー

スタックの更新のときに、指定したリソースの変更や置換を防ぐポリシー。
- コンソールや CLI で直接行う変更は止められない
- 呼び出す人ごとの条件は書けない

### CloudFormation のロールバックトリガー

スタックの作成・更新中と、その後の監視時間に CloudWatch アラームが鳴ったら、ロールバックする設定。
- 監視するアラームと監視時間を指定する
- 起動に失敗し続ける ECS は、サーキットブレーカーの方が早く確実

### 中身のある S3 バケットをスタックと一緒に消す

CloudFormation は空でないバケットを消せないので、中身を消すカスタムリソースを足す。
- カスタムリソースをバケットに依存させると、削除は逆順なので、先に Lambda が中身を消す
- バージョニングがあるバケットは、ListObjectVersions で全バージョンと削除マーカーも消す
- DeletionPolicy: Delete は既定値で、中身は消さない

### クロスアカウントの AssumeRole（3点セット）

別アカウントのリソースを一時認証情報で操作するときに必要な3つ。
- 入られる側のロールの信頼ポリシーで、呼ぶ側のロールを指定する
- 入られる側のロールに、操作の権限を付ける
- 呼ぶ側のロールに、相手のロール ARN への sts:AssumeRole を付ける

### Config を止めさせない SCP

メンバーアカウントの管理者が検査を無効にできないように、SCP で拒否する。
- StopConfigurationRecorder、DeleteConfigurationRecorder、DeleteConfigRule を Deny する
- Security Hub のコントロールの多くは裏で Config を使うので、レコーダーが止まると評価も止まる

### パッチグループ

どのインスタンスにどのパッチベースラインを当てるかを、タグでまとめる単位。
- 1つのパッチグループに関連付けられるベースラインは、OS ごとに1つ
- 2つ目を関連付けても、追加ではなく置き換えになる

### メンテナンスウィンドウ

作業をしてよい時間帯を決めて、その中でタスクを実行する Systems Manager の機能。
- 開始のスケジュール、長さ（期間）、終了の何時間前に新しいタスクを止めるか（カットオフ）を決める
- パッチは AWS-RunPatchBaseline をタスクに登録する

### ec2-managedinstance-association-compliance-status-check

State Manager の関連付けが準拠しているかを評価する Config マネージドルール。
- 非準拠を EventBridge → SNS で知らせれば、EC2 とオンプレの設定のずれに気づける

### タグポリシーと必須タグの強制

タグポリシーは表記をそろえるのが中心で、タグなしの作成は一律には止められない。
- 作成を止めるなら、SCP で aws:RequestTag の有無を条件に Deny する
- Config の required-tags は作った後の検出
- Service Catalog の TagOptions は、Service Catalog から作る分だけ

### OpenSearch のクロスクラスターレプリケーション

別のドメイン（別リージョンも可）のインデックスを、継続して複製する機能。
- 受ける側のクラスターが取りに行く
- スナップショットからの復元より、DR の復旧が速い

### Aurora Global Database の切り替え

セカンダリは読み取り専用で、遅延はふつう1秒未満。
- 計画的な移動はスイッチオーバー（損失なし）、障害時はフェイルオーバー（--allow-data-loss）
- 書き込み転送はセカンダリで受けた書き込みをプライマリへ送るだけで、書き込み先は変わらない
- クラスター全体が複製されるので、外に出せないデータは別のクラスターに分ける

### Route 53 のルーティングポリシー（使い分け）

何を基準に返すレコードを選ぶかの違い。

| ポリシー | 基準 |
|---|---|
| レイテンシー | 応答が速いリージョン |
| 加重 | 決めた割合 |
| フェイルオーバー | プライマリが異常ならセカンダリ |
| 位置情報 / 地理的近接性 | 利用者の場所 / 距離とバイアス |
| マルチバリュー回答 | 正常なものを複数返す |

### Lambda の接続はハンドラーの外で作る

DB の接続などは初期化の部分で作ると、同じ実行環境の次の呼び出しで使い回せる。
- ハンドラーの中で毎回開いて閉じると、急増時に接続数の上限に達する
- 環境をまたいでまとめるのは RDS Proxy

### Lambda のスロットリングは Errors に出ない

同時実行数の上限で実行できなかった分は、Errors ではなく Throttles のメトリクスに出る。
- エラー率が0でもキューがたまるなら、同時実行の上限を疑う

### SnapStart

公開したバージョンの初期化済みの状態を保存して、コールドスタートを短くする Lambda の機能。
- 初期化をなくすわけではない。決まった数を常に温めるのは Provisioned concurrency
- Provisioned concurrency とは併用できない。どちらも $LATEST には使えない

### EKS on Fargate の監視と権限

Fargate にはノードがないので、DaemonSet もインスタンスプロファイルも使えない。
- Pod に権限を渡すのは IRSA（Pod Identity は Fargate では使えない）
- ログやメトリクスの送信だけなら CloudWatchAgentServerPolicy で足りる

### CloudWatch Logs のエクスポートタスク（CreateExportTask）

ロググループのログを、まとめて S3 へ書き出すバッチの機能。
- リアルタイムではなく、遅れがある。同時に動かせるのは1つだけ
- 継続して送るなら、サブスクリプションフィルター → Firehose → S3

### ステップスケーリング（トリガーは CloudWatch アラーム）

アラームの超え方の大きさに応じて、決めた数だけ増減するスケーリング。
- 独自の指標を使うには、まず CloudWatch のカスタムメトリクスにする
- Prometheus 形式の値は、CloudWatch エージェントのサイドカーで取り込める

### SQS のメトリクス

キューのたまり具合と流れを見る指標。
- ApproximateNumberOfMessagesVisible＝受信できる待ちの件数、NotVisible＝処理中、Delayed＝遅延中
- ApproximateAgeOfOldestMessage は件数ではなく、いちばん古いメッセージの秒数
- NumberOfMessagesSent は流れ込んだ量で、残っている量ではない

### EC2 Instance Connect Endpoint

パブリック IP なしのインスタンスに、IAM で許可して SSH や RDP で入るためのエンドポイント。
- 踏み台は不要になるが、SSH のままで、ポートは開ける必要がある
- ポートを開けず、操作ログも残すなら Session Manager

### EventBridge のアーカイブとリプレイ

イベントバスに届いたイベントを保存して、あとで同じバスに流し直す機能。
- パターンに合うイベントを全部ためるもので、配信に失敗した分だけではない（それは DLQ）
- 届いた中身を確かめるなら、ルールのターゲットに CloudWatch Logs を足す

### S3 の EventBridge 通知

バケットで有効にすると、オブジェクトの作成や削除などが EventBridge に届く。
- ルールから Step Functions などを直接起動でき、中継の Lambda が要らない
- 条件の絞り込みや、複数ターゲットへの配信がしやすい

### S3 の読み取りを知る（データイベント）

S3 のイベント通知は作成や削除などの変化だけで、ダウンロードは拾えない。
- GetObject は CloudTrail のデータイベント。証跡で有効にすると EventBridge でも拾える
- サーバーアクセスログはベストエフォートで、すぐ通知する用途には向かない

### CloudWatch アラームから Automation を動かす

アラームの状態変化を EventBridge で拾い、ターゲットに SSM Automation を指定する。
- SNS から Automation は直接呼べない（Lambda が要る）
- インスタンスを再起動せず、プロセスだけ再起動するなら aws:runCommand で systemctl

### KMS はキーポリシーが起点

キーポリシーで許可していないと、IAM ポリシーで kms:Decrypt を付けても使えない。
- シークレットや S3 の権限があっても AccessDenied になるときは、CMK のキーポリシーを確かめる
- AWS マネージドキーはキーポリシーを編集できないので、他アカウントに使わせられない

### 実効権限の重なり

操作できるのは、SCP、アクセス許可の境界、ID ポリシー、リソースポリシーを合わせて許可された分だけ。
- 明示的な Deny はどこにあっても勝つ
- 両側で許可しているのに AccessDenied なら、SCP と境界を確かめる

### aws:SourceIp と aws:VpcSourceIp

呼び出し元の IP を表す条件キー。通り道で使えるほうが違う。
- aws:SourceIp＝インターネット経由の呼び出しのパブリック IP
- aws:VpcSourceIp＝VPC エンドポイント経由の呼び出しのプライベート IP

### S3 の MFA Delete

オブジェクトのバージョンの完全削除や、バージョニングの停止に MFA を求める設定。
- バージョニングが前提
- 有効にできるのはルートユーザーだけ（CLI か API）

### セキュリティグループとネットワーク ACL の違い

SG はインスタンス側で許可だけを書き、NACL はサブネット単位で許可と拒否を書ける。
- SG はステートフル（戻りは自動で通る）、NACL はステートレス
- 特定の IP を拒否したいときは、SG ではできない

### Route 53 Resolver DNS Firewall

VPC からの DNS の問い合わせを、ドメインの一覧で許可・遮断する機能。
- IP アドレスを直接指定した通信は止められない（IP で止めるなら Network Firewall）

### eip-attached は未使用の EIP を見つけるルール

Elastic IP がインスタンスなどに使われていないと非準拠にする Config マネージドルール。
- 「EIP を付けさせない」には使えない（予防は SCP で AssociateAddress を Deny）

### ロググループのログクラス（Infrequent Access）

取り込み料金が安いログクラス。使える機能は減る。
- メトリクスフィルターやサブスクリプションフィルターは使えない
- クラスは作成後に変えられない。保管を安くするなら S3 の安いクラスへ

### Embedded Metric Format（EMF）

決まった形の JSON をログに出すと、CloudWatch が自動でメトリクスを作る形式。
- ログの出し方を変えるコード修正が要る
- コードを変えずに件数を数えるならメトリクスフィルター

### CloudWatch ダッシュボードのウィジェット

メトリクスのグラフだけでなく、Logs Insights の結果も同じ画面に並べられる。
- stats ... by の結果は円グラフや棒グラフにして追加できる
- ログの本文を一覧で見せるなら、ログテーブルのウィジェット

### RDS のイベントを EventBridge で拾う

RDS が内部で行う出来事（ストレージの自動拡張、フェイルオーバーなど）はイベントとして届く。
- 利用者の API 呼び出しではないので、CloudTrail には残らない
- Lambda で PutMetricData すれば、回数をグラフにできる

### KMS のキーローテーション（自動と手動）

自動ローテーションはキー ID を変えずに中身だけ新しくする。手動は新しいキーを作ってエイリアスを付け替える。
- Config の cmk-backing-key-rotation-enabled は、自動が有効かを見るだけ
- 手動の経過日数を見たいなら、CreationDate を調べるカスタムルール

### Parameter Store のパラメータポリシー

アドバンストパラメータに付ける、期限や通知の設定。
- Expiration は期限が来るとパラメータを削除する（ローテーションではない）

### ASG のライフサイクルフック（起動と終了）

起動した直後や終了する直前でインスタンスを待たせて、処理をはさむ仕組み。
- 起動フックの間はターゲットグループに登録されない。失敗やタイムアウトで終了させたいなら既定の結果は ABANDON
- 終了フックは Terminating:Wait で待たせて、ログを退避する（EC2 Instance-terminate Lifecycle Action を拾う）
- スケールイン保護では、ヘルスチェック失敗の終了は止められない

### 予測スケーリング

過去の負荷の傾向から先の需要を予測して、前もって台数を増やすスケーリング。
- 周期的な負荷に向く。突発的な急増には向かない
- 時刻が決まっているなら、スケジュールされたアクションの方が確実

### Config ルールのトリガー（設定変更 / 定期）

ルールをいつ評価するかの違い。
- 設定変更＝レコーダーが変更を記録したとき。対象のリソースタイプを記録していないと動かない
- 定期＝1時間〜24時間ごと。変更の直後には気づけない

### ECS タスクのスケールイン保護

処理中のタスクを、サービスの縮小やデプロイで止められないようにする設定（UpdateTaskProtection）。
- EC2 インスタンス自体の終了は防げない（それはマネージド終了保護）

### CloudWatch RUM

実際の利用者のブラウザから、表示の速さや JavaScript のエラーを集める機能。
- アクセスが少ないと異常に気づけない。定期的に試すのは Synthetics のカナリア

### データプレーンで切り替える（DR）

障害時は、設定を変える API（コントロールプレーン）に頼らず、すでに動いている仕組みで切り替える。
- Route 53 のヘルスチェックによるフェイルオーバーや、ARC のルーティングコントロール
- Lambda でレコードを書き換える方式は、その仕組み自体が障害点になる

### WebSocket とロードバランサー

ALB は HTTP / HTTPS リスナーのまま WebSocket を通せる。
- 同じ台につなぎ直すなら、Cookie のスティッキーセッション
- 世界中からの接続を安定させるなら Global Accelerator＋NLB

### Elastic Beanstalk のマネージドプラットフォーム更新

決めた時間帯に、OS やランタイムの更新を自動で当てる機能。
- インフラの経験が少ないチームでも、LB・ASG・監視・パッチを任せられる

### 環境ごとのブランチとパイプライン

「マージした環境だけに配る」なら、ブランチとパイプラインを環境ごとに分ける。
- 1本のパイプラインに並べると、どのブランチでも全ステージが順に流れる
- 本番のパイプラインは、デプロイの前に手動承認を入れる

### コンソールのログイン失敗を検知する

CloudTrail の ConsoleLogin で、errorMessage が Failed authentication のものをメトリクスフィルターで数える。
- 組織の証跡を1つの CloudWatch Logs に送れば、全アカウント分を1か所で見られる

### Approval（手動承認）

承認されるまでステージを止めるアクション。タイムアウトは既定7日で、アクションごとに5分〜60日に変えられる。
- 承認・却下はコンソールか PutApprovalResult。codepipeline:PutApprovalResult を絞って承認者を限定する
- SNS トピックを指定すると承認依頼が通知され、カスタムデータの URL をメールに入れられる
- 本番デプロイの直前に置くのが定番

### 使い分け：権限を絞るもの

| もの | 何をするか | 注意 |
|---|---|---|
| SCP | 組織で使える権限の上限 | 権限は与えない。管理アカウントに効かない |
| アクセス許可の境界 | ロールやユーザー1つの権限の上限 | 権限は与えない。自分で作らせるときに使う |
| IAM ポリシー | 権限を与える | 上限（SCP・境界）は超えられない |
| リソースポリシー | リソース側で相手を許可する | クロスアカウントは両側の許可が要る |
| キーポリシー | KMS キーを使える人を決める | ここで許可がないと IAM だけでは使えない |
| VPC エンドポイントポリシー | その通り道で使える操作を絞る | ほかの経路には効かない |

### 使い分け：止める・見つける・直す

| 時点 | もの | 中身 |
|---|---|---|
| 呼び出しを拒否 | SCP | API の時点で止める |
| 作る前に検査 | CloudFormation Hooks（プロアクティブ） | テンプレートを見る。直接の操作は止められない |
| 作った後に検出 | Config ルール | 状態を見る。止めない |
| 操作の直後に反応 | CloudTrail ＋ EventBridge | 誰が何をしたかが分かる。速い |
| 自動で直す | Config の自動修復（SSM Automation） | 既存の違反も直せる |

### 使い分け：検出するサービス

| サービス | 見つけるもの |
|---|---|
| GuardDuty | 実際に起きている不審な動き（通信、API） |
| Inspector | パッケージやコードの脆弱性 |
| Macie | S3 の機密データ |
| Config | 設定がルールに合っているか |
| Security Hub | 検出結果を集めて1か所で見る |
| Detective | 検出された件の影響範囲を調べる |
| Trusted Advisor | 上限、コスト、安全性の点検 |
| AWS Health | AWS 側の予定や障害、漏れたキーの通知 |

### 使い分け：行き先を切り替えるもの

| もの | 切り替え方 | 向く場面 |
|---|---|---|
| Route 53 | DNS の応答を変える | リージョン間。TTL の分だけ遅れる |
| Global Accelerator | 固定 IP のまま経路を変える | WebSocket、TCP/UDP、DNS のキャッシュを避けたい |
| CloudFront オリジングループ | 失敗したリクエストを再送 | 読み取りの配信の DR |
| ALB 加重ターゲットグループ | 割合で分ける | 同じリージョンでの段階的な移行 |
| S3 マルチリージョンアクセスポイント | 1つの入口からバケットを選ぶ | S3 を2リージョンで使う |
| ARC | 人の操作や AZ 単位で外す | 確実に切り替える、訓練する |

### 使い分け：ログを扱うもの

| もの | 使うとき | 過去の分 |
|---|---|---|
| メトリクスフィルター | 件数を数えてアラームにする | 拾わない |
| サブスクリプションフィルター | 本文をリアルタイムで転送する | 送らない |
| Logs Insights | その場で検索・集計する | 検索できる |
| Contributor Insights | キーごとの上位を出し続ける | 作った後から |
| エクスポートタスク | まとめて S3 へ書き出す | 出せる |
| Athena | S3 にあるログを SQL で調べる | 調べられる |

### 使い分け：設定と秘密の置き場

| もの | 向くもの | 特徴 |
|---|---|---|
| Parameter Store | 設定値、SecureString | 自動ローテーションはない |
| Secrets Manager | パスワードや API キー | 自動ローテーション、リソースポリシー |
| AppConfig | 機能フラグ、動的な設定 | 段階的に配り、アラームで戻す |

### 使い分け：Systems Manager

| 機能 | 役割 |
|---|---|
| Run Command | 1回だけ実行する |
| State Manager | 望む状態を繰り返し保つ |
| Automation | 手順（ランブック）を順に実行する |
| Patch Manager | パッチを調べて当てる |
| メンテナンスウィンドウ | 作業してよい時間帯に実行する |
| Session Manager | ポートを開けずに入る |

### 使い分け：組織に配るもの

| もの | 配るもの | 特徴 |
|---|---|---|
| StackSets | CloudFormation のリソース | 複数アカウント・リージョンに自動デプロイ |
| 組織コンフォーマンスパック | Config ルールと修復 | メンバーが消せない |
| CfCT | テンプレートと SCP | Control Tower の作成・更新に合わせて適用 |
| AFC | 作成時のブループリント | アカウント作成と同時に適用 |
| Service Catalog | 承認済みの製品 | 利用者が自分で起動する |
| Firewall Manager | WAF や SG などのポリシー | 新しいリソースにも自動で適用 |

### 数字と上限：時間

| もの | 数字 |
|---|---|
| Lambda の実行時間 | 最長15分 |
| CodeBuild のビルド | 既定60分、最長36時間 |
| 手動承認のタイムアウト | 既定7日（5分〜60日） |
| Step Functions Express | 最長5分（Standard は最長1年） |
| ARC のゾーンシフト | 最大3日 |
| ECR・CodeArtifact の認証トークン | 12時間 |
| ASG のライフサイクルフック | ハートビートの既定は1時間 |
| Blue/Green で元の環境を残す | 最大48時間 |
| Secrets Manager のローテーション間隔 | 最短4時間 |
| AWS Backup・DataSync の定期実行 | 最短1時間 |
| SnapMirror の間隔 | 最短5分 |

### 数字と上限：保持と期限

| もの | 数字 |
|---|---|
| CloudTrail のイベント履歴 | 90日 |
| SQS のメッセージ保持 | 既定4日、最長14日 |
| SQS の可視性タイムアウト | 最長12時間 |
| Kinesis の保持期間 | 既定24時間、最長365日 |
| RDS の自動バックアップ | 最長35日 |
| ACM の期限接近イベント | 既定45日前から毎日 |
| KMS の自動ローテーション | 既定365日 |

### 数字と上限：台数と性能

| もの | 数字 |
|---|---|
| SQS → Lambda のバッチ | 標準は最大10,000、FIFO は最大10 |
| Kinesis の1シャード | 書き込み 1MB/秒か1,000件/秒、読み取り 2MB/秒 |
| ParallelizationFactor | 最大10 |
| 拡張ファンアウト | コンシューマーごとに 2MB/秒 |
| S3 RTC | 99.99%を15分以内 |
| CloudFront オリジングループ | オリジンは2つ |
| EC2 のメトリクス | 基本は5分、詳細モニタリングは1分 |
| X-Ray の既定のサンプリング | 毎秒1件＋5% |

### ひっかけ：権限と組織

- SCP は管理アカウントに効かない。権限を与えることもできない
- SCP は階層の積。子で Allow しても、親が許していなければ使えない
- 条件キーがないと Bool は一致しない。MFA の強制は BoolIfExists
- AWS マネージドキーはキーポリシーを編集できないので、他アカウントと共有できない
- AMI は RAM で共有できない（起動許可で共有する）
- CreateAccount は管理アカウントでしか呼べない
- 招待したアカウントには OrganizationAccountAccessRole がない
- StackSets のサービスマネージドは、管理アカウントに配らない

### ひっかけ：監視とログ

- メトリクスフィルターとサブスクリプションフィルターは、過去分を拾わない
- Logs Insights の結果にはアラームを作れない
- メモリとディスクの使用率は、CloudWatch エージェントがないと取れない
- 詳細モニタリングは間隔が1分になるだけで、項目は増えない
- CloudTrail のデータイベント（GetObject など）は、有効にしないと残らない
- ドリフト検出は自動では動かない（Config ルールで定期実行する）
- SNS や S3 は、サブスクリプションフィルターの送信先に直接指定できない

### ひっかけ：デプロイ

- AllowTraffic で止まるのは、ヘルスチェックが通らないから（スクリプトは書けない）
- ApplicationStop は前回成功したリビジョンのスクリプトが動く
- CodeDeploy の配り先に S3 はない
- MinimumHealthyHosts の値は、残す台数
- Lambda の $LATEST を指すと、段階的な切り替えができない
- UPDATE_ROLLBACK_FAILED では update-stack できない
- CloudFormation は空でない S3 バケットを消せない
- デプロイグループのアラームは、デプロイしている間だけ効く

### ひっかけ：可用性と DR

- マルチ AZ のスタンバイには接続できない
- リードレプリカは非同期で、昇格しないと書き込めない
- DNS の切り替えは TTL の分だけ遅れる
- S3 のレプリケーションは、設定前のオブジェクトを複製しない（Batch Replication）
- ECR のレプリケーションも、設定後に push した分だけ
- CloudFront のオリジンフェイルオーバーは、POST などの書き込みを切り替えない
- ゾーンシフトは AZ の退避で、リージョン障害には使えない
- ALB は、ターゲットグループ側でだけクロスゾーンを止められる

### Lambda の送信先（Destinations）と DLQ の違い

非同期呼び出しの結果を、次の行き先へ送る設定。DLQ より中身が多く、成功も送れる。

| | Destinations | DLQ |
|---|---|---|
| 送るとき | 成功と失敗 | 失敗だけ |
| 中身 | イベント＋実行結果やエラー | イベントのみ（エラーは属性） |
| 行き先 | SQS、SNS、Lambda、EventBridge など | SQS、SNS |

- SQS をイベントソースにするときは、どちらでもなくキュー側の DLQ を使う

### CloudWatch 複合アラーム

複数のアラームの状態を AND / OR / NOT で組み合わせるアラーム。
- 「エラー率も遅延も悪いときだけ通知」にして、通知の嵐を抑える
- 抑制用のアラームを指定すると、メンテナンス中などはアクションを止められる
- EC2 や Auto Scaling のアクションは付けられない

### IAM Access Analyzer

権限の広げすぎを見つけて、直す手助けをする機能。
- 外部アクセス＝組織やアカウントの外に共有されているリソースを検出する
- 未使用アクセス＝使われていないロール、キー、権限を検出する
- CloudTrail の履歴から必要な分だけのポリシーを生成できる。ポリシーの検証もできる

### Change Calendar / Change Manager / Incident Manager

Systems Manager の、変更と障害対応の機能。
- Change Calendar＝変更してよい期間と禁止期間を決める。Automation や State Manager から確認する
- Change Manager＝変更の申請と承認の流れ。Incident Manager＝呼び出し順（エスカレーション）と対応手順
- Change Manager と Incident Manager は、2025年11月7日から新規の利用ができない

### Elastic Beanstalk のデプロイ方式

更新のしかたで、停止の有無と戻しやすさが変わる。

| 方式 | 動き |
|---|---|
| All at once | 全台同時。速いが停止が出る |
| Rolling | 一部ずつ。更新中は台数が減る |
| Rolling with additional batch | 先に台を足して、台数を保ちながら一部ずつ |
| Immutable | 新しい ASG に作り、通れば入れ替える |
| Traffic splitting | 新しい台に一部の通信を流して評価し、失敗なら戻す |

### .ebextensions

Beanstalk のソースの .ebextensions フォルダに置く設定ファイル（.config）。
- パッケージの導入、ファイルの配置、コマンドの実行などを書ける
- container_commands の leader_only は1台だけで実行する（DB のマイグレーションなど）

### EventBridge Pipes

ソースからターゲットへ、1対1で直接つなぐ仕組み。
- ソースは SQS、Kinesis、DynamoDB Streams、MSK など
- 途中でフィルターと情報の付け足し（Lambda や Step Functions）ができ、中継の Lambda を書かなくてよい

### EventBridge Scheduler

決まった時刻や間隔で、AWS の API を呼ぶ仕組み。
- 1回だけの予約と、cron / rate の繰り返しができ、タイムゾーンを指定できる
- 再試行と DLQ を設定できる

### AWS Resilience Hub

アプリが目標の RTO / RPO を満たせるかを評価するサービス。
- CloudFormation のスタックなどを対象に評価し、改善案やアラーム、テストを提案する
- 評価するだけで、データを複製するものではない

### AWS Elastic Disaster Recovery

サーバーをブロック単位で常時複製して、障害時に復旧用のインスタンスを起動するサービス。
- オンプレ、他のクラウド、別リージョンの EC2 が対象
- ふだんは安い資源で複製だけを持つ。RPO は秒単位、RTO は分単位

### ポイントインタイム復元と Aurora Backtrack

指定した時点の状態に戻す機能。

| 機能 | 戻り方 |
|---|---|
| RDS の PITR | 新しい DB インスタンスになる（自動バックアップが前提） |
| DynamoDB の PITR | 新しいテーブルになる（最大35日） |
| Aurora Backtrack | 同じクラスターを巻き戻す（MySQL 互換だけ、最大72時間、事前に有効化） |

### Route 53 のヘルスチェックの種類

エンドポイントを直接見るほかに、2種類ある。
- 計算済みヘルスチェック＝複数のヘルスチェックを AND / OR や「何個以上」でまとめる
- CloudWatch アラーム連動＝アラームの状態で判定する
- ヘルスチェッカーはプライベート IP に届かないので、VPC 内の監視はアラーム連動を使う

### KMS マルチリージョンキー

同じキー ID と中身を持つキーを、複数のリージョンに置く仕組み。
- あるリージョンで暗号化したデータを、別のリージョンでそのまま復号できる
- 後から普通のキーを変換できないので、最初からマルチリージョンで作る。キーポリシーはリージョンごと

### Secrets Manager のリージョン間複製

シークレットを別のリージョンへ複製する機能。
- プライマリのローテーションは、レプリカにも反映される
- DR ではレプリカを独立したシークレットに昇格できる

### CloudFormation の削除保護と事前検査

事故を防ぐための仕組み。
- 削除保護（termination protection）＝スタックの削除を止める。リソースごとの保護は DeletionPolicy
- cfn-lint はテンプレートの書き方の検査、cdk-nag は CDK の構成をルールで検査する

### CDK Pipelines

CDK アプリをデプロイする CodePipeline を、CDK で定義する部品。
- パイプライン自身の定義の変更も、自分で反映する
- 別アカウントへ配るときは、配り先の bootstrap でパイプラインのアカウントを信頼させる

### ECS Exec

動いているコンテナに入って、コマンドを実行する機能（Fargate でも使える）。
- サービスやタスクで enableExecuteCommand を有効にし、タスクロールに ssmmessages の権限を付ける
- すでに動いているタスクは、入れ替えてから使える

### ECS Service Connect

ECS のサービス同士を、短い名前でつなぐ仕組み。
- ECS が中継のコンテナを足し、再試行と通信のメトリクスが使える
- 名前空間を指定して、同じ名前空間のサービス同士で呼び合う

### Spot の Capacity Rebalancing

中断されそうな兆し（再調整の推奨）が来たら、ASG が先に代わりの台を起動する設定。
- 中断の通知は2分前。それより早く動ける

### Service Quotas のアラーム

使用量が上限に近づいたら知らせる CloudWatch アラーム。
- Service Quotas の画面から、使用率のしきい値を指定して作れる
- 使用量のメトリクスを出すクォータだけが対象

### Amazon Managed Grafana

CloudWatch、Managed Prometheus、X-Ray などをまとめて表示するマネージドな Grafana。
- サインインは IAM Identity Center か SAML

### KMS のインターフェイスエンドポイント（ゲートウェイ型との違い）

VPC の中から、インターネットに出ずに KMS を呼ぶための専用の入口。サブネットに ENI を置く（AWS PrivateLink）。
- プライベート DNS を有効にすれば、コードを変えずに使える。絞るのは ENI のセキュリティグループ（443）とエンドポイントポリシー
- インターフェイス型は多くのサービス向けで有料（時間と通信量）
- ゲートウェイ型は S3 と DynamoDB だけで無料。ルートテーブルに経路を足す方式で、同じリージョン内だけ。オンプレから VPN 越しには使えない

### SetIdentifier とエイリアスの Evaluate Target Health

SetIdentifier は、同じ名前・タイプのレコードを見分けるレコード ID。Evaluate Target Health は、エイリアス先の正常性をそのまま使う設定。
- SetIdentifier は、加重やフェイルオーバーなどのルーティングで必要（シンプルでは使わない）
- true にすると、ALB のターゲットが全滅したときに別のレコードへ切り替わる。別のヘルスチェックは要らない
- 向き先が CloudFront なら true にできない。エイリアスでないレコードは、ヘルスチェックを作って紐づける
