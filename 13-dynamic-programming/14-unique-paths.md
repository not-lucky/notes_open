# Unique Paths

## Overview

Unique Paths problems involve counting or finding paths through a grid, typically from top-left to bottom-right, with movement restricted to right and down (or some variation). These problems are fundamental examples of 2D dynamic programming where the value at each cell depends on adjacent cells.

The basic problem has a beautiful mathematical solution using combinatorics (the path is a sequence of m-1 down moves and n-1 right moves), but the DP approach generalizes to handle obstacles, costs, and other constraints that break the combinatorial solution.

Grid DP problems are interview favorites because they're visual, intuitive, and have clear extensions. They test understanding of 2D DP state transitions and naturally lead to discussions about space optimization.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Math (Combinatorics) | O(min(m,n)) | O(1) | Only for basic problem |
| DP (2D) | O(m × n) | O(m × n) | Standard approach |
| DP (1D) | O(m × n) | O(n) | Space optimized |
| DFS + Memo | O(m × n) | O(m × n) | Top-down |

**Analysis:**
- Each cell is visited once with O(1) work
- Space optimization is possible because each row only depends on current and previous row
- For the basic problem, math gives O(1) space; for variants, DP is needed

## Key Concepts

### The Basic Recurrence

For counting paths in a grid:
```
dp[i][j] = number of paths to reach cell (i, j)

If we can only move right or down:
dp[i][j] = dp[i-1][j] + dp[i][j-1]
           (from top)   (from left)

Base case: dp[0][j] = 1, dp[i][0] = 1 (only one way to reach first row/column)
```

### Mathematical Solution

For an m×n grid:
- Total moves needed: (m-1) + (n-1) = m + n - 2
- Need to choose which (m-1) of these are "down" moves
- Answer: C(m+n-2, m-1) = (m+n-2)! / ((m-1)! × (n-1)!)

### Grid with Obstacles

When cells are blocked:
```
If grid[i][j] is obstacle:
    dp[i][j] = 0
Else:
    dp[i][j] = dp[i-1][j] + dp[i][j-1]
```

## Implementation

### Unique Paths (Basic)

```python
def unique_paths(m: int, n: int) -> int:
    """
    Count unique paths in m×n grid from top-left to bottom-right.
    Can only move right or down.

    Time: O(m × n)
    Space: O(n) - using 1D array
    """
    # dp[j] = paths to reach column j in current row
    dp = [1] * n  # First row: all 1s

    for i in range(1, m):
        for j in range(1, n):
            dp[j] += dp[j - 1]  # dp[j] already has value from row above

    return dp[n - 1]


def unique_paths_2d(m: int, n: int) -> int:
    """
    2D DP version (clearer but more space).

    Time: O(m × n)
    Space: O(m × n)
    """
    dp = [[1] * n for _ in range(m)]

    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1]

    return dp[m - 1][n - 1]


def unique_paths_math(m: int, n: int) -> int:
    """
    Mathematical solution using combinatorics.
    C(m+n-2, m-1) = paths (choosing which moves are "down")

    Time: O(min(m, n))
    Space: O(1)
    """
    from math import comb
    return comb(m + n - 2, m - 1)
```

### Unique Paths II (With Obstacles)

```python
def unique_paths_with_obstacles(grid: list[list[int]]) -> int:
    """
    Count paths avoiding obstacles (1 = obstacle, 0 = free).

    Time: O(m × n)
    Space: O(n)
    """
    if not grid or grid[0][0] == 1:
        return 0

    m, n = len(grid), len(grid[0])
    dp = [0] * n
    dp[0] = 1

    for i in range(m):
        for j in range(n):
            if grid[i][j] == 1:
                dp[j] = 0
            elif j > 0:
                dp[j] += dp[j - 1]

    return dp[n - 1]
```

### Minimum Path Sum

```python
def min_path_sum(grid: list[list[int]]) -> int:
    """
    Find path with minimum sum from top-left to bottom-right.

    dp[i][j] = min sum to reach (i, j)
    dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])

    Time: O(m × n)
    Space: O(n)
    """
    if not grid:
        return 0

    m, n = len(grid), len(grid[0])
    dp = [float('inf')] * n
    dp[0] = 0

    for i in range(m):
        dp[0] += grid[i][0]
        for j in range(1, n):
            dp[j] = grid[i][j] + min(dp[j], dp[j - 1])

    return dp[n - 1]


def min_path_sum_2d(grid: list[list[int]]) -> int:
    """
    2D version (clearer).

    Time: O(m × n)
    Space: O(m × n)
    """
    m, n = len(grid), len(grid[0])
    dp = [[0] * n for _ in range(m)]

    dp[0][0] = grid[0][0]

    # First row
    for j in range(1, n):
        dp[0][j] = dp[0][j - 1] + grid[0][j]

    # First column
    for i in range(1, m):
        dp[i][0] = dp[i - 1][0] + grid[i][0]

    # Rest of grid
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = grid[i][j] + min(dp[i - 1][j], dp[i][j - 1])

    return dp[m - 1][n - 1]
```

### Dungeon Game

