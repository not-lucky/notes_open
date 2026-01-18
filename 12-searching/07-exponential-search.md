# Exponential Search

## Overview

Exponential search is an algorithm for searching in sorted unbounded or infinite arrays. It combines the benefits of binary search with a preliminary phase that finds the range containing the target. The algorithm first finds a range where the target might exist by exponentially increasing the search bounds (1, 2, 4, 8, ...), then performs binary search within that range.

This approach is particularly useful when the target is closer to the beginning of the array, achieving O(log i) complexity where i is the target's position. For typical searches, it's no worse than binary search but can be significantly faster when the target is near the start.

In technical interviews, exponential search appears in problems involving unbounded arrays, infinite sequences, or when you need to search without knowing the array size. It demonstrates understanding of algorithm adaptation and range-finding strategies.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Search | O(1) | O(log i) | O(log n) | O(1) |
| Range Finding | O(log i) | O(log i) | O(log n) | O(1) |

**Analysis:**
- **O(log i):** Where i is the position of target. Finding range takes log i steps (doubling), binary search within takes log(2i - i) = log i
- **Best case O(1):** Target at first position
- **Worst case O(log n):** Target at end, but with constant factor of 2 compared to binary search
- **Space O(1):** Only uses pointers, iterative implementation

## Key Concepts

### Doubling Strategy
The algorithm starts with bound = 1 and doubles it until `arr[bound] >= target` or bound exceeds array length. This exponential growth ensures we find the range in O(log i) steps.

```
Bounds checked: 1, 2, 4, 8, 16, 32, ...
If target at position 50: check 1, 2, 4, 8, 16, 32, 64 → range [32, 64]
```

### Two-Phase Approach
1. **Range finding:** Exponentially grow the upper bound until it exceeds target
2. **Binary search:** Search within [bound/2, min(bound, n-1)]

The key insight is that once `arr[bound] >= target`, the target (if present) must be in [bound/2, bound] since `arr[bound/2] < target`.

### Handling Unbounded Arrays
For truly infinite arrays (or arrays with unknown length), we can't check bounds. Instead:
- Access each position speculatively
- Handle "out of bounds" exceptions or sentinel values
- The algorithm naturally handles this with its doubling approach

### Comparison with Other Searches
- **vs Binary Search:** Better when target is near start
- **vs Linear Search:** Much better for large arrays
- **vs Jump Search:** Similar idea but exponential is faster for finding range

## Implementation

```python
from typing import List

def exponential_search(arr: List[int], target: int) -> int:
    """
    Search for target using exponential search.

    Best for cases where target is near the beginning of a large array.

    Args:
        arr: Sorted list of elements
        target: Value to find

    Returns:
        Index of target if found, -1 otherwise

    Example:
        >>> exponential_search([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 3)
        2
        >>> exponential_search([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 11)
        -1
    """
    if not arr:
        return -1

    n = len(arr)

    # Check first element
    if arr[0] == target:
        return 0

    # Find range by doubling
    bound = 1
    while bound < n and arr[bound] < target:
        bound *= 2

    # Binary search in found range
    left = bound // 2
    right = min(bound, n - 1)

    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1


def exponential_search_first_occurrence(arr: List[int], target: int) -> int:
    """
    Find first occurrence using exponential search for range finding.

    Example:
        >>> exponential_search_first_occurrence([1, 2, 2, 2, 3, 4], 2)
        1
    """
    if not arr:
        return -1

    n = len(arr)

    if arr[0] == target:
        return 0

    # Find range
    bound = 1
    while bound < n and arr[bound] < target:
        bound *= 2

    # Binary search for first occurrence
    left = bound // 2
    right = min(bound, n - 1)
    result = -1

    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            result = mid
            right = mid - 1  # Look for earlier occurrence
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return result
```

### Variations

