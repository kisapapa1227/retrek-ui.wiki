## 10172024からの作業メモ

## advanced mode 用の非同期処理に関して

exe.pyをoriginal mode では同期、advanced mode では非同期で呼び出す。データの受け渡しは memo2 の通り。
**proc.blade.php** で、非同期での進捗状況を把握するため、reload で PHP を起動させると、何故か、exe.py が多重実行されるので、ajax を埋め込む。

手順：</br>
### reloadの代わりに(in proc.blade.php)、<br>
$(function(){<br>
    $.ajax({<br>
      headers: {'X-CSRF-TOKEN' : $('meta[name="csrf-token"]').attr('content')<br>
      },<br>
      url: '/askProc', // routes/web.php でとび先を設定<br>
      method: 'POST',<br>
      data: {<br>
        'id': "{{$substance}}",<br>
      },<br>
    }).done(function (data){<br>
      count=data.currentRoute;<br>
    }).fail(function () {<br>
      console.log('fail');<br>
    });<br>
//window.location.reload();
});<br>

### (in routes/web.php)</br>
Route::post('/askProc', [RetrekController::class, 'askProc'])->name('askProc');</br>

### (in RetrekController)<br>
public function askProc()...どこまで処理が終わったかを戻すを作る。多分、あとで拡張</br>
を作る。

## 非同期では、python が動かない件
原因究明、解決は保留。システムコマンド、スクリプトは実行できるので、非同期の場合は、コマンドをスクリプトファイルに吐き出して、shでスクリプトファイルを起動。
~~<-- ただし、(状況から判断して)プロセスが起動する前に return すると落ちる。原因は不明だが、適当な時間 sleep で待機後、return で解決。i.e.)process.start();sleep(20);return view(proc, [op1, op2,,,]);</br>~~
<-- python3 のVM が起動してから return する。 i.e) ps aux | grep sail | grep python | grep exe.py と同等のコードで実行確認後に戻るように変更 (数秒で行ける）

## お約束で、パイプのバッファーオーバーフロー問題
スクリプト async.sh で exe.py のエラー出力が詰まって、落ちる。<br>
実行時に、1>/dev/null, 2>/dev/null を加える。<br>
async.sh に、多重起動を禁止するループを入れる。

## キャンセル処理
検索中に「戻るボタン」で、</br>
1. Route::get('/kRet', [RetrekController::class, 'kRet'])->name('kRet'); # web.php</br>
1. exe.py の pid を ps aux で調べて、 kill pid; # RetrekController.php</br>
1. return view('user', ['favoriteRoutes' => $favoriteRoutes]); # RetrekController.php

実行ジョブを停止して、user.blade.php に戻る。

## 検索中にブラウザーが active でないと、pdf が作られない？
失敗する条件が再現できない。もし、必要であれば、検索終了時に pdf 作成 button を作成する。

