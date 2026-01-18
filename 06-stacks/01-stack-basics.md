# Stack Basics

## Overview

A stack is a linear data structure that follows the Last-In-First-Out (LIFO) principle. Think of a stack of plates: you can only add or remove plates from the top. The last plate you put on is the first one you take off. This simple concept powers many complex algorithms and is fundamental to how computers execute programs.

Stacks are used when you need to process items in reverse order of their arrival, track state for backtracking, or match nested structures. They're the backbone of function call execution (the call stack), expression evaluation, undo mechanisms, and depth-first traversals. Mastering stacks opens the door to understanding recursion, parsing, and many graph algorithms.

In interviews, stacks appear frequently in problems involving parentheses matching, expression evaluation, and monotonic sequences. Interviewers love stack problems because they test your ability to recognize when LIFO ordering solves a problem elegantly. Many candidates miss stack-based solutions, making this a differentiating skill.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Push | O(1)* | O(1) |
| Pop | O(1) | O(1) |
| Peek/Top | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Size | O(1) | O(1) |

*Amortized O(1) for dynamic array implementations; occasional O(n) resize

**Analysis:**
- All core operations are constant time because we only work with the top element
- Space complexity for the entire stack is O(n) where n is the number of elements
- Array-based stacks may require occasional resizing (amortized O(1))
- Linked list-based stacks have true O(1) push/pop but higher memory overhead per element

## Key Concepts

### LIFO Principle

LIFO (Last-In-First-Out) means the most recently added element is the first to be removed. This is the defining characteristic of a stack.

```python
# Visualizing LIFO
# Push sequence: 1, 2, 3
# Stack state: bottom [1, 2, 3] top
#                           ↑
#                    Most recent (will be removed first)

# Pop returns: 3, then 2, then 1 (reverse order)
```

This is opposite to a queue (FIFO - First-In-First-Out) where the oldest element is removed first.

### Core Operations

A stack supports four fundamental operations:

```python
# 1. push(item) - Add item to top
stack.append(item)  # In Python, using a list

# 2. pop() - Remove and return top item
item = stack.pop()

# 3. peek() / top() - Return top item without removing
top_item = stack[-1]

# 4. isEmpty() - Check if stack is empty
is_empty = len(stack) == 0
```

### Array vs Linked List Implementation

**Array-based (most common in Python):**
```python
stack = []  # Python list as stack
stack.append(1)  # Push
stack.pop()      # Pop
```
- Pros: Cache-friendly, simple, O(1) index access
- Cons: Occasional resize cost, may waste memory if oversized

**Linked list-based:**
```python
class Node:
    def __init__(self, val):
        self.val = val
        self.next = None

class LinkedStack:
    def __init__(self):
        self.head = None  # Top of stack
```
- Pros: True O(1) push/pop, no resize needed
- Cons: Higher memory per element, not cache-friendly

### When to Use a Stack

Use a stack when you need to:

1. **Reverse order** - Process items in opposite order of arrival
2. **Match pairs** - Opening/closing brackets, tags, parentheses
3. **Backtrack** - Undo operations, DFS, maze solving
4. **Track state** - Function calls, parsing nested structures
5. **Defer processing** - Handle later items before earlier ones

## Implementation

```python
class Stack:
    """
    Array-based stack implementation.

    Uses a Python list internally for O(1) amortized push/pop operations.
    This is the standard way to implement a stack in Python.

    Example:
        >>> s = Stack()
        >>> s.push(1)
        >>> s.push(2)
        >>> s.pop()
        2
        >>> s.peek()
        1
    """

    def __init__(self):
        """Initialize an empty stack."""
        self._items = []

    def push(self, item) -> None:
        """
        Add an item to the top of the stack.

        Args:
            item: The item to add

        Time: O(1) amortized
        """
        self._items.append(item)

    def pop(self):
        """
        Remove and return the top item.

        Returns:
            The top item

        Raises:
            IndexError: If stack is empty

        Time: O(1)
        """
        if self.is_empty():
            raise IndexError("pop from empty stack")
        return self._items.pop()

    def peek(self):
        """
        Return the top item without removing it.

        Returns:
            The top item

        Raises:
            IndexError: If stack is empty

        Time: O(1)
        """
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._items[-1]

    def is_empty(self) -> bool:
        """
        Check if the stack is empty.

        Returns:
            True if empty, False otherwise

        Time: O(1)
        """
        return len(self._items) == 0

    def size(self) -> int:
        """
        Return the number of items in the stack.

        Returns:
            Number of items

        Time: O(1)
        """
        return len(self._items)

    def __len__(self) -> int:
        """Enable len(stack) syntax."""
        return self.size()

    def __bool__(self) -> bool:
        """Enable if stack: syntax (True if not empty)."""
        return not self.is_empty()


# Using Python list directly (most common approach)
def stack_with_list():
    """Demonstrate stack operations using Python list."""
    stack = []

    # Push
    stack.append(1)
    stack.append(2)
    stack.append(3)
    print(f"After pushes: {stack}")  # [1, 2, 3]

    # Peek
    top = stack[-1]
    print(f"Top element: {top}")  # 3

    # Pop
    removed = stack.pop()
    print(f"Popped: {removed}")  # 3
    print(f"After pop: {stack}")  # [1, 2]

    # Check empty
    while stack:  # Pythonic way to check if not empty
        print(f"Popping: {stack.pop()}")
```

