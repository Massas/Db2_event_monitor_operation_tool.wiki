# イベントモニターの設定・状況確認 (check your event monitor.)
## チェックモードの選択を行う
```
#? 5
イベントモニターの設定・状況を確認します
1) STATUS
2) TARGETDIR
3) ALL
4) CANCEL
```

## ステータス(STATUS)の確認を行う
```
#? 1
現存するイベントモニター名とステータスを表示します

STATE EVMONNAME                     
----- ------------------------------
OFF   SAMPLE   

成功しました：./check_event_monitor.sh RET_CODE=0
#? 
```

## アウトプット先のディレクトリを確認する
```
#? 2
現存するイベントモニター名とアウトプット先のディレクトリを表示します

EVMONNAME                      TARGETDIR                                                                                           
------------------------------ ----------------------------------------------------------------------------------------------------
DB2DETAILDEADLOCK              db2detaildeadlock                                                                                   
SAMPLE                         /home/DIR/work/work/event_monitor_ksh/sample     

成功しました：./check_event_monitor.sh RET_CODE=0
#? 
```

## イベントモニターの名前・ステータス・アウトプット先ディレクトリを一覧で確認する
```
STATE EVMONNAME                      TARGET_TYPE TARGETDIR                                                                                           
----- ------------------------------ ----------- ----------------------------------------------------------------------------------------------------
OFF   SAMPLE                         F           /home/DIR/work/work/event_monitor_ksh/sample                                                    

成功しました：./check_event_monitor.sh RET_CODE=0
#? 
```

## チェック機能を終了する
```
#? 4
チェックモードを終了します
#? 
```