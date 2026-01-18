# Segment Tree

## Overview

A segment tree is a binary tree data structure used for storing information about intervals (segments) of an array. It allows efficient querying of aggregate information (like sum, minimum, or maximum) over any range in the array while also supporting point updates.

Segment trees are particularly powerful because they can answer range queries in O(log n) time while also allowing updates in O(log n) time. This makes them ideal for scenarios where you need to repeatedly query ranges and modify individual elements, such as range sum queries, range minimum queries, or range GCD queries.

In technical interviews, segment trees appear in problems involving range queries with updates, particularly at FAANG companies and in competitive programming. Understanding segment trees demonstrates strong algorithmic thinking and the ability to handle complex data structure implementations.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Build | O(n) | O(n) | O(n) | O(n) |
| Query | O(log n) | O(log n) | O(log n) | O(1) |
| Point Update | O(log n) | O(log n) | O(log n) | O(1) |
| Range Update (Lazy) | O(log n) | O(log n) | O(log n) | O(1) |

**Analysis:**
- The tree has at most 2n-1 nodes (closer to 4n for safe allocation), giving O(n) space
- Each query/update traverses at most log n levels of the tree
- Build time is O(n) as each node is processed once
- Lazy propagation allows range updates without visiting all affected nodes

## Key Concepts

### Segment Tree Structure

A segment tree for an array of n elements is a binary tree where:
- Each leaf node represents a single element of the array
- Each internal node represents the aggregate of its children's values
- The root represents the aggregate of the entire array

For an array of size n, the tree needs at most 4n nodes (to account for the next power of 2).

### Tree Node Indexing

Using 0-indexed arrays with 1-indexed tree nodes:
- Root is at index 1
- Left child of node i is at 2*i
- Right child of node i is at 2*i + 1
- Parent of node i is at i // 2

### Lazy Propagation

When we need to update a range of elements, lazy propagation defers updates to children until they're actually needed. This allows range updates in O(log n) instead of O(n).

### Types of Queries

Segment trees support various aggregate operations:
- Sum queries
- Minimum/Maximum queries
- GCD/LCM queries
- Count queries
- Any associative operation

## Implementation

