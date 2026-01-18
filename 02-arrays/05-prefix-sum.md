# Prefix Sum

## Overview

The prefix sum (also called cumulative sum) technique precomputes running totals of an array so that any range sum can be answered in O(1) time. By storing the sum of all elements from index 0 to each index i, you can calculate the sum between any two indices with simple subtraction.

This technique transforms O(n) range sum queries into O(1) operations after O(n) preprocessing. It's extremely useful when you need to perform many sum queries on the same array, or when problems involve finding subarrays with specific sum properties.

Prefix sums appear frequently in interviews because they demonstrate understanding of precomputation trade-offs. The pattern extends beyond sums—you can build prefix products, prefix XORs, and 2D prefix sums for different problem types.

## Time and Space Complexity

| Operation | Without Prefix Sum | With Prefix Sum |
|-----------|-------------------|-----------------|
| Build/Preprocess | N/A | O(n) |
| Single Range Query | O(n) | O(1) |
| Multiple Range Queries | O(n × q) | O(n + q) |

| Aspect | Complexity |
|--------|------------|
| Time (build) | O(n) |
| Time (query) | O(1) |
| Space | O(n) |

**Analysis:**
- Preprocessing visits each element once: O(n)
- Range sum = prefix[right] - prefix[left-1]: O(1)
- Trade-off: O(n) extra space for O(1) queries

## Key Concepts

### Building Prefix Sum Array

```python
def build_prefix_sum(arr: list) -> list:
    """
    Build prefix sum array where prefix[i] = sum of arr[0..i-1].

    We use length n+1 with prefix[0] = 0 to simplify range queries.
    """
    n = len(arr)
    prefix = [0] * (n + 1)

    for i in range(n):
        prefix[i + 1] = prefix[i] + arr[i]

    return prefix

# Example:
# arr    = [3, 1, 4, 1, 5]
# prefix = [0, 3, 4, 8, 9, 14]
# prefix[i] represents sum of first i elements
```

### Range Sum Query

```python
def range_sum(prefix: list, left: int, right: int) -> int:
    """
    Get sum of arr[left..right] inclusive using prefix array.

    sum(arr[left:right+1]) = prefix[right+1] - prefix[left]
    """
    return prefix[right + 1] - prefix[left]

# Example:
# arr    = [3, 1, 4, 1, 5]
# prefix = [0, 3, 4, 8, 9, 14]
# range_sum(prefix, 1, 3) = prefix[4] - prefix[1] = 9 - 3 = 6
# Verification: arr[1] + arr[2] + arr[3] = 1 + 4 + 1 = 6 ✓
```

### Why This Works

The math behind prefix sums:

```
arr:    [a₀, a₁, a₂, a₃, a₄]
prefix: [0, a₀, a₀+a₁, a₀+a₁+a₂, a₀+a₁+a₂+a₃, a₀+a₁+a₂+a₃+a₄]

To get sum from index 2 to 4:
a₂ + a₃ + a₄ = (a₀+a₁+a₂+a₃+a₄) - (a₀+a₁)
             = prefix[5] - prefix[2]

General formula:
sum(arr[i:j+1]) = prefix[j+1] - prefix[i]
```

## Implementation

```python
class PrefixSum:
    """
    Prefix sum data structure for range sum queries.

    Build: O(n)
    Query: O(1)
    Space: O(n)
    """

    def __init__(self, arr: list):
        """
        Initialize prefix sum array.

        Args:
            arr: Input array of numbers
        """
        n = len(arr)
        self.prefix = [0] * (n + 1)

        for i in range(n):
            self.prefix[i + 1] = self.prefix[i] + arr[i]

    def range_sum(self, left: int, right: int) -> int:
        """
        Return sum of elements from index left to right (inclusive).

        Args:
            left: Start index
            right: End index (inclusive)

        Returns:
            Sum of arr[left:right+1]
        """
        return self.prefix[right + 1] - self.prefix[left]

    def total_sum(self) -> int:
        """Return sum of entire array."""
        return self.prefix[-1]


def subarray_sum_equals_k(nums: list, k: int) -> int:
    """
    Count subarrays with sum equal to k.

    Uses prefix sum with hash map to find pairs where
    prefix[j] - prefix[i] = k, i.e., prefix[j] - k = prefix[i]

    Args:
        nums: List of integers (can be negative)
        k: Target sum

    Returns:
        Number of contiguous subarrays summing to k
    """
    count = 0
    current_sum = 0
    prefix_counts = {0: 1}  # Empty prefix has sum 0

    for num in nums:
        current_sum += num

        # If (current_sum - k) exists as a prefix, we found subarrays
        if current_sum - k in prefix_counts:
            count += prefix_counts[current_sum - k]

        # Add current prefix sum to map
        prefix_counts[current_sum] = prefix_counts.get(current_sum, 0) + 1

    return count
```

### Product Array (Except Self)

```python
def product_except_self(nums: list) -> list:
    """
    Return array where result[i] is product of all elements except nums[i].

    Uses prefix and suffix products without using division.

    Args:
        nums: Input array

    Returns:
        Product array
    """
    n = len(nums)
    result = [1] * n

    # Left pass: result[i] = product of all elements before i
    left_product = 1
    for i in range(n):
        result[i] = left_product
        left_product *= nums[i]

    # Right pass: multiply by product of all elements after i
    right_product = 1
    for i in range(n - 1, -1, -1):
        result[i] *= right_product
        right_product *= nums[i]

    return result
```

