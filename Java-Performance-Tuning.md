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
```shell
java -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=<desired-port> -Djava.rmi.server.hostname=<your IP Address>
-Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false

# To run java mission control
jmc
```


Jcmd is the command-line equivalent of Java Mission Control.
unlike Mission Control, it cannot connect to remote processes.
If remote JMX monitoring is not enabled, we can ssh into host and run jcmd.<br/>
Good for scripting.

<img width="677" alt="image" src="https://user-images.githubusercontent.com/7961679/163714742-08d740bd-d791-4d1b-a726-1ecccd2526a8.png">

```shell
# Get all performance related counter
jcmd 14652 PerfCounter.print | less

# Get all VM Flags
jcmd 14652 VM.flags 

## Some flags can be changed at runtime (called manageable)
jcmd 14652 VM.set_flag CMSWaitDuration 1500

## Thead info
jcmd 14562 Thread.print | less

## Heal info
jcmd 14562 GC.heap_info

## Class Histogram
jcmd 14562 GC.class_histogram | less
```

<img width="444" alt="image" src="https://user-images.githubusercontent.com/7961679/163714882-083694a0-576c-477f-a9ee-558a07196fde.png">

<img width="267" alt="image" src="https://user-images.githubusercontent.com/7961679/163714917-fc0b649b-66ee-498d-b63a-950bea8ae6a5.png">

### JMeter

* JMeter is a tool for load testing and analyzing the performance of web applications. 
* It supports highly concurrent tests, allowing you to simulate heavy load on a server. 
* Once a test is completed, JMeter will produce a detailed HTML report that allows you to easily view and analyze the service latency, throughput, and errors.

Components

* Thread Groups <br/>
Group of threads to execute your test. The number of threads in the group determines the number of concurrent calls, or users.
* Samplers
Samplers perform the actual work of making the HTTP or Java request. 
* Logic Controllers
Controllers are used to determine the sequence in which samplers are processed. Controllers provide branching, looping, random order execution, only-once execution, and more.
* Listeners
Listeners listen to the results of samplers and can then save the responses, view them, provide graphs and reports, and more. 
* Configuration Elements
Configuration elements can be used to set up defaults and variables for later use by samplers. e.g. HTTP Cookie Manager, HTTP Request Defaults, user-defined variables, and the random variable configuration element.
* Assertions
Assertions can be used to provide checks on the request, or more commonly, the responses of samplers. e.g. response should contain this text or time taken should be less than some time.
* Timers
Timers can be used to add pauses between the execution of requests. Timers can be constant, random within a range, or designed to achieve a certain throughput
* Pre processors
* Post Processors

Jmeter GUI is used to create test plans as it can be complex. But run should happen using command line.

Running JMeter from console
```shell
# threads and duration are user defined parameters
jmeter -n -t energymart.jmx -l energymart.jtl -Jthreads=100 -Jduration=120

#To Convert JTL to HTML
jmeter -g energymart.jtl -o html-report
```

### Java Profilers

Java profilers are able to inspect the state of a running JVM and can also modify the JVM execution for the purposes of monitoring, debugging, and analysis.

Java profilers monitor JVM execution at the bytecode level.
provide information on 
* thread execution and locks 
* heap memory usage 
* garbage collection
* hot methods 
* exceptions
* class loading

Capabilities

* passively listening for events from the JVM 
* actively querying the JVM for its state
* modify the bytecode of classes to add instrumentation code, like inserting a method entered or method exit event at the beginning and end of a method or inserting an object created event into a constructor.

Events generated by JVM
* instant events: one-time events that have a timestamp and the event data - e.g. exception events, class load events, and object allocation events.
* duration events: Duration events have a start time and an end time and are used to provide timing for some activity e.g. garbage collection, monitor wait, monitor contended.

Profiling Functions of JVM
* getThreadState()
* getAllThreads()
* getStackTrace()
* getAllStackTraces()

This internal state data is queried periodically by the profiler in a process known as sampling, and the sampling period is how often the functions get called to fetch the data.

Profiling Activities

