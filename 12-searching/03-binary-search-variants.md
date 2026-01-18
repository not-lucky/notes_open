# Binary Search Variants

## Overview

Binary search variants extend the classic algorithm to solve more complex problems: finding the first or last occurrence of an element, determining lower and upper bounds, and counting elements in a range. These variants are essential because real-world data often contains duplicates, and interview problems frequently require finding boundaries rather than just existence.

The key insight is that binary search can find not just "where is this element?" but "where does this condition change from false to true?" This generalization unlocks a wide range of applications. Python's `bisect` module implements these patterns as `bisect_left` and `bisect_right`, but understanding the underlying logic is crucial for interviews.

These variants appear constantly in technical interviews because they test deeper understanding of binary search mechanics. Candidates who only know the basic "find element" version struggle with problems requiring boundary detection, range counting, or finding transitions in monotonic sequences.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Find First Occurrence | O(1) | O(log n) | O(log n) | O(1) |
| Find Last Occurrence | O(1) | O(log n) | O(log n) | O(1) |
| Lower Bound | O(1) | O(log n) | O(log n) | O(1) |
| Upper Bound | O(1) | O(log n) | O(log n) | O(1) |
| Count in Range | O(log n) | O(log n) | O(log n) | O(1) |

**Analysis:**
- All variants maintain O(log n) time by halving search space each iteration
- Space is O(1) for iterative implementations
- Count in range uses two binary searches: O(log n) + O(log n) = O(log n)

## Key Concepts

### Lower Bound (bisect_left)
Lower bound finds the **leftmost position** where the target could be inserted while maintaining sorted order. If the target exists, this is the index of its first occurrence. If not, it's where it would go.

```
arr = [1, 2, 2, 2, 3, 4]
lower_bound(arr, 2) = 1  (first 2 is at index 1)
lower_bound(arr, 2.5) = 4  (where 2.5 would be inserted)
```

### Upper Bound (bisect_right)
Upper bound finds the **rightmost position** where the target could be inserted. If the target exists multiple times, this is one past the last occurrence.

```
arr = [1, 2, 2, 2, 3, 4]
upper_bound(arr, 2) = 4  (after last 2, index 4)
upper_bound(arr, 2.5) = 4  (same as lower bound for non-existent)
```

### Relationship Between Bounds
- **Count of target:** `upper_bound(target) - lower_bound(target)`
- **First occurrence:** `lower_bound(target)` if arr[result] == target
- **Last occurrence:** `upper_bound(target) - 1` if valid and equals target
- **Range [a, b]:** Elements from `lower_bound(a)` to `upper_bound(b) - 1`

### The General Template
All variants follow one pattern: "find the first position where some condition is true (or last where false)." The condition determines which bound you're computing.

## Implementation

```python
from typing import List
import bisect

def lower_bound(arr: List[int], target: int) -> int:
    """
    Find the leftmost position where target could be inserted.

    Equivalent to bisect.bisect_left.
    Returns index of first element >= target.

    Args:
        arr: Sorted list
        target: Value to find bound for

    Returns:
        Index of first element >= target, or len(arr) if none

    Example:
        >>> lower_bound([1, 2, 2, 2, 3], 2)
        1
        >>> lower_bound([1, 2, 2, 2, 3], 4)
        5
    """
    left, right = 0, len(arr)

    while left < right:
        mid = left + (right - left) // 2
        if arr[mid] < target:
            left = mid + 1
        else:
            right = mid

    return left


def upper_bound(arr: List[int], target: int) -> int:
    """
    Find the rightmost position where target could be inserted.

    Equivalent to bisect.bisect_right.
    Returns index of first element > target.

    Args:
        arr: Sorted list
        target: Value to find bound for

    Returns:
        Index of first element > target, or len(arr) if none

    Example:
        >>> upper_bound([1, 2, 2, 2, 3], 2)
        4
        >>> upper_bound([1, 2, 2, 2, 3], 0)
        0
    """
    left, right = 0, len(arr)

    while left < right:
        mid = left + (right - left) // 2
        if arr[mid] <= target:  # Note: <= instead of <
            left = mid + 1
        else:
            right = mid

    return left


def find_first_occurrence(arr: List[int], target: int) -> int:
    """
    Find index of first occurrence of target.

    Returns:
        Index of first occurrence, or -1 if not found

    Example:
        >>> find_first_occurrence([1, 2, 2, 2, 3], 2)
        1
        >>> find_first_occurrence([1, 2, 2, 2, 3], 5)
        -1
    """
    idx = lower_bound(arr, target)
    if idx < len(arr) and arr[idx] == target:
        return idx
    return -1


def find_last_occurrence(arr: List[int], target: int) -> int:
    """
    Find index of last occurrence of target.

    Returns:
        Index of last occurrence, or -1 if not found

    Example:
        >>> find_last_occurrence([1, 2, 2, 2, 3], 2)
        3
        >>> find_last_occurrence([1, 2, 2, 2, 3], 5)
        -1
    """
    idx = upper_bound(arr, target) - 1
    if idx >= 0 and arr[idx] == target:
        return idx
    return -1
```

