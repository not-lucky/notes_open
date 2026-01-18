# Queue Basics

## Overview

A queue is a linear data structure that follows the **First-In-First-Out (FIFO)** principle. The first element added to the queue is the first one to be removed, just like a line of people waiting for service. This contrasts with stacks, which follow Last-In-First-Out (LIFO).

Queues are used whenever you need to process items in the order they arrive. Common applications include task scheduling, print job management, handling requests in web servers, and breadth-first search algorithms. The FIFO property makes queues ideal for scenarios where fairness or ordering matters.

In technical interviews, queues appear frequently in BFS problems, sliding window questions, and system design discussions. Understanding the fundamental operations and when to apply queues is essential for solving graph traversal, tree level-order, and many simulation problems.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Enqueue (add to rear) | O(1)* | O(1) |
| Dequeue (remove from front) | O(1)** | O(1) |
| Peek/Front | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Size | O(1) | O(1) |

*Amortized O(1) for dynamic array implementation
**O(n) if using simple array with shifting; O(1) with circular array or linked list

**Analysis:**
- Using a linked list or circular array, all operations are truly O(1)
- Using a simple array with shifting on dequeue gives O(n) for dequeue
- Space complexity for storing n elements is O(n)

## Key Concepts

### FIFO (First-In-First-Out)

The defining property of a queue. Elements are added at the rear (back) and removed from the front. Think of it as a pipe where items enter from one end and exit from the other.

```
Enqueue: [1] → [1,2] → [1,2,3]
Dequeue: [1,2,3] → [2,3] → [3]
         Front removed first!
```

### Front and Rear Pointers

Queues maintain two position references:
- **Front**: Points to the element that will be dequeued next
- **Rear**: Points to where the next element will be enqueued

```
Front                  Rear
  ↓                     ↓
[ 1 | 2 | 3 | 4 | 5 |   ]
```

### Queue vs Stack

| Property | Queue | Stack |
|----------|-------|-------|
| Order | FIFO | LIFO |
| Add operation | Enqueue (rear) | Push (top) |
| Remove operation | Dequeue (front) | Pop (top) |
| Use case | BFS, scheduling | DFS, undo, recursion |

## Implementation

```python
from collections import deque
from typing import Any, Optional


class Queue:
    """
    Queue implementation using Python's deque for O(1) operations.

    A deque (double-ended queue) is used internally because it provides
    O(1) time complexity for both append and popleft operations.
    """

    def __init__(self):
        """Initialize an empty queue."""
        self._items: deque = deque()

    def enqueue(self, item: Any) -> None:
        """
        Add an item to the rear of the queue.

        Args:
            item: The item to add

        Time: O(1)
        """
        self._items.append(item)

    def dequeue(self) -> Any:
        """
        Remove and return the front item.

        Returns:
            The front item

        Raises:
            IndexError: If queue is empty

        Time: O(1)
        """
        if self.is_empty():
            raise IndexError("Dequeue from empty queue")
        return self._items.popleft()

    def front(self) -> Any:
        """
        Return the front item without removing it.

        Returns:
            The front item

        Raises:
            IndexError: If queue is empty

        Time: O(1)
        """
        if self.is_empty():
            raise IndexError("Front from empty queue")
        return self._items[0]

    def is_empty(self) -> bool:
        """Check if queue is empty. Time: O(1)"""
        return len(self._items) == 0

    def size(self) -> int:
        """Return number of items. Time: O(1)"""
        return len(self._items)

    def __len__(self) -> int:
        """Support len() function."""
        return self.size()

    def __repr__(self) -> str:
        """String representation for debugging."""
        return f"Queue({list(self._items)})"


# Example usage
if __name__ == "__main__":
    q = Queue()
    q.enqueue(1)
    q.enqueue(2)
    q.enqueue(3)
    print(q.dequeue())  # 1
    print(q.front())    # 2
    print(q.size())     # 2
```

### Using Python's Built-in Queue

