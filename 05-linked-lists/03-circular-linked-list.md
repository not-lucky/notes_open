# Circular Linked List

## Overview

A circular linked list is a linked list where the last node points back to the first node instead of to None, forming a closed loop. This circular structure enables endless traversal and is useful for scenarios that involve rotation, cycling through elements, or when there's no natural "end" to the data.

Circular linked lists come in two varieties: singly circular (last node's next points to head) and doubly circular (additionally, head's prev points to tail). They're commonly used to implement round-robin schedulers, circular buffers, and to solve classic problems like the Josephus problem.

Interview problems involving circular lists test your ability to handle the absence of a natural termination condition. Instead of checking for None, you must track the starting point or count iterations to avoid infinite loops.

## Time and Space Complexity

| Operation | Singly Circular | Doubly Circular | Space |
|-----------|-----------------|-----------------|-------|
| Access by index | O(n) | O(n) | O(1) |
| Insert at head | O(n)* / O(1)** | O(1) | O(1) |
| Insert at tail | O(n) / O(1)** | O(1) | O(1) |
| Delete head | O(n)* / O(1)** | O(1) | O(1) |
| Delete tail | O(n) | O(1) | O(1) |
| Traverse full circle | O(n) | O(n) | O(1) |

*Singly circular needs to find tail to update its next pointer
**O(1) if tail pointer is maintained (tail.next = head)

**Analysis:**
- With only head pointer, modifying head requires finding tail: O(n)
- Maintaining tail pointer makes head operations O(1) (since tail.next = head)
- Doubly circular has O(1) for all positional operations
- No None checks in traversal; use starting point comparison instead

## Key Concepts

### Circular Structure

```
Singly Circular:

    head
      ↓
    ┌───┬───┐    ┌───┬───┐    ┌───┬───┐    ┌───┬───┐
    │ 1 │ ──┼───>│ 2 │ ──┼───>│ 3 │ ──┼───>│ 4 │ ──┼──┐
    └───┴───┘    └───┴───┘    └───┴───┘    └───┴───┘  │
      ↑                                               │
      └───────────────────────────────────────────────┘


Doubly Circular:

    ┌───────────────────────────────────────────────────────────┐
    │                                                           │
    ↓  head                                                     │
    ┌───┬───┬───┐    ┌───┬───┬───┐    ┌───┬───┬───┐    ┌───┬───┬┴──┐
    │ ← │ 1 │ ──┼───>│ ← │ 2 │ ──┼───>│ ← │ 3 │ ──┼───>│ ← │ 4 │   │
    └─┬─┴───┴───┘    └───┴───┴───┘    └───┴───┴───┘    └───┴───┴───┘
      │                                                    ↑
      └────────────────────────────────────────────────────┘
```

### Termination Condition

```python
# WRONG - Infinite loop!
def infinite_loop(head):
    current = head
    while current:  # Never None!
        current = current.next

# CORRECT - Check against starting point
def correct_traversal(head):
    if not head:
        return

    current = head
    while True:
        # Process current
        print(current.val)

        current = current.next
        if current == head:  # Back to start
            break
```

### With Tail Pointer

```python
class CircularLinkedList:
    """
    Circular list maintaining tail pointer.

    tail.next always equals head.
    This enables O(1) access to both ends.

        ┌──────────────────────────────────────────┐
        │                                          │
        ↓                              tail        │
      head                               ↓         │
    ┌───┬───┐    ┌───┬───┐    ┌───┬───┬───┐       │
    │ 1 │ ──┼───>│ 2 │ ──┼───>│ 3 │ ──┼───┼───────┘
    └───┴───┘    └───┴───┘    └───┴───┘

    head = tail.next
    """

    def __init__(self):
        self.tail = None
        self.size = 0

    @property
    def head(self):
        return self.tail.next if self.tail else None
```

## Implementation

