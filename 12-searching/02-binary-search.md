# Binary Search

## Overview

Binary search is a divide-and-conquer algorithm that finds a target value in a sorted array by repeatedly halving the search space. At each step, it compares the target with the middle element and eliminates half of the remaining elements. This results in O(log n) time complexity, making it exponentially faster than linear search for large datasets.

The algorithm is fundamental to computer science and appears in countless applications: searching in databases, implementing dictionary lookups, finding insertion points in sorted lists, and as a subroutine in more complex algorithms. It requires the data to be sorted, which is both its strength (enabling speed) and its prerequisite cost.

Binary search is one of the most frequently tested topics in technical interviews, appearing in various forms across companies. Mastering not just the basic algorithm but also its variations (finding first/last occurrence, upper/lower bounds) is essential. Many interview problems that don't obviously involve binary search can be solved using binary search on the answer space.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Search (iterative) | O(1) | O(log n) | O(log n) | O(1) |
| Search (recursive) | O(1) | O(log n) | O(log n) | O(log n) |

**Analysis:**
- **O(log n) time:** Each comparison eliminates half the remaining elements. With n elements, we need at most log₂(n) comparisons
- **O(1) space (iterative):** Only uses two pointers (left, right) and a mid calculation
- **O(log n) space (recursive):** Call stack depth equals the number of comparisons
- **Best case O(1):** Target is exactly at the middle on first comparison

## Key Concepts

### Search Space Reduction
Binary search maintains two pointers (left, right) defining the current search space. The invariant is: if the target exists, it must be within [left, right]. Each iteration reduces this space by half.

### The Two Templates: left < right vs left <= right
The choice between `while left < right` and `while left <= right` affects:
- **left <= right:** Search space is [left, right], exits when left > right, returns mid when found
- **left < right:** Search space is [left, right), exits when left == right, returns left (the answer position)

The first is more intuitive for basic search; the second is better for finding boundaries and insertion points.

### Mid Calculation
Use `mid = left + (right - left) // 2` instead of `(left + right) // 2` to prevent integer overflow in languages without arbitrary precision integers. In Python this isn't strictly necessary, but it's good practice.

### Boundary Updates
After comparing with arr[mid]:
- If target > arr[mid]: answer is in right half, so `left = mid + 1`
- If target < arr[mid]: answer is in left half, so `right = mid - 1` (or `right = mid` with left < right template)
- If target == arr[mid]: found it (or update boundary for variants)

## Implementation

```python
from typing import List

def binary_search(arr: List[int], target: int) -> int:
    """
    Classic binary search returning index of target.

    Args:
        arr: Sorted list of elements
        target: Value to find

    Returns:
        Index of target if found, -1 otherwise

    Example:
        >>> binary_search([1, 3, 5, 7, 9], 5)
        2
        >>> binary_search([1, 3, 5, 7, 9], 4)
        -1
    """
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1


def binary_search_insertion_point(arr: List[int], target: int) -> int:
    """
    Find the leftmost position where target should be inserted.

    This is equivalent to bisect.bisect_left in Python.

    Args:
        arr: Sorted list of elements
        target: Value to find insertion point for

    Returns:
        Index where target should be inserted

    Example:
        >>> binary_search_insertion_point([1, 3, 5, 7], 4)
        2
        >>> binary_search_insertion_point([1, 3, 5, 7], 3)
        1
    """
    left, right = 0, len(arr)

    while left < right:
        mid = left + (right - left) // 2

        if arr[mid] < target:
            left = mid + 1
        else:
            right = mid

    return left
```

### Variations

```python
def binary_search_recursive(arr: List[int], target: int,
                            left: int = 0, right: int = None) -> int:
    """Recursive implementation of binary search."""
    if right is None:
        right = len(arr) - 1

    if left > right:
        return -1

    mid = left + (right - left) // 2

    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, right)
    else:
        return binary_search_recursive(arr, target, left, mid - 1)


def binary_search_template(arr: List[int], target: int) -> int:
    """
    Universal binary search template.

    This template works for finding boundaries and can be adapted
    for various binary search problems by modifying the condition.
    """
    left, right = 0, len(arr)

    while left < right:
        mid = left + (right - left) // 2
        # Modify this condition for different problems
        if arr[mid] >= target:  # Find first element >= target
            right = mid
        else:
            left = mid + 1

    return left  # Returns insertion point or first match
```

