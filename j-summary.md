# SAP暗記まとめ（全190件）

「状況 → 答え」の形。

## 分野1-クラウド向けアーキテクチャ設計

- センサーごとの順序を再送でも守り偏りも見つける → **パーティションキーにセンサーID＋SequenceNumberForOrdering＋拡張シャードレベルメトリクス**
- セッションを外に出しAZ障害でも接続先を変えない → **ValkeyのMulti-AZ＋自動フェイルオーバー＋プライマリエンドポイント**
- Kinesisを読むEC2の管理をなくす → **Lambdaのイベントソースマッピングで変換してS3へ**
- S3のCSVを標準SQLで・日付や列が増えても自動 → **Glueクローラー（スキーマ変更で更新）＋Athena**
- 承認で最長14日待つ多段処理を重複なく・履歴も → **Step Functions Standard＋.waitForTaskToken**
- Pythonのまま途中から再開・二重請求なし → **Lambda durable functionsのstep＋決済APIに冪等性キー**
- 80アカウントのイベントを中央バスへ（組織外は拒否） → **中央バスのポリシーでaws:PrincipalOrgID＋送信側ターゲットにPutEventsのロール**
- バスのリージョン障害で自動で切り替え自動で戻す → **EventBridgeグローバルエンドポイント（発行側はEndpointIdを指定）**
- EC2上のDockerのOSパッチ・容量管理をなくす → **ECS on Fargate＋Service Auto Scaling**
- 自前K8sのAPIサーバー・etcdの管理をなくしマニフェストはそのまま → **EKS＋Fargateプロファイル**
- CIDRが重なるVPC間でAPIを呼び合いIAMで認可・ログも → **VPC Lattice（RAMで共有＋認証ポリシー＋アクセスログ）**
- 止まったタスクへの接続失敗・接続ごとのメトリクス（コード変更なし） → **ECS Service Connect（外れ値検出）**
- 言語パッケージも・新しいCVEで再評価・prodだけ継続 → **ECRの拡張スキャン（prod-*はCONTINUOUS、他はSCAN_ON_PUSH）→EventBridge→SNS**
- 本番タグは最新5世代・タグなしは14日で消す → **ECRライフサイクルポリシー（prod-でimageCountMoreThan 5、untaggedでsinceImagePushed 14）**
- 不定期の急増に追従・CPU60%以下・最低2タスク → **ターゲット追跡（CPU60%、最小2・最大20）**
- 他の関数の急増から注文処理を守る（追加料金なし） → **予約済み同時実行（200）**
- 3つのサービスを1つのDNS名・443だけに → **ALBのパスベースルーティング（ターゲットグループを分ける）**
- 独自TCP・取引先に登録した送信先IPを変えない → **NLBの各AZにEIP（SubnetMappings）**
- 旧パスと新パスで同じ記事が別々にキャッシュされる → **CloudFront Functionsでviewer requestのURIを書き換え**
- ポーリングをやめ閲覧中のクライアントだけに即時通知 → **WebSocket API＋DynamoDBに接続ID＋PostToConnection**
- 購読した配送番号が変わったときだけ数秒で通知 → **WebSocket API＋DynamoDBに接続ID＋EventBridge→LambdaでPostToConnection**

## 分野1-AI/MLサービスの統合

- Bedrockのスロットリングを米国内だけで分散（事前購入なし） → **USのクロスリージョン推論プロファイル＋ルーティング先もSCPとIAMで許可**
- 共通ロールで呼ぶBedrockの料金を部門別に配賦 → **部門ごとのアプリケーション推論プロファイル＋コスト配分タグ**
- 既存のREST APIをAIエージェントに共通の方式で使わせる（OAuth必須） → **AgentCore GatewayのOpenAPIターゲット（MCP、インバウンドはCognito）**
- 3,000テナントの低頻度モデル（同じフレームワーク）を安く → **マルチモデルエンドポイント（TargetModel、S3から必要時に読み込み）**
- 1つのナレッジベースで自部門の文書だけ返す → **.metadata.jsonで部門の属性＋IDトークンの部門でequalsフィルタ**
- 変更分だけ2時間以内にナレッジベースへ・最小権限・ストアの運用なし → **EventBridge→LambdaでStartIngestionJob（対象KBのARNだけ）＋OpenSearch Serverless**

## 分野1-ハイブリッドクラウド連携

