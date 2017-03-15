## Kado 提供了三種功能
### Job
   使用者可以將Presto查詢語句儲存為一個job，以方便之後可以重複使用
### Schedule
   使用者可以多個job組合成一個排程，根據job先後順序，在指定的時間啟動
### Query UI
   使用者可以即時的進行Presto 查詢

### Job
分為兩部分：
#### Presto SQL：輸入查詢的語句
#### Settings：提供了三種結果的呈現方式
* **Basic Setting**：包含了job名稱、描述、層級、警報功能
  * **Job Visibility Level**
    * private：只有自己看的到
    * public：同群組的看的到
  * **Notification**
    * Failure Notification Me：當job執行錯誤時，寄一封給我
  * **Send Report**
    * Send Report：開啟結果回報功能，每當job成功執行結束，就會將結果寄回給user
    * Email list：需要回報的user mail
    * Report Title：郵件主旨
    * Report Max Row：最多的結果數量
    * Added Information：附上結果頁面的URL Link
    * Report While Empty：當結果為0筆資料時，是否要將結果寄回給user

* **Result Storage**：將結果寫回檔案系統，名稱格式為`filename@timestamp.csv`
  * **HDFS**：將結果寫回HDFS中
  * **Local**：將結果寫回本地，根據配置檔的預設路徑

* **SQL Template**
  
### Schedule
### Query UI