```python
class ListNode:
    """Node for circular linked list."""

    def __init__(self, val: int = 0):
        self.val = val
        self.next = None  # Points to next (or back to head for last)


class CircularLinkedList:
    """
    Singly circular linked list with tail pointer.

    Maintains tail pointer where tail.next = head.
    This allows O(1) access to both head and tail.

    Example:
        >>> cll = CircularLinkedList()
        >>> cll.append(1)
        >>> cll.append(2)
        >>> cll.prepend(0)
        >>> cll.to_list()
        [0, 1, 2]
    """

    def __init__(self):
        self.tail = None
        self.size = 0

    def is_empty(self) -> bool:
        """Check if list is empty. O(1)"""
        return self.tail is None

    def get_head(self) -> ListNode:
        """Get head node (tail.next). O(1)"""
        return self.tail.next if self.tail else None

    def prepend(self, val: int) -> None:
        """
        Insert at beginning. O(1) with tail pointer.

        Before: tail -> head -> ... -> tail
        After:  tail -> new -> head -> ... -> tail
        """
        new_node = ListNode(val)

        if self.is_empty():
            new_node.next = new_node  # Points to itself
            self.tail = new_node
        else:
            new_node.next = self.tail.next  # New -> old head
            self.tail.next = new_node       # Tail -> new (new head)

        self.size += 1

    def append(self, val: int) -> None:
        """
        Insert at end. O(1) with tail pointer.

        Before: ... -> tail -> head
        After:  ... -> old_tail -> new_tail -> head
        """
        new_node = ListNode(val)

        if self.is_empty():
            new_node.next = new_node
            self.tail = new_node
        else:
            new_node.next = self.tail.next  # New -> head
            self.tail.next = new_node       # Old tail -> new
            self.tail = new_node            # Update tail

        self.size += 1

    def delete_head(self) -> int:
        """
        Remove and return first element. O(1)

        Before: tail -> head -> second -> ... -> tail
        After:  tail -> second -> ... -> tail
        """
        if self.is_empty():
            raise IndexError("Delete from empty list")

        head = self.tail.next
        val = head.val

        if self.tail == head:
            # Single element
            self.tail = None
        else:
            self.tail.next = head.next  # Tail points to second element

        self.size -= 1
        return val

    def delete_tail(self) -> int:
        """
        Remove and return last element. O(n)

        Must traverse to find node before tail.
        """
        if self.is_empty():
            raise IndexError("Delete from empty list")

        val = self.tail.val

        if self.tail.next == self.tail:
            # Single element
            self.tail = None
        else:
            # Find node before tail
            current = self.tail.next
            while current.next != self.tail:
                current = current.next

            current.next = self.tail.next  # prev -> head
            self.tail = current            # Update tail

        self.size -= 1
        return val

    def search(self, val: int) -> ListNode:
        """
        Find node with value. O(n)

        Returns None if not found.
        """
        if self.is_empty():
            return None

        current = self.tail.next  # Start at head
        while True:
            if current.val == val:
                return current
            current = current.next
            if current == self.tail.next:  # Back to head
                break

        return None

    def rotate(self, k: int) -> None:
        """
        Rotate list by k positions. O(k)

        Moves tail pointer k positions forward.
        Positive k = clockwise rotation.
        """
        if self.is_empty() or k == 0:
            return

        k = k % self.size  # Handle k > size
        for _ in range(k):
            self.tail = self.tail.next

    def to_list(self) -> list:
        """Convert to Python list. O(n)"""
        if self.is_empty():
            return []

        result = []
        current = self.tail.next  # Start at head
        while True:
            result.append(current.val)
            current = current.next
            if current == self.tail.next:
                break

        return result

    def __len__(self) -> int:
        return self.size

    def __str__(self) -> str:
        if self.is_empty():
            return "Empty Circular List"
        values = self.to_list()
        return " -> ".join(map(str, values)) + " -> (head)"
```

### Doubly Circular Linked List

```python
class DoublyCircularNode:
    def __init__(self, val: int = 0):
        self.val = val
        self.prev = None
        self.next = None


class DoublyCircularLinkedList:
    """
    Doubly circular linked list.

    Both head.prev = tail and tail.next = head.
    All positional operations are O(1).
    """

    def __init__(self):
        self.head = None
        self.size = 0

    def prepend(self, val: int) -> None:
        """Insert at beginning. O(1)"""
        new_node = DoublyCircularNode(val)

        if not self.head:
            new_node.next = new_node
            new_node.prev = new_node
            self.head = new_node
        else:
            tail = self.head.prev

            new_node.next = self.head
            new_node.prev = tail
            tail.next = new_node
            self.head.prev = new_node
            self.head = new_node

        self.size += 1

    def append(self, val: int) -> None:
        """Insert at end. O(1)"""
        new_node = DoublyCircularNode(val)

        if not self.head:
            new_node.next = new_node
            new_node.prev = new_node
            self.head = new_node
        else:
            tail = self.head.prev

            new_node.next = self.head
            new_node.prev = tail
            tail.next = new_node
            self.head.prev = new_node
            # head stays the same (new node is at end)

        self.size += 1

    def delete_node(self, node: DoublyCircularNode) -> int:
        """Delete specific node. O(1)"""
        if self.size == 1:
            self.head = None
        else:
            node.prev.next = node.next
            node.next.prev = node.prev
            if node == self.head:
                self.head = node.next

        self.size -= 1
        return node.val
```

## Common Patterns

### Pattern 1: Josephus Problem

**When to use:** Circular elimination problems, round-robin removal

**Approach:**
1. Create circular list of n people
2. Count k positions and remove
3. Repeat until one remains

```python
def josephus(n: int, k: int) -> int:
    """
    Find survivor position in Josephus problem.

    n people stand in a circle. Starting from position 1,
    count k people clockwise and eliminate. Find survivor.

    Example: n=7, k=3
    Circle: 1-2-3-4-5-6-7
    Eliminate: 3, 6, 2, 7, 5, 1
    Survivor: 4
    """
    # Create circular list
    head = ListNode(1)
    current = head
    for i in range(2, n + 1):
        current.next = ListNode(i)
        current = current.next
    current.next = head  # Make circular

    # Eliminate until one remains
    prev = current  # Points to tail initially
    current = head

    while current.next != current:  # More than one node
        # Count k-1 steps (k-th person is eliminated)
        for _ in range(k - 1):
            prev = current
            current = current.next

        # Remove current
        prev.next = current.next
        current = prev.next  # Move to next person

    return current.val  # Survivor


# Mathematical solution (O(n) without list)
def josephus_math(n: int, k: int) -> int:
    """Recursive mathematical solution."""
    if n == 1:
        return 0  # 0-indexed position
    return (josephus_math(n - 1, k) + k) % n
```

