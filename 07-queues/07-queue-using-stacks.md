# Queue Using Stacks

## Overview

Implementing a queue using two stacks is a classic data structure problem that demonstrates the relationship between LIFO and FIFO abstractions. The challenge is to achieve queue behavior (first-in-first-out) using only stack operations (push, pop, peek, empty).

This problem is fundamental because it shows how to compose simple data structures to build more complex ones. It also introduces the concept of amortized analysis, where individual operations may be expensive but the average cost over many operations is low.

In interviews, this problem tests understanding of both stacks and queues, ability to analyze amortized complexity, and creativity in using basic operations to achieve different behavior. It's a popular question at companies like Amazon and Microsoft.

## Time and Space Complexity

### Two-Stack Implementation

| Operation | Worst Case | Amortized |
|-----------|------------|-----------|
| Push | O(1) | O(1) |
| Pop | O(n) | O(1) |
| Peek | O(n) | O(1) |
| Empty | O(1) | O(1) |
| Space | O(n) | O(n) |

**Analysis:**
- Push is always O(1) - just push to input stack
- Pop/Peek worst case is O(n) when output stack is empty and we transfer all elements
- Amortized O(1) because each element is moved between stacks at most once
- Total cost for n operations: O(n), giving O(1) amortized per operation

## Key Concepts

### The Two-Stack Approach

The key insight is using two stacks:
- **Input stack:** Elements are pushed here
- **Output stack:** Elements are popped/peeked from here

When output stack is empty, transfer all elements from input to output. This reversal converts LIFO order to FIFO order.

```
Enqueue 1, 2, 3:
  Input:  [1, 2, 3]  (3 on top)
  Output: []

Dequeue (output empty, so transfer):
  Input:  []
  Output: [3, 2, 1]  (1 on top - first in, first out!)
  Pop 1 from output

Enqueue 4, 5:
  Input:  [4, 5]
  Output: [3, 2]

Dequeue:
  Pop 2 from output (no transfer needed - output not empty)
```

### Why Amortized O(1)?

Consider n enqueue operations followed by n dequeue operations:
1. n pushes to input stack: O(n)
2. One transfer of n elements: O(n)
3. n pops from output stack: O(n)

Total: O(3n) = O(n) for 2n operations = O(1) per operation

Each element is:
- Pushed to input stack once: O(1)
- Popped from input stack once: O(1)
- Pushed to output stack once: O(1)
- Popped from output stack once: O(1)

Total per element: O(4) = O(1)

### Lazy Transfer

We only transfer when needed (output stack is empty). This is more efficient than transferring on every operation.

## Implementation

### Standard Two-Stack Queue

```python
from typing import Any


class MyQueue:
    """
    LeetCode 232: Implement Queue using Stacks

    Uses two stacks to achieve FIFO behavior.
    Amortized O(1) for all operations.
    """

    def __init__(self):
        """Initialize two stacks."""
        self._input_stack = []   # For push operations
        self._output_stack = []  # For pop/peek operations

    def push(self, x: int) -> None:
        """
        Push element to back of queue.

        Args:
            x: Element to push

        Time: O(1)
        """
        self._input_stack.append(x)

    def pop(self) -> int:
        """
        Remove and return front element.

        Returns:
            Front element

        Time: O(1) amortized, O(n) worst case

        Example:
            >>> q = MyQueue()
            >>> q.push(1)
            >>> q.push(2)
            >>> q.pop()
            1
        """
        self._transfer_if_needed()
        return self._output_stack.pop()

    def peek(self) -> int:
        """
        Get front element without removing.

        Returns:
            Front element

        Time: O(1) amortized, O(n) worst case
        """
        self._transfer_if_needed()
        return self._output_stack[-1]

    def empty(self) -> bool:
        """
        Check if queue is empty.

        Returns:
            True if empty, False otherwise

        Time: O(1)
        """
        return not self._input_stack and not self._output_stack

    def _transfer_if_needed(self) -> None:
        """
        Transfer elements from input to output if output is empty.

        This reverses the order, converting LIFO to FIFO.

        Time: O(n) where n is size of input stack
        """
        if not self._output_stack:
            while self._input_stack:
                self._output_stack.append(self._input_stack.pop())


# Example usage demonstrating FIFO behavior
if __name__ == "__main__":
    q = MyQueue()

    # Enqueue elements
    q.push(1)
    q.push(2)
    q.push(3)

    # Dequeue elements (FIFO order)
    print(q.pop())   # 1
    print(q.peek())  # 2
    print(q.pop())   # 2

    # Mixed operations
    q.push(4)
    print(q.pop())   # 3
    print(q.pop())   # 4
    print(q.empty()) # True
```

### Alternative: Transfer on Push (Not Recommended)

