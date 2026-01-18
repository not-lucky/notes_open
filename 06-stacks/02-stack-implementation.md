# Stack Implementation

## Overview

Building a stack from scratch deepens your understanding of how this fundamental data structure works. While Python's list works perfectly as a stack, knowing how to implement one reveals important concepts about memory management, error handling, and design patterns that apply to all data structure implementations.

Implementing a stack yourself is valuable because it teaches you to think about invariants, encapsulation, and API design. You'll make decisions about whether to raise exceptions or return sentinel values, how to handle capacity, and whether to expose internal state. These decisions mirror real-world software engineering trade-offs.

In interviews, you might be asked to implement a stack with special properties (like min stack or max stack), implement one using other data structures (two queues), or design a stack for specific use cases. Understanding the core implementation prepares you for these variations.

## Time and Space Complexity

| Operation | Array-Based | Linked List | Notes |
|-----------|-------------|-------------|-------|
| Push | O(1)* | O(1) | *Amortized for dynamic array |
| Pop | O(1) | O(1) | |
| Peek | O(1) | O(1) | |
| isEmpty | O(1) | O(1) | |
| Size | O(1) | O(1) | Track with counter |
| Space | O(n) | O(n) | n = number of elements |

**Analysis:**
- Array-based has occasional O(n) resize, but amortized cost is O(1)
- Linked list has true O(1) but higher constant factors and memory overhead
- Both implementations maintain O(1) for core operations through careful design
- The size counter avoids O(n) traversal for linked list size queries

## Key Concepts

### Design Decisions

Before implementing, consider these design choices:

```python
# 1. Error handling approach
# Option A: Raise exception
def pop(self):
    if self.is_empty():
        raise IndexError("pop from empty stack")

# Option B: Return None or sentinel
def pop(self):
    if self.is_empty():
        return None  # Caller must check

# 2. Capacity management
# Option A: Unbounded (grow as needed)
# Option B: Fixed capacity with overflow check

# 3. What to store
# Option A: Generic (any type)
# Option B: Type-specific (integers only, etc.)
```

### Dynamic Array Resizing

For array-based stacks, understand the resize strategy:

```python
class DynamicArrayStack:
    def __init__(self, initial_capacity=10):
        self._capacity = initial_capacity
        self._array = [None] * initial_capacity
        self._size = 0

    def _resize(self, new_capacity):
        """Double or halve the array capacity."""
        new_array = [None] * new_capacity
        for i in range(self._size):
            new_array[i] = self._array[i]
        self._array = new_array
        self._capacity = new_capacity

    def push(self, item):
        # Double when full
        if self._size == self._capacity:
            self._resize(2 * self._capacity)
        self._array[self._size] = item
        self._size += 1

    def pop(self):
        if self.is_empty():
            raise IndexError("pop from empty stack")
        self._size -= 1
        item = self._array[self._size]
        self._array[self._size] = None  # Avoid memory leak
        # Shrink when 1/4 full to save memory
        if self._size > 0 and self._size == self._capacity // 4:
            self._resize(self._capacity // 2)
        return item
```

### Encapsulation Patterns

Hide internal state, expose clean API:

```python
class Stack:
    def __init__(self):
        # Private by convention (underscore prefix)
        self._items = []

    # Public API
    def push(self, item): ...
    def pop(self): ...
    def peek(self): ...
    def is_empty(self): ...
    def size(self): ...

    # Magic methods for Pythonic usage
    def __len__(self):
        return self.size()

    def __bool__(self):
        return not self.is_empty()

    def __repr__(self):
        return f"Stack({self._items})"

    def __iter__(self):
        # Iterate from top to bottom (pop order)
        return reversed(self._items)
```

## Implementation

### Complete Array-Based Stack

