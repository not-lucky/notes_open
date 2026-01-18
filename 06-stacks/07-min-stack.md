# Min Stack

## Overview

The Min Stack is a stack that supports push, pop, top, and retrieving the minimum element, all in O(1) time. This is a classic design problem that demonstrates how to augment a data structure with additional functionality while maintaining performance guarantees.

The challenge is that the minimum can change when elements are pushed or popped. A naive approach of scanning for the minimum on each query would be O(n). The key insight is to track the minimum at each level of the stack—when we push, we record what the minimum is at that point; when we pop, we automatically "revert" to the previous minimum.

In interviews, this problem tests your understanding of data structure design, space-time trade-offs, and invariant maintenance. It's often extended to Max Stack, or combined with other operations. The technique generalizes to maintaining any associative statistic (min, max, gcd, etc.).

## Time and Space Complexity

| Operation | Time | Space Overhead |
|-----------|------|----------------|
| push | O(1) | O(1) per element |
| pop | O(1) | O(1) |
| top | O(1) | O(1) |
| getMin | O(1) | O(1) |

**Space approaches:**
- Two stacks: O(n) extra for min stack
- Single stack with pairs: O(2n) = O(n)
- Space-optimized: O(n) base + O(unique mins)

**Analysis:**
- All operations are constant time
- Space overhead depends on approach chosen
- Worst case space is 2n (e.g., decreasing sequence)
- Average case with random data uses less space

## Key Concepts

### The Problem with Simple Tracking

```python
# This DOESN'T work:
class WrongMinStack:
    def __init__(self):
        self.stack = []
        self.minimum = float('inf')

    def push(self, val):
        self.stack.append(val)
        self.minimum = min(self.minimum, val)  # ✓ This works

    def pop(self):
        val = self.stack.pop()
        # What if val was the minimum?
        # We don't know what the NEW minimum is! ✗
```

### The Solution: Track Min at Each Level

At each stack level, remember what the minimum was up to that point:

```
Push sequence: 5, 3, 7, 2, 8

Stack state (value, min_at_this_level):
Bottom → (5, 5) → (3, 3) → (7, 3) → (2, 2) → (8, 2) ← Top

getMin() returns 2

Pop 8: min is still 2 (from level below)
Pop 2: min reverts to 3 (from level below)
```

### Trade-off Approaches

```python
# Approach 1: Two separate stacks
main_stack = [5, 3, 7, 2, 8]
min_stack  = [5, 3, 3, 2, 2]  # Min at each level

# Approach 2: Stack of tuples
stack = [(5, 5), (3, 3), (7, 3), (2, 2), (8, 2)]

# Approach 3: Min stack only when minimum changes
main_stack = [5, 3, 7, 2, 8]
min_stack  = [5, 3, 2]  # Only store when new min

# Approach 4: Encode difference in single stack (tricky)
# Store (value - current_min) and track running min
```

## Implementation

