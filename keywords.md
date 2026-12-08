# キーワード

313語

## CodePipeline

### ステージ / アクション

パイプラインはステージの中にアクションを並べる構造。アクションの種類は Source / Build / Test / Deploy / Approval / Invoke の6つ。
- **重要ポイント**:
  - パイプラインは「ステージ＞アクション」の2階層。アクションの種類は Source / Build / Test / Deploy / Approval / Invoke の6つ
  - ステージ内のアクションは runOrder で順番を決め、同じ runOrder なら並列に動く
  - 承認は専用ステージにせず、同じステージ内の Approval アクションにもできる
  - 承認は PutApprovalResult で行うので、IAMで承認できる人を限定できる

### Approval（手動承認）

アクションの種類は Source / Build / Test / Deploy / Approval / Invoke の6つ。手動承認は Approval アクションで、承認されるまでステージが止まる（最長7日）。
- **重要ポイント**:
  - Approval アクションが、承認されるまでそのステージを止める（タイムアウトは最長7日、既定も7日）
  - 承認・却下はコンソールか PutApprovalResult。IAMの codestar-notifications ではなく codepipeline:PutApprovalResult を絞って承認者を限定
  - SNSトピックを指定すると承認依頼が通知され、カスタムデータのURLをメールに入れられる
  - 本番デプロイの直前に置くのが定番

### runOrder

runOrder＝同じステージ内のアクションの順番（小さい順、同じ番号は並列、前の番号が全部成功してから次へ）。1ステージにまとめるなら runOrder 1・2・3、ステージを分けるなら不要。
- **重要ポイント**:
  - 同じステージ内のアクションの実行順。小さい番号から実行し、同じ番号は並列
  - 前の番号のアクションが全部成功してから次の番号へ進む
  - 「作成→承認→実行」を1ステージにまとめるなら runOrder 1・2・3。ステージを分ければ runOrder は不要

### 変更セット（CHANGE_SET_REPLACE / EXECUTE）

CHANGE_SET_REPLACE＝変更セット作成、CHANGE_SET_EXECUTE＝実行、CREATE_UPDATE、DELETE_ONLY）で動きを切り替える。
- **重要ポイント**:
  - CloudFormation は Deploy 種類のアクション。モードで動きを切り替える
  - CHANGE_SET_REPLACE＝変更セット作成、CHANGE_SET_EXECUTE＝実行、CREATE_UPDATE＝直接作成/更新、DELETE_ONLY＝削除
  - 1アクションは1モードだけ。承認を挟むなら「作成→手動承認→実行」の3アクション
  - CloudFormation へ渡すロールは iam:PassRole が必要

### PutJobSuccessResult / PutJobFailureResult

CodePipeline の API。Lambda の Invoke アクションやカスタムアクションのジョブワーカーが呼び、独自の成否をパイプラインに返す。FIS の StartExperiment は非同期ですぐ返るので、呼ぶだけの CodeBuild や Step Functions はすぐ成功で終わってしまう。Lambda なら状態を確認し、継続トークンで呼び直してもらえる
- **重要ポイント**:
  - ジョブワーカー（Lambda の Invoke アクションやカスタムアクション）が、独自処理の成否をパイプラインに返す API
  - FIS の StartExperiment は非同期ですぐ返るので、呼ぶだけの CodeBuild や Step Functions はすぐ成功で終わってしまう
  - Lambda なら実験の状態を確認し、継続トークンを付けて返せば、パイプラインが後で同じ Lambda を呼び直してくれる

### 継続トークン

StartExperiment は非同期なので、状態を確認し、実行中は継続トークン付きで PutJobSuccessResult を返す。
- **重要ポイント**:
  - PutJobSuccessResult に継続トークン（continuationToken）を付けると、そのジョブは「まだ実行中」のまま
  - CodePipeline が時間をおいて同じワーカーを呼び直し、トークンを渡してくる
  - 非同期の処理（FIS の実験など）の完了を待ってから、成功か失敗を返すのに使う

### サービスロール / iam:PassRole

CodePipeline のサービスロール＝アーティファクトストア S3 の読み書き（必須）、CMK なら KMS の Decrypt/GenerateDataKey、各アクションの起動権限（codebuild:StartBuild/BatchGetBuilds、codedeploy:CreateDeployment など、cloudformation の変更セット操作と iam:PassRole、ecs:UpdateService、lambda:InvokeFunction）、ソース取得（CodeCommit や codestar-connections:UseConnection）、クロスアカウントの sts:AssumeRole。
- **重要ポイント**:
  - アーティファクトストア S3 の読み書きは必須。CMK なら KMS の Decrypt / GenerateDataKey
  - 各アクションの起動権限（codebuild:StartBuild / BatchGetBuilds、codedeploy:CreateDeployment、cloudformation の変更セット操作、ecs:UpdateService、lambda:InvokeFunction）
  - CloudFormation にロールを渡すなら iam:PassRole、クロスアカウントなら sts:AssumeRole
  - ソース取得（CodeCommit、codestar-connections:UseConnection）

## CodeBuild / CodeCommit

### buildspec

トップレベルのセクションは version / env / phases / reports / artifacts / cache。install / pre_build / build / post_build は phases の中に書く。
- **重要ポイント**:
  - トップレベルのセクションは version / env / phases / reports / artifacts / cache（ほかに batch、proxy など）
  - install / pre_build / build / post_build は phases の中に書く
  - env には variables / parameter-store / secrets-manager を書ける
  - phases には commands のほか finally（成否に関係なく実行）も書ける

### artifacts / reports

GitHub は CodeBuild の Webhook とフィルターグループ（PULL_REQUEST_CREATED / PULL_REQUEST_UPDATED / PUSH など）で起動。
- **重要ポイント**:
  - artifacts＝任意のファイルを中身を見ずに S3 へ置く（HTML も可）
  - reports＝JUnit / JaCoCo / Cobertura など決まった形式のテストレポートを解析し、ケース別の合否やカバレッジの推移をコンソールに表示
  - 「テスト結果を可視化」なら reports、「成果物を保存」なら artifacts

### Webhook / フィルターグループ

GitHub は CodeBuild の Webhook とフィルターグループ（PULL_REQUEST_CREATED / PULL_REQUEST_UPDATED / PUSH など）で起動。
- **重要ポイント**:
  - GitHub は CodeBuild の Webhook でビルドを起動する（CodeCommit は EventBridge）
  - フィルターグループで PULL_REQUEST_CREATED / PULL_REQUEST_UPDATED / PULL_REQUEST_MERGED / PUSH などのイベントやブランチを絞る
  - フィルターグループは複数作れ、どれか1つに一致すれば起動

### ビルドステータスのレポート

GitHub は CodeBuild の Webhook とフィルターグループ（PULL_REQUEST_CREATED / PULL_REQUEST_UPDATED / PUSH など）で起動。
- **重要ポイント**:
  - CodeBuild の「ビルドステータスをソースプロバイダーに報告」をオンにすると、ビルドの成否が GitHub / Bitbucket のコミットや PR に表示される
  - PR をマージする前にビルド結果を確認させたいときの決め手
  - Webhook と組み合わせると、PR ごとにビルドを走らせて結果を PR に出せる

### カスタムDockerイメージ

- **重要ポイント**:
  - CodeBuild は既定のマネージドイメージのほか、カスタム Docker イメージをビルド環境に使える
  - カスタムイメージは ECR か Docker Hub から取る（ECR ならリポジトリポリシーで CodeBuild のサービスロールに pull を許可）
  - ビルドのたびに依存ツールを install する時間を減らし、環境を固定できる

### 特権モード（privilegedMode）

特権モード（privilegedMode）をオンにすると可能になる。
- **重要ポイント**:
  - ビルド自体がコンテナ内で動くので、その中で docker build するには Docker デーモンが必要 → 特権モード（privilegedMode）をオン
  - Windows 環境と Lambda コンピュートでは使えない
  - ECR の認証エラーは解決しない（認証は aws ecr get-login-password と docker login）

### ローカルキャッシュ（LOCAL_SOURCE / DOCKER_LAYER / CUSTOM）

LOCAL_SOURCE_CACHE / LOCAL_DOCKER_LAYER_CACHE（特権モード） / LOCAL_CUSTOM_CACHE。vs S3キャッシュ（保存料・転送）、vs レジストリキャッシュ（ECRからpull、--cache-from、ECR保存料）
- **まぎらわしいもの**: vs S3キャッシュ（保存料・転送）、vs レジストリキャッシュ（ECRからpull、--cache-from、ECR保存料）
- **重要ポイント**:
  - ローカルキャッシュはビルドホスト上に置く。LOCAL_SOURCE_CACHE（Git ソース）/ LOCAL_DOCKER_LAYER_CACHE（Docker レイヤー、特権モード必須）/ LOCAL_CUSTOM_CACHE（paths のディレクトリ）
  - S3 キャッシュは S3 に置くので、ビルドホストが変わっても使える（保存料・転送あり）
  - レジストリキャッシュは ECR に置いたイメージを --cache-from で使う
  - 「キャッシュの保存料を増やしたくない」ならローカルキャッシュ

### CodeCommitトリガー / 通知ルール

CodeCommit のトリガー＝プッシュ・ブランチ/タグ操作のみ、送信先は SNS と Lambda。通知ルール＝人への通知用、送信先は SNS と Chatbot。
- **重要ポイント**:
  - CodeCommit のトリガー＝リポジトリのプッシュやブランチ作成などのイベントで、送信先は SNS と Lambda
  - 通知ルール＝人への通知用で、送信先は SNS と Chatbot
  - EventBridge＝PR の状態変化まで取れ、CodeBuild を直接ターゲットにできる

### pullRequestCreated / referenceUpdated

referenceCreated/referenceUpdated/referenceDeleted）に分かれる。
- **重要ポイント**:
  - CodeCommit の EventBridge イベントは detail-type が2種類：「CodeCommit Pull Request State Change」と「CodeCommit Repository State Change」
  - Repository State Change の detail.event は referenceCreated / referenceUpdated / referenceDeleted（ブランチ・タグ）
  - Pull Request State Change の detail.event は pullRequestCreated / pullRequestSourceBranchUpdated / pullRequestStatusChanged / pullRequestMergeStatusUpdated

## CodeDeploy / SAM / CDK

### describe-stacks の ParentId / RootId / StackStatusReason（ネストスタックの原因調査）

ParentIdで子を特定→StackStatusReason、必要なら子IDでdescribe-stack-events
- **重要ポイント**:
  - ネストスタックの失敗原因は子スタックに残る
  - 親で describe-stacks → 子スタックの ParentId / RootId を見て子を特定
  - 子の StackStatusReason を確認し、必要なら子スタックで describe-stack-events

### continue-update-rollback / ResourcesToSkip

UPDATE_ROLLBACK_FAILEDから復旧。直せないリソースはスキップ
- **重要ポイント**:
  - UPDATE_ROLLBACK_FAILED のときに使う API。スタックを UPDATE_ROLLBACK_COMPLETE に戻す
  - 直せないリソースは ResourcesToSkip に論理 ID で指定（ネストは「子スタックの論理ID.リソースの論理ID」）
  - スキップしたリソースはテンプレートとずれるので、あとでドリフトを確認

### アプリケーション / デプロイグループ

アプリケーション＝何を配るか（プラットフォームを EC2/オンプレ・ECS・Lambda から1つ選ぶ）。デプロイグループ＝どこへ・どう配るか（対象の ASG やタグ、ALB のターゲットグループ、デプロイ設定 OneAtATime など、インプレース/Blue-Green、アラームと自動ロールバック）。
- **重要ポイント**:
  - アプリケーション＝何を配るか。プラットフォーム（EC2/オンプレ、ECS、Lambda）を1つ選ぶ
  - デプロイグループ＝どこへ・どう配るか（タグや ASG、ALB のターゲットグループ、デプロイ設定、インプレース/Blue-Green、アラームと自動ロールバック、サービスロール）
  - フリート＝同じ役割のサーバー群。フリートごとにデプロイグループを作る

### CodeDeployエージェント

EC2/オンプレのデプロイは、各インスタンスの CodeDeploy エージェントが S3 からリビジョンを取得してフックを実行する。Auto Scaling で増えた台は起動テンプレートの AMI から作られるので、AMI にエージェントを入れておけば新しい台も最初からデプロイ対象になる。
- **重要ポイント**:
  - EC2/オンプレでは、各インスタンスの CodeDeploy エージェントが S3（または GitHub）からリビジョンを取り、フックを実行する
  - ASG で増えた台も対象にするには、起動テンプレートの AMI にエージェントを入れておく
  - S3 から取る権限はインスタンスプロファイルに付ける（取りに行くのは EC2 自身）
  - ECS / Lambda のデプロイにはエージェントは不要

### appspec / フック / ValidateService

フックはデプロイ中の決まったタイミング（BeforeInstall、ApplicationStart、ValidateServiceなど）でスクリプトを動かす場所。ValidateServiceが失敗すると配布失敗になり、自動ロールバックが発動する。
- **重要ポイント**:
  - appspec はリビジョンのルートに置く。フックは決まったタイミング（ApplicationStop、BeforeInstall、AfterInstall、ApplicationStart、ValidateService など）でスクリプトを動かす場所
  - ValidateService が失敗するとデプロイ失敗になり、自動ロールバックが発動する
  - EC2/オンプレのフックはスクリプト、ECS/Lambda のフックは Lambda 関数

### Blue/Green / Canary / Linear

- **重要ポイント**:
  - Blue/Green＝新環境を別に用意し、トラフィックを切り替える
  - Canary＝最初に一部だけ新版へ流し、問題なければ残りを切り替える（例 Canary10Percent5Minutes）
  - Linear＝一定間隔で同じ割合ずつ新版へ移す（例 Linear10PercentEvery1Minute）
  - AllAtOnce＝一気に切り替える
  - Lambda と ECS はトラフィックの割合で移し、EC2/オンプレの Blue/Green はインスタンスを入れ替える

### taskdef.json / imagedefinitions.json

appspec.yaml と taskdef.json が必要。ローリング更新なら標準の Amazon ECS アクションと imagedefinitions.json を使う（CodeDeploy は不要）
- **重要ポイント**:
  - CodeDeploy で ECS の Blue/Green をするなら、appspec.yaml（TaskDefinition と LoadBalancerInfo）と taskdef.json が必要
  - ECS のローリング更新なら、CodePipeline の標準 Amazon ECS デプロイアクションと imagedefinitions.json（コンテナ名とイメージ URI）で足り、CodeDeploy は不要
  - CodeDeploy の ECS デプロイでは、appspec の Resources に置き換え用タスク定義の場所を書き、Hooks に検証用の Lambda を書く

### AutoPublishAlias / DeploymentPreference

AutoPublishAlias＝デプロイごとに Lambda の新バージョンを発行し、エイリアスを自動で向け直す（段階移行の前提）。DeploymentPreference＝エイリアスの切り替え方。
- **重要ポイント**:
  - AutoPublishAlias＝デプロイごとに Lambda の新バージョンを発行し、エイリアスを自動で向け直す（段階移行の前提）
  - DeploymentPreference＝エイリアスの切り替え方。Type（Canary / Linear / AllAtOnce）、Alarms、Hooks（PreTraffic / PostTraffic）
  - 裏で CodeDeploy のアプリケーションとデプロイグループが自動で作られる

### エイリアスの加重（Lambda）

本番は公開したイミュータブルなバージョンをエイリアスで指す（$LATESTは上書きされるので使わない）。加重は、同じエイリアスが新旧2つのバージョンを指し、90%と10%のように割合で流すこと。
- **重要ポイント**:
  - バージョンは発行すると変わらない（イミュータブル）。$LATEST は上書きされるので本番では使わない
  - エイリアスはバージョンを指す名前。加重エイリアスは新旧2つのバージョンを指し、90%:10% のように割合で振り分ける
  - CodeDeploy（SAM の DeploymentPreference）で割合を自動で動かし、アラームで自動ロールバックできる

### CDK assertions / Aspects

assertions は CDK の単体テスト用モジュール。
- **重要ポイント**:
  - assertions＝CDK アプリを synth したテンプレートを単体テストするモジュール（Template.fromStack、hasResourceProperties など）
  - Aspects＝synth 時にコンストラクトツリーを全部たどって、検査や変更（タグ付けなど）をする仕組み
  - Aspects でエラー注釈を付けると synth が失敗し、デプロイ前に止められる
  - デプロイ後のコンソール変更は Config ルール＋自動修復で直す

### FIS

FIS には専用アクションがないので、Lambda の Invoke アクションを使う。
- **重要ポイント**:
  - AWS FIS は障害注入の実験サービス。CodePipeline には FIS 専用のアクションがない
  - パイプラインから呼ぶなら Lambda の Invoke アクション（または Step Functions）を使う
  - StartExperiment は非同期なので、完了を待つなら継続トークン付きで返す Lambda にする
  - 実験テンプレートで停止条件（CloudWatch アラーム）を付けて、影響が大きくなったら自動で止められる

### Synthetics カナリア

CloudWatch Synthetics の外形監視。
- **重要ポイント**:
  - CloudWatch Synthetics のカナリアは、ログインなど本物の API 呼び出しを定期実行する監視スクリプト（Node.js / Python）
  - 外形監視なので、応答の中身の異常にも気づける
  - デプロイ後の検証アクションとして Invoke（Lambda）や CodeBuild から実行する
  - CodeDeploy の Canary デプロイ（トラフィックを段階的に移す仕組み）とは別物

## ECR / CodeArtifact / Image Builder

### imageCountMoreThan（最新N個超で削除）

最新N個超で削除 / push後N日で削除。
- **重要ポイント**:
  - ECR ライフサイクルポリシーの countType。countNumber で指定した数を超えた古いイメージが期限切れになる
  - tagStatus（tagged / untagged / any）で対象を絞る。tagged なら tagPrefixList か tagPatternList が必要
  - countUnit は使わない（sinceImagePushed のときだけ days を指定する）

### sinceImagePushed（push後N日で削除）

最新N個超で削除 / push後N日で削除。
- **重要ポイント**:
  - countType が sinceImagePushed のとき、countUnit は days で、push から指定日数を過ぎたイメージが期限切れになる
  - 「最新N個を残す」は imageCountMoreThan、「N日たったら消す」は sinceImagePushed
  - tagStatus（tagged / untagged / any）で対象を絞れる。タグなしイメージだけ期限切れにする、といった使い方ができる

### ライフサイクルポリシー（tagPrefixList / imageCountMoreThan / sinceImagePushed / rulePriority）

保持世代数 / sinceImagePushed: push後の日数 / rulePriority: 小さい順に評価
- **重要ポイント**:
  - ルールは rulePriority の小さい順に評価される。1つのルールに countType は1つ
  - tagStatus＝tagged / untagged / any。tagged は tagPrefixList または tagPatternList で絞る
  - アクションは expire のみ。まず期限切れにして、そのあと削除される
  - 期限切れの予定は GetLifecyclePolicyPreview で事前に確認できる

### クロスリージョンレプリケーション

設定後に push されたイメージだけが複製される。既存イメージは pull → タグ付け直し → push で一度だけ手動コピーする。プルスルーキャッシュは外部レジストリ（ECR Public、Docker Hub など）向けで、上流が障害中だと取得できない
- **重要ポイント**:
  - プライベートレジストリのレプリケーション設定で、リージョンやアカウントをまたいで複製する
  - 設定した後に push されたイメージだけが複製される。既存イメージは pull → タグ付け直し → push で手動コピー
  - プルスルーキャッシュは外部レジストリ（ECR Public、Docker Hub など）向けで、上流が障害中だと取れないので DR には向かない

### プルスルーキャッシュ

Docker Hub や ECR Public を上流に登録し、ECR が自動で取り込む。上流と通信するのは ECR 自身なので、VPC に外への経路は不要。
- **重要ポイント**:
  - 上流レジストリ（ECR Public、Docker Hub、Quay、GitHub Container Registry など）を登録し、初回 pull のときに ECR が自分のリポジトリへ取り込む
  - 上流と通信するのは ECR 自身なので、閉じた VPC のクライアントに外への経路は不要
  - 上流が落ちると未キャッシュ分は取れない。DR はクロスリージョンレプリケーション
  - Docker Hub など認証が要る上流は Secrets Manager のシークレットが必要

### ecr.api / ecr.dkr / S3ゲートウェイエンドポイント

ecr.api（認証トークンなどの API）、ecr.dkr（Docker の pull）、S3 ゲートウェイエンドポイント（レイヤー本体は S3 にある）。
- **重要ポイント**:
  - 閉じた VPC から ECR のイメージを pull するには3つのエンドポイントが必要
  - com.amazonaws.region.ecr.api（認証トークンなど）、com.amazonaws.region.ecr.dkr（Docker の pull / push）
  - イメージレイヤーの本体は S3 にあるので、S3 ゲートウェイエンドポイントも必要

### タスク実行ロール / タスクロール

- **重要ポイント**:
  - タスク実行ロール＝ECS エージェントが使うロール。ECR からの pull、CloudWatch Logs への送信、Secrets Manager / Parameter Store の値の取得
  - タスクロール＝コンテナの中のアプリが使うロール（S3 や DynamoDB へのアクセスなど）
  - イメージを取れない・ログが出ない → 実行ロール、アプリが AWS API を呼べない → タスクロール

### 外部接続 / アップストリーム

