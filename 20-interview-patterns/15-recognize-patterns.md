# Recognize Patterns Guide

## Overview

This guide helps you quickly identify which algorithmic pattern to apply when facing a new problem. Pattern recognition is the most valuable skill for technical interviews - it transforms unfamiliar problems into known templates.

The key is to look for signals in the problem statement: keywords, constraints, data structures mentioned, and the type of answer required. With practice, you'll instinctively map problems to their underlying patterns.

## Pattern Recognition Flowchart

```
START: Read the problem
  │
  ├─ Is it about arrays/strings?
  │     ├─ Sorted array + pairs? → Two Pointers
  │     ├─ Subarray/substring + contiguous? → Sliding Window
  │     ├─ Numbers 1 to n? → Cyclic Sort
  │     └─ Need to search? → Binary Search
  │
  ├─ Is it about linked lists?
  │     ├─ Cycle detection? → Fast/Slow Pointers
  │     ├─ Reversal needed? → In-Place Reversal
  │     └─ Multiple sorted lists? → K-Way Merge
  │
  ├─ Is it about trees/graphs?
  │     ├─ Level-by-level? → BFS
  │     ├─ Explore all paths? → DFS
  │     ├─ Dependencies/ordering? → Topological Sort
  │     └─ Shortest path?
  │           ├─ Unweighted? → BFS
  │           └─ Weighted? → Dijkstra/Bellman-Ford
  │
  ├─ Is it about finding K elements?
  │     ├─ K largest/smallest? → Top K (Heap)
  │     ├─ Median/partition? → Two Heaps
  │     └─ K sorted sources? → K-Way Merge
  │
  ├─ Is it about intervals?
  │     └─ Overlapping ranges? → Merge Intervals
  │
  └─ Is it about generating combinations?
        └─ All subsets/permutations? → Subsets/Backtracking
```

## Signal Words and Keywords

### Two Pointers
- "Sorted array" + "find pair/triplet"
- "Remove duplicates in-place"
- "Container with most water"
- "Two arrays" + "merge/compare"

### Sliding Window
- "Substring" or "subarray"
- "Contiguous"
- "Maximum/minimum length"
- "K distinct elements"
- "Window of size k"

### Fast/Slow Pointers
- "Cycle in linked list"
- "Middle of linked list"
- "Happy number"
- "Floyd's algorithm"

### Merge Intervals
- "Intervals" or "ranges"
- "Overlapping"
- "Meeting rooms"
- "Schedule"

### Cyclic Sort
- "Numbers from 1 to n"
- "Find missing number"
- "Find duplicate"
- "Array of length n"

### In-Place Reversal
- "Reverse linked list"
- "Reverse in groups"
- "Rotate array/list"

### BFS
- "Level order"
- "Shortest path" (unweighted)
- "Minimum steps"
- "Nearest"

### DFS
- "All paths"
- "Explore all possibilities"
- "Connected components"
- "Tree properties" (depth, diameter)

### Two Heaps
- "Median" + "stream"
- "Balance" + "partition"
- "Running median"

### Subsets/Backtracking
- "All subsets"
- "All permutations"
- "All combinations"
- "Generate all"

### Modified Binary Search
- "Sorted" + "find"
- "Rotated sorted array"
- "Peak element"
- "Search space reduction"

### Top K Elements
- "K largest/smallest"
- "K most frequent"
- "K closest"
- "Top K"

### K-Way Merge
- "K sorted lists/arrays"
- "Merge sorted"
- "Kth smallest from multiple sources"

### Topological Sort
- "Dependencies"
- "Prerequisites"
- "Course schedule"
- "Build order"
- "DAG" (Directed Acyclic Graph)

## Pattern Selection by Problem Type

### Finding Elements
| Condition | Pattern |
|-----------|---------|
| Find pair with sum in sorted array | Two Pointers |
| Find in rotated sorted array | Modified Binary Search |
| Find kth largest | Top K (Heap) |
| Find median in stream | Two Heaps |
| Find missing in 1 to n | Cyclic Sort |

### Optimization Problems
| Condition | Pattern |
|-----------|---------|
| Maximum subarray sum | Sliding Window |
| Minimum steps in graph | BFS |
| Minimum rooms for meetings | Merge Intervals |
| Minimum eating speed | Binary Search on Answer |

### Counting Problems
| Condition | Pattern |
|-----------|---------|
| Count islands | DFS/BFS |
| Count substrings with k distinct | Sliding Window |
| Count valid orderings | Topological Sort |
| Count subsets | Subsets Pattern |

### Ordering Problems
| Condition | Pattern |
|-----------|---------|
| Sort with dependencies | Topological Sort |
| Merge sorted lists | K-Way Merge |
| Level-order tree traversal | BFS |
| Pre/In/Post order traversal | DFS |

## Decision Trees by Data Structure

