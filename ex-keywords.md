# exキーワード（特に大事）

14語

## ECR

### ECRプルスルーキャッシュ

- **重要ポイント**:
  - 上流レジストリ（ECR Public、Docker Hub、Quay、GitHub Container Registry など）を登録し、初回 pull のときに自分の ECR へキャッシュする
  - 上流と通信するのは ECR 自身なので、閉じた VPC のクライアントに外への経路は不要
  - 上流が落ちると未キャッシュ分は取れないので、DR にはクロスリージョンレプリケーションを使う
  - 認証が要る上流は Secrets Manager のシークレットを使う
- **メモ**: 上流レジストリのイメージを初回pull時に自分のECRへキャッシュ。上流が落ちると未キャッシュ分は取れないのでDRはクロスリージョンレプリケーション

## CloudFront

### オリジングループ（オリジンフェイルオーバー）

- **重要ポイント**:
  - CloudFront のオリジングループは、プライマリとセカンダリの2つのオリジンを持つ
  - プライマリが指定したステータスコード（500、502、503、504 など）やタイムアウトを返すと、同じリクエストをセカンダリへ送り直す
  - DNS の切り替えが不要で、リクエスト単位で切り替わる
  - 優先順位で切り替えるので、レイテンシーによる振り分けはしない
- **メモ**: プライマリが指定ステータス(502/504等)やタイムアウトのとき同じリクエストをセカンダリへ再送。DNS不要・リクエスト単位。オリジンは2つまで、優先順位で切替（レイテンシー振り分けはしない）

## EC2

### EBS-backed（EBSから起動するインスタンス）

- **重要ポイント**:
  - EBS-backed インスタンスは、停止→起動で別の正常なホストへ移ることがあり、インスタンス ID と EBS のデータは維持される
  - 再起動（reboot）は同じホストのまま
  - 基盤の障害は停止→起動で回復できることがある。自動で移すなら CloudWatch アラームの recover アクション
  - instance store-backed は停止できず、停止するとデータが消える
- **メモ**: 停止→起動で別の正常なホストへ移る（ID・データ維持）。再起動は同じホスト。instance store-backedは停止不可・データ消える

## Kinesis

### 拡張ファンアウト

- **重要ポイント**:
  - 拡張ファンアウトは、登録したコンシューマーごとに1シャードあたり専用の 2MB/秒 を割り当てる
  - HTTP/2 のプッシュ配信で、標準の GetRecords（共有 2MB/秒、ポーリング）より低遅延
  - 登録は RegisterStreamConsumer
  - 読み取り帯域を増やすもので、再試行やエラーの切り分けとは関係ない
- **メモ**: コンシューマーごとに専用2MB/秒・プッシュ型で低遅延。再試行やエラー切り分けとは無関係

### BisectBatchOnFunctionError

- **重要ポイント**:
  - Lambda のイベントソースマッピング（Kinesis / DynamoDB Streams）の設定
  - バッチの処理が失敗すると、バッチを半分に分けて再試行し、原因のレコードを絞り込む
  - 分割して見つけた不正レコードは、失敗時の送信先（SQS / SNS）へ送れる
  - SQS のイベントソースでは使えない
- **メモ**: バッチ失敗時に二分割して再試行→不正レコードだけDLQへ。ストリーム系(Kinesis/DynamoDB Streams)のみ

## ECS

### デプロイサーキットブレーカー

- **重要ポイント**:
  - ECS のデプロイサーキットブレーカーは、ローリング更新中にタスクの起動失敗を数えてデプロイを失敗にする
  - rollback を true にすると、直前の正常なデプロイ（COMPLETED）へ自動で戻す
  - デプロイアラームを設定すると、CloudWatch アラームの ALARM でもデプロイを失敗にできる
  - CodeDeploy の blue/green では、CodeDeploy デプロイグループの自動ロールバックを使う
- **メモ**: ローリング更新中にタスク起動失敗やデプロイアラームでデプロイを止め、直前の正常なリビジョンへ自動ロールバック。CodeDeployのblue/greenとは別

## CDK

### CDK Aspects

- **重要ポイント**:
  - CDK Aspects は、synth 時にコンストラクトツリーを全部たどって、検査や変更（タグ付けなど）をする仕組み
  - エラー注釈を付けると synth が失敗し、デプロイ前に違反を止められる
  - デプロイ後にコンソールなどで直接変えられた分は止められない → Config ルール＋自動修復で直す
  - 単体テスト用の assertions モジュールとは別
- **メモ**: synth時にコンストラクトを全部たどって検査。違反にエラー注釈を付けるとsynthが失敗→デプロイ前に止める。デプロイ後の変更はConfigルール＋自動修復

## Control Tower

### AFC（Account Factoryのカスタマイズ）

- **重要ポイント**:
  - AFC（Account Factory Customizations）は、ハブアカウントの Service Catalog 製品をブループリントにして、アカウント作成時に選んで適用する
  - Control Tower は AWSControlTowerBlueprintAccess ロールでブループリントを参照する
  - アカウント作成と同時に適用する仕組み
  - 作成後のアカウントへの一括カスタマイズは CfCT