### Variations

```python
def count_occurrences(arr: List[int], target: int) -> int:
    """Count how many times target appears in sorted array."""
    return upper_bound(arr, target) - lower_bound(arr, target)


def count_in_range(arr: List[int], low: int, high: int) -> int:
    """Count elements in [low, high] range."""
    return upper_bound(arr, high) - lower_bound(arr, low)


def find_first_true(n: int, predicate) -> int:
    """
    Find first index where predicate(i) is True.

    Assumes predicate is False for [0, k) then True for [k, n).
    Returns n if predicate is never True.
    """
    left, right = 0, n

    while left < right:
        mid = left + (right - left) // 2
        if predicate(mid):
            right = mid
        else:
            left = mid + 1

    return left


def search_range(nums: List[int], target: int) -> List[int]:
    """
    Find starting and ending position of target.

    LeetCode 34 solution.

    Example:
        >>> search_range([5,7,7,8,8,10], 8)
        [3, 4]
    """
    first = find_first_occurrence(nums, target)
    if first == -1:
        return [-1, -1]
    last = find_last_occurrence(nums, target)
    return [first, last]
```

## Common Patterns

### Pattern 1: First/Last Occurrence
**When to use:** Array has duplicates, need specific occurrence

**Approach:**
1. For first: find lower_bound, verify it equals target
2. For last: find upper_bound - 1, verify it equals target
3. Handle not-found case

**Example problems:** Search range, first and last position

### Pattern 2: Range Counting
**When to use:** Count elements in a value range [lo, hi]

**Approach:**
1. Find lower_bound(lo) - start of range
2. Find upper_bound(hi) - end of range (exclusive)
3. Count = upper - lower

**Example problems:** Count of smaller numbers, range frequency queries

### Pattern 3: Find Transition Point
**When to use:** Monotonic boolean function, find where it changes

**Approach:**
1. Define predicate function
2. Binary search to find first True (or last False)
3. The answer is the transition index

**Example problems:** First bad version, find peak element, rotated array minimum

## Interview Tips

### Questions to Ask the Interviewer
- Should I return -1 or the insertion point if not found?
- For ranges, are bounds inclusive or exclusive?
- Are there duplicate elements?
- What's the expected output format for range queries?

### Common Mistakes to Avoid
- **Off-by-one in upper_bound:** Remember it's one past the last occurrence
- **Not validating result:** Lower bound returns insertion point even if target absent
- **Wrong comparison:** `<` vs `<=` determines lower vs upper bound
- **Forgetting empty array:** Check length before accessing elements

### Optimization Opportunities
- Use Python's bisect module in production code
- For multiple queries, precompute bounds once
- Combine with prefix sums for range sum queries

### What Interviewers Look For
- Understanding the difference between lower and upper bound
- Correct implementation without library functions
- Ability to derive one from the other
- Adapting to find first/last occurrence problems

## Corner Cases

- **Empty array:** Both bounds return 0
- **Target smaller than all:** Lower bound = 0, upper bound = 0
- **Target larger than all:** Both bounds = len(arr)
- **Single element:** Test both match and non-match
- **All same elements:** Lower bound = 0, upper bound = len(arr)
- **Target not in array:** Bounds equal to insertion point

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Search Insert Position | Easy | [LeetCode 35](https://leetcode.com/problems/search-insert-position) | Lower bound |
| First Bad Version | Easy | [LeetCode 278](https://leetcode.com/problems/first-bad-version) | Find first True |
| Find First and Last Position | Medium | [LeetCode 34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array) | Classic bounds problem |
| Count Negative Numbers | Easy | [LeetCode 1351](https://leetcode.com/problems/count-negative-numbers-in-a-sorted-matrix) | Binary search per row |
| Time Based Key-Value Store | Medium | [LeetCode 981](https://leetcode.com/problems/time-based-key-value-store) | Upper bound application |
| Find Right Interval | Medium | [LeetCode 436](https://leetcode.com/problems/find-right-interval) | Lower bound with sorting |
| Count of Smaller Numbers | Hard | [LeetCode 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self) | Binary search + merge sort |

### Recommended Practice Order
1. Start with Search Insert Position (pure lower bound)
2. Do Find First and Last Position (both bounds)
3. Practice First Bad Version (generalized template)
4. Challenge with Count of Smaller Numbers

## Related Topics

- [Binary Search](./02-binary-search.md) - Foundation for these variants
- [Binary Search on Answer](./04-binary-search-on-answer.md) - Further generalization
- [Sorting Algorithms](../11-sorting/README.md) - Often used before searching
- [Two Pointers](../02-arrays/03-two-pointers.md) - Alternative for some range queries