* CPU Profiling - frequency and length of time of method execution.
Finds out what methods run most frequently, therefore eat up the most CPU time. These are commonly referred to as hot methods.
Two ways
> Sampling (Less Overhead and less accurate)
To minimize sampling errors
1. Profile over a long period of time
2. Reduce the interval between samples (May increase overhead!)
3. Both
> Instrumentation
modifying the application's bytecode and inserting code for counting invocations or timing methods. It is more accurate but has higher potential for introducing performance differences.
1. One is that instrumentation code would likely have some overhead attached to it.
2. Depending on how the instrumentation is done, there may be some optimisations that could have been applied to the non-instrumented code that can't be applied to the instrumented code

* Memory Profiling
Concerned with understanding what objects are using up memory and how memory is being freed up by garbage collection.
> monitor the memory usage of your class objects over time
> find out what objects are growing and shrinking in size
> where in your code these allocations are taking place. 
> number and types of garbage collections that have occurred
> the length of the pause times for each garbage collection
> how much memory they were able to free.
* Thread Profiling
Thread profiling is primarily concerned with understanding what states threads are in and why.
(Thread profiling is useful when your application is not as performant as it should be, yet its CPU usage is low.)
1. see if your threads are able to run in parallel or not
2. find out how much time your threads spend sleeping, waiting, blocked, or executing 
3. find and analyze cases of high lock contention. 
* I/O Profiling (Less commonly used)


### Java Profiler Software

* JProfiler (Commercial) - Includes Automated Analysis
* YourKit Java Profiler (Commercial)
* Java VisualVM
* NetBeans Profiler
* Java Flight Recorder - Low Performance impact, From Version 6 gives analysis as well


In addition to these profilers listed here, there are also application performance management products that can do Java profiling in addition to other performance- related functions.

#### YourKit Profiler

YourKit is able to do CPU profiling in both sampling and instrumented modes, memory profiling, and thread profiling. Other features include IDE integration, live profiling capabilities, and the ability to record and graph high- level events such as database queries, web requests, and I/O calls. Its standout feature is its powerful, automated analysis. YourKit can produce a report showing memory waste, potential I/O problems, potential memory leaks, and other hard-to-find problems.

#### JProfiler

JProfiler is one of the most widely used commercial profilers in the industry as of the time of this recording. It's comprehensive, full-featured, and boasts an easy-to-use interface. Like the YourKit Java profiler, it can do CPU, memory, and thread profiling, database query monitoring, and nicely integrates with all the major IDEs.

#### Java VisualVM

Java VisualVM is a lightweight, open-source profiler that's bundled into the JVM. It's not as comprehensive as the previously mentioned commercial offerings, but it does offer CPU, memory, and thread profiling. It's widely used as a first-level profiling tool that can be used before moving on to deeper tools if needed. Java VisualVM has plugins for Eclipse and IntelliJ.

#### Java Flight Recorder

The Java Flight Recorder is a profiler that was developed at Oracle to be very low overhead and therefore suitable to run in production. While other profilers use the standard JVM tools interface, Flight Recorder is directly integrated into the Oracle and OpenJDK, allowing it have a performance impact of less an 1%. Flight Recorder is a part of Java Mission Control. For users of Oracle JDK 8, Flight Recorder is free to use in development environments, but recording a production in JVM requires an Oracle license. In OpenJDK 11, Flight Recorder has been published under an open-source license and is now free to use in production as well. Flight Recorder has CPU, memory, and thread profiling capabilities. And in addition, starting from version 6, an automated analysis feature was added that will analyze your recording and provide a report with insights on things like methods that need to be optimized, memory usage, garbage collection, JVM internals, and more.

### Setting up Java Flight Recorder

```shell
## For JDK 7 or 8 We have to make sure these flags are set
java -XX:+UnlockCommercialFeatures -XX:+FlightRecorder 
##Can be set even after startup after JDK 8 version 40

## For JDK 11 UnlockCommercialFeatures is not required as it is not a commercial feature anymore
## Using UnlockCommercialFeatures will give warning in Oracle JDK and JVM won't start in OpenJDK 11

##To generated metadata for code which is not safepoint we can use

java -XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints
```

### 2 Modes of Java Flight Recorder

