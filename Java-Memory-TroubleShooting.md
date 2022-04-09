
## jps

* Ships with the JVM
* Can list running JVMs
* Command line Tool

<img width="333" alt="image" src="https://user-images.githubusercontent.com/7961679/162585290-c988b602-ba15-4cdd-aa30-c51aa5dc983b.png">

## JvisualVM

* Ships with the VM
* Very versatile tool
* GUI

<img width="1079" alt="image" src="https://user-images.githubusercontent.com/7961679/162585539-f8fc4cd5-70b0-4b49-b4e5-d9c5701314e3.png">

<img width="1206" alt="image" src="https://user-images.githubusercontent.com/7961679/162585634-2422efad-dac9-44a9-b3f0-fccfee094e2c.png">


## Object Histogram

A listing of how much memory is used by different types of objects

* Snapshot: What is in the heap currently
* Quick: Very fast to collect
* Low Detail: Doesn't list cause or object relationship

```shell
jmap -histo:[live,] <pid>
```

<img width="557" alt="image" src="https://user-images.githubusercontent.com/7961679/162586014-ae8a1464-9d85-4718-9b60-19b4f57f12ff.png">

* [B is byte Array
* [C is char Array
* [Ljava.lang.Object; is Object Array

## Heap Dump

A copy of all live objects in the application's heap

* Snapshot - What is in the heap currently
* Slow and Large - Requires space to store and time to take the dump
* High Detail - Object Relationships and per object memory

### 1st way

```shell
jmap -dump:[live,] file=/path/to/dump <pid>
```

<img width="407" alt="image" src="https://user-images.githubusercontent.com/7961679/162586528-2639c91d-c814-4e9a-b034-04ffe13d44aa.png">

### 2nd way
<img width="1232" alt="image" src="https://user-images.githubusercontent.com/7961679/162586776-b8874afa-e408-4ec1-af4b-467b9b4bdf05.png">

<img width="953" alt="image" src="https://user-images.githubusercontent.com/7961679/162586827-b459dd13-fc9f-446a-b17f-59fccf315ef6.png">


### 3rd Way

-XX :+HeapDumpOnOutOfMemoryError
-XX :HeapDumpPath=/path/to/dump

Performs a heap dump when you run out of memory(or spends too long performing GC)
Can be useful but can delay restart times


### Tools Available

* Free Heap Dump Analyzer - Eclipse MAT - http://eclipse.org/mat
* Other Tools Usable
JVisualVM, jhat

## Memory Profiling

Previous two are snapshot driven analysis. Memory profiling is different.

* Event Driven (Pattern of activity over time)
* See patterns of activity
* Records memory allocations and related information

| JVusualVM | Java Mission Control |
|-----------|-----------------------|
| Free, Open Source Tool| Free for use in Development|
| Ships with JDK | Ships with Java 8+ |
| Includes a Memory Profiler | Includes a Memory Profiler |
| Can disable escape analaysis | More Accurate|


## How to Profile?

<img width="978" alt="image" src="https://user-images.githubusercontent.com/7961679/162588385-dc73804f-37bc-4c2a-8b69-c95cb775b645.png">

<img width="1321" alt="image" src="https://user-images.githubusercontent.com/7961679/162588538-ed2dd343-e4ad-4a74-a6cb-3644d8a5ace9.png">


Note: Memory profiling should be avoided in production server as it slows down the process.


