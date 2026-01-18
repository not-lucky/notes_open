# Partition Problems

## Overview

Partition problems ask whether an array can be divided into subsets satisfying certain constraints. Common variants include partitioning into two equal-sum halves, k equal-sum groups, or minimizing the difference between partition sums. These problems are closely related to the 0/1 Knapsack pattern.

The key insight is that partitioning problems can often be reduced to subset sum problems. For example, "can we partition into two equal halves?" becomes "can we find a subset with sum = total/2?" This reduction makes the 0/1 Knapsack DP approach applicable.

These problems are interview favorites because they combine combinatorial thinking with DP optimization. They appear in resource allocation, load balancing, and scheduling contexts, making them practically relevant.

## Time and Space Complexity

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Partition Equal Subset | O(n × sum) | O(sum) | Knapsack on half-sum |
| Partition to K Equal | O(k × 2^n) or O(n! / k!) | O(n) | Backtracking |
| Last Stone Weight II | O(n × sum) | O(sum) | Minimize difference |
| Minimum Subset Difference | O(n × sum) | O(sum) | Find closest to half |

**Analysis:**
- Two-partition problems reduce to O(n × sum) subset sum
- K-partition problems are NP-hard for k > 2, require backtracking
- Space can often be optimized to O(sum) using 1D array

## Key Concepts

### Reduction to Subset Sum

Partition into two equal halves:
```
Total sum = S
Find subset with sum = S/2
If S is odd, impossible

dp[i] = True if we can make sum i with some subset
Answer = dp[S/2]
```

### Minimizing Partition Difference

Find subset closest to S/2:
```
If we can make sum X with one subset:
  Other subset has sum S - X
  Difference = |X - (S - X)| = |2X - S|

Minimize difference = find X closest to S/2 that is achievable
```

### K-Way Partition

Much harder than two-way:
- Need backtracking or meet-in-the-middle
- Prune with bucket sums and sorting
- NP-complete for general k

## Implementation

### Partition Equal Subset Sum

```python
def can_partition(nums: list[int]) -> bool:
    """
    Check if array can be partitioned into two equal-sum subsets.

    Reduces to: Can we find subset with sum = total/2?

    Time: O(n × sum)
    Space: O(sum)
    """
    total = sum(nums)

    # Odd sum can't be split equally
    if total % 2 == 1:
        return False

    target = total // 2

    # dp[s] = True if we can achieve sum s
    dp = [False] * (target + 1)
    dp[0] = True

    for num in nums:
        # Iterate backwards to avoid using same number twice
        for s in range(target, num - 1, -1):
            dp[s] = dp[s] or dp[s - num]

    return dp[target]
```

### Last Stone Weight II

```python
def last_stone_weight_ii(stones: list[int]) -> int:
    """
    Smash stones together. Result is abs(weight1 - weight2).
    Find minimum possible weight of last stone (or 0).

    Key insight: Partition into two groups, minimize difference.
    Same as minimizing |sum(A) - sum(B)| where A ∪ B = stones.

    Time: O(n × sum)
    Space: O(sum)
    """
    total = sum(stones)
    target = total // 2

    # Find largest sum <= target we can make
    dp = [False] * (target + 1)
    dp[0] = True

    for stone in stones:
        for s in range(target, stone - 1, -1):
            dp[s] = dp[s] or dp[s - stone]

    # Find largest achievable sum <= target
    for s in range(target, -1, -1):
        if dp[s]:
            # One group has sum s, other has sum (total - s)
            # Difference = (total - s) - s = total - 2s
            return total - 2 * s

    return total  # Shouldn't reach here
```

### Partition to K Equal Sum Subsets

