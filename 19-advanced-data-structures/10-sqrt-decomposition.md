# Sqrt Decomposition

## Overview

Sqrt Decomposition (also known as Square Root Decomposition or Block Decomposition) is a technique that divides an array of n elements into approximately √n blocks, enabling efficient range queries and updates. It provides a simple alternative to segment trees with O(√n) query and update complexity.

The key idea is to precompute answers for each block and combine block answers with individual elements for arbitrary ranges. While not as efficient as segment trees for most operations, sqrt decomposition is easier to implement and sufficient for many problems.

Sqrt decomposition is particularly useful when segment trees are overkill, when implementing more complex operations that are hard to implement with segment trees, or when you need a quick solution in competitive programming.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Build | O(n) | O(n) | O(n) | O(√n) |
| Query | O(√n) | O(√n) | O(√n) | O(1) |
| Point Update | O(1) | O(1) | O(1) | O(1) |
| Range Update | O(√n) | O(√n) | O(√n) | O(1) |

**Analysis:**
- Query touches at most O(√n) complete blocks + O(2√n) individual elements
- Block size √n minimizes the maximum of (n/B + B) = O(√n)
- Space for block aggregates is O(n/√n) = O(√n)
- Simpler constant factors than segment trees

## Key Concepts

### Block Division

Divide array of n elements into blocks of size √n:
- Block i contains elements [i*√n, (i+1)*√n - 1]
- Last block may be smaller
- Each block stores precomputed aggregate

### Handling Range Queries

For range [l, r]:
1. Handle partial left block (elements l to end of block)
2. Handle complete middle blocks (use precomputed values)
3. Handle partial right block (start of block to r)

### Block Size Optimization

The optimal block size minimizes query time:
- Block size B gives O(n/B + B) query time
- Optimal when n/B = B, so B = √n
- Can adjust B based on query vs update ratio

### Lazy Propagation for Blocks

Store pending operations per block:
- Apply to block aggregate immediately
- Defer individual element updates until needed
- Push down when accessing individual elements

## Implementation