- **メモ**: ハブアカウントのService Catalog製品をブループリントにして、アカウント作成時に選んで適用

### CfCT（Customizations for Control Tower）

- **重要ポイント**:
  - CfCT（Customizations for Control Tower）は、Control Tower に後から追加するカスタマイズの仕組み
  - アカウント作成などのライフサイクルイベントや、設定リポジトリの変更を合図にパイプラインが動く
  - manifest に書いたテンプレートを StackSets で配る
  - manifest の deploy_method: scp で SCP も配れる
- **メモ**: 後から足す仕組み。ライフサイクルイベントでパイプラインが動き、manifestに書いたテンプレートをStackSets（またはSCP）で配る

## CodeBuild

### ローカルキャッシュ

- **重要ポイント**:
  - ローカルキャッシュはビルドホスト上に置く。LOCAL_SOURCE_CACHE（Git ソース）/ LOCAL_DOCKER_LAYER_CACHE（Docker レイヤー、特権モード必須）/ LOCAL_CUSTOM_CACHE（paths のディレクトリ）
  - S3 キャッシュは S3 に置くので、ビルドホストが変わっても使える（保存料・転送あり）
  - レジストリキャッシュは ECR に置いたイメージを --cache-from で使う
  - 「キャッシュの保存料を増やしたくない」ならローカルキャッシュ
- **メモ**: ビルドホスト上に置くキャッシュ。SOURCE=Gitソース、DOCKER_LAYER=Dockerレイヤー（特権モード必須）、CUSTOM=pathsのディレクトリ。保存料・転送なし。S3キャッシュ／レジストリキャッシュ（ECR --cache-from）と区別

## S3

### S3バケットキー（S3 Bucket Key）

- **重要ポイント**:
  - S3 バケットキーは、SSE-KMS でバケット単位のデータキーを S3 側で一定時間使い回す仕組み
  - KMS へのリクエストが最大99%減り、KMS のコストとスロットリングを抑えられる
  - 暗号化の強さは変わらない
  - CloudTrail の KMS イベントは、オブジェクト単位ではなくバケット ARN 単位で記録される
- **メモ**: SSE-KMSで、バケット単位のデータキーをS3側で一定時間使い回す仕組み。KMSへのリクエストが減ってKMSのコストとスロットリングを抑えられる。暗号化の強さは変わらない。CloudTrailのKMSイベントはオブジェクト単位でなくバケットARN単位になる

## KMS

### kms:ViaService

- **重要ポイント**:
  - kms:ViaService は、KMS へのリクエストがどの AWS サービスを経由したかで絞る条件キー
  - 値は AWS 側が付けるので偽れない（例：s3.ap-northeast-1.amazonaws.com）
  - 指定サービス経由だけ許可すれば、KMS API の直接呼び出し（CLI など）を拒否できる
  - kms:CallerAccount は呼び出し元アカウントで絞る条件キー
- **メモ**: KMSキーポリシー/IAMの条件キー。指定サービス（例 s3.<region>.amazonaws.com）経由のリクエストだけキー使用を許可し、KMS APIの直接呼び出しは拒否できる。kms:CallerAccount（呼び出し元アカウントで絞る）と区別

## ACM

### ACM Certificate Approaching Expiration イベント

- **重要ポイント**:
  - ACM が期限の近い証明書について、EventBridge へ「ACM Certificate Approaching Expiration」を毎日送る
  - 既定は45日前から。日数は PutAccountConfiguration の DaysBeforeExpiry で変えられる
  - インポートした証明書は自動更新されないが、このイベントは出る
  - EventBridge ルール → SNS / Lambda で通知・対応。Config の acm-certificate-expiration-check や AWS Health の通知と区別
- **メモ**: ACMが証明書の期限切れが近づくと（既定45日前から毎日、DaysToExpiryで日数変更可）EventBridgeにイベントを送る。EventBridgeルール→SNS/Lambdaで通知・対応。Configのacm-certificate-expiration-checkやAWS Healthの通知と区別。インポート証明書は自動更新されないので特に重要

## CodeDeploy

### MinimumHealthyHosts FLEET_PERCENT 75

- **重要ポイント**:
  - MinimumHealthyHosts は、デプロイ中に正常な状態で残しておくホストの割合（FLEET_PERCENT）または台数（HOST_COUNT）
  - FLEET_PERCENT 75 なら40台のうち30台が残り、一度に更新するのは最大10台
  - HOST_COUNT の value は「残す台数」で、更新する台数ではない
  - HalfAtATime は半分しか残さないので、40台なら20台まで減る
- **メモ**: 全体の75%を正常のまま残す設定。40台なら30台が残って、一度に最大10台を更新する。HOST_COUNT の value は残す台数。HalfAtATime は半分を残すだけなので、20台まで減る
