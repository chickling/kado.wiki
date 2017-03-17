## Kado offer the following functions/utilities for users to manipulate Presto queries
* ### Job
  * User can create a kado job to reuse the Presto SQL.
* ### Schedule
  * User can build a schedule to execute kado jobs, which will be executed in orders, on the specific time. The execution order of jobs and execution time of schedule are decided by user.
* ### Query UI
  * User could submit a Presto SQL directly. 
* ### Chart
  * 使用者根據job的結果建立Chart，此功能需要在Account裡面勾選才會出現，提供視覺化的效果呈現
* ### URL Builder
  * 使用者可以在job上建立一個即時的查詢，並把查詢的語句建立成一個URL，分享給其他人觀看
* ### Status
  * 使用者可在此觀看job狀態（運行中/歷史紀錄）
---

### Job
#### Presto SQL：Input a SQL for querying.
#### Settings :
* **Basic Setting**：Included job name、job description、job visibility level and notification
  * **Job Visibility Level**
    * private：only could be checked by group members
    * public：could be checked every one
  * **Notification**
    * Failure Notification Me：Send a notification mail to job owner when the query failed.
  * **Send Report**
    * Send Report：Mail the query result as a report to users
    * Email list：The users who will receive the query result.
    * Report Title：The title of the mail
    * Report Max Row：The amounts of records in the mail
    * Added Information：Attache the URL Link of the result page.
    * Report While Empty：If on, the report will be sent to the users even the query result is none, vice versa.

* **Result Storage**：將結果寫回檔案系統，名稱格式為`filename@timestamp.csv`
  * **HDFS**：Store the results to the HDFS directory.
  * **Local**：Store the results to the local machine. The directory is be decided in the kado configuration file.

![job_setting](https://raw.githubusercontent.com/wiki/chickling/kado/doc/images/job_setting.png)

* **SQL Template** ：User can customize the template

![sql_template](https://raw.githubusercontent.com/wiki/chickling/kado/doc/images/sql_template.png)

---
### Schedule 分為三部分
* **Basic**：包含了schedule名稱、描述、層級、警報功能
  * **Schedule Visibility Level**
    * private：only could be checked by group members
    * public：could be checked every one
  * **Notification**
    * Failure Notification Me：當Schedule執行錯誤時，寄一封給user
* **Time**：包含了三種排程方式
  * Single Time：指定特定時間的排程
  * Interval Cycle：從指定時間開始，每N個單位跑一次（N = Minute，Hour，Day）
  * Time Cycle：從指定時間開始，每周N跑一次（N = Every day，Sun，Mon，Tue，Wed，Thu，Fri，Sat）
* **Job to be executed**：指定要排程的job，會依照加入順序執行
  * 只能加入已經建立的job來排程，故須先建立job

![schedule_setting](https://raw.githubusercontent.com/wiki/chickling/kado/doc/images/schedule_setting.png)

---
### Query UI 分為兩部分
* **Menu at the left side**：提供了查詢table schema功能
  * select table：可以直接查找presto中現有的table，除了我們建立的暫存表外
  * select partition：如果table存在partition，則會在點選table後，顯示partitions
  * Show Sample Data：顯示選擇的table前100比row，讓user預先知道table資料內容
  * Table Schema：顯示選擇的table schema
* **右查詢階段**：For typing Presto SQL and exhibit the results.
  * **The input box on the top is for typing Presto SQL**, 
    * count(\*)：Please type a name after count(\*) when you typing the Presto SQL, ex：select count(\*) count from table
    * limit：Except the admin, The default amounts of results from kado queries, which are created by other permissions, are only 100. Which means, the queries will be added "limit 100" in the end of the Presto SQL. This strategies is used to lower the pressure on Presto engine. 
  * **The execution progress and query result will be showed below**, and it offers four utilities. 
    1. Check the query log（After the job status being success or failed）
    2. Abort
    3. Link to the result page of this query
    4. Copy and past current SQL to the query input box.

![query ui](https://raw.githubusercontent.com/wiki/chickling/kado/doc/images/query_ui.png)

---
### Chart 
* **Chart Setting**：
  * Line Chart：需指定X、Y軸來畫出圖形，Y軸部分須為數值
  * Bar Chart：需指定X、Y軸來畫出圖形，Y軸部分須為數值
  * Pie Chart：需指定2個以上欄位，才能畫出比較圖

![chart](https://raw.githubusercontent.com/wiki/chickling/kado/doc/images/chart.png)  

---
### URL Builder
* **Builder Setting**
  * Next Step after completion
    * 可以選擇輸出的結果為table or chart
  * Use SQL template
    * 可以在最後產生的URL中設定sql template的值

<img src="https://raw.githubusercontent.com/wiki/chickling/kado/doc/images/urlBuilder.png" width="700">

---
### Status
* **jobinfo**：顯示job結果
  * Result：顯示結果比數，並提供View Result or Chart呈現結果
  * Run SQL：顯示實際在Presto中實行的SQL語句
  * info：顯示job的資訊
    * Level：job觀看等級，根據job當初設定的private or public決定 
    * Log：顯示log存放在HDFS中的路徑
    * Presto ID：可以跳轉到Presto所提供，每個執行動作的顯示頁面
    * Save Type：自動儲存結果的目的資料端
  * Running Log：job在後端執行的過程

![jobinfo](https://raw.githubusercontent.com/wiki/chickling/kado/doc/images/job_indo.png)  

* **Result Viewer**：將結果以表格呈現，並提供下載

![result_table](https://raw.githubusercontent.com/wiki/chickling/kado/doc/images/result_table.png)  

  
      
