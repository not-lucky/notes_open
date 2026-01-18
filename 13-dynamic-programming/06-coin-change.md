# Coin Change

## Overview

Coin Change is one of the most fundamental dynamic programming problems. Given a set of coin denominations and a target amount, you need to find either the minimum number of coins needed (optimization) or the number of ways to make the amount (counting). These problems exemplify the unbounded knapsack pattern where items can be used multiple times.

The key insight is that for each amount, you try every coin denomination and take the best result. This creates overlapping subproblems: the minimum coins for amount 5 depends on minimum coins for amounts 4, 3, 2, 1 (if coins are 1, 2, 3, 5), each of which are computed and reused.

Coin Change appears frequently in interviews because it tests understanding of both optimization and counting DP, and naturally leads to discussions of space optimization and algorithm variations.

## Time and Space Complexity

| Problem Variant | Time | Space | Notes |
|-----------------|------|-------|-------|
| Min Coins (bottom-up) | O(amount × coins) | O(amount) | Standard tabulation |
| Count Ways (bottom-up) | O(amount × coins) | O(amount) | Similar approach |
| Count Ways (ordered) | O(amount × coins) | O(amount) | Different iteration order |

**Analysis:**
- For each amount from 1 to target, we try each coin: O(amount × coins)
- We only need to store amounts, not coin combinations: O(amount)
- Space can't be easily reduced further since we need all previous amounts

## Key Concepts

### Unbounded Knapsack Pattern

Unlike 0/1 knapsack where each item can be used once, coins can be used unlimited times:

```
0/1 Knapsack: Can I use item i? Yes (once) or No
Unbounded Knapsack: How many times should I use item i? 0, 1, 2, 3, ...
```

For coin change, this means when we use a coin, we DON'T move to a smaller item set—we stay and can use the same coin again.

### Min Coins vs Count Ways

Two related but different problems:

| Min Coins | Count Ways |
|-----------|------------|
| dp[a] = min coins for amount a | dp[a] = number of ways to make a |
| dp[a] = min(dp[a-c] + 1) for each coin c | dp[a] = sum(dp[a-c]) for each coin c |
| Initialize with infinity | Initialize with 0 (except dp[0]=1) |
| Return dp[amount] or -1 if infinity | Return dp[amount] |

### Ordered vs Unordered Combinations

For counting ways, there are two versions:

- **Unordered (Coin Change 2):** {1,2} and {2,1} count as ONE way
- **Ordered (Combination Sum IV):** {1,2} and {2,1} count as TWO ways

The difference is in the loop order:
- Unordered: coins in outer loop, amounts in inner loop
- Ordered: amounts in outer loop, coins in inner loop

## Implementation

### Minimum Coins (Coin Change I)

```python
def coin_change_min(coins: list[int], amount: int) -> int:
    """
    Find minimum number of coins to make the amount.
    Return -1 if impossible.

    State: dp[a] = min coins needed for amount a
    Recurrence: dp[a] = min(dp[a - c] + 1) for each coin c <= a

    Time: O(amount * len(coins))
    Space: O(amount)
    """
    # dp[i] = min coins for amount i
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0  # 0 coins needed for amount 0

    for a in range(1, amount + 1):
        for coin in coins:
            if coin <= a and dp[a - coin] != float('inf'):
                dp[a] = min(dp[a], dp[a - coin] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1


def coin_change_min_memoized(coins: list[int], amount: int) -> int:
    """Top-down memoization version."""
    from functools import lru_cache

    @lru_cache(maxsize=None)
    def dp(a: int) -> int:
        if a == 0:
            return 0
        if a < 0:
            return float('inf')

        result = float('inf')
        for coin in coins:
            result = min(result, dp(a - coin) + 1)
        return result

    result = dp(amount)
    return result if result != float('inf') else -1
```

### Count Ways - Unordered (Coin Change II)

```python
def coin_change_ways(coins: list[int], amount: int) -> int:
    """
    Count number of combinations (unordered) to make amount.
    {1,2} and {2,1} count as ONE way.

    Key: Iterate coins in outer loop to avoid counting permutations.

    State: dp[a] = number of ways to make amount a using coins seen so far

    Time: O(amount * len(coins))
    Space: O(amount)
    """
    dp = [0] * (amount + 1)
    dp[0] = 1  # One way to make amount 0: use no coins

    # Process one coin at a time (combinations, not permutations)
    for coin in coins:
        for a in range(coin, amount + 1):
            dp[a] += dp[a - coin]

    return dp[amount]
```

### Count Ways - Ordered (Combination Sum IV)

```python
def combination_sum_ordered(nums: list[int], target: int) -> int:
    """
    Count number of ordered sequences that sum to target.
    {1,2} and {2,1} count as TWO ways.

    Key: Iterate amounts in outer loop to count all orderings.

    Time: O(target * len(nums))
    Space: O(target)
    """
    dp = [0] * (target + 1)
    dp[0] = 1

    # For each amount, try all numbers (counts permutations)
    for t in range(1, target + 1):
        for num in nums:
            if num <= t:
                dp[t] += dp[t - num]

    return dp[target]
```

