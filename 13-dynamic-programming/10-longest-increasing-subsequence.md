# Longest Increasing Subsequence

## Overview

The Longest Increasing Subsequence (LIS) problem asks for the length of the longest subsequence of an array where elements are in strictly increasing order. Unlike subarrays, subsequences don't need to be contiguous—they just maintain relative order.

LIS is a classic DP problem with two notable solutions: the straightforward O(n²) DP approach and the optimized O(n log n) solution using binary search. Understanding both is essential for interviews, as interviewers often ask for the optimal solution or ask you to improve the naive approach.

This problem appears frequently in technical interviews because it tests DP thinking and can lead to discussions about optimization techniques. It also has many variants and applications in scheduling, stack operations, and sequence analysis.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | O(2^n) | O(n) | Check all subsequences |
| DP (O(n²)) | O(n²) | O(n) | Compare with all previous |
| Binary Search | O(n log n) | O(n) | Maintain "tails" array |

**Analysis:**
- O(n²) DP: For each element, check all previous elements
- O(n log n): Use patience sorting concept with binary search
- Space is O(n) for both optimized approaches

## Key Concepts

### The O(n²) DP Approach

For each position i, we find the longest increasing subsequence ending at i:

```
dp[i] = max length of LIS ending at index i
dp[i] = 1 + max(dp[j]) for all j < i where nums[j] < nums[i]

Array: [10, 9, 2, 5, 3, 7, 101, 18]
dp:    [1,  1, 1, 2, 2, 3, 4,   4]

LIS length = max(dp) = 4
```

### The O(n log n) Approach

Maintain an array `tails` where `tails[i]` is the smallest ending value of all increasing subsequences of length i+1.

```
Key insight: If we have subsequence ending in smaller value,
it's always better (more room for future elements).

Process [10, 9, 2, 5, 3, 7, 101, 18]:
- 10: tails = [10]
- 9:  tails = [9]       (replace 10)
- 2:  tails = [2]       (replace 9)
- 5:  tails = [2, 5]    (extend)
- 3:  tails = [2, 3]    (replace 5)
- 7:  tails = [2, 3, 7] (extend)
- 101: tails = [2, 3, 7, 101] (extend)
- 18: tails = [2, 3, 7, 18]  (replace 101)

LIS length = len(tails) = 4
```

### Patience Sorting Intuition

The O(n log n) algorithm is related to patience sorting (card game solitaire):
- Cards are placed in piles
- A card can only go on top of a higher card
- Otherwise, start a new pile
- The number of piles = LIS length

## Implementation

### O(n²) DP Solution

```python
def length_of_lis_dp(nums: list[int]) -> int:
    """
    Find LIS length using O(n²) DP.

    dp[i] = length of LIS ending at index i
    For each i, check all j < i where nums[j] < nums[i]

    Time: O(n²)
    Space: O(n)
    """
    if not nums:
        return 0

    n = len(nums)
    dp = [1] * n  # Each element is an LIS of length 1

    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)

    return max(dp)
```

### O(n log n) Binary Search Solution

```python
def length_of_lis_binary(nums: list[int]) -> int:
    """
    Find LIS length using binary search (O(n log n)).

    Maintain tails array where tails[i] = smallest tail value
    for LIS of length i+1.

    Time: O(n log n)
    Space: O(n)
    """
    import bisect

    if not nums:
        return 0

    tails = []

    for num in nums:
        # Find position where num should be inserted
        pos = bisect.bisect_left(tails, num)

        if pos == len(tails):
            # num is larger than all tails, extend
            tails.append(num)
        else:
            # Replace to maintain smallest tails
            tails[pos] = num

    return len(tails)


def length_of_lis_binary_manual(nums: list[int]) -> int:
    """Same algorithm with manual binary search."""
    if not nums:
        return 0

    tails = []

    def binary_search(target: int) -> int:
        """Find leftmost position where target can be inserted."""
        left, right = 0, len(tails)
        while left < right:
            mid = (left + right) // 2
            if tails[mid] < target:
                left = mid + 1
            else:
                right = mid
        return left

    for num in nums:
        pos = binary_search(num)
        if pos == len(tails):
            tails.append(num)
        else:
            tails[pos] = num

    return len(tails)
```

### Reconstructing the LIS

```python
def lis_with_sequence(nums: list[int]) -> tuple[int, list[int]]:
    """
    Return both LIS length and one valid LIS sequence.

    Time: O(n²)
    Space: O(n)
    """
    if not nums:
        return 0, []

    n = len(nums)
    dp = [1] * n
    parent = [-1] * n  # Track previous element in LIS

    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i] and dp[j] + 1 > dp[i]:
                dp[i] = dp[j] + 1
                parent[i] = j

    # Find index of max length
    max_length = max(dp)
    max_index = dp.index(max_length)

    # Reconstruct sequence
    sequence = []
    while max_index != -1:
        sequence.append(nums[max_index])
        max_index = parent[max_index]

    sequence.reverse()
    return max_length, sequence
```

### Number of LIS