```python
def can_partition_k_subsets(nums: list[int], k: int) -> bool:
    """
    Partition into k subsets with equal sums.

    Uses backtracking with pruning.

    Time: O(k × 2^n) worst case
    Space: O(n)
    """
    total = sum(nums)

    if total % k != 0:
        return False

    target = total // k

    # Sort descending for better pruning
    nums.sort(reverse=True)

    # If largest element > target, impossible
    if nums[0] > target:
        return False

    n = len(nums)
    used = [False] * n

    def backtrack(bucket_idx: int, bucket_sum: int, start: int) -> bool:
        # All k buckets filled successfully
        if bucket_idx == k:
            return True

        # Current bucket is full, start next one
        if bucket_sum == target:
            return backtrack(bucket_idx + 1, 0, 0)

        # Try adding each unused number to current bucket
        for i in range(start, n):
            if used[i]:
                continue

            # Pruning: skip if this number would overflow bucket
            if bucket_sum + nums[i] > target:
                continue

            # Pruning: skip duplicates (numbers with same value)
            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue

            used[i] = True
            if backtrack(bucket_idx, bucket_sum + nums[i], i + 1):
                return True
            used[i] = False

            # Pruning: if adding to empty bucket failed, no point trying others
            if bucket_sum == 0:
                break

        return False

    return backtrack(0, 0, 0)
```

### Partition Array Into Two With Min Difference

```python
def minimum_difference(nums: list[int]) -> int:
    """
    Split array of size 2n into two groups of size n each.
    Minimize difference in sums.

    Uses meet-in-the-middle approach.

    Time: O(n × 2^n) where n = half of array length
    Space: O(2^n)
    """
    from itertools import combinations

    n = len(nums) // 2
    total = sum(nums)

    # Split array into left and right halves
    left = nums[:n]
    right = nums[n:]

    # For each half, compute all possible sums for each subset size
    def get_sums(arr: list[int]) -> list[set[int]]:
        """Returns list where result[k] = set of sums for subsets of size k."""
        m = len(arr)
        sums = [set() for _ in range(m + 1)]

        for mask in range(1 << m):
            s = 0
            count = 0
            for i in range(m):
                if mask & (1 << i):
                    s += arr[i]
                    count += 1
            sums[count].add(s)

        return sums

    left_sums = get_sums(left)
    right_sums = get_sums(right)

    min_diff = float('inf')

    # For each count k from left, we need n-k from right
    for k in range(n + 1):
        # Sort right sums for binary search
        right_list = sorted(right_sums[n - k])

        if not right_list:
            continue

        target = total / 2

        for left_sum in left_sums[k]:
            # Find right_sum closest to (target - left_sum)
            need = target - left_sum

            import bisect
            idx = bisect.bisect_left(right_list, need)

            # Check idx and idx-1
            for j in [idx - 1, idx]:
                if 0 <= j < len(right_list):
                    right_sum = right_list[j]
                    first_half = left_sum + right_sum
                    second_half = total - first_half
                    min_diff = min(min_diff, abs(first_half - second_half))

    return int(min_diff)
```

### Target Sum (Partition Variant)

```python
def find_target_sum_ways(nums: list[int], target: int) -> int:
    """
    Assign + or - to each number to reach target sum.
    Count the number of ways.

    Transform: Let P = sum of positives, N = sum of negatives (as positive)
    P - N = target
    P + N = total
    => P = (target + total) / 2

    So count subsets summing to P.

    Time: O(n × sum)
    Space: O(sum)
    """
    total = sum(nums)

    # Check if valid
    if (target + total) % 2 == 1 or abs(target) > total:
        return 0

    new_target = (target + total) // 2

    # Count subsets summing to new_target
    dp = [0] * (new_target + 1)
    dp[0] = 1

    for num in nums:
        for s in range(new_target, num - 1, -1):
            dp[s] += dp[s - num]

    return dp[new_target]
```

### Tallest Billboard (Two Equal Halves)