```python
import math


class SqrtDecompositionSum:
    """
    Sqrt decomposition for range sum queries with point updates.

    Query: O(√n)
    Update: O(1)
    """

    def __init__(self, arr: list[int]):
        """
        Initialize sqrt decomposition from array.

        Args:
            arr: Input array
        """
        self.n = len(arr)
        self.block_size = max(1, int(math.sqrt(self.n)))
        self.num_blocks = (self.n + self.block_size - 1) // self.block_size

        # Copy of original array
        self.arr = arr.copy()

        # Precomputed block sums
        self.block_sum = [0] * self.num_blocks

        # Build block sums
        for i in range(self.n):
            self.block_sum[i // self.block_size] += arr[i]

    def update(self, idx: int, val: int) -> None:
        """
        Update element at index idx to val.

        Args:
            idx: Index to update
            val: New value
        """
        block_idx = idx // self.block_size
        # Update block sum
        self.block_sum[block_idx] += val - self.arr[idx]
        # Update element
        self.arr[idx] = val

    def query(self, left: int, right: int) -> int:
        """
        Get sum in range [left, right] inclusive.

        Args:
            left: Left bound
            right: Right bound

        Returns:
            Sum of elements in range
        """
        total = 0

        left_block = left // self.block_size
        right_block = right // self.block_size

        if left_block == right_block:
            # Same block - iterate elements
            for i in range(left, right + 1):
                total += self.arr[i]
        else:
            # Left partial block
            left_block_end = (left_block + 1) * self.block_size - 1
            for i in range(left, left_block_end + 1):
                total += self.arr[i]

            # Complete middle blocks
            for b in range(left_block + 1, right_block):
                total += self.block_sum[b]

            # Right partial block
            right_block_start = right_block * self.block_size
            for i in range(right_block_start, right + 1):
                total += self.arr[i]

        return total


class SqrtDecompositionMin:
    """Sqrt decomposition for range minimum queries."""

    def __init__(self, arr: list[int]):
        self.n = len(arr)
        self.block_size = max(1, int(math.sqrt(self.n)))
        self.num_blocks = (self.n + self.block_size - 1) // self.block_size

        self.arr = arr.copy()
        self.block_min = [float('inf')] * self.num_blocks

        for i in range(self.n):
            self.block_min[i // self.block_size] = min(
                self.block_min[i // self.block_size], arr[i]
            )

    def update(self, idx: int, val: int) -> None:
        """Update element and recalculate block minimum."""
        self.arr[idx] = val
        block_idx = idx // self.block_size

        # Recalculate block minimum
        start = block_idx * self.block_size
        end = min(start + self.block_size, self.n)
        self.block_min[block_idx] = min(self.arr[start:end])

    def query(self, left: int, right: int) -> int:
        """Get minimum in range."""
        result = float('inf')

        left_block = left // self.block_size
        right_block = right // self.block_size

        if left_block == right_block:
            for i in range(left, right + 1):
                result = min(result, self.arr[i])
        else:
            # Left partial
            for i in range(left, (left_block + 1) * self.block_size):
                result = min(result, self.arr[i])

            # Middle blocks
            for b in range(left_block + 1, right_block):
                result = min(result, self.block_min[b])

            # Right partial
            for i in range(right_block * self.block_size, right + 1):
                result = min(result, self.arr[i])

        return result


class SqrtDecompositionRangeUpdate:
    """
    Sqrt decomposition with range updates and point queries.
    Uses lazy propagation for block updates.
    """

    def __init__(self, arr: list[int]):
        self.n = len(arr)
        self.block_size = max(1, int(math.sqrt(self.n)))
        self.num_blocks = (self.n + self.block_size - 1) // self.block_size

        self.arr = arr.copy()
        # Lazy values for each block (added to all elements)
        self.block_add = [0] * self.num_blocks

    def range_update(self, left: int, right: int, delta: int) -> None:
        """Add delta to all elements in range [left, right]."""
        left_block = left // self.block_size
        right_block = right // self.block_size

        if left_block == right_block:
            # Same block - update individual elements
            for i in range(left, right + 1):
                self.arr[i] += delta
        else:
            # Left partial
            for i in range(left, (left_block + 1) * self.block_size):
                self.arr[i] += delta

            # Middle blocks - lazy update
            for b in range(left_block + 1, right_block):
                self.block_add[b] += delta

            # Right partial
            for i in range(right_block * self.block_size, right + 1):
                self.arr[i] += delta

    def point_query(self, idx: int) -> int:
        """Get value at index (includes lazy updates)."""
        block_idx = idx // self.block_size
        return self.arr[idx] + self.block_add[block_idx]


class MoAlgorithm:
    """
    Mo's Algorithm: Offline processing of range queries using sqrt decomposition.
    Answers queries in O((n + q) * √n) time.
    """

    def __init__(self, arr: list[int], queries: list[tuple[int, int]]):
        """
        Args:
            arr: Input array
            queries: List of (left, right) range queries
        """
        self.arr = arr
        self.n = len(arr)
        self.block_size = max(1, int(math.sqrt(self.n)))

        # Store queries with original indices
        self.queries = [(l, r, i) for i, (l, r) in enumerate(queries)]

        # Sort queries by Mo's order
        self.queries.sort(key=lambda x: (x[0] // self.block_size, x[1]))

    def process(self) -> list[int]:
        """
        Process all queries using Mo's algorithm.
        Override add() and remove() for specific problem.

        Returns:
            Answers to queries in original order
        """
        answers = [0] * len(self.queries)

        # Current range [cur_l, cur_r]
        cur_l, cur_r = 0, -1
        current_answer = 0

        for l, r, idx in self.queries:
            # Extend right
            while cur_r < r:
                cur_r += 1
                self._add(cur_r)

            # Shrink right
            while cur_r > r:
                self._remove(cur_r)
                cur_r -= 1

            # Extend left
            while cur_l > l:
                cur_l -= 1
                self._add(cur_l)

            # Shrink left
            while cur_l < l:
                self._remove(cur_l)
                cur_l += 1

            answers[idx] = self._get_answer()

        return answers

    def _add(self, idx: int) -> None:
        """Add element at idx to current answer. Override this."""
        pass

    def _remove(self, idx: int) -> None:
        """Remove element at idx from current answer. Override this."""
        pass

    def _get_answer(self) -> int:
        """Get current answer. Override this."""
        return 0


class DistinctElementsQuery(MoAlgorithm):
    """Count distinct elements in range using Mo's algorithm."""

    def __init__(self, arr: list[int], queries: list[tuple[int, int]]):
        super().__init__(arr, queries)
        self.count = {}  # element -> frequency
        self.distinct = 0

    def _add(self, idx: int) -> None:
        val = self.arr[idx]
        if val not in self.count:
            self.count[val] = 0
        if self.count[val] == 0:
            self.distinct += 1
        self.count[val] += 1

    def _remove(self, idx: int) -> None:
        val = self.arr[idx]
        self.count[val] -= 1
        if self.count[val] == 0:
            self.distinct -= 1

    def _get_answer(self) -> int:
        return self.distinct
```

