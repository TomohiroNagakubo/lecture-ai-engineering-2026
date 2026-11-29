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

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
