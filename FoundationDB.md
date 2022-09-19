# FoundationDB

## Talk: FoundationDB - NoSQL and ACID
[Link](https://www.youtube.com/watch?v=1KsZKRcgmuU)

NoSQL's motivation:
 * Ease of scaling & operation
 * Fault tolerance
 * ...

but no ACID transactions!

Why ACID?
 * **Bugs don't appear under concurrency!**
 * Reason locally rather than globally. Think about the invariants, and check if xact maintains them.