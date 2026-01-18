# Circular Queue

## Overview

A circular queue (also called a ring buffer) is a linear data structure that uses a fixed-size array in a circular manner. When the rear reaches the end of the array, it wraps around to the beginning if there's available space. This eliminates the inefficiency of shifting elements that plagues simple array-based queues.

The circular queue is widely used in scenarios requiring fixed-size buffers: CPU scheduling, memory management, traffic systems, and streaming data buffers. The wrap-around logic using modulo arithmetic is a classic technique that appears in many algorithms and data structures.

In interviews, circular queues test your understanding of modulo arithmetic, index manipulation, and handling the "full vs empty" ambiguity. The LeetCode "Design Circular Queue" problem is a direct test of these concepts and appears frequently in interviews.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Enqueue | O(1) | O(1) |
| Dequeue | O(1) | O(1) |
| Front | O(1) | O(1) |
| Rear | O(1) | O(1) |
| isEmpty/isFull | O(1) | O(1) |
| Overall space | - | O(k) where k is capacity |

**Analysis:**
- All operations are O(1) because we only manipulate indices
- No element shifting is needed; indices wrap using modulo
- Fixed space allocation of k elements regardless of current size

## Key Concepts

### Wrap-Around with Modulo

The key insight is using modulo to wrap indices:

```python
next_index = (current_index + 1) % capacity
```

This ensures indices cycle: 0 → 1 → 2 → ... → k-1 → 0 → 1 → ...

```
Capacity = 5
Index:     0   1   2   3   4   (wraps to 0)
          [A] [B] [C] [ ] [ ]
           ↑           ↑
         front       rear

After 2 dequeues and 2 enqueues:
          [ ] [ ] [C] [D] [E]
                   ↑       ↑
                 front   rear (next enqueue wraps to index 0)
```

### Full vs Empty Detection

The tricky part: when `front == rear`, is the queue full or empty? Two solutions:

**Solution 1: Maintain Size Counter**
```python
self._size  # Track element count separately
is_empty = (self._size == 0)
is_full = (self._size == self._capacity)
```

**Solution 2: Waste One Slot**
```python
# Queue is empty when front == rear
# Queue is full when (rear + 1) % capacity == front
# This wastes one slot but avoids size variable
```

### Movement Direction

Standard convention:
- **Rear** points to the next empty slot (where to insert)
- **Front** points to the first element (where to remove)
- Some implementations have rear point to last element instead

## Implementation

```python
from typing import Any, List, Optional


class MyCircularQueue:
    """
    Fixed-size circular queue implementation.

    LeetCode 622: Design Circular Queue

    Uses modulo arithmetic for O(1) operations without element shifting.
    Maintains a size counter to distinguish full from empty.
    """

    def __init__(self, k: int):
        """
        Initialize queue with capacity k.

        Args:
            k: Maximum number of elements
        """
        self._capacity = k
        self._queue: List[Optional[Any]] = [None] * k
        self._front = 0
        self._rear = 0
        self._size = 0

    def enQueue(self, value: int) -> bool:
        """
        Insert element at rear.

        Args:
            value: Element to insert

        Returns:
            True if successful, False if queue is full

        Time: O(1)
        """
        if self.isFull():
            return False

        self._queue[self._rear] = value
        self._rear = (self._rear + 1) % self._capacity
        self._size += 1
        return True

    def deQueue(self) -> bool:
        """
        Delete element from front.

        Returns:
            True if successful, False if queue is empty

        Time: O(1)
        """
        if self.isEmpty():
            return False

        self._queue[self._front] = None  # Optional: clear reference
        self._front = (self._front + 1) % self._capacity
        self._size -= 1
        return True

    def Front(self) -> int:
        """
        Get front element.

        Returns:
            Front element, or -1 if queue is empty

        Time: O(1)
        """
        if self.isEmpty():
            return -1
        return self._queue[self._front]

    def Rear(self) -> int:
        """
        Get rear element.

        Returns:
            Rear element, or -1 if queue is empty

        Time: O(1)
        """
        if self.isEmpty():
            return -1
        # Rear points to next empty slot, go back one position
        idx = (self._rear - 1 + self._capacity) % self._capacity
        return self._queue[idx]

    def isEmpty(self) -> bool:
        """Check if queue is empty. Time: O(1)."""
        return self._size == 0

    def isFull(self) -> bool:
        """Check if queue is full. Time: O(1)."""
        return self._size == self._capacity


# Example usage demonstrating wrap-around
if __name__ == "__main__":
    cq = MyCircularQueue(3)

    print(cq.enQueue(1))  # True: [1, _, _]
    print(cq.enQueue(2))  # True: [1, 2, _]
    print(cq.enQueue(3))  # True: [1, 2, 3]
    print(cq.enQueue(4))  # False: full

    print(cq.Rear())      # 3
    print(cq.isFull())    # True

    print(cq.deQueue())   # True: [_, 2, 3], front moved
    print(cq.enQueue(4))  # True: [4, 2, 3], rear wrapped to index 0

    print(cq.Rear())      # 4
    print(cq.Front())     # 2
```

