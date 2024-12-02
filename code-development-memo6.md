## 11182024

## ユーザーフレンドリーな表記
1. 概ね、指示は日本語化
1. (proc.blade.php) 「データベースに追加する」は、探索が終わるまで、不可視
1. (proc.blade.php) 「経過時間(+残り時間)を表示」

## smiles (文字 vs 画像）の切り替え
1. table の表記の変更に関して
    1. 要素は wk=table.rows[simileCol].cells[j] でえられる。あらかじめ、smiles の行を覚えておく。
    1. wk.innerHTML="strings"/"<img src=hoge height='200px'>";の切り替えで行ける
1. smiles image を作るタイミング。
    1. データベースに登録するとき
    1. 上の切り替えで無いとき:Image.src=url で、onload出来たら貼り付け、onerrorなら->..-->readDb.py で画像作成した後、done を待って、setTimeout で1秒待ってから貼り付け。
1. smiles images の作成
    1. pdf/pptx と共通処理：ajax /dbAction,id=pid,oper=thumbnail

## pdf/pptx の座標の計算を修正する。
1. まず、svg を余白を取る手順を加える。
2. 位置を、ざっくりとして box 計算でなく、pixel で合わせる。
