# Deploy Kado
## Configuration Kado
* core-site.xml & hdfs-site.xml
* web.xml
* log4j2.xm
* config.yaml

### core-site.xml & hdfs-site.xml
* The configuration files of your Hadoop service for letting kado records the query results and query logs on your HDFS.
* Please copy the files from the conf directory of your Hadoop service to portal\src\main\resources.
### web.xml
* The configuration file for web settings. These settings are used to filter the filename extension and to set the URL router.

### log4j2.xml
* The configuration of log4j2. Since the utilities for job report uses the SMTP appenders of log4j2, the configuration of SMTP appender is necessarily needed. 
* Please do not remove or modify the contents of "getLogDir" appender in log4j2.xml. The appender is used to access the local directory of query logs. Deletion or modification might cause kado be abnormal.  

### Config.yaml
* The main configuration file of kado, the properties are listed below.


|Name           | Default Value         | Subscribe
---|---|---
|prestoURL      | http://localhost:8080 | The Presto Web URL
|siteURLBase    | http://localhost:8889 | Kado Web Site URL
|csvlocalPath   | /home/user/presto_temp| The local directory for storing query results
|csvtmphdfsPath | /tmp/presto-csvtemp   | The HDFS directory for storing query results
|database       | presto_temp           | The temporary table for recording query results in Hive
|hivepath       | /user/hive/warehouse  | The HDFS directory of Hive
|prestoCatalog  | hive			| The configuration for connecting Hive by Presto
|expiration     | 7			| The duration of days for retaining query results in a temporary table.
|deleteLogTTL   | 30                    | The duration of days for retaining kado logs
|scheduleLogDir | /logs/Schedule/       | The directory 
|sqliteName     | kado.sqlite		| The database name of kado in the SQLite
|sqliteHDFSpath | /tmp                  | The backup directory of SQLite on HDFS
|sqliteLOCALpath| /home/user/kado.sqlite| The backup directory of SQLite in local machine
|wrtierinjection|class$class|The writer classes which are supported by kado. Please use '$' to separate different classes in this configuration value.
|downloadToken|sha256 string|The user define token string for download result