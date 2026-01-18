# Heaps

Welcome to the Heaps section! Heaps are specialized tree-based data structures that satisfy the heap property. They are fundamental for priority queues, scheduling algorithms, and solving "top K" problems efficiently.

## What You'll Learn

- **Heap fundamentals** - Complete binary tree, heap property, array representation
- **Min and Max heaps** - Implementation, Python's heapq module
- **Core operations** - Insert, extract, heapify, peek
- **Build heap analysis** - Understanding O(n) time complexity
- **Interview patterns** - Top K elements, two heaps, K-way merge

## Prerequisites

- [Fundamentals](../01-fundamentals/README.md) - Big-O notation, recursion basics
- [Arrays](../02-arrays/README.md) - Heaps are stored as arrays
- [Trees](../08-trees/README.md) - Heaps are complete binary trees

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [Heap Basics](./01-heap-basics.md) | Complete binary tree, heap property | Nodes, parent/child indices, array representation |
| 02 | [Min Heap](./02-min-heap.md) | Min heap implementation and operations | Heapify up, heapify down, Python heapq |
| 03 | [Max Heap](./03-max-heap.md) | Max heap implementation | Negation trick, custom comparators |
| 04 | [Heap Operations](./04-heap-operations.md) | Insert, extract, peek, update | Maintaining heap property |
| 05 | [Heapify Analysis](./05-heapify-analysis.md) | Build heap in O(n) time | Sift-down vs sift-up, mathematical proof |
| 06 | [Top K Elements](./06-top-k-elements.md) | Top K largest, K closest points | Min heap for max, max heap for min |
| 07 | [Two Heaps Pattern](./07-two-heaps-pattern.md) | Median finder, sliding window median | Balancing two heaps, rebalancing |
| 08 | [K-Way Merge](./08-k-way-merge.md) | Merge K sorted lists/arrays | Heap with source tracking |

## Learning Path

```
┌─────────────────────────┐
│      Heap Basics        │  ← Start here: understand the structure
└───────────┬─────────────┘
            ↓
┌───────────────────────────────────────┐
│       Min Heap → Max Heap             │
│  (Core implementations)               │
└───────────────────┬───────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│         Heap Operations                  │
│  (Insert, Extract, Update, Peek)         │
└───────────────────┬─────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│         Heapify Analysis                 │
│  (Understand O(n) build heap)            │
└───────────────────┬─────────────────────┘
                    ↓
      ┌─────────────┼─────────────┐
      ↓             ↓             ↓
┌───────────┐ ┌───────────┐ ┌───────────┐
│ Top K     │ │ Two Heaps │ │ K-Way     │
│ Elements  │ │ Pattern   │ │ Merge     │
└───────────┘ └───────────┘ └───────────┘
```

## Why Heaps Matter

Heaps are crucial for interviews because:

1. **Priority Queues** - Foundation for task scheduling, Dijkstra's algorithm
2. **Top K Problems** - Very common interview pattern (20+ LeetCode problems)
3. **Streaming Data** - Process data in order of priority without full sort
4. **Two Heaps** - Elegant solution for median problems

## Quick Reference

### Python heapq Module

```python
import heapq

# Create a min heap
heap = []
heapq.heappush(heap, 3)
heapq.heappush(heap, 1)
heapq.heappush(heap, 2)

# Extract minimum
min_val = heapq.heappop(heap)  # Returns 1

# Peek at minimum (without removing)
peek = heap[0]  # Returns 2

# Build heap from list (O(n))
nums = [3, 1, 4, 1, 5, 9]
heapq.heapify(nums)

# Pop min and push new value in one operation
heapq.heapreplace(heap, 5)

# Push then pop (slightly more efficient than push + pop)
result = heapq.heappushpop(heap, 0)

# Get n largest/smallest
largest = heapq.nlargest(3, nums)
smallest = heapq.nsmallest(3, nums)
```

### Max Heap in Python (Negation Trick)

```python
import heapq

# For max heap, negate values
max_heap = []
heapq.heappush(max_heap, -3)  # Store as -3
heapq.heappush(max_heap, -1)
heapq.heappush(max_heap, -2)

# Extract maximum (negate back)
max_val = -heapq.heappop(max_heap)  # Returns 3
```

### Complexity Summary

| Operation | Time | Notes |
|-----------|------|-------|
| Push | O(log n) | Sift up from bottom |
| Pop | O(log n) | Sift down from top |
| Peek | O(1) | Access root |
| Build Heap | O(n) | Bottom-up heapify |
| Search | O(n) | No ordering for search |

## Common Patterns

1. **"Find K largest/smallest"** → Use min heap of size K (for largest) or max heap (for smallest)
2. **"Running median"** → Two heaps: max heap for lower half, min heap for upper half
3. **"Merge K sorted"** → Min heap with (value, source_index) tuples
4. **"Process in priority order"** → Standard priority queue operations
5. **"K closest points"** → Max heap of size K with distance as key

## Next Steps

After completing this section, you're ready to move on to:
- [Graphs](../10-graphs/README.md) - Heaps are used in Dijkstra's and Prim's algorithms
- [Sorting](../11-sorting/README.md) - Heap sort uses heap data structure
- [Advanced Data Structures](../19-advanced-data-structures/README.md) - Priority queues with additional features
