## from 012325

オリジナルの retrek-ui の拡張では、操作性に限界があるので、ページの流れなど検討して、一から構築。
基本的な、各部品は ver 1.4 から移植、流用。

### login に関して
1. 入口を login 画面に変更。
   1. web.php で、'/'　-> return view('entry') に紐づけで
   1. entry.blade.php から click() で route(dummyEntry) in retRekContoller.php へ
   1. dummyEntry で 認証 Auth::user() の後、view(menu) でメインメニュー飛ばす。<---- これで、http:localhost/ -> login画面 -> メインメニューになる。
   1. menu.blade.php から
       1. route singleSearch(): 通常探索 route(exepy,cui=2) -> proc.blade.php -> メインメニューに戻る　(ok)
       1. route multiSearch(): ファイルからの検索 route(exepy,cui=3) -> this->multiProc() -> multiProc.blade.php -> メインメニューに戻る (ok)
       1. route db
       1. route dbManage（）-> レコードを選択して、削除、ダウンロードか？
   1. ugly だが、user管理用のデータベースの設定の自動化のため、旧来の welcom 画面を /home で残す。
1. register の動作確認。

## style file
1. public/css/style.css
## 検討課題
1. pdf を別タブで開くことも可能だが、デフォルトで禁止されているのが普通だと思われる。<- 従来通り、下部に領域を確保
1. login 画面の register に関して、vue.js の作法はわからんが、レガシーコード的に、form action="register" click()で飛ばすと解決。(link :href="route(register)" でも動く)
1. register 後の飛び先が、user になる。</br>
 route/api.php の　'/user'　を '/menu' に変更　<-- api でのルートを決めてるらしい。多分あたり。
1. Dashboard/logout などの、profile.vue からの飛び先を消したい。</br>
resources/js/Pages/Profile/Edit.vue <Head title= を <h1 title= に変更　<- はずれ
\<template #header> を \<template>に変更
1. resources/js/Layouts/AuthenticatedLayout.vue <-- これがそれだと思われる！
    1. \<template>\</template>内の、dashboard のLOG と LINK を消すと解決
    1. \<Dropdown>\</Dropdown>の中身を comnment out <!-- -->　で解決だが、戻れない！　　
AuthenticatedLayout.vue <-- これがそれだと思われる！
1. retrek-ui/resources/js/Pages/Auth : Login.vue
    1．@/Layouts/GuestLayout.vue
1. "Remember me" <-- 機能していないので削除
1. profile から戻れない件:閉じない pop-up を呼ぶ根拠
   1. ProfileController.php
   2. resources/js/Pages/Profile/Edit.vue
   1. return Redirect::to('/'); (in Controller)で、戻れるが、popup window が、また増える！
1. web.php
   1.Route::get('/user', [RetrekController::class, 'myLogout'])->name('myLogout'); 
1. app/Http/Controllers/Auth/AuthenticatedSessionController.php ここに /user が残っている。
   1. return redirect()->intended(route('user'));
   1. return redirect()->intended(route('/'));

## readDb
1. 複数レコードを処理に対応
   1. drop:　pid.split(',') で分割して、for-loop 処理で対応 (ok)

## dbManage の草案
1. 複数レコードを選択しての削除　(ok)
1. 複数レコードを選択しての、まとめ pdf の作成
1. データベースの保存　<-- i.e) 復元とペアー？ -> 汎用の　database reader で見ても意味不明？
1. データベースの切り替え　<-- 手順を検討

### laravel/breeze 
1. retrek-ui/resources/js/Pages/Auth : Login.vue
1. vue.js で login 画面の記述:これを変えればアグリーが減るはず
1. docker image の作成（初回起動？）時に /home/kisa/work/retrek-ui/public/build/assets に実態が作られる。
1. Controll.php で、AuthorizesResuests, ValidatesReguests; などを利用するように規定している。
1. in login.vue で this.$inertia.visit(route('menu'));でとび先を指定
@vite(['resources/css/app.css'])

### 限りなくバグに近い症状
1. login してない状態から、login 画面を介して、popup window にmenu を開く。
1. login している状態だと、native window に menu が開く。
1. login 画面を開くと、その子画面に　menu が開く。logout と login を繰り返すと、popup window が多層になる。
   1. login 画面から、popup window で開くことが問題！
   1. const submit= ()=>.... form.post(route('login'),{,,, これか？
   1. route/auth.php に　Route::post('login',[AuthenticatedSessionController::class, 'store']); 次がこれ
   1. app/Http/Controllers/Auth　にapp/Http/Controllers/ にある public function store(LoginRequest $request): RedirectResponse：次がこれでは
   1. redirect は、別のページ遷移する、このコマンドreturn redirect(route('user'));が原因では？同一ベージであれば、return view('\');元に戻るのは return back();データーを持ち帰らせるのは、back()->withInput。
   1. vendor/symfony/http-foundation : これかもしれない

