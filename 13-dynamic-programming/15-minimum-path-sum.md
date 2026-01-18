# Minimum Path Sum

## Overview

Minimum Path Sum problems extend basic grid traversal by assigning values to cells and asking for the path with minimum total cost. These problems are foundational for understanding optimization over grids and naturally lead to more complex scenarios like multiple paths, variable costs, and k-dimensional grids.

The classic problem asks for the minimum sum path from top-left to bottom-right, moving only right or down. This simple setup teaches the core pattern that applies to countless variants: at each cell, consider all ways to arrive and take the optimal one.

These problems appear frequently in interviews because they're visual, have clear recurrences, and extend to interesting variants. They also demonstrate space optimization techniques and can be solved both top-down and bottom-up.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| DP (2D) | O(m × n) | O(m × n) | Standard approach |
| DP (1D) | O(m × n) | O(n) | Space optimized |
| DP (in-place) | O(m × n) | O(1) | Modify input grid |
| Memoization | O(m × n) | O(m × n) | Top-down |

**Analysis:**
- Each cell computed once with O(1) work
- Space optimization works because each cell depends only on cell above and cell to left
- In-place modification uses O(1) extra space but mutates input

## Key Concepts

### The Basic Recurrence

For minimum path sum:
```
dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])
           (current)     (from top)    (from left)

Base cases:
- dp[0][0] = grid[0][0]
- dp[i][0] = dp[i-1][0] + grid[i][0]  (first column)
- dp[0][j] = dp[0][j-1] + grid[0][j]  (first row)
```

### In-Place Modification

Instead of extra space, modify the input grid:
```python
for i in range(m):
    for j in range(n):
        if i == 0 and j == 0: continue
        elif i == 0: grid[i][j] += grid[i][j-1]
        elif j == 0: grid[i][j] += grid[i-1][j]
        else: grid[i][j] += min(grid[i-1][j], grid[i][j-1])
```

### Maximum vs Minimum

Same pattern, different aggregation:
- **Minimum path:** Use `min` in recurrence
- **Maximum path:** Use `max` in recurrence
- **Count paths:** Use `+` (sum possibilities)

## Implementation

### Minimum Path Sum (Standard)

```python
def min_path_sum(grid: list[list[int]]) -> int:
    """
    Find minimum sum path from top-left to bottom-right.
    Can only move right or down.

    Time: O(m × n)
    Space: O(n)
    """
    if not grid or not grid[0]:
        return 0

    m, n = len(grid), len(grid[0])

    # dp[j] = min sum to reach current row, column j
    dp = [0] * n

    for i in range(m):
        for j in range(n):
            if i == 0 and j == 0:
                dp[j] = grid[i][j]
            elif i == 0:
                dp[j] = dp[j - 1] + grid[i][j]
            elif j == 0:
                dp[j] = dp[j] + grid[i][j]
            else:
                dp[j] = min(dp[j], dp[j - 1]) + grid[i][j]

    return dp[n - 1]
```

### Minimum Path Sum (In-Place)

```python
def min_path_sum_inplace(grid: list[list[int]]) -> int:
    """
    In-place modification - O(1) extra space.
    Warning: Modifies input grid.

    Time: O(m × n)
    Space: O(1)
    """
    if not grid:
        return 0

    m, n = len(grid), len(grid[0])

    # Fill first row
    for j in range(1, n):
        grid[0][j] += grid[0][j - 1]

    # Fill first column
    for i in range(1, m):
        grid[i][0] += grid[i - 1][0]

    # Fill rest
    for i in range(1, m):
        for j in range(1, n):
            grid[i][j] += min(grid[i - 1][j], grid[i][j - 1])

    return grid[m - 1][n - 1]
```

### Path with Maximum Probability

```python
def max_probability(n: int, edges: list[list[int]], probs: list[float],
                   start: int, end: int) -> float:
    """
    Maximum probability path in graph.
    Edge weights are probabilities (multiply, not add).

    Uses Dijkstra-like approach or DP on graph.

    Time: O(E log V) with Dijkstra
    """
    import heapq
    from collections import defaultdict

    # Build adjacency list
    graph = defaultdict(list)
    for i, (u, v) in enumerate(edges):
        graph[u].append((v, probs[i]))
        graph[v].append((u, probs[i]))

    # Max heap (negate for max)
    heap = [(-1.0, start)]  # (negative probability, node)
    best = {start: 1.0}

    while heap:
        neg_prob, node = heapq.heappop(heap)
        prob = -neg_prob

        if node == end:
            return prob

        if prob < best.get(node, 0):
            continue

        for neighbor, edge_prob in graph[node]:
            new_prob = prob * edge_prob
            if new_prob > best.get(neighbor, 0):
                best[neighbor] = new_prob
                heapq.heappush(heap, (-new_prob, neighbor))

    return 0.0
```

### Minimum Falling Path Sum

```python
def min_falling_path_sum(matrix: list[list[int]]) -> int:
    """
    Start from any cell in first row, end at any cell in last row.
    Can move to adjacent cells in row below (down-left, down, down-right).

    Time: O(n²)
    Space: O(n)
    """
    if not matrix:
        return 0

    n = len(matrix)
    dp = matrix[0][:]  # Start with first row

    for i in range(1, n):
        new_dp = [0] * n
        for j in range(n):
            # Can come from j-1, j, or j+1 in previous row
            left = dp[j - 1] if j > 0 else float('inf')
            middle = dp[j]
            right = dp[j + 1] if j < n - 1 else float('inf')

            new_dp[j] = matrix[i][j] + min(left, middle, right)

        dp = new_dp

    return min(dp)
```

### Cherry Pickup

