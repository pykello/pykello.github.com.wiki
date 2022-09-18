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