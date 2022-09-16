# Why Serializable Isolation isn't default?
## Dan Ports
[screenshot](https://user-images.githubusercontent.com/628106/190708957-38d9a34c-f379-475d-8776-c1d699453041.png)
[link](https://twitter.com/danrkports/status/1569886817582993408)
* Academic Researchers: SERIALIZABLE isn’t the default? But everyone enables it first thing, right?
* database users: SERIALIZABLE exists?

![image](https://user-images.githubusercontent.com/628106/190709163-b54092fb-c7e8-4493-a8f4-d9b500e2ebf1.png)

## Daniel J. Abadi
[Part 1](https://fauna.com/blog/introduction-to-transaction-isolation-levels)

###Database Isolation**

* As if no concurrent running xacts, while running xacts concurrently.
* Problems of perfect isolation, even in well-designed systems
  * Latency cost (how long does it take to complete xacts)
  * Throughput (xacts/sec)
* Isolation levels: trade-offs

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