```python
class MinStack:
    """
    Stack with O(1) minimum retrieval using two stacks.

    Maintains a parallel stack tracking the minimum at each level.
    Clear and intuitive, uses O(n) extra space.

    Example:
        >>> s = MinStack()
        >>> s.push(-2)
        >>> s.push(0)
        >>> s.push(-3)
        >>> s.getMin()
        -3
        >>> s.pop()
        >>> s.top()
        0
        >>> s.getMin()
        -2
    """

    def __init__(self):
        """Initialize two stacks: main and minimum tracker."""
        self.stack = []
        self.min_stack = []

    def push(self, val: int) -> None:
        """
        Push value onto stack.

        Also push current minimum onto min_stack.

        Args:
            val: Value to push
        """
        self.stack.append(val)

        # Push min: either val or current min, whichever is smaller
        current_min = min(val, self.min_stack[-1] if self.min_stack else val)
        self.min_stack.append(current_min)

    def pop(self) -> None:
        """Remove top element from stack."""
        self.stack.pop()
        self.min_stack.pop()

    def top(self) -> int:
        """Return top element without removing."""
        return self.stack[-1]

    def getMin(self) -> int:
        """Return minimum element in O(1)."""
        return self.min_stack[-1]


class MinStackOptimized:
    """
    Min stack with optimized space for min tracking.

    Only push to min_stack when value is <= current minimum.
    Only pop from min_stack when popped value equals minimum.

    Saves space when there are many elements larger than minimum.

    Example:
        >>> s = MinStackOptimized()
        >>> s.push(5)
        >>> s.push(3)
        >>> s.push(7)  # 7 > min, not pushed to min_stack
        >>> s.getMin()
        3
    """

    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val: int) -> None:
        """Push value, only update min_stack if new min or equal."""
        self.stack.append(val)

        # Push to min_stack if it's empty or val <= current min
        # Use <= not < to handle duplicates correctly
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)

    def pop(self) -> None:
        """Pop value, update min_stack if popped value was the min."""
        val = self.stack.pop()

        # Pop from min_stack if this was the minimum
        if val == self.min_stack[-1]:
            self.min_stack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def getMin(self) -> int:
        return self.min_stack[-1]


class MinStackTuples:
    """
    Min stack using tuples (value, min_at_this_level).

    Single stack, clear relationship between value and its min.
    Same O(n) space as two-stack but different organization.

    Example:
        >>> s = MinStackTuples()
        >>> s.push(3)
        >>> s.push(5)
        >>> s.getMin()
        3
    """

    def __init__(self):
        self.stack = []  # Stack of (value, min_up_to_here)

    def push(self, val: int) -> None:
        current_min = min(val, self.stack[-1][1] if self.stack else val)
        self.stack.append((val, current_min))

    def pop(self) -> None:
        self.stack.pop()

    def top(self) -> int:
        return self.stack[-1][0]

    def getMin(self) -> int:
        return self.stack[-1][1]


class MinStackSingleStack:
    """
    Min stack using single stack with encoded values.

    Stores (value - min) and tracks running minimum separately.
    Uses O(n) total space (n for stack, O(1) for min variable).

    Tricky edge case: when value < min, store negative diff
    and update min. On pop, if diff < 0, restore old min.

    Note: This approach has integer overflow risks and is less readable.
    """

    def __init__(self):
        self.stack = []
        self.min_val = float('inf')

    def push(self, val: int) -> None:
        if not self.stack:
            self.stack.append(0)
            self.min_val = val
        else:
            # Store difference from current min
            self.stack.append(val - self.min_val)
            if val < self.min_val:
                self.min_val = val

    def pop(self) -> None:
        diff = self.stack.pop()
        if diff < 0:
            # This was a new minimum, restore old min
            self.min_val = self.min_val - diff

    def top(self) -> int:
        diff = self.stack[-1]
        if diff < 0:
            # Value was less than previous min, so value = current min
            return self.min_val
        else:
            return self.min_val + diff

    def getMin(self) -> int:
        return self.min_val


class MaxStack:
    """
    Stack with O(1) maximum retrieval.

    Same principle as MinStack but tracking maximum.

    Example:
        >>> s = MaxStack()
        >>> s.push(5)
        >>> s.push(1)
        >>> s.push(5)
        >>> s.getMax()
        5
        >>> s.popMax()  # Pop the maximum
        5
        >>> s.getMax()
        5
    """

    def __init__(self):
        self.stack = []
        self.max_stack = []

    def push(self, val: int) -> None:
        self.stack.append(val)
        current_max = max(val, self.max_stack[-1] if self.max_stack else val)
        self.max_stack.append(current_max)

    def pop(self) -> int:
        self.max_stack.pop()
        return self.stack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def getMax(self) -> int:
        return self.max_stack[-1]

    def peekMax(self) -> int:
        return self.max_stack[-1]

    def popMax(self) -> int:
        """
        Pop the maximum element (may not be on top).

        This is O(n) - the hard version of Max Stack.
        """
        max_val = self.max_stack[-1]
        buffer = []

        # Pop until we find the max
        while self.stack[-1] != max_val:
            buffer.append(self.pop())

        # Pop the max
        result = self.pop()

        # Push buffer back
        while buffer:
            self.push(buffer.pop())

        return result
```

### Min Stack with popMin

