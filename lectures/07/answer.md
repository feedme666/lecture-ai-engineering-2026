# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： "+ website_bucket_name        = (known after apply)"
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行： "simplechat-web-cd370b0d068f91fe1d437b9cd2"
- STEP 4 の `cloudfront_distribution_id`："E2BG42Z5DMP4D"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T13:17:36.889000+00:00 2026/12/06/[$LATEST]6289ba5dc2f24584876a49b5b1eec1a2 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:17:37.727000+00:00 2026/12/06/[$LATEST]6289ba5dc2f24584876a49b5b1eec1a2 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば遠慮なく聞いてくださいね。楽しくお話しましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 31, "totalTokens": 33, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:17:37.730000+00:00 2026/12/06/[$LATEST]6289ba5dc2f24584876a49b5b1eec1a2 REPORT RequestId: 71726228-e102-491b-8490-80a54314e9bb    Duration: 2493.24 ms    Billed Duration: 2818 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 324.60 ms
2026-12-06T13:17:51.264000+00:00 2026/12/06/[$LATEST]6289ba5dc2f24584876a49b5b1eec1a2 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:17:54.601000+00:00 2026/12/06/[$LATEST]6289ba5dc2f24584876a49b5b1eec1a2 Bedrock response: {"output": {"message": {"content": [{"text": "お腹が空いたら、バランスの取れた栄養価の高い食事を食べることをお勧めします。以下にいくつかのアイデアを紹介します。\n\n### 朝食\n- **オートミール**: 繊維質が豊富で、長時間満足感を得られます。フルーツやナッツをトッピングするとさらに栄養価が高まります。\n- **ヨーグルトとフルーツ**: プロバイオティクスが豊富なヨーグルトと、ビタミンが豊富なフルーツを組み合わせましょう。\n\n### ランチ\n- **野菜たっぷりのサラダ**: トマト、レタス、キュウリ、ニンジンなど、お好みの野菜をたっぷり使いましょう。グリークヨーグルトやオリーブオイルでドレッシングすると風味が増します。\n- **全粒パンのサンドイッチ**: 全粒パンは繊維質が豊富です。タンパク質としてチキン、ツナ、またはアボカドを加えると栄養価が高まります。\n\n### ディナー\n- **鶏肉と野菜の Stir-Fry**: 鶏肉とブロッコリー、キャベツ、ニンジンなどの野菜を炒め、ご飯と一緒に食べるとバランスの取れた食事になります。\n- **豆腐と野菜のスープ**: 豆腐は良質なタンパク質源です。野菜をたっぷり入れるとビタミンやミネラルが豊富なスープになります。\n\n### スナック\n- **ナッツとドライフフルーツ**: ナッツは健康的な脂肪が豊富で、ドライフフルーツはビタミンやミネラルが豊富です。\n- **果物**: リンゴ、バナナ、オレンジなど、簡単に食べられる果物も良い選択肢です。\n\n食べ物を選ぶ際は、バランスの取れた食事を目指して、タンパク質、炭水化物、脂肪、そしてビタミンやミネラルを考慮してみてください。お腹が空いたら、体が求めている栄養を補給しましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 49, "outputTokens": 490, "totalTokens": 539, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:17:54.610000+00:00 2026/12/06/[$LATEST]6289ba5dc2f24584876a49b5b1eec1a2 REPORT RequestId: a3692090-9e56-4d3d-bc67-03f70c02b32d    Duration: 3345.67 ms    Billed Duration: 3346 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：ログインしていない環境では401を返すことを経験できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎、実装
- やったこと：初回デプロイ、公開URLで動作を確かめる。出力の最大トークン数を512から256へ変更した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- 基礎の記録（動作・公開範囲・構成・月額試算）：
  - 動作：2つのブラウザでチャットの動作を確認した。ログでは `us.amazon.nova-lite-v1:0` の応答を確認し、`usage` は入力2・出力31トークンの例と、入力49・出力490トークンの例があった。別の `REPORT` では Duration 4,893.28 ms、Billed Duration 5,286 ms、Memory Size 128 MB、Max Memory Used 90 MB、Init Duration 392.59 ms だった。
  - 公開範囲：画面は CloudFront の URL で公開されているが、利用には Cognito のログインが必要。サインインできるのは `allowed_emails` に登録されたアドレスだけで、サインアップ機能はない。ログインせずに API を呼ぶと HTTP 401 になることを確認した。
  - 構成：画面配信は CloudFront、画面ファイル保存は S3、認証は Cognito、API の入口は API Gateway、アプリ処理は Lambda（Python）、回答生成は Amazon Bedrock（Amazon Nova Lite）、ログは CloudWatch Logs。Terraform の state は別の S3 バケットに保存される。リージョンは us-east-1。
  - 月額試算：月20,000回（利用者100人 × 1日10回 × 20日）、1回あたり入力49・出力490トークンと仮定した。料金ページで確認する単価を入力 $0.06／100万トークン、出力 $0.24／100万トークンとして計算すると、Bedrock 推論分は 20,000 × (49 × 0.06 + 490 × 0.24) ÷ 1,000,000 = 約 $2.41／月（無料利用枠を差し引く前）。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs の料金はこの金額に含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：構成・月額計算の確認はcopilotにやらせた。それ以外は自分で確認した。
- 気づき・疑問：terraforの挙動について理解が及んでいない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`./simplechat/lambda/index.py`の"maxTokens"を512から256へ変更した。
- plan の差分（最後の行と、変わるリソース）： "Plan: 0 to add, 1 to change, 0 to destroy."
- 変更の前後の結果（同じ質問での違い）：出力が現症した。
- 戻し方と、戻した結果：同様に"maxTokens"を512にして、再度
```
cd simplechat/terraform
terraform plan -out=day7.tfplan
terraform show -no-color day7.tfplan | sed -E 's/[0-9]{12}/<ACCOUNT_ID>/g; s/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+/<EMAIL>/g'
terraform apply day7.tfplan
```
を実行した。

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
- `terraform destroy` の最後の行： "Destroy complete! Resources: 36 destroyed."
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）："バケット simplechat-tfstate-xxxxxxxxxx-us-east-1 を削除しました"