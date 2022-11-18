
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