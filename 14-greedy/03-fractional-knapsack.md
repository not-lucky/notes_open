# Fractional Knapsack

## Overview

The Fractional Knapsack problem is a classic optimization problem: given items with weights and values, and a knapsack with limited capacity, maximize the total value by selecting items. Unlike the 0/1 Knapsack (where items must be taken whole or not at all), you can take fractions of items.

This distinction is crucial: Fractional Knapsack is solvable greedily in O(n log n), while 0/1 Knapsack requires dynamic programming in O(n*W). The greedy approach works because taking fractional items allows us to always fill the knapsack optimally by value-per-weight ratio.

Fractional Knapsack illustrates when greedy succeeds and when it fails. Interviewers often use this problem to test your understanding of the difference between greedy and DP approaches. Real-world applications include resource allocation, investment portfolios (where fractional shares are possible), and cargo loading.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Sorting by ratio | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Greedy selection | O(n) | O(n) | O(n) | O(1) |
| Overall | O(n log n) | O(n log n) | O(n log n) | O(n) |

**Analysis:**
- Sorting by value/weight ratio dominates at O(n log n)
- Selection is a single pass: O(n)
- Space is O(n) for storing (ratio, index) pairs, or O(1) if sorting in place

## Key Concepts

### Value-to-Weight Ratio

The greedy criterion is the value-to-weight ratio (value per unit weight). Items with higher ratios give more "bang for your buck."

```
Item A: value=60, weight=10, ratio=6.0
Item B: value=100, weight=20, ratio=5.0
Item C: value=120, weight=30, ratio=4.0

Greedy order: A, B, C (by decreasing ratio)
```

### Why Greedy Works for Fractional

When fractions are allowed, we can always fill the knapsack completely (unless total weight < capacity). By taking items in ratio order:
- Each unit of weight provides maximum possible value
- We never "waste" capacity on low-value items when better options exist

### Why Greedy Fails for 0/1 Knapsack

```
Capacity = 50
Item A: value=60, weight=10, ratio=6.0
Item B: value=100, weight=20, ratio=5.0
Item C: value=120, weight=30, ratio=4.0

Greedy (by ratio): Take A(10) + B(20) + 0.67*C(20) = 60+100+80 = 240
But this is fractional!

0/1 Greedy: Take A(10) + B(20) = 60+100 = 160 (weight=30, 20 left!)
Optimal 0/1: Take B(20) + C(30) = 100+120 = 220

Greedy fails because we can't take fractions to fill remaining space optimally.
```

### Proof of Correctness

**Theorem:** Greedy by ratio gives optimal fractional knapsack.

**Proof:** Consider any solution S. Let g be the item with highest ratio not fully taken in S. If we take more of g (and less of something else with lower ratio), total value increases. Thus the greedy solution (take items by decreasing ratio until full) must be optimal. ∎

## Implementation

```python
def fractional_knapsack(
    values: list[int],
    weights: list[int],
    capacity: int
) -> float:
    """
    Solve Fractional Knapsack problem.

    Args:
        values: List of item values
        weights: List of item weights
        capacity: Maximum weight capacity

    Returns:
        Maximum value achievable (may include fractions)

    Example:
        >>> fractional_knapsack([60, 100, 120], [10, 20, 30], 50)
        240.0
    """
    n = len(values)
    if n == 0 or capacity == 0:
        return 0.0

    # Create items with ratios
    items = []
    for i in range(n):
        if weights[i] > 0:  # Avoid division by zero
            ratio = values[i] / weights[i]
            items.append((ratio, values[i], weights[i]))

    # Sort by ratio in descending order
    items.sort(reverse=True)

    total_value = 0.0
    remaining_capacity = capacity

    for ratio, value, weight in items:
        if remaining_capacity == 0:
            break

        if weight <= remaining_capacity:
            # Take the whole item
            total_value += value
            remaining_capacity -= weight
        else:
            # Take fraction of item
            fraction = remaining_capacity / weight
            total_value += value * fraction
            remaining_capacity = 0

    return total_value


def fractional_knapsack_detailed(
    values: list[int],
    weights: list[int],
    capacity: int
) -> tuple[float, list[tuple[int, float]]]:
    """
    Solve Fractional Knapsack with detailed selection info.

    Args:
        values: List of item values
        weights: List of item weights
        capacity: Maximum weight capacity

    Returns:
        Tuple of (total_value, list of (item_index, fraction_taken))

    Example:
        >>> fractional_knapsack_detailed([60, 100, 120], [10, 20, 30], 50)
        (240.0, [(0, 1.0), (1, 1.0), (2, 0.666...)])
    """
    n = len(values)
    if n == 0 or capacity == 0:
        return 0.0, []

    # Create items with original indices
    items = []
    for i in range(n):
        if weights[i] > 0:
            ratio = values[i] / weights[i]
            items.append((ratio, values[i], weights[i], i))

    # Sort by ratio descending
    items.sort(reverse=True)

    total_value = 0.0
    remaining_capacity = capacity
    selections = []

    for ratio, value, weight, idx in items:
        if remaining_capacity == 0:
            break

        if weight <= remaining_capacity:
            total_value += value
            remaining_capacity -= weight
            selections.append((idx, 1.0))
        else:
            fraction = remaining_capacity / weight
            total_value += value * fraction
            remaining_capacity = 0
            selections.append((idx, fraction))

    return total_value, selections
```