```python
class ArrayReader:
    """Mock class for unbounded array (LeetCode style)."""
    def __init__(self, arr: List[int]):
        self.arr = arr

    def get(self, index: int) -> int:
        if index >= len(self.arr):
            return 2**31 - 1  # Large number indicating out of bounds
        return self.arr[index]


def search_in_unknown_size_array(reader: ArrayReader, target: int) -> int:
    """
    Search in sorted array of unknown size.

    LeetCode 702: Search in a Sorted Array of Unknown Size.

    Example:
        >>> reader = ArrayReader([1, 2, 3, 4, 5, 6])
        >>> search_in_unknown_size_array(reader, 4)
        3
    """
    # Find bounds using exponential search
    bound = 1
    while reader.get(bound) < target:
        bound *= 2

    # Binary search in range
    left = bound // 2
    right = bound

    while left <= right:
        mid = left + (right - left) // 2
        val = reader.get(mid)

        if val == target:
            return mid
        elif val < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1


def exponential_search_recursive(arr: List[int], target: int) -> int:
    """Recursive implementation of exponential search."""
    if not arr:
        return -1

    n = len(arr)

    if arr[0] == target:
        return 0

    # Find range
    bound = 1
    while bound < n and arr[bound] < target:
        bound *= 2

    # Recursive binary search
    def binary_search_recursive(left: int, right: int) -> int:
        if left > right:
            return -1

        mid = left + (right - left) // 2

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            return binary_search_recursive(mid + 1, right)
        else:
            return binary_search_recursive(left, mid - 1)

    return binary_search_recursive(bound // 2, min(bound, n - 1))


def unbounded_binary_search(arr: List[int], target: int) -> int:
    """
    Alternative name for exponential search.

    Useful when explicitly dealing with conceptually infinite arrays.
    """
    return exponential_search(arr, target)
```

## Common Patterns

### Pattern 1: Unknown Size Array Search
**When to use:** Array size is unknown or checking bounds is expensive

**Approach:**
1. Use exponential doubling to find upper bound
2. Handle out-of-bounds as "too large"
3. Binary search in valid range

**Example problems:** Search in Sorted Array of Unknown Size

### Pattern 2: Early Target Optimization
**When to use:** Target is likely near the start of a large array

**Approach:**
1. Check first element immediately
2. Exponential search to find range quickly
3. Small binary search range when target is early

**Example problems:** Searching in log files, time-series data

### Pattern 3: Combined with Other Structures
**When to use:** Searching in skip lists, indexed structures

**Approach:**
1. Use exponential jumps as first level
2. Binary search within jump segment
3. Leverage structure for O(log n) access

**Example problems:** Skip list search, B-tree leaf search

## Interview Tips

### Questions to Ask the Interviewer
- Is the array size known or bounded?
- Is the target likely near the beginning?
- Are there memory or access constraints?
- Can I assume the array is sorted?

### Common Mistakes to Avoid
- **Forgetting to check first element:** Handle arr[0] == target separately
- **Wrong binary search bounds:** Range is [bound/2, min(bound, n-1)]
- **Infinite loop on empty array:** Check array length first
- **Off-by-one in doubling:** Use bound *= 2, not bound = bound + bound

### Optimization Opportunities
- If distribution is known, adjust growth factor (e.g., triple instead of double)
- For sorted array of unknown size, use sentinel value for out-of-bounds
- Combine with interpolation for uniformly distributed data

### What Interviewers Look For
- Understanding of why exponential search is better for early targets
- Correct implementation of both phases
- Handling edge cases (empty, single element, target not found)
- Ability to adapt for unbounded arrays

## Corner Cases

- **Empty array:** Return -1 immediately
- **Single element:** Check if it matches target
- **Target at index 0:** Return before doubling loop
- **Target at last position:** Binary search handles correctly
- **Target not in array:** Return -1 from binary search
- **Very large array:** Exponential growth handles efficiently
- **Target larger than all elements:** bound exceeds n, binary search finds nothing

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Search in Sorted Array of Unknown Size | Medium | [LeetCode 702](https://leetcode.com/problems/search-in-a-sorted-array-of-unknown-size) | Classic exponential search |
| Binary Search | Easy | [LeetCode 704](https://leetcode.com/problems/binary-search) | Compare with standard binary |
| First Bad Version | Easy | [LeetCode 278](https://leetcode.com/problems/first-bad-version) | Exponential then binary |
| Kth Missing Positive Number | Easy | [LeetCode 1539](https://leetcode.com/problems/kth-missing-positive-number) | Range finding variant |
| Find Smallest Letter Greater Than Target | Easy | [LeetCode 744](https://leetcode.com/problems/find-smallest-letter-greater-than-target) | Upper bound variant |

### Recommended Practice Order
1. Implement basic binary search for comparison
2. Solve Search in Sorted Array of Unknown Size
3. Implement exponential search from scratch
4. Practice first occurrence variant

## Related Topics

- [Binary Search](./02-binary-search.md) - Used in second phase
- [Linear Search](./01-linear-search.md) - Comparison baseline
- [Interpolation Search](./08-interpolation-search.md) - Another specialized search
- [Binary Search Variants](./03-binary-search-variants.md) - For finding bounds
