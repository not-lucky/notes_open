# Skip List

## Overview

A Skip List is a probabilistic data structure that allows O(log n) average-case search, insertion, and deletion in a sorted sequence. It achieves this by maintaining multiple layers of linked lists, where each higher layer "skips" over more elements, enabling binary-search-like behavior in a linked list.

Skip Lists were invented by William Pugh in 1989 as a simpler alternative to balanced binary search trees. While BSTs require complex balancing operations (rotations), skip lists use randomization to maintain balance probabilistically. This makes them easier to implement while providing similar performance guarantees.

In interviews, skip lists appear in system design discussions (Redis uses skip lists for sorted sets) and occasionally in coding interviews. Understanding skip lists demonstrates knowledge of probabilistic data structures and trade-offs between implementation complexity and performance.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Search | O(1) | O(log n) | O(n) | O(1) |
| Insert | O(1) | O(log n) | O(n) | O(log n) |
| Delete | O(1) | O(log n) | O(n) | O(1) |
| Space | - | - | - | O(n) |

**Analysis:**
- Average case analysis: expected O(log n) levels, O(log n) steps per level
- Worst case O(n) is extremely rare with proper randomization
- Expected space is O(n) (each element appears in 1 + 1/2 + 1/4 + ... ≈ 2 levels on average)
- The probability of worst case decreases exponentially

## Key Concepts

### Multi-Level Structure

A skip list has multiple levels, numbered 0 (bottom) to k (top):
- Level 0 contains all elements in sorted order
- Each higher level contains a subset of elements
- Elements at level i appear at level i+1 with probability p (usually 0.5)

### Random Level Assignment

When inserting an element, randomly determine its height:
- Start at level 1
- Keep flipping coin; go up one level on heads
- Stop on tails or max level reached

This gives expected height of log(n) for the structure.

### Search Algorithm

Start at the highest level of the head node:
1. Move right while next element < target
2. Move down one level
3. Repeat until found or at level 0

### Express Lanes Analogy

Think of skip lists as express trains:
- Level 0 = local train (stops at every station)
- Level 1 = express (skips some stations)
- Level 2 = super express (skips even more)
- Searching = take express as far as possible, then switch to local

## Implementation

```python
import random


class SkipListNode:
    """Node in a skip list."""

    def __init__(self, key: int, val: int, level: int):
        self.key = key
        self.val = val
        # Forward pointers at each level
        self.forward = [None] * (level + 1)


class SkipList:
    """
    Skip List implementation with O(log n) average operations.

    Supports:
    - Search: O(log n) average
    - Insert: O(log n) average
    - Delete: O(log n) average
    """

    MAX_LEVEL = 16  # Supports up to 2^16 elements efficiently
    P = 0.5  # Probability of level increase

    def __init__(self):
        """Initialize empty skip list."""
        self.level = 0  # Current max level
        # Header node with max levels
        self.head = SkipListNode(-float('inf'), 0, self.MAX_LEVEL)

    def _random_level(self) -> int:
        """Generate random level for new node."""
        level = 0
        while random.random() < self.P and level < self.MAX_LEVEL:
            level += 1
        return level

    def search(self, key: int) -> int:
        """
        Search for key in skip list.

        Args:
            key: Key to search for

        Returns:
            Value if found, -1 otherwise
        """
        current = self.head

        # Start from highest level and work down
        for i in range(self.level, -1, -1):
            while (current.forward[i] is not None and
                   current.forward[i].key < key):
                current = current.forward[i]

        # Move to level 0 successor
        current = current.forward[0]

        if current is not None and current.key == key:
            return current.val
        return -1

    def add(self, key: int, val: int) -> None:
        """
        Insert key-value pair. Updates value if key exists.

        Args:
            key: Key to insert
            val: Value to associate with key
        """
        # Track nodes to update at each level
        update = [None] * (self.MAX_LEVEL + 1)
        current = self.head

        # Find position and track predecessors at each level
        for i in range(self.level, -1, -1):
            while (current.forward[i] is not None and
                   current.forward[i].key < key):
                current = current.forward[i]
            update[i] = current

        # Move to level 0 successor
        current = current.forward[0]

        if current is not None and current.key == key:
            # Key exists, update value
            current.val = val
        else:
            # Insert new node
            new_level = self._random_level()

            # If new level is higher, initialize update array
            if new_level > self.level:
                for i in range(self.level + 1, new_level + 1):
                    update[i] = self.head
                self.level = new_level

            # Create new node
            new_node = SkipListNode(key, val, new_level)

            # Update forward pointers
            for i in range(new_level + 1):
                new_node.forward[i] = update[i].forward[i]
                update[i].forward[i] = new_node

    def erase(self, key: int) -> bool:
        """
        Delete key from skip list.

        Args:
            key: Key to delete

        Returns:
            True if key was found and deleted, False otherwise
        """
        update = [None] * (self.MAX_LEVEL + 1)
        current = self.head

        # Find node and track predecessors
        for i in range(self.level, -1, -1):
            while (current.forward[i] is not None and
                   current.forward[i].key < key):
                current = current.forward[i]
            update[i] = current

        current = current.forward[0]

        if current is None or current.key != key:
            return False

        # Remove node from all levels
        for i in range(self.level + 1):
            if update[i].forward[i] != current:
                break
            update[i].forward[i] = current.forward[i]

        # Reduce level if necessary
        while self.level > 0 and self.head.forward[self.level] is None:
            self.level -= 1

        return True

    def __iter__(self):
        """Iterate through all elements in sorted order."""
        current = self.head.forward[0]
        while current is not None:
            yield current.key, current.val
            current = current.forward[0]

    def __str__(self) -> str:
        """String representation showing all levels."""
        result = []
        for level in range(self.level, -1, -1):
            line = f"Level {level}: "
            current = self.head.forward[level]
            while current is not None:
                line += f"{current.key} -> "
                current = current.forward[level]
            line += "None"
            result.append(line)
        return "\n".join(result)


class SkipListRangeSum:
    """Skip list with range sum query support."""

    def __init__(self):
        self.skiplist = SkipList()
        self.total_sum = 0

    def add(self, key: int, val: int) -> None:
        """Add key-value, tracking sum."""
        old_val = self.skiplist.search(key)
        if old_val != -1:
            self.total_sum -= old_val
        self.total_sum += val
        self.skiplist.add(key, val)

    def range_sum(self, left: int, right: int) -> int:
        """
        Get sum of values for keys in [left, right].
        O(n) - skip list doesn't optimize this well.
        """
        total = 0
        for key, val in self.skiplist:
            if left <= key <= right:
                total += val
            elif key > right:
                break
        return total
```