```python
class SegmentTree:
    """
    Segment tree for range sum queries with point updates.

    Supports:
    - Build tree from array: O(n)
    - Range sum query: O(log n)
    - Point update: O(log n)
    """

    def __init__(self, arr: list[int]):
        """
        Initialize segment tree from array.

        Args:
            arr: Input array to build tree from
        """
        self.n = len(arr)
        # Allocate 4n space to be safe
        self.tree = [0] * (4 * self.n)
        if self.n > 0:
            self._build(arr, 1, 0, self.n - 1)

    def _build(self, arr: list[int], node: int, start: int, end: int) -> None:
        """Build the tree recursively."""
        if start == end:
            # Leaf node
            self.tree[node] = arr[start]
        else:
            mid = (start + end) // 2
            left_child = 2 * node
            right_child = 2 * node + 1

            # Build left and right subtrees
            self._build(arr, left_child, start, mid)
            self._build(arr, right_child, mid + 1, end)

            # Internal node stores sum of children
            self.tree[node] = self.tree[left_child] + self.tree[right_child]

    def query(self, left: int, right: int) -> int:
        """
        Query sum in range [left, right] inclusive.

        Args:
            left: Left bound of query range
            right: Right bound of query range

        Returns:
            Sum of elements in range [left, right]
        """
        return self._query(1, 0, self.n - 1, left, right)

    def _query(self, node: int, start: int, end: int, left: int, right: int) -> int:
        """Recursive query helper."""
        # No overlap
        if right < start or end < left:
            return 0

        # Complete overlap
        if left <= start and end <= right:
            return self.tree[node]

        # Partial overlap - query both children
        mid = (start + end) // 2
        left_sum = self._query(2 * node, start, mid, left, right)
        right_sum = self._query(2 * node + 1, mid + 1, end, left, right)

        return left_sum + right_sum

    def update(self, idx: int, val: int) -> None:
        """
        Update value at index idx to val.

        Args:
            idx: Index to update
            val: New value
        """
        self._update(1, 0, self.n - 1, idx, val)

    def _update(self, node: int, start: int, end: int, idx: int, val: int) -> None:
        """Recursive update helper."""
        if start == end:
            # Leaf node
            self.tree[node] = val
        else:
            mid = (start + end) // 2

            if idx <= mid:
                # Update left subtree
                self._update(2 * node, start, mid, idx, val)
            else:
                # Update right subtree
                self._update(2 * node + 1, mid + 1, end, idx, val)

            # Recalculate current node
            self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]


class SegmentTreeLazy:
    """
    Segment tree with lazy propagation for range updates.

    Supports:
    - Range sum query: O(log n)
    - Range add update: O(log n)
    """

    def __init__(self, arr: list[int]):
        self.n = len(arr)
        self.tree = [0] * (4 * self.n)
        self.lazy = [0] * (4 * self.n)  # Lazy propagation array
        if self.n > 0:
            self._build(arr, 1, 0, self.n - 1)

    def _build(self, arr: list[int], node: int, start: int, end: int) -> None:
        """Build tree recursively."""
        if start == end:
            self.tree[node] = arr[start]
        else:
            mid = (start + end) // 2
            self._build(arr, 2 * node, start, mid)
            self._build(arr, 2 * node + 1, mid + 1, end)
            self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

    def _push_down(self, node: int, start: int, end: int) -> None:
        """Push lazy values down to children."""
        if self.lazy[node] != 0:
            mid = (start + end) // 2

            # Update left child
            self.tree[2 * node] += self.lazy[node] * (mid - start + 1)
            self.lazy[2 * node] += self.lazy[node]

            # Update right child
            self.tree[2 * node + 1] += self.lazy[node] * (end - mid)
            self.lazy[2 * node + 1] += self.lazy[node]

            # Clear lazy value
            self.lazy[node] = 0

    def range_update(self, left: int, right: int, val: int) -> None:
        """Add val to all elements in range [left, right]."""
        self._range_update(1, 0, self.n - 1, left, right, val)

    def _range_update(self, node: int, start: int, end: int,
                      left: int, right: int, val: int) -> None:
        """Recursive range update with lazy propagation."""
        # No overlap
        if right < start or end < left:
            return

        # Complete overlap
        if left <= start and end <= right:
            self.tree[node] += val * (end - start + 1)
            self.lazy[node] += val
            return

        # Partial overlap
        self._push_down(node, start, end)
        mid = (start + end) // 2
        self._range_update(2 * node, start, mid, left, right, val)
        self._range_update(2 * node + 1, mid + 1, end, left, right, val)
        self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

    def query(self, left: int, right: int) -> int:
        """Query sum in range [left, right]."""
        return self._query(1, 0, self.n - 1, left, right)

    def _query(self, node: int, start: int, end: int, left: int, right: int) -> int:
        """Recursive query with lazy propagation."""
        # No overlap
        if right < start or end < left:
            return 0

        # Complete overlap
        if left <= start and end <= right:
            return self.tree[node]

        # Partial overlap - push down lazy values first
        self._push_down(node, start, end)
        mid = (start + end) // 2
        return (self._query(2 * node, start, mid, left, right) +
                self._query(2 * node + 1, mid + 1, end, left, right))
```

### Variations

```python
class SegmentTreeMin:
    """Segment tree for range minimum queries."""

    def __init__(self, arr: list[int]):
        self.n = len(arr)
        self.tree = [float('inf')] * (4 * self.n)
        if self.n > 0:
            self._build(arr, 1, 0, self.n - 1)

    def _build(self, arr: list[int], node: int, start: int, end: int) -> None:
        if start == end:
            self.tree[node] = arr[start]
        else:
            mid = (start + end) // 2
            self._build(arr, 2 * node, start, mid)
            self._build(arr, 2 * node + 1, mid + 1, end)
            self.tree[node] = min(self.tree[2 * node], self.tree[2 * node + 1])

    def query(self, left: int, right: int) -> int:
        return self._query(1, 0, self.n - 1, left, right)

    def _query(self, node: int, start: int, end: int, left: int, right: int) -> int:
        if right < start or end < left:
            return float('inf')
        if left <= start and end <= right:
            return self.tree[node]
        mid = (start + end) // 2
        return min(self._query(2 * node, start, mid, left, right),
                   self._query(2 * node + 1, mid + 1, end, left, right))
```

