# Ordered Set

## Overview

An Ordered Set is a data structure that maintains elements in sorted order while supporting efficient insertion, deletion, and lookup operations. Unlike a regular set which only cares about membership, an ordered set also supports finding the k-th smallest element, counting elements less than a value, and iterating in sorted order.

In Python, the `sortedcontainers` library provides `SortedList` which offers O(log n) operations for most use cases. In C++, `std::set` is implemented as a red-black tree. Python's standard library doesn't have a built-in ordered set, making `SortedList` essential for competitive programming.

Ordered sets are crucial for problems involving maintaining sorted data dynamically, finding ranks, and range queries. They appear frequently in problems about sliding windows, maintaining sorted order, and counting inversions.

## Time and Space Complexity

| Operation | SortedList (Python) | std::set (C++) | Balanced BST |
|-----------|---------------------|----------------|--------------|
| Insert | O(log n) | O(log n) | O(log n) |
| Delete | O(log n) | O(log n) | O(log n) |
| Search | O(log n) | O(log n) | O(log n) |
| k-th element | O(log n) | O(n)* | O(n)* |
| Count < x | O(log n) | O(log n) | O(log n) |
| Space | O(n) | O(n) | O(n) |

*C++ set doesn't support O(log n) k-th element; need policy-based data structure.

**Analysis:**
- SortedList uses a list of sublists for cache efficiency
- All operations are O(log n) amortized
- Iteration in sorted order is O(n)
- Memory overhead is minimal compared to tree structures

## Key Concepts

### Sorted Containers Library

Python's `sortedcontainers` provides:
- `SortedList`: Sorted list with O(log n) operations
- `SortedDict`: Dictionary with sorted keys
- `SortedSet`: Set with sorted elements

### Index-Based Access

Unlike regular sets, ordered sets support:
- `sl[k]`: Get k-th smallest element
- `sl.index(x)`: Count elements less than x
- `sl.bisect_left(x)`, `sl.bisect_right(x)`: Binary search positions

### Duplicate Handling

- `SortedList`: Allows duplicates (like multiset)
- `SortedSet`: No duplicates (like set)

### Alternative: Segment Tree on Values

For counting/range queries on values, can use:
- Coordinate compression
- Segment tree or BIT for counts
- Good for problems with bounded value range

## Implementation

