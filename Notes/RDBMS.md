Here's a structured roadmap:

## 1. Core Architecture Components

A minimal RDBMS has these layers (bottom-up):

```
SQL Interface
     ↓
Parser → AST
     ↓
Query Planner / Optimizer
     ↓
Execution Engine
     ↓
Storage Engine  ←→  Buffer Pool Manager
     ↓
Disk / File I/O
```

---

## 2. Storage Engine

This is the foundation. Start here.

**Page Layout**
- Divide storage into fixed-size **pages** (e.g., 4KB or 8KB)
- Each page holds a header + slots for tuples (rows)
- Use a **slotted page** format: slot array at the top, tuples grow from the bottom

```cpp
struct PageHeader {
    uint16_t free_space_offset;
    uint16_t num_slots;
    uint16_t free_space;
};
```

**Heap Files**
- A table = a heap file = an ordered collection of pages
- Track free space with a **Free Space Map**

**Tuple Format**
- Fixed-length fields first, then variable-length (with offsets)
- Include a null bitmap for nullable columns

---

## 3. Buffer Pool Manager

Manages a cache of pages in memory so you're not hitting disk constantly.

Key concepts:
- **Frame table**: maps `page_id → frame` in memory
- **Page table**: tracks dirty bits and pin counts
- **Replacement policy**: implement **LRU** or **Clock** algorithm
- **Dirty page flushing**: write dirty pages back to disk on eviction

```cpp
class BufferPoolManager {
    Page* pages_;           // in-memory frames
    std::unordered_map<page_id_t, frame_id_t> page_table_;
    std::list<frame_id_t> lru_list_;
public:
    Page* FetchPage(page_id_t page_id);
    void  UnpinPage(page_id_t page_id, bool is_dirty);
    void  FlushPage(page_id_t page_id);
};
```

---

## 4. Index Structures

Implement a **B+ Tree** — the standard for RDBMS indexes.

- Internal nodes hold keys + child pointers
- Leaf nodes hold keys + record IDs (page_id, slot_id), linked as a list
- Support: point lookup, range scan, insert, delete
- Handle splits and merges carefully

A **hash index** is simpler and great for equality lookups only.

---

## 5. SQL Parser

Don't write one from scratch — use a tool:
- **Flex + Bison** (classic lexer/parser generator)
- **ANTLR4** with a C++ runtime
- Or hand-roll a **recursive descent parser** for a subset of SQL

The parser should produce an **Abstract Syntax Tree (AST)**:

```cpp
struct SelectStmt {
    std::vector<Expr*> select_list;
    std::string        table_name;
    Expr*              where_clause;
};
```

---

## 6. Query Execution Engine

**Volcano / Iterator Model** — each operator exposes a `Next()` method:

```cpp
class Operator {
public:
    virtual void Init() = 0;
    virtual Tuple* Next() = 0;  // returns nullptr when done
    virtual void Close() = 0;
};
```

Implement these operators:
| Operator | Purpose |
|---|---|
| `SeqScan` | Full table scan |
| `IndexScan` | Scan via B+ tree |
| `Filter` | Apply WHERE predicates |
| `Projection` | SELECT column list |
| `NestedLoopJoin` | Simple join |
| `HashJoin` | Faster equi-join |
| `Aggregation` | GROUP BY / COUNT / SUM |
| `Sort` | ORDER BY (external merge sort for large data) |

---

## 7. Query Optimizer (simplified)

At minimum, implement:
- **Rule-based rewrites**: push filters down, eliminate redundant projections
- **Cost-based join ordering**: use dynamic programming over join permutations
- **Statistics**: maintain column cardinality estimates to drive decisions

A full Selinger-style optimizer is complex — start with heuristics.

---

## 8. Concurrency Control

- **Lock Manager**: implement 2-Phase Locking (2PL) with shared/exclusive locks
- **Transaction Manager**: track active transactions, assign transaction IDs
- **Deadlock detection**: build a waits-for graph, run cycle detection

```cpp
enum class LockMode { SHARED, EXCLUSIVE };

class LockManager {
    std::unordered_map<RID, LockRequestQueue> lock_table_;
public:
    bool LockShared(txn_id_t txn_id, const RID& rid);
    bool LockExclusive(txn_id_t txn_id, const RID& rid);
    bool Unlock(txn_id_t txn_id, const RID& rid);
};
```

---

## 9. Recovery (WAL)

Use **Write-Ahead Logging**:
- Every modification writes a log record *before* the page is modified
- On crash: **redo** committed transactions, **undo** aborted ones
- Implement periodic **checkpoints** to bound recovery time
- Follow the **ARIES** algorithm for production-grade recovery

---

## 10. Recommended Build Order

```
Phase 1 → Disk Manager + Page layout
Phase 2 → Buffer Pool Manager
Phase 3 → Heap file + basic tuple read/write
Phase 4 → B+ Tree index
Phase 5 → SQL parser (use Flex/Bison)
Phase 6 → Execution engine (SeqScan + Filter + Projection)
Phase 7 → Joins + Aggregation
Phase 8 → Transactions + Locking
Phase 9 → WAL + Recovery
Phase 10 → Query optimizer
```

---

## 11. Great References

- **CMU 15-445/645** (Andy Pavlo) — free lectures + projects that walk through building an RDBMS step by step. The projects use C++17 and are the best practical guide available.
- **"Database Internals"** by Alex Petrov — excellent on storage engines and B-trees
- **"Database System Concepts"** (Silberschatz) — the theory reference
- **SQLite source code** — a real, minimal, readable RDBMS in C
- **BusTub** (CMU's teaching DB) — the C++ codebase used in 15-445, open source on GitHub

---

The CMU 15-445 course is genuinely the best starting point — it gives you a skeleton C++ codebase and has you implement each layer as a project. Highly recommended if you want hands-on guidance rather than starting from a blank file.