### Variations

```python
class SkipListWithRank:
    """Skip list that supports rank queries (count of elements less than key)."""

    # In each node, store the "span" (number of nodes skipped at each level)
    # This enables O(log n) rank queries

    pass  # Implementation more complex, involves tracking spans
```

## Common Patterns

### Pattern 1: Ordered Key-Value Store
**When to use:** Need sorted map with efficient search, insert, delete.

**Approach:**
1. Use skip list instead of balanced BST
2. All operations O(log n) average
3. Simpler implementation than AVL/Red-Black trees

**Example problems:** Design Skiplist (LeetCode 1206)

### Pattern 2: Range Queries on Dynamic Data
**When to use:** Data changes frequently, need ordered traversal.

**Approach:**
1. Iterate from start of range
2. Stop at end of range
3. O(log n + k) where k is range size

**Example problems:** Range queries in sorted sets

### Pattern 3: Alternative to BST
**When to use:** Want simpler code than balanced BST.

**Approach:**
1. Replace BST with skip list
2. Trade deterministic for probabilistic guarantees
3. Often faster in practice due to simpler operations

**Example problems:** System design, Redis sorted sets

## Interview Tips

### Questions to Ask the Interviewer
- Is worst-case O(log n) required, or is average case acceptable?
- What operations are most frequent?
- How large is the dataset?
- Is the data distribution uniform or skewed?

### Common Mistakes to Avoid
- Forgetting to initialize update array properly
- Not handling the case when new node is taller than current list
- Off-by-one errors in level iteration
- Using a fixed level instead of random level

### Optimization Opportunities
- Tune probability p based on expected workload
- Use memory pools for node allocation
- Consider deterministic skip list for worst-case guarantees
- Cache-friendly layout for better performance

### What Interviewers Look For
- Understanding of probabilistic analysis
- Knowledge of when to use skip list vs BST
- Clean implementation of multi-level pointers
- Ability to explain the algorithm clearly

## Corner Cases

- **Empty list:** Search returns -1, delete returns False
- **Single element:** Standard operations work
- **Duplicate keys:** Usually update value, not insert duplicate
- **Sequential inserts:** Random levels prevent worst-case
- **Delete non-existent:** Return False gracefully

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Design Skiplist | Hard | [LeetCode 1206](https://leetcode.com/problems/design-skiplist) | Direct implementation |
| Design HashMap | Easy | [LeetCode 706](https://leetcode.com/problems/design-hashmap) | Can use skip list |
| Merge k Sorted Lists | Hard | [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists) | Skip list can help |

### Recommended Practice Order
1. Implement Design Skiplist from scratch
2. Verify understanding by solving variants
3. Discuss in system design contexts

## Related Topics

- [Trees](../08-trees/README.md) - BST alternative
- [Linked Lists](../05-linked-lists/README.md) - Building block
- [Ordered Set](./08-ordered-set.md) - Similar functionality
- [Bloom Filter](./07-bloom-filter.md) - Another probabilistic structure