無いパッケージを公開レジストリから自動取得し永続保存
- **重要ポイント**:
  - CodeArtifact の外部接続＝リポジトリを npmjs や PyPI などの公開レジストリにつなぐ設定（1リポジトリに1つ）
  - アップストリーム＝別の CodeArtifact リポジトリをつなぐ設定。上流から取ったパッケージは自分のリポジトリに保存される
  - 上流のアップストリームまでたどるので、外部接続は末端の1か所でよい

### CodeArtifactドメイン / ドメインポリシー

ドメイン＝リポジトリをまとめる箱。
- **重要ポイント**:
  - ドメイン＝リポジトリをまとめる箱。同じドメイン内のリポジトリはパッケージとアセットを共有し、保存は重複しない
  - ドメインは KMS キーで暗号化される（既定は AWS マネージドキー）
  - ドメインのリソースポリシーで、他アカウントにドメイン内リポジトリの利用を許可できる（組織IDでの条件も可）

### aws:PrincipalOrgID

- **重要ポイント**:
  - リクエスト元のプリンシパルが属する AWS Organizations の組織 ID を表す条件キー
  - リソースポリシーで組織内の全アカウントをまとめて許可するのに使う（アカウント ID を並べなくてよい）
  - 仲間：aws:PrincipalOrgPaths（OU のパス）、aws:ResourceOrgID

### Published / Unlisted / Archived / Disposed

Unlisted：一覧に出ないだけで、バージョンを指定すれば取れる。Archived：ダウンロードを拒否するが、アセットは残り、Published に戻せる。Disposed：アセットを消す。
- **重要ポイント**:
  - Published：通常の状態。一覧に出て、ダウンロードできる
  - Unlisted：一覧に出ないだけで、バージョンを指定すれば取れる（依存として解決もされる）
  - Archived：ダウンロードを拒否するが、アセットは残り、Published に戻せる
  - Disposed：アセットを消して一覧情報だけ残す。元に戻せない

### オリジン制御

パッケージ名ごとに publish（社内から公開）と upstream（外部から取り込み）を別々に ALLOW/BLOCK できる。依存関係の混同（dependency confusion）攻撃の対策になる。
- **重要ポイント**:
  - パッケージごとに publish（社内からの公開）と upstream（外部・上流からの取り込み）を別々に ALLOW / BLOCK できる
  - 社内パッケージは upstream を BLOCK すれば、公開レジストリの同名パッケージを取り込まない
  - 依存関係の混同（dependency confusion）攻撃の対策

### IAM Roles Anywhere

Roles AnywhereはCRLを取り込んで1台だけ失効できる
- **重要ポイント**:
  - オンプレなどのサーバーが、X.509 証明書で IAM ロールの一時認証情報を取る仕組み
  - 信頼アンカーに社内 CA（または ACM Private CA）を登録し、プロファイルでロールを指定する
  - CRL を取り込んで、特定の証明書だけ失効できる

### CA（認証局）

Roles Anywhereでは社内CAを信頼アンカーにする
- **重要ポイント**:
  - 証明書を発行し、「この証明書は本物」と保証する機関
  - IAM Roles Anywhere では、社内 CA や ACM Private CA を信頼アンカーとして登録する
  - ACM Private CA はプライベート証明書を発行できるが、ACM のパブリック証明書とは別

### CRL（証明書失効リスト）

Roles AnywhereはCRLを取り込んで1台だけ失効できる
- **重要ポイント**:
  - CRL（証明書失効リスト）＝CA が失効させた証明書の一覧をまとめて配る方式
  - IAM Roles Anywhere は CRL をインポートでき、失効した証明書からの認証を拒否できる
  - 1台だけ止めたいときは CRL に載せる

### OCSP（失効をその都度問い合わせ）

証明書が失効しているかを、その都度CAに問い合わせる方式
- **重要ポイント**:
  - OCSP は、証明書が失効しているかを接続のたびに問い合わせる方式
  - CRL は一覧をまとめて配るので、更新の間隔ぶん反映が遅れることがある
  - IAM Roles Anywhere の失効は CRL のインポートで行う

### aud / sub（OIDCトークンの条件キー）

OIDC IDトークンのクレーム。aud=クライアント（トークン使い回し防止）、sub=ユーザー。
- **重要ポイント**:
  - OIDC ID トークンのクレーム。aud＝そのトークンの対象（クライアント ID）、sub＝ユーザーや主体
  - 信頼ポリシーの条件で、IdP のドメイン名を前に付けたキー（例 token.actions.githubusercontent.com:sub）を使う
  - aud で「自分向けのトークンか」を確かめ、sub でリポジトリやブランチを絞る（GitHub Actions の OIDC など）

### AssumeRoleWithWebIdentity

- **重要ポイント**:
  - 外部の OIDC IdP（GitHub Actions など）の ID トークンを渡して、IAM ロールの一時認証情報を取る STS の API
  - 長期アクセスキーを GitHub などに置かずに済む
  - IAM の ID プロバイダー登録と、信頼ポリシーの条件（aud / sub）で呼び出し元を絞る

### Image Builder / Parameter Store

AMI工場。レシピ（ベースAMI＋コンポーネント）、インフラ設定（ビルド環境）、ディストリビューション設定（OU/アカウント共有・起動テンプレート更新・SSMパラメータ書き込み）、パイプライン（cron or 依存更新時）。ゴールデンAMIの定期パッチ＆組織配布の定番
- **重要ポイント**:
  - AMI を作る工場。レシピ（ベース AMI＋コンポーネント）、インフラストラクチャ設定（ビルド環境）、ディストリビューション設定（他リージョン・アカウント・OU への共有、起動テンプレート更新、SSM パラメータへの AMI ID 書き込み）
  - パイプラインは cron スケジュールか、依存（ベース AMI など）の更新時に実行
  - ゴールデン AMI の定期パッチと組織への配布の定番

## 高可用性・DR

### 加重ルーティング / TTL

加重ルーティングで重み0はふだん返さない。
- **重要ポイント**:
  - 加重ルーティング＝同じ名前・種類のレコードに重みを付けて、割合で振り分ける
  - 重み 0 はふだん返さないが、重み 0 より大きいレコードが全部異常なときだけ候補になる
  - TTL が長いと切り替えが遅れる。ALB の加重ターゲットグループは TTL を待たずにすぐ切り替わる

### オリジングループ

指定ステータス/タイムアウトでセカンダリへ同じリクエストを再送。DNS不要、オリジン2つまで
- **重要ポイント**:
  - CloudFront のオリジングループは、プライマリとセカンダリの2つのオリジンを持つ
  - プライマリが指定したステータスコード（500、502、503、504 など）やタイムアウトを返すと、同じリクエストをセカンダリへ送り直す
  - DNS の切り替えが不要で、リクエスト単位で切り替わる。優先順位で選ぶのでレイテンシーでの振り分けはしない

### Origin Shield

- **重要ポイント**:
  - Origin Shield は CloudFront のエッジとオリジンの間に置く追加のキャッシュ層
  - 複数のエッジロケーションからのリクエストをまとめてオリジンへ行くので、オリジンへの負荷とコストを減らせる
  - オリジンに近いリージョンを選ぶ。オリジンフェイルオーバー（オリジングループ）とは目的が違う

### マルチリージョンアクセスポイント

- **重要ポイント**:
  - S3 マルチリージョンアクセスポイントは、複数リージョンのバケットを1つのグローバルエンドポイントで扱う
  - AWS のグローバルネットワークを使い、いちばん近い（レイテンシーの低い）バケットへ振り分ける
  - フェイルオーバーコントロールで、リージョン単位にアクティブ / パッシブを切り替えられる
  - バケット間の同期はクロスリージョンレプリケーション（双方向）で行う

### S3 RTC / 双方向レプリケーション

- **重要ポイント**:
  - S3 RTC（レプリケーション時間制御）＝オブジェクトの99.99%を15分以内に複製すると SLA で保証する
  - RTC を有効にするとレプリケーションのメトリクスとイベントも有効になる
  - 双方向レプリケーション＝2つのバケットで相互に複製する。マルチリージョンアクセスポイントと組み合わせる

### Batch Replication

- **重要ポイント**:
  - S3 バッチレプリケーションは、レプリケーション設定より前にあった既存オブジェクトや、複製に失敗したオブジェクトを複製するジョブ
  - 通常のレプリケーションは設定後の新しいオブジェクトだけが対象
  - 完了レポートで結果を確認できる

### DynamoDB グローバルテーブル

Kinesis/DynamoDB Streamsでバッチ失敗時に半分ずつ分割して再試行し、不正レコードだけをDLQへ。
- **重要ポイント**:
  - DynamoDB グローバルテーブルは、複数リージョンにまたがるフルマネージドのマルチアクティブなテーブル
  - どのリージョンでも読み書きでき、変更は他のリージョンへ自動で複製される
  - 同じ項目を複数リージョンで同時に更新すると、最後の書き込みが勝つ

### ARCゾーンシフト / ゾーンオートシフト

ALBは「ゾーンシフトの統合」を有効化）。自動化はゾーンオートシフト
- **重要ポイント**:
  - ゾーンシフト＝障害のある1つの AZ からトラフィックを手動で外す Route 53 ARC の機能
  - ゾーンオートシフト＝AWS が AZ の障害を検知すると、自動でその AZ からトラフィックを外す
  - 一時的な措置で、最大3日で自動的に失効する

### ゾーンシフトの前提 / 統合

対応リソース（ALB/NLB/ASG/EKS等。ALBは「ゾーンシフトの統合」を有効化）。複数AZで稼働し、残りのAZに外したAZ分の余裕容量があること。（推奨・必須ではない）ALBはターゲットグループでクロスゾーンをオフにしておくと、障害AZのターゲットへの送信も止まる。オンのままだと健全AZのノードが障害AZのターゲットへ送り続ける。一時的（最大3日で自動失効）。自動化はゾーンオートシフト
- **重要ポイント**:
  - 対応リソースは ALB、NLB、ASG、EKS など。ALB は「ゾーンシフトの統合」を有効にする必要がある
  - 複数 AZ で動いていて、残りの AZ に外した AZ ぶんの余裕容量があることが前提（推奨）
  - ALB はターゲットグループのクロスゾーン負荷分散をオフにしておくと、障害 AZ のターゲットへの送信も止まる

### ARCルーティングコントロール

Route 53 ARCの手動On/Offスイッチ。
- **重要ポイント**:
  - ARC のルーティングコントロールは、クラスターの5つのエンドポイントで管理される手動の On / Off スイッチ
  - Route 53 のヘルスチェックと組み合わせて、リージョンやセル単位でトラフィックを切り替える
  - ヘルスチェックの自動判定ではなく、人が明示的に切り替えるのが特徴

### アサーションルール

アサーションルール＝対象コントロール自身の状態を条件に（例: 最低1つOn）→全断防止。
- **重要ポイント**:
  - セーフティールールの一種。対象のコントロール自身の状態を条件にする
  - 例：「最低1つのコントロールが On であること」→ 全部 Off にして全断するのを防ぐ
  - ゲーティングルール＝別の門番コントロールの状態で、変更できるかを決める

### ゲーティングルール

ゲーティングルール＝別の門番コントロールの状態で変更可否を決める
- **重要ポイント**:
  - セーフティールールの一種。別の門番（ゲーティング）コントロールの状態によって、対象コントロールを変更できるかを決める
  - 例：門番が Off のときだけ、対象を切り替えられる
  - アサーションルール＝対象コントロール自身の状態（最低1つ On など）を条件にする

### クロスゾーン負荷分散（既定：ALB有効／NLB無効）

ON: 各AZのALBノードが他AZのターゲットにも配る（均等化）。ALBはLB側で常にON、TG属性 load_balancing.cross_zone.enabled=false でのみOFF可。
- **重要ポイント**:
  - クロスゾーン負荷分散がオンだと、各 AZ の LB ノードが他の AZ のターゲットにも配る
  - ALB は常にオン。ターゲットグループ属性 load_balancing.cross_zone.enabled=false でだけオフにできる
  - NLB と GWLB は既定でオフ

### load_balancing.cross_zone.enabled

止められるのはターゲットグループ属性 load_balancing.cross_zone.enabled（true/false/use_load_balancer_configuration＝継承＝ALBでは実質有効）。
- **重要ポイント**:
  - ターゲットグループ属性。値は true / false / use_load_balancer_configuration（LB の設定を引き継ぐ）
  - ALB でクロスゾーンを止められるのはこの属性だけ
  - ゾーンシフトと組み合わせるとき、オフにしておくと障害 AZ のターゲットへ送らない

### ターゲットグループ属性

止められるのはターゲットグループ属性 load_balancing.cross_zone.enabled（true/false/use_load_balancer_configuration＝継承＝ALBでは実質有効）。ターゲットグループ属性＝ヘルスチェック・スティッキー・登録解除の遅延などTG単位の設定
- **重要ポイント**:
  - ターゲットグループ単位の設定。ヘルスチェック、スティッキー、登録解除の遅延（deregistration_delay）、クロスゾーン負荷分散など
  - LB 単位の属性（アクセスログ、削除保護など）とは置き場所が違う
  - ゾーンシフトと組み合わせるとき、クロスゾーンをオフにしておくと障害 AZ のターゲットへ送らなくなる

### スティッキーセッション（ALB＝Cookie／NLB＝送信元IP）

ALBがCookieで同じユーザーを同じインスタンスへ。
- **重要ポイント**:
  - 同じクライアントを同じターゲットへ振り続ける機能。ターゲットグループで有効にする
  - ALB は Cookie（LB が作る AWSALB、またはアプリが作る Cookie）で判断
  - NLB は送信元 IP で判断
  - セッション情報を外に出す（ElastiCache など）と、スティッキーに頼らなくてよい

### ElastiCache for Redis（セッション外出し）/ Memcached

- **重要ポイント**:
  - セッション情報をインスタンスの外に置くと、どのインスタンスでも処理でき、スケールインや障害でログアウトしない
  - Redis はレプリケーション・永続化・フェイルオーバーがあり、ElastiCache Serverless もある
  - Memcached はマルチスレッドで単純なキャッシュ向け。永続化やレプリケーションはない

### Global Accelerator（Anycast静的IP）

Aurora Global DBのRPO上限（秒）。
- **重要ポイント**:
  - AWS のグローバルネットワークを使うネットワーク層のサービス。Anycast の静的 IP アドレスを2つ提供する
  - クライアントに近いエッジから AWS の網に入り、エンドポイント（ALB、NLB、EC2、Elastic IP）へ転送する
  - エンドポイントグループのトラフィックダイヤルやヘルスチェックで、リージョン間の切り替えができる
  - CloudFront は HTTP のキャッシュ向け、Global Accelerator は TCP/UDP 全般で静的 IP が要るとき

### API Gateway エッジ最適化 / リージョナルエンドポイント

Private CAでクライアント証明書を発行し、CAのルート証明書をS3のトラストストアに置いてカスタムドメインで指定する。ステージのクライアント証明書は、API Gatewayがバックエンドに自分を証明するもので方向が逆。
- **重要ポイント**:
  - エッジ最適化＝CloudFront のエッジ経由で受ける。世界中のクライアント向け
  - リージョナル＝そのリージョンで直接受ける。同じリージョンのクライアントや、前段に自分の CloudFront を置くとき
  - プライベート＝VPC エンドポイント経由だけ
  - カスタムドメインの証明書は、エッジ最適化なら us-east-1 の ACM、リージョナルなら同じリージョンの ACM

### パイロットライト

DB層だけ継続複製（クロスリージョンリードレプリカ）、アプリ層は最小台数で待機。障害時: レプリカ昇格→ASG希望容量アップ→Route 53フェイルオーバー＋HC。バックアップ復元（B）はRPO大、Global DatabaseはAurora限定、加重/レイテンシーは障害切替の仕組みではない
- **重要ポイント**:
  - DB 層だけ継続して複製（クロスリージョンリードレプリカ）、アプリ層は最小構成で待機する DR 戦略
  - 障害時：レプリカを昇格 → ASG の希望容量を増やす → Route 53 のフェイルオーバーで切り替える
  - バックアップ＆リストアは RPO/RTO が大きい。ウォームスタンバイはアプリも縮小して動かす。マルチサイトは両方が本番

### RTO / RPO

覚え方: T=Time（時間）、P=Point（時点）
- **重要ポイント**:
  - RTO＝復旧までにかかってよい時間（T＝Time）
  - RPO＝どこまで前のデータに戻ってよいか、失ってよいデータ量（P＝Point）
  - DR 戦略は、バックアップ＆リストア → パイロットライト → ウォームスタンバイ → マルチサイトの順に RTO/RPO が小さくなり、コストが上がる

### クロスリージョンリードレプリカ

DB層だけ継続複製（クロスリージョンリードレプリカ）、アプリ層は最小台数で待機。
- **重要ポイント**:
  - 別リージョンに読み取り専用の複製を置き、非同期で複製する
  - DR では障害時に昇格して書き込み可能にする（昇格すると複製は止まる）
  - パイロットライトの「DB 層だけ継続複製」の部分にあたる

### RDS Proxy（読み取り専用エンドポイント）

接続プール。Lambda同VPC。既定EPは常にライター行き → 読み取り専用EPでリーダーへ。リーダーEP直結はプーリング無効。コード側でもハンドラー外で接続を作り再利用
- **重要ポイント**:
  - RDS Proxy は接続をプールして使い回し、Lambda などからの大量接続をさばく
  - 既定のエンドポイントは常にライターへ行く。読み取りをリーダーへ分けたいなら読み取り専用エンドポイントを作る
  - DB の認証情報は Secrets Manager で管理でき、IAM 認証も使える
  - フェイルオーバー時も接続を維持しやすい

### SnapMirror

FSx for ONTAPのボリューム単位リージョン間複製。前提: クラスターピアリング→SVMピアリング。差分ブロック転送で短い間隔OK。breakで宛先が書き込み可能に
- **重要ポイント**:
  - FSx for NetApp ONTAP のボリュームを、別のファイルシステム（別リージョンも可）へ複製する仕組み
  - 前提：クラスターピアリング → SVM ピアリング
  - 差分ブロックだけを転送するので、短い間隔で複製できる
  - SnapMirror 関係を break すると、宛先ボリュームが書き込み可能になる（DR の切り替え）

### 静的安定性

静的安定性：AZがN個なら各AZに必要量の1/(N-1)をあらかじめ置く考え方。1つ落ちても残りで足り、障害後の起動やスケールアウトを待たない。
- **重要ポイント**:
  - 静的安定性＝障害が起きても、新しいリソースの起動やスケーリングに頼らず動き続けられる設計
  - AZ が N 個なら、各 AZ にあらかじめ必要量の 1/(N-1) を置いておく
  - 1つの AZ が落ちても残りの AZ で足り、障害後の起動を待たない

### スイッチオーバー

スイッチオーバー：セカンダリが最新まで同期してから役割を入れ替える計画切替。RPOゼロで、旧プライマリは自動でセカンダリになる（障害時のフェイルオーバーとは別）。
- **重要ポイント**:
  - スイッチオーバーは、セカンダリが最新まで同期してから役割を入れ替える計画的な切り替え
  - RPO はゼロ
  - 旧プライマリは自動でセカンダリになる
  - 障害時に強制的に切り替えるフェイルオーバーとは別

## スケーリング・サーバーレス・ストリーム

### maxReceiveCount（超えたらDLQ）

受信回数がこの値を超えたらSQSがDLQへ移す（3なら3回処理を試して4回目でDLQ）
- **重要ポイント**:
  - SQS のリドライブポリシーの設定。受信回数がこの値を超えたメッセージを DLQ へ移す
  - 可視性タイムアウト内に削除されないと、受信回数が増える
  - DLQ は元のキューと同じ種類（標準 / FIFO）にする

### バッチサイズ（SQS→Lambdaのまとめ受信数）

1回の呼び出しでまとめて受け取る最大メッセージ数。ランダム選択ではなくキューから取れた分
- **重要ポイント**:
  - SQS をイベントソースとする Lambda が、1回の呼び出しで受け取る最大メッセージ数（標準キューは最大10,000、FIFO は最大10）
  - キューから取れた分だけ渡される。メッセージを選んで取るわけではない
  - バッチ内に1つでも失敗があると、既定ではバッチ全体が再配信される → ReportBatchItemFailures で失敗分だけ再配信

### ReportBatchItemFailures

SQS→Lambdaで失敗したメッセージIDだけbatchItemFailuresで返し、成功分は削除・失敗分だけ再配信。バッチサイズ維持
- **重要ポイント**:
  - Lambda が失敗したメッセージの ID だけを batchItemFailures で返す設定（イベントソースマッピングの FunctionResponseTypes）
  - 成功したメッセージは削除され、失敗したものだけ再配信される
  - 全部やり直す無駄と、成功分の重複処理を減らせる

### ASGヘルスチェックタイプ（EC2 / ELB）

TGのヘルスチェックでunhealthy→ASGも異常扱い→終了して起動テンプレートから新規起動。EC2タイプはステータスチェックのみ
- **重要ポイント**:
  - EC2 タイプ＝インスタンスのステータスチェックだけを見る
  - ELB タイプ＝ロードバランサーのターゲットグループのヘルスチェック結果も見る
  - ELB で異常になると、ASG がそのインスタンスを終了し、起動テンプレートから新しい台を起動する
  - アプリが応答しないのに EC2 は正常、というときに ELB タイプが効く

### スケーラブルターゲット（Application Auto Scaling）

Application Auto Scalingに「増減してよい値」を登録する対象。
- **重要ポイント**:
  - Application Auto Scaling に「増減してよい値」を登録したもの。リソース ID＋スケーラブルディメンション＋最小/最大容量
  - 登録したあとにターゲット追跡やステップスケーリングのポリシーを付ける
  - 対象は ECS サービス、DynamoDB、Lambda のプロビジョンド同時実行、Aurora レプリカなど（EC2 は ASG が担当）

