# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary（基礎の宿題で公開した glossary_get_lecture_summary も表示された）
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：STEP 2〜4 の `--trace` は Gemini の API キーを用意できなかったため未実行。`--list-tools` は API キーなしで動き、3 つのサーバーすべてに接続できた。glossary と fetch は `command` で自分の環境に起動し、aws は `url` で接続するだけで、エージェント側のコードは変えずにツールが 1 個から 8 個に増えた。ツール名は「サーバー名_ツール名」になるため、aws のツールは `aws_aws___search_documentation` のように、サーバー側の名前（`aws___…`）の前にさらに `aws_` が付く。fetch の説明文は英語のままモデルに渡るので、日本語の指示との組み合わせで呼ばれ方が変わるのかが疑問。

### --list-tools の結果（STEP 3・4 の設定を書き足したあと）

```text
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
モデルに見えているツール: 8 個
[glossary_search_glossary]
[glossary_get_lecture_summary]
[fetch_fetch]
[aws_aws___read_documentation]
[aws_aws___search_documentation]
[aws_aws___list_regions]
[aws_aws___get_regional_availability]
[aws_aws___retrieve_skill]
```

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に `server.tool()(tools.get_lecture_summary)` を 1 行書き足した。エージェント側（app/mcp_servers.json・app/mcp_agent.py）は変えていない
- 結果：`--list-tools` に glossary_get_lecture_summary（引数 `lecture: integer`）が増えた。`uv run pytest -q` は 21 passed（main の第3回の作業を取り込んだあとは 57 passed）。「第2回では何を学びますか？」の `--trace` は API キーがなく未実行
- 気づき・疑問：エージェントは起動するたびにサーバーへツールの一覧を問い合わせるので、サーバー側に 1 行足すだけで、設定ファイルもエージェントのコードも変えずにツールが増えた。関数の docstring と型ヒント（`lecture: int`）が、そのまま説明文と引数の型としてモデルに渡っている。一方で、ツールを足すときにクライアント側で何も確認されないので、知らないうちに公開されるツールが増えることにもなる。補足の「信頼できるサーバーか確認する」が大事な理由だと思った。
