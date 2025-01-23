~~## 11/18/2024 からの作業~~
## 01/07/2025 からの作業　: ここまでで version 1.4 にしよう。

## from file の作成に関して

## 構想
1. file から読み出して処理をする。
1. 自動でデータベースにも登録 (now)
1. 一括したサマリーファイルを作成
1. 途中で、処理を中断することも検討(done)
1. drop が動かん。非同期処理に変更。(done)
1. データベースに枝番後を付けて分けよう。 i.e) sList.db -> sList00.db

## 技術論として
1. user.blade.php file から読み出す
     1. フォーマットは「DAINSORB-T-7,c1cc(OCCCCCCCC)cc(O)c1-N2N=c(cccc3)c3=N2,100,[5,0.5,2,2,2,1],['','50','','','10','0'],」
     1. (in user.blade.php) name=cui, value=3
1. 飛び先は？
     1. 同じ form なら、当然、exepy になるが、fromCSV で text ファイルを読み込んで、value で引き渡せる。
     1. RetrekController.php から、python3 の exe.py に渡しているが、、、

## 手順の草案
1. user.blade.php にひな型を作らせる。(ok) : <button type="button" ..>を入れないと、\<form\> 内のボタンは submit されるので注意
1. user.blade.php から、引数を持って、RetreckController.php へ(ok)
1. RetreckController.php で必要数のスクリプトを作成し、実行回数と制御情報を持って、multiProc.blade.php へ飛ぶ。(ok)
    1. 処理用に public multiProc を作成する。初回、max_loop 未定義 if (!array_key_exists('max_loop',$request->input()) ならば、スクリプトを作り、制御変数 loop=1 として一個目 を起動:そうでなければ、loop=loop+1 で次を起動。
    1. return view('multiProc',['smiles' => $p1, 'route_num' => $p2,'substance' => $p12, 'uid' => $uid,'max_loop' => $max_loop, 'loop' => $loop, 'fromCSV'=>$csv, 'userId'=> $userId]);(ok)進捗表示画面へ飛ぶ。
    1. csv を使いまわし、関数化して、list($p1, $p2, $p3, $p4, $p5, $p6, $p7, $p8, $p9, $p11, $p12)=getPrms($l);として、必要な引数を抽出。 ~~か、async#n.sh をばらして拾うか？ ~~
1. multiProc.blade.php で、進捗を表示して、終わったら、データベースに登録して、RetreckController.php へ飛ぶ。
    1. データベースの自動登録用の on click を作る。<- (anytime)
    1. 戻るための隠れ form を作り、計算が終了で button.click で戻る。
    1. return view('multiProc', ['smiles' => $p1, 'route_num' => $p2,'substance' => $p12, 'uid' => $uid,'max_loop' => $max_loop, 'loop' => $loop, 'fromCSV'=>$csv, 'userId'=> $userId]);
1. RetreckController.php で、データベースへ登録して、終わりでなければ、手順2に戻る。
1. user.blade.php へ飛ぶか、multiProc.blade.php で実行レビューを出して、戻り待ちにする。<-- 検討：とりあえず user 画面へ移動で実装

## 不具合修正
1. multiProc.blade.php で、探索終了後に、onclick で ajax の addDb()を呼び出すと、結果が重複レコードになる。
    1. データーベースへの保存を、multiProc.blade.php -> ajax: RereckController.php->addDBではなく、multiProc.click()で POSTで、RetRekController.php-> multiProc->this.myAddDb() とシーケンスな同期処理に変更。
    1. in RetRekController.php -> multiProc では、max_loop が定義されているならば、探索後なので、addDb.py を呼び出す。
this->myAddDb($uid,$loop)。
    1. Bug 発見：addDb()では"async.sh"を見に行くが、シーケンス処理の時は "async#n.sh" とファイル名が違う。make_report/addDb.py に -s オプションで渡す必要があり。これで解決。