- NFSのまま・書いたらすぐS3に・よく読む分はローカルで速く → **S3 File Gateway（キャッシュディスク＋共有パスのDNSを向け替え）**
- 増え続けるアカウントからオンプレの名前を引く（DNS用の部品は増やさない） → **共有アカウントにアウトバウンドEP＋転送ルールをRAMで組織に共有**
- 工場の外に出せない・数ミリ秒・EC2とEBSのまま・保守はAWS → **Outpostsラック（ローカルゲートウェイ）**
- 工場の既存サーバーを既存ECSと同じ手順で管理（追加のハードウェアなし） → **ECS Anywhere（SSMハイブリッドアクティベーション＋EXTERNAL）**

## 分野1-データ・ストレージ・データベース設計

- MSKのイベントを1分以内にRedshiftで（中間ストレージなし） → **ストリーミング取り込み（外部スキーマFROM MSK＋マテリアライズドビュー）**
- SaaSの前日差分を毎日Parquetで（APIの保守なし） → **AppFlow（日次スケジュール＋増分転送、Parquet・日付パーティション）**
- キーで1件読んで更新・直前の書き込みを必ず読む・書き込みを水平に → **DynamoDB（値の種類が多いキー＋ConsistentReadのGetItem）**
- 40億行×5表の結合集計を業務と分けて速く（前日分で可） → **Redshift（列指向・MPP）＋DMSで日次移行**
- AZ障害でも人手なしで書き込みを続ける（同一リージョン） → **RDSのMulti-AZ DBインスタンス配置（同期スタンバイ）**
- 3AZのEC2で共有・POSIXとロック・1AZが止まっても → **EFSのRegional（各AZにマウントターゲット）**
- 毎日数百万件の画像をHTTPSで個別に取得・複数AZ・容量管理なし → **S3汎用バケット（S3 Standard）**
- 増え続けるテーブルを列の制限付きで他アカウントへ（付与漏れなし） → **LF-Tag（データベースに付けて継承、個人情報列は上書き）でタグ式に付与**
- 相手に行を見せず突合して集計だけ・少人数は出さない → **Clean Roomsの集計分析ルール（結合キーのみ＋最小集計しきい値）**

## 分野2-アイデンティティのセキュリティ

- IdPでの追加・異動・退職を手作業なしで全アカウントへ → **Identity Center（IDソース＝外部IdP、SAML＋SCIM自動プロビジョニング）**
- 自部門タグのリソースだけ・部門が増えても許可は1つ → **Identity CenterのABAC（部門属性→Department）＋PrincipalTagとResourceTagの一致**
- サインインした利用者に自分の分だけS3・DynamoDBを直接触らせる → **IDプールの認証済みロール＋${cognito-identity.amazonaws.com:sub}（aws:useridは全員同じ）**
- 取引先システムごとに参照だけ・更新もを分ける（コードなし） → **クライアント認証情報付与＋カスタムスコープ＋メソッドごとの認可スコープ**
- プロジェクトが毎月増えてもポリシーは1つ → **SAMLのセッションタグ＋ResourceTagとPrincipalTagの一致（ABAC）**
- 共通ロールのままリクエストごとにテナントを分ける → **AssumeRoleのセッションポリシーでプレフィックスを絞る**
- 認証情報が漏れても決まったVPCからしかS3を読ませない → **バケットポリシーでaws:SourceVpce不一致を拒否**
- 組織の外から届くリソースを全アカウントで見つける → **信頼ゾーン＝組織の外部アクセスアナライザー（リージョンごと）**
- オンプレのサーバーにキーを置かず社内CAの証明書で → **IAM Roles Anywhere（トラストアンカー＋CN条件）**
- Roles Anywhereで特定のCAの証明書にだけロールを使わせる → **信頼ポリシーでaws:SourceArn＝そのアンカー**

## 分野2-暗号化とキー管理

