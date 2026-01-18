# Tabulation

## Overview

Tabulation is the bottom-up approach to dynamic programming. Instead of starting with the original problem and recursively breaking it down (like memoization), tabulation starts from the smallest subproblems and builds up to the final answer by filling a table iteratively.

The key insight is that if you know the order in which subproblems depend on each other, you can solve them in that order, eliminating the need for recursion entirely. This avoids recursion overhead and stack depth limitations.

Tabulation is often preferred in production code and competitive programming because it's typically faster (no function call overhead), avoids stack overflow issues, and makes space optimization more straightforward. In interviews, being able to convert a memoized solution to tabulation demonstrates deep understanding.

## Time and Space Complexity

| Aspect | Complexity | Notes |
|--------|------------|-------|
| Time | O(subproblems × work per subproblem) | Same as memoization |
| Space | O(table size) | No recursion stack |
| Optimized Space | O(1) to O(n) | Often reducible |

**Analysis:**
- Time complexity is identical to memoization
- Space is often better because there's no recursion stack
- Tabulation makes space optimization patterns more visible

## Key Concepts

### Bottom-Up Construction

Start from the smallest subproblems (base cases) and work your way up to the answer.

```
Fibonacci Tabulation:

Index:   0    1    2    3    4    5
Value:   0    1    ?    ?    ?    ?     (start with base cases)
         0    1    1    ?    ?    ?     (dp[2] = dp[1] + dp[0])
         0    1    1    2    ?    ?     (dp[3] = dp[2] + dp[1])
         0    1    1    2    3    ?     (dp[4] = dp[3] + dp[2])
         0    1    1    2    3    5     (dp[5] = dp[4] + dp[3])

Answer: dp[5] = 5
```

### Table Design

The table structure mirrors your state definition:

| State Definition | Table Structure | Example |
|------------------|-----------------|---------|
| `dp[i]` | 1D array | Fibonacci, House Robber |
| `dp[i][j]` | 2D array | LCS, Grid paths |
| `dp[i][j][k]` | 3D array | 3-state problems |

### Iteration Order

The iteration order must ensure that when you compute `dp[i]`, all values it depends on are already computed.

```python
# For dp[i] = dp[i-1] + dp[i-2]
# Iterate forward: i = 2, 3, 4, ..., n

# For dp[i] = max(dp[i+1], dp[i+2])
# Iterate backward: i = n-1, n-2, ..., 0

# For 2D: dp[i][j] = dp[i-1][j] + dp[i][j-1]
# Iterate by rows, then columns (or columns, then rows)
```

## Implementation

### Basic Tabulation Pattern

```python
def solve_tabulation(n: int) -> int:
    """
    Template for tabulation pattern.

    Args:
        n: Problem size

    Returns:
        Solution to the problem
    """
    # Handle edge cases
    if n <= 0:
        return base_case_value

    # Create DP table
    dp = [0] * (n + 1)

    # Initialize base cases
    dp[0] = base_value_0
    dp[1] = base_value_1

    # Fill table in correct order
    for i in range(2, n + 1):
        dp[i] = some_combination(dp[i - 1], dp[i - 2])

    # Return answer
    return dp[n]
```

### Fibonacci Tabulation

```python
def fib_tabulation(n: int) -> int:
    """
    Calculate nth Fibonacci number using tabulation.

    Time: O(n)
    Space: O(n)
    """
    if n <= 1:
        return n

    dp = [0] * (n + 1)
    dp[0] = 0
    dp[1] = 1

    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]


def fib_optimized(n: int) -> int:
    """
    Space-optimized Fibonacci - only keep last two values.

    Time: O(n)
    Space: O(1)
    """
    if n <= 1:
        return n

    prev2, prev1 = 0, 1

    for _ in range(2, n + 1):
        curr = prev1 + prev2
        prev2 = prev1
        prev1 = curr

    return prev1
```

### 2D Tabulation Example

```python
def unique_paths(m: int, n: int) -> int:
    """
    Count unique paths in m×n grid from top-left to bottom-right.
    Can only move right or down.

    Time: O(m*n)
    Space: O(m*n) -> can optimize to O(n)
    """
    # Create 2D table
    dp = [[0] * n for _ in range(m)]

    # Base cases: first row and first column have only 1 path
    for i in range(m):
        dp[i][0] = 1
    for j in range(n):
        dp[0][j] = 1

    # Fill table
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1]

    return dp[m - 1][n - 1]


def unique_paths_optimized(m: int, n: int) -> int:
    """
    Space-optimized version - only keep one row.

    Time: O(m*n)
    Space: O(n)
    """
    dp = [1] * n  # First row is all 1s

    for i in range(1, m):
        for j in range(1, n):
            dp[j] += dp[j - 1]  # dp[j] already has value from row above

    return dp[n - 1]
```

