## 11/18/2024 からの作業

## from file の作成に関して

## 構想
1. file から読み出して処理をする。
1. 自動でデータベースにも登録
1. 一括したサマリーファイルを作成
1. 途中で、処理を中断することも検討

## 技術論として
1. user.blade.php file から読み出す
     1. フォーマットは「DAINSORB-T-7,c1cc(OCCCCCCCC)cc(O)c1-N2N=c(cccc3)c3=N2,100,[5,0.5,2,2,2,1],['','50','','','10','0'],」
     1. (in user.blade.php) name=cui, value=3
1. 