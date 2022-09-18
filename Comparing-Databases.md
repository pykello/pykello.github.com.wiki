# Fauna vs Aurora, DynamoDB, MongoDB
Link: [The Why and How of Distributed Databases](https://fauna.com/blog/the-why-and-how-of-distributed-databases)

Dimensions:
 * Data Model: Relation vs. Document-Oriented Non-relational
 * Query Model
 * Transactional Model
   * DynamoDB: Only ACID within one region
 * Consistency Model
   * Aurora: Impossible to perform write transactions or consistent read-only queries in non-primary regions.
   * DynamoDB: within one region
   * MongoDB: Developers must limit queries
 * Indexing
 * Fault tolerance
 * Security
 * Scalability
   * DynamoDB: significant operational work for customers vs. Fauna

# CockroachDB vs. Postgres & MongoDB
Link: [CockroachDB in Comparison](https://www.cockroachlabs.com/docs/stable/cockroachdb-in-comparison.html)

Interesting Dimensions:
 * Distributed Transactions
   * MongoDB: Lightweight transactions only
 * Isolation
   * MongoDB: Eventual consistent default, read uncommitted highest. Allows snapshot read.
 * Potential data issues
   * MongoDB: Dirty reads, phantom reads, non-repeatable reads, write skew
 * Cost-based optimization
   * MongoDB: No
 * Geo-partitioning
   * Cockroach: Yes, row-level
   * MongoDB: No
 * Multi-cloud

# Yugabyte vs. Cockroach
Link 1: [Bringing Truth to Competitive Benchmark Claims – YugabyteDB vs CockroachDB, Part 2](https://www.yugabyte.com/blog/yugabytedb-vs-cockroachdb-bringing-truth-to-performance-benchmark-claims-part-2/#tldr)
![image](https://user-images.githubusercontent.com/628106/190889767-f1aecd3e-64d5-4dfb-a534-6e8511ef1d5d.png)

Link 2: [Compare YugabyteDB to other databases](https://docs.yugabyte.com/preview/faq/comparisons/)

# Yugabyte benchmark
Link 1: [Achieving 10x Better Distributed SQL Performance in YugabyteDB 2.1](https://www.yugabyte.com/blog/achieving-10x-better-distributed-sql-performance-in-yugabytedb-2-1/)

tpc-c:
 * NewOrder: 154 tps
 * Payment: 672 tps
 * OrderStatus: 3059 tps
 * Delivery: 55 tps
 * StockLevel: 118 tps
 * Overall: 217 tps

Link 2: [Very poor performance in comparison to Postgresql](https://github.com/yugabyte/yugabyte-db/issues/10108)