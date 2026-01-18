# Bit Masking

## Overview

Bit masking is a technique that uses a sequence of bits (a "mask") to represent a subset of elements or a combination of boolean flags. By treating each bit as an on/off switch, we can efficiently encode which elements are included in a subset, enabling powerful techniques for subset enumeration, state compression, and dynamic programming.

The core idea is simple: given n elements, we can represent any subset using an n-bit integer. If bit i is set, element i is in the subset. This gives us exactly 2^n possible subsets, each uniquely represented by an integer from 0 to 2^n - 1. Iterating through all integers in this range is equivalent to iterating through all subsets.

Bit masking is essential for competitive programming and appears in technical interviews for problems involving subsets, combinations, and state-space search. It's particularly valuable when n is small (typically ≤ 20) because 2^20 ≈ 1 million is manageable.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Enumerate all subsets | O(2^n) | O(1) |
| Generate subset from mask | O(n) | O(k) where k = subset size |
| Subset DP | O(2^n * n) | O(2^n) |
| Check if subset | O(1) | O(1) |
| Union/Intersection/Difference | O(1) | O(1) |

**Analysis:**
- All subset operations are limited by the 2^n factor
- Each mask operation (AND, OR, XOR) is O(1)
- Space for DP over all subsets is O(2^n)

## Key Concepts

### Subset Representation

Each bit represents whether an element is included:

```
Elements: [a, b, c, d]
Positions: 3  2  1  0

Mask 5 = 0101 means: subset {a, c} (bits 0 and 2 are set)
Mask 7 = 0111 means: subset {a, b, c}
Mask 15 = 1111 means: subset {a, b, c, d} (all elements)
Mask 0 = 0000 means: empty subset {}
```

### Common Mask Operations

| Operation | Code | Meaning |
|-----------|------|---------|
| Check if i in subset | `mask & (1 << i)` | True if bit i is set |
| Add i to subset | `mask \| (1 << i)` | Set bit i |
| Remove i from subset | `mask & ~(1 << i)` | Clear bit i |
| Toggle i in subset | `mask ^ (1 << i)` | Flip bit i |
| Union of subsets | `mask1 \| mask2` | Elements in either |
| Intersection | `mask1 & mask2` | Elements in both |
| Difference | `mask1 & ~mask2` | In mask1 but not mask2 |
| Complement | `~mask & ((1<<n)-1)` | Elements not in mask |

### Iterating Over Subsets

```python
# All subsets of n elements
for mask in range(1 << n):
    # Process subset represented by mask
    pass

# All subsets of a specific mask (all subsets of a subset)
submask = mask
while submask:
    # Process submask
    submask = (submask - 1) & mask
```

## Implementation