* Continuous Recording
  In continuous recording mode, the Flight Recorder engine will collect event data indefinitely.<br/>
  When setting this up, you can specify how much data to keep in memory, in terms of size or in terms of the age of the events.<br/>
  Then once you're in continuous recording mode, you can at any time trigger a dump of the data in memory into a file that the Flight Recorder GUI can render.<br/>
  You can also specify that file dumps take place at regular intervals or if an event occurs like when the JVM is exiting or if the CPU is too high, for example. <br/>
  Continuous mode gives you a great way to just have Flight Recorder running constantly in production with super-low overhead, and then get profiling data from your application when needed or if an incident is detected.<br/>

* Timed Recording Mode

We specify how long you want to record for. At the end of the recording period, the Flight Recorder engine will do a dump of the event data to the specified file.

#### Two config files of JMC 
* the default configuration
  The default configuration has very low overhead because it selectively doesn't gather as much data as the profile configuration. This is a 
  configuration used in continuous recording mode by default.
* the profile configuration.
  The profile configuration gathers more data; therefore, it has higher overhead than the default configuration. This is the configuration typically used in timed recording mode by default. 

### Ways to start a recording

```shell
## Oracle JDK 8
java -XX:+UnlockCommercialFeatures -XX:+FlightRecorder -XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints -XX:StartFlighRecording=settings=Profile

## Open JDK 11
java -XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints -XX:StartFlighRecording=settings=default,maxSize=60M,maxage=1d
```

### How to dump recording into a file

* jcmd 
```shell
jcmd 16900 VM.check_commercial_features
jcmd 16900 JFR.start settings=default name=MyRecording maxage=4h
```
* Java Mission Control
* Trigger

```shell
## Timed Recording
java -XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafePoints -XX:StartFlightRecording=settings=Profile,delay=30s,duration=10m,name=MyRecording,filename=/tmp/myrecording.jfr
```

## JIT - Just in Time Compiler

The performance of interpreted bytecode still lags behind the performance of precompiled binary code.
So in 1999, the JIT compiler was introduced and added to Sun's HotSpot JVM.
The function of the JIT compiler is that during runtime, it identifies the parts of the application where the most time is spent executing bytecode, commonly known as hotspots, and then compiles the bytecode dynamically into machine code so that the program can run faster.
The code is compiled just before execution, hence the name just-in-time, and is cached for future runs in the code cache.

There are 2 types of JIT Compilers

* c1 Compiler/ Client Compiler
The C1 compiler is intended to be used by client applications, so for that reason, it's optimized for startup performance. This means that it tries to find hot methods pretty early on, produces some basic, relatively unintrusive optimizations, and then compiles the method's bytecode to machine code.


* c2 Compiler/ Server Compiler
The C2 compiler is intended for use by server applications. The C2 compiler waits for a longer period of time before deciding to compile a hot method. This gives the compiler more time to learn about the method's execution pattern so that it can infer and apply more aggressive optimizations. As a result, methods compiled with C2 are generally faster than methods compiled with C1.

However, because the C1 starts earlier than C2, an application running with the C1 compiler will be faster earlier on in its lifecycle before the C2 catches up and overtakes it. Therefore, if an application is short lived or sensitive to startup times, then the C1 compiler is actually a better choice for it. 

* Tiered Compilation
Tiered compilation is a compilation mode that was introduced in Java 7, and in tiered compilation, hot methods are first compiled with C1, and then as they get hotter, they are recompiled with C2. Although tiered compilation was introduced in Java 7, it wasn't until Java 8 that it became the default JIT compilation mode in the HotSpot JVM. 

In tiered compilation, there are five execution levels. In level 0, the code is run in pure interpreted mode. In level 1, hot methods are compiled using the C1 compiler, and no further profiling is done. In level 2, hot methods are compiled using the C1 compiler, and there's some limited profiling being done. In level 3, methods are compiled using the C1 compiler with full profiling being done. And in level 4, methods are compiled using the C2 compiler. Profiling is needed for the C2 compiler to be able to infer the advanced optimizations that help it produce really high performance code. The normal path for a hot method is that it runs in level 2 interpreted mode, and then, if it meets the threshold for compilation, it's queued up for the C1 compiler and compiled at level 3 with full profiling so that it can later be moved up to the C2 compiler once it meets the requirements for level 4 execution. 
<img width="694" alt="image" src="https://user-images.githubusercontent.com/7961679/174479764-37a64b84-138c-498e-a1e7-1b860a619433.png">


