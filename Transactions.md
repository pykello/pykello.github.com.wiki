# Seattle Report 2022
[link](https://dl.acm.org/doi/fullHtml/10.1145/3524284)
What changes?
* Increased complexity & variability of failure scenarios
* Increase communication latency
* Increased performance variability

This has resulted in trade-offs in:
* Consistency level
* Isolation level
* Availability
* Latency
* Through-put under contention
* Elasticity & scalability

Two schools of thought:
* Hard to process at scale, reduce consistency & isolation guarantees. At the cost of increased developer consistency.
* Cost of bug-free application is high unless strong consistency & isolation. Therefore don't sacrifice correctness guarantees, and increase perf as much as you can.

# Why Serializable Isolation isn't default?
## Dan Ports
[screenshot](https://user-images.githubusercontent.com/628106/190708957-38d9a34c-f379-475d-8776-c1d699453041.png)
[link](https://twitter.com/danrkports/status/1569886817582993408)
* Academic Researchers: SERIALIZABLE isn’t the default? But everyone enables it first thing, right?
* database users: SERIALIZABLE exists?

[Survey Link](https://www.postgresql.org/community/survey/77-do-you-use-serializable-transaction-mode/)
![image](https://user-images.githubusercontent.com/628106/190709163-b54092fb-c7e8-4493-a8f4-d9b500e2ebf1.png)

## Daniel J. Abadi

### Part 1
[Part 1](https://fauna.com/blog/introduction-to-transaction-isolation-levels)

#### Database Isolation

* As if no concurrent running xacts, while running xacts concurrently.
* Problems of perfect isolation, even in well-designed systems
  * Latency cost (how long does it take to complete xacts)
  * Throughput (xacts/sec)
* Isolation levels: trade-offs

#### Anomalies
1. Read old inventory
2. New inventory = old inventory - 1
3. Orders = Orders + 1

If initial inventory was 42, then at all times #inventory+#orders=42.

* **Lost update anomaly**. 2 concurrent xacts write 41 & increase orders by 1 (=43)
* **Dirty write anomaly**
* **Dirty read anomaly**. If the value of updated inventory was visible between 2 & 3
* **Non-repeatable read anomaly**. Same read returns different values
* **Phantom read anomaly**. Additional records appear
* **Write-skew**

#### Caveats
1. Not all databases mean the same by SERIALIZABLE
2. In a well-designed system perf difference between SERIALIZABLE and READ COMMITTED can be negligible.
   ([paper](http://www.vldb.org/pvldb/vol10/p613-faleiro.pdf))
3. Different classes of anomaly in SERIALIZABLE class in dist systems.

Related paper: [ACIDRain](http://www.bailis.org/papers/acidrain-sigmod2017.pdf)

### Part 2. Correctness Anomalies Under Serializable Isolation
[link](https://fauna.com/blog/demystifying-database-systems-correctness-anomalies-under-serializable-isolation)

In distributed & replicated systems new bugs appeared. We needed stronger guarantees than Serializable Isolation.

Example: Alice has a balance of $50, replicated in 2 regions. Replication usually isn't synchronous. What happens if withdraw happens concurrently in 2 regions?

Even in a serial order anomaly can happen.

#### One Copy Serializability (1SR)
Equivalent to serializability in an unreplicated system with "one copy" of every item.

Guarantees **some serial order**, no constraints of what that serial order is. Later xacts are allowed to be processed before earlier ones.

#### Anomalies
* **Stale Read**/**Immortal Writes**. Read a value back in time
* **Causal Reverse**. Later write which was caused by an earlier write, time travels to before the earlier write. Can happen in sharded/partitioned databases.

Examples:
 * 2021/08: [Aurora returning stale read](https://medium.com/geekculture/stale-read-on-aurora-version-2-07-3-f69a38c7cce1)
 * 2015/04: [MongoDB stale reads](https://aphyr.com/posts/322-jepsen-mongodb-stale-reads)
 * [Spanner allows stale reads for performance](https://cloud.google.com/spanner/docs/reads)

#### Strict Serializable
Avoids the above anomalies

# Oracle Serializable ?

```sql
create table t(a int);
insert into t values(1);
insert into t values(2);
insert into t values(3);

-- session 1
set transaction isolation level serializable;
select * from t where a = 1;
-- session 2
set transaction isolation level serializable;
select * from t where a = 2;
-- session 1
update t set a = 4 where a = 2;
-- session 2
update t set a = 5 where a = 1;
-- session 1
commit;
-- session 2
commit;
```

The above fails in postgres but succeeds in oracle.

# Saga
References:
* [Azure/Architecture/Saga](https://docs.microsoft.com/en-us/azure/architecture/reference-architectures/saga/saga)
## Problem
In microservices we want to have a database-per-microservice. Encapsulating domain data lets each service:
* Use its best data store type and schema
* Scale its own data store as necessary
* Be insulated from other services' failures

**Problem:** Ensuring data consistency across service-specific databases.

Why not 2PC?
* Locking
* All parties must support 2PC model

## Solution
* Series of local transactions
* Each local xact updates db & publishes a message or event to trigger the next xact
* Each xact has a compensating xact

Pivot:
* Go/no-go point in a saga. If the pivot xact commits, the saga runs until completion. Can be neither compensable nor retriable. It can be the last compensable xact or the first retriable xact.
* All xacts after pivot are retriable and guaranteed to succeed.

## Implementation
* **Choreography** exchange messages without a central broker
* **Orchestration** central coordinator

# More Anomaly examples
* [A Read-Only Transaction Anomaly Under Snapshot Isolation](https://sigmodrecord.org/publications/sigmodRecord/0409/2.ROAnomONeil.pdf)

* [Automating the Detection of Snapshot Isolation Anomalies](https://www.vldb.org/conf/2007/papers/industrial/p1263-jorwekar.pdf)

# Highly Available Transactions
* [Highly Available Transactions: Virtues and Limitations](http://mpaxos.com/teaching/ds/19fa/readings/hat.pdf)

# Hight Performance Transactions
* [Eris: Coordination-Free Consistent Transactions Using In-Network Concurrency Control](https://dl.acm.org/doi/pdf/10.1145/3132747.3132751)
* [No compromises: distributed transactions with consistency, availability, and performance](https://dl.acm.org/doi/pdf/10.1145/2815400.2815425)
* [Calvin: Fast Distributed Transactions for Partitioned Database Systems](https://www.cs.princeton.edu/courses/archive/fall19/cos418/papers/calvin.pdf)
* [Fast General Distributed Transactions with Opacity](https://ashamis.github.io/files/fast-general-distributed-transactions-with-opacity.pdf)