### Perfect Squares (Coin Change Variant)

```python
def num_squares(n: int) -> int:
    """
    Find minimum number of perfect squares that sum to n.
    This is Coin Change where coins = [1, 4, 9, 16, ...].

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

### Coin Change with Exact Coins (Bounded)

```python
def coin_change_bounded(coins: list[tuple[int, int]], amount: int) -> int:
    """
    Each coin type has a limited quantity.
    coins = [(value, count), ...]

    This becomes more like 0/1 knapsack than unbounded.
    We need to track how many of each coin we've used.

    Approach: For each coin type, do multiple passes for available count.

    Time: O(amount * sum(counts))
    Space: O(amount)
    """
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0

    for value, count in coins:
        # Process this coin type, allowing up to 'count' uses
        # Work backwards to avoid reusing in same iteration
        for _ in range(count):
            for a in range(amount, value - 1, -1):
                if dp[a - value] != float('inf'):
                    dp[a] = min(dp[a], dp[a - value] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1
```

## Common Patterns

### Pattern 1: Minimize Coins

**When to use:** "Minimum number of items to reach target sum"

**Approach:**
1. Initialize dp with infinity (except dp[0] = 0)
2. For each amount, try each coin and take minimum
3. Return dp[target] or -1 if still infinity

**Example problems:** Coin Change, Perfect Squares, Integer Replacement

### Pattern 2: Count Combinations

**When to use:** "Number of ways to reach target" (order doesn't matter)

**Approach:**
1. Initialize dp[0] = 1 (one way to make 0)
2. Outer loop: iterate through coins
3. Inner loop: iterate through amounts
4. This ensures each combination is counted once

**Example problems:** Coin Change II, Partition Equal Subset Sum (count variant)

### Pattern 3: Count Permutations

**When to use:** "Number of ways to reach target" (order matters)

**Approach:**
1. Initialize dp[0] = 1
2. Outer loop: iterate through amounts
3. Inner loop: iterate through coins
4. This counts all orderings

**Example problems:** Combination Sum IV, Climbing Stairs (k steps)

## Interview Tips

### Questions to Ask the Interviewer
- Can coin values be negative? (Usually no)
- Can the amount be 0? (Return 0 coins or 1 way?)
- Is it possible to be unsolvable? (Need to return -1?)
- Do we want minimum coins, count of ways, or actual coins used?
- For counting: are {1,2} and {2,1} the same or different?

### Common Mistakes to Avoid
- **Wrong initialization:** Use infinity for min, 0 for count (except dp[0])
- **Forgetting dp[0] = 1 for counting:** Base case is crucial
- **Wrong loop order for combinations vs permutations:** A common interview trap
- **Not checking for impossible:** Return -1 when target unreachable

### Optimization Opportunities
- For min coins, can early exit if dp[amount] reaches theoretical minimum
- For specific coin sets (like {1, 5, 10, 25}), greedy works
- BFS can also solve min coins (level = number of coins)

### What Interviewers Look For
- Understanding the difference between combinations and permutations
- Correct handling of impossible cases
- Clear explanation of recurrence relation
- Ability to trace through with small examples

## Corner Cases

- **amount = 0:** Return 0 for min coins, 1 for counting ways
- **Empty coins array:** Usually return -1 for amount > 0
- **Single coin:** Trivial if amount divisible, else impossible
- **Large amount with small coins:** May cause performance issues
- **Coins with value 0:** Invalid input, clarify with interviewer

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Coin Change | Medium | [LeetCode 322](https://leetcode.com/problems/coin-change) | Min coins |
| Coin Change II | Medium | [LeetCode 518](https://leetcode.com/problems/coin-change-ii) | Count combinations |
| Combination Sum IV | Medium | [LeetCode 377](https://leetcode.com/problems/combination-sum-iv) | Count permutations |
| Perfect Squares | Medium | [LeetCode 279](https://leetcode.com/problems/perfect-squares) | Coins = squares |
| Minimum Cost For Tickets | Medium | [LeetCode 983](https://leetcode.com/problems/minimum-cost-for-tickets) | Variant with constraints |

### Recommended Practice Order
1. Coin Change - master minimum coins
2. Coin Change II - understand combination counting
3. Combination Sum IV - compare with #2 (permutations)
4. Perfect Squares - apply pattern to different domain

## Related Topics

- [0/1 Knapsack](./07-01-knapsack.md) - Items used at most once
- [Unbounded Knapsack](./08-unbounded-knapsack.md) - General unbounded pattern
- [Fibonacci Variants](./04-fibonacci-variants.md) - Similar DP structure
