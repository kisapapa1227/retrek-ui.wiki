# report (in readDb.py) のカバー頁に関して (12/11/2024）

## 反応経路の概略図

1. 制御配列が（カバー頁で、reactions summaryを作るデーター）
   1. branch \\[[7], [6], [5, 4, 3, 2, 1, 0]\\] <- 反応の塊、obj#0, obj#1, obj#2：それぞれが一つの反応に対応する。
   1. pos {1: [0, 1], 2: [4.4, 1], 0: [0.0, 2]}　<- obj#n を置く座標　\[x,y\]:反応のobj#1 は左欄の(0,1)に書く。
   2. proc {2: [0, 2], 3: [1, 2]} <- route#1 を構成する反応の塊:route#2 は反応[obj#0とobj#2]でできている。
1. svg の余白に関して
   1. 文字 H2O とかで失敗する！枠のみでなく描画コマンドの解釈が必要
   1. viewBox で領域を取る
   1. 直線コマンドは、M L H V (moveto, lineto, lolizontal, vertical) Z closepath
   1. ベジェ曲線は、C, s. q, T 
   1. 円弧は、A 
　 1. 結局、ベジェの解釈はせず、全描画座標の最大最小にマージンをつけて解決
   1. それぞれの引数(座標)の最大最小で描画領域を判断。

## ダウンロードの実装に関して

1. ajax でやると、python3 readDb.by ... が落ちる(秒で終わらない物)。
1. 確認用の pdf に関しては、
    1. ファイルがあれば表示、なければ、待機画面を表示して、作成、自動で戻る。
1. RetRekInfo.txt は、そのままで問題がない。
1. pdf/ppt の作成に関しては
    1. 待機画面を表示して作成で、自動ダウンロード <-- modal 化しないで、メッセージ枠に表示する。

## pdf/pptx を作成する場合
1. pdf の表示に関して、ajax でファイルの存在確認を行い、あれば、表示、なければ、作成
1. db.blade.php に、隠れ form (syncPdf)で必要情報の受け渡し、route('syncPdf')に飛ばす。
1. route/web.php に syncPdfを登録、RetrekContoroller に関数 syncPdf を準備
    1. exe.py の起動と同じ手順で、readDb.py を呼び出す。
    1. 起動確認後に、prm[modal]=yesで、db.blade.php に戻る。
1. db.blade.php で、if prm[nodal]==yes なら
    1. 作成中のreport (in readDb.py) のカバー頁に関して (12/11/2024）

## 反応経路の概略図

1. 制御配列が
   1. branch \\[[7], [6], [5, 4, 3, 2, 1, 0]\\] <- 反応の塊、obj#0, obj#1, obj#2
   1. pos {1: [0, 1], 2: [4.4, 1], 0: [0.0, 2]}　<- obj#n を置く座標　\[x,y\]
   2. proc {2: [0, 2], 3: [1, 2]} <- route#1 を構成する反応の塊
1. svg の余白に関して
   1. 線画では上手くいくが、文字 H2O とかで失敗する！枠のみでなく描画コマンドの解釈が必要
   1. viewBox で領域を取る
   1. 直線コマンドは、M L H V (moveto, lineto, lolizontal, vertical) Z closepath
   1. ベジェ曲線は、C, s. q, T 
   1. 円弧は、A 
　 1. 結局、ベジェの解釈はせず、全描画座標の最大最小にマージンをつけて解決
   1. それぞれの引数(座標)の最大最小で描画領域を判断。

## ダウンロードの実装に関して

1. ajax でやると、python3 readDb.by ... が落ちる。
1. pdf の移り変わりに関しては、
    1. ファイルがあれば表示、なければ、作成、自動で戻る。
1. RetRekInfo.txt は、そのままで問題がない。
1. pdf/ppt の作成に関しては
    1. 待機画面を表示して作成で、自動ダウンロード <-- modal 化しないで、メッセージ枠に表示する。

## pdf/pptx を作成する場合
1. ajax でファイルの存在確認を行い、あれば、表示、なければ、作成
1. db.blade.php に、隠れ form (syncPdf)で必要情報の受け渡し、route('syncPdf')に飛ばす。
1. route/web.php に syncPdfを登録、RetrekContoroller に関数 syncPdf を準備
    1. exe.py の起動と同じ手順で、readDb.py を呼び出す。
    1. 起動確認後に、prm[modal]=yesで、db.blade.php に戻る。
1. db.blade.php で、if prm[nodal]==yes なら
    1. 作成中の伝言を入れる。
    1. readDb.py が readDb{#id}{oper}.log に作業状態を入れる。
    1. setTimeout で、log が end になるかを確認する。end がでれば表示する。!手間を考えると、public/image/report にまとめた方が楽では？
1. 流れの確認
    1. db.blade.php : onclick=proc() -> showPdf(btn,'pdf',filenameForDownload)

## bd.blade.php から RetrekController.php の呼び出しの確認
1. readDb.py が短時間で済むもの(db, drop, thumbnail)は、forDownload で ajax で php/readDb.py は同期のプロセスで処理。
1. readDb.py が数秒以上の物は、showPdf/syncPdf/POST で、php/readDb.py の非同期プロセスで処理。
    1. db.blade.php には、prm[modal]=yes で、処理情報付きで戻る。
    1. readDb.py の進捗状態は setTimeout()の、$ajax で　readDb{id}normal.log を読んで判断する。
    1. 終了判定後は、表示か自動ダウンロードを行う。
1. showPdf (同期処理に関して）
    1. radiobutton 連動：file があれば何もしない。戻りは、modal=yes, filename={substance} at pid#{id}
    1. pdf ダウンロード、modal=yes, url=pdf, filename=fiename
    1. pptx ダウンロード、modal=yes, url=pptx, filename=filename
    1. 上の区別は filename.split[1]=pdf/pptx/else で判断する。 

## bd.blade.php で、ボタンの推移で、pdf を表示する部分の操作性改善
1. 左端のボタンを押した場合は、テーブルを閉じて、pdf を表示する。
     1. details が開かれた、details.open=true の瞬間ではテーブルがマップされておらず、飛び先が未定義。0.5秒待ってからクリックされている場所の一つ前に飛ぶ。
     1. 上の処理は、pdf を表示するだけの場合には行わない！ NonClosingPdf の場合には、1) pdf へ飛ぶ？飛ばない、のどちらかにするか？
     1. 上で、飛ぶ場合は、href=#forPDF で、その後は移動しない。
     1. 飛ばない場合は、移動自体しない。

## 出来れば、対応
1. pdf の表示、スクロールして上にする。