```python
class MinStackWithPopMin:
    """
    Extended min stack that supports popMin operation.

    Uses a sorted structure (heap or sorted list) for popMin.
    Trade-off: O(log n) for push/pop/popMin instead of O(1).

    For truly O(1) all operations including popMin,
    you'd need a doubly-linked list + hash map approach.
    """

    import heapq

    def __init__(self):
        self.stack = []
        self.heap = []  # Min heap
        self.removed = set()  # Track removed elements by id
        self.id_counter = 0

    def push(self, val: int) -> None:
        item_id = self.id_counter
        self.id_counter += 1
        self.stack.append((val, item_id))
        heapq.heappush(self.heap, (val, item_id))

    def pop(self) -> int:
        val, item_id = self.stack.pop()
        self.removed.add(item_id)
        return val

    def top(self) -> int:
        return self.stack[-1][0]

    def getMin(self) -> int:
        # Clean up removed elements from heap top
        while self.heap[0][1] in self.removed:
            heapq.heappop(self.heap)
        return self.heap[0][0]

    def popMin(self) -> int:
        # Get actual minimum (skip removed)
        while self.heap[0][1] in self.removed:
            heapq.heappop(self.heap)
        val, item_id = heapq.heappop(self.heap)
        self.removed.add(item_id)
        # Note: element still in stack but marked removed
        return val
```

## Common Patterns

### Pattern 1: Parallel Min/Max Stack

**When to use:** Track min/max with O(1) retrieval

**Approach:**
1. Maintain second stack for min/max at each level
2. Push to both on push, pop from both on pop
3. Query auxiliary stack for min/max

### Pattern 2: Space-Optimized Auxiliary

**When to use:** Save space when many non-min elements

**Approach:**
1. Only push to min stack when value <= current min
2. Only pop from min stack when value == current min
3. Handle duplicate minimums with <= comparison

### Pattern 3: Tuple Encoding

**When to use:** Want single stack with clear association

**Approach:**
1. Store (value, min_at_level) tuples
2. Single stack, single pop/push
3. Extract value or min as needed

## Interview Tips

### Questions to Ask the Interviewer

- "What happens if getMin is called on empty stack?"
- "Should I support popMin (pop the minimum element)?"
- "Are there memory constraints?"
- "What range of values - do I need to worry about overflow?"

### Common Mistakes to Avoid

- **Duplicate minimums:** Use `<=` not `<` when optimizing
- **Empty stack:** Check before accessing min_stack top
- **Pop order:** Must pop from min stack when popping min value
- **Integer overflow:** Be careful with difference encoding approach

### Optimization Opportunities

- Space optimization when min changes rarely
- Use LinkedList for O(1) popMin (more complex)
- Lazy deletion with validity checking

### What Interviewers Look For

- Recognition of the invariant to maintain
- Understanding of space-time trade-offs
- Clean, correct implementation
- Handling of edge cases

## Corner Cases

- **Empty stack:** getMin, top, pop on empty
- **Single element:** Push, getMin, pop sequence
- **All same elements:** Multiple minimums
- **Decreasing sequence:** Every push updates min
- **Increasing sequence:** First element always min

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Min Stack | Medium | [LeetCode 155](https://leetcode.com/problems/min-stack) | Classic problem |
| Max Stack | Hard | [LeetCode 716](https://leetcode.com/problems/max-stack) | With popMax |
| Implement Queue using Stacks | Easy | [LeetCode 232](https://leetcode.com/problems/implement-queue-using-stacks) | Related design |
| Design a Stack With Increment | Medium | [LeetCode 1381](https://leetcode.com/problems/design-a-stack-with-increment-operation) | Lazy increment |
| Maximum Frequency Stack | Hard | [LeetCode 895](https://leetcode.com/problems/maximum-frequency-stack) | Frequency tracking |

### Recommended Practice Order

1. Start with Min Stack - understand the core pattern
2. Try Max Stack - same idea, different direction
3. Move to Stack With Increment - lazy propagation
4. Challenge with Maximum Frequency Stack - complex invariants

## Related Topics

- [Stack Basics](./01-stack-basics.md) - Fundamental operations
- [Stack Implementation](./02-stack-implementation.md) - Building stacks
- [Hash Table](../04-hashing/README.md) - For advanced variations
- [Heaps](../09-heaps/README.md) - Alternative for min/max tracking
