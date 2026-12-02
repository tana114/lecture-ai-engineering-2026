# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： 
Plan: 36 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + api_gateway_url            = (known after apply)
  + aws_account_id             = "<ACCOUNT_ID>"
  + aws_region                 = "us-east-1"
  + chat_api_endpoint          = (known after apply)
  + chat_lambda_function_name  = "simplechat-chat"
  + cloudfront_distribution_id = (known after apply)
  + cloudfront_url             = (known after apply)
  + model_id                   = "us.amazon.nova-lite-v1:0"
  + user_pool_client_id        = (known after apply)
  + user_pool_id               = (known after apply)
  + website_bucket_name        = (known after apply)

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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
      + source_code_hash               = "i2+E1BjWjPbR/epVBL9zyipYNUwFNI/aiULW4oGIrTw="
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

  # aws_lambda_permission.api_gateway will be created
  + resource "aws_lambda_permission" "api_gateway" {
      + action              = "lambda:InvokeFunction"
      + function_name       = "simplechat-chat"
      + id                  = (known after apply)
      + principal           = "apigateway.amazonaws.com"
      + region              = "us-east-1"
      + source_arn          = (known after apply)
      + statement_id        = "AllowAPIGatewayInvoke"
      + statement_id_prefix = (known after apply)
    }

  # aws_s3_bucket.website will be created
  + resource "aws_s3_bucket" "website" {
      + acceleration_status         = (known after apply)
      + acl                         = (known after apply)
      + arn                         = (known after apply)
      + bucket                      = (known after apply)
      + bucket_domain_name          = (known after apply)
      + bucket_namespace            = (known after apply)
      + bucket_prefix               = "simplechat-web-"
      + bucket_region               = (known after apply)
      + bucket_regional_domain_name = (known after apply)
      + force_destroy               = true
      + hosted_zone_id              = (known after apply)
      + id                          = (known after apply)
      + object_lock_enabled         = (known after apply)
      + policy                      = (known after apply)
      + region                      = "us-east-1"
      + request_payer               = (known after apply)
      + tags_all                    = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + website_domain              = (known after apply)
      + website_endpoint            = (known after apply)

      + cors_rule (known after apply)

      + grant (known after apply)

      + lifecycle_rule (known after apply)

      + logging (known after apply)

      + object_lock_configuration (known after apply)

      + replication_configuration (known after apply)

      + server_side_encryption_configuration (known after apply)

      + versioning (known after apply)

      + website (known after apply)
    }
```

- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`： "E2WIUCJS2IZBUZ"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： Error: No valid credential sources found
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）： 

