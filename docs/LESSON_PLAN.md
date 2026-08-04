# 📖 Lesson Plan — Sharding-And-Replication

> **Chain O — System Design & Architecture** | Scaling a database past one machine: sharding strategies, replication, consistency tradeoffs, and rebalancing without downtime.

## What This Project Is

Take a database past a single machine and feel each tradeoff directly: replication lag, hot shards, and the cost of a bad shard key.

## Learning Objectives

By the end I can:

1. Set up leader/follower **replication** and observe replication lag.
2. Explain read-your-writes and when a follower read is unsafe.
3. Partition data by **hash** and by **range**, and compare skew.
4. Diagnose a **hot shard** and explain what caused it.
5. Describe how to rebalance shards without downtime.
6. Explain why cross-shard joins and transactions are expensive.

## Software You Will Use

- PostgreSQL with streaming replication.
- A load generator to create read/write skew.
- Docker Compose to run several nodes locally.

## Build Order

1. Stand up a leader and a follower; measure lag under write load.
2. Route reads to the follower; produce a stale-read bug deliberately.
3. Shard a table by hash; verify even distribution.
4. Shard by range instead; observe the skew a monotonic key creates.
5. Deliberately create a hot shard, then fix the key.
6. Write the rebalancing plan and explain how it avoids downtime.

## Common Mistakes to Avoid

- Choosing a shard key that concentrates traffic (timestamps, sequential IDs).
- Reading from a replica immediately after writing to the leader.
- Assuming a shard key can be changed later — it is enormously expensive.
- Designing queries that must touch every shard.
- Treating replication as a backup strategy; it replicates your mistakes too.

## Check Your Understanding

The quiz covers replication lag, read-your-writes, hash vs range partitioning, and what makes a shard key good or catastrophic.

## Why This Matters (Industry Application)

Data-at-scale is where senior backend and data-engineering interviews concentrate, and the concepts
(partitioning, replication lag, quorum, CAP in practice) explain the behavior of nearly every distributed
database. Knowing why a shard key is hard to change is the kind of judgment that prevents multi-year
mistakes.

## Reflection Questions

- What shard key would you choose for a multi-tenant property-management database, and what breaks if one tenant is enormous?
- When is replication alone sufficient, and when do you genuinely need sharding?
