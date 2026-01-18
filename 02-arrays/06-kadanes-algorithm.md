# Kadane's Algorithm

## Overview

Kadane's algorithm finds the contiguous subarray with the maximum sum in O(n) time. It's a dynamic programming approach that at each position decides whether to extend the previous subarray or start a new one. This simple decision—"should I include the previous elements or start fresh?"—leads to an elegant and efficient solution.

The maximum subarray problem is a classic interview question that appears frequently at top companies. Kadane's algorithm is the optimal solution, and understanding it demonstrates knowledge of dynamic programming principles without the complexity of 2D DP tables.

The key insight is that for any ending position, the maximum subarray ending there is either the current element alone (if extending would decrease the sum) or the current element plus the maximum subarray ending at the previous position.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(n²) | O(1) |
| Kadane's Algorithm | O(n) | O(1) |
| Divide and Conquer | O(n log n) | O(log n) |

**Analysis:**
- Single pass through array: O(n)
- Only tracks current and global maximum: O(1) space
- Each element considered exactly once

## Key Concepts

### The Core Decision

At each position i, we decide:
- **Extend:** Include arr[i] in the previous subarray
- **Start fresh:** Begin a new subarray at arr[i]

```python
# For each position, the maximum ending here is:
max_ending_here = max(arr[i], max_ending_here + arr[i])

# This is equivalent to:
if max_ending_here + arr[i] < arr[i]:
    # Previous sum was negative, start fresh
    max_ending_here = arr[i]
else:
    # Extend the previous subarray
    max_ending_here = max_ending_here + arr[i]
```

### Local vs Global Maximum

We track two values:
- **Local maximum (current):** Best subarray ending at current position
- **Global maximum:** Best subarray seen so far

```python
def kadane_explained(arr: list) -> int:
    """
    Kadane's with step-by-step explanation.
    """
    if not arr:
        return 0

    current_max = arr[0]  # Best ending at current position
    global_max = arr[0]   # Best seen anywhere

    for i in range(1, len(arr)):
        # Should we extend or start fresh?
        current_max = max(arr[i], current_max + arr[i])

        # Update global if we found something better
        global_max = max(global_max, current_max)

    return global_max
```

### Why It Works

The algorithm maintains an invariant: `current_max` is always the maximum subarray sum ending at the current position.

```
arr = [-2, 1, -3, 4, -1, 2, 1, -5, 4]

i=0: current=-2, global=-2  (start with first element)
i=1: current=max(1, -2+1)=1, global=1  (start fresh, -2 hurts)
i=2: current=max(-3, 1-3)=-2, global=1  (extend, -3 alone worse)
i=3: current=max(4, -2+4)=4, global=4  (start fresh, -2 hurts)
i=4: current=max(-1, 4-1)=3, global=4  (extend)
i=5: current=max(2, 3+2)=5, global=5  (extend)
i=6: current=max(1, 5+1)=6, global=6  (extend) ← ANSWER
i=7: current=max(-5, 6-5)=1, global=6  (extend)
i=8: current=max(4, 1+4)=5, global=6  (extend)

Maximum subarray: [4, -1, 2, 1] with sum 6
```

## Implementation

```python
def max_subarray(nums: list) -> int:
    """
    Find the maximum sum of a contiguous subarray.

    Uses Kadane's algorithm for O(n) time, O(1) space.

    Args:
        nums: List of integers (can include negatives)

    Returns:
        Maximum subarray sum

    Example:
        >>> max_subarray([-2, 1, -3, 4, -1, 2, 1, -5, 4])
        6  # [4, -1, 2, 1]
    """
    if not nums:
        return 0

    current_max = nums[0]
    global_max = nums[0]

    for num in nums[1:]:
        current_max = max(num, current_max + num)
        global_max = max(global_max, current_max)

    return global_max


def max_subarray_with_indices(nums: list) -> tuple:
    """
    Return maximum sum along with start and end indices.

    Args:
        nums: List of integers

    Returns:
        Tuple of (max_sum, start_index, end_index)
    """
    if not nums:
        return (0, -1, -1)

    current_max = nums[0]
    global_max = nums[0]

    current_start = 0
    start = 0
    end = 0

    for i in range(1, len(nums)):
        if nums[i] > current_max + nums[i]:
            # Start fresh
            current_max = nums[i]
            current_start = i
        else:
            # Extend
            current_max = current_max + nums[i]

        if current_max > global_max:
            global_max = current_max
            start = current_start
            end = i

    return (global_max, start, end)
```

### Variations

