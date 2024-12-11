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
1. 図表の描画は drawing.renderScale=self.scale でサイズの変更が可能<br>
1. 元のサイズが　page.scale=1 として、反応図を作成する。
1. 描画時に、page.scale で改行位置の計算
    1. 領域のマージンは固定　page.left=page.right, page.top=page.bottom --> 描画領域は (page.left / page.scale, page.button/page.scale)-((page.width-page.left *2)/page.scale, (page.height-page.top*2)/page.scale)
    1. draw_x=page.left+x/page.scale, draw_y=page.top+y/page.scale
    1.  pptx への変換は、中間座標を作らず、pdf にマップしてから、反転して、スケーリング

# svg の余白をなくすることに関して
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

## 表示するイメージサイズを反映して、x座標の計算
1. イメージの高さ、行間の指定にかんして、。
1. 基本的には逐次処理。最初の smiles をx0から始める。当然、サイズがあるので、ix,iy=getImageSize(fn)で関数化
1. x0 で図を描く。矢印の始点 ax=x0+ix+page.scale/10;触媒の大きさを計算

## readDb.py の改修に関して
1. connect <br>
[a0,[a1],[a2],a3,a4,a5,a6,[a7]]
1. a0: 開始の smiles
1. a1: 対応する smiles #id
1. a2: 親の番号：[],len(a2)<1 なら開始の反応
1. a3: 子の番号：a3<0 なら終了=成果物
1. a4: 成果物からさかのぼった反応数　（相対的なｘ座標として、ver1.0 では利用していた）
1. a5: 相対的な y座標
1. a6: 開始の場合にどれがstarting material かを決める(分子量・similarity)
1. a7:

## 準備：どこに何を書くか
1. 前処理で、object=[[type,pos,svg,size],,,]: dict={type,pos,dvt,size}
1. type: (1:成果物、2:触媒）に分ける
1. pos[]: 座標 type 1 だと[[x1,y1]]、type 2 だと[[x1,y1],[x2,y2]]: 
1. svg[]: type 1 だと [fn], type 2 だと [fn1, fn2]で、収束合成だと[]なし
1. size: [heigh,width]
1. y1 のみで、折り返し後の座標問題は解決？
1. #id: branch の時に座標を探すための hint
1. objs[line]=[obj,,,,]
1. branch[]# どこにつながるか。i.e.) line と #id が必要 <br>
branch=[[line,id],]

##　前準備作成の手順
1. ゴールからたどる。
1. tmp_goal=[n,line,tag]
2. item=objs[line][tag]
1. 
1. 深さの計算: max_depthを覚えておく。
1. for depth in max_depth:
1. image_size... の計算で、各々の層の深さを計算する。
1. 積算して,dict[#n][2]=depth_sum...