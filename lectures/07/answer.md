# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.　　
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

- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`： cloudfront_distribution_id = "E1HVPR3KBWZ5IV"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！今日はどんなことをして過ごしていますか？何かお手伝いできることがあったら教えてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 31, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: d79ef001-232c-4ccd-aa23-b74d84af025e    Duration: 2812.46 ms     Billed Duration: 3213 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 399.65 ms
```

- 気づき・疑問： 講師の方も行っていたが、自分でもログイン前のAPIリクエストを行い、 HTTP/2 401 が返ってきたことを確認した。認証機能によるアクセス制御が意図通り機能していることがわかった。課金対象期間（Billed Duration）から課金計算がミリ秒単位で行われていることが分かった。


## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：  
演習では Chrome でサイトにアクセスしたが、宿題では Edge を用いてアクセスした。
アクセス後はログイン画面に必要事項を入力することで所望の LLM チャットボットにアクセスできた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：  

| 記録すること | 書く内容 |
|---|---|
| 動作 | **時刻**：2026-12-05T10:17:54.970000+00:00 ~ 2026-12-05T10:17:57.936000+00:00<br>**モデル** us.amazon.nova-lite-v1:0<br>**トークン数**："inputTokens": 9, "outputTokens": 459, "totalTokens": 468<br>**実行時間** Billed Duration: 5106 ms（Duration: 4736.67 ms, Init Duration: 368.44 ms） |
| 公開範囲 | **URL**：インターネットから誰でもログイン画面まではアクセス可能。<br>**API**：未認証の API アクセスは `HTTP/2 401` で拒否される。<br>**サインアップ**：演習で事前に作成したアカウントのみで、セルフサービスのサインアップにおける自己登録は"無効"である。|
| 構成 | **CDN**：aws_cloudfront_distribution.website, aws_cloudfront_origin_access_control.website <br>**ストレージ**：aws_s3_bucket.website, aws_s3_object.config_js, aws_s3_object.frontend["assets/index-CcxwEGk7.css"], aws_s3_object.frontend["assets/index-Y9S7VBKr.js"], aws_s3_object.index_html, aws_s3_bucket_public_access_block.website <br>**認証基盤**：aws_cognito_user.allowed[0], aws_cognito_user_pool.chatbot, aws_cognito_user_pool_client.chatbot <br> **APIの入口**：aws_api_gateway_rest_api.chatbot, aws_api_gateway_authorizer.cognito, aws_api_gateway_resource.chat, aws_api_gateway_method.chat_post, aws_api_gateway_stage.prod <br>**アプリの処理**：aws_lambda_function.chat, aws_iam_role.chat_lambda, aws_lambda_permission.api_gateway<br> **LLM API**：aws_iam_role_policy.chat_lambda_bedrock<br> **ログ**：aws_cloudwatch_log_group.chat_lambda|
| 月額試算 | **質問数（前提）**：利用者 100人 × 1日 10回 × 20日 = 月間 20,000回<br>**1回あたりのトークン数**（ログ実績）：入力 9 tokens / 出力 459 tokens<br>**単価**（`us.amazon.nova-lite-v1:0` / 100万トークンあたり）：入力 $0.06 / 出力 $0.24<br>**推論の月額**：20,000 × (9 × $0.06/1M + 459 × $0.24/1M) = **$2.214 / 月**<br> |

- AI ツールを使った箇所と、自分で確かめた範囲：
     - **AI ツールを使った箇所**：構成において、`terraform state list` の各リソース名と構成の役割との対応づけに使用した。
     - **自分で確かめた範囲**：動作ログの調査、公開範囲、月額試算を自分の手で行った。
- 気づき・疑問：
     - **気づき**：100人が1日10回（月20,000回）質問すると仮定しても、Amazon Nova Lite であれば推論コスト自体は月額約 $2.21（300円台）に収まり、低コストであることがわかった。
     - **疑問**：今回の試算では初回の短い質問をもとに計算したが、実際のチャット利用では会話履歴が蓄積して入力トークン数が増え続けるため、実運用ではトークン数をどのように工夫して削減するのか疑問に思った。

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

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-[アカウントID]-us-east-1 を削除しました。
