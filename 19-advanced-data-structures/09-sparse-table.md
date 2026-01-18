# Sparse Table

## Overview

A Sparse Table is a data structure designed for efficient range queries on static (immutable) arrays. It achieves O(1) query time for idempotent operations like minimum, maximum, and GCD after O(n log n) preprocessing.

The key insight is precomputing answers for all ranges of power-of-2 lengths. Any range can then be covered by at most two overlapping precomputed ranges, and for idempotent operations (where f(x, x) = x), overlap doesn't affect the answer.

Sparse tables are ideal for problems with many range queries on unchanging data. They're commonly used in Lowest Common Ancestor (LCA) algorithms and Range Minimum Query (RMQ) problems in competitive programming.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Build | O(n log n) | O(n log n) | O(n log n) | O(n log n) |
| Query (idempotent) | O(1) | O(1) | O(1) | O(1) |
| Query (non-idempotent) | O(log n) | O(log n) | O(log n) | O(1) |

**Analysis:**
- Preprocessing builds O(n log n) entries in the table
- Idempotent queries (min, max, gcd) are O(1) using overlap trick
- Non-idempotent queries (sum) need O(log n) non-overlapping ranges
- Space is O(n log n) for the precomputed table

## Key Concepts

### Idempotent Operations

An operation is idempotent if f(x, x) = x. Examples:
- **Idempotent:** min, max, gcd, and, or
- **Not idempotent:** sum, product, xor

For idempotent operations, overlapping ranges give correct answers.

### Power of 2 Ranges

The table stores answers for ranges of length 2^k:
- `table[i][k]` = answer for range [i, i + 2^k - 1]
- Log table precomputes floor(log2(x)) for O(1) lookup

### Building the Table

Use dynamic programming:
- Base case: `table[i][0] = arr[i]` (ranges of length 1)
- Recurrence: `table[i][k] = f(table[i][k-1], table[i + 2^(k-1)][k-1])`

### O(1) Queries

For range [l, r]:
1. Find largest k where 2^k ≤ (r - l + 1)
2. Answer = f(table[l][k], table[r - 2^k + 1][k])

This works because the two ranges overlap but cover [l, r] entirely.

## Implementation

