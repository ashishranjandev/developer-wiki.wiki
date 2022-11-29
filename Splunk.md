Splunk query to create table from DB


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