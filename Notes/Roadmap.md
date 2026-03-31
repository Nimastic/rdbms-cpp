# Build Your Own RDBMS in C++
### CMU 15-445 Fall 2022 — Build Roadmap

**Playlist:** [CMU Intro to Database Systems / Fall 2022](https://www.youtube.com/playlist?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf)

**Total estimated time:** 6–9 months part-time · 3–4 months full-time

---

## Phase 1 — Storage Engine & Buffer Pool
**Estimated time:** 4–6 weeks

### Watch first
| # | Lecture | Link |
|---|---------|------|
| 01 | Relational Model & Relational Algebra | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=uikbtpVZS2s) |
| 03 | Database Storage 1 — page layout, heap files | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=df-l2PxUidI) |
| 04 | Database Storage 2 — tuple format, log storage | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=2HtfGdsrwqA) |
| 06 | Memory Management & Buffer Cache | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=0LfSFdU0xdE) |

### What to build
- Disk manager (read/write pages to disk)
- Slotted page layout with header + tuple slots
- Heap file (collection of pages per table)
- Buffer pool manager with LRU eviction
- Pin/unpin + dirty page tracking

> **Skip for now:** Lec 02 (SQL) and Lec 05 (columnar/compression). You'll only need SQL when you build the parser in Phase 3, and columnar storage is an advanced optimization that can come much later.

---

## Phase 2 — Index Structures
**Estimated time:** 3–5 weeks

### Watch first
| # | Lecture | Link |
|---|---------|------|
| 07 | Hash Tables — static & dynamic hashing | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=0jkezdbh3Jk) |
| 08 | B+ Tree Indexes — structure, splits, merges | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=9Jry5-82I68) |
| 09 | Concurrent Indexes — latch crabbing | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=x1vVmLK5RBY) |

### What to build
- Static hash table (for warm-up)
- B+ tree: point lookup, range scan
- B+ tree: insert with splits, delete with merges
- Leaf node linked list for range scans

> **Note on Lec 09:** Concurrent indexes (latch crabbing) can be deferred until Phase 6. Focus on correctness of a single-threaded B+ tree first — concurrency is hard to layer in later if the core logic is shaky.

---

## Phase 3 — Query Execution Engine
**Estimated time:** 4–6 weeks

### Watch first
| # | Lecture | Link |
|---|---------|------|
| 02 | Modern SQL — understand the language you'll parse | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=II9OC5SQMaY) |
| 10 | Sorting & Aggregation Algorithms | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=thusBNNPpKs) |
| 11 | Join Algorithms — NLJ, hash join, sort-merge | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=XQQYLAkTqho) |
| 12 | Query Execution 1 — iterator/volcano model | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=hMEEXNjWrCk) |

### What to build
- SQL parser using Flex + Bison (or recursive descent)
- AST nodes for `SELECT` / `INSERT` / `CREATE TABLE`
- Volcano iterator model (`Next()` interface)
- `SeqScan`, `Filter`, `Projection` operators
- Nested loop join + hash join
- Aggregation (`GROUP BY`, `COUNT`, `SUM`)
- External merge sort for `ORDER BY`

> **Tip:** This is the phase where things start feeling like a real database. Wire the parser → AST → executor early, even if only `SeqScan` works, so you can test end-to-end with real SQL queries from day one.

---

## Phase 4 — Query Optimizer
**Estimated time:** 2–4 weeks

### Watch first
| # | Lecture | Link |
|---|---------|------|
| 13 | Parallel Query Execution | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=3QArAh4oFqc) |
| 14 | Query Planning & Optimization | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=iJkzv3Ujqq0) |

### What to build
- Rule-based rewrites (predicate pushdown)
- Column statistics (cardinality estimates)
- Cost model for join ordering
- Index scan selection (when to use B+ tree vs sequential scan)

> **Note:** A full Selinger-style optimizer is very complex. Start with just predicate pushdown and index selection — these give ~80% of the practical benefit. Add join reordering only if you want to go deep.

---

## Phase 5 — Transactions & Concurrency Control
**Estimated time:** 4–6 weeks

### Watch first
| # | Lecture | Link |
|---|---------|------|
| 15 | Concurrency Control Theory — ACID, serializability | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=onS3mqFD8FM) |
| 16 | Two-Phase Locking — 2PL, deadlock handling | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=KcHCzUqO53c) |
| 17 | Timestamp Ordering Concurrency Control — T/O, OCC | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=EBR3YsJpIVo) |
| 18 | Multi-Version Concurrency Control (MVCC) | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=GtHQ0K5GQ8I) |

### What to build
- Transaction manager (txn IDs, begin/commit/abort)
- Lock manager (shared/exclusive, lock table)
- Two-phase locking enforcement in operators
- Deadlock detection via waits-for graph