## Common Patterns

### Pattern 1: Exact Match Search
**When to use:** Need to find if target exists in sorted array

**Approach:**
1. Initialize left = 0, right = len(arr) - 1
2. While left <= right, compute mid
3. Compare arr[mid] with target
4. Return mid if equal, else narrow search space

**Example problems:** Classic binary search, search in sorted list

### Pattern 2: Finding Boundaries
**When to use:** Need first/last occurrence or insertion point

**Approach:**
1. Use left < right template
2. For leftmost: if arr[mid] >= target, go left (right = mid)
3. For rightmost: if arr[mid] <= target, go right (left = mid + 1)
4. Check if final position actually contains target

**Example problems:** First/last occurrence, search insert position

### Pattern 3: Search in Infinite/Unknown Size Array
**When to use:** Array size unknown or conceptually infinite

**Approach:**
1. Find bounds by exponentially increasing right (1, 2, 4, 8...)
2. Once target < arr[right], apply standard binary search
3. Handle potential out-of-bounds access

**Example problems:** Search in sorted array of unknown size

## Interview Tips

### Questions to Ask the Interviewer
- Is the array sorted? In ascending or descending order?
- Are there duplicate elements? What should I return?
- Should I return the index or the value?
- What if the target doesn't exist?

### Common Mistakes to Avoid
- **Integer overflow:** Use `left + (right - left) // 2` not `(left + right) // 2`
- **Infinite loops:** Ensure search space shrinks every iteration
- **Wrong boundary updates:** `left = mid` can cause infinite loop when left + 1 == right
- **Off-by-one errors:** Test with arrays of size 0, 1, 2
- **Wrong template choice:** Match template to problem requirements

### Optimization Opportunities
- If searching multiple times, ensure data is sorted first (one-time O(n log n) cost)
- For finding multiple values in range, combine with two-pointer technique
- Consider using Python's bisect module in practice (but know how to implement)

### What Interviewers Look For
- Correct implementation of the core algorithm
- Understanding of loop invariants and why they work
- Ability to handle edge cases (empty array, single element)
- Knowledge of when to use different templates
- Ability to adapt binary search to variations

## Corner Cases

- **Empty array:** Return -1 immediately
- **Single element:** Check if it matches target
- **Target smaller than all elements:** Return -1 (or index 0 for insertion)
- **Target larger than all elements:** Return -1 (or len(arr) for insertion)
- **All elements identical:** Works correctly but variants need care
- **Two elements:** Ensure both are checked
- **Duplicates:** Basic search finds any occurrence; variants find first/last

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Search | Easy | [LeetCode 704](https://leetcode.com/problems/binary-search) | Classic implementation |
| Search Insert Position | Easy | [LeetCode 35](https://leetcode.com/problems/search-insert-position) | Finding insertion point |
| First Bad Version | Easy | [LeetCode 278](https://leetcode.com/problems/first-bad-version) | Finding first true |
| Guess Number Higher or Lower | Easy | [LeetCode 374](https://leetcode.com/problems/guess-number-higher-or-lower) | Standard binary search |
| Sqrt(x) | Easy | [LeetCode 69](https://leetcode.com/problems/sqrtx) | Binary search on answer |
| Peak Index in Mountain | Medium | [LeetCode 852](https://leetcode.com/problems/peak-index-in-a-mountain-array) | Modified condition |
| Find Minimum in Rotated Array | Medium | [LeetCode 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array) | Search with comparison |
| Median of Two Sorted Arrays | Hard | [LeetCode 4](https://leetcode.com/problems/median-of-two-sorted-arrays) | Advanced binary search |

### Recommended Practice Order
1. Start with LeetCode 704 to solidify basic implementation
2. Do Search Insert Position to understand boundary finding
3. Progress to First Bad Version for decision problems
4. Challenge yourself with rotated array problems

## Related Topics

- [Binary Search Variants](./03-binary-search-variants.md) - First/last occurrence, bounds
- [Binary Search on Answer](./04-binary-search-on-answer.md) - Optimization problems
- [Rotated Array Search](./05-rotated-array-search.md) - Search in rotated arrays
- [Two Pointers](../02-arrays/03-two-pointers.md) - Often used with binary search
- [Divide and Conquer](../01-fundamentals/04-recursion-basics.md) - Related paradigm