### タスクあたりのバックログ（キュー長÷タスク数）

- **重要ポイント**:
  - SQS のキューにあるメッセージ数 ÷ 処理している ECS タスク数 で計算するカスタムメトリクス
  - ECS サービスのターゲット追跡でこの値を目標にすると、1タスクあたりの待ちメッセージ数を一定に保てる
  - Metric Math で ApproximateNumberOfMessagesVisible と RunningTaskCount から作る

### ウォームプール（Stopped待機）

- **重要ポイント**:
  - ASG のウォームプールは、初期化済みのインスタンスを Stopped（または Running / Hibernated）で待機させる
  - スケールアウト時に起動が速くなる。Stopped なら課金は EBS 分だけ
  - ReuseOnScaleIn を有効にすると、スケールインで終了せずウォームプールへ戻す
  - 起動時の初期化を待つならライフサイクルフックと組み合わせる

### 予約済み同時実行数（専用枠＋上限）vs プロビジョニング済み同時実行（事前起動）

事前起動はプロビジョニング済み同時実行（別物）
- **重要ポイント**:
  - 予約済み同時実行＝関数専用の枠を確保し、同時に動ける数の上限にもなる。事前起動はしない
  - プロビジョニング済み同時実行＝実行環境を事前に起動しておき、コールドスタートをなくす
  - 予約は Application Auto Scaling でスケジュール調整できる。プロビジョニング済みはバージョンかエイリアスに設定する

### スケジュールされたスケーリング（Lambda PC）

- **重要ポイント**:
  - Application Auto Scaling のスケジュールされたスケーリングで、決まった時刻に最小/最大容量を変える
  - Lambda のプロビジョニング済み同時実行にも使える（朝のピーク前に増やしておくなど）
  - 予測できない急増には向かず、ターゲット追跡などと組み合わせる

### SQSイベントソースマッピング（最大同時実行数）

LambdaがSQSをポーリングしバッチで渡す。最大同時実行数で並列数の上限
- **重要ポイント**:
  - Lambda が SQS をポーリングし、まとめて関数に渡す設定
  - 最大同時実行数（ScalingConfig の MaximumConcurrency）で、そのイベントソースに使う Lambda の同時実行の上限を決められる（2〜1,000）
  - 下流の DB を守りたいときに、関数全体の予約済み同時実行ではなくキュー単位で絞れる

### ApproximateAgeOfOldestMessage ⇔ IteratorAgeMilliseconds（セットで）

IteratorAgeMilliseconds上昇＋書き込み余裕＝読み取り・処理側が遅い→コンシューマー追加（KCLリース分散）。SQSのApproximateAgeOfOldestMessageと同じ見方
- **重要ポイント**:
  - ApproximateAgeOfOldestMessage＝SQS でいちばん古いメッセージがキューにある時間
  - IteratorAgeMilliseconds＝Kinesis / DynamoDB Streams で、最後に読んだレコードが書き込まれてからの時間
  - どちらも「読み取り・処理側が追いついていない」サイン。処理側の並列度を上げる（コンシューマー追加、ParallelizationFactor など）

### WriteThrottleEvents

- **重要ポイント**:
  - DynamoDB のメトリクス。プロビジョンドスループットを超えて書き込みが制限された回数
  - 読み取り側は ReadThrottleEvents
  - オンデマンドでも、テーブルやパーティションの上限を超えると発生しうる

### DAX（読み取りキャッシュ）

- **重要ポイント**:
  - DAX は DynamoDB 専用のインメモリキャッシュ。マイクロ秒単位の読み取り
  - 結果整合性のある読み取りをキャッシュする。強い整合性の読み取りは DynamoDB へ直接行く
  - アプリは DAX クライアントを使う必要がある
  - ElastiCache と違い、DynamoDB の API と互換

### IncreaseStreamRetentionPeriod

IteratorAgeMilliseconds上昇＋書き込み余裕＝読み取り・処理側が遅い→コンシューマー追加（KCLリース分散）。保持期間デフォルト24h、IncreaseStreamRetentionPeriodで最大365日。
- **重要ポイント**:
  - Kinesis Data Streams の保持期間を延ばす API。既定24時間、最大365日（8760時間）
  - 保持期間内なら読み直し（再処理）ができる
  - DecreaseStreamRetentionPeriod で短くできる
  - コンシューマーが遅れて保持期間を過ぎるとデータが失われる

### KPL集約

IteratorAgeMilliseconds上昇＋書き込み余裕＝読み取り・処理側が遅い→コンシューマー追加（KCLリース分散）。シャード追加・KPL集約は書き込み側の対策。
- **重要ポイント**:
  - KPL（Kinesis Producer Library）は複数のユーザーレコードを1つの Kinesis レコードにまとめる集約ができる
  - 1シャードあたり1,000レコード/秒の上限を、レコード数ではなくまとめた後の数で数えられるので効率が上がる
  - 集約したレコードは KCL など対応したコンシューマーで展開する
  - シャード追加や KPL 集約は書き込み側の対策。読み取りの遅れ（IteratorAge）には読み取り側の対策

### KCLリース

IteratorAgeMilliseconds上昇＋書き込み余裕＝読み取り・処理側が遅い→コンシューマー追加（KCLリース分散）。
- **重要ポイント**:
  - KCL（Kinesis Client Library）はシャードごとにリースを DynamoDB テーブルに記録し、ワーカー間で分担する
  - ワーカーを増やすとリースが再分配され、読み取りが並列になる
  - IteratorAge が伸びていて書き込みに余裕があるなら、コンシューマー（ワーカー）を増やす

### 拡張ファンアウト

コンシューマーごとに専用2MB/秒・HTTP/2プッシュで低遅延。読み取り帯域を増やすもので再試行・エラー切り分けとは無関係
- **重要ポイント**:
  - 拡張ファンアウトは、登録したコンシューマーごとに1シャードあたり専用の 2MB/秒 を割り当てる
  - HTTP/2 のプッシュ配信で、標準の GetRecords（共有 2MB/秒、ポーリング）より低遅延
  - 登録は RegisterStreamConsumer
  - 読み取り帯域を増やすもので、再試行やエラーの切り分けとは関係ない

### IteratorAge（Kinesis読み出しの遅れ）

Kinesis/DynamoDB Streamsの読み出し遅れ（最後に読んだレコードの経過時間）。
- **重要ポイント**:
  - GetRecords で最後に読んだレコードがストリームに書き込まれてからの経過時間（ミリ秒）
  - 0 に近いほど追いついている。上がり続けるなら読み取り側が遅い
  - 対策はシャードを増やす、ParallelizationFactor を上げる、拡張ファンアウト

### ParallelizationFactor（1シャード最大10並列）

対策はシャード増・ParallelizationFactor・拡張ファンアウト
- **重要ポイント**:
  - Lambda のイベントソースマッピングの設定。1シャードを同時に処理するバッチ数（1〜10）
  - 同じパーティションキーの順番は保たれる
  - シャードを増やさずに処理の並列度を上げられる。読み取り帯域そのものは増えない

### イベントソースマッピング（ESM）

LambdaがSQS/Kinesis/DynamoDB Streams/MSKをポーリングする設定。バッチサイズ・最大同時実行数・ParallelizationFactor等
- **重要ポイント**:
  - Lambda が SQS、Kinesis、DynamoDB Streams、MSK などをポーリングして、バッチで関数に渡す設定
  - バッチサイズ、バッチウィンドウ、ParallelizationFactor、BisectBatchOnFunctionError、最大再試行回数、失敗時の送信先などを設定できる
  - S3 や SNS からの起動はプッシュ型で、ESM ではない

### EKS Auto Mode

- **重要ポイント**:
  - EKS Auto Mode は、ノードの用意・スケーリング・更新や、ロードバランサー、ブロックストレージを AWS が管理するモード
  - Karpenter ベースで、Pod の要求に合わせてノードを自動で用意する
  - ノードは AWS 管理で、SSH でのログインはできない

### IRSA（ebs-csi-controller-sa）

- **重要ポイント**:
  - IRSA（IAM Roles for Service Accounts）は、Kubernetes のサービスアカウントに IAM ロールを結び付ける仕組み
  - クラスターの OIDC プロバイダーを IAM に登録し、ロールの信頼ポリシーでサービスアカウントを条件にする
  - 例：ebs-csi-controller-sa に EBS CSI ドライバー用の権限を付ける
  - ノードのインスタンスロールに権限をまとめるより、Pod 単位で最小権限にできる

### EBS CSIドライバー

- **重要ポイント**:
  - EBS CSI ドライバーは、Kubernetes の PersistentVolume として EBS ボリュームを動的に作成・アタッチする
  - EKS のアドオンとして入れられ、IRSA か Pod Identity で権限を渡す
  - StorageClass で gp3 などの種類や暗号化を指定できる

### CompleteLifecycleAction（ライフサイクルフックの待機を終わらせる合図、CONTINUE／ABANDON）

CompleteLifecycleAction：ライフサイクルフックで止めているインスタンス（Pending:Wait／Terminating:Wait／Warmed:Pending:Wait）の待機を終わらせ、Auto Scalingに処理を再開させるAPI。結果はCONTINUE（続行）かABANDON（起動時は破棄して終了、終了時はどちらでも終了）。呼ばないとハートビートタイムアウト（既定3600秒）まで待ち、DefaultResultで進む。延長はRecordLifecycleActionHeartbeat。こういうときに使う: 終了前のログ退避や起動時の初期化が終わったことを知らせる。
- **こういうときに使う**: 終了前のログ退避や起動時の初期化が終わったことを知らせる。
- **重要ポイント**:
  - ライフサイクルフックで待機しているインスタンス（Pending:Wait / Terminating:Wait / Warmed:Pending:Wait）の待機を終わらせる API
  - 結果は CONTINUE（続行）か ABANDON（起動時は破棄して終了、終了時はどちらでも終了）
  - 呼ばないとハートビートタイムアウト（既定3600秒）まで待ち、DefaultResult で進む
  - 待機を延ばすなら RecordLifecycleActionHeartbeat

### CapacityProviderReservation

CapacityProviderReservation：ECSマネージドスケーリングが出す予約率。PROVISIONING中のタスクも数えてインスタンスを足す。セットで覚えるのはマネージド終了保護（タスクが乗っているインスタンスだけスケールイン保護）。
- **重要ポイント**:
  - CapacityProviderReservation は、ECS のキャパシティープロバイダーのマネージドスケーリングが使う予約率のメトリクス
  - PROVISIONING 中（置き場待ち）のタスクも数えるので、必要な分だけインスタンスが増える
  - CPUReservation は配置済みのタスクだけを数える
  - マネージド終了保護と ASG のインスタンスのスケールイン保護をセットで有効にすると、タスクが動いているインスタンスは消されない

## 分析・データ収集

### AppFlow（対応SaaS→S3）/ EventBridgeスケジュール＋Lambda

SaaSからS3へ定期でデータを運ぶノーコードのサービス。対応SaaSならAppFlow、それ以外のREST APIはEventBridgeスケジュール＋Lambda
- **重要ポイント**:
  - AppFlow は SaaS（Salesforce、ServiceNow、Zendesk など）と AWS（S3、Redshift など）の間でデータを転送するノーコードのサービス
  - スケジュール、イベント、オンデマンドで実行できる
  - 対応していない独自の REST API なら、EventBridge スケジュール＋Lambda で取得する

### Glueクローラー / Athena / QuickSight（SPICE）

Athenaのテーブル定義は常にGlueデータカタログに入る。クローラーは任意。スキーマ自動追従が要るならクローラー、定型ログ（S3アクセスログ/ALBログ）は手でCREATE TABLE
- **重要ポイント**:
  - Athena のテーブル定義は常に Glue データカタログに入る
  - クローラーは任意。スキーマが変わるなら定期実行のクローラーで自動追従
  - 形式が決まっているログ（S3 アクセスログ、ALB ログ）は CREATE TABLE で手で作ってもよい
  - QuickSight の SPICE は取り込んだデータをメモリ内に持つエンジンで、高速に集計できる

## 監視・ログ

### S3サーバーアクセスログ（認証失敗も記録）

バケットへのすべてのリクエストをベストエフォートで残す。無効な認証情報や署名不一致も送信元IPとオブジェクトキー付きで残る。CloudTrailのデータイベントは認証に成功したリクエストが中心。
- **重要ポイント**:
  - S3 サーバーアクセスログは、バケットへのリクエストをベストエフォートで記録する（配信が遅れる・欠けることがある）
  - 無効な認証情報や署名の不一致で失敗したリクエストも、送信元 IP とオブジェクトキー付きで残る
  - CloudTrail のデータイベントは、認証に成功したリクエストの API 呼び出しを記録する
  - 「認証に失敗したアクセスを調べたい」ならサーバーアクセスログ

### EventBridgeターゲットのDLQ（SQS標準キューのみ。配信失敗分だけ残す。アーカイブとは別）

SQS標準キューのみ。
- **重要ポイント**:
  - EventBridge のターゲットに SQS の標準キューを DLQ として付け、ターゲットへの配信に失敗したイベントだけを残す
  - FIFO キューは DLQ にできない
  - 再試行の回数や期間は再試行ポリシー（MaximumRetryAttempts、MaximumEventAgeInSeconds）で決める
  - アーカイブ（イベントの保存と再生）とは別物

### X-Ray トレース／セグメント／サブセグメント

- **重要ポイント**:
  - トレース＝1つのリクエストがサービスをまたいで処理される全体
  - セグメント＝1つのサービスでの処理。サブセグメント＝その中の下流呼び出し（DB、HTTP など）の詳細
  - サービスマップで、サービス間の呼び出しと遅延・エラーを見られる

### X-Ray サンプリングルール（リザーバー＋固定レート）

- **重要ポイント**:
  - サンプリングルールは、リザーバー（毎秒必ず記録する件数）＋固定レート（残りのうち記録する割合）で決まる
  - サービス名、HTTP メソッド、URL パスなどで対象を絞れる
  - 既定のルールは毎秒1リクエスト＋5%
  - コストを抑えつつ、最低限のトレースを確保できる

### 注釈（annotation）／メタデータ

cfn-initはメタデータの設定を当てる。cfn-hupは常駐してメタデータの変更を見張り、cfn-initを再実行する。
- **重要ポイント**:
  - 注釈（annotation）＝インデックスされるキーと値。フィルター式で検索できる
  - メタデータ＝インデックスされない追加情報。検索には使えない
  - 検索したい項目（ユーザー ID、注文 ID など）は注釈に入れる

### X-Rayデーモン（UDP 2000）

- **重要ポイント**:
  - X-Ray デーモンは UDP ポート 2000 で SDK からのセグメントを受け取り、まとめて X-Ray API へ送る
  - EC2、ECS（サイドカー）、Elastic Beanstalk などで動かす
  - デーモンには X-Ray への書き込み権限（インスタンスロールやタスクロール）が必要
  - Lambda ではデーモンが自動で動く

### ADOT（AWS Distro for OpenTelemetry）

- **重要ポイント**:
  - ADOT は OpenTelemetry の AWS 向けディストリビューション
  - トレースやメトリクスを集め、X-Ray、CloudWatch、AMP などへ送れる
  - ベンダーに依存しない計測にしたいときに使う
  - CloudWatch Application Signals は ADOT で計装して使える

### OpsWorks（2024年終了→SSMへ）

- **重要ポイント**:
  - AWS OpsWorks（Chef / Puppet のマネージドサービス）は 2024年5月に終了した
  - 代わりに Systems Manager での構成管理が案内されている
  - 試験では古い選択肢として出てくることがあるので、SSM（State Manager、Automation）側を選ぶ

### 入力トランスフォーマー（EventBridgeで整形）

独自Webhookへ直接POSTするならAPI宛先かLambda
- **重要ポイント**:
  - 入力トランスフォーマーは、イベントの一部を取り出して、ターゲットへ渡す内容を作り替える機能
  - 入力パスで変数を定義し、入力テンプレートに埋め込む
  - SNS 経由だと SNS の形式で包まれる。整形した本文をそのまま送りたいなら、Lambda や API 送信先を使う

### API宛先（EventBridgeからWebhookへ直接POST）

独自Webhookへ直接POSTするならAPI宛先かLambda
- **重要ポイント**:
  - API 送信先（API destination）は、EventBridge から外部の HTTP エンドポイント（Webhook など）へ直接 POST する仕組み
  - 接続（Connection）に認証情報（API キー、Basic、OAuth）を持たせる
  - 呼び出しレートの上限を設定できる
  - Lambda を書いて転送する必要がなくなる

### RevokeSecurityGroupIngress / AuthorizeSecurityGroupIngress

SGのインバウンドルールを削除するAPI（追加はAuthorizeSecurityGroupIngress）
- **重要ポイント**:
  - RevokeSecurityGroupIngress＝セキュリティグループのインバウンドルールを削除する API
  - 追加は AuthorizeSecurityGroupIngress、アウトバウンドの削除は RevokeSecurityGroupEgress
  - 0.0.0.0/0 の SSH を開けられたら、EventBridge（CloudTrail のイベント）→ Lambda で RevokeSecurityGroupIngress を呼んで自動で閉じる、が定番

### ASG通知（SNSへ4種）とEventBridge（細かく絞れる）

EventBridge＝PR の状態変化まで取れ、CodeBuild を直接起動できる
- **重要ポイント**:
  - ASG の通知は SNS へ送る。種類は起動・終了・起動失敗・終了失敗（ほかにテスト通知）だけ
  - EventBridge は ASG 名や理由で絞れ、Lambda・SSM Automation・Step Functions へ直接送れる
  - ライフサイクルフックのイベントも EventBridge で拾える

### TriggeredRules（ルール一致回数）

EventBridgeルールがイベントに一致した回数のメトリクス（0ならパターン不一致を疑う）
- **重要ポイント**:
  - TriggeredRules＝EventBridge ルールがイベントに一致した回数のメトリクス
  - 0 のままなら、イベントパターンが一致していない（source や detail-type の書き間違い）を疑う
  - 一致しているのに動かないなら FailedInvocations を見る

### FailedInvocations（ターゲット呼び出し失敗）

一致したがターゲット呼び出しに失敗した回数（IAMロールや権限を疑う）
- **重要ポイント**:
  - FailedInvocations＝ルールに一致したが、ターゲットの呼び出しに失敗した回数
  - ターゲットへの権限（EventBridge のロールやリソースポリシー）を疑う
  - 失敗したイベントを残したいなら、ターゲットに DLQ を付ける

### EventBridgeルールはイベントパターンかスケジュールのどちらか一方

EventBridge＝PR の状態変化まで取れ、CodeBuild を直接起動できる
- **重要ポイント**:
  - 1つの EventBridge ルールは、イベントパターンかスケジュールのどちらか一方しか持てない
  - 「イベントが来たら深夜2時に実行」は、イベントで Lambda を起動し、RegisterTaskWithMaintenanceWindow でメンテナンスウィンドウにタスクを予約する
  - スケジュールは cron 式か rate 式で書く

### RegisterTaskWithMaintenanceWindow（ウィンドウにタスク予約）

SSMのAPI。メンテナンスウィンドウにタスク（Run Command/SSM Automation/Lambda/Step Functions）を登録
- **重要ポイント**:
  - SSM の API。メンテナンスウィンドウにタスク（Run Command、Automation、Lambda、Step Functions）を登録する
  - 優先度、同時実行数、エラーの上限、ターゲットを指定できる
  - 「決まった時間帯にだけ実行したい」処理を、イベントから予約するのに使う

### EventBridgeはイベントJSONを丸ごとLambdaへ渡せる（メトリクスは数字だけ）

メトリクスは数字だけで中身が消える
- **重要ポイント**:
  - EventBridge はイベント JSON を丸ごと（または入力トランスフォーマーで整形して）ターゲットへ渡せる
  - detail.userIdentity.arn（誰が）や responseElements（作られたインスタンス ID）を Lambda で読める
  - CloudWatch メトリクスは数値だけなので、誰が・何をしたかは分からない
  - CloudTrail の API 呼び出しは EventBridge にイベントとして届く（管理イベント）

### AWS Health（aws.healthイベント / DescribeEvents / DescribeEventsForOrganization）

自動化はEventBridge(aws.health)で受ける。APIはDescribeEvents(Business以上)、組織はDescribeEventsForOrganization
- **重要ポイント**:
  - AWS Health は、AWS 側の障害やメンテナンス、アカウントに影響するイベントを知らせる
  - 自動化は EventBridge の aws.health イベントで受ける
  - API の DescribeEvents は Business、Enterprise On-Ramp、Enterprise サポート以上
  - 組織全体のイベントは DescribeEventsForOrganization（管理アカウントか委任管理者）

### Fleet Manager

Fleet Manager＝SSMコンソールのマネージドノード管理画面（DHMCの設定場所）。DHMC＝デフォルトのホスト管理設定。シークレット保管/ローテーションはSecrets Manager。
- **まぎらわしいもの**: ASG通知 vs EventBridge：ASGネイティブ通知はSNSへ4種（起動／終了／起動失敗／終了失敗）のみ
- **重要ポイント**:
  - Fleet Manager は Systems Manager のコンソールにある、マネージドノードを管理する画面
  - DHMC（デフォルトのホスト管理設定）の設定場所でもある
  - ファイルシステム、ログ、パフォーマンス、プロセスなどを GUI で見られる

### DHMC（デフォルトのホスト管理設定）

