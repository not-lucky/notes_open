# Queues

Welcome to the Queues section! Queues are a fundamental data structure that follow the First-In-First-Out (FIFO) principle. They are essential for solving problems involving level-order traversal, BFS, task scheduling, and many other algorithmic patterns.

## What You'll Learn

- **Queue fundamentals** - FIFO principle, enqueue/dequeue operations
- **Implementation strategies** - Array-based vs linked list implementations
- **Circular queues** - Fixed-size circular buffers with wrap-around logic
- **Deque (Double-ended queue)** - Operations from both ends, sliding window patterns
- **Priority queues** - Introduction to heap-backed priority queues
- **Monotonic queues** - Efficient sliding window maximum/minimum
- **Advanced techniques** - Queue using stacks, BFS applications

## Prerequisites

- [Fundamentals](../01-fundamentals/README.md) - Understanding of Big-O notation and recursion
- [Arrays](../02-arrays/README.md) - Basic array operations
- [Linked Lists](../05-linked-lists/README.md) - For linked list-based implementation
- [Stacks](../06-stacks/README.md) - Understanding LIFO for queue-stack conversion

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [Queue Basics](./01-queue-basics.md) | FIFO principle, enqueue/dequeue operations | FIFO, front/rear pointers, when to use |
| 02 | [Queue Implementation](./02-queue-implementation.md) | Array-based vs linked list implementations | Class design, dynamic arrays, efficiency |
| 03 | [Circular Queue](./03-circular-queue.md) | Fixed-size circular buffer with wrap-around | Modulo arithmetic, full vs empty detection |
| 04 | [Deque](./04-deque.md) | Double-ended queue operations | addFirst/addLast, sliding window max |
| 05 | [Priority Queue Intro](./05-priority-queue-intro.md) | Concept and interface (detailed in heaps) | Priority ordering, heap backing, applications |
| 06 | [Monotonic Queue](./06-monotonic-queue.md) | Sliding window max/min patterns | Deque-based, O(n) sliding window |
| 07 | [Queue Using Stacks](./07-queue-using-stacks.md) | Implement queue with two stacks | Amortized analysis, push/pop stacks |
| 08 | [BFS with Queues](./08-bfs-with-queues.md) | Level-order traversal, shortest path | Graph BFS, tree levels, distance tracking |

## Learning Path

```
┌─────────────────────────┐
│      Queue Basics       │  ← Start here: understand FIFO principle
└───────────┬─────────────┘
            ↓
┌─────────────────────────────┐
│    Queue Implementation     │  ← Build one to truly understand
└───────────┬─────────────────┘
            ↓
      ┌─────┴─────┐
      ↓           ↓
┌───────────────┐ ┌─────────────────┐
│   Circular    │ │      Deque      │  ← Two fundamental variations
│    Queue      │ │                 │
└───────┬───────┘ └────────┬────────┘
        └──────┬───────────┘
               ↓
┌─────────────────────────────┐
│    Priority Queue Intro     │  ← Bridge to heaps
└───────────┬─────────────────┘
            ↓
      ┌─────┴─────┐
      ↓           ↓
┌───────────────┐ ┌─────────────────┐
│   Monotonic   │ │  Queue Using    │  ← Advanced patterns
│    Queue      │ │    Stacks       │
└───────┬───────┘ └────────┬────────┘
        └──────┬───────────┘
               ↓
┌─────────────────────────┐
│    BFS with Queues      │  ← Core application
└─────────────────────────┘
```

## Why Queues Matter

Queues are crucial for interviews because:

1. **BFS Foundation** - Breadth-first search uses queues; essential for shortest path problems
2. **Level-Order Processing** - Tree level-order traversal, graph exploration by distance
3. **Task Scheduling** - Round-robin, job queues, OS scheduling algorithms
4. **Sliding Window** - Monotonic queues enable O(n) sliding window max/min

## Quick Reference

| Operation | Time | Space |
|-----------|------|-------|
| Enqueue | O(1)* | O(1) |
| Dequeue | O(1) | O(1) |
| Front/Peek | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Size | O(1) | O(1) |

*Amortized O(1) for dynamic array implementation; O(1) for linked list

## Common Patterns

1. **"Level-by-level processing"** → Queue for BFS
2. **"Shortest path in unweighted graph"** → BFS with queue
3. **"Sliding window maximum"** → Monotonic deque
4. **"Process in arrival order"** → Queue (FIFO)
5. **"Implement queue without queue"** → Two stacks

## Next Steps

After completing this section, you're ready to move on to:
- [Trees](../08-trees/README.md) - Level-order traversal uses queues
- [Heaps](../09-heaps/README.md) - Priority queue implementation details
- [Graphs](../10-graphs/README.md) - BFS traversal and shortest paths