```python
# Using sortedcontainers (pip install sortedcontainers)
from sortedcontainers import SortedList, SortedSet


class OrderedSetDemo:
    """Demonstration of SortedList operations."""

    def __init__(self):
        self.sl = SortedList()

    def add(self, val: int) -> None:
        """Add element in O(log n)."""
        self.sl.add(val)

    def remove(self, val: int) -> bool:
        """Remove element in O(log n). Returns True if found."""
        try:
            self.sl.remove(val)
            return True
        except ValueError:
            return False

    def discard(self, val: int) -> None:
        """Remove if exists, don't raise error."""
        self.sl.discard(val)

    def contains(self, val: int) -> bool:
        """Check membership in O(log n)."""
        return val in self.sl

    def kth_smallest(self, k: int) -> int:
        """Get k-th smallest (0-indexed) in O(log n)."""
        if k < 0 or k >= len(self.sl):
            return -1
        return self.sl[k]

    def kth_largest(self, k: int) -> int:
        """Get k-th largest (0-indexed) in O(log n)."""
        if k < 0 or k >= len(self.sl):
            return -1
        return self.sl[-(k + 1)]

    def count_less_than(self, val: int) -> int:
        """Count elements < val in O(log n)."""
        return self.sl.bisect_left(val)

    def count_less_or_equal(self, val: int) -> int:
        """Count elements <= val in O(log n)."""
        return self.sl.bisect_right(val)

    def count_in_range(self, lo: int, hi: int) -> int:
        """Count elements in [lo, hi] inclusive."""
        return self.sl.bisect_right(hi) - self.sl.bisect_left(lo)

    def floor(self, val: int) -> int:
        """Largest element <= val. Returns -inf if none."""
        idx = self.sl.bisect_right(val) - 1
        if idx >= 0:
            return self.sl[idx]
        return float('-inf')

    def ceiling(self, val: int) -> int:
        """Smallest element >= val. Returns inf if none."""
        idx = self.sl.bisect_left(val)
        if idx < len(self.sl):
            return self.sl[idx]
        return float('inf')


class SortedListManual:
    """
    Manual implementation of sorted list using bisect.
    Less efficient than sortedcontainers but no dependencies.
    """

    def __init__(self):
        import bisect
        self._bisect = bisect
        self.data = []

    def add(self, val: int) -> None:
        """Add element maintaining sorted order. O(n) due to insertion."""
        self._bisect.insort(self.data, val)

    def remove(self, val: int) -> bool:
        """Remove element. O(n) due to deletion."""
        idx = self._bisect.bisect_left(self.data, val)
        if idx < len(self.data) and self.data[idx] == val:
            self.data.pop(idx)
            return True
        return False

    def contains(self, val: int) -> bool:
        """Check if element exists. O(log n)."""
        idx = self._bisect.bisect_left(self.data, val)
        return idx < len(self.data) and self.data[idx] == val

    def kth_smallest(self, k: int) -> int:
        """Get k-th smallest. O(1)."""
        if 0 <= k < len(self.data):
            return self.data[k]
        return -1

    def count_less_than(self, val: int) -> int:
        """Count elements < val. O(log n)."""
        return self._bisect.bisect_left(self.data, val)


class OrderedMultiset:
    """
    Ordered multiset using SortedList.
    Allows duplicates and tracks counts.
    """

    def __init__(self):
        from sortedcontainers import SortedList
        self.sl = SortedList()

    def add(self, val: int, count: int = 1) -> None:
        """Add val count times."""
        for _ in range(count):
            self.sl.add(val)

    def remove(self, val: int, count: int = 1) -> int:
        """Remove up to count occurrences. Return actual removed."""
        removed = 0
        for _ in range(count):
            try:
                self.sl.remove(val)
                removed += 1
            except ValueError:
                break
        return removed

    def count(self, val: int) -> int:
        """Count occurrences of val."""
        left = self.sl.bisect_left(val)
        right = self.sl.bisect_right(val)
        return right - left

    def __len__(self) -> int:
        return len(self.sl)


class SlidingWindowMedian:
    """
    Find median in sliding window using two sorted lists.
    """

    def __init__(self):
        from sortedcontainers import SortedList
        self.small = SortedList()  # smaller half (max at end)
        self.large = SortedList()  # larger half (min at start)

    def add(self, num: int) -> None:
        """Add number and rebalance."""
        if not self.small or num <= self.small[-1]:
            self.small.add(num)
        else:
            self.large.add(num)
        self._rebalance()

    def remove(self, num: int) -> None:
        """Remove number and rebalance."""
        if num <= self.small[-1]:
            self.small.remove(num)
        else:
            self.large.remove(num)
        self._rebalance()

    def _rebalance(self) -> None:
        """Ensure small.size >= large.size and small.size <= large.size + 1."""
        while len(self.small) > len(self.large) + 1:
            self.large.add(self.small.pop())
        while len(self.small) < len(self.large):
            self.small.add(self.large.pop(0))

    def median(self) -> float:
        """Get current median."""
        if len(self.small) > len(self.large):
            return float(self.small[-1])
        return (self.small[-1] + self.large[0]) / 2.0
```

### Variations

```python
from sortedcontainers import SortedDict


class OrderedMap:
    """Map with sorted keys using SortedDict."""

    def __init__(self):
        self.sd = SortedDict()

    def put(self, key: int, val: int) -> None:
        self.sd[key] = val

    def get(self, key: int) -> int:
        return self.sd.get(key, -1)

    def floor_entry(self, key: int) -> tuple:
        """Get entry with largest key <= given key."""
        idx = self.sd.bisect_right(key) - 1
        if idx >= 0:
            k = self.sd.keys()[idx]
            return (k, self.sd[k])
        return None

    def ceiling_entry(self, key: int) -> tuple:
        """Get entry with smallest key >= given key."""
        idx = self.sd.bisect_left(key)
        if idx < len(self.sd):
            k = self.sd.keys()[idx]
            return (k, self.sd[k])
        return None
```