- KMSキーの鍵素材を180日ごとに更新（キーIDは変えない） → **自動ローテーションでRotationPeriodInDays＝180**
- SSE-KMSのKMSリクエスト料金を下げる（コード変更なし） → **S3バケットキー（既存分はコピーし直し）**
- CloudFront→ALBまで両区間TLS・自動更新 → **ACMでus-east-1（CloudFront用）とALBのリージョンに公開証明書**
- クライアント証明書のない接続をALBで切る → **ALBの相互TLS検証モード＋信頼ストア**
- 鍵素材は自社アカウントの専用HSMだけ・KMS統合は維持 → **CloudHSMキーストア（2AZ以上のクラスター）**
- 署名鍵を専用HSMに・管理者と利用者を分離・HSM内部の操作を1年保管 → **CloudHSM（CO/CU）＋監査ログ（CloudWatch Logs）**
- 15年後も偽造されない署名（量子計算機対策） → **KMSのML_DSAキー（SIGN_VERIFY）**
- 大きな成果物をML-DSAで署名（中身はKMSに送らない） → **trを含めてμを計算しEXTERNAL_MUで署名**
- 今の通信を将来解読させない → **SDKのCRTクライアントでハイブリッド耐量子TLS（ML-KEM）＋CloudTrailのtlsDetailsで監視**

## 分野2-マルチアカウントのガバナンス

- 管理外のOUのアカウントをまとめてControl Tower配下に → **Register OU（失敗分はRe-Register）**
- 全アカウント・全リージョンのConfigを1か所で（追加作業なし） → **委任管理者で組織ソースのアグリゲーター**
- 組織のセキュリティログを共通スキーマで1か所に・見せる範囲を絞る → **Security Lake（OCSF＋クエリサブスクライバー）**
- TGWを組織で共有・ルーティングはネットワークチームだけ → **RAMの組織共有（招待なし）＋関連付けと伝播は所有者**
- 各アカウントのVPCを1つのTGWに・ルーティングは触らせない → **RAMでTGWを組織に共有**
- TGWを組織外の1社にだけ共有 → **RAMでallowExternalPrincipals＝true＋そのアカウントIDを指定（招待の承諾が要る）**
- リソースポリシーの書き方に関係なく組織外を拒否 → **RCP（SCPは組織内のプリンシパルにしか効かない）**
- OU配下で特定の操作だけ禁止 → **そのOUに拒否のSCP（FullAWSAccessは全階層に残す）**
- 全アカウントに同じConfigルール・メンバーは変更不可 → **組織のConfigルール（リージョンごとに作成）**
- Configの違反を数分で無人修正・再試行も制御 → **Configの自動修復（SSM Automation＋試行回数・間隔）**
- OUごとに違うSecurity Hubの標準を全リージョンに強制 → **中央設定＋OUごとの設定ポリシー**
- 全アカウント・複数リージョンで脆弱性スキャン → **リージョンごとにInspectorの委任管理者＋自動有効化**
- エージェントを入れられないEC2の脆弱性評価 → **Inspectorのハイブリッドスキャン（エージェントレス）**
- 組織全体・複数リージョンのパッチ方針を統一 → **Quick Setupのパッチポリシー**

## 分野2-コンプライアンス要件

- SSE-KMSのオブジェクトが複製されない → **SseKmsEncryptedObjectsを有効化＋宛先キーの指定＋ロールにDecrypt/Encrypt**
- 漏れた認証情報でもVPCの外からKMSで復号させない → **キーポリシーでaws:SourceVpce不一致を拒否**
- 特定のバケットの読み書きを誰がいつ・7年間改ざん不可 → **高度なイベントセレクターでデータイベントを絞る＋Object Lockコンプライアンス**
- 鍵は自社DCのHSMに・復号ごとに自社で可否を判断 → **KMSの外部キーストア（XKS）**
- 国外リージョンにリソースを作らせない → **ルートにリージョン拒否のSCP（グローバルサービスは除外）**
- 誰にも消させない7年保管（延長は可） → **Object Lockのコンプライアンスモード（デフォルト保持）**
- Bedrockの入出力（大きいもの・画像も）を7年・自社キーで → **モデル呼び出しログをS3へ（SSE-KMS）＋Athena**
- 全アカウントのAPI記録を消せない形で7年・改変なしを証明 → **組織の証跡＋Object Lockコンプライアンス＋整合性検証**
- 特定プレフィックスの読み書きだけを欠けなく安く記録 → **高度なイベントセレクター（resources.ARN StartsWith）**
- 国内1リージョンのまま別アカウントへ自動複製 → **同一リージョンレプリケーション（SRR）＋所有者の上書き**
- バックアップのコピー先をEU内に限定（別リージョン復元は維持） → **コピー先をEU内のボールトに変更＋域外の既存分は削除**
- 推論をEU内に限ったままスロットリングを減らす → **eu.の地理的クロスリージョン推論＋SCPで転送先も許可**
- 全アカウントにBAAを確実に適用（今後の分も） → **Artifactの組織契約を管理アカウントで受諾**
- 社内規程のチェック一式を全アカウントに・過去時点の設定を証拠に → **組織のコンフォーマンスパック＋アグリゲーター＋構成履歴**
- 監査人にAWSのSOC 2レポートだけ渡す → **Artifactのレポート系アクションを対象ARNに限定（契約系は許さない）**
- 同じネットワーク内でも呼び出し元のサービスごとに認可 → **VPC LatticeのAWS_IAM認証＋認証ポリシーでロールを指定**
- AZ障害の緩和策を実際に起こして検証・自動中断 → **FISの実験テンプレート（停止条件＋ログ）**