```python
def dungeon_game(dungeon: list[list[int]]) -> int:
    """
    Find minimum initial health to reach bottom-right.
    Each cell adds/subtracts health. Health must stay > 0.

    Key insight: Work BACKWARDS from destination.
    At each cell, calculate min health needed to continue.

    Time: O(m × n)
    Space: O(n)
    """
    if not dungeon:
        return 1

    m, n = len(dungeon), len(dungeon[0])

    # dp[j] = min health needed at (current row, j) to survive
    dp = [float('inf')] * n
    dp[n - 1] = 1

    for i in range(m - 1, -1, -1):
        for j in range(n - 1, -1, -1):
            if i == m - 1 and j == n - 1:
                # Destination: need at least 1 health after this cell
                dp[j] = max(1, 1 - dungeon[i][j])
            else:
                # Min health needed from going right or down
                right = dp[j + 1] if j + 1 < n else float('inf')
                down = dp[j] if i + 1 < m else float('inf')
                min_next = min(right, down)

                # Health needed at this cell
                dp[j] = max(1, min_next - dungeon[i][j])

    return dp[0]
```

### Triangle (Minimum Path Sum)

```python
def minimum_total(triangle: list[list[int]]) -> int:
    """
    Find min path sum from top to bottom of triangle.
    Each step can go to adjacent number in row below.

    Work from bottom up - cleaner than top down.

    Time: O(n²) where n = number of rows
    Space: O(n)
    """
    if not triangle:
        return 0

    # Start with bottom row
    dp = triangle[-1][:]

    # Work up
    for i in range(len(triangle) - 2, -1, -1):
        for j in range(len(triangle[i])):
            dp[j] = triangle[i][j] + min(dp[j], dp[j + 1])

    return dp[0]
```

### Out of Boundary Paths

```python
def find_paths(m: int, n: int, max_moves: int, start_row: int, start_col: int) -> int:
    """
    Count paths that go out of grid boundary in exactly max_moves moves.

    Time: O(m × n × max_moves)
    Space: O(m × n)
    """
    MOD = 10**9 + 7

    # dp[i][j] = paths ending at (i, j)
    dp = [[0] * n for _ in range(m)]
    dp[start_row][start_col] = 1
    result = 0

    for _ in range(max_moves):
        new_dp = [[0] * n for _ in range(m)]

        for i in range(m):
            for j in range(n):
                if dp[i][j] == 0:
                    continue

                # Try all 4 directions
                for di, dj in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
                    ni, nj = i + di, j + dj

                    if 0 <= ni < m and 0 <= nj < n:
                        new_dp[ni][nj] = (new_dp[ni][nj] + dp[i][j]) % MOD
                    else:
                        result = (result + dp[i][j]) % MOD

        dp = new_dp

    return result
```

## Common Patterns

### Pattern 1: Count Paths

**When to use:** "How many ways to reach destination?"

**Approach:**
1. dp[i][j] = number of paths to (i, j)
2. Sum paths from all valid previous positions
3. Base case: start position has 1 path

**Example problems:** Unique Paths, Unique Paths II

### Pattern 2: Min/Max Path Value

**When to use:** "Find optimal path value"

**Approach:**
1. dp[i][j] = optimal value to reach (i, j)
2. Take min/max from valid previous positions + current cell
3. Handle first row/column specially

**Example problems:** Minimum Path Sum, Triangle

### Pattern 3: Backward DP

**When to use:** Optimal value depends on what comes after

**Approach:**
1. Start from destination, work backwards
2. dp[i][j] = value needed AT this cell to succeed
3. Often cleaner than forward DP for certain problems

**Example problems:** Dungeon Game, Cherry Pickup

## Interview Tips

### Questions to Ask the Interviewer
- What moves are allowed? (Right/down only? All 4 directions?)
- Are there obstacles or constraints?
- Is the grid guaranteed to be non-empty?
- What about negative values in cells?

### Common Mistakes to Avoid
- **Forgetting base cases:** First row/column often need special handling
- **Wrong direction for backward DP:** Think carefully about dependencies
- **Off-by-one errors:** Grid indexing is error-prone
- **Not handling obstacles correctly:** Set dp to 0, not skip the cell

### Optimization Opportunities
- Space: O(m×n) → O(n) using 1D array
- For basic unique paths: use math formula O(1) space
- Early termination if goal is reachability

### What Interviewers Look For
- Clear state definition
- Correct handling of boundaries
- Space optimization awareness
- Ability to extend to harder variants

## Corner Cases

- **1×1 grid:** Usually return grid[0][0] or 1
- **First row/column:** Only one path to each cell
- **All obstacles:** Return 0
- **Obstacle at start/end:** Return 0 or impossible
- **Large grids:** Use modulo for counting problems

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Unique Paths | Medium | [LeetCode 62](https://leetcode.com/problems/unique-paths) | Basic grid DP |
| Unique Paths II | Medium | [LeetCode 63](https://leetcode.com/problems/unique-paths-ii) | With obstacles |
| Minimum Path Sum | Medium | [LeetCode 64](https://leetcode.com/problems/minimum-path-sum) | Path value |
| Triangle | Medium | [LeetCode 120](https://leetcode.com/problems/triangle) | Non-rectangular |
| Dungeon Game | Hard | [LeetCode 174](https://leetcode.com/problems/dungeon-game) | Backward DP |

### Recommended Practice Order
1. Unique Paths - understand basic pattern
2. Minimum Path Sum - add values to paths
3. Unique Paths II - handle obstacles
4. Triangle - non-rectangular grid
5. Dungeon Game - backward DP

## Related Topics

- [Minimum Path Sum](./15-minimum-path-sum.md) - Detailed path value DP
- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
- [Tabulation](./03-tabulation.md) - Iteration patterns
