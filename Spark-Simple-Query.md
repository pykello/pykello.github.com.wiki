
```scala
[1] val df = spark.read.parquet("/home/hadi/tpcds-parquet/1g/date_dim").filter("d_year == 2001")
[2] df.collect
```

### Getting schema

Line 1 will run a job to get the schema:

  ![image](https://user-images.githubusercontent.com/628106/202624029-9a7dfbca-a20c-448b-8aca-bf53c0b1b683.png)

### Collect

Line 2 does the execution.

#### Physical Plan

![image](https://user-images.githubusercontent.com/628106/202624338-593a7084-e993-4506-855e-5a567d77c4e2.png)

#### RDD DAG

![image](https://user-images.githubusercontent.com/628106/202624451-3cd8adb0-deb1-4f95-9d08-98cc3c68a4a8.png)

#### Generated Code

```scala
import org.apache.spark.sql.execution.debug._
df.debugCodegen
```

Generated Code: https://gist.github.com/pykello/0b7c3517f33569c0f4ec53dc82ceb2bf


#### RDD

```scala
scala> df.rdd
res2: org.apache.spark.rdd.RDD[org.apache.spark.sql.Row] = MapPartitionsRDD[11] at rdd at <console>:27

scala> df.rdd.toDebugString
res3: String =
(1) MapPartitionsRDD[11] at rdd at <console>:27 []
 |  SQLExecutionRDD[10] at rdd at <console>:27 []
 |  MapPartitionsRDD[9] at rdd at <console>:27 []
 |  MapPartitionsRDD[8] at rdd at <console>:27 []
 |  MapPartitionsRDD[7] at rdd at <console>:27 []
 |  FileScanRDD[6] at rdd at <console>:27 []
```

```scala
abstract class RDD[T: ClassTag] {
   def compute(split: Partition, context: TaskContext): Iterator[T]
   protected def getPartitions: Array[Partition]
   protected def getDependencies: Seq[Dependency[_]] = deps
   protected def getPreferredLocations(split: Partition): Seq[String] = Nil
   @transient val partitioner: Option[Partitioner] = None
}
```

```scala
scala> ```scala
scala> df.rdd.partitions(0)
res7: org.apache.spark.Partition = FilePartition(0,[Lorg.apache.spark.sql.execution.datasources.PartitionedFile;@17589cd9)
df.rdd.partitions(0)
res7: org.apache.spark.Partition = FilePartition(0,[Lorg.apache.spark.sql.execution.datasources.PartitionedFile;@17589cd9)

scala> df.rdd.preferredLocations(df.rdd.partitions(0))
res8: Seq[String] = List()

scala> df.rdd.dependencies
res9: Seq[org.apache.spark.Dependency[_]] = List(org.apache.spark.OneToOneDependency@479693cc)

scala> df.rdd.dependencies(0).rdd
res11: org.apache.spark.rdd.RDD[_] = SQLExecutionRDD[10] at rdd at <console>:27

scala> df.rdd.dependencies(0).rdd.dependencies(0).rdd
res13: org.apache.spark.rdd.RDD[_] = MapPartitionsRDD[9] at rdd at <console>:27

scala> df.rdd.take(1)
res15: Array[org.apache.spark.sql.Row] = Array([2451911,AAAAAAAAHMJGFCAA,2001-01-01,1212,5270,405,2001,1,1,1,1,2001,405,5270,Monday,2001Q1,Y,N,Y,2451911,2451910,2451545,2451819,N,N,N,N,N])

scala> df.rdd.dependencies(0).rdd.take(1)
res25: Array[_] = Array([[2451911,AAAAAAAAHMJGFCAA,2001-01-01,1212,5270,405,2001,1,1,1,1,2001,405,5270,Monday,2001Q1,Y,N,Y,2451911,2451910,2451545,2451819,N,N,N,N,N]])

df.rdd.dependencies(0).rdd.dependencies(0).rdd.dependencies(0).rdd.take(1)
res24: Array[_] = Array([0,2569c7,e800000010,2c3b,4bc,1496,195,7d1,1,1,1,1,7d1,195,1496,f800000006,10000000006,10800000001,11000000001,11800000001,2569c7,2569c6,256859,25696b,12000000001,12800000001,13000000001,13800000001,14000000001,4141414141414141,41414346474a4d48,7961646e6f4d,315131303032,59,4e,59,4e,4e,4e,4e,4e])

df.rdd.dependencies(0).rdd.dependencies(0).rdd.dependencies(0).rdd.dependencies(0).rdd.take(1)
22/11/17 22:26:50 ERROR TaskSetManager: task 0.0 in stage 11.0 (TID 11) had a not serializable result: org.apache.spark.sql.vectorized.ColumnarBatch


```