```python
def generate_all_subsets(elements: list) -> list[list]:
    """
    Generate all subsets using bitmask iteration.

    Args:
        elements: List of elements

    Returns:
        List of all possible subsets

    Example:
        >>> generate_all_subsets([1, 2, 3])
        [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
    """
    n = len(elements)
    subsets = []

    for mask in range(1 << n):  # 0 to 2^n - 1
        subset = []
        for i in range(n):
            if mask & (1 << i):  # Check if bit i is set
                subset.append(elements[i])
        subsets.append(subset)

    return subsets


def mask_to_subset(mask: int, elements: list) -> list:
    """
    Convert a bitmask to the corresponding subset.

    Args:
        mask: Integer representing the subset
        elements: Original list of elements

    Returns:
        List of elements in the subset

    Example:
        >>> mask_to_subset(5, ['a', 'b', 'c', 'd'])
        ['a', 'c']
    """
    subset = []
    i = 0
    while mask:
        if mask & 1:
            subset.append(elements[i])
        mask >>= 1
        i += 1
    return subset


def subset_to_mask(subset: list, elements: list) -> int:
    """
    Convert a subset to its bitmask representation.

    Args:
        subset: Subset of elements
        elements: Original list of elements

    Returns:
        Integer bitmask

    Example:
        >>> subset_to_mask(['a', 'c'], ['a', 'b', 'c', 'd'])
        5
    """
    element_to_index = {e: i for i, e in enumerate(elements)}
    mask = 0
    for elem in subset:
        mask |= (1 << element_to_index[elem])
    return mask


def count_subsets_with_sum(nums: list[int], target: int) -> int:
    """
    Count subsets that sum to target using bitmask enumeration.

    Args:
        nums: List of integers
        target: Target sum

    Returns:
        Number of subsets with sum equal to target

    Example:
        >>> count_subsets_with_sum([1, 2, 3], 3)
        2  # {3} and {1, 2}
    """
    n = len(nums)
    count = 0

    for mask in range(1 << n):
        subset_sum = 0
        for i in range(n):
            if mask & (1 << i):
                subset_sum += nums[i]
        if subset_sum == target:
            count += 1

    return count


def iterate_subsets_of_mask(mask: int) -> list[int]:
    """
    Iterate through all subsets of a given mask.

    Uses the trick: submask = (submask - 1) & mask

    Args:
        mask: The superset mask

    Returns:
        List of all submasks (including empty set, excluding mask itself)

    Example:
        >>> iterate_subsets_of_mask(5)  # 101
        [4, 1, 0]  # 100, 001, 000
    """
    submasks = []
    submask = mask
    while submask:
        submask = (submask - 1) & mask
        submasks.append(submask)
    return submasks


def partition_into_k_subsets(nums: list[int], k: int) -> bool:
    """
    Check if array can be partitioned into k subsets of equal sum.

    Uses bitmask DP to track which elements have been used.

    Args:
        nums: List of positive integers
        k: Number of subsets

    Returns:
        True if equal partition exists

    Example:
        >>> partition_into_k_subsets([4, 3, 2, 3, 5, 2, 1], 4)
        True
    """
    total = sum(nums)
    if total % k != 0:
        return False

    target = total // k
    n = len(nums)

    # dp[mask] = current bucket sum for elements in mask
    # -1 means impossible
    dp = [-1] * (1 << n)
    dp[0] = 0

    for mask in range(1 << n):
        if dp[mask] == -1:
            continue

        for i in range(n):
            if mask & (1 << i):  # Already used
                continue

            new_mask = mask | (1 << i)
            current_bucket_sum = dp[mask] % target

            if current_bucket_sum + nums[i] <= target:
                dp[new_mask] = dp[mask] + nums[i]

    return dp[(1 << n) - 1] != -1


def traveling_salesman_dp(dist: list[list[int]]) -> int:
    """
    Solve TSP using bitmask DP.

    dp[mask][i] = minimum distance to visit cities in mask, ending at i

    Args:
        dist: Distance matrix dist[i][j]

    Returns:
        Minimum tour length

    Example:
        >>> dist = [[0, 10, 15, 20],
        ...         [10, 0, 35, 25],
        ...         [15, 35, 0, 30],
        ...         [20, 25, 30, 0]]
        >>> traveling_salesman_dp(dist)
        80
    """
    n = len(dist)
    INF = float('inf')

    # dp[mask][i] = min cost to reach city i with visited cities = mask
    dp = [[INF] * n for _ in range(1 << n)]

    # Start from city 0
    dp[1][0] = 0

    for mask in range(1 << n):
        for last in range(n):
            if dp[mask][last] == INF:
                continue
            if not (mask & (1 << last)):
                continue

            # Try visiting each unvisited city
            for next_city in range(n):
                if mask & (1 << next_city):  # Already visited
                    continue

                new_mask = mask | (1 << next_city)
                new_cost = dp[mask][last] + dist[last][next_city]
                dp[new_mask][next_city] = min(dp[new_mask][next_city], new_cost)

    # Return to start
    full_mask = (1 << n) - 1
    result = INF
    for last in range(n):
        result = min(result, dp[full_mask][last] + dist[last][0])

    return result
```

### Variations

```python
def generate_subsets_of_size_k(n: int, k: int) -> list[int]:
    """
    Generate all bitmasks with exactly k bits set.

    Uses Gosper's hack for efficient iteration.

    Example:
        >>> generate_subsets_of_size_k(4, 2)
        [3, 5, 6, 9, 10, 12]  # C(4,2) = 6 subsets
    """
    if k == 0:
        return [0]
    if k > n:
        return []

    result = []
    mask = (1 << k) - 1  # Start with first k bits set

    while mask < (1 << n):
        result.append(mask)

        # Gosper's hack: get next subset of same size
        c = mask & -mask
        r = mask + c
        mask = (((r ^ mask) >> 2) // c) | r

    return result


def subset_xor_maximum(nums: list[int]) -> int:
    """
    Find maximum XOR of any subset.

    Uses bitmask to try all subsets and find max XOR.

    Example:
        >>> subset_xor_maximum([5, 1, 6])
        6
    """
    n = len(nums)
    max_xor = 0

    for mask in range(1, 1 << n):
        current_xor = 0
        for i in range(n):
            if mask & (1 << i):
                current_xor ^= nums[i]
        max_xor = max(max_xor, current_xor)

    return max_xor


def can_partition_min_diff(nums: list[int]) -> int:
    """
    Partition array into two subsets with minimum absolute difference.

    Example:
        >>> can_partition_min_diff([1, 6, 11, 5])
        1  # {1, 5, 6} and {11}: |12 - 11| = 1
    """
    total = sum(nums)
    n = len(nums)
    min_diff = float('inf')

    for mask in range(1 << n):
        subset_sum = sum(nums[i] for i in range(n) if mask & (1 << i))
        other_sum = total - subset_sum
        min_diff = min(min_diff, abs(subset_sum - other_sum))

    return min_diff
```

