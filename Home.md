## PHP/Laravel 17 編集履歴を実装しよう
### プロフィール更新履歴を保存する仕組みについて
プロフィール更新履歴は、特定のプロフィールをいつ変更したか、日付と時刻を記録し、参照することができる機能である。<br />
編集画面でデータを更新するタイミングでprof_historiesというテーブルにデータを登録し、更新画面でみれるように実装する。<br /><br />
【更新履歴テーブルの作成と関連付け】<br /><br />
１．Migrationファイルの雛形を作成する<br />
`php artisan make:migration create_prof_histories_table`<br /><br />
２．Migrationファイルを編集（CreateProfHistoriesTableの編集）<br />
カラム設定：データ型<br />
`increments('id') 「符号なしINT」を使用した自動増分ID（主キー）`<br />
`integer('profile_id') INT型`<br />
`string('edited_at') VARCHAR型`<br />
`timestamps create_atとupdate_atカラム`<br /><br />
３．Migrationを実行<br />
`php artisan migrate`<br /><br />
４．Modelの雛形を作成する<br/>
`php artisan make:model ProfHistory`<br /><br />
５．app/ProfHistoryでProfHistory Modelを実装する<br /><br />
６．Profile Modelとの関連づけを定義するため、app/Profile.phpへ記述を追加する<br />
　　Profileモデルから$profile->prof_histories()のようにアクセスできる<br /><br />
７．ProfileControllerのupdate Actionで、Profile Modelを保存するタイミングで、同時にProfHistory Modelにも更新履歴を追加するように実装する。<br />
・update Actionを変更<br />
・時刻を取り扱うためにCarbonという日付操作ライブラリを使う<br />
・Carbonを使って取得した現在時刻を、ProfHistoryモデルのedited_atとして記録する。<br /><br />
８．記録した更新履歴をプロフィール編集画面で参照できるようにedit.blade.phpを編集する<br /><br />