```python
class MyQueueSlowPush:
    """
    Alternative implementation: transfer on push.

    This gives O(n) push but O(1) pop/peek.
    Generally worse because push is usually more frequent.
    """

    def __init__(self):
        self._stack1 = []  # Main stack
        self._stack2 = []  # Auxiliary stack

    def push(self, x: int) -> None:
        """
        Push element to back of queue.

        Time: O(n) - must transfer all elements

        Approach:
        1. Move all elements from stack1 to stack2
        2. Push new element to stack1
        3. Move all elements back from stack2 to stack1
        """
        # Move all to temporary stack
        while self._stack1:
            self._stack2.append(self._stack1.pop())

        # Push new element (will be at bottom)
        self._stack1.append(x)

        # Move all back
        while self._stack2:
            self._stack1.append(self._stack2.pop())

    def pop(self) -> int:
        """Remove and return front element. Time: O(1)."""
        return self._stack1.pop()

    def peek(self) -> int:
        """Get front element. Time: O(1)."""
        return self._stack1[-1]

    def empty(self) -> bool:
        """Check if empty. Time: O(1)."""
        return not self._stack1
```

### Queue Using Single Stack (With Recursion)

```python
class MyQueueSingleStack:
    """
    Queue using single stack with recursion.

    Uses call stack as second stack implicitly.
    Not recommended for production (stack overflow risk).
    """

    def __init__(self):
        self._stack = []

    def push(self, x: int) -> None:
        """Push to queue. Time: O(1)."""
        self._stack.append(x)

    def pop(self) -> int:
        """
        Pop from queue using recursion to access bottom.

        Time: O(n)
        Space: O(n) call stack
        """
        if len(self._stack) == 1:
            return self._stack.pop()

        # Pop top element
        top = self._stack.pop()

        # Recursively get bottom element
        bottom = self.pop()

        # Put top back
        self._stack.append(top)

        return bottom

    def empty(self) -> bool:
        return not self._stack
```

## Common Patterns

### Pattern 1: Lazy Transfer
**When to use:** Default approach for queue using stacks

**Approach:**
1. Push to input stack
2. On pop/peek, transfer only if output empty
3. Each element moves exactly twice

**Example problems:** Implement Queue using Stacks

### Pattern 2: Online Processing with Two Stacks
**When to use:** Processing events in order but storing in stack

**Approach:**
1. Push events to stack
2. When processing, reverse order by double transfer
3. Useful in event systems, logging

**Example problems:** Backspace String Compare (stack-based)

### Pattern 3: Reversing Stream Order
**When to use:** Need to process elements in reverse arrival order, then reverse again

**Approach:**
1. Use stack to reverse initial order
2. Transfer to second stack reverses again
3. Net effect: original order maintained

**Example problems:** Asteroid Collision (partial reversal)

## Interview Tips

### Questions to Ask the Interviewer
- Can I use Python list as stack (with append/pop)?
- What should happen on pop/peek of empty queue?
- Do I need to optimize for any specific operation?

### Common Mistakes to Avoid
- Transferring on every operation instead of lazy transfer
- Transferring when output stack is not empty (loses order)
- Forgetting to check both stacks for `empty()`

### Optimization Opportunities
- Lazy transfer is optimal - don't transfer more often
- Could cache front element to avoid transfer for peek()
- For single-threaded: track size to avoid redundant checks

### What Interviewers Look For
- Correct understanding of why double transfer achieves FIFO
- Proper amortized analysis explanation
- Clean code with single responsibility methods

## Corner Cases

- **Empty queue:** pop/peek should handle gracefully
- **Alternating push/pop:** Each operation may trigger transfer
- **Many pushes then many pops:** Single transfer, then O(1) pops
- **Interleaved operations:** Transfer happens intermittently

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Implement Queue using Stacks | Easy | [LeetCode 232](https://leetcode.com/problems/implement-queue-using-stacks) | Core problem |
| Implement Stack using Queues | Easy | [LeetCode 225](https://leetcode.com/problems/implement-stack-using-queues) | Reverse direction |
| Design Circular Queue | Medium | [LeetCode 622](https://leetcode.com/problems/design-circular-queue) | Related design |
| Design Hit Counter | Medium | [LeetCode 362](https://leetcode.com/problems/design-hit-counter) | Queue-like behavior |

### Recommended Practice Order
1. Master "Implement Queue using Stacks" first
2. Try "Implement Stack using Queues" for the reverse perspective
3. Compare with "Design Circular Queue" for trade-offs

## Related Topics

- [Queue Basics](./01-queue-basics.md) - Queue fundamentals
- [Queue Implementation](./02-queue-implementation.md) - Direct queue implementations
- [Stacks](../06-stacks/README.md) - Stack fundamentals
- [Stack Basics](../06-stacks/01-stack-basics.md) - Understanding LIFO
