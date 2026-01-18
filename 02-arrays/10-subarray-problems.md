# Subarray Problems

## Overview

Subarray problems involve finding contiguous portions of an array that satisfy certain conditions—maximum sum, specific sum, longest length, etc. These problems are extremely common in interviews because they combine multiple techniques: sliding window, prefix sum, two pointers, and dynamic programming.

The key insight for subarray problems is recognizing which technique applies. Problems with positive numbers often use sliding window. Problems with sum conditions often use prefix sum with hash map. Problems asking for maximum/minimum often use Kadane's or DP approaches.

Understanding the relationship between contiguous subarrays and prefix sums is crucial: the sum of any subarray equals the difference of two prefix sums. This transforms "find subarray with sum k" into "find two prefix sums that differ by k."

## Time and Space Complexity

| Problem Type | Common Approach | Time | Space |
|--------------|-----------------|------|-------|
| Maximum subarray sum | Kadane's | O(n) | O(1) |
| Subarray with target sum | Prefix sum + hash | O(n) | O(n) |
| Longest subarray with constraint | Sliding window | O(n) | O(1) |
| Count subarrays | Prefix sum + hash | O(n) | O(n) |

**Analysis:**
- Total number of subarrays in array of length n: n(n+1)/2 = O(n²)
- Clever techniques avoid enumerating all subarrays
- Hash maps enable O(1) lookups to find matching conditions

## Key Concepts

### Subarray Basics

```python
def all_subarrays(arr: list) -> list:
    """
    Generate all contiguous subarrays.
    Total count: n(n+1)/2

    Note: This is O(n²) - only for understanding, not for interviews!
    """
    n = len(arr)
    result = []

    for start in range(n):
        for end in range(start, n):
            result.append(arr[start:end + 1])

    return result

# arr = [1, 2, 3]
# Subarrays: [1], [1,2], [1,2,3], [2], [2,3], [3]
# Count: 3 + 2 + 1 = 6 = 3*4/2
```

### Prefix Sum for Subarray Sums

```python
def subarray_sum_range(arr: list, left: int, right: int) -> int:
    """
    Sum of subarray from left to right using prefix sum.
    """
    # Build prefix sum
    prefix = [0]
    for num in arr:
        prefix.append(prefix[-1] + num)

    # Sum of arr[left:right+1] = prefix[right+1] - prefix[left]
    return prefix[right + 1] - prefix[left]
```

### Key Insight: Difference of Prefix Sums

```python
"""
For subarray arr[i:j+1] to have sum k:
prefix[j+1] - prefix[i] = k
prefix[j+1] - k = prefix[i]

So while iterating, at each position we check:
"Have we seen a prefix sum that equals (current_prefix - k)?"
"""
```

## Implementation

```python
def subarray_sum_equals_k(nums: list, k: int) -> int:
    """
    Count subarrays with sum exactly equal to k.

    Uses prefix sum with hash map.

    Args:
        nums: List of integers (can include negatives)
        k: Target sum

    Returns:
        Number of subarrays summing to k

    Example:
        >>> subarray_sum_equals_k([1, 1, 1], 2)
        2  # [1,1] at positions 0-1 and 1-2
    """
    count = 0
    prefix_sum = 0
    prefix_counts = {0: 1}  # Empty prefix has sum 0

    for num in nums:
        prefix_sum += num

        # If (prefix_sum - k) exists, we found subarrays
        if prefix_sum - k in prefix_counts:
            count += prefix_counts[prefix_sum - k]

        # Record current prefix sum
        prefix_counts[prefix_sum] = prefix_counts.get(prefix_sum, 0) + 1

    return count


def longest_subarray_sum_at_most_k(nums: list, k: int) -> int:
    """
    Find longest subarray with sum at most k.

    Uses sliding window (only works for positive numbers).
    """
    max_length = 0
    window_sum = 0
    left = 0

    for right in range(len(nums)):
        window_sum += nums[right]

        while window_sum > k and left <= right:
            window_sum -= nums[left]
            left += 1

        max_length = max(max_length, right - left + 1)

    return max_length


def minimum_size_subarray_sum(nums: list, target: int) -> int:
    """
    Find minimum length subarray with sum >= target.

    Uses sliding window for positive numbers.
    """
    min_length = float('inf')
    window_sum = 0
    left = 0

    for right in range(len(nums)):
        window_sum += nums[right]

        while window_sum >= target:
            min_length = min(min_length, right - left + 1)
            window_sum -= nums[left]
            left += 1

    return min_length if min_length != float('inf') else 0
```

### Subarray Product

```python
def count_subarrays_product_less_than_k(nums: list, k: int) -> int:
    """
    Count subarrays with product less than k.

    All numbers are positive.
    Uses sliding window.
    """
    if k <= 1:
        return 0

    count = 0
    product = 1
    left = 0

    for right in range(len(nums)):
        product *= nums[right]

        while product >= k:
            product //= nums[left]
            left += 1

        # All subarrays ending at 'right' with start from 'left' to 'right'
        count += right - left + 1

    return count


def max_product_subarray(nums: list) -> int:
    """
    Maximum product of contiguous subarray.

    Track both max and min (negatives flip signs).
    """
    if not nums:
        return 0

    max_prod = min_prod = result = nums[0]

    for num in nums[1:]:
        if num < 0:
            max_prod, min_prod = min_prod, max_prod

        max_prod = max(num, max_prod * num)
        min_prod = min(num, min_prod * num)

        result = max(result, max_prod)

    return result
```

### Longest Subarray with Condition

