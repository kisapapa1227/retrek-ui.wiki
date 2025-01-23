## from 012325

オリジナルの retrek-ui の拡張では、操作性に限界があるので、ページの流れなど検討して、一から構築。
基本的な、各部品は ver 1.4 から移植、流用。

### login に関して
1. 入口を login 画面に変更。route/web.php で、<br>
Route::get('/',function(){return view('login');}
1. resouce/view/login.blade.php を作成。
1. 認証パラメータは、config/auth.php で定義
1. route/web.php に、ユーザー登録に必要なルートを作る。<br>
   1. Route::get('/register', [RegisterController::class, 'create']);
   1. Route::post('/register', [RegisterController::class, 'store']);

base/seeders/DatabaseSeeder.php が記述ファイル<br>
ほぼ、user Illuminate\Database\Seeder を利用。

@vite(['resources/css/app.css'])