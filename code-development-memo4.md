## 2024/10/22 からの作業

## バックエンド：主にデータベース化に関する作業（ユーザー管理含む）

## 中間ファイルに関して
反応式をhoge.txtに書き出すのみでなく、node情報<br>
[node.visits,node.total_scores,node.depth,node.state.rxn_rule,node.state.rxn_applied_mol_idx]を<br>
csvで、hoge.txt_infoに書き出しておく。重複を取り除くなどの前処理を行った後、データベースに登録する。
```math
x^{\prime}=\frac{\alpha}{\sum_{-\inf}^{\inf}\frac{\Delta x}{\lim_{n \to 0}x}}\hspace{10ex}
tex のテスト（意味はない）
```

## RouteAnalyzer の覚書 (多段反応の経路記述）
rainbow/retrek-ui/public/images/report/JNC_LED.pdf<br>
Route:1<br>
********
[connect] は、<br>
[[ 'COc1ccccc1C1CCCCC1C1CCCC1', [3], [], 1, 0.0, 0, 1, [0]], ['Oc1ccccc1C1CCCCC1C1CCCC1', [4], [0], 2, 4.5, 0, 0, [0, 2]], ['O=S(=O)(Oc1ccccc1C1CCCCC1C1CCCC1)C(F)(F)F', [4], [1], 3, 10.0, 0, 0, [1, 2]], ['Fc1cc(-c2ccccc2C2CCCCC2C2CCCC2)cc(F)c1F', [4], [2], -1, 17.5, 0, 0, [0, 1]]]
********
[smiles] は、<br>
[['[H][H]', 'COc1ccccc1C1=C(C2CCCC2)CCCC1', '>', 'COc1ccccc1C1CCCCC1C1CCCC1'], ['O', 'COc1ccccc1C1CCCCC1C1CCCC1', 'BrB(Br)Br', '>', 'Oc1ccccc1C1CCCCC1C1CCCC1'], ['Oc1ccccc1C1CCCCC1C1CCCC1', 'O=S(=O)(Cl)C(F)(F)F', 'CCN(C(C)C)C(C)C', '>', 'O=S(=O)(Oc1ccccc1C1CCCCC1C1CCCC1)C(F)(F)F'], ['O=C([O-])[O-]', 'OB(O)c1cc(F)c(F)c(F)c1', 'O=S(=O)(Oc1ccccc1C1CCCCC1C1CCCC1)C(F)(F)F', '>', 'Fc1cc(-c2ccccc2C2CCCCC2C2CCCC2)cc(F)c1F']]
********
[info]とは、<br> 
[[2,0.5310596742900088,4,[H:1][H:2].[#6:3]-[#6:4]=[#6:5](-[#6:6])-[#6:7]>>[#6:3]-[#6:4]-[#6:5](-[#6:6])-[#6:7],5,],[39,0.09494514340627902,3,[#8:1].[#6:2]-[#8:3]-[#6:4].[Br:5][#5:6]([Br:7])[Br:8]>>[#6:2]-[#8:3],2,],[208,0.9427429730218958,2,[#6:1]-[#8:2].[#6:3][S:4]([Cl:5])(=[O:6])=[O:7].[#6:8]-[#6:9]-[#7:10](-[#6:11](-[#6:12])-[#6:13])-[#6:14](-[#6:15])-[#6:16]>>[#6:1]-[#8:2][S:4]([#6:3])(=[O:7])=[O:6],2,],[3055,11.246853811596385,1,[#8-:1]-[#6:2](-[#8-:3])=[O:4].[#8:5]-[#5:6](-[#8:7])-[c:8](:[c:9]):[c:10].[F:11][C:12]([F:13])([F:14])[S:15](=[O:16])(=[O:17])[#8:18]-[c:19](:[c:20]):[c:21]>>[c:9]:[c:8](:[c:10])-[c:19](:[c:20]):[c:21],0,3750,9.411197691198417,0,,,]]
<br>

## addDb.py
routeAnalyzer の smiles -> [connect] 作成部分を流用で、データベースに登録する agent を作成する。

流れの検討
1. proc.blade.php : on click （ajax) -> /addDb
1. RetrekController.php : class addDb
1. addDb.py

データフローの確認、
1. userId:は laravel のシステムで管理<br> 
use Illuminate\Support\Facades\Auth;<br> 
$user = Auth::user();<br> 
user:{"id":2,"name":"kisa","email":"kisa@kisa","email_verified_at":null,"created_at":"2024-10-03T02:52:27.000000Z","updated_at":"2024-10-03T02:52:27.000000Z"}
1. options は async.sh から拾う、関数間のパラメータの受け渡しなし。<br>
/usr/bin/python3 /var/www/html/ReTReKpy/exe.py 'Fc1cc(-c2ccccc2C2CCCCC2C2CCCC2)cc(F)c1F' '10' '[5,0.5,2,2,2,1]' '' '50' '' '' '10' '0' '1Gs487zBS0T5h7MxFg42KyrjwYXKX7VI9QSey9e2' 'True' 'ok' 1> /dev/null 2>/dev/null &
1. Laravel 自体は singleUser singleSession だが、multiUsers login は可能なので、パラレル処理になる可能性があり、 Unique id で区別しないと、いろいろかぶる。
original の仕様はmultiSession は想定していない。(multiSession が、実用的かはさておき）あとでなおすことになると面倒だから、関連ファイルを Unique id で区別して、 実行は scyn.sh -> ${uid}_scyn.sh で対応、、、、ユーザー管理が、同一ユーザー名に寛大、メアドで判別なので、メアドを流用して、'@.'などの特殊文字を取り除いて、${uid}を作成する。中間ファイルはpublic/images/${uid}に保存。
1. 対象ファイル、RetrekController.php、exe.py, myMcts_modules.py (fn で上位より貰うので影響なし)、RetrekController.php、routeAnalyzer.py。
1. async.sh で (ps aux | grep exe.py)で二重起動を制限は、exe.py の引数に $uid を追加で、(grep $uid) で検索ユーザーを判別する。
1. レポートの保存場所も、public/images/report から public/images/$uid/report に変更。データの受け渡し、askProc の戻りに $uid を追加し、proc.blade.php に戻す。

## 付随情報、及び、データベースの検討
Laravel のデフォルトだと、データベースのハンドリングはPHPだが、細かい処理では地獄では？<br>
sqlite by python で実装<br>

smiles に関しては、routeAnalyer で処理した、smiles 情報[route]を利用。
レコード(routeList)は、<br>
#search #route [connect] [smiles] [node_info]

## Tableは?
1. searchList#検索条件<br>
(id integer primary key, user text, smiles text, cSmiles text, date text, substance text, loop integer, factors text, options text);
UI 上では、、、substance + date で識別？(GUIで smiles の画像を入れるか？ time cost で検討 -> smiles#id.svg でプールしとく)
1. parent(id integer, total text, sub text)#　first page の関連図情報
1. searchTable#Id #検索結果<br>
(route int, connect_list text, smiles_list text, info_list text);<br>
配列を文字列につなげて入れておく。
1. 文字列から戻す（in readDB.py)<br>
.....

## routeAnalyzer を分割、変更して
1. データーベースへの書き込み(addDb.py)
      1. ~~async.sh から必要な情報を取得する：デバッグモード以外で引数はない。~~
      1. $user 管理に伴い、addDB.py -u $userId -d /var/www/html/public/images; $userIdの指定は必須。
      1. /.addDb (RetrekController.php) -> process(python3, addDB,,,,)
      1. proc.blade.php (onclick=AddDb; ajax)で ./addDb (RetrekController.php)へ
1. データベースから描画(readDb.py)
      1. python3 readDb.py -id #n (id number in database)

## user id : Auth::user() に関して
1. user.blade.php と proc.blade.php から、RetrekController.php を呼び出したとき、渡されている Auth::user()が異なる。正しくは、user.blade.php から呼び出した時の値が欲しい。
1. 正しく理解、正しく対応。学習コストが払えない！
1. user.blade.php -> RetrekContrller.php -> (async exe.py) + return view('proc') -> proc.blade.php -> ajax (proc+addDB) -> RetrecController.php の順で $uid を送り出す。
1. addDb.py : stdout に substance の情報を混ぜて、RetrekController.php で切り出して、proc.blade.php に戻して、*** is saved. と表示する。

## 経過時間の表示
1. 経過時間（１秒ごとの割り込み）、及び、１０秒に一回程度