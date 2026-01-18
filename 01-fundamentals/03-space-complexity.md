# Space Complexity

## Overview

Space complexity measures how much memory an algorithm uses relative to its input size. While time complexity gets more attention, space complexity is equally important in interviews and real-world applications. Memory is finite, and algorithms that are fast but use excessive space can be impractical.

In technical interviews, you'll be asked about space complexity nearly as often as time complexity. The classic trade-off question "Can you optimize for space?" tests your understanding of this concept. Many problems have solutions that trade time for space or vice versa.

Space complexity analysis considers both the auxiliary space (extra space used by the algorithm) and the total space (including input). In interviews, we usually focus on auxiliary space since the input size is fixed, but you should be able to discuss both.

## Time and Space Complexity

| Space Type | Description | What to Count |
|------------|-------------|---------------|
| Auxiliary Space | Extra space beyond input | Variables, data structures, call stack |
| Total Space | Auxiliary + input space | Everything the algorithm uses |
| In-Place | O(1) auxiliary space | Only constant extra variables |

**Analysis:**
- Auxiliary space is most commonly discussed
- Recursive algorithms use stack space (often forgotten!)
- "In-place" means O(1) auxiliary space, not zero extra space

| Common Patterns | Space Complexity | Example |
|-----------------|------------------|---------|
| Fixed variables | O(1) | Counters, pointers |
| Linear data structure | O(n) | Hash map, array copy |
| 2D grid | O(n²) | DP table |
| Recursion depth d | O(d) | Call stack |
| All subsets | O(2^n) | Power set |

## Key Concepts

### Auxiliary vs Total Space

```python
def auxiliary_vs_total(arr: list) -> int:
    """
    Demonstrating the difference.

    Input space: O(n) - the arr parameter
    Auxiliary space: O(1) - just two variables
    Total space: O(n) + O(1) = O(n)
    """
    total = 0  # O(1) auxiliary
    maximum = float('-inf')  # O(1) auxiliary

    for num in arr:
        total += num
        maximum = max(maximum, num)

    return total + maximum


def creates_copy(arr: list) -> list:
    """
    This function uses O(n) auxiliary space.

    Input space: O(n)
    Auxiliary space: O(n) - the sorted_arr copy
    Total space: O(n) + O(n) = O(n)
    """
    sorted_arr = sorted(arr)  # Creates new list
    return sorted_arr
```

### In-Place Algorithms

```python
def reverse_in_place(arr: list) -> None:
    """
    O(1) auxiliary space - modifies input directly.

    Only uses two pointer variables regardless of input size.
    """
    left, right = 0, len(arr) - 1

    while left < right:
        arr[left], arr[right] = arr[right], arr[left]
        left += 1
        right -= 1


def reverse_with_copy(arr: list) -> list:
    """
    O(n) auxiliary space - creates new list.

    More intuitive but uses linear extra space.
    """
    return arr[::-1]  # Creates new list


def sort_in_place(arr: list) -> None:
    """
    Some sorting algorithms are in-place.

    In-place: Bubble sort, Selection sort, Insertion sort, Heapsort
    Not in-place: Merge sort (O(n)), Quicksort (O(log n) to O(n) stack)
    """
    # Example: Bubble sort - O(1) auxiliary space
    n = len(arr)
    for i in range(n):
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
```

### Stack Space in Recursion

This is the most commonly forgotten aspect of space complexity. Every recursive call adds a frame to the call stack.

```python
def factorial_recursive(n: int) -> int:
    """
    Time: O(n)
    Space: O(n) - call stack grows to depth n

    Call stack at factorial_recursive(5):
    factorial_recursive(5)
    → factorial_recursive(4)
    → factorial_recursive(3)
    → factorial_recursive(2)
    → factorial_recursive(1)  # 5 frames on stack
    """
    if n <= 1:
        return 1
    return n * factorial_recursive(n - 1)


def factorial_iterative(n: int) -> int:
    """
    Time: O(n)
    Space: O(1) - no recursion, just one variable

    This is more space-efficient than recursive version.
    """
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result


def binary_search_recursive(arr: list, target: int,
                           left: int = None, right: int = None) -> int:
    """
    Time: O(log n)
    Space: O(log n) - recursion depth is log n

    Each call halves the search space, so max depth is log n.
    """
    if left is None:
        left, right = 0, len(arr) - 1

    if left > right:
        return -1

    mid = (left + right) // 2

    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, right)
    else:
        return binary_search_recursive(arr, target, left, mid - 1)


def binary_search_iterative(arr: list, target: int) -> int:
    """
    Time: O(log n)
    Space: O(1) - no recursion

    Same time complexity, but constant space.
    """
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1
```

