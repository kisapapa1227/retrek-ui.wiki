#2024/10/22 からの作業

smiles 以外の情報の処理、及び、データベース化に関する作業

## 中間ファイルに関して
反応式のみでなく、
Route 1</br>
for each node ....</br>
* Visit frequency to node:{node.visits}
* The Total score: {node.total_scores / node.visits}
* The node depth: {node.depth} {node_label}<- no need
* Apply reverse reaction rule: {rxn_rule}<- node 1 にはない。
を保存<br>{rxn_rule}
Reaction applied molecule index: {idx +1}
{node.state.rxn_applied_mol_idx}

## 付随情報、及び、データベースの検討
処理をしてからだろう。あまり考えずに、nodeのプロパティー全書きでいいのでは？