# Advanced Data Structures

Advanced data structures that provide efficient solutions for specialized problems like range queries, caching, and probabilistic operations. These structures are essential for optimizing solutions in competitive programming and system design interviews.

## Topics

| # | Topic | Difficulty | Key Concepts |
|---|-------|------------|--------------|
| 01 | [Segment Tree](./01-segment-tree.md) | Hard | Range queries, point updates, lazy propagation |
| 02 | [Binary Indexed Tree](./02-binary-indexed-tree.md) | Medium | Fenwick tree, prefix sums, point updates |
| 03 | [Disjoint Set Union](./03-disjoint-set-union.md) | Medium | Union-Find, path compression, union by rank |
| 04 | [LRU Cache](./04-lru-cache.md) | Medium | Hash map + doubly linked list, OrderedDict |
| 05 | [LFU Cache](./05-lfu-cache.md) | Hard | Frequency tracking, least frequently used |
| 06 | [Skip List](./06-skip-list.md) | Hard | Probabilistic structure, multi-level linked list |
| 07 | [Bloom Filter](./07-bloom-filter.md) | Medium | Probabilistic membership, hash functions |
| 08 | [Ordered Set](./08-ordered-set.md) | Medium | SortedList, sorted containers, balanced BST |
| 09 | [Sparse Table](./09-sparse-table.md) | Medium | Range minimum query, immutable queries |
| 10 | [Sqrt Decomposition](./10-sqrt-decomposition.md) | Medium | Block decomposition, range queries |

## Learning Path

```
Segment Tree ─────┬──> Sparse Table
                  │
Binary Indexed ───┤
Tree              │
                  └──> Sqrt Decomposition

Disjoint Set Union (standalone - also covered in Graphs)

LRU Cache ──────────> LFU Cache

Skip List, Bloom Filter, Ordered Set (standalone)
```

## When to Use Each Structure

| Structure | Best For | Typical Scenarios |
|-----------|----------|-------------------|
| Segment Tree | Range queries with updates | Sum/min/max over ranges with modifications |
| BIT/Fenwick | Prefix sums with updates | Simpler than segment tree, less memory |
| DSU | Dynamic connectivity | Connected components, cycle detection |
| LRU Cache | Recent access patterns | Memory management, page replacement |
| LFU Cache | Frequency-based eviction | CDN caching, database buffers |
| Skip List | Ordered operations | Alternative to balanced BST |
| Bloom Filter | Membership testing | Database lookups, web caches |
| Ordered Set | Sorted data with insertions | Maintaining sorted order dynamically |
| Sparse Table | Static range queries | When data doesn't change after preprocessing |
| Sqrt Decomposition | Simple range queries | When segment tree is overkill |

## Complexity Comparison

| Structure | Query | Update | Space | Build |
|-----------|-------|--------|-------|-------|
| Segment Tree | O(log n) | O(log n) | O(n) | O(n) |
| BIT | O(log n) | O(log n) | O(n) | O(n log n) |
| Sparse Table | O(1) | N/A | O(n log n) | O(n log n) |
| Sqrt Decomposition | O(sqrt n) | O(1) or O(sqrt n) | O(n) | O(n) |

## Interview Importance

**High Priority:**
- LRU Cache (very common, appears in many companies)
- Disjoint Set Union (frequently tested)
- Segment Tree (competitive programming, FAANG)

**Medium Priority:**
- Binary Indexed Tree (alternative to segment tree)
- LFU Cache (follow-up to LRU)
- Ordered Set (Python's SortedList)

**Lower Priority (but good to know):**
- Skip List (system design, Redis)
- Bloom Filter (system design, distributed systems)
- Sparse Table (competitive programming)
- Sqrt Decomposition (competitive programming)

## Related Categories

- [Graphs](../10-graphs/README.md) - DSU is extensively used in graph algorithms
- [Trees](../08-trees/README.md) - Segment trees are tree structures
- [Hashing](../04-hashing/README.md) - LRU/LFU caches use hash maps
- [Interview Patterns](../20-interview-patterns/README.md) - Cache design patterns