```python
import math


class SparseTableMin:
    """
    Sparse table for Range Minimum Query (RMQ).
    Preprocessing: O(n log n)
    Query: O(1)
    """

    def __init__(self, arr: list[int]):
        """
        Build sparse table from array.

        Args:
            arr: Input array
        """
        self.n = len(arr)
        if self.n == 0:
            return

        # Calculate max power of 2 needed
        self.log = [0] * (self.n + 1)
        for i in range(2, self.n + 1):
            self.log[i] = self.log[i // 2] + 1

        self.k = self.log[self.n] + 1

        # Build sparse table
        # table[i][j] = min of arr[i..i + 2^j - 1]
        self.table = [[0] * self.k for _ in range(self.n)]

        # Base case: ranges of length 1
        for i in range(self.n):
            self.table[i][0] = arr[i]

        # Build for larger powers of 2
        for j in range(1, self.k):
            for i in range(self.n - (1 << j) + 1):
                # Combine two halves
                self.table[i][j] = min(
                    self.table[i][j - 1],
                    self.table[i + (1 << (j - 1))][j - 1]
                )

    def query(self, left: int, right: int) -> int:
        """
        Get minimum in range [left, right] inclusive.

        Args:
            left: Left bound (0-indexed)
            right: Right bound (0-indexed)

        Returns:
            Minimum value in range
        """
        length = right - left + 1
        k = self.log[length]
        # Overlap is OK for min (idempotent)
        return min(
            self.table[left][k],
            self.table[right - (1 << k) + 1][k]
        )


class SparseTableMax:
    """Sparse table for Range Maximum Query."""

    def __init__(self, arr: list[int]):
        self.n = len(arr)
        if self.n == 0:
            return

        self.log = [0] * (self.n + 1)
        for i in range(2, self.n + 1):
            self.log[i] = self.log[i // 2] + 1

        self.k = self.log[self.n] + 1
        self.table = [[0] * self.k for _ in range(self.n)]

        for i in range(self.n):
            self.table[i][0] = arr[i]

        for j in range(1, self.k):
            for i in range(self.n - (1 << j) + 1):
                self.table[i][j] = max(
                    self.table[i][j - 1],
                    self.table[i + (1 << (j - 1))][j - 1]
                )

    def query(self, left: int, right: int) -> int:
        """Get maximum in range [left, right]."""
        length = right - left + 1
        k = self.log[length]
        return max(
            self.table[left][k],
            self.table[right - (1 << k) + 1][k]
        )


class SparseTableGCD:
    """Sparse table for Range GCD Query."""

    def __init__(self, arr: list[int]):
        self.n = len(arr)
        if self.n == 0:
            return

        self.log = [0] * (self.n + 1)
        for i in range(2, self.n + 1):
            self.log[i] = self.log[i // 2] + 1

        self.k = self.log[self.n] + 1
        self.table = [[0] * self.k for _ in range(self.n)]

        for i in range(self.n):
            self.table[i][0] = arr[i]

        for j in range(1, self.k):
            for i in range(self.n - (1 << j) + 1):
                self.table[i][j] = math.gcd(
                    self.table[i][j - 1],
                    self.table[i + (1 << (j - 1))][j - 1]
                )

    def query(self, left: int, right: int) -> int:
        """Get GCD in range [left, right]."""
        length = right - left + 1
        k = self.log[length]
        return math.gcd(
            self.table[left][k],
            self.table[right - (1 << k) + 1][k]
        )


class SparseTableSum:
    """
    Sparse table for Range Sum Query (non-idempotent).
    Query is O(log n) because we can't overlap.
    Use prefix sums for O(1) sum queries on static arrays instead.
    """

    def __init__(self, arr: list[int]):
        self.n = len(arr)
        if self.n == 0:
            return

        self.log = [0] * (self.n + 1)
        for i in range(2, self.n + 1):
            self.log[i] = self.log[i // 2] + 1

        self.k = self.log[self.n] + 1
        self.table = [[0] * self.k for _ in range(self.n)]

        for i in range(self.n):
            self.table[i][0] = arr[i]

        for j in range(1, self.k):
            for i in range(self.n - (1 << j) + 1):
                self.table[i][j] = (
                    self.table[i][j - 1] +
                    self.table[i + (1 << (j - 1))][j - 1]
                )

    def query(self, left: int, right: int) -> int:
        """Get sum in range [left, right]. O(log n) for non-idempotent."""
        total = 0
        length = right - left + 1

        # Decompose into non-overlapping powers of 2
        j = self.log[length]
        while j >= 0:
            if (1 << j) <= length:
                total += self.table[left][j]
                left += (1 << j)
                length -= (1 << j)
            j -= 1

        return total


class SparseTable2D:
    """2D Sparse Table for Range Minimum Query on matrix."""

    def __init__(self, matrix: list[list[int]]):
        if not matrix or not matrix[0]:
            return

        self.rows = len(matrix)
        self.cols = len(matrix[0])

        # Log tables
        self.log_rows = [0] * (self.rows + 1)
        self.log_cols = [0] * (self.cols + 1)
        for i in range(2, self.rows + 1):
            self.log_rows[i] = self.log_rows[i // 2] + 1
        for i in range(2, self.cols + 1):
            self.log_cols[i] = self.log_cols[i // 2] + 1

        kr = self.log_rows[self.rows] + 1
        kc = self.log_cols[self.cols] + 1

        # 4D table: table[i][j][p][q] = min of submatrix from (i,j) with
        # dimensions 2^p x 2^q
        self.table = [
            [[[0] * kc for _ in range(kr)]
             for _ in range(self.cols)]
            for _ in range(self.rows)
        ]

        # Base case and build (complex, simplified here)
        # Full implementation requires careful 4D DP
        pass  # Simplified for brevity
```

### Variations

