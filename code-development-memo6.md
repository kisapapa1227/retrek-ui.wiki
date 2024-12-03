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

## pdf/pptx の refinement
1. svg の余白を取る。
2. 位置を、ざっくりとして box 計算でなく、pixel で合わせる。

## svg の余白に関して
1. html で smiles を表示するために、作成したルーチンでは整合性が不十分で、svg2rlg がエラーで落ちる。<br>
easy: < width='200 px' height='101 px' viewBox='0 51 200 101'>
< width='200px' height='200px' viewBox='0 0 200 200'>
svg2rlg では、px の前にスペースを入れてはいけない様だ。
1. 大きさ

