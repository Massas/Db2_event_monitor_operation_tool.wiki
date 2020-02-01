# イベントモニターのフォーマット (format event monitor's output)
## 現在データベース上に存在するイベントモニターの名前が一覧表示される
```
#? 6
イベントモニターのフォーマットを行います

<中略>

現存するイベントモニターは以下
=======================================================================
DB2DETAILDEADLOCK             
EVE_TRAN                      
SAMPLE                        
=======================================================================
成功しました：./check_event_monitor.sh RET_CODE=0
```
## フォーマットしたいイベントモニターの名前を選択、入力してENTERを押下する
```
フォーマットしたいイベントモニターの名前を指定してください
SAMPLE
入力した値： SAMPLE
```

## 実行結果を確認する
```
アウトプット先ディレクトリ：/home/DIR/work/work/event_monitor_ksh/sample                                                    
イベントモニターSAMPLEのフォーマットを行う
db2evmon -db DBNAME -evm SAMPLE > SAMPLE.fmt

Reading /home/DIR/work/work/event_monitor_ksh/sample/00000000.evt ...
成功しました：./format_event_monitor.sh RET_CODE=0
#? 
```