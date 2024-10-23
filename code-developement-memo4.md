#2024/10/22 からの作業

smiles 以外の情報の処理、及び、データベース化に関する作業

## 中間ファイルに関して
反応式をhoge.txtに書き出すのみでなく、
Route 1</br>
for each node ....</br>
[node.visits,node.total_scores,node.depth,node.state.rxn_rule,node.state.rxn_applied_mol_idx])を</br>
csvで、hoge.txt_infoに書き出しておく。

## RouteAnalyzer の覚書 (多段反応の経路記述）
rainbow/retrek-ui/public/images/report/JNC_LED.pdf
connect が整理済みで、</br>
Route:1..[['COc1ccccc1C1CCCCC1C1CCCC1', [3], [], 1, 0.0, 0, 1, [0]], ['Oc1ccccc1C1CCCCC1C1CCCC1', [4], [0], 2, 4.5, 0, 0, [0, 2]], ['O=S(=O)(Oc1ccccc1C1CCCCC1C1CCCC1)C(F)(F)F', [4], [1], 3, 10.0, 0, 0, [1, 2]], ['Fc1cc(-c2ccccc2C2CCCCC2C2CCCC2)cc(F)c1F', [4], [2], -1, 17.5, 0, 0, [0, 1]]]
とsmiles のデータとして、
fn=getName(a,b,dr=dr)

smiles=getSmiles(route,all)</br>
for n, proc in enumerate(smiles):</br>
   for m,comp in enumerate(proc):</br>
smile2sgv((n+1)+"x"+(m+1))
i.e) smiles があれば良いが、

## 付随情報、及び、データベースの検討
smiles に関しては、routeAnalyer で処理した、smiles 情報を書き出す。
node_infoに関して、現状は、そのままべた書きで入れておく。。。か？
Route に分けるか？
分けよう。

Tableとは？
1. searchList
smiles、calonical smiles, date, substance (or Id), search parameters..
機能するためには、一目で何を検索したか分る必要あるが、、、uniqueId=substance + date かな？
1. routeList
uniqueId、route1, 

