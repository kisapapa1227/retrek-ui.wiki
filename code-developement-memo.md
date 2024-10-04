## 10042024 からの作業内容
まずは、advanced mode での出力用　web の設計

## 処理の流れを検討

- 1) retrek-ui/resouces/views/user.blade.php
-- 検索画面から POST
- 2) retrek-ui/app/Http/Controllers/RetrekController.php
-- $process = new Process(["python3", "/var/www/html/ReTReKpy/exe.py", $smiles,....]);
- 3) retrek-ui/ReTReKpy/exe.py
-- 関数myMct_modules/myMcts_modules/myPrint_route_HTML を呼び出す
- 4) retrek-ui/app/Http/Controllers/RetrekController.php
-- return view('resulttmp')
- 5) retrek-ui/resouces/views/resulttmp.blade.php
-- onclick="window.location.href='/search'

