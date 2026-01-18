# Memoization

## Overview

Memoization is the top-down approach to dynamic programming. It starts with the original problem and recursively breaks it down into subproblems, caching (memoizing) the results of each subproblem to avoid redundant computation. The term comes from "memo" (to remember).

The key insight is simple: if you've already solved a subproblem, don't solve it again—just look up the answer. This transforms exponential algorithms into polynomial ones by ensuring each unique subproblem is solved exactly once.

Memoization is often the first DP approach candidates learn because it's a natural extension of recursion. You write the recursive solution first, then add a cache. This makes it particularly valuable in interviews when you need to quickly convert a brute-force solution to an efficient one.

## Time and Space Complexity

| Aspect | Complexity | Notes |
|--------|------------|-------|
| Time | O(subproblems × work per subproblem) | Each subproblem computed once |
| Space (cache) | O(number of unique subproblems) | Store all computed results |
| Space (stack) | O(recursion depth) | Call stack overhead |

**Analysis:**
- Time improves from exponential to polynomial because each subproblem is solved once
- Space includes both the memoization table AND the recursion call stack
- Stack space can cause issues for very deep recursion (consider iterative DP for large inputs)

## Key Concepts

### How Memoization Works

1. Check if the result for current input is already in the cache
2. If yes, return the cached result (cache hit)
3. If no, compute the result recursively
4. Store the computed result in the cache before returning

```
memoize(problem):
    if problem in cache:
        return cache[problem]

    result = compute_using_subproblems()
    cache[problem] = result
    return result
```

### Cache Data Structures

The choice of cache depends on what your "state" looks like:

| State Type | Cache Structure | Example |
|------------|-----------------|---------|
| Single integer | Dictionary or array | `dp[n]` for Fibonacci |
| Two integers | 2D array or tuple dict | `dp[i][j]` for grid |
| Multiple values | Tuple as key | `dp[(i, j, k)]` |
| String/sequence | String as key | `dp["abc"]` |

### Memoization vs Pure Recursion

```
Pure Recursion for fib(5):     Memoization for fib(5):

Call count: 15                  Call count: 9
                                (but only 6 compute, rest are cache hits)

fib(5)                          fib(5)
├─ fib(4)                       ├─ fib(4)
│  ├─ fib(3)                    │  ├─ fib(3)
│  │  ├─ fib(2)                 │  │  ├─ fib(2)
│  │  │  ├─ fib(1)              │  │  │  ├─ fib(1) ✓
│  │  │  └─ fib(0)              │  │  │  └─ fib(0) ✓
│  │  └─ fib(1)                 │  │  └─ fib(1) [cached] ✓
│  └─ fib(2)  [DUPLICATE]       │  └─ fib(2) [cached] ✓
│     ├─ fib(1)                 └─ fib(3) [cached] ✓
│     └─ fib(0)
└─ fib(3)     [DUPLICATE]
   ├─ fib(2)
   ...
```

## Implementation

### Basic Memoization Pattern

```python
def solve_with_memo(n: int, memo: dict = None) -> int:
    """
    Template for memoization pattern.

    Args:
        n: Problem parameter
        memo: Cache dictionary (created on first call)

    Returns:
        Solution to the problem
    """
    # Initialize memo on first call
    if memo is None:
        memo = {}

    # Base case(s)
    if n <= 0:
        return base_case_value

    # Check cache
    if n in memo:
        return memo[n]

    # Compute result using subproblems
    result = some_combination_of(
        solve_with_memo(n - 1, memo),
        solve_with_memo(n - 2, memo)
    )

    # Store in cache before returning
    memo[n] = result
    return result
```

### Using Python's functools.lru_cache

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n: int) -> int:
    """
    Fibonacci with automatic memoization using lru_cache.

    The decorator handles all caching automatically.
    maxsize=None means unlimited cache size.
    """
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)


# For problems with mutable inputs, use tuple conversion
@lru_cache(maxsize=None)
def solve_grid(grid_tuple: tuple, i: int, j: int) -> int:
    """When input is mutable (list), convert to tuple for hashing."""
    # Convert back to list for processing if needed
    grid = [list(row) for row in grid_tuple]
    # ... rest of logic
```

### 2D Memoization Example

```python
def longest_common_subsequence(text1: str, text2: str) -> int:
    """
    Find LCS length using 2D memoization.

    State: dp(i, j) = LCS length for text1[i:] and text2[j:]
    """
    memo = {}

    def dp(i: int, j: int) -> int:
        # Base case: reached end of either string
        if i == len(text1) or j == len(text2):
            return 0

        if (i, j) in memo:
            return memo[(i, j)]

        if text1[i] == text2[j]:
            # Characters match, include and move both pointers
            result = 1 + dp(i + 1, j + 1)
        else:
            # Characters don't match, try skipping each
            result = max(dp(i + 1, j), dp(i, j + 1))

        memo[(i, j)] = result
        return result

    return dp(0, 0)