```python
def tallest_billboard(rods: list[int]) -> int:
    """
    Select rods for two supports of equal height.
    Maximize the height.

    dp[diff] = max height of shorter support when difference is 'diff'

    Time: O(n × sum)
    Space: O(sum)
    """
    # dp[diff] = max height of shorter support
    dp = {0: 0}

    for rod in rods:
        new_dp = dp.copy()

        for diff, shorter in dp.items():
            taller = shorter + diff

            # Add to taller side
            new_diff = diff + rod
            new_dp[new_diff] = max(new_dp.get(new_diff, 0), shorter)

            # Add to shorter side
            if rod >= diff:
                new_diff = rod - diff
                new_shorter = taller
            else:
                new_diff = diff - rod
                new_shorter = shorter + rod
            new_dp[new_diff] = max(new_dp.get(new_diff, 0), new_shorter)

        dp = new_dp

    return dp.get(0, 0)
```

## Common Patterns

### Pattern 1: Two-Way Equal Partition

**When to use:** Split array into two equal-sum groups

**Approach:**
1. Check if total sum is even
2. Find if subset with sum = total/2 exists
3. Standard 0/1 knapsack

**Example problems:** Partition Equal Subset Sum, Target Sum

### Pattern 2: Minimize Partition Difference

**When to use:** Split to minimize sum difference

**Approach:**
1. Find all achievable sums up to total/2
2. Pick largest achievable sum
3. Difference = total - 2 × that sum

**Example problems:** Last Stone Weight II, Min Subset Diff

### Pattern 3: K-Way Partition

**When to use:** Split into k equal groups

**Approach:**
1. Check if total divisible by k
2. Use backtracking with buckets
3. Prune aggressively (sort desc, skip duplicates)

**Example problems:** Partition to K Equal Sum Subsets

## Interview Tips

### Questions to Ask the Interviewer
- Must partitions be contiguous? (Usually no)
- Can partitions be empty?
- Are there constraints on partition sizes?
- Are elements guaranteed to be positive?

### Common Mistakes to Avoid
- **Forgetting odd sum check:** If sum is odd, can't split equally
- **Forward iteration in knapsack:** Must go backwards for 0/1
- **Not pruning k-partition:** Without pruning, TLE is common
- **Integer overflow:** Large sums may overflow

### Optimization Opportunities
- For two-way: O(n × sum) with 1D array
- For k-way: Sort descending, skip duplicates
- Meet-in-the-middle for balanced size partition
- Bitmasking for small n

### What Interviewers Look For
- Recognizing reduction to subset sum
- Correct 0/1 knapsack implementation
- Pruning strategies for backtracking
- Handling edge cases (odd sum, single element)

## Corner Cases

- **Empty array:** Can partition into 0 or k empty groups
- **Single element:** Can partition to 1 or k=1 groups only
- **All zeros:** Can always partition equally
- **Odd total sum:** Can't partition into two equal halves
- **Element larger than target:** May make partition impossible

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Partition Equal Subset Sum | Medium | [LeetCode 416](https://leetcode.com/problems/partition-equal-subset-sum) | Basic two-way |
| Last Stone Weight II | Medium | [LeetCode 1049](https://leetcode.com/problems/last-stone-weight-ii) | Min difference |
| Target Sum | Medium | [LeetCode 494](https://leetcode.com/problems/target-sum) | Count ways |
| Partition to K Equal Sum Subsets | Medium | [LeetCode 698](https://leetcode.com/problems/partition-to-k-equal-sum-subsets) | K-way |
| Partition Array Into Two With Min Diff | Hard | [LeetCode 2035](https://leetcode.com/problems/partition-array-into-two-arrays-to-minimize-sum-difference) | Meet in middle |

### Recommended Practice Order
1. Partition Equal Subset Sum - basic pattern
2. Target Sum - count ways variant
3. Last Stone Weight II - min difference
4. Partition to K Equal Sum Subsets - backtracking

## Related Topics

- [0/1 Knapsack](./07-01-knapsack.md) - Core pattern
- [Coin Change](./06-coin-change.md) - Related counting
- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
