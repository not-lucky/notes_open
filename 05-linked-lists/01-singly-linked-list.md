# Singly Linked List

## Overview

A singly linked list is a linear data structure where each element (node) contains data and a reference (pointer) to the next node in the sequence. Unlike arrays, linked lists don't store elements in contiguous memory locations, which enables efficient insertions and deletions at the cost of slower random access.

Singly linked lists are fundamental to understanding more complex data structures. They appear frequently in coding interviews because they test your ability to manipulate pointers, handle edge cases, and think about memory. Many interviewers use linked list problems as a baseline assessment of programming competency.

The "singly" in singly linked list means each node only knows about the next node, not the previous one. This simplicity makes them memory-efficient but limits certain operations like backward traversal or efficient tail deletion.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Access by index | O(n) | O(n) | O(n) | O(1) |
| Search | O(1) | O(n) | O(n) | O(1) |
| Insert at head | O(1) | O(1) | O(1) | O(1) |
| Insert at tail | O(1)* | O(n) | O(n) | O(1) |
| Insert at position | O(1) | O(n) | O(n) | O(1) |
| Delete at head | O(1) | O(1) | O(1) | O(1) |
| Delete at tail | O(n) | O(n) | O(n) | O(1) |
| Delete by value | O(1) | O(n) | O(n) | O(1) |

*O(1) if tail pointer is maintained

**Analysis:**
- Access requires traversal from head: O(n) since we can't jump to index
- Head operations are O(1) because we only update the head pointer
- Tail operations require traversal to find the previous node (singly linked)
- Space is O(n) for n nodes; individual operations use O(1) extra space

## Key Concepts

### Node Structure

Each node contains two parts: data and a pointer to the next node.

```python
class ListNode:
    """
    A node in a singly linked list.

           ┌───────┬───────┐
    Node:  │ val   │ next ─┼──> (next node or None)
           └───────┴───────┘
    """

    def __init__(self, val: int = 0, next: 'ListNode' = None):
        self.val = val
        self.next = next
```

### Head and Tail Pointers

```
    head                                    tail
      ↓                                       ↓
    ┌───┬───┐    ┌───┬───┐    ┌───┬───┐    ┌───┬───┐
    │ 1 │ ──┼───>│ 2 │ ──┼───>│ 3 │ ──┼───>│ 4 │ / │
    └───┴───┘    └───┴───┘    └───┴───┘    └───┴───┘
```

- **head**: Points to the first node (None if list is empty)
- **tail**: Optional pointer to last node for O(1) append
- The last node's `next` is None (represented as `/` above)

### Traversal Pattern

```python
def traverse(head: ListNode) -> None:
    """Basic traversal pattern used in most linked list operations."""
    current = head
    while current:
        # Process current node
        print(current.val)
        # Move to next node
        current = current.next
```

## Implementation

