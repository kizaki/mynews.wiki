## PHP/Laravel 17 編集履歴を実装しよう
### プロフィール更新履歴を保存する仕組みについて
プロフィール更新履歴は、特定のプロフィールをいつ変更したか、日付と時刻を記録し、参照することができる機能であ<br />
編集画面でデータを更新するタイミングでprof_historiesというテーブルにデータを登録し、更新画面でみれるように実装する。
【更新履歴テーブルの作成と関連付け】
１．Migrationファイルの雛形を作成する
`php artisan make:migration create_prof_histories_table`
２．Migrationファイルを編集
カラム設定：データ型
`increments('id') 「符号なしINT」を使用した自動増分ID（主キー）`
`integer('prof_id') INT型`
`string('edited_at') VARCHAR型`
`timestamps create_atとupdate_atカラム`
３．Migrationを実行
`php artisan migrate`
４．Modelの雛形を作成する
`php artisan make:model ProfHistory`
５．app/ProfHistoryでProfHistory Modelを実装する
６．Profile Modelとの関連づけを定義するため、app/Profile.phpへ記述を追加する
　　Profileモデルから$profile->prof_histories()のようにアクセスできる
７．ProfileControllerのupdate Actionで、Profile Modelを保存するタイミングで、同時にProfHistory Modelにも更新履歴を追加するように実装する。
・update Actionを変更
・時刻を取り扱うためにCarbonという日付操作ライブラリを使う
・Carbonを使って取得した現在時刻を、ProfHistoryモデルのedited_atとして記録する。
８．記録した更新履歴をプロフィール編集画面で参照できるようにedit.blade.phpを編集する