## 分野2-セキュリティと責任あるAI

- RAGの根拠なし・質問とずれた回答を届く前に止める（文書は毎月変わる） → **コンテキストグラウンディングチェック（グラウンディング＋関連性）**
- アプリごとに違うBedrockモデルだけを許す → **アプリごとに実行ロールを分けてResourceを承認モデルのARNに**
- エージェントにSaaSは本人の権限で・S3は1バケットだけ → **AgentCore Identityの3LOトークン＋バケットを絞った実行ロール**
- 最長3日の人の承認をポーリングなしで待つ → **Standardワークフローの.waitForTaskToken＋SendTaskSuccess/Failure＋タイムアウト**
- 承認の期限切れで上長へ、さらに期限切れで却下 → **タスクのTimeoutSeconds＋CatchでStates.Timeoutを捕まえて分岐（Retryは同じタスクの再実行）**

## 分野3-料金モデルに基づく設計

- 短時間・冪等・大量のワークフローの料金を下げる → **非同期Expressワークフロー（遷移課金をやめる）**
- SQS→Lambdaの呼び出し回数を減らし、失敗分だけ再処理 → **バッチウィンドウ＋BatchSize拡大＋ReportBatchItemFailures**
- 月1回のピークを無視した縮小推奨を防ぐ → **Compute Optimizerの分析期間を32日に（組織レベルの推奨設定）**
- 日時は告知されるが不定期の急増に先回り → **1回限りのスケジュールアクションで開始前に最小・希望容量を上げる**
- 翌朝までに大量の要約がそろえばよい → **Bedrockのバッチ推論（オンデマンドより割安・再試行も任せられる）**
- 毎回同じ長い先頭部分の入力料金を下げる（品質は変えない） → **プロンプトキャッシュ（共通部分の直後にcachePoint）**
- 散発的な推論・アイドルが長い・数秒の遅れは可 → **SageMakerのサーバーレス推論（プロビジョニングされた同時実行なし）**

## 分野3-コスト配分と可視化

- Auto ScalingのEBSボリュームが未タグになる → **起動テンプレートのTagSpecificationsでinstanceとvolumeの両方にタグ**
- 組織全体のリソース単位・時間単位の明細を長期保存しSQLで分析（列を絞る） → **管理アカウントのData Exports（CUR 2.0・Parquet）＋Athena**
- 直近14日のEC2をインスタンス別・1時間単位でコンソールで見る → **Cost Explorerの時間単位のリソースレベルデータを有効化**
- 特定のタグキーがない作成を作成時点で拒否 → **SCPでaws:RequestTag/キーのNull条件がtrueならDeny**
- タグの値を組織で統一し、既存の誤ったタグも自動で直す → **タグポリシー＋Configのrequired-tags＋SSM Automationの自動修復**
- 共有のECS（EC2）インスタンス費用をタスクのCPU・メモリで部門に配る → **ECSの分割コスト配賦データ（CUR）**
- 同じBedrockモデルの費用をチーム別にCURで分けたい → **チームごとのアプリケーション推論プロファイル＋コスト配分タグ**
- 月末に予算を超える見込みを月の途中で知らせる → **AWS BudgetsのFORECASTEDしきい値（ACTUALは超えてから）**
- 予算を決められない環境で、いつもと違う支出増を原因つきでSlackへ → **Cost Anomaly Detection（サービス・アカウントのモニター）**

## 分野3-ストレージとデータベースのコスト