```python
class ListNode:
    """Node for singly linked list."""

    def __init__(self, val: int = 0, next: 'ListNode' = None):
        self.val = val
        self.next = next


class SinglyLinkedList:
    """
    A singly linked list implementation with head and tail pointers.

    Supports standard operations: insert, delete, search, and traversal.
    Maintains tail pointer for O(1) append operations.

    Example:
        >>> ll = SinglyLinkedList()
        >>> ll.append(1)
        >>> ll.append(2)
        >>> ll.to_list()
        [1, 2]
    """

    def __init__(self):
        self.head = None
        self.tail = None
        self.size = 0

    def is_empty(self) -> bool:
        """Check if list is empty. O(1)"""
        return self.head is None

    def prepend(self, val: int) -> None:
        """
        Insert at the beginning. O(1)

        Before: head -> [2] -> [3] -> None
        After:  head -> [1] -> [2] -> [3] -> None
        """
        new_node = ListNode(val)
        new_node.next = self.head
        self.head = new_node

        # Update tail if list was empty
        if self.tail is None:
            self.tail = new_node

        self.size += 1

    def append(self, val: int) -> None:
        """
        Insert at the end. O(1) with tail pointer.

        Before: head -> [1] -> [2] -> None (tail at 2)
        After:  head -> [1] -> [2] -> [3] -> None (tail at 3)
        """
        new_node = ListNode(val)

        if self.is_empty():
            self.head = new_node
            self.tail = new_node
        else:
            self.tail.next = new_node
            self.tail = new_node

        self.size += 1

    def insert_at(self, index: int, val: int) -> bool:
        """
        Insert at specific index. O(n)

        Returns True if successful, False if index out of bounds.
        """
        if index < 0 or index > self.size:
            return False

        if index == 0:
            self.prepend(val)
            return True

        if index == self.size:
            self.append(val)
            return True

        # Traverse to node before insertion point
        new_node = ListNode(val)
        current = self.head
        for _ in range(index - 1):
            current = current.next

        # Insert: prev -> new_node -> current.next
        new_node.next = current.next
        current.next = new_node
        self.size += 1
        return True

    def delete_head(self) -> int:
        """
        Remove and return first element. O(1)

        Raises IndexError if list is empty.
        """
        if self.is_empty():
            raise IndexError("Delete from empty list")

        val = self.head.val
        self.head = self.head.next
        self.size -= 1

        # Update tail if list becomes empty
        if self.head is None:
            self.tail = None

        return val

    def delete_tail(self) -> int:
        """
        Remove and return last element. O(n)

        Must traverse to find second-to-last node.
        """
        if self.is_empty():
            raise IndexError("Delete from empty list")

        # Single element
        if self.head == self.tail:
            val = self.head.val
            self.head = None
            self.tail = None
            self.size -= 1
            return val

        # Traverse to second-to-last node
        current = self.head
        while current.next != self.tail:
            current = current.next

        val = self.tail.val
        current.next = None
        self.tail = current
        self.size -= 1
        return val

    def delete_value(self, val: int) -> bool:
        """
        Delete first occurrence of value. O(n)

        Returns True if found and deleted, False otherwise.
        """
        if self.is_empty():
            return False

        # Check head
        if self.head.val == val:
            self.delete_head()
            return True

        # Search for node before target
        current = self.head
        while current.next and current.next.val != val:
            current = current.next

        if current.next is None:
            return False  # Not found

        # Delete current.next
        if current.next == self.tail:
            self.tail = current
        current.next = current.next.next
        self.size -= 1
        return True

    def search(self, val: int) -> int:
        """
        Find index of value. O(n)

        Returns index if found, -1 otherwise.
        """
        current = self.head
        index = 0
        while current:
            if current.val == val:
                return index
            current = current.next
            index += 1
        return -1

    def get(self, index: int) -> int:
        """
        Get value at index. O(n)

        Raises IndexError if out of bounds.
        """
        if index < 0 or index >= self.size:
            raise IndexError("Index out of bounds")

        current = self.head
        for _ in range(index):
            current = current.next
        return current.val

    def to_list(self) -> list:
        """Convert to Python list for debugging. O(n)"""
        result = []
        current = self.head
        while current:
            result.append(current.val)
            current = current.next
        return result

    def __len__(self) -> int:
        return self.size

    def __str__(self) -> str:
        if self.is_empty():
            return "Empty List"
        values = self.to_list()
        return " -> ".join(map(str, values)) + " -> None"
```

### Helper Functions for Interview Problems

```python
def create_linked_list(values: list) -> ListNode:
    """Create a linked list from a list of values."""
    if not values:
        return None

    head = ListNode(values[0])
    current = head
    for val in values[1:]:
        current.next = ListNode(val)
        current = current.next

    return head


def linked_list_to_list(head: ListNode) -> list:
    """Convert linked list to Python list."""
    result = []
    while head:
        result.append(head.val)
        head = head.next
    return result


def print_linked_list(head: ListNode) -> None:
    """Print linked list in readable format."""
    values = []
    while head:
        values.append(str(head.val))
        head = head.next
    print(" -> ".join(values) + " -> None")
```

## Common Patterns

### Pattern 1: Dummy Head (Sentinel Node)

**When to use:** When operations might modify the head node

**Approach:**
1. Create a dummy node pointing to head
2. Perform operations
3. Return dummy.next as new head