Fleet Manager＝SSMコンソールのマネージドノード管理画面（DHMCの設定場所）。DHMC＝デフォルトのホスト管理設定。シークレット保管/ローテーションはSecrets Manager。
- **まぎらわしいもの**: ASG通知 vs EventBridge：ASGネイティブ通知はSNSへ4種（起動／終了／起動失敗／終了失敗）のみ
- **重要ポイント**:
  - DHMC は、インスタンスプロファイルがなくても EC2 を SSM のマネージドノードにする設定
  - SSM がサービスにリンクされたロールの権限を各 EC2 に渡す
  - 既存のインスタンスプロファイルとは共存できる。リージョンごとに1回設定
  - 前提は IMDSv2 と新しい SSM Agent

### サブスクリプションフィルター

ロググループ（またはアカウントレベル）に一致するログをリアルタイムで Kinesis / Firehose / Lambda / OpenSearch へ転送する仕組み。メトリクスフィルター（数値メトリクス化）との違いに注意。
- **まぎらわしいもの**: メトリクスフィルター（数値メトリクス化）との違いに注意
- **重要ポイント**:
  - ロググループのログのうち、フィルターパターンに一致するものをリアルタイムで Kinesis Data Streams、Firehose、Lambda、OpenSearch へ転送する
  - メトリクスフィルターは一致したログを数値メトリクスにするだけで、ログ本文は転送しない
  - 1つのロググループに付けられるサブスクリプションフィルターの数には上限がある

### アカウントレベルのサブスクリプションフィルター（PutAccountPolicy / SUBSCRIPTION_FILTER_POLICY）

PutAccountPolicy でタイプを SUBSCRIPTION_FILTER_POLICY にする。
- **重要ポイント**:
  - ロググループごとではなく、アカウント（そのリージョン）に置くサブスクリプションフィルター
  - PutAccountPolicy で policyType を SUBSCRIPTION_FILTER_POLICY にする
  - 今あるロググループも、これから作られるロググループも対象
  - 送信先は Kinesis Data Streams、Firehose、Lambda

### PutSubscriptionFilter

特定のロググループにサブスクリプションフィルターを付ける API。新規ロググループ作成（CreateLogGroup）を EventBridge で検知した Lambda がこれを呼び、監査アカウントなどへの転送を人手なしで開始する。
- **重要ポイント**:
  - 特定のロググループにサブスクリプションフィルターを付ける API
  - 新しいロググループの作成（CreateLogGroup）を EventBridge で検知し、Lambda がこれを呼ぶと、転送を自動で始められる
  - 送信先にクロスアカウントの送信先を指定できる

### クロスアカウント送信先

他アカウントのサブスクリプションフィルターの宛先。監査アカウントに Firehose→S3 を置き、それを指す送信先を作る。アクセスポリシーに組織IDを書けば複数アカウントをまとめて許可。S3は直接指定できない。
- **重要ポイント**:
  - CloudWatch Logs の送信先（destination）は、他アカウントのサブスクリプションフィルターからの転送を受ける入口
  - 監査アカウントに Firehose → S3 を置き、それを指す送信先を作る
  - 送信先のアクセスポリシーに組織 ID を書けば、複数アカウントをまとめて許可できる
  - S3 はサブスクリプションフィルターの送信先に直接指定できない

### アカウントレベルのサブスクリプションフィルターは組織一括適用できない

アカウントレベルは「そのアカウント内の既存＋新規ロググループ」に効く。管理アカウントから組織全体へ一括適用する仕組みは無い。
- **重要ポイント**:
  - アカウントレベルのサブスクリプションフィルターは、そのアカウント・リージョン内の既存と新規のロググループに効く
  - 管理アカウントから組織全体へ一括で適用する仕組みはない
  - 組織全体でそろえるなら、StackSets や各アカウントでの設定が必要

### メトリクスフィルター（ディメンション／遡れない）

JSONフィールド（例 { $.statusCode = 5* }）で数え、serviceなどのディメンションでサービス別に分ける。
- **重要ポイント**:
  - メトリクスフィルターは、フィルターパターンに一致したログを数えて CloudWatch メトリクスにする
  - JSON なら { $.statusCode = 5* } のようにフィールドを指定できる
  - ディメンションを付けると、サービス別などに分けて集計できる
  - 作った後のログにはさかのぼらない（過去分は対象外）

### フィルターパターン（メトリクスフィルター／サブスクリプションフィルター）

フィルターパターンは、CloudWatch Logsに入ってきたログのうち「どれを拾うか」を決める条件式。メトリクスフィルターやサブスクリプションフィルターで使う。
- **重要ポイント**:
  - フィルターパターンは、CloudWatch Logs に入ってきたログのどれを拾うかを決める条件式
  - メトリクスフィルターとサブスクリプションフィルターで使う
  - JSON は { $.status = "success" }、スペース区切りのログは [...] 形式、文字列は "ERROR" のように書く
  - Logs Insights のクエリ構文とは違う

### Metric Math（SORT など。既存メトリクスを数式で加工）

CloudWatchの既存メトリクスを数式で加工して、新しい時系列を作る機能。SORTはメトリクスを大きい順などに並べて上位だけ残せる。ロググループごとのIncomingBytesをSORTすれば、料金急増の原因になりそうな上位だけダッシュボードに出せる。
- **重要ポイント**:
  - Metric Math は、既存のメトリクスを数式で加工して新しい時系列を作る機能
  - SORT は複数のメトリクスを大きい順などに並べ替え、SLICE で上位だけ残せる
  - ロググループごとの IncomingBytes を SORT すれば、料金急増の原因になりそうな上位だけをダッシュボードに出せる
  - ログ本文を読まないので、Logs Insights のようなスキャン料金はかからない

### Logs Insights（アラーム不可）

その都度クエリする仕組み。表示はできるが結果にアラームは作れない
- **重要ポイント**:
  - Logs Insights は、ログをその都度クエリして調べる機能
  - クエリ結果にアラームは作れない
  - 継続して監視・通知したいなら、メトリクスフィルターでメトリクスを作り、アラームを付ける
  - スキャンしたデータ量で課金される

### メトリクスストリーム

CloudWatchメトリクスを外へ押し出し続けるプッシュ型の仕組み。フィルターなしなら、そのアカウント・リージョンの全メトリクスが対象になり、新しい名前空間やカスタムメトリクスも自動で流れる。
- **重要ポイント**:
  - メトリクスストリームは、CloudWatch メトリクスを外部へ押し出し続けるプッシュ型の仕組み
  - フィルターなしなら、そのアカウント・リージョンの全メトリクスが対象で、新しい名前空間も自動で流れる
  - 送り先は Firehose 経由で S3 や外部の監視サービス
  - GetMetricData の定期取得はプル型で、メトリクスが増えるたびに保守が要る

### mem_used_percent / disk_used_percent

メモリやディスクはOS内の情報で標準メトリクスに無い。設定はParameter Store
- **重要ポイント**:
  - メモリ、ディスク使用率、スワップは OS の中の情報で、標準メトリクスにはない
  - CloudWatch エージェントを入れて mem_used_percent、disk_used_percent を集める
  - 標準で取れるのは CPU、ネットワーク、ディスク I/O、ステータスチェックなど

### 詳細モニタリング

間隔が1分になるだけ。メモリなどのメトリクスは増えない
- **重要ポイント**:
  - 詳細モニタリングは、EC2 の基本メトリクスの間隔を5分から1分にするだけ
  - メモリやディスク使用率のメトリクスは増えない
  - 1分間隔のアラームで、より早く反応できる

### ASGヘルスチェックタイプ ELB

ALBのヘルスチェック失敗でUnhealthy→ASGが置き換え。
- **重要ポイント**:
  - ASG のヘルスチェックタイプを ELB にすると、ロードバランサーのヘルスチェックで異常になったインスタンスを ASG が置き換える
  - EC2 タイプのままだと、アプリが応答しなくてもステータスチェックが正常なら置き換えない
  - 置き換え後の新しい台は起動テンプレートから作られる

### Container Insights

EKSのノード・PodのCPU/メモリをメトリクス化
- **重要ポイント**:
  - Container Insights は、ECS・EKS のクラスター、サービス、タスク、Pod の CPU・メモリ・ネットワークなどを集める機能
  - EKS では CloudWatch エージェント（と Fluent Bit）を DaemonSet で入れるか、CloudWatch Observability アドオンを使う
  - パフォーマンスログイベントとして CloudWatch Logs に入り、メトリクスとしても見られる

### Fluent Bit / FireLens

コンテナのログをCloudWatch Logsへ転送。保管の土台で、通知はしない
- **重要ポイント**:
  - Fluent Bit は軽量なログ転送エージェント。コンテナのログを CloudWatch Logs、Firehose、OpenSearch などへ送る
  - FireLens は ECS のログドライバーで、Fluent Bit（または Fluentd）をサイドカーとして使い、出力先を柔軟に選べる
  - ログを集めて保管する仕組みで、通知はしない。通知はメトリクスフィルター＋アラームなど

### ALBアクセスログ（約5分ごとにS3）

約5分ごとにS3へまとめて書き出す。
- **重要ポイント**:
  - ALB のアクセスログは、リクエストごとに送信元 IP、ターゲット、応答コード、処理時間などを記録する
  - S3 に約5分ごとにまとめて書き出される
  - Athena で分析するのが定番
  - リアルタイム性はないので、すぐ検知したいならメトリクスや CloudWatch Logs を使う

### WAFのログ（送信先: CloudWatch Logs / S3 / Firehose）

ウェブACLが処理したリクエスト1件ずつの記録。ALLOW/BLOCK/COUNTと当たったルールが含まれる。通知だけならCloudWatch Logs＋メトリクスフィルター（BLOCK）＋アラーム＋SNS。
- **重要ポイント**:
  - WAF のログは、ウェブ ACL が処理したリクエスト1件ずつの記録。ALLOW / BLOCK / COUNT と当たったルールが入る
  - 送信先は CloudWatch Logs ロググループ、S3 バケット、Firehose（名前が aws-waf-logs- で始まる必要がある）
  - BLOCK を通知したいだけなら、CloudWatch Logs＋メトリクスフィルター＋アラーム＋SNS

### ec2:AssociateAddress（Elastic IPをEC2/ENIに関連付けるAPI。Allocate=取得、Associate=関連付け、Disassociate=外す、Release=返す。公開を止めるならSCPでAssociateAddressをDeny）

Elastic IPをEC2やENIに関連付けるAPI。AllocateAddress=取得、AssociateAddress=関連付け、DisassociateAddress=外す、ReleaseAddress=返す。公開されるのは関連付けた瞬間なので、SCPでこれをDenyする。
- **重要ポイント**:
  - ec2:AssociateAddress＝Elastic IP を EC2 や ENI に関連付ける API
  - AllocateAddress＝取得、DisassociateAddress＝外す、ReleaseAddress＝返す
  - 公開されるのは関連付けた瞬間なので、公開を禁止したいなら SCP で AssociateAddress を Deny する

### s3-bucket-ssl-requests-only（Configマネージドルール。バケットポリシーにaws:SecureTransport=falseのDenyがあるか検査。Deny自体はバケットポリシーに書く）

S3バケットがHTTPSのみ許可かを検査するConfigマネージドルール。バケットポリシーにaws:SecureTransportがfalseのリクエストをDenyする条件があるかを見て、なければ違反。Deny条件自体はバケットポリシーに書くもので、Configはその中身を検査する側。
- **重要ポイント**:
  - s3-bucket-ssl-requests-only は、S3 バケットが HTTPS のみを許可しているかを検査する Config マネージドルール
  - バケットポリシーに aws:SecureTransport が false のリクエストを Deny する条件があるかを見る
  - Deny 自体はバケットポリシーに書く。Config は検査する側
  - 組織コンフォーマンスパックで配り、自動修復（SSM Automation など）で Deny を足す構成が定番

### Firewall Managerの自動修復（WAFポリシーで有効化→ウェブACL未関連付けのALB/API Gatewayに自動で関連付け。Configは見張り役。WAF・SG・Shield・Network Firewallのポリシーにも）

Firewall ManagerはWAF・Shield・セキュリティグループ・Network Firewallなどの防火壁ポリシーを組織全体で一元管理するサービス。自動修復は、ポリシーから外れたリソース（例: WAFの関連付けが外されたALB）を検知して、ポリシーを自動で再適用する。Configの自動修復（SSM Automation/Lambdaで違反を直す）とは別物なので混同しない。
- **まぎらわしいもの**: Configの自動修復（SSM Automation/Lambdaで違反を直す）とは別物なので混同しない
- **重要ポイント**:
  - Firewall Manager は、WAF、Shield Advanced、セキュリティグループ、Network Firewall などのポリシーを組織全体で一元管理する
  - 自動修復を有効にすると、ポリシーから外れたリソース（WAF の関連付けが外れた ALB など）を検知して、自動で再適用する
  - Config の自動修復（SSM Automation や Lambda で違反を直す）とは別の仕組み
  - AWS Organizations と Config が有効になっていることが前提

### WAFの終端アクション（Allow／Blockは一致した時点で評価終了、マネージドルールのSQLiはBlock側、許可リストはIPセット一致Allow＋デフォルトBlock）

AllowもBlockも一致したらそこで評価終了。SQLiマネージドルールは一致したらBlock。許可リスト型はSQLi検査の後にIPセット一致→Allow、デフォルトアクションBlock。
- **重要ポイント**:
  - WAF の Allow と Block は終端アクションで、一致した時点で評価が終わる。Count は数え続けて次のルールへ進む
  - ルールは優先度の小さい順に評価される
  - 許可リスト型にするなら、マネージドルール（SQLi など）を先に置き、そのあと IP セット一致で Allow、デフォルトアクションを Block にする

### CloudTrail 証跡 / 整合性検証

長期保存は証跡を作り S3 に配信（管理イベント、全リージョン、組織の証跡）。改ざん検知はログファイルの整合性検証、削除防止は S3 オブジェクトロック、暗号化は SSE-KMS、期間管理はライフサイクルルール、検索は Athena（または CloudTrail Lake）
- **重要ポイント**:
  - CloudTrail のイベント履歴は90日だけ。長期保存は証跡を作って S3 に配信する（全リージョン、組織の証跡）
  - 改ざん検知はログファイルの整合性検証（ダイジェストファイル）
  - 削除防止は S3 オブジェクトロック、暗号化は SSE-KMS
  - 検索は Athena か CloudTrail Lake

### S3 オブジェクトロック

長期保存は証跡を作り S3 に配信（管理イベント、全リージョン、組織の証跡）。改ざん検知はログファイルの整合性検証、削除防止は S3 オブジェクトロック、暗号化は SSE-KMS、期間管理はライフサイクルルール、検索は Athena（または CloudTrail Lake）
- **重要ポイント**:
  - S3 オブジェクトロックは WORM（Write Once Read Many）。保持期間中はオブジェクトの削除や上書きを防ぐ
  - ガバナンスモード＝特別な権限があれば解除できる。コンプライアンスモード＝root でも保持期間中は解除できない
  - バケット作成時に有効にする必要がある
  - バージョニングが前提

### ECR Image Action（EventBridge）

ECR にコンテナイメージの push が成功したときに EventBridge へ自動で飛ぶイベント。
- **重要ポイント**:
  - ECR にコンテナイメージの push が成功すると、EventBridge に「ECR Image Action」イベントが届く
  - detail に action-type（PUSH）、result（SUCCESS）、repository-name、image-tag などが入る
  - EventBridge ルールで拾って CodePipeline を起動すると、パイプライン同士を疎結合でつなげる

### CloudWatchエージェントが要るメトリクス（メモリ・ディスク使用率・スワップ・procstat）

メモリやディスクはOS内の情報で標準メトリクスに無い。設定はParameter Store
- **重要ポイント**:
  - OS の中の情報は CloudWatch エージェントが必要：メモリ（mem_used_percent）、ディスク使用率（disk_used_percent）、スワップ、procstat（プロセス単位）
  - ログファイルの収集や、StatsD / collectd の受信もエージェント
  - ハイパーバイザー側で取れる標準メトリクスは CPU、ネットワーク、ディスク I/O、ステータスチェック

### Contributor Insights

Contributor Insights：メトリクスをキー単位の上位ランキングにする機能。DynamoDBのホットパーティション調査の定番（GSIごとにも有効化できる）。
- **重要ポイント**:
  - Contributor Insights は、ログやメトリクスのデータから、キーごとの上位の寄与（トップ N）を出す機能
  - DynamoDB の Contributor Insights は、最もアクセスが多いキー（ホットパーティション）を見つける定番。GSI ごとにも有効にできる
  - CloudWatch Logs のログに対してルールを作ることもできる

## 分析（Athena / Glue）

### Glueデータカタログ（Athenaと常にセット）

Athenaのテーブル定義は常にGlueデータカタログに入る。
- **重要ポイント**:
  - Glue データカタログは、テーブル定義（スキーマ、S3 の場所、形式）を持つメタデータの置き場
  - Athena のテーブル定義は常に Glue データカタログにある
  - Glue ETL や Redshift Spectrum、EMR からも使える

### Glueクローラー（任意・スキーマ自動追従）

Athenaのテーブル定義は常にGlueデータカタログに入る。クローラーは任意。スキーマ自動追従が要るならクローラー、定型ログ（S3アクセスログ/ALBログ）は手でCREATE TABLE
- **重要ポイント**:
  - Glue クローラーは S3 などのデータを読み、スキーマを推測してデータカタログのテーブルを作る・更新する
  - 定期実行すれば、スキーマの変化に自動で追従できる
  - クローラーは任意で、形式が決まっているなら CREATE TABLE でもよい

### Athenaワークグループ

Athenaのテーブル定義は常にGlueデータカタログに入る。
- **重要ポイント**:
  - Athena ワークグループは、クエリの実行を分けて管理する単位
  - クエリ結果の出力先、暗号化、スキャン量の上限（クエリ単位・ワークグループ単位）を設定できる
  - ワークグループ単位で使用量を分けて、チームごとのコスト管理や CloudWatch メトリクスの確認ができる

### QuickSight（SPICE）

- **重要ポイント**:
  - QuickSight は BI の可視化サービス
  - SPICE は取り込んだデータをメモリ内に保持するエンジンで、大量データでも高速に集計できる
  - Athena で S3 のログをテーブル化し、QuickSight でダッシュボードにする組み合わせが定番

### X-Ray（デーモンのサイドカー / SDK）

- **重要ポイント**:
  - X-Ray は分散トレースのサービス。リクエストの流れと遅延を可視化する
  - ECS では X-Ray デーモンをサイドカーコンテナとして動かす
  - アプリは X-Ray SDK（または ADOT）で計装する
  - Lambda ではアクティブトレースを有効にするだけ

### procstat（プロセス単位のメトリクス）

- **重要ポイント**:
  - procstat は CloudWatch エージェントのプラグインで、指定したプロセスの CPU・メモリ・ファイルディスクリプタなどを集める
  - プロセス名、PID ファイル、実行ファイルのパターンで対象を指定する
  - 特定のプロセスが落ちていないか、暴走していないかを監視したいときに使う

## ドリフト検知

### ドリフト

テンプレートと実リソースのずれ（直接変更で発生）
- **重要ポイント**:
  - ドリフト＝スタックのテンプレート（期待する状態）と、実際のリソースの設定のずれ
  - コンソールや CLI でリソースを直接変更すると発生する
  - ドリフト検出は対応しているリソースタイプだけが対象

### DetectStackDrift

ドリフト検出API。呼ばれたときだけ動く
- **重要ポイント**:
  - DetectStackDrift はスタックのドリフト検出を始める API。呼ばれたときだけ動く
  - 結果は DescribeStackDriftDetectionStatus と DescribeStackResourceDrifts で確認する
  - 定期的に検知したいなら、Config ルールや EventBridge スケジュール＋Lambda で呼ぶ

### cloudformation-stack-drift-detection-check

Configがドリフト検出を動かしNON_COMPLIANTに→EventBridge→SNS。アグリゲーター/Security Hubで組織横断の結果を1か所で見る
- **重要ポイント**:
  - Config マネージドルール。CloudFormation スタックのドリフト検出を Config が実行し、ドリフトがあれば NON_COMPLIANT にする
  - スケジュール起動（定期的）
  - 通知は Config にないので、EventBridge で拾って SNS へ送る

### NON_COMPLIANT

Configルール違反状態
- **重要ポイント**:
  - Config ルールの評価結果で、リソースがルールに違反している状態
  - 準拠は COMPLIANT、評価対象外は NOT_APPLICABLE
  - コンプライアンスの変化は EventBridge の「Config Rules Compliance Change」で拾える

### Config → EventBridge → SNS

評価・検知・通知の分担。Configに通知機能なし
- **重要ポイント**:
  - Config＝評価（準拠 / 非準拠の判定）
  - EventBridge＝Config のコンプライアンス変化イベントを検知して振り分け
  - SNS＝メールなどで通知
  - Config 自体には通知機能がないので、この分担が定番

## Configルール（よく出る）

### cloudformation-stack-drift-detection-check（CFnドリフト）

Configがドリフト検出を動かしNON_COMPLIANTに→EventBridge→SNS。
- **重要ポイント**:
  - Config マネージドルール。CloudFormation スタックがドリフトしているかを定期的に検査する
  - ドリフトがあれば NON_COMPLIANT
  - 組織全体なら Config の組織ルールや組織コンフォーマンスパックで配る

### Configアグリゲーター（組織横断で結果を集約）

