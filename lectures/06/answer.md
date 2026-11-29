# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：設定ファイルに加えれば汎用的に利用できる、ということが理解できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行追加し、エージェント側は変更せずにツール一覧と質問応答、および `uv run pytest -q` を実行した。
- 結果：`glossary_get_lecture_summary` が追加され、「第2回では何を学びますか？」の質問で `[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれることを確認し、テストもすべて通過した。
- 気づき・疑問：起動時にMCPサーバーからツール一覧を動的に取得するため、サーバー側でツールを公開するだけでエージェント側の設定やコードを変更せずに新機能を追加できることが確認できた。
