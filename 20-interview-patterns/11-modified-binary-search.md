# Modified Binary Search

## Overview

Modified binary search extends the classic binary search algorithm to solve problems that aren't straightforward sorted-array lookups. The key insight is that binary search works whenever we can divide the search space and reliably eliminate half based on some condition.

Beyond finding exact matches, binary search can find boundaries (first/last occurrence), search in rotated arrays, find peaks, and solve problems where the answer lies in a range that can be checked in O(1) or O(n) time.

Modified binary search appears frequently in interviews because it tests understanding of invariants, edge cases, and the ability to reduce complex problems to binary search. The pattern transforms O(n) linear scans into O(log n) operations.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Standard binary search | O(log n) | O(1) | Find exact match |
| Find boundary | O(log n) | O(1) | First/last occurrence |
| Search in rotated | O(log n) | O(1) | With uniqueness check |
| Binary search on answer | O(log R * f(n)) | O(1) | R = answer range, f = check cost |

**Analysis:**
- Each iteration halves the search space: log₂(n) iterations
- Space is O(1) for iterative, O(log n) for recursive
- "Binary search on answer" combines O(log R) searches with O(f(n)) checks

## Key Concepts

### Loop Invariant
Define what's true about the search space before each iteration. Common invariants: "answer is in [left, right]" or "left is always valid, right is always invalid."

### Choosing Mid Calculation
Use `mid = left + (right - left) // 2` to avoid integer overflow. For left-biased mid: `(left + right) // 2`. For right-biased: `(left + right + 1) // 2`.

### Handling Boundaries
For finding first/last occurrence, continue searching even after finding a match. For first: search left. For last: search right.

## Implementation

```python
def binary_search(nums: list[int], target: int) -> int:
    """
    Classic binary search for exact match.

    Args:
        nums: Sorted array
        target: Value to find

    Returns:
        Index of target, or -1 if not found

    Example:
        >>> binary_search([1, 2, 3, 4, 5], 3)
        2
    """
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1


def find_first_occurrence(nums: list[int], target: int) -> int:
    """
    Find first (leftmost) occurrence of target.

    Args:
        nums: Sorted array with possible duplicates
        target: Value to find

    Returns:
        Index of first occurrence, or -1 if not found

    Example:
        >>> find_first_occurrence([1, 2, 2, 2, 3], 2)
        1
    """
    left, right = 0, len(nums) - 1
    result = -1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            result = mid
            right = mid - 1  # Keep searching left
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return result


def find_last_occurrence(nums: list[int], target: int) -> int:
    """Find last (rightmost) occurrence of target."""
    left, right = 0, len(nums) - 1
    result = -1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            result = mid
            left = mid + 1  # Keep searching right
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return result
```

### Variations

```python
def search_rotated_array(nums: list[int], target: int) -> int:
    """
    Search in rotated sorted array (no duplicates).
    """
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return mid

        # Left half is sorted
        if nums[left] <= nums[mid]:
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        # Right half is sorted
        else:
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1

    return -1


def find_peak_element(nums: list[int]) -> int:
    """
    Find any peak element (greater than neighbors).
    """
    left, right = 0, len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] < nums[mid + 1]:
            # Ascending, peak must be on right
            left = mid + 1
        else:
            # Descending or peak, could be mid
            right = mid

    return left


def find_minimum_rotated(nums: list[int]) -> int:
    """
    Find minimum in rotated sorted array.
    """
    left, right = 0, len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            # Minimum is in right half
            left = mid + 1
        else:
            # Minimum is in left half (including mid)
            right = mid

    return nums[left]


def sqrt_int(x: int) -> int:
    """
    Find integer square root (floor).
    Binary search on answer.
    """
    if x < 2:
        return x

    left, right = 1, x // 2

    while left <= right:
        mid = left + (right - left) // 2
        square = mid * mid

        if square == x:
            return mid
        elif square < x:
            left = mid + 1
        else:
            right = mid - 1

    return right  # Largest value where mid^2 <= x


def koko_eating_bananas(piles: list[int], h: int) -> int:
    """
    Binary search on answer: minimum eating speed to finish in h hours.
    """
    import math

    def can_finish(speed: int) -> bool:
        hours = sum(math.ceil(pile / speed) for pile in piles)
        return hours <= h

    left, right = 1, max(piles)

    while left < right:
        mid = left + (right - left) // 2

        if can_finish(mid):
            right = mid  # Try smaller speed
        else:
            left = mid + 1  # Need faster speed

    return left


def find_kth_smallest_in_matrix(matrix: list[list[int]], k: int) -> int:
    """
    Find kth smallest in row-wise and column-wise sorted matrix.
    Binary search on value range.
    """
    n = len(matrix)

    def count_less_equal(target: int) -> int:
        count = 0
        row, col = n - 1, 0  # Start from bottom-left

        while row >= 0 and col < n:
            if matrix[row][col] <= target:
                count += row + 1
                col += 1
            else:
                row -= 1

        return count

    left, right = matrix[0][0], matrix[n-1][n-1]

    while left < right:
        mid = left + (right - left) // 2

        if count_less_equal(mid) < k:
            left = mid + 1
        else:
            right = mid

    return left
```