```text
2026-12-01T07:35:17.874000+00:00 2026/12/01/[$LATEST]d73c15f7cb5245118a4bbf6e542bf0fd Using model: us.amazon.nova-lite-v1:0
2026-12-01T07:35:18.547000+00:00 2026/12/01/[$LATEST]d73c15f7cb5245118a4bbf6e542bf0fd Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがありましたら、ぜひ教えてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 29, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T07:35:18.555000+00:00 2026/12/01/[$LATEST]d73c15f7cb5245118a4bbf6e542bf0fd REPORT RequestId: 6a9cf4a4-2270-40a4-98a8-ddd9b2e55433    Duration: 2438.39 ms Billed Duration: 2722 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 282.69 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
"usage": {"inputTokens": 178, "outputTokens": 333, "totalTokens": 511, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}
"us.amazon.nova-lite-v1:0"
Amazon Nova Lite	imnput: USD 0.06	output: USD 0.24
利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）  
= 20,000 ×（300 × 0.06 ＋ 500 × 0.24）/ 1,000,000  =  USD 2.76

- AI ツールを使った箇所と、自分で確かめた範囲：自分で実施
- 気づき・疑問： ごく簡単なやり取りを100人規模で実施したとして、月に数ドル程度に抑えられることが意外だった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由： モデルの変更とUIの表示内容変更
- plan の差分（最後の行と、変わるリソース）： Plan: 0 to add, 2 to change, 0 to destroy.
Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
- 変更の前後の結果（同じ質問での違い）：
質問

> 1984年に日本の佐賀県で開催された「第1回国際カッパ相撲大会」の優勝者と、当時の大会エピソードを簡単に教えてください。
>

us.amazon.nova-lite-v1:0
> 1984年に日本の佐賀県で開催された「第1回国際カッパ相撲大会」は、カッパに関するイベントとして非常にユニークで人気を集めた大会でした。カッパは日本の伝統的な妖怪であり、この大会ではカッパのキャラクターを模した衣装を着た人々が、相撲の形式に則して対戦しました。
> 
> 優勝者については、正確な記録が残っていないことが多いですが、この大会は各地から多くの参加者が集まり、盛り上がったことが伝わっています。カッパの衣装はカラフルでユニークなデザインが多く、参加者の多くは笑顔と楽しさを追求する中で、熱戦を繰り広げました。
> 
> 当時の大会エピソードとしては、以下のようなものがあります：
> 
> 1. **多様な参加者**：日本国内だけでなく、海外からも参加者が訪れ、国際色豊かな大会となりました。カッパの衣装は個性的で、和服や現代的な衣装をアレンジしたものなど様々でした。
> 2. **子供たちも大喜び**：この大会は子供たちにも大人気で、多くの子供たちがカッパの衣装を着て参加し、親子で楽しむ姿が見られました。
> 3. **ユニークなルール**：相撲の基本ルールは守りつつ、カッパの特徴を生かしたユニークなルールが設けられたり、審査員による創意工夫賞などが設けられたりと、エンターテイメント性も高かったです。
> 
> この大会は、地域のイベントとして毎年開催され、佐賀県を代表する夏のイベントの一つとして親しまれるようになりました。カッパのキャラクターがもたらす楽しさと、相撲の伝統的な競技性が見事に融合した、記憶に残る大会だったと言えるでしょう。
>
us.amazon.nova-micro-v1:0
> 1984年に日本の佐賀県で開催された「第1回国際カッパ相撲大会」の優勝者は、佐賀県の代表チーム「佐賀カッパ軍」でした。この大会は、地元の観光振興と地域活性化を目的として行われました。
> 
> 当時の大会エピソードとしては、カッパという架空の水妖を題材にしたユニークなイベントとして、多くの参加者と観客が楽しんだことが特筆されます。カッパを象徴する黄色い傘を被り、カッパの衣装を着た選手たちが、カッパらしい特徴を生かしたユニークなパフォーマンスを披露しました。また、大会では、カッパに関する伝説や文化についての説明も行われ、地元の人々に古くからの伝承を再認識させる機会となりました。
> 
> この大会は、その後も毎年開催され、日本全国から参加者が集まるイベントとして定着しました。カッパ相撲は、佐賀県の観光スポットとしても知られるようになり、地元の文化や伝統を楽しむ重要なイベントとなっています。
>

- 戻し方と、戻した結果：`git diff`で確認し、`git restor <filename>`で元に戻す。その後、`terrarofm plan``terraform apply`を実行

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル： gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：Gemini API の generateContent に JSON（contents・generationConfig）を POST し、candidates[].content.parts[].text から回答を取得する。
- API キーの渡し方：API キーは Secrets Manager に保存し、Lambda が ARN を使って取得した値を x-goog-api-key ヘッダーで送信する。
- 観測した失敗と、その原因・修正の根拠：同じ質問をしてみた
> 1984年に佐賀県で開催された「第1回国際カッパ相撲大会」についてですね。
>
> 実は、この「国際カッパ相撲大会」は、佐賀県の地域おこしや観光PRの一環として企画された非常にユニークなイベント（いわゆる珍大会・ご当地イベントの一つ）ですが、**「第1回」の正確な優勝者や、当時の詳細な大会エピソードに関するまとまった公式記録は、現在インターネット上や一般的な史料ではほとんど確認できない**のが実情です。
>
> 当時の地方自治体のイベントや、昭和のユニークな町おこしブームの中で開催されたため、詳細な記録がデジタルアーカイブに残っていない可能性が高いです。
>
> ちなみに、佐賀県（特に小城市の「牛津川」など）は、昔からカッパの伝説（河童の郷）が残る地域が多く、こうしたカッパをモチーフにしたイベントは、当時の日本全国で流行していた「ふるさと創生」のムードを反映した微笑ましいものでした。
>
> もし特定の新聞記事やローカルな資料をお持ちでしたら、その内容を教えていただければ、さらに詳しくお答えできるかもしれません！

- 動作の結果（Lambda のログなど）：
2026-12-02T04:22:50.634000+00:00 2026/12/02/[$LATEST]36b4c1d3f7974a54acd731550add964e Using model: gemini-3.5-flash-lite
2026-12-02T04:22:50.634000+00:00 2026/12/02/[$LATEST]36b4c1d3f7974a54acd731550add964e Calling Bedrock invoke_model API with payload: {"contents": [{"role": "user", "parts": [{"text": "こんんちは"}]}, {"role": "model", "parts": [{"text": "こんにちは！何かお手伝いできることはありますか？"}]}, {"role": "user", "parts": [{"text": "1984年に日本の佐賀県で開催された「第1回国際カッパ相撲大会」の優勝者と、当時の大会エピソードを簡単に教えてください。"}]}], "generationConfig": {"maxOutputTokens": 512, "temperature": 0.7, "topP": 0.9}}
2026-12-02T04:22:50.634000+00:00 2026/12/02/[$LATEST]36b4c1d3f7974a54acd731550add964e Calling Gemini generateContent API
2026-12-02T04:22:52.153000+00:00 2026/12/02/[$LATEST]36b4c1d3f7974a54acd731550add964e END RequestId: 
2026-12-02T04:22:52.153000+00:00 2026/12/02/[$LATEST]36b4c1d3f7974a54acd731550add964e REPORT RequestId:     Duration: 1523.55 ms    Billed Duration: 1524 ms Memory Size: 128 MB     Max Memory Used: 92 MB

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
