# ツールの起動後
## 8つの機能を選択することが出来ます
1. [イベントモニターの作成 (create your event monitor.)](https://github.com/Massas/Db2_event_monitor_operation_tool/wiki/CREATE_EVENT_MONITOR)
2. [イベントモニターの削除 (drop your event monitor.)](https://github.com/Massas/Db2_event_monitor_operation_tool/wiki/DROP_EVENT_MONITOR)
3. [イベントモニターの起動 (start your event monitor.)](https://github.com/Massas/Db2_event_monitor_operation_tool/wiki/START_EVENT_MONITOR)
4. [イベントモニターの停止 (stop your event monitor.)](https://github.com/Massas/Db2_event_monitor_operation_tool/wiki/STOP_EVENT_MONITOR)
5. [イベントモニターの設定・状況確認 (check your event monitor.(e.g. STATUS))](https://github.com/Massas/Db2_event_monitor_operation_tool/wiki/CHECK_EVENT_MONITOR)
6. [イベントモニターのフォーマット (format your event monitor's output)](https://github.com/Massas/Db2_event_monitor_operation_tool/wiki/FORMAT_EVENT_MONITOR)
7. [イベントモニターのアウトプット削除 (delete your event monitor's output)](https://github.com/Massas/Db2_event_monitor_operation_tool/wiki/DELETE_OUTPUT)
8. [スクリプト終了 (quit this tool)](https://github.com/Massas/Db2_event_monitor_operation_tool/wiki/QUIT_THIS_TOOL)

## ツールを起動するとコンソール画面に以下が表示される
## 「#?」の出力に対して、実行したい機能の番号(1～8)を入力して、ENTERを押下する

```
$ ./Db2_operate_event_monitor.sh

#=================================
# operate_event_monitor.sh:START
#=================================

confファイルを読み込む

#=================================
#  基本情報 date;whoami;hostname;pwd
#=================================
2020年  2月  1日 土曜日 19:49:07 JST
USER
ubuntu
/home/DIR/work/work/event_monitor_ksh


#=================================
#  DBに接続する                    
#=================================

   Database Connection Information

 Database server        = DB2/LINUXX8664 11.1.3.3
 SQL authorization ID   = USER
 Local database alias   = DBNAME


1) CREATE
2) DROP
3) START
4) STOP
5) CHECK
6) FORMAT
7) CLEAR
8) QUIT
#? 

```



