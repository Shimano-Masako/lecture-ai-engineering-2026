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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E2ID6ZQC7IQUFR"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T03:54:50.980000+00:00 2026/12/07/[$LATEST]262ecb78b3ac407b89c8a1952c697bdb Using model: us.amazon.nova-lite-v1:0
2026-12-07T03:54:54.251000+00:00 2026/12/07/[$LATEST]262ecb78b3ac407b89c8a1952c697bdb Bedrock response: {"output": {"message": {"content": [{"text": "私は幅広い知識を持っており、さまざまな分野で質問に答えることができます。以下に主なカテゴリーとその例を挙げます：\n\n### 1. **科学と技術**\n   - **物理学**: ニュートンの運動法則、相対性理論など\n   - **化学**: 元素周期表、化学反応、有機化学など\n   - **生物学**: 遺伝学、生態学、細胞生物学など\n   - **コンピューターサイエンス**: プログラミング言語（Python, Java, C++など）、アルゴリズム、データ構造など\n\n### 2. **人文科学**\n   - **歴史**: 世界の歴史、特定の時代の出来事、歴史上の人物など\n   - **哲学**: 主要な哲学者とその思想、倫理学、存在論など\n   - **文学**: 作家とその作品、文学理論、文学史など\n\n### 3. **社会科学**\n   - **心理学**: 心理療法、認知プロセス、発達心理学など\n   - **経済学**: ミクロ経済学、マクロ経済学、ゲーム理論など\n   - **政治学**: 政治制度、国際関係、政治理論など\n\n### 4. **健康と医療**\n   - **医学**: 疾病とその治療法、薬理学、公衆衛生など\n   - **栄養学**: 栄養素の役割、健康的な食事のガイドラインなど\n   - **心理学**: メンタルヘルス、ストレス管理、心理療法など\n\n### 5. **実用的な知識**\n   - **料理**: レシピ、調理法、食材の知識など\n   - **DIY**: 工作、修理、ガーデニングなど\n   - **旅行**: 目的地の情報、旅行のヒント、文化的なエチケットなど\n\n### 6. **エンターテイメント**\n   - **映画**: 有名な映画、監督、俳優など\n   - **音楽**: ジャンル、著名なミュージシャン、楽器など\n   - **スポーツ**: 競技ルール、有名な選手、"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 9, "outputTokens": 512, "totalTokens": 521, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:54:54.260000+00:00 2026/12/07/[$LATEST]262ecb78b3ac407b89c8a1952c697bdb REPORT RequestId: 204e6fc3-09c0-430f-9522-8937c46d7c9fDuration: 5192.03 ms    Billed Duration: 5573 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 380.49 ms
```

- 気づき・疑問：`ここまでAIで自動化されるようになり開発の効率化が進化している。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：ログで動作を確かめた

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：| 動作 | 2026-12-07T03:54:50.980000+00:00、us.amazon.nova-lite-v1:0、"totalTokens": 521、Duration: 5192.03 ms） |
| 公開範囲 | 画面の URL・API・サインアップは許可されたアカウントだけ。ログインしないと画面がひょうじされない |
| 構成 | 「演習で作るアプリ」の表の役割が、どのリソースにあたるか（`terraform state list` で一覧を表示できます） |
| 月額試算 | 入力：20,000 × 9 × $0.3 ÷ 1,000,000 = $0.054
出力：20,000 × 512 × $2.5 ÷ 1,000,000 = $25.60
合計：$25.654 |

- AI ツールを使った箇所と、自分で確かめた範囲：構成はAIツールで生成させて、自分で確認した。
- 気づき・疑問：デプロイが容易になったと思う。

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
