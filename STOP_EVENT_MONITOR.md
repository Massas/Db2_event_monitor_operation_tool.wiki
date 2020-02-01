# イベントモニターの停止 (stop your event monitor)
## 任意のイベントモニターの名前(SAMPLE)を入力してENTERを押下する
```
#? 4
イベントモニターの停止を行います
停止したいイベントモニターの名前を指定してください
SAMPLE
入力した値： SAMPLE
```
## 実行結果を確認する
```
db2 set event monitor SAMPLE state 0
DB20000I  The SQL command completed successfully.
成功しました：./stop_event_monitor.sh RET_CODE=0
#? 
```