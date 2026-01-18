# Doubly Linked List

## Overview

A doubly linked list is a linked list where each node contains a reference to both the next and previous nodes. This bidirectional linkage enables traversal in both directions and allows O(1) deletion of any node when you have a direct reference to it.

The ability to traverse backward and delete from the end efficiently makes doubly linked lists ideal for implementing data structures like LRU caches and deques. Interview problems often use doubly linked lists when operations need to work from both ends or when random node deletion is required.

While doubly linked lists use more memory than singly linked lists (one extra pointer per node), the trade-off is worthwhile when backward traversal or efficient deletion is needed. Understanding when to choose doubly over singly linked lists is an important design consideration.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Access by index | O(n) | O(n) | O(n) | O(1) |
| Search | O(1) | O(n) | O(n) | O(1) |
| Insert at head | O(1) | O(1) | O(1) | O(1) |
| Insert at tail | O(1) | O(1) | O(1) | O(1) |
| Delete at head | O(1) | O(1) | O(1) | O(1) |
| Delete at tail | O(1) | O(1) | O(1) | O(1) |
| Delete given node | O(1) | O(1) | O(1) | O(1) |

**Analysis:**
- Both head and tail operations are O(1) due to bidirectional pointers
- Deleting a specific node is O(1) when you have direct reference to it
- Search is still O(n) as we must traverse to find the node
- Space overhead is 2 pointers per node instead of 1

## Key Concepts

### Node Structure

```python
class DoublyListNode:
    """
    A node in a doubly linked list.

           ┌───────┬───────┬───────┐
    Node:  │ prev  │  val  │ next  │
           └───┼───┴───────┴───┼───┘
               ↓               ↓
         (prev node)      (next node)
    """

    def __init__(self, val: int = 0):
        self.val = val
        self.prev = None
        self.next = None
```

### Bidirectional Links

```
                    head                                       tail
                      ↓                                          ↓
    None ← ┌───┬───┬───┐   ┌───┬───┬───┐   ┌───┬───┬───┐   ┌───┬───┬───┐ → None
           │ / │ 1 │ ──┼──→│ ← │ 2 │ ──┼──→│ ← │ 3 │ ──┼──→│ ← │ 4 │ / │
           └───┴───┴───┘   └───┴───┴───┘   └───┴───┴───┘   └───┴───┴───┘
```

- Each node points to both neighbors
- head.prev = None, tail.next = None
- Any node can reach any other by traversing in either direction

### Insertion Visualization

```
Insert 2.5 between 2 and 3:

Before:
    [2] ⟷ [3]

After:
    [2] ⟷ [2.5] ⟷ [3]

Steps:
1. new.prev = node2
2. new.next = node3
3. node2.next = new
4. node3.prev = new
```

### Deletion Visualization

```
Delete node 2:

Before:
    [1] ⟷ [2] ⟷ [3]

After:
    [1] ⟷ [3]

Steps:
1. node2.prev.next = node2.next  (1.next = 3)
2. node2.next.prev = node2.prev  (3.prev = 1)
```

## Implementation

