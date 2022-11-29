Splunk query to create table from DB

```
| makeresults 
| eval _raw= "2021-Dec-02 Thu 19:24:52.106 INFO [pool-12-thread-1] - com.automationanywhere.nodemanager.service.impl.NodeMessagingServiceImpl - {} - writeSuccess(NodeMessagingServiceImpl.java:395) - Message eventData { id: \"b0ad6627-a6e1-4f5e-92f4-9c2deaa1ff2a_1cd4b06f83caac09\" bot_execution { start_date_time { seconds: 1638433382 nanos: 210329300 } end_date_time { seconds: 1638433491 nanos: 993822800 } progress { current: 6 total: 6 percentage: 100 } status_type: COMPLETED bot_uri: \"repository:///Automation%20Anywhere/Bots/Test%20A2019/AALogTestBot?fileId=1098948&workspace=PRIVATE\" }} sent to CR successfully." 
| rex field=_raw "id\:\s\"(?<ID>[a-z0-9\-\_]+)\"\s" 
| rex field=_raw "start\_date\_time\s\{\sseconds\:\s(?<start_date_time>[\d]+)\s" 
| rex field=_raw "end\_date\_time\s\{\sseconds\:\s(?<end_date_time>[\d]+)\s" 
| rex field=_raw "\{\scurrent\:\s(?<Current>[\d]+)\stotal" 
| rex field=_raw "\stotal\:\s(?<Total>[\d]+)\s" 
| rex field=_raw "status\_type\:\s(?<Status>[\w]+)\s" 
| rex field=_raw "bot_uri\:\s\"(?<bot_uri>.*)\?" 
| table _time ID start_date_time end_date_time Current Total Status bot_uri 
| fillnull value=null end_date_time Current
```



```
| makeresults 
| eval _raw="19:39:30.448 [http-nio-80-exec-7] INFO  o.h.p.r.service.UsageReport [micro-service,7a400cad-350c-4a3b-989c-9187f08bfc47] - MagicCodeWeeklyReport for - [ dateRange=2022-1-17, total=0, Pending=0, Approved=0, Rejected=0, Cancelled=0, Expired=0, Percent=0.0 ]"
| rex field=_raw " dateRange=(?<dateStr>[a-z0-9\-\_]+)," 
| rex field=_raw " total=(?<total>[0-9]+)," 
| rex field=_raw " Pending=(?<Pending>[0-9]+)," 
| rex field=_raw " Approved=(?<Approved>[0-9]+)," 
| rex field=_raw " Rejected=(?<Rejected>[0-9]+)," 
| rex field=_raw " Cancelled=(?<Cancelled>[0-9]+)," 
| rex field=_raw " Expired=(?<Expired>[0-9]+)," 
| rex field=_raw " Percent=(?<Percent>[0-9.]+)\s" 
| table dateStr total Pending Approved Rejected Cancelled Expired Percent

```