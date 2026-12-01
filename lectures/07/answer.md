# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1F0KN2NMCYKBW
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T15:13:42.503000+00:00 2026/12/01/[$LATEST]8a9768169f954b11b536b4523d07e8c9 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いが必要ですか？何か質問や話したいことがありましたら、遠慮なく教えてくださいね。楽しい時間を過ごしましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 38, "totalTokens": 41, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T15:13:42.506000+00:00 2026/12/01/[$LATEST]8a9768169f954b11b536b4523d07e8c9 REPORT RequestId: abf43a70-3d88-4f2f-8cad-74c67c4b1154     Duration: 3116.67 ms    Billed Duration: 3414 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 296.63 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：STEP 5 までデプロイ・動作確認したチャットアプリについて、ログからの実測値確認、公開範囲の整理、`terraform state list` によるリソース構成の対応づけ、および Amazon Bedrock（Nova Lite）の月額推論コストの試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：
    - 実行時刻：2026-12-01T15:13:42Z
    - 使用モデル：`us.amazon.nova-lite-v1:0`
    - トークン数：入力 3 tokens / 出力 38 tokens（合計 41 tokens）
    - 実行時間：`Duration: 3116.67 ms`（コールドスタート `Init Duration: 296.63 ms` を含む）、メモリ使用量：90 MB / 128 MB
  - **公開範囲**：
    - 画面（CloudFront）：URL を知っていればログイン画面自体は開けるが、サインアップ機能はなく、`allowed_emails` で Cognito に事前登録されたユーザーしかログインできない。
    - API（API Gateway）：Cognito の認証トークンがないアクセスは `401 Unauthorized` で拒否され、Lambda は実行されない。
  - **構成**：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_object.frontend_files`、`aws_s3_object.config_js`、`aws_s3_object.index_html`
    - 利用者の認証：`aws_cognito_user_pool.main`、`aws_cognito_user_pool_client.main`、`aws_cognito_user.allowed`
    - API の入口：`aws_api_gateway_rest_api.chat`、`aws_api_gateway_stage.prod`、`aws_api_gateway_integration.chat_post` など
    - アプリの処理・回答生成・ログ：`aws_lambda_function.chat`、`aws_iam_role_policy.chat_lambda_bedrock`、`aws_cloudwatch_log_group.chat_lambda`
  - **月額試算**：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 ＝ 月間 20,000 回の質問。1 回あたりのトークン数は実測値（入力 3 tokens、出力 38 tokens）を使用。
    - 単価（Amazon Nova Lite / us-east-1 オンデマンド）：入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークン。
    - 計算式：20,000 回 ×（3 × $0.06 + 38 × $0.24）÷ 1,000,000 ＝ **$0.186 / 月（約 28 円）**
    - 補足：実際のチャットでは過去の会話履歴も毎回の入力トークンに加算されるためこれより増加する。また、無料利用枠を超える場合は Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用料が別途発生する。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：月額試算の計算式の整理および構成リソースの役割ごとの分類整理に AI を活用した。
  - 自分で確かめた範囲：`terraform state list` による実リソースの確認、CloudWatch Logs の実測トークン数・実行時間の確認、および AWS 公式料金ページでの単価確認は自分で行った。
- 気づき・疑問：テキストのみの短いやりとりであれば Bedrock の推論コスト自体は月間 2 万回でも数十円程度と非常に安価に抑えられる一方、会話履歴が長くなった場合の入力トークン増加や、周辺インフラ（API Gateway / CloudFront 等）の課金体系も含めて設計する必要があると感じた。

### 実装 の記録

- **変更理由**：応答速度およびトークン消費量・コストの違いを比較検証するため、使用モデルを標準の `us.amazon.nova-lite-v1:0` からより軽量・高速な `us.amazon.nova-micro-v1:0` へ変更した。
- **変更箇所**：`simplechat/terraform/terraform.tfvars` の `model_id` を `"us.amazon.nova-micro-v1:0"` に変更。
- **plan の差分**：
  - 最終行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 差分内容：`aws_lambda_function.chat` がインプレース更新（`update in-place`）となり、環境変数 `MODEL_ID` のみが `"us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` に変更されることを確認した（リソースの削除や再作成はなし）。
- **再デプロイ後の動作結果（ログの実測値）**：
  - 実行時刻：`2026-12-01T15:38:02Z`
  - 使用モデル：`us.amazon.nova-micro-v1:0`
  - トークン数：入力 2 tokens / 出力 37 tokens（合計 39 tokens）
  - 実行時間：`Duration: 2627.01 ms`（コールドスタート `Init Duration: 364.24 ms` を含む）、メモリ使用量：90 MB / 128 MB
  - 比較所感：同じ「こんにちは」の送信に対して、変更前（Nova Lite：`Duration: 3116.67 ms`）よりも短い実行時間で自然な日本語の応答が返ることを確認した。
- **戻し方と確認結果**：
  - `terraform.tfvars` の `model_id` を元の `"us.amazon.nova-lite-v1:0"` に書き直して保存した。
  - `terraform plan -out=day7.tfplan` で `Plan: 0 to add, 1 to change, 0 to destroy.`（`MODEL_ID` が `nova-lite` に戻る差分のみ）であることを確認し、`terraform apply day7.tfplan` を実行して元の状態へ復元した。
  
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
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
