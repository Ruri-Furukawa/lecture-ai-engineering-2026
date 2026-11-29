# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_awssearch_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_awssearch_documentation({'topics': ['general', 'reference_documentation'], 'search_phrase': '"Using versioning" Amazon S3 overview'})
  - glossary_search_glossary({'query': 'S3'})
- 気づき・疑問：
  - 設定ファイル（app/mcp_servers.json）に数行足すだけで、エージェントのコードを変えずにツールが増えた。command だと自分の環境で起動し、url だと外部のサーバーに接続するという違いが、--list-tools の [server] 行で確認できた。
  - STEP 3 は、1回目は modelcontextprotocol.io の取得が ConnectError で失敗した。モデルは別の URL（raw.githubusercontent.com）を自分で試したが 404 になり、リトライ上限を超えて止まった。もう一度実行すると成功したので、外部のページやサーバーに頼るツールはネットワーク次第で失敗することが分かった。
  - STEP 4 では、モデルが検索語を変えて aws のツールを2回呼んだうえ、聞いていない glossary（S3）まで呼んでいた。モデル応答は4回、入力トークンは 15,871 で、STEP 2（715）より大幅に増えた。ツールが増えるほど、説明文やツールの返す結果でトークンが増えることに気づいた。
  - 疑問：ツールが多いと、git add -Aモデルが不要なツール（今回の glossary）まで呼んでしまう。どう防ぐのがよいか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行書き足し、get_lecture_summary を MCP のツールとして公開した。エージェント側（app/mcp_agent.py、app/mcp_servers.json）は変えていない。
- 結果：
  - `--list-tools` の一覧に glossary_get_lecture_summary が増えた
  - 「第2回では何を学びますか？」と質問すると、次のように呼ばれた
    - [tool call] glossary_get_lecture_summary({'lecture': 2})
    - [tool return] で第2回の要点（ファインチューニングとLoRA）が返り、それをもとに、SFT・PEFT/LoRA・QLoRA・Colab での演習を挙げた回答になった
    - [usage] 入力 5,942 tokens / 出力 268 tokens / モデル応答 2 回
  - `uv run pytest -q`：〇 passed 21 passed in 4.68s
- 気づき・疑問：
  - サーバー側に1行足しただけで、エージェントのコードや設定を変えずに新しいツールが使えた。エージェントは起動のたびにツール一覧をサーバーに問い合わせるので、サーバー側の変更がそのまま反映される。
  - 「第2回」という質問から、モデルは search_glossary ではなく get_lecture_summary を選び、引数も lecture=2 と正しく決めた。ツールの説明文（docstring）と型ヒントだけを手がかりに選べていると感じた。
  - 入力トークンが 5,942 と、演習の STEP 2（715）より多かった。fetch・aws のツールの説明文と、返ってきた要点の全文が入力に入るためだと思う。
  - 疑問：ツールが増えると、説明文だけで毎回のトークンが増える。使うツールを質問ごとに絞る仕組みはあるのか。
