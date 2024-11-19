## 11182024

## ユーザーフレンドリーな表記
1. 概ね、指示は日本語化
1. (proc.blade.php) 「データベースに追加する」は、探索が終わるまで、不可視
1. (proc.blade.php) 「残り時間のみでなく、経過時間を表示」

## smiles (文字 vs 画像）の切り替え
1. table の表記の変更に関して
    1. 要素は table.rows[i].cells[j].firstChild.data でえられる
    1. createElement('img')で図は作れる。