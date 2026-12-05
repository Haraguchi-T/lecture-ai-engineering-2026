# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：  + website_bucket_name        = (known after apply)
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：  # aws_lambda_function.chat will be created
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

```text

```

- STEP 4 の apply の最後の行：Releasing state lock. This may take a few moments...
- STEP 4 の `cloudfront_distribution_id`：E3F1MZTGSQJT5K
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：piece of information or assistance with a task, just let me know!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 72, "totalTokens": 74, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T09:02:05.665000+00:00 2026/12/05/[$LATEST]7ca169021a69406a89478bfd0a8ee87f REPORT RequestId: a78129b6-65be-4064-a267-0f830ed03dff       Duration: 6327.14 ms    Billed Duration: 6643 ms  Memory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 315.76 ms

```text

```

- 気づき・疑問：使いこなすには入力項目が多いが、エージェントが得意そうな定型作業なので任せれば精度高く実装できるのではないか。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：動作：
2026-12-05T09:15:59.007000+00:00
Using model: us.amazon.nova-lite-v1:0
"usage": {"inputTokens": 96, "outputTokens": 512, "totalTokens": 608, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
Duration: 7990.69 ms    Billed Duration: 8325 ms


公開範囲
画面の URL・API・サインアップを使えるのはallowed_emailsに登録したメールアドレスのみ。
ログインしないとmodelが応答せずHTTP/2 401　エラーになる。

構成
Lambda
aws_lambda_permission.api_gateway

S3
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html

月額試算
1 か月の質問数:自分専用なので利用者 1 人 × 1 日 20 回 × 20 日 = 400 回
1 回あたりの入力・出力のトークン数:履歴が積み重なるので入力　96+512*(0+1+2+,,,+9))/10=2400,出力:512(上限）
使ったモデル（terraform output model_id）の入力・出力の単価: 入力 $0.06/1Mトークン・出力 $0.24/1Mトークン
推論の月額 = 400 x (2400/1000000 x 0.06 + 512/1000000 x 0.24) = $0.11

- AI ツールを使った箇所と、自分で確かめた範囲：AI ツールは使っていない。
- 気づき・疑問：今回はクローズアクセスで試験したが、オープンアクセスにすると一番読むのが難しい人数が、一番スケールしやすいので試算が難しくなることが予想される。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/lambda/index.py の maxTokensを512から1024にした。初回で512tokenでは足りなかったので増やした。

- plan の差分（最後の行と、変わるリソース）：  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-05T08:50:18.287+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "4SHGGW3bfHtKB04mdg/PKizWKRLQiY0dh0X0jgaPJlg="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

- 変更の前後の結果（同じ質問での違い）：意図通り回答が長くなり、途切れなくなった。

- 戻し方と、戻した結果：git restore /workspaces/lecture-ai-engineering-2026/simplechat/lambda/index.py
出力が512tokenに戻った。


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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：simplechat-tfstate-xxxxxxxxxxxx-us-east-1