## Common Patterns

### Pattern 1: Find Boundary (First/Last)
**When to use:** Find first or last occurrence in sorted array with duplicates

**Approach:**
1. Standard binary search structure
2. When found, save result and continue in desired direction
3. Return saved result

**Example problems:** First Bad Version, Search Range, Count Occurrences

### Pattern 2: Search in Modified Sorted Array
**When to use:** Rotated array, bitonic array, or array with specific property

**Approach:**
1. Identify which half is "normal" (sorted)
2. Check if target is in the sorted half
3. Adjust search accordingly

**Example problems:** Search in Rotated Array, Find Minimum in Rotated

### Pattern 3: Find Peak/Valley
**When to use:** Find local extremum in unimodal array

**Approach:**
1. Compare mid with neighbor(s)
2. Move toward the direction that guarantees extremum exists
3. Converge to answer

**Example problems:** Find Peak Element, Peak Index in Mountain

### Pattern 4: Binary Search on Answer
**When to use:** Find minimum/maximum value satisfying a condition

**Approach:**
1. Define search range for the answer
2. Binary search the range
3. Check feasibility at each mid value
4. Shrink range based on feasibility

**Example problems:** Koko Eating Bananas, Split Array Largest Sum, Capacity to Ship

## Interview Tips

### Questions to Ask the Interviewer
- Is the array sorted? Rotated? Any duplicates?
- For boundary problems: what if element doesn't exist?
- For search on answer: what's the range of possible answers?
- Any constraints on time/space?

### Common Mistakes to Avoid
- Integer overflow with `(left + right) / 2` - use `left + (right - left) / 2`
- Wrong loop condition: `left <= right` vs `left < right`
- Off-by-one in boundary adjustments
- Not handling duplicates in rotated array

### Optimization Opportunities
- Exit early when exact match found (if not looking for boundary)
- Bisect functions in Python: bisect_left, bisect_right
- Combine binary search with other algorithms

### What Interviewers Look For
- Recognition of when binary search applies
- Correct invariant and termination condition
- Handling of edge cases
- Clean, bug-free implementation

## Corner Cases

- **Empty array:** Return -1 or appropriate default
- **Single element:** Check if it matches
- **Target at boundaries:** First or last element
- **All same elements:** Boundary search needs care
- **Target not present:** Return insertion point or -1
- **Even vs odd length:** Mid calculation consistent

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Search | Easy | [LeetCode 704](https://leetcode.com/problems/binary-search) | Basic template |
| First Bad Version | Easy | [LeetCode 278](https://leetcode.com/problems/first-bad-version) | First occurrence |
| Search in Rotated Sorted Array | Medium | [LeetCode 33](https://leetcode.com/problems/search-in-rotated-sorted-array) | Rotated array |
| Find Peak Element | Medium | [LeetCode 162](https://leetcode.com/problems/find-peak-element) | Peak finding |
| Find Minimum in Rotated | Medium | [LeetCode 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array) | Minimum in rotated |
| Koko Eating Bananas | Medium | [LeetCode 875](https://leetcode.com/problems/koko-eating-bananas) | Search on answer |
| Split Array Largest Sum | Hard | [LeetCode 410](https://leetcode.com/problems/split-array-largest-sum) | Advanced search on answer |

### Recommended Practice Order
1. Start with Binary Search for the basic template
2. Practice First Bad Version for boundary finding
3. Master Search in Rotated Array for modified search
4. Challenge with Koko Eating Bananas

## Related Topics

- [Searching](../12-searching/README.md) - Search algorithms
- [Arrays](../02-arrays/README.md) - Binary search foundation
- [Two Pointers Pattern](./01-two-pointers-pattern.md) - Related technique
- [Sorting](../11-sorting/README.md) - Prerequisites for binary search
