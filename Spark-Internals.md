## Attaching debugger
```
./spark-shell --conf spark.driver.extraJavaOptions=-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5005
```


## Physical Plan
* [ColumnarToRowExec](https://github.com/apache/spark/blob/master/sql/core/src/main/scala/org/apache/spark/sql/execution/Columnar.scala)
* [BroadcastExchangeExec](https://github.com/apache/spark/blob/branch-3.2/sql/core/src/main/scala/org/apache/spark/sql/execution/exchange/BroadcastExchangeExec.scala)

## Optimization Techniques
 * Dynamic Partition Pruning
   * [Talk](https://www.youtube.com/watch?v=ME1KCAYO44o)
 