- いつ再参照されるか予測できない・ミリ秒で読みたい → **S3 Intelligent-Tiering（アーカイブ層は有効にしない）**
- IOPSのために容量を水増ししたgp2 → **実データに合った容量のgp3を新規作成して性能は別に設定（縮小はできないので移行）**
- 過剰なプロビジョンドIOPSのio1を止めずに安く → **実測でピークを確かめてElastic Volumesでgp3へオンライン変更**
- I/Oが多いAurora（I/O費用が総額の25%超）で負荷は一定 → **I/O-Optimizedに切り替え＋RDSリザーブドDBインスタンス**
- EBSスナップショットを直近は短期・監査用は長期で安く → **DLMで日次（14日）と月次（archive層・7年）の2スケジュール**
- CloudWatch Logsの保存費用が増える・監査ログは7年 → **保持期間を30日に＋監査ログだけS3へエクスポートしてDeep Archive**
- ログの特定の行が一定数を超えたら通知（基盤なし） → **メトリクスフィルター＋CloudWatchアラーム＋SNS**

## 分野4-移行戦略

- 通信関係が不明な多数のサーバーをウェーブで移す → **AWS Transformのdiscovery toolで実際の接続から依存関係を見て、密結合したものは同じウェーブに**
- 経験のないチームの移行波計画 → **依存関係でグループ化し、依存が少なく重要度・難度の低いものを最初の波に（重要系は後）**
- 検出ツールの収集漏れ（認証情報・隔離セグメント） → **エラーを確認して直し再収集、残りはCSVでインベントリに追加**
- 改修せずサーバーごと移す・テストしてから短い停止で切り替え → **Application Migration Service（継続レプリケーション＋テスト起動）**
- 異なるDBへ移行・ストアドプロシージャも変換・停止を短く → **SCTでスキーマ変換＋DMSのfull-load-and-cdc**
- Lambdaの大量接続でDBの接続数が尽きる・フェイルオーバーで接続エラー・コード変更最小 → **AuroraにRDS Proxy**
- VM上のステートレスなWebアプリをコンテナ化・OSとホストの管理をなくす → **ECS on Fargate＋ターゲット追跡**
- cronのバッチ（15分以内）をサーバーなしで・日本時間指定・失敗は再試行して残す → **Lambda＋EventBridge Scheduler（タイムゾーン指定・再試行・DLQ）**
- 内容で振り分ける非同期配信・後から追加したサービスが30日前までさかのぼる → **EventBridgeのアーカイブとリプレイ**
- メインフレームのCOBOLをJavaへ・設計書なし・段階移行と動作一致の確認 → **AWS Transform for mainframe（分析→分割・ウェーブ計画→Java化→テスト→IaC）**
- SQL ServerからAurora PostgreSQLへ・アプリは書き換えない → **Babelfish＋T-SQLのDDLをTDSエンドポイントで実行＋DMSでデータ**

## 分野4-災害対策

- 数秒のRPO・待機は安く・過去時点からも復旧・本番に影響せず訓練 → **Elastic Disaster Recovery（MGNは移行用で過去時点に戻せない）**
- RTOの達成を業務再開まで含めて監査に示す → **DB切り替え・EC2起動・外部依存先の確認・DNS切り替えの全工程を演習で実行して実測**
- オンプレのサーバー群のDR・RPO秒単位・平常時は安く・更新のたびの見直しなし → **Elastic Disaster Recovery**
- DRSで切り替えた後、オンプレのVMwareへ差分を戻す → **DRS Failback Client（Start reversed replicationはAWS内の場合）**
- DRSの複製が止まっていても気付けない → **DescribeSourceServersのlagDurationを定期取得してCloudWatchアラーム**
- 障害の種類ごとにRTO/RPOを満たすかと改善案を構成変更のたびに → **Resilience Hub（回復性ポリシーで評価＋推奨事項）**
- 多段の復旧手順を自動化・指定の承認者による承認記録・手順ごとの記録 → **Systems Manager Automation＋aws:approve（Approvers・MinRequiredApprovals）**
- Resilience Hubの推奨の復旧手順と監視を複数アカウントに同じ内容で → **SOP推奨とアラーム推奨をCloudFormationテンプレートで出力して展開**
- 取引先がIPを許可リストに登録・DNSキャッシュに左右されずに自動切り替え・段階的に戻す → **Global Accelerator（静的IP＋ヘルスチェック＋トラフィックダイヤル）**
- 推定値でなく実際の復旧時間を四半期ごとに繰り返し測る → **Resilience Hub推奨のFIS実験テンプレート（停止条件付き）**
- アプリ単位でDR目標を日次に再評価・逸脱と構成変更を通知 → **Resilience Hubの日次自動評価＋ドリフト通知**
- DR先でECRのイメージを主リージョンなしで取得 → **ECRのクロスリージョンレプリケーション＋バックフィル＋タスク定義をDR先のURIに変更**

