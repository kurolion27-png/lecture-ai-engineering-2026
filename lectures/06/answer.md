# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： search_materials, glossary_search_glossary
- STEP 2 の [tool call]：glossary　⇒ MCP サーバー（app/mcp_servers.json） ⇒ glossary_search_glossary({'query': '３レベル'})
- STEP 3 の [tool call]：glossary, fetch ⇒　MCP サーバー（app/mcp_servers.json）+ HTTP Request ⇒ fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：glossary, fetch, aws ⇒ MCP サーバー（app/mcp_servers.json　⇒　aws_aws___search_documentation({'search_phrase': 'Amazon S3 Versioning overview', 'topics': ['general']})
- 気づき・疑問：
　コードを修正したときは問題がなければ自動的に変更が保存される?
　それぞれの実行コマンド
　STEP1　uv run python -m app.agent --list-tools　、uv run python -m app.mcp_agent --list-tools
　STEP2　uv run python -m app.mcp_agent --trace "AIE2026の講座の宿題にある「３レベル」とは何ですか"
　STEP3　mcp_servers.json にfetchサーバー定義を追記 、uv run python -m app.mcp_agent --list-tools
         uv run python -m app.mcp_agent --trace "https://modelcontextprotocol.io/ の冒頭を日本語で3行に要約して"
  STEP4  mcp_servers.json にawsサーバー定義を追記 、uv run python -m app.mcp_agent --list-tools
         uv run python -m app.mcp_agent --trace "AWSのドキュメントを検索して、Amazonの S3のバージョニングを2行で説明して"

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと： mcp_server.py の中に、server.tool()(tools.get_lecture_summary)　を追記
　　　　　　　 git statusで更新確認、uv run python -m app.mcp_agent --list-toolsでツールの種類を確認
　　　　　　   uv run python -m app.mcp_agent --trace "第2回では何を学びますか" という質問をしてみた
- 結果：　　　
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では「**ファインチューニングとLoRA**」を学びます。

### 主なねらいと要点
1. **事前学習とファインチューニングの違い**
   - 事前学習で汎用的な言語能力を身につけたモデルを、目的に合うデータで追加学習させる仕組みや、ファインチューニングが向く場面・向かない場面を理解します。
2. **SFT（教師あり微調整）**
   - 入力と望ましい出力のペアを用いて学習させる方法や、データの質・形式の重要性を学びます。
3. **PEFTとLoRA**
   - 全パラメータを更新するのではなく、小さな低ランク行列だけを効率よく学習する「LoRA」の考え方を学びます。必要なGPUメモリや保存容量を大きく削減できる仕組みを理解します。
4. **QLoRAとの関係や過学習への注意**
   - 4bit量子化とLoRAを組み合わせたQLoRAの特徴や、過学習、ハルシネーションへの注意点について学びます。

### 演習
Google Colab上で小さなモデル（Qwen3.5-0.8B）を架空FAQのデータでLoRA学習させ、学習の前後で出力の形式（JSON形式など）や内容がどう変化するかを実際に体験します。

関連回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,940 tokens / 出力 317 tokens / モデル応答 2 回

- 気づき・疑問：
uv run pytest -q の結果は　21 passed in 4.89s　というものであった。21個のテスト項目を実施したことがわかります。