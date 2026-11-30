# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets overview'})
- 気づき・疑問：mcp_servers.jsonに複数のmcpサーバーを列挙していても、モデルは質問の内容に応じて適切なMCPサーバーを選択できていた。MCPサーバーの数が増えた時に、それでも正しいサーバーを選ぶことができるのか、疑問が残った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Claude Codeの公式ドキュメントから、MCPサーバーの設定方法を調べた
- 結果：MCPサーバーの設定方法には、claude mcp addコマンドを使ってCLIで立てる方法と、pj直下の.mcp/jsonに直接記述する方法があることがわかった。
- 気づき・疑問：app/mcp_servers.jsonと比較すると、トップレベルに"mcpServers"を置き、ローカルサーバーを"command"と"args"で定義する基本構造は共通していた。一方で、最も大きな違いはリモートサーバーの記述方法で、app/mcp_servers.jsonでは"url"のみで設定していたが、Claude Codeでは"type": "http"のようにトランスポート種別の指定が必須となっているという違いがあった。また、スコープの概念や、サーバー実行の前にユーザーに承認を求めるようなセキュリティ機構が備わっていた。
