## 小休止：2024/12/20 version 1.3 でアップロード

## 今回のアップロードファイル
1. ReTReK/make_reports/readDb.py : データベースから読む部分全部
1. ReTReK/make_reports/routeAnalyzer.py : 結果確認用pdfの作成(ゴミを消しただけ)
1. ReTReK/exe.py : 
1. resources/views/db.blade.php　: データベースの画面設定
1. resources/views/proc.blade.php : 検索中画面の設定（位置調整用に、改行を二行）
1. app/Http/Controllers/RetrekController.php : *.blade.php から飛ぶ関数の定義(同期処理 syncPdf の追加)
1. routes/web.php : *.blade.php -> RetrekController.php の飛び先の設定

## 次のバージョンアップに向けて
1. 複数ページにわたる反応への対応
1. 一括処理への対応
1. ユーザ、期間による絞り込み、