```python
class SparseTableIndex:
    """
    Sparse table that returns the INDEX of the minimum,
    useful for LCA algorithms.
    """

    def __init__(self, arr: list[int]):
        self.n = len(arr)
        self.arr = arr

        self.log = [0] * (self.n + 1)
        for i in range(2, self.n + 1):
            self.log[i] = self.log[i // 2] + 1

        self.k = self.log[self.n] + 1
        # Store indices instead of values
        self.table = [[0] * self.k for _ in range(self.n)]

        for i in range(self.n):
            self.table[i][0] = i

        for j in range(1, self.k):
            for i in range(self.n - (1 << j) + 1):
                left_idx = self.table[i][j - 1]
                right_idx = self.table[i + (1 << (j - 1))][j - 1]
                if arr[left_idx] <= arr[right_idx]:
                    self.table[i][j] = left_idx
                else:
                    self.table[i][j] = right_idx

    def query_index(self, left: int, right: int) -> int:
        """Return index of minimum in range."""
        length = right - left + 1
        k = self.log[length]
        left_idx = self.table[left][k]
        right_idx = self.table[right - (1 << k) + 1][k]
        if self.arr[left_idx] <= self.arr[right_idx]:
            return left_idx
        return right_idx
```

## Common Patterns

### Pattern 1: Range Minimum/Maximum Query
**When to use:** Many range queries on static array for min/max.

**Approach:**
1. Build sparse table in O(n log n)
2. Answer each query in O(1)
3. Total time: O(n log n + q) for q queries

**Example problems:** Static RMQ, Range Queries

### Pattern 2: Lowest Common Ancestor (LCA)
**When to use:** Find LCA in a tree with many queries.

**Approach:**
1. Euler tour of tree
2. LCA = node with minimum depth between first occurrences
3. Use sparse table for RMQ on depths

**Example problems:** LCA queries, Tree distances

### Pattern 3: Range GCD
**When to use:** Find GCD of ranges in static array.

**Approach:**
1. Build sparse table with GCD
2. O(1) queries since GCD is idempotent

**Example problems:** Range GCD queries

### Pattern 4: Preprocessing for Other Algorithms
**When to use:** Need fast RMQ as subroutine.

**Approach:**
1. Build sparse table once
2. Use O(1) queries in main algorithm

**Example problems:** Suffix array construction, Pattern matching

## Interview Tips

### Questions to Ask the Interviewer
- Is the array static (no updates)?
- How many queries are expected?
- What operation is needed (min, max, gcd, sum)?
- Is the operation idempotent?

### Common Mistakes to Avoid
- Using sparse table for dynamic data (use segment tree instead)
- Using overlap trick for non-idempotent operations
- Off-by-one errors in range calculations
- Forgetting to precompute log table

### Optimization Opportunities
- For sum queries on static arrays, use prefix sums (simpler, O(1))
- For updates needed, switch to segment tree or BIT
- Disjoint sparse table for non-idempotent operations
- Consider memory vs time tradeoffs

### What Interviewers Look For
- Understanding of when sparse table is appropriate
- Knowledge of idempotent vs non-idempotent operations
- Correct implementation of the build and query
- Awareness of alternatives (segment tree, BIT, prefix sums)

## Corner Cases

- **Empty array:** Handle n=0 case
- **Single element:** Query returns that element
- **Full range:** Should work correctly
- **Same left and right:** Returns arr[left]
- **Large values:** May need long long for GCD

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Range Minimum Query | Medium | [SPOJ RMQSQ](https://www.spoj.com/problems/RMQSQ/) | Classic RMQ |
| Longest Common Extension | Hard | Various OJs | LCP + RMQ |
| Static Range Sum | Easy | Various OJs | Prefix sums better |
| Range GCD Queries | Medium | GeeksforGeeks | GCD sparse table |

### Recommended Practice Order
1. Implement basic RMQ sparse table
2. Extend to GCD and other idempotent operations
3. Apply to LCA problems

## Related Topics

- [Segment Tree](./01-segment-tree.md) - For dynamic data
- [Binary Indexed Tree](./02-binary-indexed-tree.md) - For prefix operations
- [Sqrt Decomposition](./10-sqrt-decomposition.md) - Simpler alternative
- [Trees](../08-trees/README.md) - LCA applications
