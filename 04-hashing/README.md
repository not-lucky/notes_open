# Hashing

Welcome to the Hashing section! Hash tables are one of the most important data structures for coding interviews, offering O(1) average-case lookup, insertion, and deletion. Understanding hashing is essential for solving a wide variety of problems efficiently.

## What You'll Learn

- **Hash fundamentals** - Hash functions, collision handling, load factors
- **Python implementations** - Dict and set operations, Counter patterns
- **Problem-solving patterns** - Two-sum, frequency counting, grouping
- **Hash table internals** - Building a hash table from scratch

## Prerequisites

- [Fundamentals](../01-fundamentals/README.md) - Understanding of Big-O notation
- [Arrays](../02-arrays/README.md) - Basic array operations and iteration

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [Hash Function Basics](./01-hash-function-basics.md) | What makes a good hash function | Hash properties, collision, distribution |
| 02 | [Hash Table Implementation](./02-hash-table-implementation.md) | Building a hash table from scratch | Buckets, resize, load factor |
| 03 | [Collision Handling](./03-collision-handling.md) | Chaining vs open addressing | Separate chaining, linear probing |
| 04 | [Hash Map Usage](./04-hash-map-usage.md) | Python dict patterns and operations | Dict methods, iteration, common idioms |
| 05 | [Hash Set Usage](./05-hash-set-usage.md) | Set operations, membership testing | Set operations, deduplication |
| 06 | [Frequency Counting](./06-frequency-counting.md) | Counter patterns, most common elements | Counter, defaultdict, frequency maps |
| 07 | [Two Sum Patterns](./07-two-sum-patterns.md) | Using hash maps for pair finding | Complement lookup, variant patterns |
| 08 | [Hash-Based Problems](./08-hash-based-problems.md) | Subarray sum, group anagrams | Prefix sums with hash, grouping |

## Learning Path

```
┌─────────────────────────┐
│  Hash Function Basics   │  ← Start here: understand how hashing works
└───────────┬─────────────┘
            ↓
┌─────────────────────────────┐
│ Hash Table Implementation   │  ← Build one to truly understand
└───────────┬─────────────────┘
            ↓
┌─────────────────────────┐
│   Collision Handling    │  ← Critical for understanding performance
└───────────┬─────────────┘
            ↓
      ┌─────┴─────┐
      ↓           ↓
┌───────────┐ ┌─────────────┐
│ Hash Map  │ │  Hash Set   │  ← Python's dict and set
└─────┬─────┘ └──────┬──────┘
      └──────┬───────┘
             ↓
┌─────────────────────────┐
│   Frequency Counting    │  ← Most common interview pattern
└───────────┬─────────────┘
            ↓
┌─────────────────────────┐
│    Two Sum Patterns     │  ← Classic interview problem family
└───────────┬─────────────┘
            ↓
┌─────────────────────────┐
│  Hash-Based Problems    │  ← Advanced applications
└─────────────────────────┘
```

## Why Hashing Matters

Hashing is crucial for interviews because:

1. **O(1) Operations** - Average constant time lookup enables many optimizations
2. **Ubiquitous** - Used in caching, indexing, deduplication, counting
3. **Pattern Recognition** - "Can we trade space for time?" often means hashing
4. **Foundation** - Understanding hashing helps with sets, dicts, and caches

## Quick Reference

| Operation | Average | Worst | Space |
|-----------|---------|-------|-------|
| Lookup | O(1) | O(n) | O(n) |
| Insert | O(1) | O(n) | O(n) |
| Delete | O(1) | O(n) | O(n) |
| Iteration | O(n) | O(n) | O(1) |

*Worst case O(n) occurs with hash collisions (rare with good hash function)

## Common Patterns

1. **"Find pair with sum X"** → Hash map complement lookup
2. **"Count occurrences"** → Frequency map or Counter
3. **"Find duplicates"** → Hash set for seen elements
4. **"Group by property"** → Hash map with lists as values
5. **"Subarray with sum"** → Prefix sum with hash map

## Next Steps

After completing this section, you're ready to move on to:
- [Linked Lists](../05-linked-lists/README.md) - Hash maps often use chaining
- [Trees](../08-trees/README.md) - Tree-based maps as alternative
- [Dynamic Programming](../13-dynamic-programming/README.md) - Memoization uses hash maps
