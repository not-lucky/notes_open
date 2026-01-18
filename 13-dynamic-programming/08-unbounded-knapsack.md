# Unbounded Knapsack

## Overview

The Unbounded Knapsack problem is a variation where each item can be used unlimited times. Given items with weights and values and a capacity limit, find the maximum value achievable. Unlike 0/1 Knapsack where each item is used at most once, here you can include the same item multiple times.

The key difference from 0/1 Knapsack is the recurrence relation: when including an item, you stay at the same item (can use again) rather than moving to the next. This seemingly small change leads to different iteration patterns and space optimization techniques.

Unbounded Knapsack appears in many practical scenarios: cutting rods for maximum profit, making change with unlimited coins, and resource allocation where resources are replenishable. It's a fundamental pattern that every interview candidate should master.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | Exponential | O(W) | Unbounded choices |
| Tabulation (2D) | O(n × W) | O(n × W) | Items × capacity |
| Tabulation (1D) | O(n × W) | O(W) | Standard approach |
| Memoization | O(n × W) | O(n × W) | Top-down |

**Analysis:**
- Time remains O(n × W) but the recurrence is simpler than 0/1
- Space is naturally O(W) in the 1D formulation since we can reuse items
- Unlike 0/1 Knapsack, we iterate forward (not backward) in the 1D version

## Key Concepts

### Difference from 0/1 Knapsack

```
0/1 Knapsack (each item used at most once):
dp[i][c] = max(dp[i-1][c], dp[i-1][c-w[i]] + v[i])
                    ↑              ↑
               Exclude         Include, move to next item

Unbounded Knapsack (items can be reused):
dp[i][c] = max(dp[i-1][c], dp[i][c-w[i]] + v[i])
                    ↑              ↑
               Exclude         Include, STAY at same item
                                     (can use again)
```

### Iteration Direction

```
0/1 Knapsack: Iterate capacity BACKWARD
- To use values from previous item's row

Unbounded Knapsack: Iterate capacity FORWARD
- To use updated values from current item (we can use it again)
```

### Simplified 1D Formulation

For unbounded knapsack, we can write directly:
```
dp[c] = max value achievable with capacity c (any items, any count)
dp[c] = max(dp[c], dp[c - w[i]] + v[i]) for each item i
```

We iterate forward because using `dp[c - w[i]]` which was already updated in this iteration is exactly what we want—it includes potentially multiple uses of item i.

## Implementation

### Basic Unbounded Knapsack

```python
def unbounded_knapsack(weights: list[int], values: list[int], capacity: int) -> int:
    """
    Find maximum value with unlimited item usage.

    dp[c] = max value with capacity c
    For each capacity, try adding each item.

    Time: O(n * capacity)
    Space: O(capacity)
    """
    dp = [0] * (capacity + 1)

    for c in range(1, capacity + 1):
        for i in range(len(weights)):
            if weights[i] <= c:
                dp[c] = max(dp[c], dp[c - weights[i]] + values[i])

    return dp[capacity]


def unbounded_knapsack_by_item(weights: list[int], values: list[int], capacity: int) -> int:
    """
    Alternative: Iterate items in outer loop, capacity in inner.

    This version processes one item at a time, allowing unlimited uses.
    Note the FORWARD iteration (unlike 0/1 knapsack's backward).
    """
    dp = [0] * (capacity + 1)

    for i in range(len(weights)):
        # Forward iteration: allows reusing item i
        for c in range(weights[i], capacity + 1):
            dp[c] = max(dp[c], dp[c - weights[i]] + values[i])

    return dp[capacity]
```

### Rod Cutting Problem

```python
def rod_cutting(prices: list[int], n: int) -> int:
    """
    Given a rod of length n and prices for lengths 1 to n,
    find maximum revenue from cutting the rod.

    This is unbounded knapsack where:
    - items = pieces of length 1, 2, ..., n
    - weights = lengths (1, 2, ..., n)
    - values = prices for each length
    - capacity = total rod length n

    Time: O(n^2)
    Space: O(n)
    """
    # dp[length] = max revenue for rod of given length
    dp = [0] * (n + 1)

    for length in range(1, n + 1):
        for cut in range(1, length + 1):
            if cut <= len(prices):
                dp[length] = max(dp[length], dp[length - cut] + prices[cut - 1])

    return dp[n]


def rod_cutting_with_cuts(prices: list[int], n: int) -> tuple[int, list[int]]:
    """
    Return max revenue and the cuts to make.
    """
    dp = [0] * (n + 1)
    cuts = [0] * (n + 1)  # cuts[i] = length of first piece for rod of length i

    for length in range(1, n + 1):
        for cut in range(1, min(length, len(prices)) + 1):
            if dp[length - cut] + prices[cut - 1] > dp[length]:
                dp[length] = dp[length - cut] + prices[cut - 1]
                cuts[length] = cut

    # Reconstruct the cuts
    result_cuts = []
    remaining = n
    while remaining > 0:
        result_cuts.append(cuts[remaining])
        remaining -= cuts[remaining]

    return dp[n], result_cuts
```

### Coin Change (Min Coins)

