# exキーワード（特に大事）

14語

## ECR

### ECRプルスルーキャッシュ

上流レジストリ（ECR Public、Docker Hub など）のイメージを、初回 pull のときに自分の ECR へキャッシュする。
- 上流と通信するのは ECR 自身なので、閉じた VPC のクライアントに外への経路は不要
- 上流が落ちると未キャッシュ分は取れない。DR はクロスリージョンレプリケーション
- 認証が要る上流は Secrets Manager のシークレットを使う

## CloudFront

### オリジングループ（オリジンフェイルオーバー）

CloudFront でプライマリとセカンダリの2つのオリジンを持ち、失敗時に切り替える。
- プライマリが指定ステータス（500/502/503/504 など）やタイムアウトを返すと、同じリクエストをセカンダリへ再送
- DNS の切り替えが不要で、リクエスト単位で切り替わる
- 優先順位で切り替えるので、レイテンシーによる振り分けはしない

## EC2

### EBS-backed（EBSから起動するインスタンス）

停止→起動で別の正常なホストへ移ることがあり、インスタンス ID と EBS のデータは維持される。
- 再起動（reboot）は同じホストのまま
- 基盤の障害は停止→起動で回復できることがある。自動で移すなら CloudWatch アラームの recover アクション
- instance store-backed は停止できず、停止するとデータが消える

## Kinesis

### 拡張ファンアウト

登録したコンシューマーごとに、1シャードあたり専用の 2MB/秒 を割り当てる。
- HTTP/2 のプッシュ配信で、標準の GetRecords（共有 2MB/秒、ポーリング）より低遅延
- 登録は RegisterStreamConsumer
- 読み取り帯域を増やすもので、再試行やエラーの切り分けとは関係ない

### BisectBatchOnFunctionError

Lambda のイベントソースマッピング（Kinesis / DynamoDB Streams）で、失敗したバッチを半分に分けて再試行し、原因のレコードを絞り込む。
- 見つけた不正レコードは、失敗時の送信先（SQS / SNS）へ送れる
- SQS のイベントソースでは使えない

## ECS

### デプロイサーキットブレーカー

ECS のローリング更新中にタスクの起動失敗を数え、デプロイを失敗にする。
- rollback を true にすると、直前の正常なデプロイ（COMPLETED）へ自動で戻す
- デプロイアラームを設定すると、CloudWatch アラームの ALARM でもデプロイを失敗にできる
- CodeDeploy の blue/green では、デプロイグループの自動ロールバックを使う

## CDK

### CDK Aspects

synth 時にコンストラクトツリーを全部たどって、検査や変更（タグ付けなど）をする仕組み。
- エラー注釈を付けると synth が失敗し、デプロイ前に違反を止められる
- デプロイ後に直接変えられた分は止められない → Config ルール＋自動修復
- 単体テスト用の assertions モジュールとは別

## Control Tower

### AFC（Account Factoryのカスタマイズ）

ハブアカウントの Service Catalog 製品をブループリントにして、アカウント作成時に選んで適用する。
- Control Tower は AWSControlTowerBlueprintAccess ロールでブループリントを参照する
- 作成後のアカウントへの一括カスタマイズは CfCT

### CfCT（Customizations for Control Tower）

Control Tower に後から追加するカスタマイズの仕組み。
- ライフサイクルイベントや設定リポジトリの変更を合図にパイプラインが動く
- manifest に書いたテンプレートを StackSets で配る
- manifest の deploy_method: scp で SCP も配れる

## CodeBuild

### ローカルキャッシュ

CodeBuild のビルドホスト上に置くキャッシュ。保存料・転送がかからない。
- LOCAL_SOURCE_CACHE＝Git ソース、LOCAL_DOCKER_LAYER_CACHE＝Docker レイヤー（特権モード必須）、LOCAL_CUSTOM_CACHE＝paths のディレクトリ
- S3 キャッシュはホストが変わっても使える（保存料・転送あり）
- レジストリキャッシュは ECR のイメージを --cache-from で使う

## S3

### S3バケットキー（S3 Bucket Key）

SSE-KMS で、バケット単位のデータキーを S3 側で一定時間使い回す仕組み。
- KMS へのリクエストが最大99%減り、コストとスロットリングを抑えられる。暗号化の強さは変わらない
- CloudTrail の KMS イベントは、オブジェクト単位ではなくバケット ARN 単位で記録される

## KMS

### kms:ViaService

KMS へのリクエストが、どの AWS サービスを経由したかで絞る条件キー。
- 値は AWS 側が付けるので偽れない（例：s3.ap-northeast-1.amazonaws.com）
- 指定サービス経由だけ許可すれば、KMS API の直接呼び出し（CLI など）を拒否できる
- kms:CallerAccount は呼び出し元アカウントで絞る条件キー

## ACM

### ACM Certificate Approaching Expiration イベント

期限の近い証明書について、ACM が EventBridge へ毎日送るイベント。
- 既定は45日前から。日数は PutAccountConfiguration の DaysBeforeExpiry で変えられる
- インポートした証明書は自動更新されないが、このイベントは出る
- EventBridge ルール → SNS / Lambda で通知・対応する

## CodeDeploy

### MinimumHealthyHosts FLEET_PERCENT 75

デプロイ中に正常な状態で残すホストを、全体の75%にする設定。
- 40台なら30台が残り、一度に更新するのは最大10台
- HOST_COUNT の value は「残す台数」で、更新する台数ではない
- HalfAtATime は半分しか残さないので、40台なら20台まで減る