### Hash Map Space

```python
def two_sum_with_hash(nums: list, target: int) -> list:
    """
    Time: O(n)
    Space: O(n) - hash map stores up to n elements

    Classic time-space trade-off:
    - Brute force: O(n²) time, O(1) space
    - Hash map: O(n) time, O(n) space
    """
    seen = {}  # O(n) space in worst case

    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i

    return []


def group_anagrams(strs: list) -> list:
    """
    Space complexity analysis with hash maps.

    Space: O(n * k) where:
    - n = number of strings
    - k = average string length

    The hash map stores all n strings as values.
    """
    from collections import defaultdict

    anagram_groups = defaultdict(list)  # O(n * k) space

    for s in strs:
        # Sorting each string: O(k log k)
        key = tuple(sorted(s))  # O(k) space for key
        anagram_groups[key].append(s)

    return list(anagram_groups.values())
```

## Implementation

Comprehensive example showing space analysis for different approaches:

```python
def merge_sort_analysis(arr: list) -> list:
    """
    Merge sort space complexity analysis.

    Time: O(n log n)
    Space: O(n) - need auxiliary array for merging

    Unlike quicksort, merge sort is NOT in-place.
    It requires O(n) extra space for the merge step.
    """
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    # These slices create new arrays - O(n) total
    left = merge_sort_analysis(arr[:mid])
    right = merge_sort_analysis(arr[mid:])

    return _merge(left, right)


def _merge(left: list, right: list) -> list:
    """Merge two sorted arrays - uses O(n) space."""
    result = []  # O(n) space
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    result.extend(left[i:])
    result.extend(right[j:])
    return result


def quicksort_analysis(arr: list, low: int = 0, high: int = None) -> None:
    """
    Quicksort space complexity analysis.

    Time: O(n log n) average, O(n²) worst
    Space: O(log n) average, O(n) worst - call stack

    In-place partitioning, but recursion uses stack.
    """
    if high is None:
        high = len(arr) - 1

    if low < high:
        pivot_idx = _partition(arr, low, high)
        # These recursive calls use stack space
        quicksort_analysis(arr, low, pivot_idx - 1)
        quicksort_analysis(arr, pivot_idx + 1, high)


def _partition(arr: list, low: int, high: int) -> int:
    """Partition in-place - O(1) extra space."""
    pivot = arr[high]
    i = low - 1

    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]

    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1
```

### Space Optimization Techniques

```python
def fibonacci_optimized(n: int) -> int:
    """
    Space-optimized Fibonacci.

    Naive DP: O(n) space (store all values)
    Optimized: O(1) space (only need last two)

    Args:
        n: Which Fibonacci number to compute

    Returns:
        The nth Fibonacci number
    """
    if n <= 1:
        return n

    # Only store the last two values
    prev2, prev1 = 0, 1

    for _ in range(2, n + 1):
        current = prev1 + prev2
        prev2 = prev1
        prev1 = current

    return prev1


def unique_paths_space_optimized(m: int, n: int) -> int:
    """
    Count unique paths in m x n grid.

    Naive DP: O(m * n) space - 2D table
    Optimized: O(n) space - only need previous row

    Args:
        m: Number of rows
        n: Number of columns

    Returns:
        Number of unique paths from top-left to bottom-right
    """
    # Only need current row
    dp = [1] * n  # O(n) space instead of O(m*n)

    for _ in range(1, m):
        for j in range(1, n):
            dp[j] += dp[j - 1]

    return dp[n - 1]
```

## Common Patterns

### Pattern 1: Pointer-Based Solutions
**When to use:** When you need to traverse or modify in-place

**Approach:**
1. Use indices or pointers instead of creating copies
2. Swap elements instead of using temp arrays
3. Two-pointer technique for many array problems

**Example:** Remove duplicates in-place

