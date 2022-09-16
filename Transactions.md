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