# Queue Implementation

## Overview

Understanding how to implement a queue from scratch is essential for technical interviews. While Python's `collections.deque` handles most queue needs, knowing the underlying mechanics helps you adapt the data structure to specific requirements and demonstrates deep understanding to interviewers.

There are two primary approaches to implementing a queue: array-based and linked list-based. Each has trade-offs in terms of memory usage, cache performance, and operation complexity. Array-based queues are more cache-friendly but may waste space, while linked list queues use exactly the memory needed but have pointer overhead.

Interviewers often ask about implementation details to test understanding of dynamic arrays, amortized analysis, and memory management. Being able to discuss trade-offs between implementations shows strong computer science fundamentals.

## Time and Space Complexity

### Array-Based Implementation

| Operation | Simple Array | Circular Array |
|-----------|--------------|----------------|
| Enqueue | O(1)* | O(1)* |
| Dequeue | O(n) | O(1) |
| Peek | O(1) | O(1) |
| Space | O(n) | O(n) |

*Amortized O(1) with dynamic resizing

### Linked List Implementation

| Operation | Time | Space |
|-----------|------|-------|
| Enqueue | O(1) | O(1) |
| Dequeue | O(1) | O(1) |
| Peek | O(1) | O(1) |
| Per-element overhead | - | O(1) extra for pointer |

**Analysis:**
- Simple array dequeue is O(n) because elements must shift after removing front
- Circular array eliminates shifting with modulo arithmetic
- Linked list has no shifting but uses extra memory for node pointers

## Key Concepts

### Simple Array Queue (Inefficient Dequeue)

The naive approach uses an array where we add to the end and remove from the front. The problem: removing from front requires shifting all remaining elements.

```
[1, 2, 3, 4, 5]  dequeue() → shift all left → [2, 3, 4, 5, _]
```

### Circular Array Queue

Instead of shifting, we track front and rear indices that wrap around using modulo. When indices reach the end, they wrap to the beginning.

```
Indices: 0   1   2   3   4
        [3] [4] [_] [1] [2]
               rear front
After dequeue:
        [3] [4] [_] [_] [2]
               rear     front
```

### Linked List Queue

Each node contains data and a pointer to the next node. We maintain references to both head (front) and tail (rear) for O(1) operations on both ends.

```
Front (head)                Rear (tail)
    ↓                           ↓
   [1] → [2] → [3] → [4] → [5] → None
```

## Implementation

### Array-Based Queue (Simple)

```python
from typing import Any, List


class ArrayQueue:
    """
    Simple array-based queue implementation.

    WARNING: Dequeue is O(n) due to element shifting.
    Use CircularQueue or deque for better performance.
    """

    def __init__(self):
        """Initialize an empty queue."""
        self._items: List[Any] = []

    def enqueue(self, item: Any) -> None:
        """Add item to rear. Time: O(1) amortized."""
        self._items.append(item)

    def dequeue(self) -> Any:
        """
        Remove and return front item. Time: O(n) due to shifting.

        Raises:
            IndexError: If queue is empty
        """
        if self.is_empty():
            raise IndexError("Dequeue from empty queue")
        return self._items.pop(0)  # O(n) - shifts all elements

    def front(self) -> Any:
        """Return front item without removing. Time: O(1)."""
        if self.is_empty():
            raise IndexError("Front from empty queue")
        return self._items[0]

    def is_empty(self) -> bool:
        """Check if queue is empty. Time: O(1)."""
        return len(self._items) == 0

    def size(self) -> int:
        """Return number of items. Time: O(1)."""
        return len(self._items)
```

### Circular Array Queue

```python
from typing import Any, List, Optional


class CircularQueue:
    """
    Fixed-size circular queue with O(1) operations.

    Uses modulo arithmetic to wrap indices around the array,
    eliminating the need for element shifting.
    """

    def __init__(self, capacity: int):
        """
        Initialize queue with fixed capacity.

        Args:
            capacity: Maximum number of items
        """
        self._capacity = capacity
        self._items: List[Optional[Any]] = [None] * capacity
        self._front = 0
        self._rear = 0
        self._size = 0

    def enqueue(self, item: Any) -> bool:
        """
        Add item to rear.

        Returns:
            True if successful, False if queue is full

        Time: O(1)
        """
        if self.is_full():
            return False

        self._items[self._rear] = item
        self._rear = (self._rear + 1) % self._capacity
        self._size += 1
        return True

    def dequeue(self) -> Any:
        """
        Remove and return front item.

        Raises:
            IndexError: If queue is empty

        Time: O(1)
        """
        if self.is_empty():
            raise IndexError("Dequeue from empty queue")

        item = self._items[self._front]
        self._items[self._front] = None  # Help garbage collection
        self._front = (self._front + 1) % self._capacity
        self._size -= 1
        return item

    def front(self) -> Any:
        """Return front item without removing. Time: O(1)."""
        if self.is_empty():
            raise IndexError("Front from empty queue")
        return self._items[self._front]

    def rear(self) -> Any:
        """Return rear item without removing. Time: O(1)."""
        if self.is_empty():
            raise IndexError("Rear from empty queue")
        # Rear points to next empty slot, so go back one
        idx = (self._rear - 1 + self._capacity) % self._capacity
        return self._items[idx]

    def is_empty(self) -> bool:
        """Check if queue is empty. Time: O(1)."""
        return self._size == 0

    def is_full(self) -> bool:
        """Check if queue is full. Time: O(1)."""
        return self._size == self._capacity

    def size(self) -> int:
        """Return number of items. Time: O(1)."""
        return self._size
```