### Coin Change Tabulation

```python
def coin_change(coins: list[int], amount: int) -> int:
    """
    Find minimum coins needed to make amount.

    State: dp[a] = min coins to make amount a
    Recurrence: dp[a] = min(dp[a - coin] + 1) for each coin

    Time: O(amount * len(coins))
    Space: O(amount)
    """
    # dp[i] = min coins to make amount i
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0  # Base case: 0 coins for amount 0

    for a in range(1, amount + 1):
        for coin in coins:
            if coin <= a and dp[a - coin] != float('inf'):
                dp[a] = min(dp[a], dp[a - coin] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1
```

### String DP Tabulation

```python
def longest_common_subsequence(text1: str, text2: str) -> int:
    """
    Find length of longest common subsequence.

    State: dp[i][j] = LCS length for text1[:i] and text2[:j]

    Time: O(m*n)
    Space: O(m*n) -> can optimize to O(min(m,n))
    """
    m, n = len(text1), len(text2)

    # dp[i][j] = LCS of text1[:i] and text2[:j]
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    return dp[m][n]
```

## Common Patterns

### Pattern 1: 1D Table with Rolling Variables

**When to use:** When current state only depends on last 1-2 states

**Approach:**
1. Identify that dp[i] only needs dp[i-1] (or dp[i-1] and dp[i-2])
2. Replace array with 1-2 variables
3. Update variables each iteration

**Example problems:** Fibonacci, Climbing Stairs, House Robber

```python
# Before: dp = [0] * (n+1), O(n) space
# After: prev1, prev2 variables, O(1) space
```

### Pattern 2: 2D to 1D Optimization

**When to use:** When each row only depends on the previous row

**Approach:**
1. Notice that dp[i][j] only uses dp[i-1][...]
2. Keep only one row (or two rows) instead of full matrix
3. Be careful about iteration order

**Example problems:** Unique Paths, LCS, Edit Distance

```python
# Before: dp[m][n], O(m*n) space
# After: dp[n] (one row), O(n) space
```

### Pattern 3: Forward vs Backward Fill

**When to use:** When dependencies go in different directions

**Approach:**
1. Analyze which subproblems each cell depends on
2. Choose iteration order so dependencies are satisfied
3. Forward: i=0 to n; Backward: i=n to 0

**Example problems:**
- Forward: Most standard DP
- Backward: Some string problems, House Robber III

## Interview Tips

### Questions to Ask the Interviewer
- What are the input size limits? (Determines if O(n²) space is acceptable)
- Should I optimize space or is clarity more important?
- Would you like me to explain the recurrence first?

### Common Mistakes to Avoid
- **Wrong iteration order:** Dependencies must be computed before they're used
- **Off-by-one errors:** Be careful with 0-indexed vs 1-indexed tables
- **Forgetting base cases:** Initialize all base cases before the main loop
- **Wrong initialization value:** Use 0, infinity, or -infinity appropriately

### Optimization Opportunities
- Check if current row only depends on previous row → reduce to 1D
- Check if only last 2 values needed → reduce to O(1)
- Consider if you can build answer while filling (avoid second pass)

### What Interviewers Look For
- Clear table/state definition before coding
- Correct initialization of base cases
- Proper iteration order
- Ability to trace through with small example
- Space optimization awareness

## Corner Cases

- **Empty input:** Handle before creating table
- **Size 0 or 1:** Often need special handling
- **Single row/column in 2D:** Make sure base case covers this
- **Very large inputs:** Consider if O(n) space is needed vs O(1)
- **Integer overflow:** Be aware of large intermediate values

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Fibonacci Number | Easy | [LeetCode 509](https://leetcode.com/problems/fibonacci-number) | 1D tabulation |
| Climbing Stairs | Easy | [LeetCode 70](https://leetcode.com/problems/climbing-stairs) | Space optimization |
| Unique Paths | Medium | [LeetCode 62](https://leetcode.com/problems/unique-paths) | 2D tabulation |
| Minimum Path Sum | Medium | [LeetCode 64](https://leetcode.com/problems/minimum-path-sum) | 2D with values |
| Longest Common Subsequence | Medium | [LeetCode 1143](https://leetcode.com/problems/longest-common-subsequence) | String DP |

### Recommended Practice Order
1. Start with Fibonacci - understand basic pattern
2. Try Climbing Stairs - practice space optimization
3. Move to Unique Paths - learn 2D tabulation
4. Practice LCS - master string DP

## Related Topics

- [DP Introduction](./01-dp-introduction.md) - Overview of dynamic programming
- [Memoization](./02-memoization.md) - Top-down alternative
- [Unique Paths](./14-unique-paths.md) - Grid DP patterns
