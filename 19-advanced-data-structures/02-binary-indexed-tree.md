# Binary Indexed Tree (Fenwick Tree)

## Overview

A Binary Indexed Tree (BIT), also known as a Fenwick Tree, is a data structure that efficiently supports prefix sum queries and point updates. It uses a clever bit manipulation technique to determine which elements contribute to each position, allowing both operations in O(log n) time.

The BIT is particularly elegant because it uses only O(n) space (compared to segment trees which often use 4n) and has a simpler implementation. The key insight is that each index i in the BIT stores the sum of elements in a range determined by the least significant bit of i.

In interviews, BIT appears in problems involving cumulative frequencies, inversions counting, and range sum queries. It's a favorite among competitive programmers for its simplicity and efficiency. Understanding when to use BIT vs segment tree demonstrates sophistication in choosing the right data structure.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Build | O(n) | O(n) | O(n) | O(n) |
| Prefix Sum Query | O(log n) | O(log n) | O(log n) | O(1) |
| Point Update | O(log n) | O(log n) | O(log n) | O(1) |
| Range Sum Query | O(log n) | O(log n) | O(log n) | O(1) |

**Analysis:**
- Each query/update touches at most log n positions
- The number of set bits in any number up to n is at most log n
- Building can be done in O(n) with a clever technique, though O(n log n) is also acceptable
- Space is exactly n+1 elements (1-indexed)

## Key Concepts

### Least Significant Bit (LSB)

The LSB of a number determines the range of elements stored at that position. The formula `i & (-i)` gives the value of the least significant bit. For example:
- 6 = 110 in binary, LSB = 2 (10)
- 12 = 1100 in binary, LSB = 4 (100)

### Parent and Sibling Relationships

- To get the parent (for queries): `i -= i & (-i)` (remove LSB)
- To get the next update position: `i += i & (-i)` (add LSB)

These relationships create a tree structure implicitly in the array.

### Range Covered by Each Index

Index i in the BIT covers the range `[i - LSB(i) + 1, i]`:
- Index 4 (100): covers [1, 4] (4 elements)
- Index 6 (110): covers [5, 6] (2 elements)
- Index 7 (111): covers [7, 7] (1 element)

### 1-Indexed Array

BIT traditionally uses 1-indexed arrays because 0 & (-0) = 0, which would cause infinite loops. This is important to remember when implementing.

## Implementation

```python
class BinaryIndexedTree:
    """
    Binary Indexed Tree for prefix sums with point updates.

    Uses 1-indexed array internally. All public methods accept
    0-indexed positions for convenience.

    Supports:
    - Prefix sum query: O(log n)
    - Point update (add): O(log n)
    - Range sum query: O(log n)
    """

    def __init__(self, n: int):
        """
        Initialize BIT of size n with all zeros.

        Args:
            n: Size of the array
        """
        self.n = n
        # 1-indexed, so size is n+1
        self.tree = [0] * (n + 1)

    @classmethod
    def from_array(cls, arr: list[int]) -> 'BinaryIndexedTree':
        """
        Build BIT from existing array in O(n) time.

        Args:
            arr: Input array

        Returns:
            BinaryIndexedTree instance
        """
        n = len(arr)
        bit = cls(n)

        # Copy array values (1-indexed)
        for i in range(n):
            bit.tree[i + 1] = arr[i]

        # Build tree structure
        for i in range(1, n + 1):
            parent = i + (i & (-i))
            if parent <= n:
                bit.tree[parent] += bit.tree[i]

        return bit

    def update(self, idx: int, delta: int) -> None:
        """
        Add delta to element at index idx (0-indexed).

        Args:
            idx: Index to update (0-indexed)
            delta: Value to add
        """
        # Convert to 1-indexed
        idx += 1

        while idx <= self.n:
            self.tree[idx] += delta
            idx += idx & (-idx)  # Add LSB to move to next

    def prefix_sum(self, idx: int) -> int:
        """
        Get sum of elements from index 0 to idx inclusive (0-indexed).

        Args:
            idx: Right bound of prefix (0-indexed, inclusive)

        Returns:
            Sum of elements arr[0] + arr[1] + ... + arr[idx]
        """
        # Convert to 1-indexed
        idx += 1

        total = 0
        while idx > 0:
            total += self.tree[idx]
            idx -= idx & (-idx)  # Remove LSB to move to parent

        return total

    def range_sum(self, left: int, right: int) -> int:
        """
        Get sum of elements from left to right inclusive (0-indexed).

        Args:
            left: Left bound (0-indexed)
            right: Right bound (0-indexed)

        Returns:
            Sum of elements arr[left] + ... + arr[right]
        """
        if left == 0:
            return self.prefix_sum(right)
        return self.prefix_sum(right) - self.prefix_sum(left - 1)

    def set(self, idx: int, val: int) -> None:
        """
        Set element at index idx to val.

        Args:
            idx: Index to set (0-indexed)
            val: New value
        """
        # Need to find current value first
        current = self.range_sum(idx, idx)
        self.update(idx, val - current)


class BinaryIndexedTree2D:
    """2D Binary Indexed Tree for 2D prefix sums."""

    def __init__(self, rows: int, cols: int):
        self.rows = rows
        self.cols = cols
        self.tree = [[0] * (cols + 1) for _ in range(rows + 1)]

    def update(self, row: int, col: int, delta: int) -> None:
        """Add delta to element at (row, col) (0-indexed)."""
        row += 1
        while row <= self.rows:
            c = col + 1
            while c <= self.cols:
                self.tree[row][c] += delta
                c += c & (-c)
            row += row & (-row)

    def prefix_sum(self, row: int, col: int) -> int:
        """Get sum of rectangle from (0,0) to (row,col) inclusive."""
        row += 1
        total = 0
        while row > 0:
            c = col + 1
            while c > 0:
                total += self.tree[row][c]
                c -= c & (-c)
            row -= row & (-row)
        return total

    def range_sum(self, r1: int, c1: int, r2: int, c2: int) -> int:
        """Get sum of rectangle from (r1,c1) to (r2,c2) inclusive."""
        total = self.prefix_sum(r2, c2)
        if r1 > 0:
            total -= self.prefix_sum(r1 - 1, c2)
        if c1 > 0:
            total -= self.prefix_sum(r2, c1 - 1)
        if r1 > 0 and c1 > 0:
            total += self.prefix_sum(r1 - 1, c1 - 1)
        return total
```