## Common Patterns

### Pattern 1: Range Sum with Point Updates
**When to use:** Need to query sum of any range and update individual elements frequently.

**Approach:**
1. Build segment tree with sum aggregation
2. For query: recursively find overlapping segments
3. For update: traverse to leaf and update path

**Example problems:** Range Sum Query - Mutable, Count of Smaller Numbers After Self

### Pattern 2: Range Min/Max Queries
**When to use:** Need to find minimum or maximum in any range with updates.

**Approach:**
1. Use min/max as the aggregation function
2. Return infinity/-infinity for no-overlap cases
3. Same query structure as sum queries

**Example problems:** Range Minimum Query, Sliding Window Maximum

### Pattern 3: Range Updates with Lazy Propagation
**When to use:** Need to add a value to all elements in a range efficiently.

**Approach:**
1. Store pending updates in lazy array
2. Push down lazy values only when needed
3. Update entire range in O(log n)

**Example problems:** Range Addition, Corporate Flight Bookings

### Pattern 4: Count Queries
**When to use:** Need to count elements satisfying a condition in ranges.

**Approach:**
1. Store counts in tree nodes
2. Combine counts from children
3. Often combined with coordinate compression

**Example problems:** Count of Range Sum, Count of Smaller Numbers After Self

## Interview Tips

### Questions to Ask the Interviewer
- What type of queries do we need to support (sum, min, max, etc.)?
- Are updates on individual elements or ranges?
- What's the expected frequency of queries vs updates?
- Is the input array fixed or can it grow?

### Common Mistakes to Avoid
- Using wrong tree size (use 4n to be safe)
- Off-by-one errors in range boundaries
- Forgetting to push down lazy values before querying children
- Not handling the no-overlap case correctly (returning identity element)

### Optimization Opportunities
- If queries are much more frequent than updates, consider sparse table instead
- For simpler problems, Binary Indexed Tree uses less code
- Iterative implementation can be faster than recursive
- Coordinate compression if values are large but count is small

### What Interviewers Look For
- Understanding of the tree structure and indexing
- Correct handling of edge cases (empty ranges, single elements)
- Knowledge of when to use lazy propagation
- Ability to adapt the structure for different aggregation functions

## Corner Cases

- **Empty array:** Handle n=0 case, return appropriate default
- **Single element:** Both query bounds equal, return that element
- **Full range query:** Should return root value directly
- **Out of bounds:** Validate left <= right and within array bounds
- **Large values:** May need long long in some languages to avoid overflow
- **All same values:** Ensure aggregation works correctly

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Range Sum Query - Mutable | Medium | [LeetCode 307](https://leetcode.com/problems/range-sum-query-mutable) | Classic segment tree |
| Range Sum Query 2D - Mutable | Hard | [LeetCode 308](https://leetcode.com/problems/range-sum-query-2d-mutable) | 2D extension |
| Count of Smaller Numbers After Self | Hard | [LeetCode 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self) | Coordinate compression + segment tree |
| Count of Range Sum | Hard | [LeetCode 327](https://leetcode.com/problems/count-of-range-sum) | Merge sort or segment tree |
| My Calendar III | Hard | [LeetCode 732](https://leetcode.com/problems/my-calendar-iii) | Lazy propagation |
| Falling Squares | Hard | [LeetCode 699](https://leetcode.com/problems/falling-squares) | Range max with coordinate compression |

### Recommended Practice Order
1. Start with Range Sum Query - Mutable to understand basic operations
2. Move to Count of Smaller Numbers to practice with coordinate compression
3. Challenge yourself with My Calendar III for lazy propagation

## Related Topics

- [Binary Indexed Tree](./02-binary-indexed-tree.md) - Simpler alternative for prefix sums
- [Sparse Table](./09-sparse-table.md) - O(1) queries for static arrays
- [Sqrt Decomposition](./10-sqrt-decomposition.md) - Simpler range query approach
- [Trees](../08-trees/README.md) - General tree concepts