```python
def min_coins(coins: list[int], amount: int) -> int:
    """
    Minimum coins to make amount (classic unbounded knapsack).

    This is unbounded knapsack where:
    - weights = coin values
    - values = 1 (each coin counts as 1)
    - We MINIMIZE instead of maximize
    - capacity = target amount

    Time: O(amount * len(coins))
    Space: O(amount)
    """
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0

    for a in range(1, amount + 1):
        for coin in coins:
            if coin <= a and dp[a - coin] != float('inf'):
                dp[a] = min(dp[a], dp[a - coin] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1
```

### Integer Break

```python
def integer_break(n: int) -> int:
    """
    Break integer n into at least 2 positive integers to maximize product.

    This is like rod cutting but multiplying instead of adding.

    Time: O(n^2)
    Space: O(n)
    """
    if n <= 3:
        return n - 1  # Must break: 2->1, 3->2

    dp = [0] * (n + 1)
    dp[1] = 1
    dp[2] = 2  # Don't break 2 when it's a piece
    dp[3] = 3  # Don't break 3 when it's a piece

    for num in range(4, n + 1):
        for i in range(1, num):
            dp[num] = max(dp[num], dp[i] * dp[num - i])

    return dp[n]


def integer_break_math(n: int) -> int:
    """
    Mathematical insight: optimal to use as many 3s as possible.

    Time: O(1) or O(n/3)
    """
    if n <= 3:
        return n - 1

    result = 1
    while n > 4:
        result *= 3
        n -= 3

    return result * n  # n is now 2, 3, or 4
```

### Perfect Squares

```python
def num_squares(n: int) -> int:
    """
    Minimum perfect squares that sum to n.

    This is unbounded knapsack with coins = [1, 4, 9, 16, ...]

    Time: O(n * sqrt(n))
    Space: O(n)
    """
    dp = [float('inf')] * (n + 1)
    dp[0] = 0

    for i in range(1, n + 1):
        j = 1
        while j * j <= i:
            dp[i] = min(dp[i], dp[i - j * j] + 1)
            j += 1

    return dp[n]
```

## Common Patterns

### Pattern 1: Maximize Value with Reusable Items

**When to use:** Items can be used multiple times, maximize total value

**Approach:**
1. dp[capacity] = max value achievable
2. For each capacity, try each item
3. Forward iteration (allowing reuse)

**Example problems:** Unbounded Knapsack, Rod Cutting

### Pattern 2: Minimize Count with Reusable Items

**When to use:** Minimize number of items to reach target

**Approach:**
1. dp[target] = min items needed
2. Initialize with infinity (except dp[0] = 0)
3. Take min over all items that fit

**Example problems:** Coin Change, Perfect Squares

### Pattern 3: Count Ways with Reusable Items

**When to use:** Count ways to reach target with unlimited items

**Approach:**
1. dp[target] = number of ways
2. Be careful about combinations vs permutations (loop order matters)

**Example problems:** Coin Change II, Combination Sum IV

## Interview Tips

### Questions to Ask the Interviewer
- Can items be used unlimited times? (Confirms unbounded)
- Can item values or weights be zero or negative?
- Do we need the actual items chosen or just the optimal value?
- What if target is not achievable?

### Common Mistakes to Avoid
- **Backward iteration (like 0/1):** Use forward iteration for unbounded
- **Confusing with 0/1 Knapsack:** Key difference is item reuse
- **Wrong loop order for counting:** Affects combinations vs permutations
- **Not handling impossible cases:** Check for infinity

### Optimization Opportunities
- Mathematical shortcuts (e.g., Integer Break can use mostly 3s)
- BFS for minimum count problems (alternative to DP)
- Greedy works for some special cases (canonical coin systems)

### What Interviewers Look For
- Understanding the difference from 0/1 Knapsack
- Correct iteration direction
- Ability to recognize unbounded knapsack in disguise
- Space optimization awareness

## Corner Cases

- **Capacity = 0:** Return 0 for max value, 0 for min count
- **Empty items:** Return 0 or impossible
- **Single item:** Determine how many fit
- **Item weight > capacity:** Skip it
- **Very large capacity:** Ensure O(capacity) is acceptable

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Coin Change | Medium | [LeetCode 322](https://leetcode.com/problems/coin-change) | Min count |
| Coin Change II | Medium | [LeetCode 518](https://leetcode.com/problems/coin-change-ii) | Count combinations |
| Perfect Squares | Medium | [LeetCode 279](https://leetcode.com/problems/perfect-squares) | Min squares |
| Integer Break | Medium | [LeetCode 343](https://leetcode.com/problems/integer-break) | Max product |
| Minimum Cost for Tickets | Medium | [LeetCode 983](https://leetcode.com/problems/minimum-cost-for-tickets) | Min cost variant |

### Recommended Practice Order
1. Coin Change - fundamental min count
2. Coin Change II - counting combinations
3. Perfect Squares - apply to different domain
4. Integer Break - multiplication variant

## Related Topics

- [0/1 Knapsack](./07-01-knapsack.md) - Items used at most once
- [Coin Change](./06-coin-change.md) - Detailed coin problems
- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