```

### Memoization with Multiple Parameters

```python
def min_cost_path(grid: list[list[int]]) -> int:
    """
    Find minimum cost path from top-left to bottom-right.
    Can only move right or down.
    """
    if not grid or not grid[0]:
        return 0

    m, n = len(grid), len(grid[0])
    memo = {}

    def dp(i: int, j: int) -> int:
        # Base case: destination
        if i == m - 1 and j == n - 1:
            return grid[i][j]

        # Out of bounds
        if i >= m or j >= n:
            return float('inf')

        if (i, j) in memo:
            return memo[(i, j)]

        # Current cell cost + min of going right or down
        result = grid[i][j] + min(dp(i + 1, j), dp(i, j + 1))

        memo[(i, j)] = result
        return result

    return dp(0, 0)
```

## Common Patterns

### Pattern 1: Convert Recursion to Memoization

**When to use:** You have a working recursive solution with overlapping subproblems

**Approach:**
1. Write the pure recursive solution first
2. Identify the parameters that define a subproblem (the "state")
3. Add a cache keyed by these parameters
4. Check cache at start, store result before return

**Example problems:** Any DP problem where you start with brute force

### Pattern 2: Grid/Matrix Memoization

**When to use:** Problems on 2D grids with paths or regions

**Approach:**
1. State is typically `(row, col)` position
2. Recursively explore valid moves (up/down/left/right or subset)
3. Combine results from subproblems
4. Cache based on position

**Example problems:** Unique Paths, Minimum Path Sum, Triangle

### Pattern 3: String Matching Memoization

**When to use:** Comparing two strings or sequences

**Approach:**
1. State is typically `(index1, index2)` for positions in each string
2. Compare characters, recurse based on match/mismatch
3. Common to have O(n*m) subproblems

**Example problems:** LCS, Edit Distance, Wildcard Matching

## Interview Tips

### Questions to Ask the Interviewer
- What's the maximum input size? (Helps determine if recursion depth is a concern)
- Can I use Python's lru_cache or should I implement manually?
- Is the input hashable? (Affects cache key strategy)

### Common Mistakes to Avoid
- **Forgetting to pass memo:** If using explicit dict, pass it to recursive calls
- **Mutable default argument:** Use `memo=None` and create inside, not `memo={}`
- **Wrong cache key:** Make sure the key uniquely identifies the subproblem
- **Not handling base cases first:** Check base cases before cache lookup

### Optimization Opportunities
- Use `@lru_cache` for cleaner code in interviews
- Consider `@cache` (Python 3.9+) which is simpler than `lru_cache`
- For very large inputs, switch to iterative DP to avoid stack overflow

### What Interviewers Look For
- Clean separation of base cases, cache check, and computation
- Correct identification of state (cache key)
- Understanding of time/space complexity
- Ability to trace through the recursion with an example

## Corner Cases

- **Empty input:** Handle before starting recursion
- **Single element:** Often a base case
- **Very deep recursion:** Python default limit is ~1000; may need `sys.setrecursionlimit()`
- **Unhashable state:** Convert lists to tuples for use as dict keys
- **Floating point keys:** Be careful with float precision in cache keys

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Climbing Stairs | Easy | [LeetCode 70](https://leetcode.com/problems/climbing-stairs) | Classic intro |
| Unique Paths | Medium | [LeetCode 62](https://leetcode.com/problems/unique-paths) | 2D memoization |
| Coin Change | Medium | [LeetCode 322](https://leetcode.com/problems/coin-change) | Min subproblem |
| Longest Common Subsequence | Medium | [LeetCode 1143](https://leetcode.com/problems/longest-common-subsequence) | String DP |
| Word Break | Medium | [LeetCode 139](https://leetcode.com/problems/word-break) | String partitioning |

### Recommended Practice Order
1. Start with Climbing Stairs - simple 1D memoization
2. Try Unique Paths - extend to 2D
3. Practice Coin Change - unbounded choices
4. Challenge with LCS - two sequences

## Related Topics

- [DP Introduction](./01-dp-introduction.md) - Overview of dynamic programming
- [Tabulation](./03-tabulation.md) - Bottom-up alternative to memoization
- [Recursion Basics](../01-fundamentals/04-recursion-basics.md) - Foundation for memoization