### Alternative: Waste One Slot

```python
class CircularQueueNoSize:
    """
    Circular queue without explicit size counter.
    Wastes one slot to distinguish full from empty.
    """

    def __init__(self, k: int):
        # Allocate k+1 slots, use k for elements
        self._capacity = k + 1
        self._queue = [None] * self._capacity
        self._front = 0
        self._rear = 0

    def enQueue(self, value: int) -> bool:
        if self.isFull():
            return False
        self._queue[self._rear] = value
        self._rear = (self._rear + 1) % self._capacity
        return True

    def deQueue(self) -> bool:
        if self.isEmpty():
            return False
        self._front = (self._front + 1) % self._capacity
        return True

    def isEmpty(self) -> bool:
        # Empty when front equals rear
        return self._front == self._rear

    def isFull(self) -> bool:
        # Full when rear is one behind front (with wrap)
        return (self._rear + 1) % self._capacity == self._front
```

## Common Patterns

### Pattern 1: Stream Buffer
**When to use:** Processing streaming data with fixed buffer size

**Approach:**
1. Use circular queue as buffer
2. When full, either block, drop new data, or overwrite oldest
3. Producer enqueues, consumer dequeues

**Example problems:** Data stream as disjoint intervals, moving average

### Pattern 2: Round-Robin Scheduling
**When to use:** Fair scheduling where each item gets equal time slice

**Approach:**
1. Enqueue all tasks
2. Dequeue task, process for time quantum
3. If task not complete, enqueue back
4. Repeat until all complete

**Example problems:** Task scheduler, round-robin tournament

### Pattern 3: Sliding Window Fixed Size
**When to use:** Maintaining last k elements

**Approach:**
1. Use circular queue of size k
2. When full, dequeue before enqueue
3. Always maintains exactly k most recent elements

**Example problems:** Moving average, recent calls counter

## Interview Tips

### Questions to Ask the Interviewer
- Should I handle negative capacity (invalid input)?
- What should Front/Rear return for empty queue (-1 or exception)?
- Is thread safety required?

### Common Mistakes to Avoid
- Forgetting to add capacity when computing `(rear - 1 + capacity) % capacity`
- Off-by-one: confusing "next slot to fill" vs "last filled slot" for rear
- Not handling the wrap-around case in mental tracing

### Optimization Opportunities
- Use bitwise AND instead of modulo when capacity is power of 2: `idx & (capacity - 1)`
- Avoid redundant size checks when isEmpty/isFull already verified

### What Interviewers Look For
- Correct modulo wrap-around logic
- Clear distinction between full and empty states
- Clean index management without off-by-one errors

## Corner Cases

- **Capacity 1:** Queue alternates between full and empty
- **Enqueue when full:** Must return False, not overwrite
- **Dequeue when empty:** Must return False/raise exception
- **Rear() after wrap:** `(rear - 1 + capacity) % capacity` handles negative wrap
- **Multiple wraps:** After many operations, indices may have wrapped multiple times

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Design Circular Queue | Medium | [LeetCode 622](https://leetcode.com/problems/design-circular-queue) | Core implementation |
| Design Circular Deque | Medium | [LeetCode 641](https://leetcode.com/problems/design-circular-deque) | Add ops on both ends |
| Moving Average from Data Stream | Easy | [LeetCode 346](https://leetcode.com/problems/moving-average-from-data-stream) | Fixed window application |
| Number of Recent Calls | Easy | [LeetCode 933](https://leetcode.com/problems/number-of-recent-calls) | Time-based sliding window |

### Recommended Practice Order
1. Start with "Design Circular Queue" - the classic problem
2. Move to "Design Circular Deque" - extend to both ends
3. Apply concepts in "Moving Average from Data Stream"

## Related Topics

- [Queue Basics](./01-queue-basics.md) - FIFO fundamentals
- [Queue Implementation](./02-queue-implementation.md) - Comparison of implementations
- [Deque](./04-deque.md) - Double-ended circular queue
- [Sliding Window](../02-arrays/04-sliding-window.md) - Related pattern using fixed windows