### 2D Prefix Sum

```python
class PrefixSum2D:
    """
    2D prefix sum for rectangle sum queries.

    Build: O(m × n)
    Query: O(1)
    """

    def __init__(self, matrix: list):
        """
        Build 2D prefix sum matrix.

        prefix[i][j] = sum of rectangle from (0,0) to (i-1,j-1)
        """
        if not matrix or not matrix[0]:
            self.prefix = [[]]
            return

        m, n = len(matrix), len(matrix[0])
        self.prefix = [[0] * (n + 1) for _ in range(m + 1)]

        for i in range(m):
            for j in range(n):
                self.prefix[i + 1][j + 1] = (
                    matrix[i][j]
                    + self.prefix[i][j + 1]
                    + self.prefix[i + 1][j]
                    - self.prefix[i][j]
                )

    def region_sum(self, r1: int, c1: int, r2: int, c2: int) -> int:
        """
        Return sum of rectangle from (r1,c1) to (r2,c2) inclusive.

        Uses inclusion-exclusion principle.
        """
        return (
            self.prefix[r2 + 1][c2 + 1]
            - self.prefix[r1][c2 + 1]
            - self.prefix[r2 + 1][c1]
            + self.prefix[r1][c1]
        )
```

## Common Patterns

### Pattern 1: Range Sum Queries

**When to use:** Multiple sum queries on the same array

**Approach:**
1. Build prefix sum array: O(n)
2. Answer each query in O(1)

**Example problems:** Range Sum Query, NumArray

```python
def handle_queries(arr: list, queries: list) -> list:
    """Answer multiple range sum queries efficiently."""
    prefix = PrefixSum(arr)
    return [prefix.range_sum(l, r) for l, r in queries]
```

### Pattern 2: Subarray Sum Equals K

**When to use:** Count or find subarrays with specific sum

**Approach:**
1. Use running prefix sum
2. Store prefix sums in hash map
3. For each position, check if (current_sum - k) exists

**Example problems:** Subarray Sum Equals K, Continuous Subarray Sum

### Pattern 3: Balanced Subarrays

**When to use:** Finding points that divide array into equal parts

**Approach:**
1. Build prefix sum
2. Use total sum to check balance conditions

**Example problems:** Find Pivot Index, Split Array With Equal Sum

```python
def pivot_index(nums: list) -> int:
    """Find index where left sum equals right sum."""
    total = sum(nums)
    left_sum = 0

    for i, num in enumerate(nums):
        # Right sum = total - left_sum - current element
        if left_sum == total - left_sum - num:
            return i
        left_sum += num

    return -1
```

## Interview Tips

### Questions to Ask the Interviewer

- "How many queries will there be?" (Determines if precomputation is worth it)
- "Can the array be modified between queries?" (Static vs dynamic)
- "Are there negative numbers?" (Affects subarray sum approaches)
- "What's the array size?" (Overflow considerations for large sums)

### Common Mistakes to Avoid

- **Off-by-one errors:** Prefix array has length n+1
- **Forgetting prefix[0] = 0:** Needed for queries starting at index 0
- **Integer overflow:** Use larger types for large arrays
- **Modifying original array:** Prefix sum captures original state

### Optimization Opportunities

- **Space optimization:** Sometimes can compute prefix sum in-place
- **2D problems:** Use 2D prefix sum for O(1) rectangle queries
- **Difference array:** Inverse technique for range updates

### What Interviewers Look For

- Recognition of when prefix sum applies
- Correct formula: `prefix[right+1] - prefix[left]`
- Understanding time/space trade-offs
- Extending to count subarrays (with hash map)

## Corner Cases

- **Empty array:** prefix = [0], handle gracefully
- **Single element:** Works normally
- **Negative numbers:** Prefix sum still works (unlike sliding window)
- **All zeros:** Prefix sum is all zeros
- **Large values:** Watch for integer overflow

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Range Sum Query - Immutable | Easy | [LeetCode 303](https://leetcode.com/problems/range-sum-query-immutable) | Basic prefix sum |
| Find Pivot Index | Easy | [LeetCode 724](https://leetcode.com/problems/find-pivot-index) | Balance point |
| Subarray Sum Equals K | Medium | [LeetCode 560](https://leetcode.com/problems/subarray-sum-equals-k) | Prefix + hash map |
| Product of Array Except Self | Medium | [LeetCode 238](https://leetcode.com/problems/product-of-array-except-self) | Prefix + suffix product |
| Range Sum Query 2D - Immutable | Medium | [LeetCode 304](https://leetcode.com/problems/range-sum-query-2d-immutable) | 2D prefix sum |
| Continuous Subarray Sum | Medium | [LeetCode 523](https://leetcode.com/problems/continuous-subarray-sum) | Prefix + modular arithmetic |

### Recommended Practice Order

1. Start with Range Sum Query - foundation of technique
2. Move to Find Pivot Index - simple application
3. Practice Subarray Sum Equals K - adds hash map
4. Challenge with 2D Range Sum Query - extend to matrices
5. Master Continuous Subarray Sum - modular arithmetic twist

## Related Topics

- [Sliding Window](./04-sliding-window.md) - Alternative for contiguous subarrays
- [Kadane's Algorithm](./06-kadanes-algorithm.md) - Maximum subarray
- [Hashing](../04-hashing/README.md) - For subarray sum counting
- [Dynamic Programming](../13-dynamic-programming/README.md) - Similar precomputation patterns
