## 10042024 からの作業内容
まずは、advanced mode での出力用　web の設計

## 処理の流れを検討

1. 1. 1)retrek-ui/resouces/views/user.blade.php
1. 1.     検索画面から POST
1. 1. 2)retrek-ui/app/Http/Controllers/RetrekController.php
1. 1.     $process = new Process(["python3", "/var/www/html/ReTReKpy/exe.py", $smiles,....]);
1. 1. 3)retrek-ui/ReTReKpy/exe.py
1. 1.     関数myMct_modules/myMcts_modules/myPrint_route_HTML を呼び出す
1. 1. 4)retrek-ui/app/Http/Controllers/RetrekController.php
1. 1.     return view('resulttmp')
1. 1. 5)retrek-ui/resouces/views/resulttmp.blade.php
1. 1.     onclick="window.location.href='/search'
'