## 分野4-事業継続とレジリエンス

- Route 53のフェイルオーバーを速くしたい（しきい値は下げない） → **10秒間隔のヘルスチェックを新規作成（間隔は作成後に変えられない）＋TTL短縮**
- Aurora Global Databaseで予期しないリージョン障害・構成は作り直したくない → **FailoverGlobalCluster（AllowDataLoss）。Switchoverは平常時用**
- アプリがハングしてもEC2ステータスは正常で置き換わらない → **Auto ScalingでELBヘルスチェックを有効化**
- 管理者・ルートが侵害されてもバックアップを消させない・保持範囲を強制・最初の数日だけ修正可 → **Vault Lockのコンプライアンスモード（ChangeableForDays）**
- EBSスナップショットをルートが侵害されても期間中は削除させない → **スナップショットロックのコンプライアンスモード（ごみ箱は削除後の復元）**
- 障害実験中に指標が悪化したら自動で中断 → **FIS実験テンプレートのstopConditionsにCloudWatchアラーム**

## 分野5-Infrastructure as Code

- プログラミング言語でIaCを書きたい・宣言的テンプレートと変更セットの承認は維持 → **CDK（cdk synthで合成してCloudFormationの変更セットで展開）**
- コンソールでの手動変更をリソース・プロパティ単位で洗い出す → **DetectStackDrift＋DescribeStackResourceDrifts（NOT_CHECKEDも確認）**
- CloudFormationで非準拠のリソースを作る前に止める（テンプレート改修なし） → **CloudFormation Hook（FailureMode: FAIL）**
- 誰にも実行させない操作と、既存リソースの違反の一覧報告 → **予防はSCP、検出・報告はConfigルール＋アグリゲーター**
- CloudFormationにDBパスワードを平文で通さず定期更新 → **Secrets Manager（自動ローテーション）＋{{resolve:secretsmanager}}動的参照**
- OUに入ったアカウントへ自動展開・外れたら削除 → **StackSets（サービスマネージド権限）の自動デプロイ＋「スタックを削除」**
- StackSetsの更新の影響を最小にして最初の失敗で止める → **SEQUENTIAL＋RegionOrder＋MaxConcurrentCount 1＋FailureToleranceCount 0**

## 分野5-CI/CDとDevSecOps

- ECSで本番前に同じALBのテストトラフィックで検証してから切り替え・すぐ戻す → **ECS (Blue/Green)アクション＋CodeDeploy（テストリスナー）**
- CodeBuildからプライベートなRDSと公開npmの両方に届かせる → **VPC設定でプライベートサブネット＋NATゲートウェイ（ENIにパブリックIPは付かない）**
- OS・言語パッケージの既知の脆弱性でイメージの昇格を止める → **ECRの拡張スキャン（Inspector）＋findingSeverityCountsでパイプラインのゲート**
- イメージの出所を証明し、脆弱性を継続的に評価する → **AWS SignerとNotationで署名＋EKSで検証、ECRの拡張スキャン（継続スキャン）**
- 展開後に公開されたCVEを稼働中のイメージで判明時点に検出 → **ECRの拡張スキャンをCONTINUOUS_SCAN＋EventBridgeで修復パイプライン**
- 同じパイプラインから別リージョンにもデプロイ（成果物の受け渡し保証・各リージョンで暗号化） → **artifactStoresでリージョンごとの成果物ストアを登録**
- モデル切り替え前に品質を定量比較（評価基盤は作らない） → **Bedrock Evaluationsで同じデータセット・同じ指標の評価ジョブを両モデルに**
- 大半は機械で採点し、業務判断が必要な設問だけ人に → **Bedrock Evaluationsの自動評価ジョブ＋人間による評価ジョブの併用**
- Lambdaを10%で一定時間検証→残りを一括、異常なら自動で戻す → **CodeDeployのLambdaCanary＋アラーム連動の自動ロールバック**

## 分野5-オブザーバビリティと監視