```python
from collections import deque

# Using deque as a queue (most common in interviews)
queue = deque()
queue.append(1)      # enqueue
queue.append(2)
queue.append(3)
front = queue.popleft()  # dequeue - returns 1

# For thread-safe queues (less common in interviews)
from queue import Queue
q = Queue()
q.put(1)
q.get()  # blocks if empty
```

## Common Patterns

### Pattern 1: BFS Template
**When to use:** Graph traversal, shortest path in unweighted graph, level-order tree traversal

**Approach:**
1. Initialize queue with starting node(s)
2. While queue is not empty, dequeue front
3. Process the node, enqueue unvisited neighbors
4. Track visited nodes to avoid cycles

**Example problems:** Binary tree level order, number of islands, word ladder

### Pattern 2: Level-by-Level Processing
**When to use:** When you need to process nodes level by level, track depth, or find minimum steps

**Approach:**
1. Use a loop to process all nodes at current level
2. Record level size before processing: `level_size = len(queue)`
3. Process exactly `level_size` nodes, enqueueing children
4. Increment level counter after each level

**Example problems:** Binary tree zigzag traversal, minimum depth of binary tree

### Pattern 3: Multi-Source BFS
**When to use:** When you have multiple starting points (e.g., rotting oranges, walls and gates)

**Approach:**
1. Enqueue all sources initially
2. Run BFS from all sources simultaneously
3. Track distance/time from nearest source

**Example problems:** Rotting oranges, 01 matrix, shortest bridge

## Interview Tips

### Questions to Ask the Interviewer
- Is the input size bounded? (affects whether to use fixed-size queue)
- Can I use built-in collections like `deque`?
- Do I need to track the level/distance during BFS?

### Common Mistakes to Avoid
- Using `list.pop(0)` which is O(n) - use `deque.popleft()` instead
- Forgetting to mark nodes as visited before enqueueing (causes duplicates)
- Not handling empty queue before dequeue

### Optimization Opportunities
- Use `collections.deque` for O(1) operations on both ends
- For BFS, mark visited when enqueueing, not when dequeueing
- Consider bidirectional BFS for source-to-target problems

### What Interviewers Look For
- Understanding of FIFO principle and when to apply it
- Ability to implement BFS correctly without off-by-one errors
- Proper handling of edge cases (empty queue, single element)

## Corner Cases

- **Empty queue:** Dequeue/peek operations should raise exception or return sentinel
- **Single element:** After one dequeue, queue becomes empty
- **All same elements:** Queue should maintain order regardless of duplicates
- **Large input:** Consider memory limits; BFS on dense graph can use O(V) space

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Implement Queue using Stacks | Easy | [LeetCode 232](https://leetcode.com/problems/implement-queue-using-stacks) | Understand amortized O(1) |
| Number of Recent Calls | Easy | [LeetCode 933](https://leetcode.com/problems/number-of-recent-calls) | Sliding window with queue |
| Moving Average from Data Stream | Easy | [LeetCode 346](https://leetcode.com/problems/moving-average-from-data-stream) | Fixed-size queue |
| Binary Tree Level Order Traversal | Medium | [LeetCode 102](https://leetcode.com/problems/binary-tree-level-order-traversal) | BFS template |
| Rotting Oranges | Medium | [LeetCode 994](https://leetcode.com/problems/rotting-oranges) | Multi-source BFS |

### Recommended Practice Order
1. Start with "Number of Recent Calls" to understand basic queue operations
2. Move to "Binary Tree Level Order Traversal" to apply BFS pattern
3. Challenge yourself with "Rotting Oranges" for multi-source BFS

## Related Topics

- [Queue Implementation](./02-queue-implementation.md) - Build a queue from scratch
- [BFS with Queues](./08-bfs-with-queues.md) - Detailed BFS patterns
- [Stacks](../06-stacks/README.md) - Contrasting LIFO data structure
- [Trees](../08-trees/README.md) - Level-order traversal applications
- [Graphs](../10-graphs/README.md) - BFS for shortest paths
