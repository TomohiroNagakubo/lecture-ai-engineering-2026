# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：
STEP3で要約を頼んだだけで, モデルが fetch_fetch だけでなく glossary_search_glossary({'query': 'MCP'}) も呼び出して, 「関連する回：第3回、第6回」を補足してくれた。ツールの説明文に書かれた「AIエンジニアリングの用語について答える前に使うこと」という指示が機能していることがわかった。
STEP4で入力トークン数が1万を超えたが、実務で使用する場合にトークン消費を抑えるためにどのような工夫をしたら良いのか気になりました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
普段使っている Google Antigravity を対象に選び、公式ドキュメントで MCP サーバーの設定方法を調べた。
演習で使用した app/mcp_servers.json と、設定場所・コマンド起動・URL接続・有効範囲の4点で比較した。
- 結果：
調べた日付：2026年11月30日
参照した公式ドキュメント URL：https://antigravity.google/docs/mcp/ 

|  | 演習 | Google Antigravity |
| :--- | :--- | :--- |
| **設定を書く場所** | リポジトリ内の `app/mcp_servers.json` | ・グローバル：`~/.gemini/config/mcp_config.json`<br>・ワークスペース：`<workspace>/.agents/mcp_config.json`<br> |
| **コマンドで起動する書き方** | `"mcpServers"` の中に `"command"`と `"args"`を指定 | 同じく `"mcpServers"` の中に `"command"` と `"args"` を指定（stdio 接続）。環境変数を渡す `"env"`などのオプションも指定可能。 |
| **URL で接続する書き方** | `"url": "https://..."` | `"serverUrl": "https://..."`（ `"url"` も利用可能でき、認証用の `"headers"` や OAuth にも対応している。） |
| **有効になる範囲** | `app/mcp_agent.py` 実行時 | 配置場所で使い分け可能。`~/.gemini/config/mcp_config.json` は全プロジェクトに適用。 `.agents/mcp_config.json` はそのワークスペース内のみ有効 |

- 気づき・疑問：
"mcpServers" の下にサーバー名を並べ、ローカル実行なら "command" と "args"、リモート接続なら URL を指定するという基本構造は演習と Google Antigravity で共通しており、演習で学んだ知識をそのまま実際のツールに応用できることがわかった。
一方で、Antigravity ではグローバル設定とワークスペース設定を分けたり、 "env" や "headers" や OAuth が用意されていたりと、実際の開発環境での運用を前提とした拡張がなされている点が異なっていた。