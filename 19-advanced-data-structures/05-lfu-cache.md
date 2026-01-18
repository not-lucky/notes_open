# LFU Cache

## Overview

An LFU (Least Frequently Used) Cache is a data structure that evicts the item with the lowest access frequency when the cache is full. If multiple items have the same lowest frequency, it evicts the least recently used among them (breaking ties with LRU ordering).

LFU cache is more complex than LRU because it must track both access frequency and recency. It requires multiple linked lists (one per frequency) and hash maps to achieve O(1) operations. This makes it a challenging interview question that tests your ability to combine multiple data structures.

In practice, LFU is used when access patterns have temporal locality - some items are consistently accessed more than others. It's used in database buffer pools, CDNs, and CPU caches. However, LRU is often preferred for its simplicity unless the workload specifically benefits from frequency tracking.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Get | O(1) | O(1) | O(1) | O(1) |
| Put | O(1) | O(1) | O(1) | O(1) |
| Space | - | - | - | O(capacity) |

**Analysis:**
- Three hash maps provide O(1) access to keys, nodes, and frequency lists
- Doubly linked lists at each frequency allow O(1) insertion/removal
- Tracking minimum frequency avoids scanning all frequencies
- Total space is O(capacity) with constant overhead per entry

## Key Concepts

### Frequency Tracking

Each item has an access counter that increments on get or put. Items are grouped by their frequency in separate linked lists.

### Minimum Frequency

Track the minimum frequency to know which list to evict from. Update min when:
- New item added (min becomes 1)
- Item at min frequency is accessed (check if that frequency list is empty)

### Three Hash Maps

1. **key → node:** Find any item in O(1)
2. **frequency → doubly linked list:** Find all items with same frequency
3. **key → frequency:** Track each item's current frequency

### LRU Within Same Frequency

When multiple items have the same frequency, we need LRU ordering within that frequency group. This is achieved by maintaining each frequency's list in LRU order.

## Implementation

```python
class ListNode:
    """Node for doubly linked list in LFU Cache."""

    def __init__(self, key: int = 0, val: int = 0):
        self.key = key
        self.val = val
        self.freq = 1  # Initial frequency
        self.prev = None
        self.next = None


class DoublyLinkedList:
    """
    Doubly linked list with sentinel nodes.
    Maintains items in LRU order (head = MRU, tail = LRU).
    """

    def __init__(self):
        self.head = ListNode()  # Dummy head
        self.tail = ListNode()  # Dummy tail
        self.head.next = self.tail
        self.tail.prev = self.head
        self.size = 0

    def add_to_head(self, node: ListNode) -> None:
        """Add node after head (most recently used)."""
        node.prev = self.head
        node.next = self.head.next
        self.head.next.prev = node
        self.head.next = node
        self.size += 1

    def remove(self, node: ListNode) -> None:
        """Remove a specific node."""
        node.prev.next = node.next
        node.next.prev = node.prev
        self.size -= 1

    def remove_tail(self) -> ListNode:
        """Remove and return the LRU node (before dummy tail)."""
        if self.size == 0:
            return None
        node = self.tail.prev
        self.remove(node)
        return node

    def is_empty(self) -> bool:
        return self.size == 0


class LFUCache:
    """
    LFU Cache with O(1) get and put operations.

    Uses:
    - Hash map: key -> node
    - Hash map: frequency -> doubly linked list
    - Track minimum frequency for O(1) eviction
    """

    def __init__(self, capacity: int):
        """
        Initialize LFU Cache.

        Args:
            capacity: Maximum number of items
        """
        self.capacity = capacity
        self.min_freq = 0
        self.key_to_node = {}  # key -> ListNode
        self.freq_to_list = {}  # frequency -> DoublyLinkedList

    def _update_freq(self, node: ListNode) -> None:
        """
        Increment node's frequency and move to appropriate list.
        """
        old_freq = node.freq
        new_freq = old_freq + 1
        node.freq = new_freq

        # Remove from old frequency list
        self.freq_to_list[old_freq].remove(node)

        # If old frequency list is empty and was min, update min
        if self.freq_to_list[old_freq].is_empty():
            del self.freq_to_list[old_freq]
            if self.min_freq == old_freq:
                self.min_freq = new_freq

        # Add to new frequency list
        if new_freq not in self.freq_to_list:
            self.freq_to_list[new_freq] = DoublyLinkedList()
        self.freq_to_list[new_freq].add_to_head(node)

    def get(self, key: int) -> int:
        """
        Get value for key, incrementing its frequency.

        Args:
            key: Key to look up

        Returns:
            Value if found, -1 otherwise
        """
        if key not in self.key_to_node:
            return -1

        node = self.key_to_node[key]
        self._update_freq(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        """
        Add or update key-value pair.
        Evict LFU item if capacity exceeded.

        Args:
            key: Key to insert/update
            value: Value to store
        """
        if self.capacity <= 0:
            return

        if key in self.key_to_node:
            # Update existing
            node = self.key_to_node[key]
            node.val = value
            self._update_freq(node)
        else:
            # Check capacity
            if len(self.key_to_node) >= self.capacity:
                # Evict LFU (and LRU within that frequency)
                lfu_list = self.freq_to_list[self.min_freq]
                lfu_node = lfu_list.remove_tail()
                del self.key_to_node[lfu_node.key]

                if lfu_list.is_empty():
                    del self.freq_to_list[self.min_freq]

            # Add new node with frequency 1
            node = ListNode(key, value)
            self.key_to_node[key] = node

            if 1 not in self.freq_to_list:
                self.freq_to_list[1] = DoublyLinkedList()
            self.freq_to_list[1].add_to_head(node)

            self.min_freq = 1  # New item always has freq 1


class LFUCacheSimple:
    """
    Simplified LFU using Python's OrderedDict.
    Slightly less efficient but cleaner code.
    """

    def __init__(self, capacity: int):
        from collections import OrderedDict, defaultdict
        self.capacity = capacity
        self.min_freq = 0
        self.key_to_val_freq = {}  # key -> (value, frequency)
        self.freq_to_keys = defaultdict(OrderedDict)  # freq -> OrderedDict of keys

    def get(self, key: int) -> int:
        if key not in self.key_to_val_freq:
            return -1

        val, freq = self.key_to_val_freq[key]

        # Remove from current frequency
        del self.freq_to_keys[freq][key]
        if not self.freq_to_keys[freq]:
            del self.freq_to_keys[freq]
            if self.min_freq == freq:
                self.min_freq += 1

        # Add to new frequency
        new_freq = freq + 1
        self.key_to_val_freq[key] = (val, new_freq)
        self.freq_to_keys[new_freq][key] = None

        return val

    def put(self, key: int, value: int) -> None:
        if self.capacity <= 0:
            return

        if key in self.key_to_val_freq:
            self.key_to_val_freq[key] = (value, self.key_to_val_freq[key][1])
            self.get(key)  # Update frequency
            return

        if len(self.key_to_val_freq) >= self.capacity:
            # Evict LFU key
            evict_key, _ = self.freq_to_keys[self.min_freq].popitem(last=False)
            del self.key_to_val_freq[evict_key]
            if not self.freq_to_keys[self.min_freq]:
                del self.freq_to_keys[self.min_freq]

        self.key_to_val_freq[key] = (value, 1)
        self.freq_to_keys[1][key] = None
        self.min_freq = 1
```