### Variations

```python
class SqrtDecompositionQuery:
    """
    Answer queries that require maintaining a sorted list per block.
    Example: Count elements less than X in range.
    """

    def __init__(self, arr: list[int]):
        self.n = len(arr)
        self.block_size = max(1, int(math.sqrt(self.n)))

        self.arr = arr.copy()

        # Sorted copy of each block
        self.sorted_blocks = []
        for i in range(0, self.n, self.block_size):
            block = sorted(arr[i:i + self.block_size])
            self.sorted_blocks.append(block)

    def count_less_than(self, left: int, right: int, x: int) -> int:
        """Count elements < x in range [left, right]."""
        import bisect

        count = 0
        left_block = left // self.block_size
        right_block = right // self.block_size

        if left_block == right_block:
            for i in range(left, right + 1):
                if self.arr[i] < x:
                    count += 1
        else:
            # Left partial
            for i in range(left, (left_block + 1) * self.block_size):
                if self.arr[i] < x:
                    count += 1

            # Middle blocks - binary search on sorted blocks
            for b in range(left_block + 1, right_block):
                count += bisect.bisect_left(self.sorted_blocks[b], x)

            # Right partial
            for i in range(right_block * self.block_size, right + 1):
                if self.arr[i] < x:
                    count += 1

        return count
```

## Common Patterns

### Pattern 1: Range Sum/Min/Max with Updates
**When to use:** Need range queries and updates, segment tree is overkill.

**Approach:**
1. Divide into √n blocks
2. Store aggregate per block
3. Query combines partial + complete blocks

**Example problems:** Basic range queries with modifications

### Pattern 2: Mo's Algorithm for Offline Queries
**When to use:** Many range queries that can be answered by maintaining state.

**Approach:**
1. Sort queries by block of left endpoint
2. Process in order, extending/shrinking current range
3. Total moves are O((n + q)√n)

**Example problems:** Distinct elements in range, mode queries

### Pattern 3: Heavy-Light Blocks
**When to use:** Different algorithms for frequent vs infrequent elements.

**Approach:**
1. Elements appearing > √n times are "heavy"
2. At most √n heavy elements
3. Handle heavy and light elements separately

**Example problems:** Range mode query

### Pattern 4: Query Decomposition
**When to use:** Complex queries that can be split into simpler parts.

**Approach:**
1. Split query range into √n pieces
2. Solve each piece simply
3. Combine answers

**Example problems:** Various CP problems

## Interview Tips

### Questions to Ask the Interviewer
- How many queries vs updates are expected?
- Is O(√n) per operation acceptable?
- Can queries be processed offline?
- What's the specific operation needed?

### Common Mistakes to Avoid
- Wrong block boundaries (off-by-one)
- Forgetting the partial blocks at ends
- Not handling last block (may be smaller)
- Wrong block size for n = 0 or n = 1

### Optimization Opportunities
- Use segment tree if log n << √n matters
- Mo's algorithm for offline batch processing
- Tune block size based on query/update ratio
- Cache-friendly memory layout

### What Interviewers Look For
- Understanding of the √n tradeoff
- Correct handling of partial blocks
- Knowledge of when to use vs segment tree
- Ability to adapt for specific problems

## Corner Cases

- **Empty array:** Handle n = 0
- **Single element:** Works with one block
- **Range within single block:** Don't iterate complete blocks
- **Full array query:** Should use all blocks
- **Block size 1:** Degenerates to linear scan

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Range Sum Query | Easy | Various | Basic sqrt decomposition |
| Distinct Values Queries | Medium | [CSES](https://cses.fi/problemset/task/1734) | Mo's algorithm |
| DQUERY | Medium | [SPOJ](https://www.spoj.com/problems/DQUERY/) | Count distinct |
| Range Mode Query | Hard | Various | Heavy-light |

### Recommended Practice Order
1. Implement basic range sum/min with sqrt decomposition
2. Learn Mo's algorithm for offline queries
3. Apply to more complex problems

## Related Topics

- [Segment Tree](./01-segment-tree.md) - More efficient but complex
- [Binary Indexed Tree](./02-binary-indexed-tree.md) - For prefix operations
- [Sparse Table](./09-sparse-table.md) - For static arrays
- [Arrays](../02-arrays/README.md) - Foundation concepts
