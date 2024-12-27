~~## 11/18/2024 からの作業~~
## 01/07/2025 からの作業

## from file の作成に関して

## 構想
1. file から読み出して処理をする。
1. 自動でデータベースにも登録
1. 一括したサマリーファイルを作成
1. 途中で、処理を中断することも検討

## 技術論として
1. user.blade.php file から読み出す
     1. フォーマットは「DAINSORB-T-7,c1cc(OCCCCCCCC)cc(O)c1-N2N=c(cccc3)c3=N2,100,[5,0.5,2,2,2,1],['','50','','','10','0'],」
     1. (in user.blade.php) name=cui, value=3
1. 飛び先は？(retr
     1. 同じ form なら、当然、exepy になるが、fromCSV で text ファイルを読み込んで、value で引き渡せる。
     1. RetrekController.php から、python3 の exe.py に渡しているが、、、

## 手順の草案
1. user.blade.php にひな型を作らせる。
1. user.blade.php から、引数を持って、RetreckController.php へ
1. RetreckController.php で必要数のスクリプトを作成し、実行回数と制御情報を持って、multiProc.blade.php へ持って飛ぶ。
    1. 処理用に public multiProc を作成する。if (!array_key_exists('max_loop',$request->input()) ならば、初回
    1. return view('multiProc',['smiles' => $smiles,'route_num'.., 'substance'.., uid'.., 'loop'..,'max_loop'..]);でどうでしょうか？
    1. smiles は、どこから拾うのか？csv を使いまわしで、関数化して、$smiles=$get($csv,$loop,"smiles) とするか、async#n.sh をばらして拾うか？ 
2. multiProck.blade.php で何番目を実行するかをもって、RetreckControleler.php へ飛ぶ。
1. RetreckController.php で、非同期 process でスクリプトを実行して、multiProc.blade.php へ飛ぶ。
1. multiProc.blade.php で、進捗を実行して、終わったら、RetreckController.php へ、終了フラグで飛ぶ。
1. RetreckController.php で、データベースへ登録して、終わりでなければ、上に戻る。
1. user.blade.php へ飛ぶか、multiProc.blade.php で実行レビューを出して、戻り待ちにする。
1. データベースへ飛ぶか、Retrek.. usr.blade.php へ飛ぶ。
