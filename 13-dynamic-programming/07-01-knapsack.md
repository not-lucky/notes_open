# 0/1 Knapsack

## Overview

The 0/1 Knapsack problem is a foundational dynamic programming problem: given a set of items with weights and values, and a knapsack with limited capacity, find the maximum value you can carry. Each item can be included at most once (hence "0/1" - you either take it or don't).

This problem teaches the fundamental DP pattern of making binary decisions at each step while respecting constraints. The 0/1 Knapsack pattern applies to any problem where you select a subset of items to maximize/minimize some objective under a constraint.

The 0/1 Knapsack is a must-know for technical interviews because it represents a core DP pattern that extends to many problems: subset sum, partition equal subset, target sum, and more. Understanding knapsack unlocks an entire category of DP problems.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | O(2^n) | O(n) | Try all subsets |
| Memoization | O(n × W) | O(n × W) | n items, W capacity |
| Tabulation | O(n × W) | O(n × W) | Standard DP |
| Space Optimized | O(n × W) | O(W) | Use single row |

**Analysis:**
- Time is O(n × W) because we have n items and W possible capacities to consider
- This is pseudo-polynomial: polynomial in input values but exponential in input size (bits to represent W)
- Space optimization is possible because each row only depends on the previous row

## Key Concepts

### The 0/1 Decision

For each item, you have exactly two choices:
1. **Include it:** Add its value, reduce remaining capacity by its weight
2. **Exclude it:** Keep previous best value, capacity unchanged

```
For item i with value v[i] and weight w[i]:

dp[i][c] = max(
    dp[i-1][c],           # Exclude item i
    dp[i-1][c-w[i]] + v[i] # Include item i (if w[i] <= c)
)
```

### State Definition

Standard 2D state:
- `dp[i][c]` = maximum value using items 0..i-1 with capacity c
- Row represents "items considered so far"
- Column represents "remaining capacity"

### Building the Table

```
Items: [(weight=2, value=3), (weight=3, value=4), (weight=4, value=5)]
Capacity: 5

dp table (rows: items, cols: capacities 0-5):

         0   1   2   3   4   5   <- capacity
     +----------------------------
  0  |   0   0   0   0   0   0   <- no items
  1  |   0   0   3   3   3   3   <- item 1 (w=2, v=3)
  2  |   0   0   3   4   4   7   <- + item 2 (w=3, v=4)
  3  |   0   0   3   4   5   7   <- + item 3 (w=4, v=5)

Answer: dp[3][5] = 7 (items 1 and 2)
```

## Implementation

### Basic 0/1 Knapsack

```python
def knapsack_01(weights: list[int], values: list[int], capacity: int) -> int:
    """
    Find maximum value that fits in knapsack.

    Args:
        weights: Weight of each item
        values: Value of each item
        capacity: Maximum weight the knapsack can hold

    Returns:
        Maximum total value achievable

    Time: O(n * capacity)
    Space: O(n * capacity)
    """
    n = len(weights)

    # dp[i][c] = max value using items 0..i-1 with capacity c
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for c in range(capacity + 1):
            # Option 1: Don't include item i-1
            dp[i][c] = dp[i - 1][c]

            # Option 2: Include item i-1 (if it fits)
            if weights[i - 1] <= c:
                dp[i][c] = max(
                    dp[i][c],
                    dp[i - 1][c - weights[i - 1]] + values[i - 1]
                )

    return dp[n][capacity]
```

### Space-Optimized Knapsack

```python
def knapsack_01_optimized(weights: list[int], values: list[int], capacity: int) -> int:
    """
    Space-optimized version using single array.

    Key insight: We only need the previous row, and we must iterate
    capacity in REVERSE to avoid using updated values from current row.

    Time: O(n * capacity)
    Space: O(capacity)
    """
    n = len(weights)
    dp = [0] * (capacity + 1)

    for i in range(n):
        # MUST iterate backwards to use old values before updating
        for c in range(capacity, weights[i] - 1, -1):
            dp[c] = max(dp[c], dp[c - weights[i]] + values[i])

    return dp[capacity]
```

### Knapsack with Item Recovery

```python
def knapsack_with_items(weights: list[int], values: list[int], capacity: int) -> tuple[int, list[int]]:
    """
    Return both max value and the indices of items to include.

    Time: O(n * capacity)
    Space: O(n * capacity)
    """
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    # Fill DP table
    for i in range(1, n + 1):
        for c in range(capacity + 1):
            dp[i][c] = dp[i - 1][c]
            if weights[i - 1] <= c:
                dp[i][c] = max(
                    dp[i][c],
                    dp[i - 1][c - weights[i - 1]] + values[i - 1]
                )

    # Backtrack to find items
    items = []
    c = capacity
    for i in range(n, 0, -1):
        if dp[i][c] != dp[i - 1][c]:
            # Item i-1 was included
            items.append(i - 1)
            c -= weights[i - 1]

    items.reverse()
    return dp[n][capacity], items
```

### Subset Sum (Knapsack Variant)

```python
def can_partition_subset_sum(nums: list[int], target: int) -> bool:
    """
    Check if a subset sums to target.
    This is 0/1 Knapsack where value = weight and we check reachability.

    State: dp[s] = True if sum s is achievable

    Time: O(n * target)
    Space: O(target)
    """
    dp = [False] * (target + 1)
    dp[0] = True  # Empty subset sums to 0

    for num in nums:
        # Iterate backwards to avoid reusing same number
        for s in range(target, num - 1, -1):
            dp[s] = dp[s] or dp[s - num]

    return dp[target]
```

### Partition Equal Subset Sum

```python
def can_partition(nums: list[int]) -> bool:
    """
    Check if array can be partitioned into two subsets with equal sum.

    Key insight: If total is odd, impossible. Otherwise, find subset
    that sums to total/2 (the other subset will automatically sum to total/2).

    Time: O(n * sum/2)
    Space: O(sum/2)
    """
    total = sum(nums)

    # If total is odd, can't partition equally
    if total % 2 == 1:
        return False

    target = total // 2
    return can_partition_subset_sum(nums, target)
```

### Target Sum (Count Ways)

```python
def find_target_sum_ways(nums: list[int], target: int) -> int:
    """
    Assign + or - to each number to reach target sum.

    Transform: Let P = sum of positives, N = sum of negatives
    P - N = target and P + N = total_sum
    => P = (target + total_sum) / 2

    So we count subsets that sum to (target + total_sum) / 2.

    Time: O(n * new_target)
    Space: O(new_target)
    """
    total = sum(nums)

    # Check if solution exists
    if (target + total) % 2 == 1 or abs(target) > total:
        return 0

    new_target = (target + total) // 2

    # Count subsets summing to new_target
    dp = [0] * (new_target + 1)
    dp[0] = 1  # One way to sum to 0: empty subset

    for num in nums:
        for s in range(new_target, num - 1, -1):
            dp[s] += dp[s - num]

    return dp[new_target]
```

## Common Patterns

### Pattern 1: Classic 0/1 Knapsack

**When to use:** Select items to maximize value under weight constraint

**Approach:**
1. 2D DP: items × capacities
2. For each (item, capacity), choose include/exclude
3. Take max value from including or excluding

**Example problems:** 0/1 Knapsack, Ones and Zeroes

### Pattern 2: Subset Sum / Reachability

**When to use:** Check if a target sum is achievable

**Approach:**
1. 1D DP: reachable sums
2. For each number, mark new reachable sums
3. Return whether target is reachable

**Example problems:** Subset Sum, Partition Equal Subset Sum

### Pattern 3: Count Subsets

**When to use:** Count ways to achieve target sum

**Approach:**
1. 1D DP: count of ways for each sum
2. For each number, add ways to reach new sums
3. Return dp[target]

**Example problems:** Target Sum, Count Subsets with Sum K

## Interview Tips

### Questions to Ask the Interviewer
- Can weights or values be negative?
- Can items have zero weight?
- Do we need to return the actual items or just the value?
- Is the capacity guaranteed to be reasonable (not 10^9)?

### Common Mistakes to Avoid
- **Forward iteration in space-optimized:** Must go backwards
- **Off-by-one with 1-indexed items:** Be careful with array indices
- **Not handling empty input:** Check n = 0 or capacity = 0
- **Integer overflow:** Sum of all values might overflow

### Optimization Opportunities
- Space: O(n × W) → O(W) using 1D array
- Early termination: Stop if dp[capacity] reaches sum of all values
- For sparse capacities, use hashmap instead of array

### What Interviewers Look For
- Recognition that problem reduces to knapsack
- Understanding the include/exclude decision
- Correct space optimization with backward iteration
- Ability to recover items if asked

## Corner Cases

- **Empty items list:** Return 0
- **Capacity = 0:** Return 0 (can't take anything)
- **All items heavier than capacity:** Return 0
- **Single item that fits:** Return its value
- **All items fit:** Return sum of all values

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Partition Equal Subset Sum | Medium | [LeetCode 416](https://leetcode.com/problems/partition-equal-subset-sum) | Subset sum variant |
| Target Sum | Medium | [LeetCode 494](https://leetcode.com/problems/target-sum) | Count ways |
| Last Stone Weight II | Medium | [LeetCode 1049](https://leetcode.com/problems/last-stone-weight-ii) | Min difference |
| Ones and Zeroes | Medium | [LeetCode 474](https://leetcode.com/problems/ones-and-zeroes) | 2D constraint |
| Profitable Schemes | Hard | [LeetCode 879](https://leetcode.com/problems/profitable-schemes) | Advanced knapsack |

### Recommended Practice Order
1. Partition Equal Subset Sum - grasp subset sum pattern
2. Target Sum - count ways variant
3. Last Stone Weight II - min difference framing
4. Ones and Zeroes - 2D constraint knapsack

## Related Topics

- [Unbounded Knapsack](./08-unbounded-knapsack.md) - Items can be used multiple times
- [Coin Change](./06-coin-change.md) - Unbounded variant
- [Partition Problems](./17-partition-problems.md) - Extended subset problems
