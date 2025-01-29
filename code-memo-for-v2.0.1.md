## from 012325

オリジナルの retrek-ui の拡張では、操作性に限界があるので、ページの流れなど検討して、一から構築。
基本的な、各部品は ver 1.4 から移植、流用。

### login に関して
1. 入口を login 画面に変更。
   1. web.php で、'/'　-> return view('entry') に紐づけで
   1. entry.blade.php から click() で route(dummyEntry) in retRekContoller.php へ
   1. dummyEntry で 認証 Auth::user() の後、view(menu) でメインメニュー飛ばす。<---- これで、http:localhost/ -> login画面 -> メインメニューになる。
   1. menu.blade.php から
       1. route singleSearch(): 通常探索 route(exepy,cui=2) -> proc.blade.php -> メインメニューに戻る
       1. route multiSearch(): ファイルからの検索 route(exepy,cui=3) -> this->multiProc() -> multiProc.blade.php -> メインメニューに戻る
       1. route db
       1. route dbManage（）-> レコードを選択して、削除、ダウンロードか？
   1. ugly だが、user管理用のデータベースの設定の自動化のため、旧来の welcom 画面を /home で残す。
1. register の動作確認。

# readDb
1. 複数レコードを処理に対応
   1. drop:　pid.split(',') で分割して、for-loop 処理で対応 (ok)

## dbManage の草案
1. 複数レコードを選択しての削除　(ok)
1. 複数レコードを選択しての、まとめ pdf の作成
1. データベースの保存
1. データベースの切り替え

### laravel/breeze 
1. retrek-ui/resources/js/Pages/Auth : Login.vue
1. vue.js で login 画面をの記述:これを変えればアグリーが減るはず
1. docker image の作成（初回起動？）時に /home/kisa/work/retrek-ui/public/build/assets に実態が作られる。
1. Controll.php で、AuthorizesResuests, ValidatesReguests; などを利用するように規定しいる。

@vite(['resources/css/app.css'])