### Arrays
```
Array problem?
├─ Sorted?
│   ├─ Find element → Binary Search
│   ├─ Find pair → Two Pointers
│   └─ Rotated → Modified Binary Search
├─ Unsorted?
│   ├─ Subarray property → Sliding Window
│   ├─ Numbers 1-n → Cyclic Sort
│   └─ K elements → Top K Heap
└─ Intervals?
    └─ Merge Intervals
```

### Strings
```
String problem?
├─ Substring → Sliding Window
├─ Anagram/Permutation → Sliding Window + Hashmap
├─ All permutations → Backtracking
└─ Pattern matching → KMP/Rabin-Karp
```

### Linked Lists
```
Linked list problem?
├─ Cycle → Fast/Slow Pointers
├─ Middle → Fast/Slow Pointers
├─ Reverse → In-Place Reversal
├─ Merge k lists → K-Way Merge
└─ Nth from end → Two Pointers
```

### Trees
```
Tree problem?
├─ Level-order → BFS
├─ Path sum/count → DFS
├─ Depth/Height → DFS
├─ Serialize → BFS or DFS
└─ LCA → DFS
```

### Graphs
```
Graph problem?
├─ Shortest path?
│   ├─ Unweighted → BFS
│   └─ Weighted → Dijkstra
├─ All paths → DFS
├─ Connected components → DFS/BFS
├─ Cycle detection → DFS
└─ Dependencies → Topological Sort
```

## Complexity Hints

Sometimes the expected complexity hints at the pattern:

| Expected Time | Likely Pattern |
|---------------|----------------|
| O(n) | Two Pointers, Sliding Window, Cyclic Sort |
| O(n log n) | Sorting, Heap, Merge Intervals |
| O(log n) | Binary Search |
| O(n log k) | Top K Heap, K-Way Merge |
| O(2^n) | Subsets, Backtracking |
| O(n!) | Permutations |
| O(V + E) | BFS, DFS, Topological Sort |

## Common Pattern Combinations

Many problems combine multiple patterns:

1. **Two Pointers + Binary Search:** 3Sum uses sorting + two pointers
2. **DFS + Backtracking:** Path finding with constraints
3. **BFS + Topological Sort:** Parallel course scheduling
4. **Sliding Window + Hashmap:** Longest substring with k distinct
5. **Binary Search + Greedy:** Minimum eating speed
6. **Heap + Greedy:** Task scheduling
7. **DFS + Memoization:** Tree DP problems

## Practice Strategy

### Week 1-2: Foundation Patterns
- Two Pointers (5 problems)
- Sliding Window (5 problems)
- Binary Search (5 problems)

### Week 3-4: Linked List Patterns
- Fast/Slow Pointers (3 problems)
- In-Place Reversal (3 problems)
- K-Way Merge (3 problems)

### Week 5-6: Tree and Graph Patterns
- BFS (5 problems)
- DFS (5 problems)
- Topological Sort (3 problems)

### Week 7-8: Advanced Patterns
- Two Heaps (3 problems)
- Top K (3 problems)
- Subsets/Backtracking (5 problems)

## Quick Reference Card

```
┌────────────────────────────────────────────────────────┐
│                 PATTERN CHEAT SHEET                    │
├────────────────────────────────────────────────────────┤
│ Sorted array + pairs → TWO POINTERS                    │
│ Subarray + contiguous → SLIDING WINDOW                 │
│ Numbers 1-n → CYCLIC SORT                              │
│ Sorted + find → BINARY SEARCH                          │
│ Linked list + cycle → FAST/SLOW POINTERS               │
│ Linked list + reverse → IN-PLACE REVERSAL              │
│ K sorted sources → K-WAY MERGE                         │
│ Overlapping ranges → MERGE INTERVALS                   │
│ Level-by-level → BFS                                   │
│ All paths/subtree → DFS                                │
│ Dependencies → TOPOLOGICAL SORT                        │
│ K largest/frequent → TOP K HEAP                        │
│ Median/partition → TWO HEAPS                           │
│ All subsets/perms → BACKTRACKING                       │
└────────────────────────────────────────────────────────┘
```

## Related Topics

- [Two Pointers Pattern](./01-two-pointers-pattern.md)
- [Sliding Window Pattern](./02-sliding-window-pattern.md)
- [Fast Slow Pointers](./03-fast-slow-pointers.md)
- [Merge Intervals Pattern](./04-merge-intervals-pattern.md)
- [Cyclic Sort Pattern](./05-cyclic-sort-pattern.md)
- [In-Place Reversal Pattern](./06-in-place-reversal.md)
- [BFS Pattern](./07-bfs-pattern.md)
- [DFS Pattern](./08-dfs-pattern.md)
- [Two Heaps Pattern](./09-two-heaps-pattern.md)
- [Subsets Pattern](./10-subsets-pattern.md)
- [Modified Binary Search](./11-modified-binary-search.md)
- [Top K Elements Pattern](./12-top-k-elements-pattern.md)
- [K-Way Merge Pattern](./13-k-way-merge-pattern.md)
- [Topological Sort Pattern](./14-topological-sort-pattern.md)