```python
class DoublyListNode:
    """Node for doubly linked list."""

    def __init__(self, val: int = 0):
        self.val = val
        self.prev = None
        self.next = None


class DoublyLinkedList:
    """
    A doubly linked list with head and tail pointers.

    Supports O(1) operations at both ends and O(1) deletion
    of any node given a direct reference.

    Example:
        >>> dll = DoublyLinkedList()
        >>> dll.append(1)
        >>> dll.append(2)
        >>> dll.prepend(0)
        >>> dll.to_list()
        [0, 1, 2]
    """

    def __init__(self):
        # Use sentinel nodes to simplify edge cases
        self.head = DoublyListNode(0)  # Dummy head
        self.tail = DoublyListNode(0)  # Dummy tail
        self.head.next = self.tail
        self.tail.prev = self.head
        self.size = 0

    def is_empty(self) -> bool:
        """Check if list is empty. O(1)"""
        return self.size == 0

    def prepend(self, val: int) -> DoublyListNode:
        """
        Insert at the beginning (after dummy head). O(1)

        Returns the new node for potential future operations.
        """
        return self._insert_after(self.head, val)

    def append(self, val: int) -> DoublyListNode:
        """
        Insert at the end (before dummy tail). O(1)

        Returns the new node for potential future operations.
        """
        return self._insert_after(self.tail.prev, val)

    def _insert_after(self, node: DoublyListNode, val: int) -> DoublyListNode:
        """
        Insert new node after given node. O(1)

               node        node.next
                 ↓             ↓
        Before: [A] ⟷ [B]

                node   new_node   node.next
                 ↓        ↓          ↓
        After:  [A] ⟷ [new] ⟷ [B]
        """
        new_node = DoublyListNode(val)

        # Set new node's pointers
        new_node.prev = node
        new_node.next = node.next

        # Update surrounding nodes' pointers
        node.next.prev = new_node
        node.next = new_node

        self.size += 1
        return new_node

    def delete_node(self, node: DoublyListNode) -> int:
        """
        Delete a specific node. O(1)

        Assumes node is in this list and is not a sentinel.
        Returns the deleted value.

        Before: [A] ⟷ [node] ⟷ [B]
        After:  [A] ⟷ [B]
        """
        # Skip the node by linking its neighbors
        node.prev.next = node.next
        node.next.prev = node.prev

        self.size -= 1
        return node.val

    def delete_head(self) -> int:
        """Delete and return first element. O(1)"""
        if self.is_empty():
            raise IndexError("Delete from empty list")
        return self.delete_node(self.head.next)

    def delete_tail(self) -> int:
        """Delete and return last element. O(1)"""
        if self.is_empty():
            raise IndexError("Delete from empty list")
        return self.delete_node(self.tail.prev)

    def get_head(self) -> DoublyListNode:
        """Get first real node (not sentinel). O(1)"""
        if self.is_empty():
            return None
        return self.head.next

    def get_tail(self) -> DoublyListNode:
        """Get last real node (not sentinel). O(1)"""
        if self.is_empty():
            return None
        return self.tail.prev

    def move_to_head(self, node: DoublyListNode) -> None:
        """
        Move existing node to front. O(1)

        Useful for LRU cache operations.
        """
        self.delete_node(node)
        self._insert_after(self.head, node.val)

    def move_to_tail(self, node: DoublyListNode) -> None:
        """Move existing node to back. O(1)"""
        self.delete_node(node)
        self._insert_after(self.tail.prev, node.val)

    def to_list(self) -> list:
        """Convert to Python list (forward). O(n)"""
        result = []
        current = self.head.next
        while current != self.tail:
            result.append(current.val)
            current = current.next
        return result

    def to_list_reverse(self) -> list:
        """Convert to Python list (backward). O(n)"""
        result = []
        current = self.tail.prev
        while current != self.head:
            result.append(current.val)
            current = current.prev
        return result

    def __len__(self) -> int:
        return self.size

    def __str__(self) -> str:
        if self.is_empty():
            return "Empty List"
        values = self.to_list()
        return " ⟷ ".join(map(str, values))
```

### Without Sentinel Nodes

```python
class DoublyLinkedListNoSentinel:
    """
    Doubly linked list without sentinel nodes.

    More memory efficient but requires more edge case handling.
    """

    def __init__(self):
        self.head = None
        self.tail = None
        self.size = 0

    def prepend(self, val: int) -> None:
        """Insert at beginning. O(1)"""
        new_node = DoublyListNode(val)

        if self.head is None:
            # Empty list
            self.head = new_node
            self.tail = new_node
        else:
            new_node.next = self.head
            self.head.prev = new_node
            self.head = new_node

        self.size += 1

    def append(self, val: int) -> None:
        """Insert at end. O(1)"""
        new_node = DoublyListNode(val)

        if self.tail is None:
            # Empty list
            self.head = new_node
            self.tail = new_node
        else:
            new_node.prev = self.tail
            self.tail.next = new_node
            self.tail = new_node

        self.size += 1

    def delete_node(self, node: DoublyListNode) -> int:
        """Delete specific node. O(1)"""
        # Handle head
        if node.prev is None:
            self.head = node.next
        else:
            node.prev.next = node.next

        # Handle tail
        if node.next is None:
            self.tail = node.prev
        else:
            node.next.prev = node.prev

        self.size -= 1
        return node.val
```

## Common Patterns

### Pattern 1: LRU Cache (Least Recently Used)

**When to use:** Cache with size limit that evicts least recently used items

**Approach:**
1. Use doubly linked list for O(1) reordering
2. Use hash map for O(1) key lookup
3. Most recent at head, least recent at tail

