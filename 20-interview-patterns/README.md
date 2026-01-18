# Interview Patterns

This section consolidates the most important algorithmic patterns that appear repeatedly in technical interviews. Each pattern is a reusable approach that applies to multiple problems.

## Why Study Patterns?

- **Recognition speed:** Quickly identify which pattern applies to a new problem
- **Structured approach:** Follow a proven template instead of starting from scratch
- **Interview efficiency:** Demonstrate systematic problem-solving skills
- **Confidence:** Know you have a toolkit that covers most interview questions

## Topics

| # | Topic | Description |
|---|-------|-------------|
| 1 | [Two Pointers Pattern](./01-two-pointers-pattern.md) | Using two references to solve array/string problems efficiently |
| 2 | [Sliding Window Pattern](./02-sliding-window-pattern.md) | Fixed and variable size window for substring/subarray problems |
| 3 | [Fast Slow Pointers](./03-fast-slow-pointers.md) | Cycle detection, finding middle, and linked list problems |
| 4 | [Merge Intervals Pattern](./04-merge-intervals-pattern.md) | Handling overlapping intervals and ranges |
| 5 | [Cyclic Sort Pattern](./05-cyclic-sort-pattern.md) | Placing numbers in their correct index positions |
| 6 | [In-Place Reversal Pattern](./06-in-place-reversal.md) | Reversing linked lists and subarrays without extra space |
| 7 | [BFS Pattern](./07-bfs-pattern.md) | Level-order traversal and shortest path in unweighted graphs |
| 8 | [DFS Pattern](./08-dfs-pattern.md) | Recursive exploration and backtracking |
| 9 | [Two Heaps Pattern](./09-two-heaps-pattern.md) | Median finding, scheduling, and balanced partitioning |
| 10 | [Subsets Pattern](./10-subsets-pattern.md) | Generating all subsets, permutations, and combinations |
| 11 | [Modified Binary Search](./11-modified-binary-search.md) | Search space reduction for non-obvious scenarios |
| 12 | [Top K Elements Pattern](./12-top-k-elements-pattern.md) | Heap-based selection and frequency counting |
| 13 | [K-Way Merge Pattern](./13-k-way-merge-pattern.md) | Merging multiple sorted sources efficiently |
| 14 | [Topological Sort Pattern](./14-topological-sort-pattern.md) | Dependency ordering and DAG processing |
| 15 | [Recognize Patterns Guide](./15-recognize-patterns.md) | How to identify which pattern to use |

## Learning Path

### Phase 1: Foundation Patterns (Week 1)
1. Two Pointers Pattern
2. Sliding Window Pattern
3. Fast Slow Pointers

### Phase 2: Interval and Sort Patterns (Week 2)
4. Merge Intervals Pattern
5. Cyclic Sort Pattern
6. In-Place Reversal Pattern

### Phase 3: Graph Traversal Patterns (Week 3)
7. BFS Pattern
8. DFS Pattern
9. Two Heaps Pattern

### Phase 4: Advanced Patterns (Week 4)
10. Subsets Pattern
11. Modified Binary Search
12. Top K Elements Pattern
13. K-Way Merge Pattern
14. Topological Sort Pattern
15. Pattern Recognition Guide

## Pattern Quick Reference

| Pattern | Time | Space | When to Use |
|---------|------|-------|-------------|
| Two Pointers | O(n) | O(1) | Sorted arrays, pair finding |
| Sliding Window | O(n) | O(k) | Contiguous subarray/substring |
| Fast Slow | O(n) | O(1) | Cycle detection, middle finding |
| Merge Intervals | O(n log n) | O(n) | Overlapping ranges |
| Cyclic Sort | O(n) | O(1) | Numbers 1 to n |
| In-Place Reversal | O(n) | O(1) | Linked list modifications |
| BFS | O(V+E) | O(V) | Level-order, shortest unweighted path |
| DFS | O(V+E) | O(V) | Path finding, exhaustive exploration |
| Two Heaps | O(n log n) | O(n) | Median, balanced partitions |
| Subsets | O(2^n) | O(2^n) | All combinations |
| Binary Search | O(log n) | O(1) | Sorted data, search space reduction |
| Top K | O(n log k) | O(k) | Largest/smallest k elements |
| K-Way Merge | O(n log k) | O(k) | Multiple sorted lists |
| Topological Sort | O(V+E) | O(V) | Dependencies, ordering |

## Related Categories

- [Arrays](../02-arrays/README.md) - Foundation for many patterns
- [Linked Lists](../05-linked-lists/README.md) - Fast-slow pointers, reversal
- [Trees](../08-trees/README.md) - BFS and DFS applications
- [Graphs](../10-graphs/README.md) - Advanced traversal patterns
- [Heaps](../09-heaps/README.md) - Top K, two heaps
- [Dynamic Programming](../13-dynamic-programming/README.md) - Optimization patterns
