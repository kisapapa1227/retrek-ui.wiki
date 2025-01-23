## 01/23/2025 version 1.4
fromCSV: パラメータをファイルから読み込み一括処理<br>
変更
* resources/views/user.balde.php　# テンプレートのダウンロード
*. app/Http/Controllers/RetrekController.php # public multiProc():連続処理の管理関数
*. routes/web.php : *.blade.php -> RetrekController.php (multiProc) の飛び先の設定

追加
*. resources/views/multiProc.balde.php # 連続処理の進捗表示画面
*. public/images/report/template.csv # テンプレートファイル


## 12/20/2024 version 1.3
pdf/pptx ファイル化改定<br>
変更
*. ReTReK/make_reports/readDb.py : データベースから読む部分全部
*. ReTReK/make_reports/routeAnalyzer.py : 結果確認用pdfの作成(ゴミを消しただけ)
*. ReTReK/exe.py : 
*. resources/views/db.blade.php　: データベースの画面設定
*. resources/views/proc.blade.php : 検索中画面の設定（位置調整用に、改行を二行）
*. app/Http/Controllers/RetrekController.php : *.blade.php から飛ぶ関数の定義(同期処理 syncPdf の追加)
*. routes/web.php : *.blade.php -> RetrekController.php の飛び先の設定

## 12/02/2024 version 1.1
データベースの実装と 探索結果の pdf/pptx ファイル化<br>
変更
* app/Http/Controllers/RetrekController.php
* resources/views/user.balde.php
* routes/web.php
* ReTReKpy/exe.py
* ReTReKpy/myMcts_modules.py

追加
* ReTReKpy/make_reports/readDb.py
* ReTReKpy/make_reports/addDb.py
* ReTReKpy/make_reports/routeAnalyzer.py
* resources/views/db.blade.php
* resources/views/proc.blade.php