```python
def max_subarray_circular(nums: list) -> int:
    """
    Maximum subarray sum in a circular array.

    The answer is either:
    1. Max subarray (normal Kadane's)
    2. Total sum - min subarray (wrap-around case)
    """
    if not nums:
        return 0

    total = sum(nums)
    max_sum = kadane_max(nums)
    min_sum = kadane_min(nums)

    # Edge case: all negative (min_sum equals total)
    if min_sum == total:
        return max_sum

    return max(max_sum, total - min_sum)


def kadane_max(nums: list) -> int:
    """Standard Kadane's for maximum."""
    current = global_max = nums[0]
    for num in nums[1:]:
        current = max(num, current + num)
        global_max = max(global_max, current)
    return global_max


def kadane_min(nums: list) -> int:
    """Kadane's for minimum subarray."""
    current = global_min = nums[0]
    for num in nums[1:]:
        current = min(num, current + num)
        global_min = min(global_min, current)
    return global_min


def max_product_subarray(nums: list) -> int:
    """
    Maximum product of a contiguous subarray.

    Track both max and min because negative × negative = positive.
    """
    if not nums:
        return 0

    max_prod = min_prod = result = nums[0]

    for num in nums[1:]:
        if num < 0:
            # Swap: multiplying by negative flips max/min
            max_prod, min_prod = min_prod, max_prod

        max_prod = max(num, max_prod * num)
        min_prod = min(num, min_prod * num)

        result = max(result, max_prod)

    return result
```

## Common Patterns

### Pattern 1: Standard Maximum Subarray

**When to use:** Find maximum sum of contiguous elements

**Approach:**
1. Initialize current and global max to first element
2. For each element, decide: extend or start fresh
3. Update global max after each step

**Example problems:** Maximum Subarray, Best Time to Buy and Sell Stock

### Pattern 2: Circular Array

**When to use:** Array is circular, can wrap around

**Approach:**
1. Find max subarray (normal case)
2. Find min subarray and subtract from total (wrap case)
3. Return maximum of both cases

**Example problems:** Maximum Sum Circular Subarray

### Pattern 3: Maximum Product

**When to use:** Find maximum product instead of sum

**Approach:**
1. Track both max and min product (negatives matter)
2. Swap when encountering negative numbers
3. Handle zeros carefully

**Example problems:** Maximum Product Subarray

```python
def stock_profit(prices: list) -> int:
    """
    Maximum profit from buying and selling once.
    Equivalent to max subarray of daily changes.
    """
    if len(prices) < 2:
        return 0

    min_price = prices[0]
    max_profit = 0

    for price in prices[1:]:
        max_profit = max(max_profit, price - min_price)
        min_price = min(min_price, price)

    return max_profit
```

## Interview Tips

### Questions to Ask the Interviewer

- "Can the array contain negative numbers?" (Affects whether empty subarray is valid)
- "Is empty subarray allowed?" (Minimum sum might be 0)
- "Do you want the indices or just the sum?"
- "Can there be zeros?" (Important for product variant)

### Common Mistakes to Avoid

- **Forgetting to initialize with first element:** Don't start with 0 if all elements are negative
- **Not handling all-negative arrays:** Maximum might be negative
- **Confusing product and sum:** Product needs both max and min tracking
- **Off-by-one when tracking indices**

### Optimization Opportunities

- **Space is already O(1):** Can't optimize further
- **Combine with other techniques:** Can extend to 2D (maximum rectangle)
- **Follow-up questions:** Return indices, handle circular, handle product

### What Interviewers Look For

- Recognizing this is a DP problem
- Clean implementation of Kadane's
- Handling edge cases (empty, all negative)
- Ability to extend to variations

## Corner Cases

- **Empty array:** Return 0 or handle error
- **Single element:** Return that element
- **All negative:** Return the least negative (largest)
- **All positive:** Return sum of entire array
- **Contains zeros:** Affects product variant significantly
- **Large values:** Watch for integer overflow

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Maximum Subarray | Medium | [LeetCode 53](https://leetcode.com/problems/maximum-subarray) | Classic Kadane's |
| Best Time to Buy and Sell Stock | Easy | [LeetCode 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock) | Kadane's variant |
| Maximum Product Subarray | Medium | [LeetCode 152](https://leetcode.com/problems/maximum-product-subarray) | Track max and min |
| Maximum Sum Circular Subarray | Medium | [LeetCode 918](https://leetcode.com/problems/maximum-sum-circular-subarray) | Circular variant |
| Maximum Absolute Sum of Any Subarray | Medium | [LeetCode 1749](https://leetcode.com/problems/maximum-absolute-sum-of-any-subarray) | Track max and min |
| Maximum Subarray Sum with One Deletion | Medium | [LeetCode 1186](https://leetcode.com/problems/maximum-subarray-sum-with-one-deletion) | DP extension |

### Recommended Practice Order

1. Start with Maximum Subarray - pure Kadane's
2. Move to Best Time to Buy and Sell Stock - alternative framing
3. Practice Maximum Product Subarray - track both max and min
4. Challenge with Maximum Sum Circular Subarray - two cases
5. Master Maximum Subarray Sum with One Deletion - DP extension

## Related Topics

- [Prefix Sum](./05-prefix-sum.md) - Alternative approach for subarray sums
- [Sliding Window](./04-sliding-window.md) - For constrained subarrays
- [Dynamic Programming](../13-dynamic-programming/README.md) - Kadane's is DP
- [Subarray Problems](./10-subarray-problems.md) - More subarray patterns
