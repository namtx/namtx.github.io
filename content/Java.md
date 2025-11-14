https://abiasforaction.net/understanding-jvm-garbage-collection-part-1/

JVM overview
![](https://abiasforaction.net/wp-content/uploads/2020/12/xJVM_Overview.png.pagespeed.ic.dir0nyOdD8.png)

#### GC approaches 
- ref counting
![](https://abiasforaction.net/wp-content/uploads/2020/12/xReference_Counting.png.pagespeed.ic.kyB9C2-R6L.png)

- tracing garbage collection
![](https://abiasforaction.net/wp-content/uploads/2020/12/xTracing_Collector.png.pagespeed.ic.YZT6xa_6zH.png)
https://abiasforaction.net/understanding-jvm-garbage-collection-part-2/

 - Mark phase
 - Sweep phase
 - Compaction phase
 
 ![](https://abiasforaction.net/wp-content/uploads/2021/05/Mark_Sweep_Compact.png)
To run the garbage collection safely (without any concurrency issues) older GC algorithms stop all application threads (Stop the World Pauses) so that memory can be safely reclaimed. Thus a GC cycle does the following:

- Stops all application threads
- Runs garbage collection
- Starts all application threads again

![](https://abiasforaction.net/wp-content/uploads/2021/05/xStop_The_World_Pauses.png.pagespeed.ic.2JCSyEfJRm.png)

#### Variations

- Mark Sweep

![](https://abiasforaction.net/wp-content/uploads/2021/05/Mark_Sweep.png)

- Mark Sweep and Compaction


![](https://abiasforaction.net/wp-content/uploads/2021/05/Mark_Sweep_Compact_Overview.png)


- Mark and Copy
![](https://abiasforaction.net/wp-content/uploads/2021/05/Copying_Collector.png)

