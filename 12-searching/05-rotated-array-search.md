# Rotated Array Search

## Overview

Searching in a rotated sorted array is a classic binary search variant where a sorted array has been rotated at some pivot point. For example, `[0,1,2,4,5,6,7]` might become `[4,5,6,7,0,1,2]` after rotation. The challenge is to maintain O(log n) search complexity despite the rotation breaking the global sorted order.

The key insight is that a rotated sorted array consists of two sorted subarrays. At any point during binary search, at least one half (left or right of mid) is guaranteed to be sorted. By identifying which half is sorted and whether the target lies within that sorted range, we can decide which half to search.

This problem appears frequently in technical interviews, particularly at FAANG companies, because it tests deep understanding of binary search invariants and the ability to handle edge cases. Variations include finding the minimum element, handling duplicates, and searching for a range.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Search (no duplicates) | O(1) | O(log n) | O(log n) | O(1) |
| Search (with duplicates) | O(1) | O(log n) | O(n) | O(1) |
| Find Minimum | O(1) | O(log n) | O(log n) | O(1) |
| Find Rotation Point | O(1) | O(log n) | O(log n) | O(1) |

**Analysis:**
- **No duplicates:** Standard O(log n) because we always eliminate half
- **With duplicates:** Worst case O(n) when many duplicates (e.g., [1,1,1,1,0,1,1])
- **Space O(1):** Only uses pointers, no extra data structures

## Key Concepts

### Identifying the Sorted Half
At any mid point in a rotated array, compare `arr[left]` with `arr[mid]`:
- If `arr[left] <= arr[mid]`: Left half [left, mid] is sorted
- Otherwise: Right half [mid, right] is sorted

This property holds because the rotation creates exactly one "break point" where elements decrease.

### Target Location Decision
Once you identify the sorted half:
1. Check if target is within the sorted half's range
2. If yes, search that half (eliminate the other)
3. If no, search the other half

For the sorted left half [left, mid]: target is there if `arr[left] <= target < arr[mid]`
For the sorted right half [mid, right]: target is there if `arr[mid] < target <= arr[right]`

### Handling Duplicates
When `arr[left] == arr[mid] == arr[right]`, we can't determine which half is sorted. The only safe option is to shrink both ends: `left++, right--`. This leads to O(n) worst case but O(log n) average.

### Finding the Minimum
The minimum element is at the rotation point. Binary search for the first element that is smaller than the last element, or use comparison with neighbors.

## Implementation

```python
from typing import List

def search_rotated(nums: List[int], target: int) -> int:
    """
    Search for target in a rotated sorted array (no duplicates).

    Args:
        nums: Rotated sorted array without duplicates
        target: Value to find

    Returns:
        Index of target if found, -1 otherwise

    Example:
        >>> search_rotated([4, 5, 6, 7, 0, 1, 2], 0)
        4
        >>> search_rotated([4, 5, 6, 7, 0, 1, 2], 3)
        -1
    """
    if not nums:
        return -1

    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return mid

        # Determine which half is sorted
        if nums[left] <= nums[mid]:
            # Left half is sorted
            if nums[left] <= target < nums[mid]:
                right = mid - 1  # Target in left half
            else:
                left = mid + 1  # Target in right half
        else:
            # Right half is sorted
            if nums[mid] < target <= nums[right]:
                left = mid + 1  # Target in right half
            else:
                right = mid - 1  # Target in left half

    return -1


def find_min_rotated(nums: List[int]) -> int:
    """
    Find the minimum element in a rotated sorted array.

    Args:
        nums: Rotated sorted array without duplicates

    Returns:
        The minimum element

    Example:
        >>> find_min_rotated([4, 5, 6, 7, 0, 1, 2])
        0
        >>> find_min_rotated([1, 2, 3, 4, 5])
        1
    """
    left, right = 0, len(nums) - 1

    # If not rotated, first element is minimum
    if nums[left] <= nums[right]:
        return nums[left]

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            # Minimum is in right half
            left = mid + 1
        else:
            # Minimum is at mid or left of mid
            right = mid

    return nums[left]


def find_rotation_index(nums: List[int]) -> int:
    """
    Find the index of the smallest element (rotation point).

    Returns:
        Index of the minimum element

    Example:
        >>> find_rotation_index([4, 5, 6, 7, 0, 1, 2])
        4
    """
    left, right = 0, len(nums) - 1

    if nums[left] <= nums[right]:
        return 0  # Not rotated

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            left = mid + 1
        else:
            right = mid

    return left
```

### Variations