```python
class ArrayStack:
    """
    Production-quality array-based stack implementation.

    Features:
    - O(1) amortized push/pop
    - Proper error handling
    - Pythonic interface (__len__, __bool__, __iter__)
    - Thread-unsafe (use queue.LifoQueue for threads)

    Example:
        >>> stack = ArrayStack()
        >>> stack.push(1)
        >>> stack.push(2)
        >>> len(stack)
        2
        >>> stack.pop()
        2
        >>> bool(stack)
        True
        >>> stack.pop()
        1
        >>> bool(stack)
        False
    """

    def __init__(self, items=None):
        """
        Initialize stack, optionally with initial items.

        Args:
            items: Iterable of initial items (first = bottom, last = top)
        """
        self._items = list(items) if items else []

    def push(self, item) -> None:
        """
        Add item to top of stack.

        Args:
            item: Item to add (any type)

        Time: O(1) amortized
        """
        self._items.append(item)

    def pop(self):
        """
        Remove and return top item.

        Returns:
            The top item

        Raises:
            IndexError: If stack is empty

        Time: O(1)
        """
        if not self._items:
            raise IndexError("pop from empty stack")
        return self._items.pop()

    def peek(self):
        """
        Return top item without removing.

        Returns:
            The top item

        Raises:
            IndexError: If stack is empty

        Time: O(1)
        """
        if not self._items:
            raise IndexError("peek from empty stack")
        return self._items[-1]

    def is_empty(self) -> bool:
        """Check if stack is empty. O(1)."""
        return len(self._items) == 0

    def size(self) -> int:
        """Return number of items. O(1)."""
        return len(self._items)

    def clear(self) -> None:
        """Remove all items. O(1)."""
        self._items.clear()

    def copy(self) -> 'ArrayStack':
        """Return a shallow copy. O(n)."""
        new_stack = ArrayStack()
        new_stack._items = self._items.copy()
        return new_stack

    # Pythonic interface
    def __len__(self) -> int:
        return self.size()

    def __bool__(self) -> bool:
        return not self.is_empty()

    def __repr__(self) -> str:
        return f"ArrayStack({self._items})"

    def __iter__(self):
        """Iterate from top to bottom (pop order without modifying)."""
        return reversed(self._items)

    def __contains__(self, item) -> bool:
        """Support 'in' operator. O(n)."""
        return item in self._items

    def __eq__(self, other) -> bool:
        """Check equality with another stack."""
        if not isinstance(other, ArrayStack):
            return False
        return self._items == other._items
```

### Complete Linked List Stack

```python
class LinkedStack:
    """
    Linked list-based stack implementation.

    Pros over array:
    - True O(1) push/pop (no amortization)
    - No wasted space from over-allocation

    Cons:
    - Higher memory per element (node overhead)
    - Not cache-friendly
    - No random access

    Example:
        >>> stack = LinkedStack()
        >>> stack.push(1)
        >>> stack.push(2)
        >>> stack.pop()
        2
    """

    class _Node:
        """Internal node with memory optimization."""
        __slots__ = ['value', 'next']

        def __init__(self, value, next_node=None):
            self.value = value
            self.next = next_node

    def __init__(self, items=None):
        """Initialize stack, optionally with items."""
        self._head = None
        self._size = 0

        if items:
            for item in items:
                self.push(item)

    def push(self, item) -> None:
        """Add item to top. O(1)."""
        self._head = self._Node(item, self._head)
        self._size += 1

    def pop(self):
        """Remove and return top item. O(1)."""
        if self._head is None:
            raise IndexError("pop from empty stack")
        value = self._head.value
        self._head = self._head.next
        self._size -= 1
        return value

    def peek(self):
        """Return top item without removing. O(1)."""
        if self._head is None:
            raise IndexError("peek from empty stack")
        return self._head.value

    def is_empty(self) -> bool:
        """Check if empty. O(1)."""
        return self._head is None

    def size(self) -> int:
        """Return size. O(1)."""
        return self._size

    def clear(self) -> None:
        """Remove all items. O(1)."""
        self._head = None
        self._size = 0

    def __len__(self) -> int:
        return self._size

    def __bool__(self) -> bool:
        return self._head is not None

    def __repr__(self) -> str:
        items = []
        current = self._head
        while current:
            items.append(repr(current.value))
            current = current.next
        return f"LinkedStack([{', '.join(reversed(items))}])"

    def __iter__(self):
        """Iterate from top to bottom."""
        current = self._head
        while current:
            yield current.value
            current = current.next
```

### Fixed-Capacity Stack

```python
class BoundedStack:
    """
    Fixed-capacity stack (useful for embedded systems or when memory is constrained).

    Raises OverflowError when pushing to full stack.
    """

    def __init__(self, capacity: int):
        """
        Initialize with fixed capacity.

        Args:
            capacity: Maximum number of items (must be positive)

        Raises:
            ValueError: If capacity is not positive
        """
        if capacity <= 0:
            raise ValueError("Capacity must be positive")
        self._capacity = capacity
        self._items = [None] * capacity
        self._top = -1  # Index of top element (-1 = empty)

    def push(self, item) -> None:
        """Add item. Raises OverflowError if full."""
        if self.is_full():
            raise OverflowError("push to full stack")
        self._top += 1
        self._items[self._top] = item

    def pop(self):
        """Remove and return top item."""
        if self.is_empty():
            raise IndexError("pop from empty stack")
        item = self._items[self._top]
        self._items[self._top] = None  # Help garbage collection
        self._top -= 1
        return item

    def peek(self):
        """Return top item without removing."""
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._items[self._top]

    def is_empty(self) -> bool:
        return self._top == -1

    def is_full(self) -> bool:
        return self._top == self._capacity - 1

    def size(self) -> int:
        return self._top + 1

    def capacity(self) -> int:
        return self._capacity
```

