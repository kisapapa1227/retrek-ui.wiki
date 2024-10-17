10172024からの作業メモ

## advanced mode 用の非同期処理に関して

exe.pyを同期、非同期で作業するように検討。
proc.blade.php で、reload すると、何故か、Process が多重実行されてしまうので、reload せずに済むように、ajax を埋め込む。

手順：
reloadの代わりに（in proc.blade.php)、<br>
    $.ajax({
      headers: {'X-CSRF-TOKEN' : $('meta[name="csrf-token"]').attr('content')
      },
      url: '/askProc', // routes/web.php でとび先を設定
      method: 'POST',
      data: {
        'id': substance
      },
    }).done(function (data){
      count=data.currentRoute;
    }).fail(function () {
      console.log('fail');
    });

(in routes/web.php)</br>
Route::post('/askProc', [RetrekController::class, 'askProc'])->name('askProc');</br>

(in RetrekController に public function askProc()...</br>
を作る。