```python
def remove_duplicates(nums: list) -> int:
    """O(1) space - two pointers."""
    if not nums:
        return 0

    write_idx = 1

    for read_idx in range(1, len(nums)):
        if nums[read_idx] != nums[read_idx - 1]:
            nums[write_idx] = nums[read_idx]
            write_idx += 1

    return write_idx
```

### Pattern 2: Rolling Array for DP
**When to use:** DP problems where current row only depends on previous row

**Approach:**
1. Identify dependency pattern
2. Keep only necessary rows/values
3. Update in-place when possible

**Example:** Minimum path sum

```python
def min_path_sum(grid: list) -> int:
    """
    O(n) space instead of O(m*n).
    Each cell only depends on left and up.
    """
    m, n = len(grid), len(grid[0])
    dp = [float('inf')] * n
    dp[0] = 0

    for i in range(m):
        dp[0] += grid[i][0]
        for j in range(1, n):
            dp[j] = min(dp[j], dp[j-1]) + grid[i][j]

    return dp[n-1]
```

### Pattern 3: Tail Recursion Optimization
**When to use:** Converting recursive solutions to iterative

**Approach:**
1. Identify if recursion can be tail-recursive
2. Convert to iterative with accumulator
3. Eliminate stack space overhead

**Example:**
```python
# Recursive - O(n) stack space
def sum_recursive(arr, index=0, total=0):
    if index == len(arr):
        return total
    return sum_recursive(arr, index + 1, total + arr[index])

# Iterative - O(1) space
def sum_iterative(arr):
    total = 0
    for num in arr:
        total += num
    return total
```

## Interview Tips

### Questions to Ask the Interviewer
- "Is there a space constraint I should be aware of?"
- "Can I modify the input array?"
- "Is it okay to use O(n) extra space for better time complexity?"

### Common Mistakes to Avoid
- Forgetting recursion uses stack space
- Not counting the output as space (sometimes asked about)
- Missing hidden copies from slicing: `arr[:]` creates O(n) copy
- Ignoring string concatenation: `s += char` is O(n) per operation in Python

```python
# Common mistake: String concatenation in loop
def build_string_slow(n):
    s = ""
    for i in range(n):
        s += str(i)  # O(n) each time, O(n²) total!
    return s

# Fixed: Use list and join
def build_string_fast(n):
    parts = []  # O(n) space
    for i in range(n):
        parts.append(str(i))  # O(1) amortized
    return ''.join(parts)  # O(n) for join
```

### Optimization Opportunities
- O(n) → O(1): Can we use pointers instead of extra array?
- O(n²) → O(n): Can we use rolling array in DP?
- O(n) → O(log n): Can we use tail recursion?
- Stack overflow risk: Consider iterative solution

### What Interviewers Look For
- Awareness of space trade-offs
- Knowledge of in-place algorithms
- Understanding of recursion stack impact
- Ability to optimize space when asked

## Corner Cases

- **Empty input:** Usually O(1) - nothing to store
- **Single element:** Same as empty
- **Large input:** May cause stack overflow with recursion
- **Strings in Python:** Immutable - concatenation creates copies
- **Deep recursion:** Python default limit is ~1000 frames

```python
# Handle deep recursion if needed
import sys
sys.setrecursionlimit(10000)  # Use carefully
```

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Move Zeroes | Easy | [LeetCode 283](https://leetcode.com/problems/move-zeroes) | In-place O(1) space |
| Reverse String | Easy | [LeetCode 344](https://leetcode.com/problems/reverse-string) | In-place two pointers |
| Set Matrix Zeroes | Medium | [LeetCode 73](https://leetcode.com/problems/set-matrix-zeroes) | O(m+n) → O(1) optimization |
| Rotate Image | Medium | [LeetCode 48](https://leetcode.com/problems/rotate-image) | In-place matrix rotation |
| Flatten Binary Tree | Medium | [LeetCode 114](https://leetcode.com/problems/flatten-binary-tree-to-linked-list) | O(1) vs O(h) space solutions |

### Recommended Practice Order
1. Start with Move Zeroes - classic in-place manipulation
2. Move to Set Matrix Zeroes - space optimization challenge
3. Challenge yourself with Rotate Image - clever in-place solution

## Related Topics

- [Big-O Notation](./01-big-o-notation.md) - Notation used for space complexity
- [Time Complexity](./02-time-complexity.md) - Often traded for space
- [Recursion Basics](./04-recursion-basics.md) - Stack space implications
