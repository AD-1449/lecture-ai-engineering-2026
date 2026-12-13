# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：# aws_lambda_function.chat will be created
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```text

```

- STEP 4 の apply の最後の行：Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E362TUIY4DOM1X"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
content-type: application/json
content-length: 26
date: Sat, 12 Dec 2026 00:30:41 GMT
x-amz-apigw-id: IPxTzFk_oAMEf9A=
x-amzn-requestid: 705eb473-d83f-4084-882a-c0134859cb94
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1 238a028f249e948a8fac0c24a08a8c90.cloudfront.net (CloudFront)
x-amz-cf-pop: SIN3-P2
x-amz-cf-id: tTwcDSSvAPosIBxr3bmdGm3_h-LBjwCcPUWij33XXhm09tTDy_I2Zw==
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：Bedrock response: {"output": {"message": {"content": [{"text": "「Bedrock」は英語で「岩盤」や「基盤」を意味します。具体的な意味は使用される文脈によって異なりますが、一般的な意味は以下の通りです：\n\n1. **地質学**:\n   - 地表下の固い岩盤。土や堆積物が無い、地表下の固体の岩を指します。これは地層の最下層を指すことが多く、地盤の安定性に影響を与えます。\n\n2. **比喩的な意味**:\n   - 「基盤」や「根本」といった意味で使用されることがあります。例えば、組織やシステムの最も基本的な部分や、考え方の根本的な基盤を指します。例えば、「The bedrock of our company's success」は「会社の成功の基盤」を意味します。\n\n3. **モジュラーリソースパック**:\n   - Minecraftのようなゲームで、「Bedrock Edition」という名前が使われることがあります。これはゲームの異なるバージョンを指し、Java Editionと対比されます。\n\nこれらの意味を理解することで、「Bedrock」がどのような状況で使用されるかがより明確になるでしょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 233, "outputTokens": 254, "totalTokens": 487, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

```text

```

- 気づき・疑問：正しい答えは返していない

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：質問の回答に使ったトークン数から月額料金を試算、使ったモデルはus.amazon.nova-lite-v1:0
実行できるのはログインした人のみ（自分のメールアドレス）
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html
が表を作るリソース
今回の質問で使用したトークン数　"inputTokens": 233, "outputTokens": 254, "totalTokens": 487,

入力: 1,000トークンあたり $0.00006
出力: 1,000トークンあたり $0.00024

おなじトークン数を使用する質問を10人が1日に10回行い、1か月(30日)使った場合。

＄0.225



- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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
