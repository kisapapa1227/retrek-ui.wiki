だいたい 09202024 までの作業<br>
pdf/pptx の作成のために、python のパッケージを追加</br>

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
id=name="substance" : 保存名を作成。<br>
radio button name="cui": exec.py での分岐用変数<br>
id=name="fromCSV":fileRead:ファイルの読み込み<br>
radio button の値 id="Original/Single/FromFile"で input の可視・不可視の制御を行う<br>
************************************
retrek-ui/ReTReKpy/RetrekController.php を編集<br> 
ccc=input('cui'),csv=input('fromCSV')で制御変数を受け取る。
<br>
<br>
<br>

************************************
retrek-ui/ReTReKpy/exe.py を編集<br>
Original vs Advance mode (Single/fromFile) の場合、パラメータ cui を False/True で切り替える<br>
Original mode の場合は、mcts_modules を呼び出し、
Advanced mode の場合は、myMcts_modeuls から関数を呼び出す。
**
knowledgeWeights:の項目を、配列を準備して、デフォルト値$weight=array("5.0","0.5","2.0","2.0","2.0","1.0")を指定<br>
**





