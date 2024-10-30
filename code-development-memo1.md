## だいたい 09202024 までの作業<br>
## Advanced mode: pdf/pptx で反応図作成のメモ
出力結果を pdf/pptx 形式で作成するために、python のパッケージを追加</br>

pip install IPython, reportLab, svglib<br>
pip install python-pptx, Levenstein<br>
apt install imagemagick</br>
*************************************
（考えなしに）<br>
中間ファイルは<br>
/var/www/html/public/images/***.txt<br>
レポートは<br>
/var/www/html/public/images/reports/***.pdf or pptx<br>
レポート用画像ファイル（使い捨て）は<br>
/var/www/html/public/images/tmp/???.sgv or png<br>
を作成<br>
************************************
interface advanced mode & fromFile を実装するために<br>
resources/views/user.blade.php<br>
を編集<br>
advanced mode 用に<br>
id=name="substance" : 物質名/保存名の入力フォームを追加。<br>
radio button name="cui": exec.py で,mode による処理分岐用変数のラジオボタンを追加<br>
id=name="fromCSV":fileRead:ファイルの読み込み用入力フォームを追加<br>
radio button の値 id="Original/Single/FromFile"で input の可視・不可視の制御を行う<br>
************************************
retrek-ui/app/Http/Controllers/RetrekController.php を編集<br> 
ccc=input('cui'),csv=input('fromCSV')で制御変数を受け取る。<br>
$process = new Process(["python3", "/var/www/html/ReTReKpy/exe.py", $smiles, $route_num, $knowledge_weights, $save_tree, $expansion_num, $cum_prob_mod, $chem_axon, $cui, $csv, $selection_constant, $time_limit, $csrf_token, $substance]);<br>
の呼び出し。$cui='True/False'を渡す。<br>
fromCSV は実装途中。まとめファイルの自動作成など要設計。
************************************
retrek-ui/ReTReKpy/exe.py を編集<br>
Original vs Advance mode (Single/fromFile) の場合、パラメータ cui を False/True で切り替える<br>
Original mode の場合は、mcts_modules を呼び出し、
Advanced mode の場合は、myMcts_modeuls から関数を呼び出す。
**
knowledgeWeights:の項目を、配列を準備して、デフォルト値$weight=array("5.0","0.5","2.0","2.0","2.0","1.0")を指定<br>
************************************
myMcts_modules/myPrint_route_HTMLを作成（mcts_modules.py のコピー）<br>
開発上の都合で、mcts_modules.py を踏襲して、exe.py より route の回数だけ呼びだされる形で処理を行うが、非効率的。
時間があるときにフローを検討しよう。