- 計装をオープン標準に統一し、送信先は設定だけで変える → **ADOT SDKで計装＋ADOT Collectorのパイプライン（awsxray・awsemfエクスポーター）**
- SQSをまたいで同じトレースIDで追う → **X-Ray SDKでSQSクライアントを計装し、AWSTraceHeaderシステム属性で伝搬**
- 集計はメトリクス・個別の検索はログに分ける（高カーディナリティの値はディメンションにしない） → **EMFのDimensionSetを絞り、顧客IDはプロパティ＋Logs Insights**
- Fargateで個々のタスク・コンテナの高負荷を特定し、新しいクラスターにも自動適用 → **アカウント設定でContainer Insightsをenhanced**
- Container Insightsで見えている再起動・メモリの異常を自動通知 → **ContainerInsights名前空間のメトリクスにアラーム＋SNS**
- 新しいロググループも含めて全アカウントのログを中央へ流す → **アカウントレベルのサブスクリプションフィルターポリシー＋CloudWatch Logsの送信先**
- 大量ログを7年保管し、古いものは12時間以内に取り出せればよい → **FirehoseでS3に集めてライフサイクルでGlacier Deep Archive**
- ルートユーザーも含めて保持期間中は誰も消せないログ → **S3 Object Lockのコンプライアンスモード**
- 連鎖するアラームの通知を1件にまとめ、保守中は止める（個別の状態は残す） → **複合アラーム（AlarmRuleにAND/OR/NOT ALARM）**
- アラームから承認付きの複数手順の修復をコードなしで自動化 → **EventBridge＋Systems Manager Automation（aws:runCommand・aws:approve）**
- SageMakerエンドポイントの遅延を推論・サービス側・通信に分ける → **ModelLatencyとOverheadLatency、その合計とクライアント側の応答時間の差が通信**
- SageMakerのコンテナ内の遅延の上位1%を監視 → **ModelLatencyのp99（単位はマイクロ秒なので300ms＝300,000）**
- AIエージェントのモデル呼び出しとツール呼び出しを因果関係つきで追う → **ADOT（OpenTelemetry）で計装＋Transaction Search＋AgentCore Observability**
- 実際の利用者のブラウザ体験を国・端末別に安く分析（未ログインが多い） → **CloudWatch RUM＋Cognitoの未認証ロール＋セッションサンプリング**
- 実利用者のブラウザの遅延をバックエンドまで同じトレースで追う → **CloudWatch RUMのX-Ray連携＋addXRayTraceIdHeaderを有効化**
- 顧客視点の可用性目標を数値で追い、未達の兆候を早く知る → **CloudWatch SLO（リクエストベースSLI＝非5xxの割合）＋エラーバジェットの消費率アラーム**
- 「99%を1秒以内」の目標を28日で追う → **Application SignalsのSLO（p99レイテンシー）＋エラーバジェットの消費率アラーム**
- 1つのSLOで急なエラー増加と緩やかな悪化を区別して早期検知 → **短い窓と長い窓の2つのバーンレート（しきい値を変える）**

## 分野5-運用の自動化

- サービスクォータの使用率80%で通知（上限変更に自動追従） → **AWS/Usageメトリクス÷SERVICE_QUOTA関数のメトリクス数式アラーム**
- 組織全体のHealthイベントを中央で受けて自動対応 → **Healthの組織ビュー＋委任管理者＋EventBridge（aws.health）**
- 大量のインスタンスへの修復を一部ずつ・失敗が増えたら止める → **Systems Manager Automationのレート制御（MaxConcurrency・MaxErrors）**
- ECSのローリング更新で不具合のイメージを自動で戻す → **デプロイサーキットブレーカー（rollback=true）**
- SQS→Lambdaの同時実行を絞ってDBを守る（スロットリングでDLQに落とさない） → **イベントソースマッピングのMaximumConcurrency**
- 毎日の決まった山に、起動の遅いインスタンスを事前に用意（時刻は変わる） → **予測スケーリング（予測とスケーリングモード）＋ターゲット追跡**
- ALBでunhealthyなのにAuto Scalingが置き換えない → **HealthCheckTypeをELBに＋ヘルスチェックの猶予期間**
- 組織の多数アカウント・リージョンへ管理アカウントを使わず段階的に一括実行 → **Systems Managerの委任管理者＋Automationのマルチアカウント・マルチリージョン実行**
- 検出結果から承認を挟んで隔離を自動実行（承認アプリは作らない） → **EventBridge＋Systems Manager Automation（aws:approve→aws:executeAwsApi）**