## Common Patterns

### Pattern 1: Stack with Python's collections.deque

**When to use:** Need guaranteed O(1) operations without amortization

```python
from collections import deque

stack = deque()
stack.append(1)      # Push
stack.append(2)
top = stack[-1]      # Peek
item = stack.pop()   # Pop

# deque is implemented as a doubly-linked list of blocks
# Provides O(1) append and pop at both ends
```

### Pattern 2: Thread-Safe Stack

**When to use:** Multi-threaded applications

```python
from queue import LifoQueue

stack = LifoQueue()
stack.put(1)         # Push (blocks if full for bounded queue)
item = stack.get()   # Pop (blocks if empty)
size = stack.qsize() # Approximate size

# For non-blocking:
stack.put_nowait(1)
try:
    item = stack.get_nowait()
except queue.Empty:
    print("Stack was empty")
```

### Pattern 3: Stack Using Two Queues

**When to use:** Interview question to test understanding

```python
from collections import deque

class StackUsingQueues:
    """Implement stack using two queues."""

    def __init__(self):
        self.q1 = deque()
        self.q2 = deque()

    def push(self, x: int) -> None:
        # Add to q2, then move all q1 to q2, then swap
        self.q2.append(x)
        while self.q1:
            self.q2.append(self.q1.popleft())
        self.q1, self.q2 = self.q2, self.q1

    def pop(self) -> int:
        return self.q1.popleft()

    def top(self) -> int:
        return self.q1[0]

    def empty(self) -> bool:
        return len(self.q1) == 0
```

## Interview Tips

### Questions to Ask the Interviewer

- "Should I use Python's built-in list or implement from scratch?"
- "What's the expected scale - do I need to optimize for memory?"
- "Should the stack be thread-safe?"
- "What should happen on underflow - exception or None?"

### Common Mistakes to Avoid

- **Memory leaks:** Set popped array slots to None
- **Off-by-one errors:** Be careful with size vs index
- **Not handling empty stack:** Always check before pop/peek
- **Wrong resize factor:** Use 2x growth for amortized O(1)

### Optimization Opportunities

- Use `__slots__` in Node class to reduce memory
- Shrink array when 1/4 full to prevent memory waste
- Use deque for guaranteed O(1) without amortization
- Consider fixed-capacity if max size is known

### What Interviewers Look For

- Clean API design and encapsulation
- Proper error handling
- Understanding of time/space trade-offs
- Pythonic code style

## Corner Cases

- **Empty stack operations:** Pop/peek on empty
- **Single element:** Push then pop should work
- **Capacity bounds:** Full stack for bounded implementation
- **None values:** Stack should handle None as valid data
- **Large scale:** Memory efficiency for millions of elements

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Implement Stack using Queues | Easy | [LeetCode 225](https://leetcode.com/problems/implement-stack-using-queues) | Tests understanding |
| Implement Queue using Stacks | Easy | [LeetCode 232](https://leetcode.com/problems/implement-queue-using-stacks) | Reverse problem |
| Min Stack | Medium | [LeetCode 155](https://leetcode.com/problems/min-stack) | Stack with extra feature |
| Design a Stack With Increment | Medium | [LeetCode 1381](https://leetcode.com/problems/design-a-stack-with-increment-operation) | Lazy propagation |
| Maximum Frequency Stack | Hard | [LeetCode 895](https://leetcode.com/problems/maximum-frequency-stack) | Complex stack design |

### Recommended Practice Order

1. Start with Implement Stack using Queues - understand the abstraction
2. Move to Min Stack - add a feature while maintaining invariants
3. Challenge with Max Frequency Stack - complex multi-stack design

## Related Topics

- [Stack Basics](./01-stack-basics.md) - Fundamental concepts
- [Min Stack](./07-min-stack.md) - Stack with O(1) minimum
- [Hash Table Implementation](../04-hashing/02-hash-table-implementation.md) - Similar implementation concepts
- [Linked Lists](../05-linked-lists/README.md) - For linked list stack implementation
