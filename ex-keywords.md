# exキーワード（特に大事）

14語

## ECR

### ECRプルスルーキャッシュ

- **メモ**: 上流レジストリのイメージを初回pull時に自分のECRへキャッシュ。上流が落ちると未キャッシュ分は取れないのでDRはクロスリージョンレプリケーション

## CloudFront

### オリジングループ（オリジンフェイルオーバー）

- **メモ**: プライマリが指定ステータス(502/504等)やタイムアウトのとき同じリクエストをセカンダリへ再送。DNS不要・リクエスト単位。オリジンは2つまで、優先順位で切替（レイテンシー振り分けはしない）

## EC2

### EBS-backed（EBSから起動するインスタンス）

- **メモ**: 停止→起動で別の正常なホストへ移る（ID・データ維持）。再起動は同じホスト。instance store-backedは停止不可・データ消える

## Kinesis

### 拡張ファンアウト

- **メモ**: コンシューマーごとに専用2MB/秒・プッシュ型で低遅延。再試行やエラー切り分けとは無関係

### BisectBatchOnFunctionError

- **メモ**: バッチ失敗時に二分割して再試行→不正レコードだけDLQへ。ストリーム系(Kinesis/DynamoDB Streams)のみ

## ECS

### デプロイサーキットブレーカー

- **メモ**: ローリング更新中にタスク起動失敗やデプロイアラームでデプロイを止め、直前の正常なリビジョンへ自動ロールバック。CodeDeployのblue/greenとは別

## CDK

### CDK Aspects

- **メモ**: synth時にコンストラクトを全部たどって検査。違反にエラー注釈を付けるとsynthが失敗→デプロイ前に止める。デプロイ後の変更はConfigルール＋自動修復

## Control Tower

### AFC（Account Factoryのカスタマイズ）

- **メモ**: ハブアカウントのService Catalog製品をブループリントにして、アカウント作成時に選んで適用

### CfCT（Customizations for Control Tower）

- **メモ**: 後から足す仕組み。ライフサイクルイベントでパイプラインが動き、manifestに書いたテンプレートをStackSets（またはSCP）で配る

## CodeBuild

### ローカルキャッシュ

- **メモ**: ビルドホスト上に置くキャッシュ。SOURCE=Gitソース、DOCKER_LAYER=Dockerレイヤー（特権モード必須）、CUSTOM=pathsのディレクトリ。保存料・転送なし。S3キャッシュ／レジストリキャッシュ（ECR --cache-from）と区別

## S3

### S3バケットキー（S3 Bucket Key）

- **メモ**: SSE-KMSで、バケット単位のデータキーをS3側で一定時間使い回す仕組み。KMSへのリクエストが減ってKMSのコストとスロットリングを抑えられる。暗号化の強さは変わらない。CloudTrailのKMSイベントはオブジェクト単位でなくバケットARN単位になる

## KMS

### kms:ViaService

- **メモ**: KMSキーポリシー/IAMの条件キー。指定サービス（例 s3.<region>.amazonaws.com）経由のリクエストだけキー使用を許可し、KMS APIの直接呼び出しは拒否できる。kms:CallerAccount（呼び出し元アカウントで絞る）と区別

## ACM

### ACM Certificate Approaching Expiration イベント

- **メモ**: ACMが証明書の期限切れが近づくと（既定45日前から毎日、DaysToExpiryで日数変更可）EventBridgeにイベントを送る。EventBridgeルール→SNS/Lambdaで通知・対応。Configのacm-certificate-expiration-checkやAWS Healthの通知と区別。インポート証明書は自動更新されないので特に重要

## CodeDeploy

### MinimumHealthyHosts FLEET_PERCENT 75

- **メモ**: 全体の75%を正常のまま残す設定。40台なら30台が残って、一度に最大10台を更新する。HOST_COUNT の value は残す台数。HalfAtATime は半分を残すだけなので、20台まで減る
