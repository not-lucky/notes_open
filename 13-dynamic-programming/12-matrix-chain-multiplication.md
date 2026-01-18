# Matrix Chain Multiplication

## Overview

Matrix Chain Multiplication (MCM) asks: given a sequence of matrices, find the most efficient way to multiply them together. While the result is the same regardless of multiplication order (matrix multiplication is associative), different orderings require different numbers of scalar multiplications.

This problem introduces the "interval DP" pattern where we consider all possible ways to split a range into subranges. It's a classic example of optimization over intervals, teaching how to think about problems where you must choose where to make a "cut" or "split."

MCM appears in interviews as a stepping stone to harder interval DP problems like burst balloons, minimum cost to merge stones, and optimal BST construction. Understanding MCM's pattern unlocks an entire category of problems.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | O(2^n) | O(n) | Exponential, try all splits |
| Memoization | O(n³) | O(n²) | Standard approach |
| Tabulation | O(n³) | O(n²) | Standard approach |

**Analysis:**
- There are O(n²) subproblems (all intervals [i, j])
- Each subproblem tries O(n) split points
- Total: O(n²) × O(n) = O(n³)
- Space: O(n²) for the DP table

## Key Concepts

### Matrix Dimensions Representation

Matrices are represented by their dimensions. For a chain of n matrices, we use an array of n+1 dimensions:
- Matrix A[i] has dimensions p[i-1] × p[i]
- Multiplying A[i] × A[i+1] costs p[i-1] × p[i] × p[i+1]

```
Example: dimensions = [10, 30, 5, 60]
- Matrix 1: 10 × 30
- Matrix 2: 30 × 5
- Matrix 3: 5 × 60

(M1 × M2) × M3: (10×30×5) + (10×5×60) = 1500 + 3000 = 4500
M1 × (M2 × M3): (30×5×60) + (10×30×60) = 9000 + 18000 = 27000

Optimal is 4500!
```

### The Interval DP Pattern

For any interval [i, j], we must choose where to split:
- Try all split points k from i to j-1
- Left subchain: [i, k], right subchain: [k+1, j]
- Cost = cost(left) + cost(right) + cost(combining results)

```
dp[i][j] = min cost to multiply matrices i to j
dp[i][j] = min(dp[i][k] + dp[k+1][j] + dims[i-1] × dims[k] × dims[j])
           for all k in [i, j-1]
```

### Iteration Order for Tabulation

For interval DP, we must compute smaller intervals before larger ones:
- Order by interval length (gap = j - i)
- Start with length 0 (single matrices, cost = 0)
- Then length 1, 2, ..., n-1

## Implementation

### Basic MCM with Memoization

```python
def matrix_chain_order(dims: list[int]) -> int:
    """
    Find minimum cost to multiply chain of matrices.

    dims[i-1] × dims[i] gives dimensions of matrix i.
    n matrices means dims has n+1 elements.

    Time: O(n³)
    Space: O(n²)
    """
    n = len(dims) - 1  # Number of matrices
    memo = {}

    def dp(i: int, j: int) -> int:
        """Min cost to multiply matrices i through j (1-indexed)."""
        # Base case: single matrix, no multiplication
        if i == j:
            return 0

        if (i, j) in memo:
            return memo[(i, j)]

        result = float('inf')

        # Try all split points
        for k in range(i, j):
            # Cost = left chain + right chain + combining
            cost = (dp(i, k) + dp(k + 1, j) +
                    dims[i - 1] * dims[k] * dims[j])
            result = min(result, cost)

        memo[(i, j)] = result
        return result

    return dp(1, n)
```

### MCM with Tabulation

```python
def matrix_chain_order_table(dims: list[int]) -> int:
    """
    Tabulation version of MCM.

    Time: O(n³)
    Space: O(n²)
    """
    n = len(dims) - 1  # Number of matrices

    # dp[i][j] = min cost to multiply matrices i through j
    dp = [[0] * (n + 1) for _ in range(n + 1)]

    # Iterate by chain length
    for length in range(2, n + 1):  # length >= 2 for non-trivial chains
        for i in range(1, n - length + 2):
            j = i + length - 1
            dp[i][j] = float('inf')

            # Try all split points
            for k in range(i, j):
                cost = (dp[i][k] + dp[k + 1][j] +
                        dims[i - 1] * dims[k] * dims[j])
                dp[i][j] = min(dp[i][j], cost)

    return dp[1][n]
```

### MCM with Parenthesization Recovery

```python
def matrix_chain_with_order(dims: list[int]) -> tuple[int, str]:
    """
    Return minimum cost and the optimal parenthesization.

    Time: O(n³)
    Space: O(n²)
    """
    n = len(dims) - 1

    dp = [[0] * (n + 1) for _ in range(n + 1)]
    split = [[0] * (n + 1) for _ in range(n + 1)]

    for length in range(2, n + 1):
        for i in range(1, n - length + 2):
            j = i + length - 1
            dp[i][j] = float('inf')

            for k in range(i, j):
                cost = (dp[i][k] + dp[k + 1][j] +
                        dims[i - 1] * dims[k] * dims[j])
                if cost < dp[i][j]:
                    dp[i][j] = cost
                    split[i][j] = k

    def build_parens(i: int, j: int) -> str:
        if i == j:
            return f"M{i}"
        k = split[i][j]
        left = build_parens(i, k)
        right = build_parens(k + 1, j)
        return f"({left} × {right})"

    return dp[1][n], build_parens(1, n)
```