```python
class LRUCache:
    """
    LRU Cache using doubly linked list + hash map.

    get(key): O(1) - Move to front
    put(key, value): O(1) - Add to front, evict from back if needed
    """

    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}  # key -> node

        # Sentinel nodes
        self.head = DoublyListNode(0)  # Most recent
        self.tail = DoublyListNode(0)  # Least recent
        self.head.next = self.tail
        self.tail.prev = self.head

    def _add_to_front(self, node):
        """Add node right after head."""
        node.prev = self.head
        node.next = self.head.next
        self.head.next.prev = node
        self.head.next = node

    def _remove_node(self, node):
        """Remove node from its current position."""
        node.prev.next = node.next
        node.next.prev = node.prev

    def _move_to_front(self, node):
        """Move existing node to front (most recent)."""
        self._remove_node(node)
        self._add_to_front(node)

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1

        node = self.cache[key]
        self._move_to_front(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            # Update existing
            node = self.cache[key]
            node.val = value
            self._move_to_front(node)
        else:
            # Add new
            node = DoublyListNode(value)
            node.key = key  # Store key for eviction
            self.cache[key] = node
            self._add_to_front(node)

            # Evict if over capacity
            if len(self.cache) > self.capacity:
                lru = self.tail.prev
                self._remove_node(lru)
                del self.cache[lru.key]
```

### Pattern 2: Reverse Traversal

**When to use:** When you need to process elements from end to beginning

**Approach:**
1. Start from tail
2. Use prev pointers to move backward

```python
def find_kth_from_end(head: DoublyListNode, k: int) -> DoublyListNode:
    """
    Find kth node from end using backward traversal.

    With doubly linked list, we can just traverse backward k steps.
    """
    # Find tail first
    current = head
    while current.next:
        current = current.next

    # Go back k-1 steps
    for _ in range(k - 1):
        if current.prev is None:
            return None  # k is larger than list length
        current = current.prev

    return current
```

### Pattern 3: Flatten Multi-Level List

**When to use:** Lists with child pointers that need flattening

**Approach:**
1. When child is found, insert child list after current
2. Connect tail of child list to original next
3. Continue traversal

```python
class Node:
    def __init__(self, val):
        self.val = val
        self.prev = None
        self.next = None
        self.child = None  # Points to another doubly linked list


def flatten(head: Node) -> Node:
    """Flatten multi-level doubly linked list."""
    if not head:
        return None

    current = head
    while current:
        if current.child:
            # Find tail of child list
            child_tail = current.child
            while child_tail.next:
                child_tail = child_tail.next

            # Connect child list
            next_node = current.next

            # Insert child after current
            current.next = current.child
            current.child.prev = current
            current.child = None

            # Connect tail to next
            if next_node:
                child_tail.next = next_node
                next_node.prev = child_tail

        current = current.next

    return head
```

## Interview Tips

### Questions to Ask the Interviewer

- "Can I use sentinel nodes to simplify edge cases?"
- "Should I track size, or is length needed separately?"
- "Are node deletions by reference or by value?"
- "Is this for an LRU cache or similar use case?"

### Common Mistakes to Avoid

- **Forgetting to update both pointers:** Must update both prev and next
- **Wrong pointer order:** Update new node's pointers before surrounding nodes
- **Sentinel confusion:** Remember sentinels aren't real data nodes
- **Not handling single node:** When head and tail are the same real node

### Optimization Opportunities

- Use sentinel nodes to eliminate edge case checks
- Store node references in hash map for O(1) access by key
- Track size to avoid O(n) length calculation
- Consider if doubly linked is really needed vs singly linked

### What Interviewers Look For

- Correct bidirectional pointer manipulation
- Understanding of when doubly vs singly linked is appropriate
- Clean implementation of move/delete operations
- Proper memory management (in relevant languages)

## Corner Cases

- **Empty list:** No real nodes between sentinels
- **Single node:** prev = head sentinel, next = tail sentinel
- **Delete only node:** List becomes empty
- **Insert into empty list:** First real node added
- **Move to current position:** Node already at head/tail
- **Sentinel access:** Never return or delete sentinel nodes

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Design Linked List | Medium | [LeetCode 707](https://leetcode.com/problems/design-linked-list) | Implement doubly linked list |
| LRU Cache | Medium | [LeetCode 146](https://leetcode.com/problems/lru-cache) | Classic DLL + hash map |
| Flatten Multilevel List | Medium | [LeetCode 430](https://leetcode.com/problems/flatten-a-multilevel-doubly-linked-list) | Handle child pointers |
| Design Browser History | Medium | [LeetCode 1472](https://leetcode.com/problems/design-browser-history) | Back/forward navigation |
| All O'one Data Structure | Hard | [LeetCode 432](https://leetcode.com/problems/all-oone-data-structure) | DLL + hash map |

### Recommended Practice Order

1. Start with Design Linked List to implement from scratch
2. Move to LRU Cache for the classic interview question
3. Try Flatten Multilevel List for complex pointer manipulation

## Related Topics

- [Singly Linked List](./01-singly-linked-list.md) - Simpler structure comparison
- [Remove Operations](./08-remove-operations.md) - Deletion patterns
- [Hash Map Usage](../04-hashing/04-hash-map-usage.md) - Often paired with DLL for O(1) lookup
