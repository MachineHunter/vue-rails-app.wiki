(できてない！)

## 定期実行処理
rake task等のバッチ処理を定期実行したい場合はgemのwheneverを利用できる。

<br/>

## 環境構築
`apt install cron`

<br/>

## 設定ファイル
`config/schedule.rb` においてある

<br/>

## ログの出力先
`log/crontab.log`  
に出力するようになっている。

<br/>

## タスクの追加
schedule.rb に処理内容を追加していく

<br/>

## cronに登録される内容の確認
dockerコンテナ上で、`whenever` コマンドを実行する。  
※この段階ではまだcrontabには登録されない。確認のみ。

<br/>

## 実際にコンテナ上のcronに反映
`de whenever --update-crontab`  
で設定したcron処理を登録できる。また、登録されているcron処理一覧は、  
`crontab -l`で見ることができる。

<br/>

## cron処理のクリア
`whenever --clear-crontab`