### Comparison with 0/1 Knapsack

```python
def knapsack_01_dp(values: list[int], weights: list[int], capacity: int) -> int:
    """
    0/1 Knapsack using Dynamic Programming.

    Cannot use greedy because fractions aren't allowed.

    Time: O(n * capacity)
    Space: O(capacity)
    """
    n = len(values)
    dp = [0] * (capacity + 1)

    for i in range(n):
        # Traverse backwards to avoid using same item twice
        for w in range(capacity, weights[i] - 1, -1):
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])

    return dp[capacity]


def compare_approaches():
    """
    Demonstrate when greedy works vs when DP is needed.
    """
    values = [60, 100, 120]
    weights = [10, 20, 30]
    capacity = 50

    fractional = fractional_knapsack(values, weights, capacity)
    zero_one = knapsack_01_dp(values, weights, capacity)

    print(f"Fractional (greedy): {fractional}")  # 240.0
    print(f"0/1 (DP): {zero_one}")  # 220

    # Greedy for 0/1 would give 160 (incorrect)
```

## Common Patterns

### Pattern 1: Pure Fractional Knapsack
**When to use:** Items can be divided arbitrarily

**Approach:**
1. Calculate value/weight ratio for each item
2. Sort by ratio descending
3. Take items greedily until capacity is full

**Example problems:** Basic fractional knapsack, resource allocation

### Pattern 2: Fractional Knapsack with Constraints
**When to use:** Additional constraints like min/max fractions

**Approach:**
1. Handle constraints first (forced inclusions/exclusions)
2. Apply greedy to remaining items
3. Validate solution meets all constraints

**Example problems:** Portfolio optimization with constraints

### Pattern 3: Multiple Knapsacks
**When to use:** Multiple knapsacks with different capacities

**Approach:**
1. Sort items by ratio
2. Fill knapsacks one by one with remaining items
3. Or use more complex assignment algorithms

**Example problems:** Bin packing variants, cargo allocation

## Interview Tips

### Questions to Ask the Interviewer
- Can I take fractions of items? (Critical for greedy vs DP)
- Are all weights and values positive?
- Can items have zero weight? (Handle division by zero)
- Is capacity guaranteed to be positive?

### Common Mistakes to Avoid
- **Using wrong approach for 0/1 variant**: Remember, 0/1 needs DP
- **Sorting ascending instead of descending**: Want highest ratio first
- **Integer division**: Use float division for accurate ratios
- **Zero weight items**: Handle edge case (infinite ratio)

### Optimization Opportunities
- If items are already sorted, skip O(n log n) sort
- For very large n, consider partial sorting if capacity is small
- Space can be O(1) if we sort in place

### What Interviewers Look For
- **Distinguishing fractional from 0/1**: Key conceptual understanding
- **Greedy justification**: Why ratio ordering works
- **Clean implementation**: Proper fraction handling
- **Edge case awareness**: Zero weights, capacity edge cases

## Corner Cases

- **Empty input:** Return 0
- **Zero capacity:** Return 0
- **Zero weight item:** Either skip or assign infinite ratio (problem-specific)
- **All items fit:** Sum of all values
- **Single item larger than capacity:** Take fraction = capacity/weight
- **Negative values:** Usually not valid; clarify with interviewer

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Maximum Units on a Truck | Easy | [LeetCode 1710](https://leetcode.com/problems/maximum-units-on-a-truck) | Simplified version, integer boxes |
| Fractional Knapsack | Medium | [GFG](https://practice.geeksforgeeks.org/problems/fractional-knapsack) | Classic implementation |
| 0/1 Knapsack | Medium | [LeetCode 416](https://leetcode.com/problems/partition-equal-subset-sum) | DP variant for comparison |
| Coin Change | Medium | [LeetCode 322](https://leetcode.com/problems/coin-change) | Unbounded DP knapsack |
| Target Sum | Medium | [LeetCode 494](https://leetcode.com/problems/target-sum) | 0/1 knapsack variant |
| Last Stone Weight II | Medium | [LeetCode 1049](https://leetcode.com/problems/last-stone-weight-ii) | Knapsack application |

### Recommended Practice Order
1. Start with Maximum Units on a Truck for simplified knapsack
2. Implement classic Fractional Knapsack (GFG)
3. Compare with Partition Equal Subset Sum (0/1 variant)
4. Understand why greedy fails in 0/1 cases

## Related Topics

- [0/1 Knapsack](../13-dynamic-programming/07-01-knapsack.md) - DP when fractions not allowed
- [Unbounded Knapsack](../13-dynamic-programming/08-unbounded-knapsack.md) - Unlimited copies of each item
- [Greedy Introduction](./01-greedy-introduction.md) - Greedy fundamentals
- [Activity Selection](./02-activity-selection.md) - Another classic greedy problem