アグリゲーター/Security Hubで組織横断の結果を1か所で見る
- **重要ポイント**:
  - Config アグリゲーターは、複数アカウント・複数リージョンの Config の結果を1か所に集める
  - Organizations 連携なら、組織内の全アカウントを対象にできる（委任管理者からも可）
  - Security Hub も検出結果を集約できるが、Config のリソース設定履歴までは見ない

### approved-amis-by-id / approved-amis-by-tag（承認済みAMI）

承認済みAMI IDリスト（またはタグ）に無いAMIから起動したEC2を非準拠にする。
- **重要ポイント**:
  - Config マネージドルール。承認済み AMI の ID リスト（approved-amis-by-id）またはタグ（approved-amis-by-tag）にない AMI から起動した EC2 を非準拠にする
  - 組織コンフォーマンスパックで全アカウントに配れる
  - 自動修復で AWS-StopEC2Instance を実行して止める構成が定番

### encrypted-volumes（EBS暗号化）

- **重要ポイント**:
  - Config マネージドルール encrypted-volumes。アタッチされている EBS ボリュームが暗号化されているかを検査する
  - 特定の KMS キー ID を指定して、そのキーでの暗号化だけを準拠にすることもできる
  - アカウント単位で EBS の既定暗号化を有効にすると、新しいボリュームは自動で暗号化される

### ec2-imdsv2-check（IMDSv2必須）

- **重要ポイント**:
  - Config マネージドルール ec2-imdsv2-check。EC2 インスタンスが IMDSv2 を必須にしているか（MetadataOptions の HttpTokens が required）を検査する
  - IMDSv2 はセッショントークンが必要なので、SSRF で認証情報が盗まれにくくなる
  - 起動テンプレートで HttpTokens: required を既定にする

### restricted-ssh（SSHの全開放禁止）

- **重要ポイント**:
  - Config マネージドルール restricted-ssh。セキュリティグループが SSH（22番）を 0.0.0.0/0 に開いていないかを検査する
  - 見つけたら Config の自動修復や EventBridge → Lambda で RevokeSecurityGroupIngress を呼ぶ
  - restricted-common-ports は SSH 以外のよく使うポート（3389 など）も含めて検査する

### alb-waf-enabled（ALBにWAF）

- **重要ポイント**:
  - Config マネージドルール alb-waf-enabled。ALB（と廃止された Classic Load Balancer）に WAF のウェブ ACL が関連付いているかを検査する
  - AWS WAF Classic のウェブ ACL が対象のパラメータ（wafWebAclIds）を持つ
  - 組織で WAF を強制したいなら Firewall Manager の WAF ポリシーもある

### s3-bucket-logging-enabled（S3アクセスログ）

- **重要ポイント**:
  - Config マネージドルール s3-bucket-logging-enabled。S3 バケットでサーバーアクセスログが有効かを検査する
  - ログの出力先バケットを指定して、決まった場所に集めているかも確認できる
  - 出力先のバケットのポリシーで、S3 のログ配信（logging.s3.amazonaws.com）からの書き込みを許可しておく必要がある

### 組織コンフォーマンスパック（メンバーが消せない）

管理アカウントを日常作業に使わず、セキュリティ用などのメンバーアカウントから組織コンフォーマンスパック/組織ルールを展開するための設定
- **重要ポイント**:
  - 組織コンフォーマンスパックは、管理アカウントか Config の委任管理者から、組織内の全アカウントにまとめて配る Config ルールのセット
  - メンバーアカウントからは削除や変更ができない
  - Organizations との信頼されたアクセスと、各アカウントで Config が有効なことが前提

### 委任管理者（管理アカウント以外から組織展開）

管理アカウントを日常作業に使わず、セキュリティ用などのメンバーアカウントから組織コンフォーマンスパック/組織ルールを展開するための設定
- **重要ポイント**:
  - 委任管理者は、管理アカウント以外のメンバーアカウントに、特定サービスの組織管理を任せる仕組み
  - 管理アカウントを日常作業に使わず、セキュリティ用アカウントなどから組織ルールや組織コンフォーマンスパックを展開できる
  - RegisterDelegatedAdministrator（Organizations）で登録する

## 設定・シークレット

### /aws/reference/secretsmanager/

Parameter Storeの予約パス。この配下の名前で参照すると、Parameter StoreのAPIのままSecrets Managerの値が読める。自動ローテーション自体はSecrets Managerの機能。
- **重要ポイント**:
  - Parameter Store の予約パス。/aws/reference/secretsmanager/シークレット名 で参照すると、Parameter Store の API のまま Secrets Manager の値を読める
  - Parameter Store しか読めないツールから Secrets Manager を使える
  - 自動ローテーション自体は Secrets Manager の機能

### AppConfig（設定・機能フラグを段階デプロイ）

Fleet Manager＝SSMコンソールのマネージドノード管理画面（DHMCの設定場所）。DHMC＝デフォルトのホスト管理設定。AppConfig＝アプリ設定・機能フラグを環境別に管理し段階デプロイ。
- **まぎらわしいもの**: ASG通知 vs EventBridge：ASGネイティブ通知はSNSへ4種（起動／終了／起動失敗／終了失敗）のみ
- **重要ポイント**:
  - AppConfig は Systems Manager の機能で、アプリの設定や機能フラグを環境ごとに管理し、段階的に配る
  - JSON スキーマや Lambda によるバリデーターで、誤った設定を配る前に止められる
  - デプロイ戦略で、何%ずつ・何分かけて配るかを決める

### AppConfigベイク時間（配布後もアラーム監視→自動ロールバック）

Fleet Manager＝SSMコンソールのマネージドノード管理画面（DHMCの設定場所）。DHMC＝デフォルトのホスト管理設定。AppConfig＝アプリ設定・機能フラグを環境別に管理し段階デプロイ。
- **まぎらわしいもの**: ASG通知 vs EventBridge：ASGネイティブ通知はSNSへ4種（起動／終了／起動失敗／終了失敗）のみ
- **重要ポイント**:
  - ベイク時間（最終ベイク時間）は、設定を配り終えたあとも CloudWatch アラームを監視する時間
  - 監視中にアラームが ALARM になると、自動で前の設定にロールバックする
  - デプロイ中の監視と合わせて、設定変更の影響を見つけやすくする

### Fleet Manager（マネージドノードをGUIで操作）

Fleet Manager＝SSMコンソールのマネージドノード管理画面（DHMCの設定場所）。DHMC＝デフォルトのホスト管理設定。シークレット保管/ローテーションはSecrets Manager。
- **まぎらわしいもの**: ASG通知 vs EventBridge：ASGネイティブ通知はSNSへ4種（起動／終了／起動失敗／終了失敗）のみ
- **重要ポイント**:
  - Fleet Manager は SSM コンソールのマネージドノード管理画面
  - ノードの OS 情報、プロセス、ファイルなどを GUI で閲覧・操作できる
  - シークレットの保管やローテーションは Secrets Manager の役割

### SSMマネージドノードの前提（SSMエージェント＋IAMロール＋エンドポイント）

アプリは署名なしのUDPで、同じEC2上のCloudWatchエージェント（既定ポート8125）へ StatsD 形式（名前:値|種類。エージェントが署名付きHTTPSのPutMetricDataに変換し、既定の名前空間CWAgentへ出す。
- **重要ポイント**:
  - SSM のマネージドノードになるには、SSM Agent、権限（AmazonSSMManagedInstanceCore など）、SSM への通信経路が必要
  - 閉じた VPC なら、ssm、ssmmessages、ec2messages の VPC エンドポイントを作る
  - インスタンスプロファイルがない EC2 は DHMC でもマネージドノードにできる

### 交代ユーザー戦略 / AWSPREVIOUS

交代ユーザー戦略 / AWSPREVIOUS：Secrets Managerがユーザーを2つ使い、使っていない側のパスワードだけを変えるローテーション。古い値を持つ接続はAWSPREVIOUS側のままで切れない。
- **重要ポイント**:
  - 交代ユーザー戦略は、Secrets Manager がユーザーを2つ（クローン）使い、使っていない側のパスワードだけを変えるローテーション
  - 古いパスワードを持っている接続は、AWSPREVIOUS 側のユーザーのままで切れない
  - 単一ユーザー戦略は、1つのユーザーのパスワードを変えるので、古い接続が切れることがある

## Inspector（脆弱性スキャン）

### 拡張スキャン（Enhanced scanning）

InspectorによるECRスキャン（OS＋言語パッケージ）。頻度はプッシュ時/継続、対象はリポジトリフィルター（ECR側 PutRegistryScanningConfiguration）。
- **重要ポイント**:
  - ECR の拡張スキャンは Amazon Inspector によるスキャン。OS パッケージと言語パッケージの脆弱性を検出する
  - 結果は ECR と Inspector、Security Hub で見られる
  - 基本スキャンは OS パッケージだけで、プッシュ時のみ

### プッシュ時スキャン / 継続スキャン

- **重要ポイント**:
  - プッシュ時スキャン＝イメージを push したときにスキャンする
  - 継続スキャン＝新しい CVE が出るたびに再スキャンする
  - 継続スキャンでも、ECR の再スキャン期間を過ぎたイメージは再スキャンされない

### リポジトリフィルター（スキャンフィルター）

頻度はプッシュ時/継続、対象はリポジトリフィルター（ECR側 PutRegistryScanningConfiguration）。
- **重要ポイント**:
  - ECR のスキャン設定で、リポジトリ名のワイルドカードフィルターによって、スキャン頻度（プッシュ時 / 継続）をリポジトリごとに変える
  - PutRegistryScanningConfiguration（ECR 側）で設定する
  - フィルターに合わないリポジトリは既定の頻度になる

### ECR再スキャン期間

- **重要ポイント**:
  - Inspector による ECR の継続スキャンで、push からどれくらいの期間イメージを再スキャンするかを決める設定
  - 期間の選択肢や上限は変わることがあるので、コンソールで確認する
  - 長くすると古いイメージも CVE の更新を拾えるが、コストは増える

### 委任管理者＋自動有効化

委任管理者＋自動有効化。
- **重要ポイント**:
  - Inspector の委任管理者は、組織全体の Inspector を管理するメンバーアカウント
  - 自動有効化を設定すると、新しく組織に入ったアカウントでも Inspector が自動で有効になる
  - EC2、ECR、Lambda などのスキャン対象ごとに有効化できる

### EC2スキャンモード（エージェントベース / ハイブリッド）

スキャンモード（エージェントベース/ハイブリッド=エージェントレス併用）。
- **重要ポイント**:
  - エージェントベース＝SSM Agent が入っている EC2 をスキャンする
  - ハイブリッド＝SSM Agent がある台はエージェントで、ない台は EBS スナップショットを使ったエージェントレスでスキャンする
  - SSM Agent がない台も含めて漏れなく検査したいならハイブリッド

### InspectorEc2Exclusion タグ

除外は InspectorEc2Exclusion タグ。
- **重要ポイント**:
  - EC2 インスタンスに InspectorEc2Exclusion タグを付けると、Inspector の EC2 スキャンから除外される
  - スキャン対象を減らしてコストを抑えたいときに使う
  - Lambda の除外は InspectorExclusion タグ

### ディープインスペクション

ディープインスペクションで言語パッケージ。
- **重要ポイント**:
  - ディープインスペクションは、Linux EC2 のアプリケーションのプログラミング言語パッケージ（Python、Java など）の脆弱性も検出する
  - カスタムパスを指定して、既定以外の場所にあるパッケージも見られる
  - Windows は対象外

### Lambda標準スキャン / Lambdaコードスキャン

標準スキャン（依存）とコードスキャン。
- **重要ポイント**:
  - Lambda 標準スキャン＝関数の依存パッケージの脆弱性
  - Lambda コードスキャン＝関数のコード自体の問題（インジェクション、機密情報の埋め込みなど）
  - コードスキャンは標準スキャンと一緒に有効にする

### InspectorExclusion タグ

除外は InspectorExclusion タグ（値 LambdaStandardScanning / LambdaCodeScanning）。
- **重要ポイント**:
  - Lambda 関数に InspectorExclusion タグを付けると、Inspector のスキャンから除外される
  - 値で LambdaStandardScanning / LambdaCodeScanning を指定し、どちらのスキャンから外すかを選べる
  - EC2 の除外は InspectorEc2Exclusion タグで、こちらとは別

### 抑制ルール

結果を非表示にするだけで範囲は変えない。
- **重要ポイント**:
  - 抑制ルールは、条件に合う Inspector の検出結果を非表示にする
  - スキャンの範囲や対象は変わらない。結果の見え方だけを変える
  - 対応済み・許容済みの脆弱性を一覧から隠したいときに使う

## CloudWatchエージェント設定

### append_dimensions（全体／メトリクスごと）

自由なキー可。diskはVolumeId（drop_device=false）。
- **重要ポイント**:
  - append_dimensions はメトリクスにディメンションを追加する設定
  - 全体の append_dimensions は ImageId / InstanceId / InstanceType / AutoScalingGroupName の4つだけ（${aws:...}）
  - メトリクスごとの append_dimensions は自由なキーを付けられる。disk は VolumeId（drop_device=false のとき）

### aggregation_dimensions

ASG単位などで集計値も送る。drop_original_metricsで元を送らない。
- **重要ポイント**:
  - aggregation_dimensions は、指定したディメンションの組み合わせで集計したメトリクスも送る設定
  - 例：[["AutoScalingGroupName"]] で ASG 単位の平均などが見られる
  - ロールアップの方法を指定できる

### drop_original_metrics

drop_original_metricsで元を送らない。
- **重要ポイント**:
  - drop_original_metrics は aggregation_dimensions と一緒に使い、集計前の元のメトリクスを送らない設定
  - 送るメトリクス数を減らし、CloudWatch の料金を抑えられる
  - 集計した値だけでよいなら、元のメトリクスを送らないことでカスタムメトリクスの数を減らせる

### omit_hostname

- **重要ポイント**:
  - omit_hostname を true にすると、CloudWatch エージェントのメトリクスのディメンションから host が外れる
  - append_dimensions で InstanceId を付けると、host は消える
  - ホスト名が変わるたびに別のメトリクスになるのを避けたいときに使う

### CloudWatchAgentServerPolicy

- **重要ポイント**:
  - CloudWatchAgentServerPolicy は、CloudWatch エージェントがメトリクスやログを CloudWatch に送るための AWS マネージドポリシー
  - EC2 のインスタンスロールや、オンプレ用の IAM ユーザーに付ける
  - Parameter Store から設定を読むなら、AmazonSSMManagedInstanceCore なども必要

### エージェント設定をParameter Storeに置く（ユーザーデータから適用）

エージェントの設定（mem_used_percentを取る、など）をParameter Storeに1か所置く。
- **重要ポイント**:
  - エージェントの設定（mem_used_percent を取る、など）を Parameter Store に1か所置く
  - 起動テンプレートのユーザーデータは、そのパラメータを取得して amazon-cloudwatch-agent-ctl で適用するだけにする
  - ASG で増えた台も同じ設定を取りに行け、設定変更はパラメータを直すだけで済む

### StatsD（エージェントがUDP 8125で受信し、CWAgentへ出す）

アプリは署名なしのUDPで、同じEC2上のCloudWatchエージェント（既定ポート8125）へ StatsD 形式（名前:値|種類。エージェントが署名付きHTTPSのPutMetricDataに変換し、既定の名前空間CWAgentへ出す。
- **重要ポイント**:
  - アプリは署名なしの UDP で、同じ EC2 上の CloudWatch エージェント（既定ポート 8125）へ StatsD 形式（名前:値|種類）を送る
  - エージェントが署名付き HTTPS の PutMetricData に変換し、既定の名前空間 CWAgent へ出す
  - CloudWatch の API は署名付き HTTPS しか受けないので、UDP を直接送れない
  - collectd のリスナー（既定 25826）は別形式

## CodeDeploy フック

### EC2/オンプレ: DownloadBundle・Install（LBありならBlockTraffic・AllowTrafficも）はエージェント専用、それ以外にスクリプトを挟める

DownloadBundle・Install（LBありならBlockTraffic・AllowTrafficも）はエージェント専用、それ以外にスクリプトを挟める
- **重要ポイント**:
  - EC2/オンプレのライフサイクルフックのうち、DownloadBundle と Install（LB があるなら BlockTraffic と AllowTraffic も）は CodeDeploy エージェントが実行する専用のフック
  - それ以外（ApplicationStop、BeforeInstall、AfterInstall、ApplicationStart、ValidateService）にスクリプトを挟める
  - Start / End が付くフック（BeforeInstall など）はイベント名で、スクリプトを書く場所ではない

### ApplicationStop は前回成功したリビジョンのスクリプトが動く

- **重要ポイント**:
  - ApplicationStop は、新しく配るリビジョンではなく、前回成功したリビジョンの appspec に書かれたスクリプトが動く
  - 前回成功したデプロイがない初回は ApplicationStop は実行されない
  - アプリの停止処理を変えたら、2回デプロイして初めて新しい停止スクリプトが使われる

### ECS/Lambda のフックはスクリプトではなく Lambda 関数を挟む（Lambda: BeforeAllowTraffic/AfterAllowTraffic、ECS: BeforeInstall/AfterInstall/AfterAllowTestTraffic/BeforeAllowTraffic/AfterAllowTraffic）

BeforeAllowTraffic/AfterAllowTraffic、ECS: BeforeInstall/AfterInstall/AfterAllowTestTraffic/BeforeAllowTraffic/AfterAllowTraffic）
- **重要ポイント**:
  - ECS / Lambda のフックはスクリプトではなく Lambda 関数
  - Lambda プラットフォーム：BeforeAllowTraffic / AfterAllowTraffic
  - ECS プラットフォーム：BeforeInstall / AfterInstall / AfterAllowTestTraffic / BeforeAllowTraffic / AfterAllowTraffic
  - フックの Lambda は PutLifecycleEventHookExecutionStatus で成功か失敗を CodeDeploy に返す

### ログ: スクリプトの出力は deployment-root/<デプロイグループID>/<デプロイID>/logs/scripts.log、エージェント自体の動作は /var/log/aws/codedeploy-agent/codedeploy-agent.log

CodeDeploy scripts.log と codedeploy-agent.log：scripts.log＝/opt/codedeploy-agent/deployment-root/<デプロイグループID>/<デプロイID>/logs/scripts.log。フックで実行したスクリプトの標準出力・標準エラーを全部残す（ScriptFailedでどのコマンドが失敗したか見る）。codedeploy-agent.log＝/var/log/aws/codedeploy-agent/。エージェント自体の動作（ポーリング等）。まぎらわしい: コンソールのView events（出力の末尾約2,048文字だけ）。
- **重要ポイント**:
  - scripts.log＝/opt/codedeploy-agent/deployment-root/<デプロイグループID>/<デプロイID>/logs/scripts.log。フックのスクリプトの標準出力・標準エラーを全部残す
  - codedeploy-agent.log＝/var/log/aws/codedeploy-agent/codedeploy-agent.log。エージェント自体の動作（ポーリングなど）
  - コンソールの「イベントの表示」はスクリプト出力の末尾（約2,048文字）だけ

## CodeDeploy AppSpec files

### files = リビジョン内のファイルをサーバーのどこに置くか（EC2/オンプレのみ。ECS/Lambdaには無い）

files = リビジョン内のファイルをサーバーのどこに置くか（EC2/オンプレのみ。ECS/Lambdaには無い）。
- **重要ポイント**:
  - appspec の files は、リビジョン内のファイルをサーバーのどこに置くかを書く
  - EC2/オンプレのみ。ECS と Lambda の appspec には files がない
  - source（リビジョン内）と destination（サーバー上）の組で書く

### 複数書ける。同じファイルが重なってもそれぞれの場所に置かれる

複数書ける。同じファイルが重なってもそれぞれの場所に置かれる。
- **重要ポイント**:
  - files は複数書ける
  - 同じファイルを複数の場所へ置くこともできる
  - すでに同じ名前のファイルがあるときの扱いは file_exists_behavior（DISALLOW / OVERWRITE / RETAIN）で決める

### ディレクトリ指定は構造ごと、ファイル指定は宛先の直下

ディレクトリ指定は構造ごと、ファイル指定は宛先の直下。
- **重要ポイント**:
  - source にディレクトリを指定すると、その中の構造ごと destination にコピーされる
  - source にファイルを指定すると、destination ディレクトリの直下に置かれる
  - source を / にすると、リビジョンの全ファイルが対象になる

### permissions は権限付与だけで配置しない

- **重要ポイント**:
  - permissions は、すでにサーバーにあるファイルやディレクトリに権限・所有者を設定するセクション
  - ファイルを配置はしない（配置は files）
  - object、pattern、owner、group、mode、type などを指定する

## ECS ヘルスチェック

### healthCheckGracePeriodSeconds = ECSサービスの設定。起動直後の一定時間だけALBのヘルスチェック失敗を無視する（猶予後は普通に判定）

healthCheckGracePeriodSeconds = ECSサービスの設定。起動直後の一定時間だけALBのヘルスチェック失敗を無視する（猶予後は普通に判定）。コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別
- **まぎらわしいもの**: コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別
- **重要ポイント**:
  - healthCheckGracePeriodSeconds は ECS サービスの設定
  - タスクの起動直後の一定時間だけ、ELB のヘルスチェック失敗を無視する
  - 猶予が過ぎたら普通に判定する
  - コンテナ定義の healthCheck / startPeriod はコンテナ自体のヘルスチェック用で、ALB の判定とは別

### 起動が遅くなってタスクが起動・停止を繰り返す → これを延ばす

