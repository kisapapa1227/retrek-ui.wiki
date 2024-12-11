## 11182024

## ユーザーフレンドリーな表記
1. 概ね、指示は日本語化
1. (proc.blade.php) 「データベースに追加する」は、探索が終わるまで、不可視
1. (proc.blade.php) 「経過時間(+残り時間)を表示」

# 以降は、db.blade.php のデータベースの表記に関するメモ

## smiles (文字 vs 画像）の切り替え
1. table の表記の変更に関して
    1. 要素は wk=table.rows[simileCol].cells[j] でえられる。あらかじめ、smiles の行を覚えておく。
    1. wk.innerHTML="strings"/"<img src=hoge height='200px'>";の切り替えで行ける
1. smiles image を作るタイミング。
    1. データベースに登録するとき
    1. 上の切り替えで無いとき:Image.src=url で、onload出来たら貼り付け、onerrorなら->..-->readDb.py で画像作成した後、done を待って、setTimeout で1秒待ってから貼り付け。
1. smiles images の作成
    1. pdf/pptx と共通処理：ajax /dbAction,id=pid,oper=thumbnail

# 以降は、readDb.py での pdf/pptx の描画に関するメモ

## pdf/pptx の refinement
1. svg の余白を取る。
2. 位置を、ざっくりとして box 計算でなく、pixel で合わせる。

# 以降は、readDb.py での pdf/pptx の描画に関するメモ

## pdf の座標系
1. 左下が原点で　(0,0)-(210*mm,297*mm) 297*mm= 841.8.. pixel
1. 図表の描画は drawing.renderScale=self.scale でサイズの変更
1. 元のサイズが　page.scale=1 として、反応図を作成する。
1. 描画時に、page.scale 大きさ変更、描画領域は拡大、改行位置の計算
    1. 領域のマージンは固定　page.left=page.right, page.top=page.bottom --> 描画領域は (page.left / page.scale, page.button/page.scale)-((page.width-page.left *2)/page.scale, (page.height-page.top*2)/page.scale)
    1. draw_x=page.left+x/page.scale, draw_y=page.top+y/page.scale
    1.  pptx への変換は、中間座標を作らず、pdf の座標を上下反転して、スケーリング

## svg の余白をなくすることに関して
1. html での動作確認では不十分で、svg2rlg がエラーで落ちる。<br>
easy: < width='200 px' height='101 px' viewBox='0 51 200 101'>
< width='200px' height='200px' viewBox='0 0 200 200'>
svg2rlg では px の前にスペースを入れてはいけない。
1. 縦横比が変わったことに対する対応。<br>
ret=subprocess.run(['identify',gn],capture_output=True,text=True).stdoutで画像サイズ(ix、iy)を取り出す。
1. pptx では解像度が低い+線が太すぎる。svg 内の stroke-width=2.0px -> 1.0pxに変更。mag=360;convert -density mag に変更
1. 位置合わせ：基本は pdf(x,y)で合わせる。pptx の座標系は右上原点で、図の張り込みも、右上指定。<br>
高さは identify で 画像サイズ(ix,iy)を取得して、矢印は self.scale\*0.5、 触媒は self.scale\*0.55、 成果物は self.scale\*0.5-iy/2.0\*drawing.renderScaleで調整
（高さ方向は調整 ok)

## データベースから読み込んだ描画情報に関して
1. connect <br>　# 反応のつながりの記述
[a0,[a1],[a2],a3,a4,a5,a6,[a7]]
1. a0: 開始の smiles
1. a1: 対応する smiles #id
1. a2: 親の番号：[],len(a2)<1 なら開始の反応
1. a3: 子の番号：a3<0 なら終了=成果物
1. a4: 成果物からさかのぼった反応数　（相対的なｘ座標として、ver1.0 では利用していた）
1. a5: 相対的な y座標
1. a6: 開始の場合にどれがstarting material かを決める(分子量・similarity)
1. a7:

## page.scale に合わせて、実際の pdf での座標を計算する。object は、type=[1:反応物(=前の生成物）,2:触媒＋矢印]
1. 前処理で、object=[[type,pos,svg,size],,,]: dict={type,pos,dvt,size}
1. type: (1:反応物、2:触媒）に分ける
1. pos[]: 座標 type 1 だと[[x1,y1]]、type 2 だと[[x1,y1],[x2,y2]]　（矢印の始点、終点）
1. svg[]: type 1 だと [fn], type 2 だと [fn1, fn2]で、収束合成だと[]なし
1. size: [heigh,width]
1. 収束合成などの場合、line1=「始まり反応物、、、最終生成物」、line2=「次の始まりの反応物、、、収束合成の生成物」と line の概念で分ける。
# objs[line]=[obj,,,,]

##　object 作成の手順
1. ゴールからたどる。
1. 収束合成=反応物が複数=反応が分岐する場合（コードでは2分岐にしか対応していない）、tmp_goal.append([n,line,tag])として分岐の開始点を保存する。
2. 現在の line が「始まりの反応物」に到達したら、分岐した反応が無いか調べる len(tmp_goal)>0
#あれば、新しい object としてゴールからたどる。

## y 座標の計算
1. objects[object1,,,] 
# 初めに、収束合成の y 座標を計算する。object1 と object2 が重なる部分の、object1の底辺とobject2の上辺の y座標を調べる。object2 を重ならないように下にずらす。
# paga.scale を加味して、ページからはみ出す位置の前後(reg1,reg2)で、reg1 の底辺とreg2の上辺を調べる。reg2 を重ならないように右下にずらす（line feed)