```python
def cherry_pickup(grid: list[list[int]]) -> int:
    """
    Two people pick cherries: one goes from (0,0) to (n-1,n-1),
    another returns. Equivalent to two people going forward simultaneously.

    State: (r1, c1, r2, c2) but c2 = r1 + c1 - r2, so need only (r1, c1, r2).

    Time: O(n³)
    Space: O(n³)
    """
    n = len(grid)

    # dp[r1][c1][r2] = max cherries when person1 at (r1,c1), person2 at (r2,c2)
    # where c2 = r1 + c1 - r2
    from functools import lru_cache

    @lru_cache(maxsize=None)
    def dp(r1: int, c1: int, r2: int) -> int:
        c2 = r1 + c1 - r2

        # Out of bounds or obstacle
        if (r1 >= n or c1 >= n or r2 >= n or c2 >= n or
            grid[r1][c1] == -1 or grid[r2][c2] == -1):
            return float('-inf')

        # Reached destination
        if r1 == n - 1 and c1 == n - 1:
            return grid[r1][c1]

        # Cherries collected at current positions
        if r1 == r2 and c1 == c2:
            cherries = grid[r1][c1]  # Same cell, count once
        else:
            cherries = grid[r1][c1] + grid[r2][c2]

        # Both move: 4 combinations (right/down for each)
        next_cherries = max(
            dp(r1 + 1, c1, r2 + 1),  # both down
            dp(r1 + 1, c1, r2),      # 1 down, 2 right
            dp(r1, c1 + 1, r2 + 1),  # 1 right, 2 down
            dp(r1, c1 + 1, r2)       # both right
        )

        return cherries + next_cherries

    result = dp(0, 0, 0)
    return max(0, result)
```

### Minimum Path Sum with K Moves

```python
def min_path_sum_k_moves(grid: list[list[int]], k: int) -> int:
    """
    Minimum path sum using exactly k moves.
    If k < m + n - 2, impossible. If k > m + n - 2, must have extra moves.

    Time: O(m × n × k)
    Space: O(m × n × k) or O(n × k)
    """
    m, n = len(grid), len(grid[0])
    min_moves = m + n - 2

    if k < min_moves:
        return -1  # Impossible

    # dp[i][j][moves] = min sum to reach (i,j) with exactly 'moves' moves left
    # For simplicity, use memoization
    from functools import lru_cache

    @lru_cache(maxsize=None)
    def dp(i: int, j: int, moves: int) -> int:
        if i == m - 1 and j == n - 1:
            return grid[i][j] if moves == 0 else float('inf')

        if moves <= 0:
            return float('inf')

        result = float('inf')
        if i + 1 < m:
            result = min(result, grid[i][j] + dp(i + 1, j, moves - 1))
        if j + 1 < n:
            result = min(result, grid[i][j] + dp(i, j + 1, moves - 1))

        return result

    return dp(0, 0, k)
```

## Common Patterns

### Pattern 1: Basic Grid DP

**When to use:** Single source, single destination, restricted moves

**Approach:**
1. dp[i][j] = optimal value at (i, j)
2. Aggregate from valid predecessors
3. Handle boundaries as base cases

**Example problems:** Minimum Path Sum, Unique Paths

### Pattern 2: Variable Start/End

**When to use:** Can start/end at any cell in a row

**Approach:**
1. Initialize entire first/last row
2. Consider all valid predecessors (may be 3 instead of 2)
3. Answer is best value in final row

**Example problems:** Minimum Falling Path Sum, Paint House

### Pattern 3: Two-Person Grid DP

**When to use:** Two entities moving through grid

**Approach:**
1. Simulate both moving simultaneously
2. State: (pos1, pos2) or reduce dimensions
3. Handle same-cell collision

**Example problems:** Cherry Pickup, Cherry Pickup II

## Interview Tips

### Questions to Ask the Interviewer
- What moves are allowed?
- Can we start/end anywhere or fixed corners?
- Are there obstacles or negative values?
- Should I modify the input or use extra space?

### Common Mistakes to Avoid
- **Forgetting boundary handling:** First row/column need special care
- **Wrong accumulation order:** Make sure dependencies are computed first
- **Integer overflow:** Sum of large grid values
- **In-place modification without permission:** Ask if it's allowed

### Optimization Opportunities
- Space: O(m×n) → O(n) → O(1) in-place
- For minimum, can use priority queue (Dijkstra) if weights vary
- Early termination if reaching goal with known-good value

### What Interviewers Look For
- Clear recurrence formulation
- Correct boundary handling
- Space optimization awareness
- Handling of variants (obstacles, different moves)

## Corner Cases

- **1×1 grid:** Return grid[0][0]
- **Single row/column:** Only one path
- **All zeros:** Return 0
- **All same values:** Any path works equally
- **Negative values:** Recurrence still works

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Minimum Path Sum | Medium | [LeetCode 64](https://leetcode.com/problems/minimum-path-sum) | Classic |
| Triangle | Medium | [LeetCode 120](https://leetcode.com/problems/triangle) | Triangular grid |
| Minimum Falling Path Sum | Medium | [LeetCode 931](https://leetcode.com/problems/minimum-falling-path-sum) | 3 predecessors |
| Cherry Pickup | Hard | [LeetCode 741](https://leetcode.com/problems/cherry-pickup) | Two paths |
| Cherry Pickup II | Hard | [LeetCode 1463](https://leetcode.com/problems/cherry-pickup-ii) | Two robots |

### Recommended Practice Order
1. Minimum Path Sum - master basic pattern
2. Triangle - non-rectangular variant
3. Minimum Falling Path Sum - 3 directions
4. Cherry Pickup - two-person DP

## Related Topics

- [Unique Paths](./14-unique-paths.md) - Path counting
- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
- [State Machine DP](./22-state-machine-dp.md) - Complex state transitions
