### How to measure performance 

* Operations per second
* Instructions per second

Hardware Components

CPU - Cache - RAM - IO Devices (Disk or Network Interfaces)

Why we need caches?
[Latency Numbers](https://colin-scott.github.io/personal_website/research/interactive_latency.html)

Reading from l1 cache takes 4 cycles or 1 ns <br/>
Reading from l2 cache takes 10 cycles or 4 ns <br/>
Reading from l3 cache takes 40 cycles or 20 ns (L3 Cache is shared among CPU Cores)<br/>
Reading from RAM takes 10 cycles takes 100 ns <br/>
Reading 1 million bytes takes 5000 ns <br/>
Finding a reference in main memory takes 100 ns, reading 1 million bytes sequentially from main memory takes 5, 000 ns or 5 microseconds.<br/> Randomly accessing a location in an SSD, which takes 16, 000 ns or 16 microseconds, and reading 1 million bytes sequentially from an SSD, which takes 78, 000 ns or 78 microseconds.<br/> 
A disk seek takes 3, 000, 000 ns or 3 ms, and reading 1 million sequential bytes takes 1, 000, 000 ns or 1 ms.<br/>

* Smaller the program is, the higher the likelihood of its instructions and data fitting the cache. So data structures and patterns that lay out data in memory sequentially, like the Java ArrayList, are faster than nonsequential data structures, like the LinkedList for example.
* Sequential data access is generally faster than random data access.

How to measure system performance?

USE by Brendan Gregg (Utilisation, Saturation and Errors method of all resources of system)

Resources of our system - 
* CPU cycles
* RAM capacity
* Disk capacity
* Disk I/O
* Network I/O

Utilisation - The proportion of a resource that is used or the average time that the resource was busy servicing work.
Saturation - Is the degree to which the resource has extra work that it can't service
* CPU Run Queue - CPU
* Swap Space - RAM

Errors - Count of error events for a resource
effect of errors on Performance - 
* Error Handling
* Retries
* Fewer pool resources

Software Resources

* Thread pool, for example, can define utilization as the number of threads currently executing a task, while saturation can be defined as the number of items in the thread pool work queue. 
* For locks, utilization can be defined as the time the lock was held, and saturation can be defined as the number of threads queued and waiting in the lock. 


Tools to capture the above metrics

```shell
vmstat 1 10
```
The vmstat tool is a virtual tool that goes beyond reporting on virtual memory statistics, but also the number of processes in the run queue, swap memory usage, block I/O, the number of interrupts and context switches per second, and processor usage. 

Four components of CPU Utlisation

* User time
* System/Kernel time
* Idle time
* I/O Waiting time

Although it may sound counterintuitive, it's actually desirable to have as high of CPU usage as possible for as short of a period of time as possible.
In essence, the more CPU time an application gets, the faster it can execute. This is the logic behind adding more CPU cores or reducing blocking calls so that applications can get to the CPU faster and execute faster. <br/>

A high run queue for a prolonged period of time is a sign of saturation and will result in performance degradation. 


A more interesting indicator of memory capacity issues, however, is the saturation metrics. In Linux, when the OS runs out or gets low on RAM, it'll move some memory pages to a special location on disk called the swap space in order to make room for pages that are higher in demand. This process is called swapping and is an indicator of memory capacity saturation and possible performance degradation. Now we should note that even if there is sufficient RAM, the Linux kernel may choose to move memory pages that are hardly ever used to swap space. So when looking at swap activity, we should pair those numbers with memory usage numbers as well. Windows uses the swap file differently. In Windows, the swap file is called the page file, and instead of acting essentially as a spillover space for pages that can't fit in RAM, the page file contains all the memory pages currently needed or committed to. And then RAM just contains the active working set of pages. This means that RAM essentially functions as a cache of the page file, and since every page in RAM is already in the page file, it can quickly drop pages out of RAM when it needs to use the space for something else. If a reference to a page in RAM cannot be resolved, this results in a page fault, and the page must then be fetched from disk into RAM. Therefore, one of the key metrics for memory capacity saturation in Windows is the pages input per second. This is the rate at which pages are read from disk to resolved page faults. A high value of this metric is an indication of performance degradation.  <br/>


```shell
iostat
```
<img width="348" alt="image" src="https://user-images.githubusercontent.com/7961679/163676290-5c641df2-cf81-4697-a110-7f6d8538c772.png">

Wee can run the iostat command and view usage statistics. Iostat also has these await statistics that show the average time for read requests issued to the device to be served and the average time for write requests to be served. This time includes both how long the request spent in queue and how long it took to service the request. Therefore, it's a good indication of saturation. A high value here could be an indicator of an I/O bottleneck and performance issues. For Windows, there's the Disk Read Bytes per second and Disk Write Bytes per second, which show the utilization. There's also the Avg. Disk Read Queue Length and the Avg. Disk Write Queue Length, which show the saturation.<br/>

## Application Performance Metrics

* latency - amount of time required to complete a unit of work.
Best approach is to instrument the server code so that it captures the start time on the receipt of the request and the end time on the return of the response to avoid transmission times.
* elapsed time - Elapsed time is similar to latency, but instead of measuring the time taken for each individual operation, elapsed time measures the time taken for a batch of operations to complete. 
This comes in handy in cases where applications typically perform actions in batches. 2nd use case is microbenchmarking where the process is too quick that calculating latency would distort the figure. So we run 1000s of the operations and take the average. Its recommended to use tools like Java Microbenchmarking Harness instead of writing it yourself.

* Throughput - amount of work that an application can accomplish per unit of time.

| Production Monitoring | Performance Testing |
| --------------------- | --------------------|
|Operations Activity | Development Activity|
|Collect and aggregate metric data | Define application/component under test |
| Metric Data Storage | Generate load against application |
| Analysis, visualization, alerting | Analyze results |
| Helps to anticipate and solve performance problems | Gives aggerateted information about user's actual experience |

Performance Testing tips:

* Use representative data : Input data should be representative of how the application or code will actually be used.
* ramp-up period is required: ramp-up period, is a period of time when the test is running but the recording of the response times or throughput has not yet started. The warm-up period is needed to allow the JVM complete its classloading and to allow any runtime optimizations, cache warming, or code compilation to complete.

Phases of Production Monitoring

* instrumentation, collection, and aggregation phase
> Metrics libraries like Dropwizard metrics, Micrometer metrics, Netflix's Spectator, and Google's OpenCensus and Prometheus client library.
> We can use timer from a metrics library.
> Better alternative to manual instrumentation is to enable profiling and use a low-overhead production profiler
* Storage Phase
> InfluxDB, Elasticsearch, Graphite, OpenTSB, Prometheus time seeries database and commercial solutions like Datadog, Dynatrance.
* Analysis, Visulization and alerting phase
> We have Grafana, Kibana, JMX Tools, Prometheus dashboards and more

Java Mission Control is a tool for collecting low-level and detailed runtime information from a JVM.<br/>It integrates information available in all the older standalone apps like jstat, jinfo, jmap, jstack, and JConsole.<br/>
JMC comes bundled in JDK 7 or lower.

JMC contains a graphical user interface for Java Flight Recorder, a profiler that we'll look at in the next module. JMC can connect to both local and remote JVM processes.<br/>
For Remote Connection some command line arguments may be required and JMC would need password or cert-based login.

Jcmd is the command-line equivalent of Java Mission Control.
unlike Mission Control, it cannot connect to remote processes.
If remote JMX monitoring is not enabled, we can ssh into host and run jcmd.<br/>
Good for scripting.

<img width="677" alt="image" src="https://user-images.githubusercontent.com/7961679/163714742-08d740bd-d791-4d1b-a726-1ecccd2526a8.png">

```shell
jcmd 14652 PerfCounter.print | less
```

<img width="444" alt="image" src="https://user-images.githubusercontent.com/7961679/163714882-083694a0-576c-477f-a9ee-558a07196fde.png">

<img width="267" alt="image" src="https://user-images.githubusercontent.com/7961679/163714917-fc0b649b-66ee-498d-b63a-950bea8ae6a5.png">
