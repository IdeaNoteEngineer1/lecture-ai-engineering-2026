# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
aws_lambda_function.chat will be created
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
- STEP 4 の `cloudfront_distribution_id`：E34Y4J0H4C5GVU
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
 Using model: us.amazon.nova-lite-v1:0
 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば、どんどん聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 25, "totalTokens": 27, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
 REPORT RequestId: f7e8d902-e50d-4ed6-bca3-53ba12f62a53    Duration: 2461.86 ms    Billed Duration: 2797 ms        Memory Size: 128 MBMax Memory Used: 90 MB  Init Duration: 334.69 ms
```

- 気づき・疑問：

## 宿題

- どこまで進んだか：基礎
- やったこと：Terraformで配布のチャットアプリをAWSにデプロイし、ログイン、チャットの応答、未認証時のAPIの動作を確認した。
- 基礎の記録
- 動作：ログイン後に「こんにちは」と送り、回答が返った。CloudWatchの［2026-12-08T05:52:25.963000+00:00］の記録では、モデルは `us.amazon.nova-lite-v1:0`、入力2トークン、出力25トークン、Lambdaの実行時間は2,461.86 msだった。
- 公開範囲：URLを開くとログイン画面が表示される。ログイン対象は設定したメールアドレスに限られ、画面からの新規登録はできない。認証情報を付けずにチャットAPIを呼ぶと `HTTP/2 401` が返った。
- 構成：CloudFrontがS3にある画面を配信し、Cognitoが利用者を認証する。API Gatewayが認証情報を確認し、LambdaがBedrockのNova Liteを呼び出す。実行ログはCloudWatch Logsに残る。
- 月額試算：利用者100人が1日10回、月20日使うと仮定し、月20,000回とした。今回の実測値を1回あたり入力2・出力25トークンとし、100万トークンあたり入力0.06米ドル、出力0.24米ドルで計算した。`20,000 × (2 × 0.06 + 25 × 0.24) ÷ 1,000,000 = 0.1224米ドル/月`。無料枠を差し引く前のBedrock推論費用で、配信・保存・ログなどの料金は含めていない。
- AIツールを使った箇所と、自分で確かめた範囲：AIに手順の整理と費用計算を手伝ってもらった。コマンドの実行、planとapplyの結果、ログイン、チャットの応答、401、ログは自分で確認した。
- 気づき・疑問：今回は短い質問1回の実測値で試算した。会話が続くと過去のやり取りも入力に含まれるため、実際の利用に近い費用を見積もるには、何往復かした場合のトークン数も測りたい。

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
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
