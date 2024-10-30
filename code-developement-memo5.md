## 2024/10/30 からの作業

## データベースのインターフェースに関して
## 流れの概要

1. user.blade.php から RetredController.php に飛んで、readTable.py を同期で呼び出し、結果をjson で貰って、db.blade.php に渡す。
1. db.blade.php で検索データの表記
    1. 条件件検索。
    1. pdf/ppt を作る。
    1. 削除する。

## データベースのインターフェースに関して
1. user.blade.php にデータベースへの編集画面の呼び出し経路を入れる。advanced,FromFile, database
1. RetrekController.php : class database <-- exepy 一端にとんでから、ほかに行く？ 
    1. ~~そのまま、PHP で database.blade.php に行くか~~　学習コストめんどい
    1. python に json を作らせて、その戻り値で dagabase.blade.php に行くか？
1. web road時に php で python の output を転送して、searchList を表示する。
1. 作業 1)選択して、onclick でpythonを回して、pdf を作る。
1. 作業 2)削除

~~python に json を作らせて、その戻り値で dagabase.blade.php に行くか？~~