```python
def delete_all_occurrences(head: ListNode, val: int) -> ListNode:
    """Delete all nodes with given value."""
    # Dummy handles case where head itself needs deletion
    dummy = ListNode(0)
    dummy.next = head

    current = dummy
    while current.next:
        if current.next.val == val:
            current.next = current.next.next  # Skip the node
        else:
            current = current.next

    return dummy.next
```

**Example problems:** Remove linked list elements, partition list

### Pattern 2: Previous Pointer Tracking

**When to use:** When you need to modify connections behind current node

**Approach:**
1. Track both previous and current pointers
2. Update prev.next to skip or insert nodes
3. Handle head separately or use dummy

```python
def insert_sorted(head: ListNode, val: int) -> ListNode:
    """Insert value into sorted linked list."""
    new_node = ListNode(val)

    # Insert at beginning
    if not head or val < head.val:
        new_node.next = head
        return new_node

    # Find insertion point
    prev = head
    current = head.next
    while current and current.val < val:
        prev = current
        current = current.next

    # Insert between prev and current
    prev.next = new_node
    new_node.next = current

    return head
```

### Pattern 3: Length Calculation First

**When to use:** When operation depends on list length

**Approach:**
1. First pass: count nodes
2. Second pass: perform operation at calculated position

```python
def find_middle(head: ListNode) -> ListNode:
    """Find middle node (second middle if even length)."""
    # Count length
    length = 0
    current = head
    while current:
        length += 1
        current = current.next

    # Find middle
    current = head
    for _ in range(length // 2):
        current = current.next

    return current
```

## Interview Tips

### Questions to Ask the Interviewer

- "Can the list be empty? How should I handle that?"
- "Are there duplicate values? Should I handle all or just first occurrence?"
- "Should I modify the list in place or create a new one?"
- "Is there a tail pointer available, or just head?"

### Common Mistakes to Avoid

- **Forgetting to update tail:** When deleting the last node
- **Losing reference to head:** Always keep a pointer to head if needed
- **Not handling empty list:** Check `if not head` first
- **Off-by-one in traversal:** Use `while current` vs `while current.next`
- **Memory leaks:** In languages with manual memory management

### Optimization Opportunities

- Maintain tail pointer for O(1) append
- Use dummy/sentinel nodes to simplify edge cases
- Consider doubly linked for O(1) tail deletion
- Track length to avoid repeated counting

### What Interviewers Look For

- Clean handling of edge cases (empty, single node)
- Correct pointer manipulation without losing nodes
- Understanding of time/space complexity trade-offs
- Ability to trace through algorithm step by step

## Corner Cases

- **Empty list (head = None):** Return None or handle appropriately
- **Single node:** May be both head and tail; deletion empties list
- **Duplicate values:** Clarify if delete first, last, or all
- **Circular reference (bug):** Infinite loop if cycle introduced
- **Delete head:** Need to return new head
- **Delete tail:** Need to update tail pointer and set new tail's next to None

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Reverse Linked List | Easy | [LeetCode 206](https://leetcode.com/problems/reverse-linked-list) | Fundamental pointer manipulation |
| Linked List Cycle | Easy | [LeetCode 141](https://leetcode.com/problems/linked-list-cycle) | Fast/slow pointer intro |
| Remove Linked List Elements | Easy | [LeetCode 203](https://leetcode.com/problems/remove-linked-list-elements) | Practice with dummy head |
| Middle of Linked List | Easy | [LeetCode 876](https://leetcode.com/problems/middle-of-the-linked-list) | Fast/slow or length calculation |
| Merge Two Sorted Lists | Easy | [LeetCode 21](https://leetcode.com/problems/merge-two-sorted-lists) | Dummy head pattern |
| Remove Duplicates from Sorted List | Easy | [LeetCode 83](https://leetcode.com/problems/remove-duplicates-from-sorted-list) | In-place modification |

### Recommended Practice Order

1. Start with Remove Linked List Elements to practice traversal
2. Move to Reverse Linked List for pointer manipulation
3. Try Merge Two Sorted Lists for the dummy head pattern

## Related Topics

- [Doubly Linked List](./02-doubly-linked-list.md) - Adding backward pointers
- [Fast and Slow Pointers](./04-fast-slow-pointers.md) - Efficient middle/cycle finding
- [Reverse Linked List](./05-reverse-linked-list.md) - Core manipulation technique