```python
def search_rotated_with_duplicates(nums: List[int], target: int) -> bool:
    """
    Search in rotated sorted array that may contain duplicates.

    Returns True/False instead of index (LeetCode 81).

    Example:
        >>> search_rotated_with_duplicates([2, 5, 6, 0, 0, 1, 2], 0)
        True
        >>> search_rotated_with_duplicates([2, 5, 6, 0, 0, 1, 2], 3)
        False
    """
    if not nums:
        return False

    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return True

        # Handle duplicates: can't determine sorted half
        if nums[left] == nums[mid] == nums[right]:
            left += 1
            right -= 1
        elif nums[left] <= nums[mid]:
            # Left half is sorted
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        else:
            # Right half is sorted
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1

    return False


def find_min_with_duplicates(nums: List[int]) -> int:
    """
    Find minimum in rotated sorted array with duplicates.

    Example:
        >>> find_min_with_duplicates([2, 2, 2, 0, 1])
        0
    """
    left, right = 0, len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            left = mid + 1
        elif nums[mid] < nums[right]:
            right = mid
        else:
            # nums[mid] == nums[right], can't decide
            right -= 1

    return nums[left]


def search_with_rotation_index(nums: List[int], target: int) -> int:
    """
    Alternative approach: find rotation point first, then binary search.
    Two passes but sometimes clearer logic.
    """
    if not nums:
        return -1

    n = len(nums)
    rot = find_rotation_index(nums)

    # Standard binary search with rotation offset
    left, right = 0, n - 1

    while left <= right:
        mid = left + (right - left) // 2
        real_mid = (mid + rot) % n  # Map to actual index

        if nums[real_mid] == target:
            return real_mid
        elif nums[real_mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1
```

## Common Patterns

### Pattern 1: Direct Search in Rotated Array
**When to use:** Need to find a specific element in rotated sorted array

**Approach:**
1. Compare arr[left] with arr[mid] to find sorted half
2. Check if target is in the sorted half's range
3. Narrow search to appropriate half

**Example problems:** Search in Rotated Sorted Array I and II

### Pattern 2: Find Minimum/Maximum
**When to use:** Find the rotation point or extreme value

**Approach:**
1. Compare arr[mid] with arr[right]
2. If arr[mid] > arr[right], min is in right half
3. Otherwise, min is at mid or left

**Example problems:** Find Minimum in Rotated Sorted Array I and II

### Pattern 3: Two-Pass with Rotation Index
**When to use:** Multiple searches in same rotated array, or clearer logic needed

**Approach:**
1. First binary search to find rotation index
2. Apply offset to indices in subsequent searches
3. Use modular arithmetic for wraparound

**Example problems:** Complex queries on rotated arrays

## Interview Tips

### Questions to Ask the Interviewer
- Are there duplicate elements in the array?
- Is the array guaranteed to be rotated (could it be sorted)?
- What should I return if the element isn't found?
- What's the rotation direction (left or right)?

### Common Mistakes to Avoid
- **Wrong comparison operator:** Using `<` vs `<=` in range checks
- **Forgetting not-rotated case:** Array might not be rotated at all
- **Edge cases with two elements:** Both could be in "sorted half"
- **Duplicates breaking logic:** Must handle `arr[left] == arr[mid]` case

### Optimization Opportunities
- If searching multiple times, find rotation index once
- For duplicates, worst case is unavoidable but average is still O(log n)
- Consider the two-pass approach for clarity in interviews

### What Interviewers Look For
- Understanding of why standard binary search fails
- Ability to identify which half is sorted
- Correct handling of boundary conditions
- Clean, bug-free implementation under pressure

## Corner Cases

- **Not rotated:** Array is already sorted (rotation = 0)
- **Single element:** Check if it equals target
- **Two elements:** Both halves have one element
- **All same elements:** With duplicates, worst case O(n)
- **Target at boundaries:** First or last element
- **Target at rotation point:** The minimum or maximum element
- **Full rotation:** Rotated n times, back to original

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Search in Rotated Sorted Array | Medium | [LeetCode 33](https://leetcode.com/problems/search-in-rotated-sorted-array) | No duplicates |
| Search in Rotated Sorted Array II | Medium | [LeetCode 81](https://leetcode.com/problems/search-in-rotated-sorted-array-ii) | With duplicates |
| Find Minimum in Rotated Sorted Array | Medium | [LeetCode 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array) | Find rotation point |
| Find Minimum in Rotated Sorted Array II | Hard | [LeetCode 154](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii) | With duplicates |
| Find Rotation Count | - | - | Count = rotation index |
| Search in Nearly Sorted Array | Medium | [GFG](https://www.geeksforgeeks.org/search-almost-sorted-array) | Elements off by ±1 |

### Recommended Practice Order
1. Start with LeetCode 33 (classic, no duplicates)
2. Do LeetCode 153 (find minimum, simpler logic)
3. Practice LeetCode 81 (handle duplicates)
4. Challenge with LeetCode 154 (minimum with duplicates)

## Related Topics

- [Binary Search](./02-binary-search.md) - Foundation algorithm
- [Binary Search Variants](./03-binary-search-variants.md) - Related techniques
- [Array Basics](../02-arrays/01-array-basics.md) - Array fundamentals
- [Sorting Algorithms](../11-sorting/README.md) - Understanding sorted properties