```python
def longest_ones(nums: list, k: int) -> int:
    """
    Longest subarray of 1s after flipping at most k 0s.

    Sliding window: expand right, contract left when too many zeros.
    """
    max_length = 0
    zero_count = 0
    left = 0

    for right in range(len(nums)):
        if nums[right] == 0:
            zero_count += 1

        while zero_count > k:
            if nums[left] == 0:
                zero_count -= 1
            left += 1

        max_length = max(max_length, right - left + 1)

    return max_length


def longest_subarray_equal_0_and_1(nums: list) -> int:
    """
    Longest subarray with equal number of 0s and 1s.

    Transform: treat 0 as -1, find longest subarray with sum 0.
    """
    # Track first occurrence of each prefix sum
    prefix_indices = {0: -1}
    prefix_sum = 0
    max_length = 0

    for i, num in enumerate(nums):
        prefix_sum += 1 if num == 1 else -1

        if prefix_sum in prefix_indices:
            max_length = max(max_length, i - prefix_indices[prefix_sum])
        else:
            prefix_indices[prefix_sum] = i

    return max_length
```

## Common Patterns

### Pattern 1: Prefix Sum + Hash Map

**When to use:** Count or find subarrays with exact sum (works with negatives)

**Approach:**
1. Track cumulative prefix sum
2. Use hash map to store prefix sums seen
3. Check if (current_prefix - target) exists in map

**Example problems:** Subarray Sum Equals K, Continuous Subarray Sum

### Pattern 2: Sliding Window

**When to use:** Longest/shortest subarray with constraint (positive numbers only)

**Approach:**
1. Expand right to add elements
2. Contract left when constraint violated
3. Track best window seen

**Example problems:** Minimum Size Subarray Sum, Max Consecutive Ones III

### Pattern 3: Transform and Apply

**When to use:** Problems that don't directly fit standard patterns

**Approach:**
1. Transform values (e.g., 0 → -1 for equal count problems)
2. Apply standard technique on transformed array

**Example problems:** Contiguous Array (equal 0s and 1s)

```python
def contiguous_array(nums: list) -> int:
    """
    Longest subarray with equal 0s and 1s.

    Transform: 0 → -1
    Problem becomes: find longest subarray with sum 0
    """
    # Map prefix sum to first index where it occurred
    sum_to_index = {0: -1}
    prefix = 0
    max_len = 0

    for i, num in enumerate(nums):
        prefix += 1 if num == 1 else -1

        if prefix in sum_to_index:
            max_len = max(max_len, i - sum_to_index[prefix])
        else:
            sum_to_index[prefix] = i

    return max_len
```

## Interview Tips

### Questions to Ask the Interviewer

- "Are all numbers positive?" (Determines if sliding window works)
- "Are there negative numbers?" (Need prefix sum approach)
- "Exact sum or at least/at most?" (Different techniques)
- "Count subarrays or find one?" (May simplify approach)

### Common Mistakes to Avoid

- **Using sliding window with negatives:** Doesn't work—sum can decrease when adding
- **Forgetting empty prefix sum:** Initialize hash map with {0: 1} or {0: -1}
- **Off-by-one in length calculation:** Length = right - left + 1
- **Not handling "no valid subarray" case**

### Optimization Opportunities

- **Space optimization:** Some problems only need to track current state
- **Early termination:** Can stop early if optimal found
- **Two-pass vs one-pass:** Sometimes prefix sum needs to be built first

### What Interviewers Look For

- Recognizing which technique applies (prefix sum vs sliding window)
- Correct handling of the empty subarray case
- Clean implementation with proper boundary handling
- Understanding why certain techniques work

## Corner Cases

- **Empty array:** No subarrays, return 0 or appropriate default
- **Single element:** Check if it alone satisfies condition
- **All elements satisfy:** Entire array might be the answer
- **No valid subarray:** Return 0, -1, or empty depending on problem
- **Target is 0:** Be careful with prefix sum approach

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Subarray Sum Equals K | Medium | [LeetCode 560](https://leetcode.com/problems/subarray-sum-equals-k) | Prefix sum + hash |
| Minimum Size Subarray Sum | Medium | [LeetCode 209](https://leetcode.com/problems/minimum-size-subarray-sum) | Sliding window |
| Maximum Subarray | Medium | [LeetCode 53](https://leetcode.com/problems/maximum-subarray) | Kadane's algorithm |
| Maximum Product Subarray | Medium | [LeetCode 152](https://leetcode.com/problems/maximum-product-subarray) | Track min and max |
| Contiguous Array | Medium | [LeetCode 525](https://leetcode.com/problems/contiguous-array) | Transform 0 to -1 |
| Subarray Product Less Than K | Medium | [LeetCode 713](https://leetcode.com/problems/subarray-product-less-than-k) | Sliding window |
| Max Consecutive Ones III | Medium | [LeetCode 1004](https://leetcode.com/problems/max-consecutive-ones-iii) | Sliding window |
| Continuous Subarray Sum | Medium | [LeetCode 523](https://leetcode.com/problems/continuous-subarray-sum) | Prefix sum + modulo |

### Recommended Practice Order

1. Start with Maximum Subarray - Kadane's foundation
2. Move to Subarray Sum Equals K - prefix sum + hash
3. Practice Minimum Size Subarray Sum - sliding window
4. Challenge with Contiguous Array - transformation technique
5. Master Maximum Product Subarray - tracking min and max

## Related Topics

- [Prefix Sum](./05-prefix-sum.md) - Foundation for subarray sums
- [Kadane's Algorithm](./06-kadanes-algorithm.md) - Maximum subarray
- [Sliding Window](./04-sliding-window.md) - For constrained subarrays
- [Hashing](../04-hashing/README.md) - For efficient lookups