### JIT Tuning

Before Java 8

```shell
#C1 Compiler
java -client
#C2 Compiler
java -server
```

After Java 8 these flags are ignored

```shell
#C1 compilation mode
java -XX:TieredStopAtLevel=1
#Pure C2 compilation mode - Simple Compilation Policy is used
java -XX:-TieredCompilation
```

### What is Hot method?


The definition of what a hot method is is quite complex and changes frequently between JDK updates. So again, I'm going to present to you a simplified version of it. 
The definition is primarily based on the value of two counters
* The method invocation counter. 
The method invocation counter simply counts the number of times the method has been called.
* The backedge counter
While the backedge counter counts the number of times any loops in the method have branched back.
This branchback count is effectively the number of times a loop has completed execution, either because it reached the end of the loop itself or because it executed a branching statement like continue.

In tiered compilation mode, for an interpreted method to get selected for compilation by the C1 compiler in level 3, the following conditions must be met. The invocation count either has to be higher than the Tier3InvocationThreshold, or the invocation counts must be higher than the minimum invocation threshold, and the sum of the invocation count and backedge count is higher than the Tier3CompileThreshold. By default, the Tier2InvocationThreshold is set to 200, and the Tier3CompileThreshold is set to 2,000. For a method running in level 3 to be selected for level 4, which is the C2 compiler, the same condition has to be met, but with higher thresholds. Here, the Tier4InvocationThreshold is set by default to 5,000, and the Tier4CompileThreshold is set to 15,000. 

```shell
## Lowering Thresholds
java -XX:Tier4InvocationThreshold=4000 -XX:Tier4CompileThreshold=10000

java -XX:-TieredCompilation -XX:CompileThreshold=1000
```

Advantages of lowering Thresholds
* Methods gets compiled earlier
* "Warm" Method gets compiled

### Code Cache

The code cache is an area of native memory where compiled code is stored for future execution. If the code cache gets filled up, normal compilations will be done, and hot methods may continue to run in the slower interpreted or C1 compiled mode. This should really happen though, as Java 8 typically reserves 50 MB for the code cache when tiered compilation is off and 250 MB if tiered compilation is on. This should be more than enough for most applications. However, if a Java application does run out of code cache space, the JVM will print out a warning message that you can go back into your logs or command prompt to examine. 

Increasing Code Cache
```shell
java -XX:ReservedCodeCacheSize=<N>
```

In Java 9 and above, the code cache has been segmented into 3 areas
* an area for JVM internal non-method code - NonNMethodCodeHeapSize
* an area for code that's being profiled - ProfiledCodeHeapSize
* an area for fully optimized non-profiled code - NonProfiledCodeHeapSize

This is helpful as we can reduce the ProfiledCodeHeapSize as they won't be there for long and we don't need to touch NonNMethodCodeHeapSize.
Note: In Java 9 and above, if you use the old ReservedCodeCacheSize flag to manage the size of the code cache instead of using one of these newer flags, the JVM will turn off the segmented code cache feature.


## GC

Garbage collection is the mechanism by which the JVM reclaims memory on behalf of the application when it's no longer needed. 
At a high level, it consists of 
* finding objects that are no longer in use
* freeing the memory associated with these objects
* occasionally compacting the heap to prevent memory fragmentation.

#### Stop the world Pause

Garbage collection is the mechanism by which the JVM reclaims memory on behalf of the application when it's no longer needed. At a high level, it consists of finding objects that are no longer in use, freeing the memory associated with these objects, and occasionally compacting the heap to prevent memory fragmentation.
* We have to avoid them as they has direct adverse effect on JVM Performance *

There are four main garbage collectors available in current JVMs. 
* They are the serial collector
* the parallel collector, which is also known as the throughput collector
* the Concurrent Mark Sweep collector, or CMS collector
* the garbage first garbage collector, or G1GC. 