## Common Patterns

### Pattern 1: Enumerate All Subsets
**When to use:** Need to check every possible subset (n ≤ 20)

**Approach:**
1. Loop mask from 0 to 2^n - 1
2. For each mask, extract elements where bit is set
3. Process or evaluate each subset

**Example problems:** Subsets, Combination Sum, Partition Equal Subset

### Pattern 2: Bitmask DP
**When to use:** Optimal substructure over subsets

**Approach:**
1. State: dp[mask] represents answer for subset represented by mask
2. Transition: Try adding each element not in mask
3. Use mask | (1 << i) to add element i

**Example problems:** TSP, Partition into K Subsets, Shortest Superstring

### Pattern 3: Iterate Subsets of Subset
**When to use:** Need all subsets of a given set

**Approach:**
1. Start with submask = mask
2. Get next: submask = (submask - 1) & mask
3. Stop when submask becomes 0

**Example problems:** Minimum Cost to Connect Points, Optimize resource allocation

### Pattern 4: Count Subsets with Property
**When to use:** Count subsets satisfying a condition

**Approach:**
1. Iterate all 2^n masks
2. Check condition for each mask
3. Count or track valid masks

**Example problems:** Subsets with Sum K, AND/OR/XOR conditions

## Interview Tips

### Questions to Ask the Interviewer
- What's the maximum value of n? (Bitmask needs n ≤ 20 typically)
- Do we need all subsets or just count/optimal?
- Are elements unique?
- Any constraints on memory?

### Common Mistakes to Avoid
- **n too large**: 2^30 is ~1 billion, too slow
- **Overflow in mask**: For n > 30, use long/BigInteger
- **Off-by-one in range**: range(1 << n) gives 2^n values
- **Forgetting empty subset**: mask = 0 is valid subset

### Optimization Opportunities
- Use Gosper's hack for fixed-size subsets
- Meet-in-the-middle for larger n (split into halves)
- Prune early if constraint violated
- Use __builtin_popcount() for subset size

### What Interviewers Look For
- Understanding of bitmask representation
- Ability to write clean subset iteration
- Knowledge of bitmask DP pattern
- Recognizing when bitmask is appropriate

## Corner Cases

- **Empty set**: mask = 0
- **Full set**: mask = (1 << n) - 1
- **Single element**: mask = 1 << i
- **n = 0**: Only empty set exists
- **Large n**: May need different approach (n > 20)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Subsets | Medium | [LeetCode 78](https://leetcode.com/problems/subsets) | Basic enumeration |
| Partition to K Equal Sum | Hard | [LeetCode 698](https://leetcode.com/problems/partition-to-k-equal-sum-subsets) | Bitmask DP |
| Shortest Path Visiting All Nodes | Hard | [LeetCode 847](https://leetcode.com/problems/shortest-path-visiting-all-nodes) | TSP variant |
| Maximum AND Sum of Array | Hard | [LeetCode 2172](https://leetcode.com/problems/maximum-and-sum-of-array) | Bitmask assignment |
| Matchsticks to Square | Medium | [LeetCode 473](https://leetcode.com/problems/matchsticks-to-square) | Partition problem |

### Recommended Practice Order
1. Start with Subsets to understand basic iteration
2. Move to Partition to K Equal Sum for bitmask DP
3. Try Shortest Path Visiting All Nodes for graph + bitmask

## Related Topics

- [Backtracking](../15-backtracking/README.md) - Alternative for subset generation
- [Dynamic Programming](../13-dynamic-programming/README.md) - Bitmask DP
- [Combinations](../15-backtracking/03-combinations.md) - Related concept
- [XOR Properties](./03-xor-properties.md) - XOR over subsets