### Burst Balloons (MCM Variant)

```python
def max_coins(nums: list[int]) -> int:
    """
    Pop balloons to maximize coins. When popping balloon i,
    earn nums[i-1] * nums[i] * nums[i+1] coins.

    Key insight: Think about which balloon to pop LAST in range.
    This determines the boundaries for subproblems.

    Time: O(n³)
    Space: O(n²)
    """
    # Add virtual balloons at ends
    nums = [1] + nums + [1]
    n = len(nums)

    # dp[i][j] = max coins from popping balloons between i and j (exclusive)
    dp = [[0] * n for _ in range(n)]

    # Iterate by gap size
    for length in range(2, n):  # gap = j - i
        for i in range(n - length):
            j = i + length

            # Try each balloon as the LAST to pop
            for k in range(i + 1, j):
                coins = nums[i] * nums[k] * nums[j]
                total = dp[i][k] + coins + dp[k][j]
                dp[i][j] = max(dp[i][j], total)

    return dp[0][n - 1]
```

### Minimum Cost to Merge Stones

```python
def merge_stones(stones: list[int], k: int) -> int:
    """
    Merge K consecutive piles into one. Cost = sum of stones merged.
    Find minimum total cost to merge all into one pile.

    Time: O(n³)
    Space: O(n²)
    """
    n = len(stones)

    # Check if it's possible to merge all
    if (n - 1) % (k - 1) != 0:
        return -1

    # Prefix sums for quick range sum
    prefix = [0] * (n + 1)
    for i in range(n):
        prefix[i + 1] = prefix[i] + stones[i]

    def range_sum(i: int, j: int) -> int:
        return prefix[j + 1] - prefix[i]

    # dp[i][j] = min cost to optimally merge stones[i:j+1]
    # where we reduce as much as possible
    dp = [[0] * n for _ in range(n)]

    for length in range(k, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            dp[i][j] = float('inf')

            # Try all split points (step by k-1)
            for mid in range(i, j, k - 1):
                dp[i][j] = min(dp[i][j], dp[i][mid] + dp[mid + 1][j])

            # If this range can be merged into one pile
            if (j - i) % (k - 1) == 0:
                dp[i][j] += range_sum(i, j)

    return dp[0][n - 1]
```

## Common Patterns

### Pattern 1: Optimal Split Point

**When to use:** Find best way to partition a range

**Approach:**
1. dp[i][j] = optimal solution for range [i, j]
2. Try all split points k in the range
3. Combine left and right subproblems
4. Add cost of the split/merge operation

**Example problems:** MCM, Minimum Score Triangulation

### Pattern 2: Last Element to Process

**When to use:** Each element affects neighbors

**Approach:**
1. Instead of first to process, think about LAST
2. When k is last, boundaries are fixed (i, k, j)
3. This gives cleaner subproblem definitions

**Example problems:** Burst Balloons, Remove Boxes

### Pattern 3: Iteration by Interval Length

**When to use:** Tabulation for interval DP

**Approach:**
1. Outer loop: length from small to large
2. Inner loop: starting position
3. Innermost loop: split points
4. Ensures dependencies are computed

**Example problems:** All interval DP problems

## Interview Tips

### Questions to Ask the Interviewer
- Are matrix dimensions guaranteed to be compatible?
- Do I need the optimal order or just the cost?
- What if there's only one matrix (or zero)?

### Common Mistakes to Avoid
- **Wrong index bounds:** Be very careful with 0 vs 1 indexing
- **Wrong loop order:** Smaller intervals must be computed first
- **Forgetting base cases:** Single elements have cost 0
- **Off-by-one in split loop:** k goes from i to j-1

### Optimization Opportunities
- For specific problems, Hu-Shing algorithm gives O(n log n) for MCM
- Knuth's optimization can reduce some interval DPs to O(n²)
- Space can be harder to optimize for interval DP

### What Interviewers Look For
- Understanding of interval DP pattern
- Correct loop ordering for tabulation
- Ability to identify MCM pattern in disguise
- Clear explanation of what each subproblem represents

## Corner Cases

- **Single matrix:** Cost is 0
- **Two matrices:** No choice, one multiplication
- **All same dimensions:** Still need to compute
- **Very long thin matrices:** May have very different costs

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Matrix Chain Multiplication | Medium | Classic DP | Standard interval DP |
| Burst Balloons | Hard | [LeetCode 312](https://leetcode.com/problems/burst-balloons) | Last to pop |
| Minimum Cost Tree From Leaf Values | Medium | [LeetCode 1130](https://leetcode.com/problems/minimum-cost-tree-from-leaf-values) | MCM variant |
| Minimum Score Triangulation | Medium | [LeetCode 1039](https://leetcode.com/problems/minimum-score-triangulation-of-polygon) | Polygon splitting |
| Merge Stones | Hard | [LeetCode 1000](https://leetcode.com/problems/minimum-cost-to-merge-stones) | K-merge variant |

### Recommended Practice Order
1. Matrix Chain Multiplication - understand the pattern
2. Minimum Cost Tree - simpler variant
3. Burst Balloons - "last to process" thinking
4. Merge Stones - harder variant

## Related Topics

- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
- [Palindrome DP](./13-palindrome-dp.md) - Another interval pattern
- [Tabulation](./03-tabulation.md) - Loop order for interval DP
