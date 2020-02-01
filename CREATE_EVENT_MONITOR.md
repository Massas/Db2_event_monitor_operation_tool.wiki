# イベントモニターの作成 (CREATE event monitor)

## 任意の名前(SAMPLE)を入力してENTERを押下する
```
#? 1
イベントモニターを作成します
作成したいイベントモニターの名前を指定してください(任意)
SAMPLE
入力した値： SAMPLE
```

## イベントモニターのタイプを入力してENTERを押下する
```
イベントモニターのタイプを指定してください(カンマ区切りで複数選択可能です)
#------------------------------------------
・STATEMENTS：SQLステートメントの実行に関する情報
・CONNECTIONS：アプリケーションの接続、切断、ロックエスカレーション等の情報
・DATABASE：データベース全体の諸情報
・TRANSACTIONS：トランザクション開始/停止時刻等情報(Db2 V11.5現在非推奨)
その他にも様々なタイプがあります。必要に応じて調査し、指定してください
DATABASE
入力した値： DATABASE
```

## アウトプット先のディレクトリを入力してENTERを押下する
```
イベントモニターのアウトプット先ディレクトリを指定してください
絶対パスでの指定をお願いします
現存するディレクトリより2階層深いディレクトリは指定できない仕様です(mkdirがエラーになります)
/home/DIR/work/work/event_monitor_ksh/sample
入力した値： /home/DIR/work/work/event_monitor_ksh/sample
```

## 実行結果を確認する
```
db2 "create event monitor SAMPLE for DATABASE write to file '/home/DIR/work/work/event_monitor_ksh/sample' buffersize 50 maxfiles 100 maxfilesize 1000 append"
DB20000I  The SQL command completed successfully.
成功しました：./create_event_monitor.sh RET_CODE=0
db2 commit
DB20000I  The SQL command completed successfully.
#? 
```
