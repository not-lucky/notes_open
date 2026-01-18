# Deque (Double-Ended Queue)

## Overview

A deque (pronounced "deck") is a double-ended queue that allows insertion and deletion at both the front and rear ends. It combines the capabilities of both stacks and queues, making it extremely versatile. Python's `collections.deque` is the standard implementation and is optimized for O(1) operations on both ends.

Deques are essential for problems requiring access to both ends of a sequence, particularly the sliding window maximum problem. They're also the backbone of monotonic queue implementations. The ability to efficiently add and remove from both ends makes deques ideal for algorithms that need to maintain a window of elements.

In interviews, deques appear in sliding window problems, BFS with level tracking, and any scenario where you need efficient operations on both ends. Understanding when to use a deque vs a regular queue or stack is a common point of evaluation.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| append (add to right) | O(1) | O(1) |
| appendleft (add to left) | O(1) | O(1) |
| pop (remove from right) | O(1) | O(1) |
| popleft (remove from left) | O(1) | O(1) |
| Access by index | O(n) | O(1) |
| Overall space | - | O(n) |

**Analysis:**
- All end operations are O(1) due to doubly-linked list implementation
- Random access is O(n) unlike arrays - avoid indexing in tight loops
- Python's `deque` uses a block-based doubly-linked list for memory efficiency

## Key Concepts

### Operations at Both Ends

```python
from collections import deque

d = deque([2, 3, 4])

# Add to ends
d.append(5)      # Right: [2, 3, 4, 5]
d.appendleft(1)  # Left:  [1, 2, 3, 4, 5]

# Remove from ends
d.pop()          # Right: returns 5, deque is [1, 2, 3, 4]
d.popleft()      # Left:  returns 1, deque is [2, 3, 4]
```

### Deque vs List

| Operation | deque | list |
|-----------|-------|------|
| Append right | O(1) | O(1) amortized |
| Append left | O(1) | O(n) |
| Pop right | O(1) | O(1) |
| Pop left | O(1) | O(n) |
| Index access | O(n) | O(1) |

**Key insight:** Use `deque` when you need efficient operations on both ends. Use `list` when you need random access.

### Maxlen for Bounded Deques

Python's `deque` supports a maximum length:

```python
d = deque(maxlen=3)
d.append(1)  # [1]
d.append(2)  # [1, 2]
d.append(3)  # [1, 2, 3]
d.append(4)  # [2, 3, 4] - oldest element automatically removed!
```

This is perfect for maintaining a fixed-size sliding window.

## Implementation

### Using Python's collections.deque

```python
from collections import deque
from typing import List


def sliding_window_max_deque(nums: List[int], k: int) -> List[int]:
    """
    Find maximum in each sliding window of size k.

    Uses deque to maintain indices of useful elements.
    Elements in deque are in decreasing order of their values.

    Args:
        nums: Input array
        k: Window size

    Returns:
        List of maximums for each window position

    Time: O(n) - each element is added and removed at most once
    Space: O(k) - deque stores at most k indices

    Example:
        >>> sliding_window_max_deque([1,3,-1,-3,5,3,6,7], 3)
        [3, 3, 5, 5, 6, 7]
    """
    if not nums or k <= 0:
        return []

    result = []
    dq = deque()  # Stores indices, not values

    for i, num in enumerate(nums):
        # Remove indices outside current window
        while dq and dq[0] <= i - k:
            dq.popleft()

        # Remove indices of smaller elements (they can never be max)
        while dq and nums[dq[-1]] < num:
            dq.pop()

        # Add current index
        dq.append(i)

        # Add to result once we have a complete window
        if i >= k - 1:
            result.append(nums[dq[0]])

    return result
```

### Circular Deque Implementation

```python
from typing import Any, List, Optional


class MyCircularDeque:
    """
    LeetCode 641: Design Circular Deque

    Double-ended circular queue with O(1) operations on both ends.
    """

    def __init__(self, k: int):
        """Initialize deque with capacity k."""
        self._capacity = k
        self._data: List[Optional[Any]] = [None] * k
        self._front = 0
        self._rear = 0
        self._size = 0

    def insertFront(self, value: int) -> bool:
        """Insert at front. Time: O(1)."""
        if self.isFull():
            return False

        # Move front back one position (with wrap)
        self._front = (self._front - 1 + self._capacity) % self._capacity
        self._data[self._front] = value
        self._size += 1
        return True

    def insertLast(self, value: int) -> bool:
        """Insert at rear. Time: O(1)."""
        if self.isFull():
            return False

        self._data[self._rear] = value
        self._rear = (self._rear + 1) % self._capacity
        self._size += 1
        return True

    def deleteFront(self) -> bool:
        """Delete from front. Time: O(1)."""
        if self.isEmpty():
            return False

        self._data[self._front] = None
        self._front = (self._front + 1) % self._capacity
        self._size -= 1
        return True

    def deleteLast(self) -> bool:
        """Delete from rear. Time: O(1)."""
        if self.isEmpty():
            return False

        self._rear = (self._rear - 1 + self._capacity) % self._capacity
        self._data[self._rear] = None
        self._size -= 1
        return True

    def getFront(self) -> int:
        """Get front element. Returns -1 if empty."""
        if self.isEmpty():
            return -1
        return self._data[self._front]

    def getRear(self) -> int:
        """Get rear element. Returns -1 if empty."""
        if self.isEmpty():
            return -1
        idx = (self._rear - 1 + self._capacity) % self._capacity
        return self._data[idx]

    def isEmpty(self) -> bool:
        """Check if deque is empty."""
        return self._size == 0

    def isFull(self) -> bool:
        """Check if deque is full."""
        return self._size == self._capacity
```