### Linked List Queue

```python
from typing import Any, Optional


class ListNode:
    """Node for linked list queue."""

    def __init__(self, val: Any):
        self.val = val
        self.next: Optional['ListNode'] = None


class LinkedListQueue:
    """
    Queue implementation using a singly linked list.

    Maintains head (front) and tail (rear) pointers for O(1) operations.
    Uses slightly more memory than array due to node pointers.
    """

    def __init__(self):
        """Initialize an empty queue."""
        self._head: Optional[ListNode] = None  # Front
        self._tail: Optional[ListNode] = None  # Rear
        self._size = 0

    def enqueue(self, item: Any) -> None:
        """
        Add item to rear.

        Time: O(1)
        """
        new_node = ListNode(item)

        if self._tail is None:
            # Queue was empty
            self._head = self._tail = new_node
        else:
            # Add after current tail
            self._tail.next = new_node
            self._tail = new_node

        self._size += 1

    def dequeue(self) -> Any:
        """
        Remove and return front item.

        Raises:
            IndexError: If queue is empty

        Time: O(1)
        """
        if self.is_empty():
            raise IndexError("Dequeue from empty queue")

        item = self._head.val
        self._head = self._head.next

        if self._head is None:
            # Queue became empty
            self._tail = None

        self._size -= 1
        return item

    def front(self) -> Any:
        """Return front item without removing. Time: O(1)."""
        if self.is_empty():
            raise IndexError("Front from empty queue")
        return self._head.val

    def is_empty(self) -> bool:
        """Check if queue is empty. Time: O(1)."""
        return self._head is None

    def size(self) -> int:
        """Return number of items. Time: O(1)."""
        return self._size
```

## Common Patterns

### Pattern 1: Dynamic Circular Queue
**When to use:** When you need O(1) operations but don't know the maximum size upfront

**Approach:**
1. Start with initial capacity
2. When full, create array with 2x capacity
3. Copy elements maintaining order (handle wrap-around)
4. Reset front to 0, rear to old size

**Example problems:** Design circular queue with resizing

### Pattern 2: Queue with Max/Min Tracking
**When to use:** When you need O(1) access to maximum or minimum element

**Approach:**
1. Maintain auxiliary deque for max/min
2. When enqueueing, remove smaller/larger elements from auxiliary
3. When dequeueing, remove from auxiliary if it's the front

**Example problems:** Sliding window maximum (see monotonic queue)

## Interview Tips

### Questions to Ask the Interviewer
- Is there a maximum capacity, or should it grow dynamically?
- Should I use built-in collections or implement from scratch?
- What should happen when operating on an empty queue?

### Common Mistakes to Avoid
- Forgetting to handle empty queue edge case
- Off-by-one errors in circular queue (wrap-around logic)
- Not updating tail reference when dequeueing last element in linked list

### Optimization Opportunities
- Use circular array instead of shifting for O(1) dequeue
- Pre-allocate capacity if maximum size is known
- For linked list, maintain tail pointer for O(1) enqueue

### What Interviewers Look For
- Understanding of trade-offs between implementations
- Correct handling of wrap-around in circular queues
- Clean, well-structured code with proper edge case handling

## Corner Cases

- **Empty queue:** All operations except enqueue should handle gracefully
- **Single element:** After dequeue, both front and rear need updating
- **Full circular queue:** Distinguish from empty (both have front == rear in naive implementation)
- **Resize during operations:** Maintain element order through wrap-around

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Implement Queue using Stacks | Easy | [LeetCode 232](https://leetcode.com/problems/implement-queue-using-stacks) | Alternative implementation |
| Design Circular Queue | Medium | [LeetCode 622](https://leetcode.com/problems/design-circular-queue) | Core circular queue |
| Design Circular Deque | Medium | [LeetCode 641](https://leetcode.com/problems/design-circular-deque) | Double-ended version |
| Design Front Middle Back Queue | Medium | [LeetCode 1670](https://leetcode.com/problems/design-front-middle-back-queue) | More complex queue |

### Recommended Practice Order
1. Start with "Design Circular Queue" to master wrap-around logic
2. Move to "Design Circular Deque" for double-ended operations
3. Try "Implement Queue using Stacks" for alternative thinking

## Related Topics

- [Queue Basics](./01-queue-basics.md) - Fundamental concepts
- [Circular Queue](./03-circular-queue.md) - Deep dive into circular implementation
- [Deque](./04-deque.md) - Double-ended queue operations
- [Stacks](../06-stacks/README.md) - LIFO alternative, used in queue-stack conversion