### Pattern 2: Circular Buffer/Queue

**When to use:** Fixed-size buffer with wrap-around behavior

**Approach:**
1. Use circular structure for wrap-around
2. Track read and write positions
3. Overwrite oldest when full

```python
class CircularBuffer:
    """
    Fixed-size circular buffer.

    When full, new writes overwrite oldest data.
    """

    def __init__(self, capacity: int):
        self.capacity = capacity
        self.buffer = [None] * capacity
        self.write_pos = 0
        self.read_pos = 0
        self.count = 0

    def write(self, val: int) -> None:
        """Write value to buffer."""
        self.buffer[self.write_pos] = val
        self.write_pos = (self.write_pos + 1) % self.capacity

        if self.count < self.capacity:
            self.count += 1
        else:
            # Overwriting, move read position
            self.read_pos = (self.read_pos + 1) % self.capacity

    def read(self) -> int:
        """Read oldest value from buffer."""
        if self.count == 0:
            raise IndexError("Buffer empty")

        val = self.buffer[self.read_pos]
        self.read_pos = (self.read_pos + 1) % self.capacity
        self.count -= 1
        return val
```

### Pattern 3: Round-Robin Iteration

**When to use:** Repeatedly cycling through elements

**Approach:**
1. Use circular list for natural cycling
2. No need to reset to beginning manually

```python
def round_robin_scheduler(tasks: list, time_quantum: int) -> list:
    """
    Simulate round-robin CPU scheduling.

    Each task gets time_quantum units before moving to next.
    Returns order of task completions.
    """
    if not tasks:
        return []

    # Create circular list of (task_id, remaining_time)
    class TaskNode:
        def __init__(self, task_id, time):
            self.task_id = task_id
            self.remaining = time
            self.next = None

    # Build circular list
    head = TaskNode(0, tasks[0])
    current = head
    for i in range(1, len(tasks)):
        current.next = TaskNode(i, tasks[i])
        current = current.next
    current.next = head  # Make circular
    tail = current

    completions = []
    prev = tail
    current = head

    while current.next != current:  # More than one task
        # Execute for time quantum or until complete
        current.remaining -= time_quantum

        if current.remaining <= 0:
            # Task complete
            completions.append(current.task_id)
            prev.next = current.next  # Remove from circle
            current = current.next
        else:
            prev = current
            current = current.next

    # Last task
    completions.append(current.task_id)
    return completions
```

## Interview Tips

### Questions to Ask the Interviewer

- "Should I implement singly or doubly circular?"
- "Is the size fixed or dynamic?"
- "For rotation, which direction is positive?"
- "Should I maintain a tail pointer for O(1) operations?"

### Common Mistakes to Avoid

- **Infinite loops:** Forgetting to check against starting point
- **Wrong termination:** Using `while current` instead of `while True` with break
- **Single element case:** When node.next == node itself
- **Empty list checks:** Must check before accessing head/tail

### Optimization Opportunities

- Maintain tail pointer for O(1) prepend/append
- Use doubly circular for O(1) at both ends
- For rotation, move pointer instead of actually moving nodes
- Use mathematical formula for Josephus instead of simulation

### What Interviewers Look For

- Correct handling of the circular structure
- No infinite loops in traversal
- Understanding of when circular lists are appropriate
- Clean rotation logic using modular arithmetic

## Corner Cases

- **Empty list:** head/tail are None
- **Single node:** node.next == node (points to itself)
- **Rotation by size multiple:** No effective change
- **Negative rotation:** May need to convert to positive
- **Delete last node:** List becomes empty
- **Insert into empty:** New node points to itself

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Circular Queue | Medium | [LeetCode 622](https://leetcode.com/problems/design-circular-queue) | Fixed-size circular buffer |
| Circular Deque | Medium | [LeetCode 641](https://leetcode.com/problems/design-circular-deque) | Deque with wrap-around |
| Insert into Sorted Circular | Medium | [LeetCode 708](https://leetcode.com/problems/insert-into-a-sorted-circular-linked-list) | Handle wrap-around insertion |
| Linked List Cycle | Easy | [LeetCode 141](https://leetcode.com/problems/linked-list-cycle) | Detect if list is circular |
| Find Winner (Josephus) | Medium | [LeetCode 1823](https://leetcode.com/problems/find-the-winner-of-the-circular-game) | Classic Josephus problem |

### Recommended Practice Order

1. Start with Design Circular Queue for basic operations
2. Move to Insert into Sorted Circular for complex pointer work
3. Try Find the Winner for Josephus problem

## Related Topics

- [Singly Linked List](./01-singly-linked-list.md) - Base structure
- [Doubly Linked List](./02-doubly-linked-list.md) - Bidirectional circular
- [Fast and Slow Pointers](./04-fast-slow-pointers.md) - Cycle detection
