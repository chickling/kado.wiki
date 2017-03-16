## Kado 提供了四種功能
* ### Job
  * 使用者可以將Presto查詢語句儲存為一個job，以方便之後可以重複使用
* ### Schedule
  * 使用者可以多個job組合成一個排程，根據job先後順序，在指定的時間啟動
* ### Query UI
  * 使用者可以即時的進行Presto 查詢
* ### Chart
  * 使用者可以根據job的結果建立Chart，此功能需要在Account裡面勾選才會出現，配合<a href="#sqltemplate">SQL Template</a>
---
![job_setting](https://raw.githubusercontent.com/wiki/chickling/kado/doc/images/job_setting.png)
### Job 分為兩部分
#### Presto SQL：輸入查詢的語句
#### Settings：提供了三種結果的呈現方式
* **Basic Setting**：包含了job名稱、描述、層級、警報功能
  * **Job Visibility Level**
    * private：只有自己看的到
    * public：同群組的看的到
  * **Notification**
    * Failure Notification Me：當job執行錯誤時，寄一封給user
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

* **<p id="sqltemplate">SQL Template</p>**
  
---
![schedule_setting](https://raw.githubusercontent.com/wiki/chickling/kado/doc/images/schedule_setting.png)
### Schedule 分為三部分
* **Basic**：包含了schedule名稱、描述、層級、警報功能
  * **Schedule Visibility Level**
    * private：只有自己看的到
    * public：同群組的看的到
  * **Notification**
    * Failure Notification Me：當Schedule執行錯誤時，寄一封給user
* **Time**：包含了三種排程方式
  * Single Time：指定特定時間的排程
  * Interval Cycle：從指定時間開始，每N個單位跑一次（N = Minute，Hour，Day）
  * Time Cycle：從指定時間開始，每周N跑一次（N = Every day，Sun，Mon，Tue，Wed，Thu，Fri，Sat）
* **Job to be executed**：指定要排程的job，會依照加入順序執行
  * 只能加入已經建立的job來排程，故須先建立job

---

### Query UI 分為兩部分
* **左側欄**：提供了查詢table schema功能
  * select table：可以直接查找presto中現有的table，除了我們建立的暫存表外
  * select partition：如果table存在partition，則會在點選table後，顯示partitions
  * Show Sample Data：顯示選擇的table前100比row，讓user預先知道table資料內容
  * Table Schema：顯示選擇的table schema
* **右查詢階段**：提供輸入查詢語句與執行結果
  * **上方提供輸入Presto SQL**，以下有幾個地方須注意
    * count(\*)：請在count(\*) 加入別名，ex：select count(\*) count from table
    * limit：對於admin不會要求輸入，其他皆會加上預設的limit 100，防止對presto造成壓力
  * **下方顯示執行進度與結果**，並提供
    1. 觀看log（當status is Success or Failed才能觀看）
    2. 強制停止
    3. 跳轉結果呈現頁面
    4. 將該次SQL複製到上方查詢輸入框