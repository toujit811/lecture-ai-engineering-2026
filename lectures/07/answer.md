# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Releasing state lock. This may take a few moments...
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-0b4b13661944ed87b9cb73c7aa"
- STEP 4 の `cloudfront_distribution_id`："E2BLKTMMKB633G"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T19:30:23.703000+00:00 2026/12/06/[$LATEST]9b508fdb9ee94fd987d513e747ccffd4 Using model: us.amazon.nova-lite-v1:0
2026-12-06T19:30:24.475000+00:00 2026/12/06/[$LATEST]9b508fdb9ee94fd987d513e747ccffd4 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いができますか？質問や話したいことがあれば、どうぞお知らせください。元気ですか？😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 30, "totalTokens": 32, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T19:30:24.484000+00:00 2026/12/06/[$LATEST]9b508fdb9ee94fd987d513e747ccffd4 REPORT RequestId: 8e45ec08-897c-4de2-ba48-8b1ba3be08ac    Duration: 2487.25 ms    Billed Duration: 2811 ms    Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 323.38 ms
2026-12-06T19:37:15.246000+00:00 2026/12/06/[$LATEST]f5ad67e36da94577a7a817112529315e Using model: us.amazon.nova-lite-v1:0
2026-12-06T19:37:18.722000+00:00 2026/12/06/[$LATEST]f5ad67e36da94577a7a817112529315e Bedrock response: {"output": {"message": {"content": [{"text": "おすすめの映画、本、音楽、レストランなど、具体的に何をおすすめしてほしいですか？興味がある分野やジャンルを教えていただければ、それに合わせたおすすめをいくつか紹介できます。例えば：\n\n### 映画\n1. **アニメ映画**\n   - 『千と千尋の神隠し』 - 宮崎駿監督作品\n   - 『君の名は。』 - 新海誠監督作品\n\n2. **ドラマ**\n   - 『ブレイキング・バッド』 - 主人公の麻薬製造者への変貌が描かれるサスペンスドラマ\n   - 『チェルノブイリ』 - チェルノブイリ原発事故を描いたヒューマンドラマ\n\n### 本\n1. **小説**\n   - 『1Q84』 - 村上春樹\n   - 『ハリー・ポッター』シリーズ - J.K.ローリング\n\n2. **ノンフィクション**\n   - 『サピエンス全史』 - ユヴァル・ノア・ハラリ\n   - 『マンガで分かる人体の仕組み』 - 高田紗千子\n\n### 音楽\n1. **ポップス**\n   - Taylor Swift - 『Folklore』\n   - Billie Eilish - 『When We All Fall Asleep, Where Do We Go?』\n\n2. **クラシック**\n   - ベートーヴェン: 交響曲第9番\n   - モーツァルト: ピアノ協奏曲第21番\n\n### レストラン\n1. **和食**\n   - 東京・すみれ - 伝統的な懐石料理を提供\n   - 京都・菊乃井 - 京料理の名店\n\n2. **イタリアン**\n   - 東京・リストランテ・ダ・カンテ - 本格的なイタリアンを楽しめる\n   - 大阪・リストランテ・アズーロ - 大阪城近くにある人気のイタリアン\n\n何か特定の分野やジャンルがあれば、さらに詳しい情報をお伝えできます！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 459, "totalTokens": 462, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T19:37:18.726000+00:00 2026/12/06/[$LATEST]f5ad67e36da94577a7a817112529315e REPORT RequestId: 68b11ee1-01a5-4af0-b03c-e9ab383a33a1    Duration: 5369.79 ms    Billed Duration: 5731 ms    Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 360.89 ms
2026-12-06T19:37:30.459000+00:00 2026/12/06/[$LATEST]f5ad67e36da94577a7a817112529315e Using model: us.amazon.nova-lite-v1:0
2026-12-06T19:37:34.397000+00:00 2026/12/06/[$LATEST]f5ad67e36da94577a7a817112529315e Bedrock response: {"output": {"message": {"content": [{"text": "スマートフォンのおすすめは、利用目的や予算によって大きく変わります。以下に、様々な用途に合わせたおすすめのスマートフォンを紹介します。\n\n### ハイエンドモデル\n- **iPhone 14 Pro Max**\n  - 性能：A16 Bionicチップ搭載\n  - カメラ：48MP + 12MP + 12MP トリプルカメラシステム\n  - ディスプレイ：6.7インチ Super Retina XDR ディスプレイ\n  - バッテリー：約4,352mAh\n\n- **Samsung Galaxy S23 Ultra**\n  - 性能：Snapdragon 8 Gen 2 / Exynos 2200\n  - カメラ：200MP + 12MP + 10MP + 10MP クアッドカメラシステム\n  - ディスプレイ：6.8インチ Dynamic AMOLED 2X ディスプレイ\n  - バッテリー：5,000mAh\n\n### ミッドレンジモデル\n- **Google Pixel 6a**\n  - 性能：Google Tensor\n  - カメラ：12.2MP + 12MP デュアルカメラシステム\n  - ディスプレイ：6.1インチ OLED ディスプレイ\n  - バッテリー：約4,410mAh\n\n- **Samsung Galaxy A54 5G**\n  - 性能：Exynos 1380\n  - カメラ：50MP + 8MP + 5MP + 2MP クアッドカメラシステム\n  - ディスプレイ：6.4インチ Super AMOLED ディスプレイ\n  - バッテリー：5,000mAh\n\n### エントリーモデル\n- **iPhone SE (2022)**\n  - 性能：A15 Bionicチップ搭載\n  - カメラ：12MP + 12MP デュアルカメラシステム\n  - ディスプレイ：4.7インチ Retina HD ディスプレイ\n  - バッテリー：約1,821mAh\n\n- **OPPO A54**\n  - 性能：MediaTek Helio P35\n  - カメラ：48MP + 2MP + 2MP + 2MP クアッドカメラシステム\n  - ディスプレイ：6.5インチ IPS"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 471, "outputTokens": 512, "totalTokens": 983, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T19:37:34.400000+00:00 2026/12/06/[$LATEST]f5ad67e36da94577a7a817112529315e REPORT RequestId: 13cdb33c-e9d4-417e-929c-abc6aae77fb2    Duration: 3941.18 ms    Billed Duration: 3942 ms    Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  - Terraformを使用して、AWS上にチャットアプリをデプロイした。
  - ブラウザからチャットアプリにログインし、質問に対して回答が返ることを確認した。
  - AWS CLIを使用してCloudWatch Logsから実行ログを取得した。
  - curlコマンドを使用して、認証情報を持たない利用者からのAPIアクセスが拒否されることを確認した。
  - terraform state listを使用して、構築されたAWSリソースを確認した。
  - AWSマネジメントコンソールのCognitoを開き、自分のアカウントのみが登録されていることを確認した。
  - 実行ログのトークン数を基に、月額の推論料金を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **① 動作**

  チャットアプリから2回質問を行い、正常に回答が返ることを確認した。CloudWatch Logsから取得した結果は以下のとおりである。

  | 項目 | 1回目 | 2回目 |
  |---|---|---|
  | 質問 | 今日の天気は？ | 今人気の映画は |
  | 実行日 | 2026/12/07 | 2026/12/07 |
  | 実行時刻（JST） | 05:01:17 | 05:02:08 |
  | 使用モデル | Amazon Nova Lite | Amazon Nova Lite |
  | 入力トークン数 | 7 | 93 |
  | 出力トークン数 | 78 | 305 |
  | 合計トークン数 | 85 | 398 |
  | Lambda実行時間 | 3265.33 ms | 2403.58 ms |
  | 割当メモリ | 128 MB | 128 MB |
  | 最大使用メモリ | 90 MB | 90 MB |
  | 終了理由 | end_turn | end_turn |

  使用したモデルID：`us.amazon.nova-lite-v1:0`

  2回目の質問では、過去の会話履歴が入力に含まれるため、入力トークン数が増加したと考えられる。

  **② 公開範囲**

  - チャットアプリのログイン画面はインターネット上に公開されている。
  - Amazon Cognitoによるユーザー認証が必要であり、登録されている利用者のみがチャット機能を利用できる。
  - AWSマネジメントコンソールのCognitoのユーザー一覧を確認したところ、自分のアカウントのみが登録されていた。
  - 教材の構成では、利用者による新規アカウント登録は禁止されている。ただし、管理コンソール上のセルフサービスサインアップ設定は未確認である。
  - 認証情報を付与せずにcurlコマンドでAPIを呼び出した結果、HTTPステータスコード401が返された。

  **③ 構成**

  terraform state listを実行し、Terraformで管理されている36個のリソースを確認した。

  | AWSサービス | リソース数 | 役割 |
  |---|---:|---|
  | Amazon CloudFront | 2 | Web画面の配信 |
  | Amazon S3 | 8 | Web画面のファイル保存・アクセス制御 |
  | Amazon Cognito | 3 | ユーザー登録・認証 |
  | Amazon API Gateway | 17 | APIの受付・認証制御 |
  | AWS Lambda | 2 | アプリケーション処理・実行許可 |
  | AWS IAM | 3 | AWSサービスのアクセス権限管理 |
  | Amazon CloudWatch Logs | 1 | 実行ログの保存 |
  | 合計 | 36 | |

  Amazon Bedrockは、Lambdaから呼び出され、質問に対する回答を生成する役割を担っている。

  また、上記のリソースとは別に、Terraformのstateを保存するためのS3バケットが存在する。

  **④ 月額試算**

  以下の利用条件を仮定した。

  | 項目 | 設定値 |
  |---|---:|
  | 利用者数 | 100人 |
  | 1人あたりの質問数 | 10回/日 |
  | 月間利用日数 | 20日 |
  | 月間質問数 | 20,000回 |
  | 平均入力トークン数 | 50 |
  | 平均出力トークン数 | 191.5 |

  平均入力トークン数：

  (7 + 93) / 2 = 50

  平均出力トークン数：

  (78 + 305) / 2 = 191.5

  Amazon Nova Liteの推論単価は、AWS公式技術ブログに掲載された参考値を使用した。

  | 項目 | 1,000トークンあたりの単価 |
  |---|---:|
  | 入力 | 0.00006 USD |
  | 出力 | 0.00024 USD |

  月額入力料金：

  20,000 × 50 / 1,000 × 0.00006 = 0.0600 USD

  月額出力料金：

  20,000 × 191.5 / 1,000 × 0.00024 = 0.9192 USD

  月額推論料金：

  0.0600 + 0.9192 = 0.9792 USD

  以上より、月額の推論料金は約0.98ドルと試算された。

  参考資料：
  - https://aws.amazon.com/bedrock/pricing/
  - https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/

- AI ツールを使った箇所と、自分で確かめた範囲：

  ChatGPTを使用して、AWS CLIの操作方法、CloudWatch Logsの取得方法、AWSマネジメントコンソールの確認方法、取得したログの整理、月額料金の試算および提出内容の整理について支援を受けた。

  チャットアプリへのログイン、質問の送信、回答の確認、AWS CLIおよびTerraformのコマンド実行、認証エラーの確認、AWSリソース一覧の取得、Cognitoの登録ユーザーの確認については、自分で操作して結果を確認した。

- 気づき・疑問：
  - 講義で１から教えてくれながら設定できたが、何もないところから調べながら一から構築するのは、初めての人にはかなりキツイ作業であることがわかった。講義を見ながらでもどうやっていいかわからない箇所もあり、調べながらやっと構築できた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：estroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