起動が遅くなってタスクが起動・停止を繰り返す → これを延ばす。
- **まぎらわしいもの**: コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別
- **重要ポイント**:
  - 起動に時間がかかるアプリだと、ALB のヘルスチェックに落ちてタスクが止められ、起動と停止を繰り返す
  - healthCheckGracePeriodSeconds をアプリの起動時間より長くする
  - コンテナの起動が遅いなら、コンテナ定義の startPeriod も見直す

### コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別

起動直後の一定時間だけALBのヘルスチェック失敗を無視する（猶予後は普通に判定）。コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別
- **まぎらわしいもの**: コンテナ定義のhealthCheck/startPeriod はコンテナのヘルスチェック用で、ALBの判定とは別
- **重要ポイント**:
  - コンテナ定義の healthCheck は、コンテナの中でコマンドを実行してコンテナの状態を確かめる（Docker の HEALTHCHECK）
  - startPeriod は、コンテナ起動直後の失敗を数えない猶予
  - ALB のヘルスチェックは外からターゲットへ送る確認で、ECS サービスの healthCheckGracePeriodSeconds が関係する

## イミュータブルデプロイ

### イミュータブル（一度作ったものは書き換えず、新しい完成品と入れ替える）

イミュータブル＝一度作ったものはあとから書き換えない。
- **重要ポイント**:
  - イミュータブル＝一度作ったものはあとから書き換えない
  - 動いているインスタンスや環境をその場で変更せず、新しい完成品を別に作って切り替える
  - 既存の ASG には手を付けず、もう1つ新しい ASG を用意するイメージ

### Elastic BeanstalkのImmutableデプロイポリシー（新しいASGで試し、失敗したら一時グループを捨てる）

Elastic Beanstalkのデプロイポリシー Immutable は、動いているインスタンスをその場で書き換えない。新しいASGを別に作り、新規インスタンスで新版のヘルスチェックをする。
- **重要ポイント**:
  - Elastic Beanstalk の Immutable デプロイポリシーは、動いているインスタンスをその場で書き換えない
  - 一時的な ASG を別に作り、新しいインスタンスで新版のヘルスチェックをする
  - 成功したら切り替え、失敗したら一時グループを捨てるだけで、旧インスタンスは無傷
  - Rolling with additional batch は追加の台を使うが、動いているインスタンスも置き換えていく

## CloudFormation の CodeDeploy blue/green

### AWS::CodeDeployBlueGreen（Transform）

CloudFormationで管理しているECSのblue/greenは、テンプレート先頭のTransformにAWS::CodeDeployBlueGreenを宣言し、HooksにAWS::CodeDeploy::BlueGreenを足す。
- **重要ポイント**:
  - CloudFormation で管理している ECS を CodeDeploy の blue/green にするには、テンプレート先頭の Transform に AWS::CodeDeployBlueGreen を書く
  - Hooks セクションに AWS::CodeDeploy::BlueGreen を書く
  - スタック更新の中で CodeDeploy に切り替えさせるので、ドリフトが起きにくい

### AWS::CodeDeploy::BlueGreen（Hooks）

CloudFormationで管理しているECSのblue/greenは、テンプレート先頭のTransformにAWS::CodeDeployBlueGreenを宣言し、HooksにAWS::CodeDeploy::BlueGreenを足す。
- **重要ポイント**:
  - Hooks セクションの AWS::CodeDeploy::BlueGreen は、ECS の blue/green デプロイの詳細を書く場所
  - TrafficRoutingConfig（AllAtOnce / TimeBasedCanary / TimeBasedLinear）、ターゲットグループ、リスナー、置き換え用のタスクセットなどを指定する
  - Transform の AWS::CodeDeployBlueGreen とセットで使う

### TrafficRoutingConfig の Linear

- **重要ポイント**:
  - TrafficRoutingConfig の Type に TimeBasedLinear を指定すると、一定間隔で同じ割合ずつトラフィックを新環境へ移す
  - StepPercentage（1回に移す割合）と StepBakeTime（次へ進むまでの待ち時間）で決める
  - TimeBasedCanary は最初に一部だけ移し、待ち時間のあと残りを移す

## ALB

### ALBの加重ターゲットグループ

ALBは1台のまま、ドメインも証明書もそのまま。
- **重要ポイント**:
  - ALB の加重ターゲットグループは、1つのリスナールールの転送先に複数のターゲットグループを置き、それぞれに重みを付ける
  - 旧95・新5なら約5%が新版へ。重みの変更はすぐ効き、DNS の TTL を待たない
  - ALB は1台のまま、ドメインも証明書もそのまま。重みを0に戻せばすぐロールバック
  - Route 53 の加重レコードは TTL のキャッシュで切り替えが遅れる

## ECS デプロイと監視

### CloudWatch Synthetics Canary（監視スクリプト。CodeDeployのCanaryとは別）

CloudWatch SyntheticsのCanaryは、ログインのような本物のAPI呼び出しを定期実行する監視スクリプト。デプロイコントローラーはECSサービスの入れ替え方式（既定はECS＝ローリング更新、CODE_DEPLOY＝CodeDeployのblue/green。
- **重要ポイント**:
  - CloudWatch Synthetics のカナリアは、ログインのような本物の API 呼び出しを定期実行する監視スクリプト
  - 応答の中身の異常にも気づける
  - CodeDeploy の Canary デプロイ（トラフィックを段階的に移す）とは別物

### デプロイコントローラー（ECS＝ローリング / CODE_DEPLOY＝blue/green）

CloudWatch SyntheticsのCanaryは、ログインのような本物のAPI呼び出しを定期実行する監視スクリプト。デプロイコントローラーはECSサービスの入れ替え方式（既定はECS＝ローリング更新、CODE_DEPLOY＝CodeDeployのblue/green。
- **重要ポイント**:
  - デプロイコントローラーは ECS サービスの入れ替え方式
  - ECS（既定）＝ローリング更新。CODE_DEPLOY＝CodeDeploy の blue/green。EXTERNAL＝外部の仕組み
  - サービスの作成後にコントローラーは変えられないので、作り直しになる

### デプロイサーキットブレーカー

CloudWatch SyntheticsのCanaryは、ログインのような本物のAPI呼び出しを定期実行する監視スクリプト。デプロイコントローラーはECSサービスの入れ替え方式（既定はECS＝ローリング更新、CODE_DEPLOY＝CodeDeployのblue/green。
- **重要ポイント**:
  - ECS のデプロイサーキットブレーカーは、ローリング更新中にタスクの起動失敗を数えてデプロイを失敗にする
  - rollback を true にすると、直前の正常なデプロイ（COMPLETED）へ自動で戻す
  - CodeDeploy の blue/green では、CodeDeploy デプロイグループの自動ロールバックを使う

### デプロイアラーム

CloudWatch SyntheticsのCanaryは、ログインのような本物のAPI呼び出しを定期実行する監視スクリプト。デプロイコントローラーはECSサービスの入れ替え方式（既定はECS＝ローリング更新、CODE_DEPLOY＝CodeDeployのblue/green。
- **重要ポイント**:
  - ECS サービスのデプロイアラーム（alarmConfiguration）は、指定した CloudWatch アラームが ALARM になるとデプロイを失敗にする
  - サーキットブレーカーの rollback が有効なら、自動ロールバックされる
  - エラー率やレイテンシーなど、タスクの起動失敗以外の異常でも止められる

## API Gateway のカナリアリリース

### API Gatewayのカナリアリリース（本番ステージの中で有効化）

API Gatewayのカナリアリリースは、別ステージではなく本番用の同じステージの中で有効にする。コンソールでは API Gateway → API → ステージ → 対象のステージ → カナリアの設定。
- **重要ポイント**:
  - API Gateway のカナリアリリースは、別ステージではなく本番用の同じステージの中で有効にする
  - カナリアへ流す割合と、カナリア用のステージ変数（新しい Lambda エイリアスを指す）を指定する
  - 同じ URL のまま、一部のリクエストだけ新しい版へ行く
  - カナリアを削除すれば、全トラフィックが元のデプロイに戻る

### カナリア用のステージ変数

API Gatewayのカナリアリリースは、別ステージではなく本番用の同じステージの中で有効にする。コンソールでは API Gateway → API → ステージ → 対象のステージ → カナリアの設定。割合（何%を新しいデプロイへ流すか）と、カナリア用のステージ変数（新しいLambdaエイリアスを指す）を指定する。
- **重要ポイント**:
  - カナリア用のステージ変数に、新しい Lambda のエイリアスやバージョンを指定して振り分ける
  - ステージ変数は Lambda 統合の URI などで ${stageVariables.変数名} として使う
  - 昇格（promote）すると、カナリアの設定が本番のステージに反映される

## Kinesis Data Firehose

### Firehoseのデータ変換（S3に書く前にLambdaで加工。必須ではない）

FirehoseにLambdaを付けるのは必須ではない。データ変換を使うときだけ、S3に書く前にLambdaでレコードを加工する。加工が要らなければFirehoseから直接S3で足りる。VPCフローログ／Network Firewallフローログの送信先はS3、CloudWatch Logs、Firehoseの3つ。
- **重要ポイント**:
  - Firehose の Lambda によるデータ変換は任意。S3 に書く前にレコードを加工したいときだけ付ける
  - 加工が要らなければ Firehose から直接 S3 へ書けばよい
  - VPC フローログや Network Firewall のフローログの送信先は S3、CloudWatch Logs、Firehose の3つ

### 動的パーティショニング

FirehoseにLambdaを付けるのは必須ではない。加工が要らなければFirehoseから直接S3で足りる。VPCフローログ／Network Firewallフローログの送信先はS3、CloudWatch Logs、Firehoseの3つ。動的パーティショニングのインライン解析はパーティションキーを取り出すだけで、レコード本体は書き換えられない
- **重要ポイント**:
  - 動的パーティショニングは、レコードの中の値（JQ のインライン解析や Lambda）で S3 のプレフィックスを分けて書き出す
  - インライン解析はパーティションキーを取り出すだけで、レコード本体は書き換えられない
  - レコードを加工したいなら Lambda のデータ変換を使う

## CloudFormation

### CreationPolicy（ResourceSignal / cfn-signal）

CreationPolicy:。ResourceSignal:。インスタンス側: `/opt/aws/bin/cfn-signal -e $? --stack ${AWS::StackName} --resource WebASG --region ${AWS::Region}`
- **重要ポイント**:
  - CreationPolicy は、リソースの作成完了を cfn-signal の合図まで待たせる設定
  - ResourceSignal の Count（必要な成功の合図の数）と Timeout（待つ時間、ISO 8601 形式）
  - 失敗の合図やタイムアウトで CREATE_FAILED になり、ロールバックする
  - 更新時の合図待ちは UpdatePolicy

### 変更セット（CreateChangeSet / ExecuteChangeSet）

- **重要ポイント**:
  - 変更セットは、スタックを更新する前に、どのリソースが追加・変更・削除・置換されるかを確認するもの
  - CreateChangeSet で作り、ExecuteChangeSet で実行する
  - CodePipeline の CloudFormation アクションでは CHANGE_SET_REPLACE（作成）→ 手動承認 → CHANGE_SET_EXECUTE（実行）

### Export / Fn::ImportValue（Resourcesの中で書く）

- **重要ポイント**:
  - Export はスタックの Outputs で値に名前を付けて公開する
  - 別のスタックは Fn::ImportValue でその値を参照する。Resources の中のプロパティにも書ける
  - エクスポートしている値は、参照しているスタックがある間は削除・変更できない
  - クロススタック参照のほかに、SSM パラメータを使う方法もある

### IaCジェネレーター（既存リソース→テンプレート / CDK）

cdk importは結び付けのみ、synthはコード→テンプレート。
- **重要ポイント**:
  - IaC ジェネレーターは、CloudFormation で管理していない既存リソースをスキャンして、テンプレートや CDK アプリを作る
  - スキャンは読み取りのみで、リソースは変更しない
  - 生成したテンプレートからスタックを作るには、リソースのインポートが必要
  - cdk import は既存リソースを CDK のスタックに結び付ける操作で、コードは生成しない

### cdk import / cdk synth

cdk importは結び付けのみ、synthはコード→テンプレート。
- **重要ポイント**:
  - cdk import＝既存のリソースを CloudFormation のインポートで CDK のスタックの管理下に入れる。コードは自分で書く
  - cdk synth＝CDK のコードから CloudFormation テンプレートを生成する
  - 既存リソースからコードを作るのは cdk migrate

### Git同期（CodeConnections・リポジトリリンク）

- **重要ポイント**:
  - CloudFormation の Git 同期は、Git リポジトリのテンプレートをスタックに自動で反映する
  - CodeConnections の接続、リポジトリリンク、デプロイファイル（stack-name や parameters など）を設定する
  - 同期するブランチにマージすると自動で反映され、CodePipeline は不要
  - 戻したいときは Git で revert する

### CloudFormation Hooks（プロアクティブ・FailureMode FAIL）

作成前に検査しFAILで止める。
- **重要ポイント**:
  - CloudFormation Hooks は、リソースの作成・更新・削除の前に検査を実行する
  - FailureMode が FAIL なら、検査に失敗した操作を止める。WARN なら警告だけ
  - 検査ルールは CloudFormation Guard などで書ける
  - CloudFormation 経由の操作が対象で、コンソールで直接作ったリソースは止められない

### CloudFormationモジュール（レジストリ）

レジストリに登録するリソース定義の部品。
- **まぎらわしいもの**: ネストスタック＝別スタックを子で作る、Service Catalog製品＝丸ごと起動、との違い
- **重要ポイント**:
  - CloudFormation モジュールは、レジストリに登録するリソース定義の部品
  - テンプレートでタイプ名（例 MyOrg::S3::Bucket::MODULE）として呼ぶと、自分のスタックの中に展開される
  - ネストスタック＝別のスタックを子として作る、Service Catalog 製品＝テンプレートを丸ごと起動する、との違い

### カスタムリソース（Lambda）

- **重要ポイント**:
  - カスタムリソースは、CloudFormation が対応していない処理をスタックの作成・更新・削除に組み込む
  - Lambda 関数（または SNS）を ServiceToken に指定し、CloudFormation がイベントを送る
  - 処理の結果は応答 URL に返す。返さないとタイムアウトで失敗する
  - 削除時にもイベントが来るので、後片付けも書ける

### SAM の CodeUri（ローカルパス→sam deploy でS3キーが変わる）

- **重要ポイント**:
  - SAM の CodeUri にローカルパスを書くと、sam package / sam deploy がコードを S3 にアップロードし、テンプレートの CodeUri を S3 の場所に書き換える
  - 書き換えたテンプレートは --s3-bucket などの場所に置かれる
  - CodeUri に S3 の場所を直接書くこともできる

### CloudFormation Guard

- **重要ポイント**:
  - CloudFormation Guard は、テンプレートがルール（暗号化必須、タグ必須など）に合っているかを検査する宣言的な DSL
  - cfn-guard validate でテンプレートとルールを照らし合わせる
  - CloudFormation Hooks の検査ルールとして登録し、FailureMode FAIL で違反を止められる
  - CI/CD パイプラインの中でデプロイ前に検査するのにも使える

### RetainExceptOnCreate

RetainExceptOnCreate：DeletionPolicyの値の一つ。作成に失敗したときだけ消し、それ以外は残す。中身を空にする動作はどの値にも無い（空にするならカスタムリソース）。
- **重要ポイント**:
  - DeletionPolicy の値の一つ。スタックの作成に失敗したときだけリソースを削除し、それ以外（スタック削除など）では残す
  - ほかの値は Delete（既定）、Retain、Snapshot
  - DeletionPolicy にはリソースの中身を空にする動作はない。空にしたいならカスタムリソース

## CloudFormation StackSets

### サービスマネージド / セルフマネージド

Organizationsの信頼されたアクセスで実行ロールをAWS側が用意。OU/ルート指定、自動デプロイで新規・OU移動アカウントに追従。管理アカウントには配られない→個別スタック。委任管理者から操作可。
- **重要ポイント**:
  - サービスマネージド＝Organizations との信頼されたアクセスを使い、実行ロールを AWS が用意する。OU やルートを指定でき、自動デプロイも使える
  - セルフマネージド＝管理者アカウントと対象アカウントに IAM ロールを手で作り、アカウント ID を並べて指定する
  - サービスマネージドは管理アカウントには配られない（個別のスタックで対応）

### 信頼されたアクセス（Organizations）

Organizationsの信頼されたアクセスで実行ロールをAWS側が用意。
- **重要ポイント**:
  - Organizations の信頼されたアクセスを有効にすると、StackSets が組織内のアカウントにスタックを配るための権限を AWS 側で用意する
  - サービスマネージド権限の前提
  - Organizations で全機能が有効になっている必要がある

### OU指定・ルート指定

OU/ルート指定、自動デプロイで新規・OU移動アカウントに追従。
- **重要ポイント**:
  - サービスマネージド権限では、対象を OU やルートで指定できる
  - OU に後から追加されたアカウントにも、自動デプロイを有効にしていれば自動で配られる
  - セルフマネージド権限ではアカウント ID を並べる

### 自動デプロイ

OU/ルート指定、自動デプロイで新規・OU移動アカウントに追従。
- **重要ポイント**:
  - 自動デプロイは、サービスマネージド権限の StackSet で、対象の OU に新しく入ったアカウントへ自動でスタックインスタンスを作る
  - アカウントを OU から外すと、設定によってスタックインスタンスを削除できる
  - アカウントの削除動作の保持（RetainStacksOnAccountRemoval）で、外れたアカウントのスタックを残すか決められる

### 管理アカウントは対象外（個別スタック）

管理アカウントには配られない→個別スタック。
- **重要ポイント**:
  - サービスマネージド権限の StackSets は、管理アカウントにはスタックインスタンスを作らない
  - 管理アカウントにも同じリソースが要るなら、個別のスタックを作る
  - 委任管理者から操作する場合も同じ

### 委任管理者

管理アカウントを日常作業に使わず、セキュリティ用などのメンバーアカウントから組織コンフォーマンスパック/組織ルールを展開するための設定
- **重要ポイント**:
  - StackSets の委任管理者は、管理アカウント以外のメンバーアカウントから StackSets を管理できる
  - 管理アカウントを日常作業に使わないための設定
  - サービスマネージド権限で使える

### スタックインスタンス

- **重要ポイント**:
  - スタックインスタンスは、StackSet が対象アカウント・リージョンに作る個々のスタックへの参照
  - StackSet のテンプレートやパラメータを更新すると、スタックインスタンスが更新される
  - 失敗したスタックインスタンスだけ再試行できる

### AWSCloudFormationStackSetExecutionRole

各アカウントに実行ロール（AWSCloudFormationStackSetExecutionRole）を手で作り、アカウントIDを並べる。
- **重要ポイント**:
  - セルフマネージド権限で、対象アカウントに作る実行ロール
  - 管理者アカウントの AWSCloudFormationStackSetAdministrationRole を信頼する
  - サービスマネージド権限では、このロールを AWS が用意する

## CloudWatchアラーム

### データポイント

評価期間＝直近何個を見るか、アラームにするデータポイント数＝そのうち何個違反で鳴るか（M of N）
- **重要ポイント**:
  - データポイントは、CloudWatch メトリクスを期間ごとに集計した1つの値（期間1時間なら1時間平均が1個）
  - 評価期間（直近いくつ見るか）と、アラームにするデータポイント数（そのうちいくつ違反で鳴るか）で「M of N」を決める
  - 一時的なスパイクで鳴らしたくないときに M of N が効く

### 評価期間 / アラームにするデータポイント数（M of N）

評価期間＝直近何個を見るか、アラームにするデータポイント数＝そのうち何個違反で鳴るか（M of N）
- **重要ポイント**:
  - 評価期間（EvaluationPeriods）＝直近何個のデータポイントを見るか
  - アラームにするデータポイント数（DatapointsToAlarm）＝そのうち何個がしきい値を超えたらアラームにするか
  - 例：5個中3個で ALARM なら、瞬間的な異常では鳴らない
  - 期間（Period）×評価期間が、判定に使う時間の長さ

### 欠損データの扱い（notBreaching / breaching / ignore / missing）

- **重要ポイント**:
  - 欠損データの扱い（TreatMissingData）は4種類
  - missing（既定）＝評価範囲の全データポイントが欠損なら INSUFFICIENT_DATA になる
  - notBreaching＝しきい値内として扱う
  - breaching＝しきい値超過として扱う
  - ignore＝欠損を無視して、今のアラーム状態を保つ

## ネットワーク（IPv6）

### ALBのdualstack

表はIPv6、裏はIPv4のままでOK。サブネットにIPv6 CIDRが必要。
- **重要ポイント**:
  - ALB の dualstack は、IPv4 と IPv6 の両方でクライアントからの通信を受ける
  - 表側（クライアント→ALB）が IPv6 でも、裏側（ALB→ターゲット）は IPv4 のままでよい
  - ALB のサブネットに IPv6 CIDR が必要

### AAAAエイリアスレコード

- **重要ポイント**:
  - AAAA レコードは IPv6 アドレス用の DNS レコード
  - Route 53 のエイリアスレコードで ALB や CloudFront を指定できる
  - IPv4 の A レコードと両方置くと、dualstack の LB に両方から届く

## セルフサービス配布

### Service Catalog（ポートフォリオ・起動制約・テンプレート制約）

- **重要ポイント**:
  - Service Catalog は、承認済みの CloudFormation テンプレートを製品として登録し、ポートフォリオで利用者に公開する
  - 起動制約＝製品を起動するときに使う IAM ロール。利用者自身に権限がなくても起動できる
  - テンプレート制約＝利用者が選べるパラメータの値をルールで制限する（インスタンスタイプなど）

