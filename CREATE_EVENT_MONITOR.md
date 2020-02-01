# イベントモニターの作成 (CREATE event monitor)

## 任意の名前(SAMPLE)を入力してENTERを押下する
```
#? 2
イベントモニターを削除します
削除したいイベントモニターの名前を指定してください
SAMPLE
入力した値： SAMPLE
```
## 実行結果を確認する
```
db2 "drop event monitor SAMPLE"
DB20000I  The SQL command completed successfully.
成功しました：./drop_event_monitor.sh RET_CODE=0
db2 commit
DB20000I  The SQL command completed successfully.
#? 
```
