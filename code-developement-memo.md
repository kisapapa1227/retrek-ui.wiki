## 10042024 からの作業内容
まずは、advanced mode での出力用　web の設計

## 処理の流れを検討

1. retrek-ui/resouces/views/user.blade.php<br>
    検索画面から POST
2. retrek-ui/app/Http/Controllers/RetrekController.php<br>
    $process = new Process(["python3", "/var/www/html/ReTReKpy/exe.py", $smiles,....]);
3. retrek-ui/ReTReKpy/exe.py<br>
 　 関数myMct_modules/myMcts_modules/myPrint_route_HTML を呼び出す
4. retrek-ui/app/Http/Controllers/RetrekController.php<br>
 　 return view('resulttmp')
5. retrek-ui/resouces/views/resulttmp.blade.php<br>
 　 onclick="window.location.href='/search'

## 検索中に interactive に処理状態を表示する仕組み、難しい？<br>

interactive には、どうすれば良いのやら。
* 1)exe.py を非同期で回し、advanced の時は 'executing'に飛ぶ。
* 2)js で 定期的に phpに中間ファイルを送らせる。
* 3)終了したら、myResult に飛ばす。

行けそうな気がする。

easy *********************************<br>
        $process->start();

        $loop=0;
        while ($process->isRunning()){
        $third=new Process(['sleep','10']);
        $third->run();
        $loop=$loop+1;
        }

## Laravel に関して、途中経過の表示
1. retrek-ui/app/Http/Controllers/RetrekController.phpに飛ぶ<br>
milestone A<br>
background で exe.py を回す。
2. retrek-ui/resouces/views/progress.blade.phpへ飛ぶ<br>
return view('progress')
3. progress.blade.php のなかで、interval で php で exe.pyの実行結果の情報を貰う。<br>
4. 終了なら、RerekController.php に飛ぶ、、が、制御パラメータで、 milestone A に戻る。<br>
5. 通常の制御に戻る。