### Variations

```python
class LFUCacheWithDecay:
    """
    LFU Cache with frequency decay over time.
    Prevents old items from staying forever due to historical frequency.
    """

    def __init__(self, capacity: int, decay_factor: float = 0.5):
        from collections import defaultdict
        import time
        self.capacity = capacity
        self.decay_factor = decay_factor
        self.key_to_val = {}
        self.key_to_freq = {}
        self.last_access_time = {}
        self._time = time.time

    def _get_effective_freq(self, key: int) -> float:
        """Calculate frequency with time decay."""
        base_freq = self.key_to_freq.get(key, 0)
        last_time = self.last_access_time.get(key, self._time())
        time_passed = self._time() - last_time
        return base_freq * (self.decay_factor ** time_passed)

    # ... implement get/put with decay consideration
```

## Common Patterns

### Pattern 1: Basic LFU with LRU Tie-Breaking
**When to use:** Need to evict least frequently used, with LRU for ties.

**Approach:**
1. Track frequency per key
2. Group keys by frequency in ordered lists
3. Evict from tail of minimum frequency list
4. Update min_freq on insertions and access

**Example problems:** LFU Cache

### Pattern 2: Frequency Counting
**When to use:** Need to track access patterns without eviction.

**Approach:**
1. Simple hash map for frequencies
2. No linked lists needed
3. Find min when needed (or track separately)

**Example problems:** Most Frequent Element, Top K Frequent

### Pattern 3: LFU with TTL
**When to use:** Items should expire regardless of frequency.

**Approach:**
1. Track expiry time per item
2. Check expiry on access
3. Evict expired items proactively or lazily

**Example problems:** System design caches

## Interview Tips

### Questions to Ask the Interviewer
- What's the expected access pattern (some items much more frequent)?
- Should ties be broken by LRU or insertion order?
- Is thread safety required?
- What's the expected ratio of gets to puts?

### Common Mistakes to Avoid
- Not updating min_freq when its list becomes empty
- Forgetting to reset min_freq to 1 on new insertions
- Not handling capacity = 0 case
- Mixing up frequency increments on get vs put

### Optimization Opportunities
- For small capacity, simpler O(n) eviction might be acceptable
- Consider LRU if access patterns don't show frequency differences
- Sharding for concurrent access
- Decay mechanism to prevent stale high-frequency items

### What Interviewers Look For
- Understanding of multiple data structure combination
- Correct min_freq tracking
- Clean separation of concerns
- Ability to discuss trade-offs vs LRU

## Corner Cases

- **Capacity 0:** All operations should be no-ops
- **Same key put multiple times:** Update value, increment frequency
- **Get then put same key:** Two frequency increments
- **All items same frequency:** Use LRU within that frequency
- **Evict immediately after insert:** When capacity = 1

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| LFU Cache | Hard | [LeetCode 460](https://leetcode.com/problems/lfu-cache) | The classic problem |
| LRU Cache | Medium | [LeetCode 146](https://leetcode.com/problems/lru-cache) | Simpler prerequisite |
| All O`one Data Structure | Hard | [LeetCode 432](https://leetcode.com/problems/all-oone-data-structure) | Related min/max tracking |
| Design A Leaderboard | Medium | [LeetCode 1244](https://leetcode.com/problems/design-a-leaderboard) | Score tracking |

### Recommended Practice Order
1. Master LRU Cache first as prerequisite
2. Then tackle LFU Cache
3. Challenge yourself with All O`one for similar techniques

## Related Topics

- [LRU Cache](./04-lru-cache.md) - Simpler recency-based eviction
- [Hashing](../04-hashing/README.md) - Hash map fundamentals
- [Linked Lists](../05-linked-lists/README.md) - Doubly linked list operations
- [Heaps](../09-heaps/README.md) - Alternative for min-frequency tracking
