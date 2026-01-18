# LRU Cache

## Overview

An LRU (Least Recently Used) Cache is a data structure that maintains a fixed-size collection of items and evicts the least recently accessed item when the cache is full. It combines a hash map for O(1) lookups with a doubly linked list for O(1) insertion, deletion, and reordering.

The LRU cache is one of the most frequently asked data structure design questions in technical interviews. It tests your ability to combine two data structures to achieve optimal performance for all operations. Understanding LRU is essential for system design interviews as well, where caching strategies are commonly discussed.

In real systems, LRU caches are used in database buffer pools, web browser caches, CDN caches, and operating system page replacement algorithms. The pattern is so common that Python provides `OrderedDict` which can implement LRU cache functionality directly.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Get | O(1) | O(1) | O(1) | O(1) |
| Put | O(1) | O(1) | O(1) | O(1) |
| Delete | O(1) | O(1) | O(1) | O(1) |
| Space | - | - | - | O(capacity) |

**Analysis:**
- Hash map provides O(1) key lookup
- Doubly linked list provides O(1) removal and insertion at ends
- Combined, all operations are O(1)
- Space is bounded by capacity, storing key-value pairs twice (map + list)

## Key Concepts

### Hash Map + Doubly Linked List

The key insight is combining two data structures:
- **Hash Map:** key → node in linked list (O(1) access to any item)
- **Doubly Linked List:** maintains order by recency (O(1) reordering)

### Most/Least Recently Used

- Most recently used item at the head of the list
- Least recently used item at the tail
- On access: move node to head
- On eviction: remove from tail

### Sentinel Nodes

Using dummy head and tail nodes simplifies edge cases by eliminating null checks when the list is empty or has one element.

### OrderedDict in Python

Python's `collections.OrderedDict` remembers insertion order and provides `move_to_end()` for O(1) reordering, making it ideal for LRU implementation.

## Implementation

```python
class ListNode:
    """Doubly linked list node for LRU Cache."""

    def __init__(self, key: int = 0, val: int = 0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None


class LRUCache:
    """
    LRU Cache implementation using hash map + doubly linked list.

    All operations are O(1) time complexity.
    """

    def __init__(self, capacity: int):
        """
        Initialize LRU Cache with given capacity.

        Args:
            capacity: Maximum number of items to store
        """
        self.capacity = capacity
        self.cache = {}  # key -> ListNode

        # Sentinel nodes (dummy head and tail)
        self.head = ListNode()
        self.tail = ListNode()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: ListNode) -> None:
        """Remove a node from the doubly linked list."""
        prev_node = node.prev
        next_node = node.next
        prev_node.next = next_node
        next_node.prev = prev_node

    def _add_to_head(self, node: ListNode) -> None:
        """Add a node right after the head (most recently used)."""
        node.prev = self.head
        node.next = self.head.next
        self.head.next.prev = node
        self.head.next = node

    def _move_to_head(self, node: ListNode) -> None:
        """Move existing node to head (mark as most recently used)."""
        self._remove(node)
        self._add_to_head(node)

    def _pop_tail(self) -> ListNode:
        """Remove and return the least recently used node."""
        lru = self.tail.prev
        self._remove(lru)
        return lru

    def get(self, key: int) -> int:
        """
        Get value for key, marking it as most recently used.

        Args:
            key: Key to look up

        Returns:
            Value if found, -1 otherwise
        """
        if key not in self.cache:
            return -1

        node = self.cache[key]
        self._move_to_head(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        """
        Add or update key-value pair.
        If capacity exceeded, evict least recently used item.

        Args:
            key: Key to insert/update
            value: Value to store
        """
        if key in self.cache:
            # Update existing node
            node = self.cache[key]
            node.val = value
            self._move_to_head(node)
        else:
            # Create new node
            node = ListNode(key, value)
            self.cache[key] = node
            self._add_to_head(node)

            if len(self.cache) > self.capacity:
                # Evict LRU
                lru = self._pop_tail()
                del self.cache[lru.key]


class LRUCacheOrderedDict:
    """
    LRU Cache using Python's OrderedDict.
    Cleaner but slightly less educational.
    """

    def __init__(self, capacity: int):
        from collections import OrderedDict
        self.capacity = capacity
        self.cache = OrderedDict()

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        # Move to end (most recently used)
        self.cache.move_to_end(key)
        return self.cache[key]

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            # Update and move to end
            self.cache.move_to_end(key)
        self.cache[key] = value

        if len(self.cache) > self.capacity:
            # Remove first item (least recently used)
            self.cache.popitem(last=False)


class LRUCacheWithTTL:
    """LRU Cache with time-to-live for each entry."""

    def __init__(self, capacity: int, default_ttl: float = float('inf')):
        import time
        from collections import OrderedDict
        self.capacity = capacity
        self.default_ttl = default_ttl
        self.cache = OrderedDict()  # key -> (value, expiry_time)
        self._time = time.time

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1

        value, expiry = self.cache[key]
        if self._time() > expiry:
            # Expired
            del self.cache[key]
            return -1

        self.cache.move_to_end(key)
        return value

    def put(self, key: int, value: int, ttl: float = None) -> None:
        if ttl is None:
            ttl = self.default_ttl

        expiry = self._time() + ttl
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = (value, expiry)

        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)
```

