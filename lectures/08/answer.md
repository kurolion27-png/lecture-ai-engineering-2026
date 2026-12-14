# 第8回 解答

## 演習
- STEP 1〜3 の判定（合格／不合格）：
　STEP 1（合格）　：9975018
　　　　　　　　　　 pass_rate = 1 , citation_rate = 1 , latency_sec = 3.2 , requests_per_question =2.33
　　　　　　　　　　 model = gemini-3.5-flash-lite , model_version = gemini-3.5-flash-lite ,
　　　　　　　　　　 instructions_sha = b922c00126d0  , tools_sha = a56c8c139d05 , index_sha = 600d7a3633d8, 
  　　　　　　　　　 reg_top_k = 5 ,  eval_set = data/eval/lec08_regression.jsonl v1 , judge = ルール判定(LLM採点なし)
　STEP 2（不合格?）：9975018+未コミットの変更
　　　　　　　　　　 pass_rate = 1 , citation_rate = 1 , latency_sec = 3.57 , requests_per_question =2.33
　　　　　　　　　　 model = gemini-3.5-flash-lite , model_version = gemini-3.5-flash-lite ,
　　　　　　　　　　 instructions_sha = b922c00126d0  , tools_sha = a56c8c139d05 , index_sha = 600d7a3633d8, 
  　　　　　　　　　 reg_top_k = 5 ,  eval_set = data/eval/lec08_regression.jsonl v1 , judge = ルール判定(LLM採点なし)
　STEP 3?（合格）　：reverted
　　　　　　　　　　 pass_rate = 1 , citation_rate = 1 , latency_sec = 2.24. , requests_per_question =2
　　　　　　　　　　 model = gemini-3.5-flash-lite , model_version = gemini-3.5-flash-lite ,
　　　　　　　　　　 instructions_sha = b922c00126d0  , tools_sha = a56c8c139d05 , index_sha = 600d7a3633d8, 
  　　　　　　　　　 reg_top_k = 5 ,  eval_set = data/eval/lec08_regression.jsonl v1 , judge = ルール判定(LLM採点なし)
　STEP 3（合格）　 ：reverted
　　　　　　　　　　 pass_rate = 1 , citation_rate = 1 , latency_sec = 2.71. , requests_per_question =2
　　　　　　　　　　 model = gemini-3.5-flash-lite , model_version = gemini-3.5-flash-lite ,
　　　　　　　　　　 instructions_sha = b922c00126d0  , tools_sha = a56c8c139d05 , index_sha = 600d7a3633d8, 
  　　　　　　　　　 reg_top_k = 5 ,  eval_set = data/eval/lec08_regression.jsonl v1 , judge = ルール判定(LLM採点なし)


- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
- 気づき・疑問：   agent.py を元に戻したとしても　metrics まで戻りきっているわけではないことが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：


-------------------------------------------------------
STEP1
uv run --with mlflow==3.18.0 python -m app.gate
2026/12/07 11:51:21 INFO mlflow.store.db.utils: Creating initial MLflow database tables...
2026/12/07 11:51:21 INFO mlflow.store.db.utils: Updating database tables
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 9975018
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 5.11s
  ベースラインから変わったもの: なし（答えを決めるものは同じです。CI なら段階1を省けます）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・3.5 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.2 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・3.9 秒）
[集計]
  退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 3.2 秒・中央値 3.5 秒・最大 3.9 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: 9975018）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/07 11:51:50 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...

STEP2
uv run --with mlflow==3.18.0 python -m app.gate --name reverted
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 9975018（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 14.93s
  ベースラインから変わったもの: なし（答えを決めるものは同じです。CI なら段階1を省けます）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.8 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・1.9 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.0 秒）
[集計]
  退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.00（ベースライン 2.33）
  1回の質問の時間: 平均 2.2 秒・中央値 2.0 秒・最大 2.8 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: reverted）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 13:57:59 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...

uv run --with mlflow==3.18.0 python -m app.gate
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 9975018（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 5.97s
  ベースラインから変わったもの: なし（答えを決めるものは同じです。CI なら段階1を省けます）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・3.7 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.9 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・4.1 秒）
[集計]
  退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 3.6 秒・中央値 3.7 秒・最大 4.1 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: 9975018+未コミットの変更）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 20:55:28 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...

STEP3
uv run --with mlflow==3.18.0 python -m app.gate --name reverted-final
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 9975018（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 6.92s
  ベースラインから変わったもの: なし（答えを決めるものは同じです。CI なら段階1を省けます）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.9 秒）
  モデルが混み合っています（503）。少し待ってから再実行してください。（30 秒待って再実行します）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.7 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.5 秒）
[集計]
  退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.00（ベースライン 2.33）
  1回の質問の時間: 平均 2.7 秒・中央値 2.7 秒・最大 2.9 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: reverted-final）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/14 09:45:19 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...

