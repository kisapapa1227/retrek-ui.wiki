## from 012325

オリジナルの retrek-ui の拡張では、操作性に限界があるので、ページの流れなど検討して、一から構築。
基本的な、各部品は ver 1.4 から移植、流用。

### login に関して
1. 入口を login 画面に変更。
   1. web.php で、'/'　-> return view('entry') に紐づけで
   1. entry.blade.php から自動の click で route('dummyEntry') in retRekContoller.php へ
   1. dummyEntry で 認証 Auth::user() の後、view('menu') でメインメニュー飛ばす。login 前なら、認証(login)画面が呼ばれる。
   1. menu.blade.php から
   1. ugly だが、user管理用のデータベースの設定の自動化のため、旧来の welcom 画面を /home で残す。
   1. resouce/view/login.blade.php を作成。
1. login.blade.php で、
   1. register は、そのまま、Auth Facade を利用：画面が例の奴
   1. login では、route('menu')で、RetrekConntroller に作る。
   1. 
1. route/web.php に、ユーザー登録に必要なルートを作る。<br>
   1. Route::get('/register', [RegisterController::class, 'create']);
   1. Route::post('/register', [RegisterController::class, 'store']);

### laravel/breeze 
1. retrek-ui/resources/js/Pages/Auth : Login.vue
1. vue.js で login 画面をの記述:これを変えればアグリーが減るはず
1. docker image の作成（初回起動？）時に /home/kisa/work/retrek-ui/public/build/assets に実態が作られる。


### Auth などの情報
1. localhost/login/register は、web.php の指定よりも、システムの login/register が優先する。
1. もろもろが、login 前に呼ばれると、localhost/login へ飛ぶ感じでは？
1. Controll.php で、AuthorizesResuests, ValidatesReguests; などを利用するように規定しいる。

@vite(['resources/css/app.css'])