### Linked List Implementation

```python
class LinkedStack:
    """
    Linked list-based stack implementation.

    Each push/pop is true O(1) with no amortization.
    Uses more memory per element than array-based.

    Example:
        >>> s = LinkedStack()
        >>> s.push(1)
        >>> s.push(2)
        >>> s.pop()
        2
    """

    class _Node:
        """Internal node class."""
        __slots__ = ['val', 'next']  # Memory optimization

        def __init__(self, val):
            self.val = val
            self.next = None

    def __init__(self):
        """Initialize empty stack."""
        self._head = None  # Top of stack
        self._size = 0

    def push(self, item) -> None:
        """Add item to top. O(1)."""
        new_node = self._Node(item)
        new_node.next = self._head
        self._head = new_node
        self._size += 1

    def pop(self):
        """Remove and return top item. O(1)."""
        if self.is_empty():
            raise IndexError("pop from empty stack")
        item = self._head.val
        self._head = self._head.next
        self._size -= 1
        return item

    def peek(self):
        """Return top item without removing. O(1)."""
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._head.val

    def is_empty(self) -> bool:
        """Check if empty. O(1)."""
        return self._head is None

    def size(self) -> int:
        """Return size. O(1)."""
        return self._size
```

## Common Patterns

### Pattern 1: Reverse Order Processing

**When to use:** Need to process items in reverse order of input

**Approach:**
1. Push all items onto stack
2. Pop items one by one (now in reverse order)
3. Process each popped item

**Example problems:** Reverse a string, reverse a linked list iteratively

```python
def reverse_string(s: str) -> str:
    """Reverse a string using a stack."""
    stack = list(s)  # Push all characters
    result = []
    while stack:
        result.append(stack.pop())  # Pop in reverse order
    return ''.join(result)

# More Pythonic: s[::-1], but stack shows the concept
```

### Pattern 2: Matching Pairs

**When to use:** Match opening/closing elements (brackets, tags)

**Approach:**
1. Push opening elements onto stack
2. When closing element found, check if matches stack top
3. Pop if match, return false if mismatch

**Example problems:** Valid Parentheses, Valid Tags

```python
def is_valid_parentheses(s: str) -> bool:
    """Check if parentheses are valid."""
    stack = []
    pairs = {')': '(', '}': '{', ']': '['}

    for char in s:
        if char in '({[':
            stack.append(char)
        elif char in ')}]':
            if not stack or stack[-1] != pairs[char]:
                return False
            stack.pop()

    return len(stack) == 0
```

### Pattern 3: Track Previous State

**When to use:** Need to remember previous states for backtracking

**Approach:**
1. Push current state before changing
2. Process or explore new state
3. Pop to restore previous state when backtracking

**Example problems:** Path finding, DFS, undo operations

## Interview Tips

### Questions to Ask the Interviewer

- "Should I implement my own stack or use Python's list?"
- "What should happen if pop/peek is called on empty stack?"
- "Are there memory constraints?" (array vs linked list choice)
- "Is the input size bounded?" (affects resize consideration)

### Common Mistakes to Avoid

- **Popping from empty stack:** Always check `if stack:` before pop
- **Confusing peek and pop:** Peek doesn't remove the element
- **Using the wrong end:** In Python list, use append/pop (end), not insert(0)/pop(0)
- **Forgetting amortized cost:** Array resize is occasional O(n), but amortized O(1)

### Optimization Opportunities

- Use `collections.deque` for guaranteed O(1) operations
- Pre-allocate array if max size is known
- Use `__slots__` in node classes for memory efficiency
- Consider linked list for very large, unpredictable sizes

### What Interviewers Look For

- Recognition of LIFO pattern in problems
- Clean handling of edge cases (empty stack)
- Understanding of time/space trade-offs
- Ability to explain why stack is the right choice

## Corner Cases

- **Empty stack:** Check before pop/peek operations
- **Single element:** Push then pop should work correctly
- **Alternating push/pop:** Should handle any sequence correctly
- **Large input:** Consider memory for array resizing
- **Stack overflow:** In recursive implementations, consider depth limits

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Valid Parentheses | Easy | [LeetCode 20](https://leetcode.com/problems/valid-parentheses) | Classic matching pattern |
| Implement Stack using Queues | Easy | [LeetCode 225](https://leetcode.com/problems/implement-stack-using-queues) | Understand stack vs queue |
| Min Stack | Medium | [LeetCode 155](https://leetcode.com/problems/min-stack) | Stack design problem |
| Daily Temperatures | Medium | [LeetCode 739](https://leetcode.com/problems/daily-temperatures) | Monotonic stack intro |
| Largest Rectangle in Histogram | Hard | [LeetCode 84](https://leetcode.com/problems/largest-rectangle-in-histogram) | Advanced monotonic stack |

### Recommended Practice Order

1. Start with Valid Parentheses - classic stack matching
2. Move to Min Stack - design problem requiring two stacks
3. Challenge yourself with Daily Temperatures - monotonic stack pattern

## Related Topics

- [Stack Implementation](./02-stack-implementation.md) - Building a stack class in detail
- [Balanced Parentheses](./03-balanced-parentheses.md) - Deep dive into matching problems
- [Queues](../07-queues/README.md) - FIFO counterpart to stacks
- [Recursion](../01-fundamentals/04-recursion-basics.md) - Call stack is a stack
