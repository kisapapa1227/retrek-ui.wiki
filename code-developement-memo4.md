#2024/10/22 からの作業

smiles 以外の情報の処理、及び、データベース化に関する作業

## 中間ファイルに関して
反応式をhoge.txtに書き出すのみでなく、
Route 1</br>
for each node ....</br>
[node.visits,node.total_scores,node.depth,node.state.rxn_rule,node.state.rxn_applied_mol_idx])を</br>
csvで、hoge.txt_infoに書き出しておく。

## 付随情報、及び、データベースの検討
smiles に関しては、routeAnalyer で処理した、smiles 情報を書き出す。
node_infoに関して、現状は、そのままべた書きで入れておく。。。か？
Route に分けるか？
分けよう。

Tableとは？
1. searchList
smiles、calonical smiles, date, substance (or Id), search parameters..