> **Warning — hardest phase:** Concurrency bugs are notoriously difficult to reproduce and debug. Start with strict 2PL (hold all locks until commit) before attempting MVCC. MVCC adds significant complexity to tuple storage — tackle it as an extension once 2PL is working correctly. Budget extra time and write many concurrent test cases with multiple threads.

---

## Phase 6 — Logging & Recovery
**Estimated time:** 3–5 weeks

### Watch first
| # | Lecture | Link |
|---|---------|------|
| 09 | Concurrent Indexes — now relevant (latch crabbing) | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=x1vVmLK5RBY) |
| 19 | Database Logging & Shadow Paging | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=YEULQzCaJMI) |
| 20 | Database Recovery with ARIES | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=kU7Ij7HdBGU) |

### What to build
- Write-ahead log (WAL) with log records per operation
- ARIES recovery: analysis → redo → undo passes
- Checkpointing to bound recovery time
- Latch crabbing on B+ tree (revisit from Phase 2)

> **Note:** This phase completes a production-grade core. Once WAL and recovery work, your RDBMS can survive crashes without data loss.

---

## Phase 7 — Distributed Systems
**Estimated time:** 4–8 weeks

### Watch first
| # | Lecture | Link |
|---|---------|------|
| 21 | Introduction to Distributed Databases | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=VkOr2K6vMJE) |
| 22 | Distributed Transactional Database Systems — OLTP | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=y6oY0r-LBH0) |
| 23 | Distributed Analytical Database Systems — OLAP | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=TIE4ZHvNb8w) |

### What to build
- Partitioning/sharding (horizontal + vertical)
- Distributed transaction coordinator (2-phase commit)
- Basic replication (primary/replica)
- Distributed query execution (partition pruning, parallel scans)
- Network layer between nodes (gRPC or raw TCP)

> **Scope note:** This phase transforms a single-node RDBMS into a distributed system. It's genuinely a separate project in scope. Phases 1–6 are the standard "build a database" track — Phase 7 is for going deeper into distributed systems theory and is closest to real-world systems like CockroachDB or Spanner.

---

## Bonus lectures (watch after your RDBMS works)

| # | Lecture | Link | Why useful |
|---|---------|------|------------|
| 05 | Columnar Databases & Compression | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=qwVEFAzLWy4) | Shows how analytical DBs differ from your row-store |
| 24 | Embedded Database Logic | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=DP1mFJumR-w) | Stored procedures, triggers — what to add next |
| 25 | Snowflake Architecture Overview | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=i_oVo2NJVV4) | How a production cloud RDBMS deviates from the textbook |
| 26 | Live Q&A | [Watch](https://www.youtube.com/watch?list=PLSE8ODhjZXjaKScG3l0nuOiDTTqpfnWFf&v=LWS8LEQAUVc) | Andy Pavlo answers real implementation questions |

---

## Quick reference: lecture → phase mapping

| Lec | Title | Phase |
|-----|-------|-------|
| 01 | Relational Model & Algebra | Phase 1 |
| 02 | Modern SQL | Phase 3 |
| 03 | Database Storage 1 | Phase 1 |
| 04 | Database Storage 2 | Phase 1 |
| 05 | Columnar & Compression | Bonus |
| 06 | Memory Management & Buffer Cache | Phase 1 |
| 07 | Hash Tables | Phase 2 |
| 08 | B+ Tree Indexes | Phase 2 |
| 09 | Concurrent Indexes | Phase 2 → Phase 6 |
| 10 | Sorting & Aggregation | Phase 3 |
| 11 | Join Algorithms | Phase 3 |
| 12 | Query Execution 1 | Phase 3 |
| 13 | Parallel Query Execution | Phase 4 |
| 14 | Query Planning & Optimization | Phase 4 |
| 15 | Concurrency Control Theory | Phase 5 |
| 16 | Two-Phase Locking | Phase 5 |
| 17 | Timestamp Ordering | Phase 5 |
| 18 | MVCC | Phase 5 |
| 19 | Database Logging & Shadow Paging | Phase 6 |
| 20 | Database Recovery with ARIES | Phase 6 |
| 21 | Intro to Distributed Databases | Phase 7 |
| 22 | Distributed OLTP | Phase 7 |
| 23 | Distributed OLAP | Phase 7 |
| 24 | Embedded Database Logic | Bonus |
| 25 | Snowflake Architecture | Bonus |
| 26 | Live Q&A | Bonus |

---

## References

- [CMU 15-445 Fall 2022 Course Page](https://15445.courses.cs.cmu.edu/fall2022/)
- [BusTub — CMU's teaching RDBMS in C++](https://github.com/cmu-db/bustub)
- *Database Internals* — Alex Petrov (storage engines & B-trees)
- *Database System Concepts* — Silberschatz, Korth, Sudarshan (the textbook Pavlo references)
- [SQLite source code](https://sqlite.org/src/doc/trunk/README.md) — a real, readable single-file RDBMS in C