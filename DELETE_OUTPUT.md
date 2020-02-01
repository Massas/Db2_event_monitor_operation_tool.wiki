# イベントモニターのアウトプット削除(delete event monitor's output)
## 現在存在するイベントモニターが一覧表示される
```
#? 7
イベントモニターのアウトプットファイルを削除します

現存するイベントモニターは以下
=======================================================================
DB2DETAILDEADLOCK             
EVE_TRAN                      
SAMPLE                        
=======================================================================
成功しました：./check_event_monitor.sh RET_CODE=0
```

## アウトプットを削除したいイベントモニターの名前を入力してENTERを押下する
```
アウトプットを削除したいイベントモニターの名前を指定してください
SAMPLE
入力した値： SAMPLE
```

## 実行結果を確認する
```
アウトプット先ディレクトリ：/home/db2kaji/work/work/event_monitor_ksh/sample                                                    
ファイルがあれば削除する:*.evt *.ctl *.fmt
成功しました：./clear_event_monitor_files.sh RET_CODE=0
#? 
```