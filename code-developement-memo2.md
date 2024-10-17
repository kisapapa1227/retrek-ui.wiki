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

## Laravel に関して、途中経過の表示：王道断念
1. retrek-ui/app/Http/Controllers/RetrekController.phpに飛ぶ<br>
milestone<br>
background で exe.py を回す。
2. retrek-ui/resouces/views/progress.blade.phpへ飛ぶ<br>
return view('progress')
3. progress.blade.php のなかで、interval で php で exe.pyの実行結果の情報を貰う。<br>
4. 終了なら、RerekController.php の milestone に戻る。 
5. 元の制御に戻る。

## Laravel に関して、途中経過の表示
非同期プロセスのプロセスハンドラーを、php (server)処理から JS (client)に飛ぶと、PHPに戻った時に、同じハンドルを握る手段が不明（原理的にはオブジェクトをファイル保存、読み出すれば可能のはずだが）。実行結果等はパイプ処理をせずに、stderr, stdout を実ファイルに落とそう。

orignal の処理は変更なし。
retrek-ui/app/Http/Controllers/RetrekController.php<br>
から、cuiで判断して、非同期で myExe.py へ飛ぶ。その他の流れは 王道断念と同様。
標準出力は hoge.stdout/stderr へ。
catch で error.stop ファイルを作成。
制御は、proc.blade.php で、javascript のinterval で状況判断。
## 具体的な作業記録(10152024)
1. ReTReK/exe.py をオリジナルに戻す。
2. 進行中に、Advanced/fromFile ようは、ReTReK/myexe.py に変更
3. proc.blade.php のテスト
4. Process.start() での非同期処理がうまく行かない。exec(command &)で実行も安定しない。exe.py を同期、非同期で使い分けよう。

exe.py/myExe.py に分けると、原因不明だが旨くいかない。exe.py を同期、非同期で処理するように手順を変更する。

テストをすると、sh は同期・非同期で同じ挙動だが、python3 は動かん（起動しない）。process.wait（）で待たせると、動く。
解決策として妥当か不明だが、shスクリプトを吐き出して、動かすか？