### CDKカスタムコンストラクト（CodeArtifactで共有）

標準部品を社内パッケージで共有。
- **重要ポイント**:
  - CDK のカスタムコンストラクトは、複数のリソースと社内標準の設定をまとめた部品
  - CodeArtifact などの社内パッケージリポジトリで配ると、チーム間で同じ標準部品を使える
  - CloudFormation モジュールや Service Catalog と並ぶ「標準化して配る」手段

### Tags.of(scope).add()

CDKのAspectsによるタグ付け。指定したスコープ（app/stack/construct）配下のタグ付け可能な全リソースに一括でタグを付与。remove()やexcludeResourceTypesで除外。全リソースにコスト配分タグを漏れなく付ける定番
- **重要ポイント**:
  - Tags.of(scope).add() は、指定したスコープ（app / stack / construct）配下のタグ付け可能な全リソースにタグを付ける
  - 中身は Aspects による処理
  - excludeResourceTypes で特定のリソースタイプを除外できる
  - 全リソースにコスト配分タグを漏れなく付ける定番

## Control Tower

### ライフサイクルイベント（CreateManagedAccount / UpdateManagedAccount / UpdateLandingZone）

CreateManagedAccount（新規登録・作成）/ UpdateManagedAccount（個別更新・再登録）/ UpdateLandingZone（LZ更新）。Control Towerが設定を既定値に書き戻すタイミングで出る→EventBridgeで拾いLambdaで上書きし直す。
- **重要ポイント**:
  - Control Tower のライフサイクルイベント：CreateManagedAccount（アカウントの作成・登録）、UpdateManagedAccount（個別の更新・再登録）、UpdateLandingZone（ランディングゾーンの更新）
  - Control Tower が設定を既定値に書き戻すタイミングで出る
  - EventBridge で拾って Lambda で上書きし直すと、カスタム設定を維持できる

### PutConfigurationRecorder（Config設定レコーダー）

Configの設定レコーダー（アカウント×リージョンに1つ）の設定を変えるAPI。
- **重要ポイント**:
  - PutConfigurationRecorder は、Config の設定レコーダー（アカウント×リージョンに1つ）の設定を変える API
  - 記録対象（全リソース、グローバルリソースを含むか）と記録頻度（継続的 / 日次）を指定する
  - リソース自体ではなく「録画設定」を変える

### Account Factory

Terraformでアカウント作成＋アカウント内カスタマイズ（グローバル/アカウント別）。SCP配布の仕組みではない（SCPはOrganizations側、CTコントロール/CfCT deploy_method: scp/管理アカウントのTerraformで）
- **重要ポイント**:
  - Account Factory は Control Tower でアカウントを作る仕組み（Service Catalog ベース）
  - 作成時に OU や SSO ユーザーなどを指定する
  - 作成時のカスタマイズは AFC（ブループリント）。後から足すカスタマイズは CfCT

### AFC（Account Factoryのカスタマイズ）

ハブアカウントのService Catalog製品をブループリントにし、AWSControlTowerBlueprintAccessロールで管理アカウントから参照。作成時に選ぶ。
- **重要ポイント**:
  - AFC（Account Factory Customizations）は、ハブアカウントの Service Catalog 製品をブループリントにして、アカウント作成時に選んで適用する
  - Control Tower は AWSControlTowerBlueprintAccess ロールでブループリントを参照する
  - アカウント作成のときに適用する仕組み。作成後の一括変更は CfCT

### CfCT（Customizations for Control Tower）

Control Towerに後から足す別の仕組み。
- **重要ポイント**:
  - CfCT（Customizations for Control Tower）は、Control Tower に後から追加するカスタマイズの仕組み
  - アカウント作成などのライフサイクルイベントや、CodeCommit / S3 の変更を合図にパイプラインが動く
  - manifest に書いたテンプレートを StackSets で配り、SCP も配れる

### CDK Aspects

synth時に全コンストラクトをたどって検査・変更する仕組み。エラー注釈でsynthを失敗させ、デプロイ前に違反を止める。デプロイ後のコンソール変更はConfigルール＋自動修復で直す
- **重要ポイント**:
  - CDK Aspects は、synth 時にコンストラクトツリーを全部たどって、検査や変更をする仕組み
  - エラー注釈を付けると synth が失敗し、デプロイ前に違反を止められる
  - デプロイ後のコンソール変更は Config ルール＋自動修復で直す

### CfCT manifest（deploy_method: stack_set / scp）

manifest.yaml＝何をどのOU/アカウントに当てるかの一覧。deploy_method: stack_set → テンプレートをStackSetsで配布、deploy_method: scp → SCPをOrganizations APIで直接アタッチ。1つのmanifestでテンプレートとSCPを両方管理
- **重要ポイント**:
  - manifest.yaml は、何をどの OU・アカウントに当てるかの一覧
  - deploy_method: stack_set → テンプレートを StackSets で配る
  - deploy_method: scp → SCP を Organizations の API で直接アタッチする
  - 1つの manifest でテンプレートと SCP を両方管理できる

### 選択可能な検出コントロール

必須・強く推奨以外の、OUごとに有効にする検出系コントロール。
- **重要ポイント**:
  - Control Tower のコントロールは、必須・強く推奨・選択可能に分かれる
  - 選択可能な検出コントロールは、OU ごとに必要に応じて有効にする検出系のコントロール
  - 検出コントロールの中身は Control Tower が管理する Config ルール

### 検出コントロール（Config）

OUに有効化するだけ。中身はCT管理のConfigルール。非準拠イベントをEventBridge→SNSで自動通知。
- **重要ポイント**:
  - 検出コントロールは、リソースがルールに合っているかを検出する（止めはしない）
  - OU に有効化するだけで、中身は Control Tower が管理する Config ルール
  - 非準拠のイベントを EventBridge で拾い、SNS で自動通知する
  - 予防コントロール＝SCP、プロアクティブコントロール＝CloudFormation Hooks

### Security Hubカスタムアクション（手動トリガー）

人がコンソールで押したときだけEventBridgeにイベント→自動通知には使えない。
- **重要ポイント**:
  - Security Hub のカスタムアクションは、人がコンソールで検出結果を選んで押したときだけ EventBridge にイベントを送る
  - 自動通知や自動修復には使えない
  - 自動で反応したいなら、Security Hub の検出結果の取り込みイベント（Security Hub Findings - Imported）を EventBridge ルールで拾う

## コスト最適化

### Trusted Advisor

使用率の低いEC2など「無駄・リスク」をチェックして指摘する（ベストプラクティス点検）。どのサイズにすべきかの細かい提案はしない。
- **重要ポイント**:
  - Trusted Advisor は、コスト最適化、パフォーマンス、セキュリティ、耐障害性、サービスの制限などのベストプラクティスを点検する
  - 使用率の低い EC2 などの無駄を指摘する
  - どのサイズにすべきかという具体的な提案はしない（それは Compute Optimizer）

### Compute Optimizer

CloudWatchメトリクスを機械学習で分析し、EC2・ASG・EBS・Lambda・ECS on Fargateの最適なサイズ/タイプを具体的に提案（ライトサイジング）。
- **重要ポイント**:
  - Compute Optimizer は、CloudWatch メトリクスを機械学習で分析して、最適なサイズやタイプを具体的に提案する
  - 対象は EC2、ASG、EBS、Lambda、ECS on Fargate など
  - 「ライトサイジング」の提案なら Compute Optimizer

## Organizations

### ABAC（アクセス制御の属性 / aws:PrincipalTag）

Identity CenterでSAMLの値をteamなどにマッピングし、PrincipalTagとリソースタグの一致で判定する。許可セットは1つで足り、チームが増えても属性値が増えるだけ。
- **重要ポイント**:
  - ABAC は、タグなどの属性でアクセスを制御する方式
  - IAM Identity Center で SAML の属性をセッションタグに対応させ、aws:PrincipalTag とリソースのタグが一致するかで判定する
  - 許可セットは1つで済み、チームが増えても属性値が増えるだけ
  - 条件例：aws:PrincipalTag/team と aws:ResourceTag/team を StringEquals で比べる

### OrganizationAccountAccessRole

組織内で新規作成したアカウントには自動でできる。招待で入れた既存アカウントにはできないので自分で作り、管理アカウントを信頼させる。
- **重要ポイント**:
  - OrganizationAccountAccessRole は、組織内で新しく作ったアカウントに自動でできるロール
  - 管理アカウントを信頼し、管理アカウントからスイッチロールできる
  - 招待して組織に入れた既存アカウントには作られないので、自分で作って管理アカウントを信頼させる

### SCP（拒否リスト／許可リスト）

基本は拒否リスト（FullAWSAccessを残してDenyを足す）。
- **重要ポイント**:
  - SCP は権限を与えず、使える権限の上限（ガードレール）を決める
  - 基本は拒否リスト方式：FullAWSAccess を残して Deny を足す
  - 許可リスト方式にするなら FullAWSAccess を外し、許可したいものだけ Allow する
  - SCP で Allow しても、IAM 側の許可がなければ実行できない

### SCPのDeny 2つの書き方（これをDeny／これ以外をDeny）

①「これをDeny」（Action指定で特定操作を禁止）②「これ以外をDeny」（NotAction や 条件 StringNotEquals/ArnNotLike で、例外以外を禁止。例：aws:RequestedRegionが承認リージョン以外ならDeny、aws:PrincipalArnがデプロイロール以外ならDeny）。試験は「FullAWSAccessを残してDeny」が定番。
- **重要ポイント**:
  - ①「これを Deny」＝Action で特定の操作を禁止する
  - ②「これ以外を Deny」＝NotAction や条件（StringNotEquals、ArnNotLike）で、例外以外を禁止する
  - 例：aws:RequestedRegion が承認リージョン以外なら Deny、aws:PrincipalArn がデプロイロール以外なら Deny
  - FullAWSAccess を残したまま Deny を足すのが定番

### CreateAccount（管理アカウントのみ）

Organizationsで「AWSアカウントそのもの」を新しく作るAPI。管理アカウントの認証情報でしか呼べない（委任管理者も不可）。IAMユーザー/ロールはアカウントの中に作るもので別物。別アカウントから呼ぶなら管理アカウントのロールにAssumeRole。実務例：クラスメソッドなど上位の管理者にアカウント発行を頼むのはこのため
- **重要ポイント**:
  - CreateAccount は Organizations で新しい AWS アカウントを作る API
  - 管理アカウントの認証情報でしか呼べない（委任管理者も不可）
  - IAM ユーザーやロールはアカウントの中に作るもので別物
  - 別アカウントから呼ぶなら、管理アカウントのロールに AssumeRole する

### 信頼ポリシー（管理アカウントを信頼するロール）

他のアカウント（メンバー側）にロールを作り、信頼ポリシーに「管理アカウントからのスイッチロールOK」と書く。
- **重要ポイント**:
  - 信頼ポリシーは、ロールを引き受けてよい相手（プリンシパル）を書くロール側の設定
  - メンバーアカウントにロールを作り、信頼ポリシーに管理アカウント（のロール）を書けば、管理アカウントからスイッチロールできる
  - 招待したアカウントには OrganizationAccountAccessRole がないので、自分で作る

### SCPのNull条件（lambda:VpcIds）

例：lambda:VpcIdsがNull=trueならCreateFunction/UpdateFunctionConfigurationをDeny → VPCにつながないLambdaを作成前に禁止
- **重要ポイント**:
  - Null 条件演算子は、条件キーがリクエストに含まれているかを調べる
  - lambda:VpcIds が Null=true なら CreateFunction / UpdateFunctionConfiguration を Deny → VPC につながない Lambda を作成前に禁止できる
  - 作った後の検査なら Config、作る前に止めるなら SCP

### SCPは管理アカウントに効かない

Control Towerの予防的コントロールも中身はSCPなので、管理アカウントには効かない。
- **重要ポイント**:
  - SCP は管理アカウントには効かない（管理アカウントの root にも IAM にも）
  - Control Tower の予防コントロールも中身は SCP なので、管理アカウントには効かない
  - 管理アカウントを日常作業に使わないことが前提

### 同じ階層のSCPはOR、階層間はAND

同じOU（やルート）に付いたSCPは和集合。許可リストにするときは、同じ階層のFullAWSAccessを外す。
- **重要ポイント**:
  - 同じ階層（同じ OU やルート）に付いた複数の SCP は、許可の和集合として扱われる
  - ルート → OU → アカウントの階層をまたぐと、各階層で許可されたものの共通部分（AND）になる
  - 許可リスト方式にするときは、同じ階層にある FullAWSAccess を外さないと制限にならない

### aws:Ec2InstanceSourceVpc / aws:SourceVpc / aws:Ec2InstanceSourcePrivateIPv4 / aws:VpcSourceIp

一時認証情報に埋め込まれた発行元のVPC・IPと、今の呼び出しのVPC・IPを突き合わせる条件キー。外から呼ぶとSourceVpcがなく、不一致でDenyできる。
- **重要ポイント**:
  - aws:Ec2InstanceSourceVpc / aws:Ec2InstanceSourcePrivateIPv4＝ロールの認証情報を発行した EC2 の VPC・プライベート IP
  - aws:SourceVpc / aws:VpcSourceIp＝今の API 呼び出しが来た VPC・IP
  - 一時認証情報に埋め込まれた発行元と、今の呼び出し元を突き合わせ、持ち出された認証情報を拒否できる
  - 外から呼ぶと aws:SourceVpc がないので、条件の書き方に注意

### ec2:RoleDelivery

認証情報そのものの属性（IMDSv1なら1.0、v2なら2.0）。どのAPI呼び出しにも付くので、盗まれた認証情報でのS3呼び出しなどにもSCPが効く。ec2:MetadataHttpTokensは起動時のパラメータ用で、後から呼ぶAPIにはキー自体がない。
- **重要ポイント**:
  - ec2:RoleDelivery は、ロールの認証情報が IMDSv1（1.0）か IMDSv2（2.0）のどちらで取られたかを表す
  - 認証情報そのものの属性なので、その認証情報で S3 などを呼ぶときにも付き、盗まれた認証情報にも SCP が効く
  - ec2:MetadataHttpTokens はインスタンス起動時のパラメータ用で、後から呼ぶ API には付かない

### lambda:VpcIds（条件キー）

Lambdaの条件キー。
- **重要ポイント**:
  - lambda:VpcIds は、Lambda の作成・設定変更リクエストに VPC 設定があれば VPC ID が入る条件キー
  - VPC 設定がなければキーがないので、Null=true で判定できる
  - 仲間：lambda:SubnetIds、lambda:SecurityGroupIds

### AWS::ControlTower::EnabledControl

Control TowerのコントロールをOU単位でCloudFormationで宣言するリソースタイプ。Git管理＋パイプラインで適用状態をレビュー・自動反映できる
- **重要ポイント**:
  - AWS::ControlTower::EnabledControl は、Control Tower のコントロールを OU に対して有効にする CloudFormation リソース
  - Git で管理し、パイプラインで適用すれば、コントロールの状態をレビューして自動反映できる
  - TargetIdentifier（OU の ARN）と ControlIdentifier（コントロールの ARN）を指定する

### AFT（Account Factory for Terraform）

Terraformでアカウント作成＋アカウント内カスタマイズ（グローバル/アカウント別）。SCP配布の仕組みではない（SCPはOrganizations側、CTコントロール/CfCT deploy_method: scp/管理アカウントのTerraformで）
- **重要ポイント**:
  - AFT（Account Factory for Terraform）は、Terraform でアカウントの作成とアカウント内のカスタマイズを行う Control Tower 向けの仕組み
  - グローバルカスタマイズとアカウント別カスタマイズのパイプラインがある
  - SCP を配る仕組みではない（SCP は Organizations、Control Tower のコントロール、CfCT の deploy_method: scp で）

### プロアクティブコントロール（CloudFormation Hooks）

Control TowerのコントロールでCloudFormation Hooksとして動く。予防=SCP、検出=Config、プロアクティブ=Hooks
- **重要ポイント**:
  - プロアクティブコントロールは、CloudFormation Hooks として動き、スタックの作成・更新前にテンプレートを検査して非準拠のリソース作成を失敗させる
  - 予防＝SCP（API 呼び出しを拒否）、検出＝Config（作った後に検出）、プロアクティブ＝Hooks（作る前に検査）
  - CloudFormation 経由でない操作は止められない

## Systems Manager（パッチ・インベントリ）

### SSM Inventory

マネージドノードのインストール済みアプリなどを定期収集する機能。Configのマネージドルールの入力になる。
- **重要ポイント**:
  - SSM Inventory は、マネージドノードのインストール済みアプリ、ネットワーク設定、ファイルなどを定期的に集める
  - 集めたデータは S3 に同期して Athena で分析したり、Resource Data Sync で集約したりできる
  - Config のマネージドルール（ec2-managedinstance-applications-blacklisted など）の入力になる

### ec2-managedinstance-applications-blacklisted

Inventoryのアプリ名（完全一致）を見て、禁止ソフトが入っていないかを判定するConfigマネージドルール。
- **重要ポイント**:
  - Config マネージドルール。SSM Inventory で集めたアプリ名（完全一致）を見て、禁止ソフトが入っていないかを判定する
  - 前提として SSM Inventory を有効にしておく
  - 違反したら非準拠になり、EventBridge で通知や修復につなげられる

### 代替パッチソース

パッチベースラインで、Linux のパッチの取得元 yum リポジトリを差し替える設定（既定のリポジトリを置き換える。ベンダーと社内の両方を入れることも可。Linux のみ）
- **重要ポイント**:
  - パッチベースラインの代替パッチソースは、Linux のパッチ取得元の yum リポジトリを差し替える設定
  - 既定のリポジトリを置き換える。ベンダーと社内のリポジトリを両方入れることもできる
  - Linux のみ

### BaselineOverride

AWS-RunPatchBaselineのパラメータ。関連付けを変えずに、その実行だけ別のベースラインを使える。
- **重要ポイント**:
  - BaselineOverride は AWS-RunPatchBaseline のパラメータ
  - 関連付けやパッチグループの設定を変えずに、その実行だけ別のパッチベースラインを使える
  - S3 に置いた JSON ファイルでベースラインを指定する

### ハイブリッドアクティベーション

オンプレにSSM Agentを入れ、コードとIDでEC2と同じマネージドノードとして登録する仕組み。
- **重要ポイント**:
  - ハイブリッドアクティベーションは、オンプレのサーバーや他クラウドの VM を SSM のマネージドノードとして登録する仕組み
  - アクティベーションコードと ID を作り、SSM Agent に渡して登録する
  - 登録されたノードは mi- で始まる ID になる
  - 登録数の上限を設定できる

### State Manager

「この状態を保て」という関連付けを、マネージドノードにスケジュールで繰り返し適用する機能。
- **重要ポイント**:
  - State Manager は、「この状態を保て」という関連付け（Association）をスケジュールで繰り返し適用する
  - SSM ドキュメント（AWS-RunPatchBaseline、AWS-ConfigureAWSPackage など）を対象ノードに適用する
  - 設定のずれを定期的に直すのに使う
  - 1回だけの実行なら Run Command

## CloudFormation（設定の反映）

### cfn-init / cfn-hup

cfn-initはメタデータの設定を当てる。cfn-hupは常駐してメタデータの変更を見張り、cfn-initを再実行する。
- **重要ポイント**:
  - cfn-init は、インスタンスのメタデータにある AWS::CloudFormation::Init の設定（パッケージ、ファイル、サービスなど）を適用するヘルパー
  - cfn-hup は常駐してメタデータの変更を見張り、変更があれば cfn-init を再実行する
  - スタック更新で設定を変えたとき、インスタンスを作り直さずに反映できる

### AWS::CloudFormation::Init

cfn-initはメタデータの設定を当てる。cfn-hupは常駐してメタデータの変更を見張り、cfn-initを再実行する。
- **重要ポイント**:
  - AWS::CloudFormation::Init は、EC2 などのメタデータに書く設定のセクション
  - configsets で実行する config の順番を決め、packages、groups、users、sources、files、commands、services を書ける
  - 適用するのは cfn-init。ユーザーデータから cfn-init を呼ぶ

## Route 53（ルーティング）

### 重み0のレコード

加重ルーティングで重み0はふだん返さない。重み>0が全部異常のときだけ候補に入る（自身が正常なら）。アクティブ/パッシブを加重で作る。マルチバリューは正常なら全部返すので別物
- **重要ポイント**:
  - 加重ルーティングで重み 0 のレコードは、ふだん DNS の応答に返さない
  - 重みが 0 より大きいレコードが全部異常（ヘルスチェック失敗）のときだけ、重み 0 のレコードが候補になる（それ自身が正常なら）
  - 加重でアクティブ / パッシブを作れる
  - マルチバリュー回答ルーティングは、正常なレコードを全部返すので別物

## Aurora グローバルデータベース

### rds.global_db_rpo

Aurora Global DBのRPO上限（秒）。全セカンダリのラグが超えたときだけプライマリのコミットが止まる。近いセカンダリを足すと書き込みが続く
- **重要ポイント**:
  - rds.global_db_rpo は、Aurora Global Database の RPO の上限を秒で指定するクラスターパラメータ
  - すべてのセカンダリクラスターの複製ラグがこの値を超えたときだけ、プライマリの書き込み（コミット）が止まる
  - ラグの小さいセカンダリが1つでもあれば、書き込みは続く
  - RPO を守りたいときに使うが、書き込みが止まるリスクがある

## ECR

### ECRプルスルーキャッシュ

