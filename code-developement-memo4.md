#2024/10/22 からの作業

smiles 以外の情報の処理、及び、データベース化に関する作業。検索結果の一覧表示まで

## 中間ファイルに関して
反応式をhoge.txtに書き出すのみでなく、<br>
[node.visits,node.total_scores,node.depth,node.state.rxn_rule,node.state.rxn_applied_mol_idx])を<br>
csvで、hoge.txt_infoに書き出しておく。必要であれば、重複を取り除くなどの前処理を行った後、データベースに登録する。

## RouteAnalyzer の覚書 (多段反応の経路記述）
rainbow/retrek-ui/public/images/report/JNC_LED.pdf<br>
Route:1<br>
********
connect とは
********
<br>
[['COc1ccccc1C1CCCCC1C1CCCC1', [3], [], 1, 0.0, 0, 1, [0]], ['Oc1ccccc1C1CCCCC1C1CCCC1', [4], [0], 2, 4.5, 0, 0, [0, 2]], ['O=S(=O)(Oc1ccccc1C1CCCCC1C1CCCC1)C(F)(F)F', [4], [1], 3, 10.0, 0, 0, [1, 2]], ['Fc1cc(-c2ccccc2C2CCCCC2C2CCCC2)cc(F)c1F', [4], [2], -1, 17.5, 0, 0, [0, 1]]]<br>
[['[H][H]', 'COc1ccccc1C1=C(C2CCCC2)CCCC1', '>', 'COc1ccccc1C1CCCCC1C1CCCC1'], ['O', 'COc1ccccc1C1CCCCC1C1CCCC1', 'BrB(Br)Br', '>', 'Oc1ccccc1C1CCCCC1C1CCCC1'], ['Oc1ccccc1C1CCCCC1C1CCCC1', 'O=S(=O)(Cl)C(F)(F)F', 'CCN(C(C)C)C(C)C', '>', 'O=S(=O)(Oc1ccccc1C1CCCCC1C1CCCC1)C(F)(F)F'], ['O=C([O-])[O-]', 'OB(O)c1cc(F)c(F)c(F)c1', 'O=S(=O)(Oc1ccccc1C1CCCCC1C1CCCC1)C(F)(F)F', '>', 'Fc1cc(-c2ccccc2C2CCCCC2C2CCCC2)cc(F)c1F']]<br>

## 付随情報、及び、データベースの検討
smiles に関しては、routeAnalyer で処理した、smiles 情報[route]を利用。
データベースには、検索id/route [route][node_info]でレコードを作成する。

Tableとは？
1. searchList
smiles、calonical smiles, date, substance (or Id), search parameters..
機能するためには、一目で何を検索したか分る必要あるが、、、uniqueId=substance + date かな？
1. routeList
uniqueId、route1, 

## データベースに関して
Laravel のデフォルトだと、php でデータベース？は地獄では？<br>
sqlie by python で実装
1. web road時に php で python の output を転送して、searchList を表示する。
1. 作業 1)選択して、onclick でpythonを回して、pdf を作る。
1. 作業 2)削除