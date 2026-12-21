# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：open-quri（Codespaces）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）： model=gemini-3.5-flash-lite

## 質問と判定

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 |  LLM-as-a-Judgeとは？  | 〇 | 第4回 講義資料からチャンクを見つけている |
| 2 | インフラストラクチャに関しては第何回で学ぶ？ | 〇 | 第1回の内容から答えつつ、第7回のチャンクも確認 |
| 3 | 第6回の宿題の基礎レベルのやり方を教えて | 〇 | 宿題だけでなく解説資料も確認していた
 |

- 原因がありそうなところ（一言）： キーワード検索で、該当資料のチャンクを確実に拾えたため。 
- 失敗の分類と件数： 0

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：  
"and separate the material-grounded part from the general-knowledge supplement.\n" の supplement. と \n" のあいだに、半角の空白を 1 つ入れてから、Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement. を 1 行で足した。

- 比べた質問： 第6回の宿題の基礎レベルのやり方を教えて
- 変更前の回答（要点）とトレースの `prompt=`：  
第6回宿題の基礎レベルでは、用語集のMCPサーバーに新ツール（get_lecture_summary）を追加し、サーバー側の変更だけでエージェントから利用できるMCPの仕組みを確認します。具体的にはエージェント側は変更せず、app/mcp_server.py に app/tools.py 内の同関数を公開する記述を数行書き足したうえで、エージェントを実行してツール一覧への追加と質問に応じた呼び出し動作を確認します。 
prompt=e8bc154203bc  
- 変更後の回答（要点）とトレースの `prompt=`：  
第6回宿題の基礎レベルでは、エージェント側（app/mcp_servers.json、app/mcp_agent.py）は変更せず、app/mcp_server.py に server.tool()(tools.get_lecture_summary) の1行を追記して新ツールを公開します。その後、git status で変更範囲を確認したうえで、--list-tools でのツール追加確認、--trace 付きでの呼び出しテスト、uv run pytest -q での全テスト通過を順に確認します。 
prompt=657aa0594389
- 違い（変わらなかった場合も、そのまま書く）： 抽象的な説明から、追記するコード（server.tool()(tools.get_lecture_summary)）や変更しないファイル名、確認用コマンド（git status / --list-tools / --trace / pytest）まで具体的に示されるようになった

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- 仮説（実装・発展）：
- 結果（発展は、秒数かトークン数の前後も）：
- 気づき・疑問：
