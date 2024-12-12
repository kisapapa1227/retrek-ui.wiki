# report (in readDb.py) のカバー頁に関して (12/11/2024）

## 反応経路の概略図

1. 制御配列が
   1. branch \\[[7], [6], [5, 4, 3, 2, 1, 0]\\] <- 反応の塊、obj#0, obj#1, obj#2
   1. pos {1: [0, 1], 2: [4.4, 1], 0: [0.0, 2]}　<- obj#n を置く座標　\[x,y\]
   2. proc {2: [0, 2], 3: [1, 2]} <- route#1 を構成する反応の塊
1. 座標の指定
   1. ああ
1. svg の余白に関して
   1. 線画では上手くいくが、文字 H2O とかで失敗する！
1. viewBox で領域を取る
1.　直線コマンドは、M L H V (moveto, lineto, lolizontal, vertical) Z closepath
1. ベジェ曲線は、C, s. q, T 
1. 円弧は、A 