初回pull時に上流イメージをキャッシュ。push毎の自動コピーではないのでDRはクロスリージョンレプリケーション
- **重要ポイント**:
  - プルスルーキャッシュは、上流レジストリのイメージを初回 pull のときに自分の ECR へキャッシュする
  - push のたびに自動でコピーする仕組みではない
  - 上流が障害中だと未キャッシュ分は取れないので、DR にはクロスリージョンレプリケーションを使う

### AMI起動許可（Launch Permission：アカウントID／組織ARN／OU ARN）

AMI起動許可（Launch Permission）: AMIの実体は所有アカウントに置いたまま、ModifyImageAttributeで「起動していい」権限を付ける＝共有。対象はアカウントID／組織ARN／OU ARN（OUに後から入ったアカウントも自動）。RAMではAMIは共有できない。暗号化AMIはCMKのキーポリシーも共有が必要（aws/ebsは不可）。別リージョンはCopyImage。
- **重要ポイント**:
  - AMI 起動許可（Launch Permission）は、AMI の実体を所有アカウントに置いたまま、起動してよいアカウントを許可する共有
  - ModifyImageAttribute で設定し、対象はアカウント ID、組織 ARN、OU ARN（OU に後から入ったアカウントも自動で対象）
  - RAM では AMI は共有できない
  - 暗号化 AMI は CMK のキーポリシーでも共有先を許可する（aws/ebs は共有できない）
  - 別リージョンで使いたいなら CopyImage

### Image Builder ディストリビューション設定

- **重要ポイント**:
  - Image Builder のディストリビューション設定は、作った AMI やコンテナイメージをどこへ配るかを決める
  - 他リージョンへのコピー、他アカウント・OU・組織への起動許可の共有
  - 起動テンプレートの更新や、SSM パラメータへの AMI ID の書き込みもできる
  - 暗号化 AMI を配るときは kmsKeyId で配布先のキーを指定できる

### CopyPackageVersions（同一ドメイン内で昇格）

CopyPackageVersions: CodeArtifactで開発用→本番用へテスト合格版を昇格コピー。同じドメイン内のみ。本番用にアップストリームをつながない。
- **重要ポイント**:
  - CopyPackageVersions は、CodeArtifact で開発用リポジトリから本番用リポジトリへ、テストに合格したパッケージバージョンをコピーする API
  - 同じドメイン内のリポジトリ間だけでコピーできる
  - 本番用リポジトリに開発用をアップストリームとしてつながないことで、未検証の版が本番に流れないようにする

### リポジトリ作成テンプレート（ECR）

- **重要ポイント**:
  - ECR のリポジトリ作成テンプレートは、プルスルーキャッシュやレプリケーションで自動的に作られるリポジトリの設定のひな形
  - 暗号化（KMS）、タグ、ライフサイクルポリシー、リポジトリポリシーなどを指定できる
  - プレフィックスで対象のリポジトリを絞れる
  - ECR の暗号化設定は作成後に変更できないので、既存リポジトリは作り直しになる

### cdk migrate（--from-scan／--from-stack／--from-path）

cdk migrate: 既存からCDKアプリ（L1）を作る。--from-scan＝IaCジェネレーターのスキャン結果から（スタック外の手作りリソース、読み取りのみ、--filterで絞れる）／--from-stack＝既存スタックから（インポートが必要→管理下に入る）／--from-path＝テンプレートファイルから。CfnIncludeはコード化しない。
- **重要ポイント**:
  - cdk migrate は、既存のリソースやテンプレートから CDK アプリ（L1 コンストラクト）を作る
  - --from-scan＝IaC ジェネレーターのスキャン結果から（スタック外の手作りリソース、読み取りのみ、--filter で絞れる）
  - --from-stack＝既存の CloudFormation スタックから
  - --from-path＝ローカルのテンプレートファイルから
  - CfnInclude はテンプレートを CDK に取り込むが、TypeScript などのコードには変換しない

### IaCジェネレーター（既存リソースのスキャン）

- **重要ポイント**:
  - IaC ジェネレーターは、CloudFormation で管理していない既存リソースをスキャンして、テンプレートを作る機能
  - スキャンは読み取りのみ
  - 生成したテンプレートから新しいスタックを作り、リソースをインポートして管理下に入れる
  - cdk migrate --from-scan は、このスキャン結果から CDK アプリを作る

### CloudFormation Git sync

- **重要ポイント**:
  - CloudFormation の Git 同期は、Git リポジトリとスタックを同期し、マージすると自動で反映する
  - CodeConnections の接続、リポジトリリンク、デプロイファイルが必要
  - CodePipeline を作らずに済む
  - 前の状態に戻すには Git で revert する

## CloudFront

### オリジングループ（オリジンフェイルオーバー）

指定ステータス/タイムアウトでセカンダリへ同じリクエストを再送。DNS不要、オリジン2つまで
- **重要ポイント**:
  - CloudFront のオリジングループは、プライマリが指定したステータスコード（500、502、503、504 など）やタイムアウトを返すと、同じリクエストをセカンダリへ送り直す
  - オリジンは2つまで。DNS の切り替えが不要で、リクエスト単位で切り替わる
  - 優先順位で切り替えるので、レイテンシーによる振り分けはしない

## EC2

### EBS-backed

停止→起動で別ホストへ（ID・データ維持）。再起動は同じホスト
- **重要ポイント**:
  - EBS-backed インスタンスは、停止→起動で別の正常なホストへ移ることがあり、インスタンス ID と EBS のデータは維持される
  - 再起動（reboot）は同じホストのまま
  - 基盤の障害（システムステータスチェックの失敗）は、停止→起動で回復できることがある。自動で移すなら recover アクション
  - instance store-backed は停止できず、停止するとデータが消える

## Kinesis

### BisectBatchOnFunctionError

Kinesis/DynamoDB Streamsでバッチ失敗時に半分ずつ分割して再試行し、不正レコードだけをDLQへ。設定のみ・ストリーム系だけ
- **重要ポイント**:
  - BisectBatchOnFunctionError は Lambda のイベントソースマッピング（Kinesis / DynamoDB Streams）の設定
  - バッチの処理が失敗すると、バッチを半分に分けて再試行し、原因のレコードを絞り込む
  - 分割して見つけた不正レコードは、失敗時の送信先（SQS / SNS）へ送れる
  - SQS のイベントソースでは使えない

### RegisterStreamConsumer（拡張ファンアウト）

Kinesis Data Streamsに拡張ファンアウトのコンシューマーを登録するAPI。コンシューマーごとに1シャードあたり専用2MB/秒・プッシュ配信。
- **こういうときに使う**: 同じストリームを読むLambdaやアプリが増えてIteratorAgeが伸びたとき。LambdaではイベントソースマッピングのEventSourceArnにコンシューマーARNを指定する。
- **まぎらわしいもの**: ParallelizationFactor（読み取り枠は増えない）。UpdateShardCount（シャードを増やしてストリーム構成を変える）。
- **重要ポイント**:
  - RegisterStreamConsumer は、Kinesis Data Streams に拡張ファンアウトのコンシューマーを登録する API
  - 登録したコンシューマーは、1シャードあたり専用の 2MB/秒 でプッシュ配信を受ける
  - Lambda ではイベントソースマッピングの EventSourceArn にコンシューマーの ARN を指定する
  - ParallelizationFactor は読み取りの帯域を増やさない

## セキュリティ

### GuardDuty Lambda Protection

関数の実行時のネットワークの動き（不審な通信やマイニング）を見る。VPC外の関数も対象。Inspectorはデプロイ済みコードの静的な脆弱性検査で、実行時の挙動は見ない。
- **重要ポイント**:
  - GuardDuty Lambda Protection は、Lambda 関数の実行時のネットワーク通信（不審な通信、暗号資産マイニングなど）を監視する
  - VPC の外で動く関数も対象
  - Inspector はデプロイ済みのコードや依存パッケージの脆弱性を調べるもので、実行時の挙動は見ない

### Macie カスタムデータ識別子

一般的な個人情報の型にない独自形式（製品IDなど）を、正規表現とキーワードで定義して検出する。
- **重要ポイント**:
  - Macie のカスタムデータ識別子は、一般的な個人情報の型にない独自の形式（製品 ID、社員番号など）を検出するための設定
  - 正規表現とキーワード、無視する語、最大一致距離を指定する
  - 検出ジョブで使うと、S3 のオブジェクトから独自形式のデータを見つけられる

### API Gateway の mTLS（トラストストア）

Private CAでクライアント証明書を発行し、CAのルート証明書をS3のトラストストアに置いてカスタムドメインで指定する。ステージのクライアント証明書は、API Gatewayがバックエンドに自分を証明するもので方向が逆。
- **重要ポイント**:
  - API Gateway の相互 TLS（mTLS）は、カスタムドメインで有効にする
  - クライアント証明書を発行する CA の証明書（ルートや中間）を S3 にトラストストアとして置き、カスタムドメインで指定する
  - 失効した証明書はトラストストアの横に置く CRL などで拒否できる
  - ステージのクライアント証明書は、API Gateway がバックエンドに自分を証明するもので、向きが逆

### CreateGrant（AWSServiceRoleForAutoScaling）

CMKで暗号化したAMIを他アカウントのAuto Scalingが起動するには、共有先アカウントがサービスリンクロール向けにグラントを作る必要がある。AWS管理キーのキーポリシーは編集できないので共有できない。
- **重要ポイント**:
  - CMK で暗号化した AMI を別アカウントと共有し、共有先の Auto Scaling で起動するには、共有先アカウントで AWSServiceRoleForAutoScaling にグラントを作る
  - グラントは CreateGrant で作り、kms:CreateGrant が必要
  - AWS マネージドキー（aws/ebs など）はキーポリシーを編集できないので、他アカウントと共有できない
  - カスタマーマネージドキーで暗号化し、キーポリシーで共有先を許可する

## S3

### S3バケットキー（SSE-KMSのKMS呼び出し削減）

SSE-KMSで、S3がバケット単位のデータキーを一定時間使い回す → KMSリクエストが最大99%減、コストとスロットリング対策。CloudTrailのKMSイベントはバケットARN単位になる（暗号化コンテキストもバケットARN）。
- **まぎらわしいもの**: SSE-S3（KMSを使わない）、SSE-KMS単体（オブジェクトごとにKMS呼び出し）
- **重要ポイント**:
  - S3 バケットキーは、SSE-KMS でバケット単位のデータキーを S3 側で一定時間使い回す仕組み
  - KMS へのリクエストが最大99%減り、KMS のコストとスロットリングを抑えられる
  - 暗号化の強さは変わらない
  - CloudTrail の KMS イベントは、オブジェクト単位ではなくバケット ARN 単位で記録される

## KMS

### kms:ViaService（指定サービス経由だけキー使用を許可）

KMSキーポリシー/IAMの条件キー。指定サービス（例 s3.<region>.amazonaws.com）経由のリクエストだけキー使用を許可。KMS APIの直接呼び出しは拒否できる。
- **まぎらわしいもの**: kms:CallerAccount（呼び出し元アカウントで絞る）
- **重要ポイント**:
  - kms:ViaService は、KMS へのリクエストがどの AWS サービスを経由したかで絞る条件キー
  - 値は AWS 側が付けるので偽れない（例：s3.ap-northeast-1.amazonaws.com、EBS は ec2.region.amazonaws.com）
  - 指定サービス経由だけ許可すれば、KMS API の直接呼び出しを拒否できる
  - aws:CalledVia は CloudFormation などが連鎖して呼ぶとき用

## ACM

### ACM 期限近接イベント（ACM Certificate Approaching Expiration）

ACMが期限の近い証明書についてEventBridgeへ「ACM Certificate Approaching Expiration」を毎日送る（既定45日前、DaysToExpiryで変更可）。
- **まぎらわしいもの**: Configマネージドルール acm-certificate-expiration-check、AWS Health のイベント
- **重要ポイント**:
  - ACM が期限の近い証明書について、EventBridge へ「ACM Certificate Approaching Expiration」を毎日送る
  - 既定は45日前から。日数は PutAccountConfiguration の DaysBeforeExpiry で変えられる
  - インポートした証明書でも出る
  - Config の acm-certificate-expiration-check や、Health の AWS_ACM_RENEWAL_STATE_CHANGE（マネージド更新のみ）と区別

## CodeDeploy

### MinimumHealthyHosts（FLEET_PERCENT / HOST_COUNT）

デプロイ中に正常な状態で残すホストの割合または台数を指定する。FLEET_PERCENT 75なら40台のうち30台が残り、一度に最大10台を更新する。
- **こういうときに使う**: 「常にN台以上は正常に」という条件のもとで、いちばん速くデプロイしたいとき。
- **まぎらわしいもの**: HOST_COUNT（value は残す台数）、HalfAtATime（半分を残す）、OneAtATime（1台ずつ）
- **重要ポイント**:
  - MinimumHealthyHosts は、デプロイ中に正常な状態で残しておくホストの割合（FLEET_PERCENT）または台数（HOST_COUNT）
  - FLEET_PERCENT 75 なら40台のうち30台が残り、一度に更新するのは最大10台
  - HOST_COUNT の value は「残す台数」で、更新する台数ではない
  - HalfAtATime は半分を残す、OneAtATime は1台ずつ、AllAtOnce は全部同時

## Systems Manager

### {{ssm-secure:名前}}

{{ssm-secure:名前}}：SSMドキュメント（例: aws:downloadContent）でSecureStringを実行時だけ復号して参照する書き方。平文に残さない。
- **重要ポイント**:
  - SSM ドキュメント（例：aws:downloadContent）で、Parameter Store の SecureString パラメータを実行時に復号して参照する書き方
  - {{ssm-secure:パラメータ名}} と書く
  - ドキュメントやログに平文のパスワードを残さずに済む
  - 通常の {{ssm:パラメータ名}} は String 型のパラメータ用

### MaxConcurrency / MaxErrors

MaxConcurrency / MaxErrors：Run Command／State Managerの実行制御。MaxConcurrency＝同時に実行する台数（数か％）、MaxErrors＝この数を超えて失敗したら残りを止める（3なら4台目の失敗で停止）。数百台に少しずつ流したいときに使う。
- **重要ポイント**:
  - Run Command や State Manager の実行制御
  - MaxConcurrency＝同時に実行する台数（数か%）
  - MaxErrors＝この数（または%）を超えて失敗したら、残りの対象への実行を止める
  - 数百台へ少しずつ流したいときや、失敗が広がる前に止めたいときに使う

### OpsCenter / OpsItem

OpsCenter / OpsItem：Systems Managerの運用問題管理。OpsCenter＝問題を集めて管理する場所（チケット管理）、OpsItem＝1件の問題（重要度・カテゴリ・ステータスOpen/In progress/Resolved・関連リソース・関連ランブック）。CloudWatchアラームのアクション／EventBridge／Security Hubから自動作成でき、画面からAutomationランブックを実行。まぎらわしい: Explorer（OpsItem等の集計ダッシュボード）、EventBridge→LambdaでCreateOpsItem（コード保守が要る）。
- **重要ポイント**:
  - OpsCenter＝運用上の問題を集めて管理する場所。OpsItem＝1件の問題（重要度、カテゴリ、ステータス、関連リソース、関連ランブック）
  - CloudWatch アラームのアクション、EventBridge、Security Hub から自動で作れる
  - OpsItem の画面から Automation ランブックを実行して対応できる
  - Explorer は OpsItem などを集計して見るダッシュボード

### Bool / BoolIfExists（キーがないときの扱いの違い、MFA強制）

BoolIfExists：キーがあれば値で判定、キーが無ければ「一致した」扱い → Deny 文ならキー無しも止まる
- **重要ポイント**:
  - Bool＝キーの値が true / false と一致するか。キーがリクエストにないと一致しない → Deny 文なら素通り
  - BoolIfExists＝キーがあれば値で判定し、キーがなければ「一致した」扱い → Deny 文ならキーがない場合も止まる
  - MFA 強制：長期アクセスキーの CLI には aws:MultiFactorAuthPresent が付かない → BoolIfExists で止める
  - Null はキーがあるかだけを見る

### NotAction（書いたアクション以外の全部が対象、Denyと組み合わせる、MFA強制）

SCPのDenyの2つの書き方：①「これをDeny」（Action指定で特定操作を禁止）②「これ以外をDeny」（NotAction や 条件 StringNotEquals/ArnNotLike で、例外以外を禁止。例：aws:RequestedRegionが承認リージョン以外ならDeny、aws:PrincipalArnがデプロイロール以外ならDeny）。試験は「FullAWSAccessを残してDeny」が定番。
- **重要ポイント**:
  - NotAction は、書いたアクション以外のすべてが対象になる
  - Deny と組み合わせると「これ以外は拒否」になる
  - Allow と組み合わせると、書いていないアクションをすべて許可してしまうので注意
  - SCP の許可リスト方式で使うことがある

### ACMのEventBridgeイベント（Approaching Expiration＝インポート証明書でも既定45日前から毎日／Expired／Available）

ACMが証明書の状態に応じてEventBridgeに出すイベント。Approaching Expiration＝期限が近い（インポート証明書でも既定45日前から毎日）／Expired＝期限切れ／Available＝発行・更新が完了。
- **重要ポイント**:
  - ACM が証明書の状態に応じて EventBridge に出すイベント（source: aws.acm）
  - ACM Certificate Approaching Expiration＝期限が近い。インポートした証明書でも出る。既定は45日前から毎日
  - ACM Certificate Expired＝期限が切れた
  - ACM Certificate Available＝発行や更新が完了した
  - EventBridge ルール1本 → SNS で通知でき、あとから増えた証明書も自動で対象になる

### kms:ViaService（どのAWSサービス経由のリクエストかで絞る、CLI直叩きを止める）

- **重要ポイント**:
  - kms:ViaService は、KMS へのリクエストを「どの AWS サービスが代わりに送ったか」で絞る条件キー
  - 値は AWS 側が付けるので偽れない
  - 例：S3 経由だけ許可すれば、CLI で KMS を直接呼んで復号することを止められる
  - kms:CallerAccount（呼び出し元アカウント）や aws:CalledVia と区別

### ACM PutAccountConfiguration（DaysBeforeExpiryで期限接近イベントを何日前から出すか、アカウント単位、既定45日）

- **重要ポイント**:
  - PutAccountConfiguration は、ACM のアカウント（リージョン）全体の設定を変える API
  - DaysBeforeExpiry＝Approaching Expiration イベントを期限の何日前から出すか
  - 証明書ごとではなく、まとめて通知のタイミングを変えたいときに使う
  - DaysToExpiry は証明書ごとの CloudWatch メトリクスで、アラームを個別に作る必要がある

### GuardDuty Malware Protection for S3 保護プラン（バケット単位、サービスロール、結果タグGuardDutyMalwareScanStatus）

GuardDuty Malware Protection for S3の保護プラン＝スキャン対象のバケット（プレフィックス）、サービスロール、タグ付けのオン／オフを指定する設定。新規アップロードのオブジェクトをスキャンし、結果をGuardDutyMalwareScanStatusタグで付ける。
- **重要ポイント**:
  - GuardDuty Malware Protection for S3 の保護プランは、スキャンするバケット（プレフィックス）を登録する設定
  - サービスロール（オブジェクトの読み取り、タグ付け、必要なら KMS の復号）と、タグ付けのオン / オフを指定する
  - 新しくアップロードされたオブジェクトをスキャンし、結果を GuardDutyMalwareScanStatus タグ（NO_THREATS_FOUND など）で付ける
  - タグを条件にしたバケットポリシーの Deny（StringNotEquals で NO_THREATS_FOUND 以外を拒否）で、安全なものだけ読ませられる

### CloudTrail イベントセレクター／高度なイベントセレクター（eventCategory・resources.type・resources.ARN StartsWith・readOnlyで記録対象を絞る）

- **重要ポイント**:
  - イベントセレクターは、証跡が何を記録するかを決めるフィルター
  - 基本のイベントセレクターは、管理イベントのオン / オフや読み書きの別、データイベントの対象バケットなどを粗く指定する
  - 高度なイベントセレクターは、eventCategory、resources.type、resources.ARN（StartsWith など）、readOnly、eventName を組み合わせて細かく絞れる
  - 1つの証跡ではどちらか片方だけ
  - S3 の特定プレフィックスの読み取りだけを記録してコストを抑えるのに使う

## CloudWatch SLO

### CloudWatch Application Signals

アプリのリクエスト数・可用性・レイテンシーを自動で集めてSLIにし、SLOを作れるCloudWatchの機能。集計Lambdaやダッシュボードの自作が不要。
- **重要ポイント**:
  - CloudWatch Application Signals は、アプリのリクエスト数、可用性、レイテンシーを自動で集めて SLI にし、SLO を作れる機能
  - ADOT などでコードを変えずに計装できる（ECS、EKS、EC2、Lambda）
  - サービスマップで依存関係を見られる
  - Synthetics のカナリア（合成リクエスト）や X-Ray（個別のトレース）とは目的が違う

### SLO / エラーバジェット / バーンレート

SLOは目標（例: カレンダー月でリクエストの99.9%）。エラーバジェット＝残りの許容失敗量、バーンレート＝それを使う速さ。バーンレートにアラームを付けて違反の前に通知。
- **重要ポイント**:
  - SLO＝目標（例：カレンダー月でリクエストの99.9%が成功）
  - エラーバジェット＝SLO を守れる範囲で許される失敗の量
  - バーンレート＝エラーバジェットを使う速さ
  - バーンレートにアラームを付けると、SLO 違反になる前に通知できる
