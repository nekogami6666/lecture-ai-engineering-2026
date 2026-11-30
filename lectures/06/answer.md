# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary（基礎の宿題で公開した glossary_get_lecture_summary も表示された）
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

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
- 結果：`--list-tools` に glossary_get_lecture_summary（引数 `lecture: integer`）が増えた。`uv run pytest -q` は 21 passed
- 気づき・疑問：
