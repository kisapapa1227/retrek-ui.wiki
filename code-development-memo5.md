## 2024/10/30 からの作業

## データベースのインターフェースに関して
## 流れの概要

1. user.blade.php で Database を選択し「検索」で、 RetrekController.php に飛んで、readDb.py を同期で呼び出し、戻り値をjson でdb.blade.php に渡す。
1. db.blade.php で検索データの表記
    1. 条件件検索。
    1. pdf/ppt を作る。
    1. 削除する。

## データベースのインターフェースに関して
1. user.blade.php にデータベース管理画面を呼び出す経路を入れる。advanced,FromFile, database
1. RetrekController.php : class database <-- exepy に一端とんでから、ほかに行く？ 
    1. async.sh の変更：username/email をフィールドとして入れておく。
    1. ~~そのまま、PHP で database.blade.php に行くか~~　学習コストめんどい
    1. python に json を作らせて、その戻り値で db.blade.php に行くか？
1. web load時に php で python の output を転送して、searchList を表示する。
1. 作業 1)選択して、onclick でpythonを回して、pdf を作る。
1. 作業 2)削除

## php -> javascript へのテーブルデータの受け渡し
1. readDb -> RetrekControl.php は、stdout 渡しになるので、、、
    1. searchList(id, user, uname, email, smiles, cSmiles, date, substance, loop, factors, options text);')
    2. レコード毎の JsonArray を作ろうとしたら悪戦苦闘。フィールドごとに配列を作り、id[],user[]と個別に渡そう。
    1. readDb 側は、table<--record1###record2###で、record<-field1##field2##をexplode で切り分け、field 毎に配列に入れる。<--- record0はfield の名前を入れて自動化。 
    1. RetreckContro.php では、$record=explode("###",$table)でレコードの切り分け、field=exploe("##",$record)でフィールとの切り分け。
$prm['name']= $fieldName()、$prm['body']=$table();で受け渡し。
1. RetrekControl.php -> db.blade.php は、json 渡し
    1. RetrekControl は、view（'db',$prm);
    1.  受け取る側は、fname=@json($name), table=@json($body)<-- fname はフィールドネームの配列、table=array{$fname}[]

## 表を書こう(bd.blade.php) onclick の流れ
1. table のidでエレメントを取って、checkBox をつけてレコードを作成
1. onClick ajax で RetrekController.py -> dbAction に飛ぶ*1
1. テーブルを削除するときは、script の読み直しが必要、、、か
1. pdf は ajax で書く、、、か、あれば、radio button の段階で表示か？　-> ないけど作りますか？的な
1. pptx は popup で作って、ダウンロードか？ 
readDb.py

## 結果(pdf)の表示に関して*1
1. radioButton : id　で 結果(pdf)を表示する。　id を選択する。 
1. cellText.setAttribute('onchange','showPdf(this)');でボタンにイベントをつける
1. id の変更時に、showPdf()が呼ばれ、 ajax で　/dbAction を呼び出す。id=id, oper=askPdf
1. dbAction で、readDb.py -id #id が同期でよばれ、ファイル名を戻す。
1. readDb.py で（オプションあり）、pdf が存在しなければ作る。あれば、作らない、強制的に作る、-force

## 結果(pptx)のdownloadに関して*
1. 処理ボタンで proc()へ飛ぶ。 (in db.blade.php)
1. radiobutton で、show pdf/download as pptx/delete record を判別。
1. proc()- bts=getElementsByName("pid") のchecked を探して処理:pid=bt.id.split(":")[1]
1. ファイル名を"日付+物質名"。forDownload(pid,oper,filename)にファイルの作成とダウンロードを関数化
1. ajax で、/dbAction で id=pid, oper=askPptx で呼び出す・
1. （多分可能だけど）複数ダウンロードする、許可を求められたり、挙動不審なので、id がセレクトされてるものをひとつづつダウンロードに変更。

## レコードの削除
1. pdf/pptx の処理と共通化。oper=drop として、readDb.py で処理。
1. bd.blade.php の戻り値を、data.pdf=reload として、テーブルの描画のために location.reload する。

## データベース情報のダウンロード
1. smiles/nodes は、テキストファイルでダウンロード
1. pdf/pptx と共通処理。oper='db'

