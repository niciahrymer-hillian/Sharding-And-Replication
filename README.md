# Sharding-And-Replication

### Scaling a database past one machine: sharding strategies, replication, consistency tradeoffs, and rebalancing without downtime.

![Chain O](https://img.shields.io/badge/Chain%20O-D97706?style=for-the-badge) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE-GPL) [![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge)](LICENSE-AGPL)

[📖 Lesson Plan](docs/LESSON_PLAN.md) · [🎮 Interactive Tour](docs/interactive/index.html)

<!-- SCREENSHOT PLACEHOLDER: docs/screenshots/overview.png -->

> ⬜ **Scaffold pending.** Directory created to portfolio standard; full content (README, lesson plan, tour + quiz, skeleton code) still to be built. Part of **Chain O — System Design & Architecture**.

## Why This Was Built

There's a moment when a database stops fitting on one machine, and everything you do afterward is a
tradeoff. Replication buys read capacity and availability but introduces lag and stale reads. Sharding buys
write capacity but makes joins and transactions across shards painful.

I want to understand the choices concretely — hash vs range sharding, what happens on a hot shard, and how
you rebalance while the system is live — because these decisions are extremely expensive to reverse once
data is in place.

## Why This Matters (Industry Application)

Data-at-scale is where senior backend and data-engineering interviews concentrate, and the concepts
(partitioning, replication lag, quorum, CAP in practice) explain the behavior of nearly every distributed
database. Knowing why a shard key is hard to change is the kind of judgment that prevents multi-year
mistakes.

## Topics Covered

| Area | What this project covers |
|------|--------------------------|
| Sharding | Hash vs range partitioning and shard-key choice |
| Hot shards | Skew, and why a bad key concentrates all the load |
| Replication | Leader/follower, sync vs async, and replication lag |
| Consistency | Read-your-writes, eventual consistency, and quorum reads |
| Rebalancing | Moving data without downtime |
| Cross-shard | Joins and transactions that span partitions |

## How This Connects

Chain O (System Design & Architecture). Deepens the Postgres work in **Chain I**; underlies **News-Feed-Fanout**.

---
Dual licensed — [GPL v3](LICENSE-GPL) and [AGPL v3](LICENSE-AGPL).