### Variations

```python
from functools import lru_cache

# Python's built-in LRU cache decorator
@lru_cache(maxsize=128)
def expensive_computation(x: int) -> int:
    """Function with automatic LRU caching."""
    # Expensive computation here
    return x * x

# Clear cache
expensive_computation.cache_clear()

# Get cache info
print(expensive_computation.cache_info())
```

## Common Patterns

### Pattern 1: Get and Put with Eviction
**When to use:** Classic LRU cache problem where you need fixed-size cache.

**Approach:**
1. Hash map for O(1) key lookup
2. Doubly linked list for recency order
3. On get: move to head
4. On put: add to head, evict from tail if full

**Example problems:** LRU Cache, Design Most Recently Used Queue

### Pattern 2: Using Python's OrderedDict
**When to use:** When code clarity matters more than understanding internals.

**Approach:**
1. Use OrderedDict which maintains insertion order
2. move_to_end() for marking as recently used
3. popitem(last=False) for evicting LRU

**Example problems:** Quick implementations, prototyping

### Pattern 3: Cache with TTL
**When to use:** Items should expire after a certain time regardless of access.

**Approach:**
1. Store (value, expiry_time) pairs
2. Check expiry on get
3. Lazy deletion (only remove on access)

**Example problems:** System design, rate limiters

### Pattern 4: Bounded Cache with Callbacks
**When to use:** Need to perform cleanup when items are evicted.

**Approach:**
1. Store eviction callback
2. Call callback when item is evicted
3. Useful for closing connections, releasing resources

**Example problems:** Connection pools, file handle caches

## Interview Tips

### Questions to Ask the Interviewer
- What should get() return for missing keys? (-1 or None?)
- Are keys always integers or can they be strings?
- Do we need thread safety?
- Should the cache support deletion of specific keys?

### Common Mistakes to Avoid
- Forgetting to update the map when removing from list
- Not handling the case where capacity is 0
- Missing the node's key when evicting (needed to remove from map)
- Off-by-one in capacity check (> vs >=)

### Optimization Opportunities
- Use sentinel nodes to simplify edge cases
- Consider thread-safe implementation with locks
- For read-heavy workloads, consider read-write locks
- Sharded LRU for better concurrency

### What Interviewers Look For
- Understanding why both hash map and linked list are needed
- Clean separation of list operations
- Correct handling of all cases (update, insert, evict)
- Ability to discuss real-world considerations

## Corner Cases

- **Capacity 0:** Every put should not store anything (or handle as error)
- **Get missing key:** Return -1 or specified default
- **Update existing key:** Should update value AND mark as recently used
- **Single capacity:** Only one item stored, each put evicts previous
- **Duplicate puts:** Second put should update, not add duplicate
- **Get after eviction:** Key should not be found

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| LRU Cache | Medium | [LeetCode 146](https://leetcode.com/problems/lru-cache) | Classic implementation |
| Design Most Recently Used Queue | Medium | [LeetCode 1756](https://leetcode.com/problems/design-most-recently-used-queue) | Variation |
| Design Browser History | Medium | [LeetCode 1472](https://leetcode.com/problems/design-browser-history) | Similar doubly linked list |
| All O`one Data Structure | Hard | [LeetCode 432](https://leetcode.com/problems/all-oone-data-structure) | Related design |
| Design In-Memory File System | Hard | [LeetCode 588](https://leetcode.com/problems/design-in-memory-file-system) | Cache + trie |

### Recommended Practice Order
1. Start with LRU Cache to master the basic pattern
2. Move to Design Browser History for similar techniques
3. Challenge yourself with All O`one Data Structure for advanced design

## Related Topics

- [LFU Cache](./05-lfu-cache.md) - Frequency-based eviction
- [Hashing](../04-hashing/README.md) - Hash map fundamentals
- [Linked Lists](../05-linked-lists/README.md) - Doubly linked list operations
- [Interview Patterns](../20-interview-patterns/README.md) - Design patterns