### Deque as Stack and Queue

```python
from collections import deque

# Using deque as a STACK (LIFO)
stack = deque()
stack.append(1)    # push
stack.append(2)
stack.append(3)
stack.pop()        # pop - returns 3

# Using deque as a QUEUE (FIFO)
queue = deque()
queue.append(1)    # enqueue
queue.append(2)
queue.append(3)
queue.popleft()    # dequeue - returns 1
```

## Common Patterns

### Pattern 1: Sliding Window Maximum/Minimum
**When to use:** Find max/min in each position of a sliding window in O(n) total

**Approach:**
1. Use deque to store indices in decreasing (for max) or increasing (for min) order of values
2. Remove out-of-window indices from front
3. Remove smaller (for max) elements from back before adding new element
4. Front of deque is always the max/min

**Example problems:** Sliding Window Maximum, Shortest Subarray with Sum at Least K

### Pattern 2: Constrained Subsequence
**When to use:** DP where you need max/min of last k states efficiently

**Approach:**
1. Use monotonic deque to track optimal previous states
2. Each state transition queries deque front
3. Update deque with current state value

**Example problems:** Constrained Subsequence Sum, Jump Game VI

### Pattern 3: Palindrome Check
**When to use:** Check if sequence is palindrome with modifications

**Approach:**
1. Add all elements to deque
2. Compare and remove from both ends
3. O(n) time, O(n) space

**Example problems:** Valid Palindrome variants

## Interview Tips

### Questions to Ask the Interviewer
- Can I use Python's `collections.deque`?
- Is the window size always valid (1 <= k <= n)?
- For sliding window, what if k > array length?

### Common Mistakes to Avoid
- Using `list.insert(0, x)` instead of `deque.appendleft(x)` - O(n) vs O(1)
- Indexing into deque frequently - deque[i] is O(n)
- Forgetting to remove out-of-window elements in sliding window problems

### Optimization Opportunities
- Use `deque(maxlen=k)` for automatic size limiting
- Store indices instead of values for sliding window (need to check bounds)
- Use `extend`/`extendleft` for batch operations

### What Interviewers Look For
- Understanding when deque is better than list
- Correct implementation of monotonic deque pattern
- Proper handling of edge cases (empty, single element, k=1)

## Corner Cases

- **Empty input:** Return empty result
- **k = 1:** Each element is its own window max/min
- **k = n:** Single window covering entire array
- **All same elements:** Deque may contain all indices
- **Strictly increasing/decreasing:** Deque has different behavior in each case

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Design Circular Deque | Medium | [LeetCode 641](https://leetcode.com/problems/design-circular-deque) | Core deque implementation |
| Sliding Window Maximum | Hard | [LeetCode 239](https://leetcode.com/problems/sliding-window-maximum) | Classic monotonic deque |
| Shortest Subarray with Sum >= K | Hard | [LeetCode 862](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k) | Deque with prefix sums |
| Constrained Subsequence Sum | Hard | [LeetCode 1425](https://leetcode.com/problems/constrained-subsequence-sum) | DP with deque optimization |
| Jump Game VI | Medium | [LeetCode 1696](https://leetcode.com/problems/jump-game-vi) | DP with sliding window max |

### Recommended Practice Order
1. Start with "Design Circular Deque" to understand implementation
2. Master "Sliding Window Maximum" - the most important deque problem
3. Apply skills to "Jump Game VI" for DP optimization

## Related Topics

- [Queue Basics](./01-queue-basics.md) - Standard FIFO queue
- [Circular Queue](./03-circular-queue.md) - Circular implementation concepts
- [Monotonic Queue](./06-monotonic-queue.md) - Specialized deque pattern
- [Sliding Window](../02-arrays/04-sliding-window.md) - Core sliding window technique
- [Monotonic Stack](../06-stacks/04-monotonic-stack.md) - Similar pattern with stacks
