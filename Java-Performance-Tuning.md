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


