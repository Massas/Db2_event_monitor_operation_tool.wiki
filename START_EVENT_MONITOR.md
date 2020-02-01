# イベントモニターの起動 (start event monitor)
## 任意のイベントモニターの名前(SAMPLE)を入力してENTERを押下する
```
#? 3
イベントモニターの起動を行います
起動したいイベントモニターの名前を指定してください
SAMPLE
入力した値： SAMPLE
```

## 実行結果を確認する
```
db2 set event monitor SAMPLE state 1
DB20000I  The SQL command completed successfully.
成功しました：./start_event_monitor.sh RET_CODE=0
#? 
```