## Common Patterns

### Pattern 1: Sliding Window with Dynamic Queries
**When to use:** Need median, k-th element, or rank in sliding window.

**Approach:**
1. Use SortedList to maintain window elements
2. Add new element, remove old element
3. Query k-th element or median in O(log n)

**Example problems:** Sliding Window Median, Find K-th Smallest in Window

### Pattern 2: Count Inversions / Count Smaller
**When to use:** For each element, count elements satisfying some order condition.

**Approach:**
1. Process elements in specific order
2. Use SortedList to track seen elements
3. Use bisect to count elements < or > current

**Example problems:** Count of Smaller Numbers After Self, Reverse Pairs

### Pattern 3: Maintaining Sorted Order Dynamically
**When to use:** Elements are added/removed, need sorted access.

**Approach:**
1. Use SortedList for O(log n) add/remove
2. Direct index access for k-th element
3. Iterate for range operations

**Example problems:** My Calendar I/II/III, Meeting Rooms

### Pattern 4: Floor/Ceiling Queries
**When to use:** Find nearest smaller/larger element.

**Approach:**
1. Maintain elements in SortedList
2. Use bisect_left/right for position
3. Access adjacent indices for floor/ceiling

**Example problems:** Find Right Interval, Contains Duplicate III

## Interview Tips

### Questions to Ask the Interviewer
- Is the value range bounded (might use array instead)?
- How many elements will be in the set?
- Which operations are most frequent?
- Do we need to handle duplicates?

### Common Mistakes to Avoid
- Using Python's standard library (heapq, bisect) when SortedList is cleaner
- Forgetting that index access is O(log n), not O(1)
- Off-by-one errors with bisect_left vs bisect_right
- Not handling empty set cases

### Optimization Opportunities
- For small n, regular list + sort might be simpler
- For very large n with many queries, consider segment tree
- For bounded integer range, use array/BIT instead
- Consider SortedSet if no duplicates needed

### What Interviewers Look For
- Knowledge of when to use ordered set vs heap vs segment tree
- Correct use of bisect_left vs bisect_right
- Understanding of complexity guarantees
- Clean code using library functions

## Corner Cases

- **Empty set:** k-th element queries should return default/error
- **Single element:** All operations work normally
- **Duplicates:** SortedList allows, SortedSet doesn't
- **All same elements:** bisect_left and bisect_right differ
- **Negative numbers:** Work correctly with all operations

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sliding Window Median | Hard | [LeetCode 480](https://leetcode.com/problems/sliding-window-median) | Classic ordered set |
| Count of Smaller Numbers After Self | Hard | [LeetCode 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self) | Count < current |
| Contains Duplicate III | Hard | [LeetCode 220](https://leetcode.com/problems/contains-duplicate-iii) | Floor/ceiling queries |
| My Calendar I | Medium | [LeetCode 729](https://leetcode.com/problems/my-calendar-i) | Interval checking |
| My Calendar III | Hard | [LeetCode 732](https://leetcode.com/problems/my-calendar-iii) | Active intervals |
| Find Right Interval | Medium | [LeetCode 436](https://leetcode.com/problems/find-right-interval) | Ceiling query |

### Recommended Practice Order
1. Start with My Calendar I for basic operations
2. Move to Sliding Window Median for dynamic queries
3. Challenge yourself with Count of Smaller Numbers After Self

## Related Topics

- [Binary Indexed Tree](./02-binary-indexed-tree.md) - Alternative for count queries
- [Segment Tree](./01-segment-tree.md) - More powerful range queries
- [Skip List](./06-skip-list.md) - Alternative implementation
- [Heaps](../09-heaps/README.md) - For min/max only (not k-th)
- [Searching](../12-searching/README.md) - Binary search fundamentals