```python
def find_number_of_lis(nums: list[int]) -> int:
    """
    Count how many LIS sequences exist.

    Use two arrays:
    - dp[i] = length of LIS ending at i
    - count[i] = number of LIS of that length ending at i

    Time: O(n²)
    Space: O(n)
    """
    if not nums:
        return 0

    n = len(nums)
    dp = [1] * n
    count = [1] * n

    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i]:
                if dp[j] + 1 > dp[i]:
                    dp[i] = dp[j] + 1
                    count[i] = count[j]
                elif dp[j] + 1 == dp[i]:
                    count[i] += count[j]

    max_length = max(dp)
    return sum(c for l, c in zip(dp, count) if l == max_length)
```

### Non-decreasing (LIS with Duplicates Allowed)

```python
def longest_non_decreasing_subsequence(nums: list[int]) -> int:
    """
    LIS where equal elements are allowed (non-strictly increasing).

    Use bisect_right instead of bisect_left.

    Time: O(n log n)
    Space: O(n)
    """
    import bisect

    if not nums:
        return 0

    tails = []

    for num in nums:
        # bisect_right: allows equal elements
        pos = bisect.bisect_right(tails, num)
        if pos == len(tails):
            tails.append(num)
        else:
            tails[pos] = num

    return len(tails)
```

### Russian Doll Envelopes (2D LIS)

```python
def max_envelopes(envelopes: list[list[int]]) -> int:
    """
    Each envelope can contain a smaller one (both dimensions smaller).
    Find max nesting depth.

    Key insight: Sort by width ascending, then height DESCENDING.
    Then find LIS on heights only.

    Why descending height for same width? Prevents using same-width
    envelopes together in the LIS.

    Time: O(n log n)
    Space: O(n)
    """
    import bisect

    if not envelopes:
        return 0

    # Sort by width ascending, height descending
    envelopes.sort(key=lambda x: (x[0], -x[1]))

    # LIS on heights
    heights = [e[1] for e in envelopes]
    tails = []

    for h in heights:
        pos = bisect.bisect_left(tails, h)
        if pos == len(tails):
            tails.append(h)
        else:
            tails[pos] = h

    return len(tails)
```

## Common Patterns

### Pattern 1: Basic LIS

**When to use:** Find longest strictly increasing subsequence

**Approach:**
1. O(n²): dp[i] = max(dp[j] + 1) for j < i where nums[j] < nums[i]
2. O(n log n): Maintain tails array with binary search

**Example problems:** LIS, Increasing Triplet Subsequence

### Pattern 2: LIS Variants

**When to use:** Problems reducible to LIS

**Approach:**
1. Transform data if needed
2. Apply LIS algorithm
3. Common transformations: sorting, 2D to 1D

**Example problems:** Russian Doll Envelopes, Longest Chain

### Pattern 3: Count/Reconstruct LIS

**When to use:** Need number of LIS or actual sequence

**Approach:**
1. Track additional info: count array or parent pointers
2. Backtrack for reconstruction

**Example problems:** Number of LIS, Print LIS

## Interview Tips

### Questions to Ask the Interviewer
- Strictly increasing or non-decreasing (allow equal)?
- Should I optimize for time (O(n log n)) or is O(n²) acceptable?
- Do I need the actual sequence or just the length?
- How to handle empty input?

### Common Mistakes to Avoid
- **Confusing bisect_left vs bisect_right:** Use left for strictly increasing
- **Wrong comparison operator:** < for strictly increasing, <= for non-decreasing
- **Not handling empty input:** Return 0 for empty array
- **Off-by-one in binary search:** Test with small examples

### Optimization Opportunities
- O(n²) → O(n log n) is often expected in interviews
- For 2D problems (envelopes), clever sorting reduces to 1D
- For counting LIS, can extend O(n log n) with additional data structures

### What Interviewers Look For
- Understanding of both O(n²) and O(n log n) solutions
- Clear explanation of binary search solution intuition
- Ability to extend to variants
- Correct handling of edge cases

## Corner Cases

- **Empty array:** Return 0
- **Single element:** Return 1
- **All equal:** Return 1 (strictly increasing) or n (non-decreasing)
- **Already sorted increasing:** Return n
- **Already sorted decreasing:** Return 1
- **All same except one:** Test your logic

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Longest Increasing Subsequence | Medium | [LeetCode 300](https://leetcode.com/problems/longest-increasing-subsequence) | Classic LIS |
| Number of Longest Increasing Subsequence | Medium | [LeetCode 673](https://leetcode.com/problems/number-of-longest-increasing-subsequence) | Count LIS |
| Russian Doll Envelopes | Hard | [LeetCode 354](https://leetcode.com/problems/russian-doll-envelopes) | 2D LIS |
| Longest String Chain | Medium | [LeetCode 1048](https://leetcode.com/problems/longest-string-chain) | LIS on strings |
| Increasing Triplet Subsequence | Medium | [LeetCode 334](https://leetcode.com/problems/increasing-triplet-subsequence) | LIS k=3 |

### Recommended Practice Order
1. LIS (basic) - master both approaches
2. Increasing Triplet - special case (can do O(n) space O(1))
3. Number of LIS - extend with counting
4. Russian Doll Envelopes - 2D variant

## Related Topics

- [Longest Common Subsequence](./09-longest-common-subsequence.md) - Two-sequence DP
- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
- [Binary Search](../12-searching/02-binary-search.md) - Core technique for O(n log n)