Generational garbage collectors divide the heap into two areas, the young generation area and the old generation, or tenured area. The young generation itself is split into two logical areas, eden space, also known as the allocation space, and the survivor space. Finally, the survivor space is also split up into two, survivor space 0, S0, and survivor space 1, S1. Objects are created in the eden space of the young generation area, and when eden fills up, a minor garbage collection takes place.
![GC Memory Generations](https://i.stack.imgur.com/oMbgh.png)

### Minor GC

Minor GCs are optimised with the assumption that objects have a high mortality rate and are typically very fast. During the minor GC, objects are first checked to see if they're still reachable or not and then marked accordingly. Then reachable objects in eden have their age incremented and are then copied to a designated survivor space. Objects in the other survivor space also have their age incremented, and if they reach a certain threshold known as the tenured age, they get promoted to the tenured generation. But if they're under the tenured age, then they also get copied to the currently designated survivor space. Then both eden and the other survivor space are cleared, freeing the memory and compacting the space at the same time. The process is the same on the next minor GC run, but the survivor spaces switch roles, and the empty survivor space becomes the designated survivor space. Referenced objects are copied to this survivor space or tenured to the old generation, while eden and the other survivor space get cleared after the GC. And it goes back and forth from there. 

### Major GC
Eventually, the old generation also gets filled up and must be garbage collected. This is called a major, or full, garbage collection, and it usually takes up more time because the search space and number of objects is higher. This is where GC algorithms have their biggest differences. Basic collections will stop all application threads, mark the unreachable objects, free their memory, compact the heap, and then resume the application threads. Whereas more advanced collectors are able to scan for unreachable objects, even when the application threads are still running, and only pause all application threads to free the memory and compact the heap. These collectors are known as concurrent collectors, mostly concurrent collectors, or low-pause collectors e.g. G1GC and CMS.

### How to choose GC

Factors
- size of the heap
- amount of live data your application uses
- number and speed of available processors
- whether or not your application is an online interactive application with low pause requirements

* Serial Collector

It uses only one thread to process the heap, both for minor and major collections, and it'll stop all application threads while doing so.
To enable the serial collector, use the +UseSerialGC flag.
If your application will run on systems with only one processor or virtual processor and there are no pause time requirements.
If you're running a lot of small JVMs on a single machine, then you should use the serial collector.
Another use case for the serial collector is if you have a small live set of data, up to appropriate 100 MB.
(In this case, using multiple threads to process the heap may not produce much of an advantage, especially considering the interthread communication overhead involved.)

* Parallel collector

For machines with multiple cores or 64-bit JVMs, the parallel collector is the default collector if you're running Java 7 or 8.
The parallel collector uses multiple threads for minor and major collections and fully stops all application threads for both collections.
This means that use of the parallel collector can result in long pause times of sometimes over a second, but overall, application throughput should be higher with the parallel collector than with a low-pause collector. 
Therefore, if you're running a non-interactive batch application where overall application performance is more important than low pause times, then you should go with this collector. 
If you're running Java 9 or later, then to enable to the parallel collector, you would set the +UseParallelGC flag. For Java 7 or 8, you shouldn't need this flag, as it's the default.

* CMS collector 

The CMS collector was the first concurrent collector to be introduced to the HotSpot JVM.
As a concurrent collector, it's able to trace reachable objects and clean up unreachable ones all while live application threads are still running, allowing it achieve short GC pauses.
However, since the GC threads run concurrently with application threads, the GC threads may compete with application threads for CPU resources. Therefore, a CPU-bound application may see a reduction in application throughput when GC threads are running.
To use the CMS collector, pass the +UseConcMarkSweepGC flag to the JVM. However, you should note that G1GC, which is the newer JVM concurrent collector, has been pegged as the replacement for the CMS collector, and since Java 9, the CMS collector has been marked as deprecated.

* G1GC - default collector in Java 9 and above

It's designed for multi-processor machines with large heaps, and it tries to achieve the best balance between latency and throughput.
We can specify a goal for the maximum pause time you would want your application to encounter, and the collector will try to meet the requirement by trying to reclaim as much space as it can within the given constraints.
G1GC threads mark unreachable objects concurrently while the application threads are running. Good for Interactive applications.
To enable G1GC in Java 7 or 8, set the +UseG1GC flag.

* Shenandoah Collector

Shenandoah is able to do both the marking and moving concurrently without stopping the application threads, bringing garbage collection closer to being a fully concurrent process.
Shenandoah is able to achieve pause times that are on average 10 times smaller than G1GC pause times while only decreasing throughput by 10%.

### How to Measure GC Performance

GC Logging
* when collections were run
* how long they lasted
* what the pause times were
* how much memory was reclaimed
* how many objects were promoted to the old generation

```shell
## Java 7 and 8
java -XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:<file-path> -XX:+UseGCLogFileRotation -XX:NumberofGCLogFiles=10 -XX:GCLogFileSize=10M
## Java 9 and above
java -X:log:gc:file=<file-path>:fileCount=10;fileSize=10M
## To get addition info add *
java -X:log:gc*:file=<file-path>:fileCount=10;fileSize=10M
## Dynamically start GC Logging
jcmd <pid> VM.log what=gc output=<file-path>
```
PrintGCDateStamps to print actual time instead of relative time
if file path is not given the log will be printed to stdout.

After Java 9 JEP:Unified JVM Logging was introduced to have same type of log output. Before Java 9 it depends on the type of Garbage Collector.

### How to analyze GC Logs

* Text editor
* Specialised tools - [GCeasy.io](https://gceasy.io/) or GCViewer

### GC Tuning

* Heap Size

Too Small? - Too many GCs and application throughput will suffer.
Too Large? - GC will take long time and response time will suffer. G1GC collector might help here.

The size of the heap is controlled by two flags, an initial value, specified with the ms flag, and a maximum value, specified with the mx flag.
*ADAPTIVE SIZING* If the JVM is experiencing memory pressure and observes that it's doing too much GC, it'll continually increase the heap until the memory pressure dissipates or until the heap hits its maximum size. 
We can turn it off as well (To avoid this calculation if we are sure of size)
-XX:-UseAdaptiveSizePolicy=false
-Xms6g -Xmx6g (Same max and initial Heap Size)
-XX:NewSize=1g -XX:MaxNewSize=1g (Same max and initial Size of New Generation)

Heap should be 30% Occupied after a full GC.

-XX:MaxGCPauseMillis=350

Sets target for Maximum GC Pause Time

To achieve this 

Parallel Collector will 
- Adjust size of the young and the old generation
- Adjust size of the heap

in G1GC, the MaxGCPauseMillis flag goes beyond adjusting the heap sizes 
- to include starting background processing sooner, 
- changing the tenuring threshold, 
- and adjusting the number of old regions processed.

#### GC Failure

G1GC's a concurrent collector. This means that some of the phases of the garbage collection process can be running concurrently with application threads. This can lead to a situation where the **old generation runs out of memory while the collector's in the middle of the garbage collection process** since the application is still running and is producing garbage faster than it can be cleaned. This situation is known as either a concurrent failure mode, a promotion failure, or an evacuation failure, depending on when the failure occurs. 

If you see a lot of these failure in the GC logs, the solution is either 
- increase the size of the heap
- start G1 background processing earlier
To perform G1 background activities more frequently -> reduce the threshold at which a G1 cycle is triggered. 
This is achieved by reducing the value of the InitiatingHeapOccupancyPercent flag. This flag is set to 45 by default. This means that a GC cycle is triggered when the heap becomes 45% filled. Reducing this value means that a GC would get triggered earlier and more often. But care should be taken that the value is not set to a number that's too low, which would result in GCs happening too frequently. 

- speed up GC processing by using more background threads. 
To increase the number of background threads -> use the ConcGCThreads flag. The default value for this flag is set to the value of parallel GC threads plus 2 divided by 4. As long as you have sufficient CPU available on the machine, you can increase this value without incurring any performance penalties. 

If tuning the size of the heap and tuning the collector doesn't work for you, then you can try another collector. And if you still aren't getting good results, then you need to look at tuning the application code itself.


## Algorithm Efficiency

When the size of the input is small, the performance difference between a O(log(n)), O(n), and even a O(n log(n)) algorithm is not so big.
At those small sizes, if the O(n) algorithm is simpler to implement, it may make more sense to use the simpler algorithm instead of the more complex algorithm. Some of the Java API implementations like Arrays.sort or HashMap nodes take this approach. 
**If the number of items is less than a particular threshold, for example, 8 items, then a simpler algorithm with a higher time complexity is used**. But if the number of items is bigger than the threshold, then a more complex algorithm with a lower time complexity is used. 


## Saving Memory

Benefits of Saving Memory

* Reduce GC Activity
* More of the application's instructions and data are able to fit in RAM and in the CPU caches, allowing it to run faster. 
* The less data a CPU has to move around in memory, the faster it can perform. 
* Having a smaller memory footprint allows you to make better use of your hardware and can result in monetary savings.

In Java, we have primitive types and object types.
All eight primitive types have set sizes.

Size of Objects is expressed in 3 ways

* shallow size
The shallow size of an object is the size of the object itself. If the object has references to other objects, the size of the other objects are not included in the calculation, just the size of the references.

* the deep size
Whereas the deep size of the object includes both the size of the object and the size of all referenced objects.

* retained size
The retained size is the same as the deep size with the notable exception that if a referenced object is shared with other objects, then its size is excluded from the calculation. 

To get the shallow size of an object, you would need to add up the size of the object header with the size of the fields. In a 64-bit HotSpot JVM, the object header is 12 bytes, and then each field is sized according to it type. If the field is a reference to another object, then the reference is either 4 bytes if the heap is 32 GB or lower, or 8 bytes is the heap is greater than 32 GB.

<img width="705" alt="image" src="https://user-images.githubusercontent.com/7961679/175778928-c1ee4cbd-51d5-47b6-ad5e-892a0aafff65.png">


Java types are aligned into 8-byte segments in memory; therefore both ClassA and ClassB on your screen will take up 16 bytes of memory. Even though ClassA only has an object header of 12 bytes, these 12 bytes will require two 8-byte segments.

<img width="931" alt="image" src="https://user-images.githubusercontent.com/7961679/175778950-525961f0-982e-49e5-a1e4-47a40c9e23b8.png">

The remaining unused 4 bytes from the second segment will be filled up with padding. In ClassB, the remaining 4 bytes are used up by the integer. If we add a second field to ClassB, let's say a string, its shallow size goes up to 24 bytes, due to the 4-byte object reference plus the padding to make up the rest of the 8-byte segment. 

### Reducing Object Size

* reduce object size is to get rid of fields you're not using
* correctly sizing the data type to the range of values that it'll actually hold
 If you have a field that represents a person's age, then instead of using an integer to represent the age, you could use a short instead.
 If you have a variable that encodes the state of a process in which there are 12 possible states, you can also replace that integer with a byte value.
if you need a date with only a year, month, and day, you can choose to go with a Java Date or LocalDate objects, which are 24 bytes and 32 bytes in size respectively, or you can simply use a long to represent the number of seconds or milliseconds.
The primary benefit of the BigDecimal class is that it helps you solve rounding issues when dealing with floating-point numbers. However, BigDecimal objects are 32 bytes in shallow size alone.If your application does not require absolute precision on floating-point numbers, then you can use 4-byte floats or 8-byte doubles and then use the Math.round method when needed.
Instead of representing them with Booleans, which take up a byte each, you can represent them with a BitSet, in which each Boolean takes up only a bit. You can then use the BitSet's get, set, clear, and flip methods to read and manipulate the bits.
**Prefer primitives over Objects**
When to use Objects over Primitives?
- When collection class is used [Alternative Collection library like FastUtil or Trove]
- When a variable can have a valid unset state [use sentinel value like -1 to indicate the filed is not set]



(Keep in mind that there are always tradeoffs when it comes to performance optimization. The tradeoffs could be between memory and CPU utilization or between performance and usability)

### Avoid Creating Unnecessary Objects

When a method returns empty result ?

- Either return null or

- return Collections.emptyList
The added benefit of using Collections.emptyList, emptyMap, or emptySet is that the returned Collections object is immutable, which prevents the calling class from modifying our static returned value.

- Set Initial Capacity
you should set the initial capacity of the list or map via the appropriate constructor. If instead you use the default constructor, the list or map will allocate enough contiguous memory for a backing array of 10, in the case of the list, and 16, in the case of the map. And since you only plan on using one of the slots, you end up wasting 36 or 60 bytes per singleton collection.

#### Interner

Let's say you're reading a million instances of a ClassA object into memory, either from a stream or database, and one of the fields of the object is a reference to a ClassB object, which also read from the stream or DB.
The naïve method would be to instantiate a ClassB instance for each ClassA instance you create. But if there are only about 30 unique ClassB in your data source, then you've created thousands of duplicate ClassB objects when you only needed 30.

One of the ways to combat this duplication is to use an interner. Interning is a method of storing only one copy of a distinct object.
Within interning, objects are compared using their equals method, and when an object is found to be equal to another, one of the objects is discarded, effectively deduplicating the object. **Only to be used for an Immutable Class**.
Guava and Triava has Thread-safe implementations for this based on Concurrent HashMaps.

#### Lazy Initialisation

Lazy initialization is a tactic of delaying the creation of an expensive object until the first time it's needed.

This means that if the object is never needed, then you can avoid the creation of the object and not incur the cost that comes with it. Let's use a Session object as an example. It has two methods, one that uses a Connection object and one that doesn't. If the majority of the time the users of the application create a Session object they call the do Something method and only call the writeSomething method 10% of the time, then in 90% of the cases, you're creating an unused object and an expensive one at that. The solution is to lazily initialize the connection object.

#### Managing Strings

String duplication is a situation where multiple string references point to different instances of strings on the heap, even though the contents of those strings are the same.
since strings are immutable, it would be preferable to have only one canonical version of the string object in the heap and just have multiple pointers to that one instance. This can be achieved by interning. To interns strings, we can use the String.intern method that's provided by the JDK.

##### String Pool

To implement this, the JDK maintains a string pool, which is actually a fixed-capacity HashMap with each bucket containing a list of strings with same hashcode. A fixed-capacity HashMap means that unlike regular HashMaps, the number of buckets doesn't grow as the HashMap gets filled. Once the number of buckets is set, it doesn't change.

This means that as more and more entries are added to the HashMap, the list of strings per bucket grows larger and larger. Therefore, if the number of buckets is set to a small size, then the LinkedList of buckets per string could potentially be very long, and data access performance could suffer.
The larger the table, the better the performance of the String.intern method.
To view the default size of the string table
```shell
java -XX:+PrintFlagsFinal -version | grep StringTableSize
## Increase the size by setting the StringTableSize option to a value of your choosing. 
java -XX:StringTableSize=1000013
```
** Java automatically interns and stores in the string pool all string literals and string valued constant expressions. **

As each bucket uses 4 bytes on most JVMs, for every increase of a thousand, you would be using up 4 KB, which may not be a bad price to pay for the performance increase.


In Java 8u20, the string deduplication feature was added to the G1 garbage collector. 
The string deduplication feature uses a deduplication thread to analyze all strings that have been moved between heap regions and that meet a certain object threshold. The deduplication thread uses the hashcode of the string, the equals method, and a deduplication hash table to see if a particular string needs to be deduplicated. If so, it then replaces the string reference with a reference to the stored version, which frees up the string to be garbage collected.
As this process can be expensive, it only tends to run when there are available CPU cycles. To enable string deduplication, ensure that you're using the G1GC collector and then set the UseStringDeduplication option.
```shell
java +XX:+UseStringDeduplication
## To view results
-XX:+PrintStringDeduplicationStatistics 
-Xlog:stringdedup*=debug ##Java 9
```
##### Compact Strings [Java 9]

In previous versions of Java, strings stored characters in a backing array that uses 2 bytes for each character. This is to ensure that Java can support UTF-16 characters. However, there are many applications that only deal with Latin-1 characters and can be stored in 1-byte character arrays instead. This is what the Compact Strings feature does. It switches the internal representation of Java strings so that 1-byte arrays are used if the string only contains Latin-1 characters, and 2-byte arrays are used if it contains UTF-16 characters.

Other string feature introduced in Java 9 is the moving of the string pool for interned strings into the class data sharing archives. This means that multiple JVMs running on the same machine will now use the same string pool, which could result in some memory savings.