### Variations

```python
class BITRangeUpdate:
    """
    BIT supporting range updates and point queries.

    Uses difference array technique:
    - Range update [l, r] with delta: update(l, delta), update(r+1, -delta)
    - Point query at i: prefix_sum(i)
    """

    def __init__(self, n: int):
        self.n = n
        self.tree = [0] * (n + 1)

    def _update(self, idx: int, delta: int) -> None:
        idx += 1
        while idx <= self.n:
            self.tree[idx] += delta
            idx += idx & (-idx)

    def range_update(self, left: int, right: int, delta: int) -> None:
        """Add delta to all elements in range [left, right]."""
        self._update(left, delta)
        if right + 1 < self.n:
            self._update(right + 1, -delta)

    def point_query(self, idx: int) -> int:
        """Get value at index idx."""
        idx += 1
        total = 0
        while idx > 0:
            total += self.tree[idx]
            idx -= idx & (-idx)
        return total
```

## Common Patterns

### Pattern 1: Inversion Count
**When to use:** Count pairs (i, j) where i < j but arr[i] > arr[j].

**Approach:**
1. Use coordinate compression if needed
2. Process elements right to left
3. For each element, query how many smaller elements seen
4. Update BIT with current element

**Example problems:** Count of Smaller Numbers After Self, Reverse Pairs

### Pattern 2: Range Sum Queries with Updates
**When to use:** Repeatedly query sums of subarrays while modifying elements.

**Approach:**
1. Build BIT from initial array
2. For query [l, r]: prefix_sum(r) - prefix_sum(l-1)
3. For update: add delta to position

**Example problems:** Range Sum Query - Mutable, Corporate Flight Bookings

### Pattern 3: 2D Prefix Sums with Updates
**When to use:** Matrix with range sum queries and point updates.

**Approach:**
1. Build 2D BIT
2. Extend 1D operations to both dimensions
3. Use inclusion-exclusion for rectangle queries

**Example problems:** Range Sum Query 2D - Mutable

### Pattern 4: Order Statistics
**When to use:** Find k-th smallest/largest with dynamic insertions/deletions.

**Approach:**
1. Use coordinate compression
2. BIT tracks count of each value
3. Binary search to find k-th element

**Example problems:** Kth Smallest Element in a Sorted Matrix

## Interview Tips

### Questions to Ask the Interviewer
- Do we need range updates or just point updates?
- What's the size of the array and value range?
- Is the array 0-indexed or 1-indexed?
- Are negative values allowed?

### Common Mistakes to Avoid
- Forgetting BIT is 1-indexed internally
- Off-by-one errors when converting between 0 and 1 indexing
- Using `i -= i & (-i)` for updates instead of `i += i & (-i)`
- Not handling the case when left = 0 in range queries

### Optimization Opportunities
- For static arrays, prefix sums are simpler and sufficient
- Coordinate compression reduces space for sparse value ranges
- Can combine with binary search for order statistics
- Segment tree if need more complex operations (min, max, etc.)

### What Interviewers Look For
- Understanding of the bit manipulation trick
- Knowing when BIT is better than segment tree
- Clean handling of indexing
- Ability to extend to 2D case

## Corner Cases

- **Empty array:** n=0, no operations needed
- **Single element:** Both update and query on same index
- **Full range:** Query [0, n-1] should give total sum
- **Update to zero:** Setting an element to 0 requires calculating delta
- **Negative values:** BIT works with negative numbers
- **Integer overflow:** May need long long for large sums

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Range Sum Query - Mutable | Medium | [LeetCode 307](https://leetcode.com/problems/range-sum-query-mutable) | Classic BIT problem |
| Count of Smaller Numbers After Self | Hard | [LeetCode 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self) | Coordinate compression + BIT |
| Range Sum Query 2D - Mutable | Hard | [LeetCode 308](https://leetcode.com/problems/range-sum-query-2d-mutable) | 2D BIT |
| Reverse Pairs | Hard | [LeetCode 493](https://leetcode.com/problems/reverse-pairs) | Modified inversion count |
| Create Sorted Array through Instructions | Hard | [LeetCode 1649](https://leetcode.com/problems/create-sorted-array-through-instructions) | Count inversions while inserting |

### Recommended Practice Order
1. Start with Range Sum Query - Mutable to understand basic operations
2. Move to Count of Smaller Numbers for coordinate compression
3. Challenge yourself with Range Sum Query 2D for 2D extension

## Related Topics

- [Segment Tree](./01-segment-tree.md) - More powerful but more complex
- [Sparse Table](./09-sparse-table.md) - For static range queries
- [Arrays](../02-arrays/README.md) - Prefix sum basics
- [Bit Manipulation](../16-bit-manipulation/README.md) - The LSB trick
