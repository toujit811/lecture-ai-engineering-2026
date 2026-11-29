# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- <div style="display: grid; grid-template-columns: max-content 1fr;"><span>STEP 4 の [tool call]：</span><span>aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})<br>aws_aws___search_documentation({'search_phrase': 'Using versioning S3 developer guide', 'topics': ['general']})</span></div>
- 気づき・疑問：STEP２、３、４と進んでいくと入力トークンが増えるが、出力トークンはほぼ同じくらいになっている。STEP４だけモデル応答回数が３回になっている。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：get_lecture_summary も公開
- 結果：get_lecture_summaryの結果が表示された
- 気づき・疑問：search_glossaryは呼ばれないのか。traceに表示されていないかった。