# Quick Sort

## Overview

Quick sort is a divide-and-conquer sorting algorithm that works by selecting a "pivot" element and partitioning the array so that elements smaller than the pivot come before it, and elements larger come after. The subarrays are then recursively sorted. Quick sort is one of the most efficient and widely used sorting algorithms in practice.

Quick sort's average-case time complexity is O(n log n), with excellent cache performance due to its in-place partitioning. This makes it faster than merge sort in practice for most inputs, despite having a worst-case of O(n²). Modern implementations use randomization or median-of-three pivot selection to avoid the worst case.

Quick sort is the algorithm behind many standard library sort functions (like C's qsort). Understanding pivot selection and partition schemes (Lomuto vs Hoare) is essential for technical interviews.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Partition | O(n) | O(n) | O(n) | O(1) |

**Analysis:**
- Best/Average: O(n log n) when pivot divides array roughly in half
- Worst: O(n²) when pivot is always min or max (already sorted + bad pivot)
- Space: O(log n) for recursion stack (O(n) in worst case)
- In-place partitioning uses O(1) extra space per level

## Key Concepts

### The Partition Operation

Partition rearranges elements around a pivot:
- Elements < pivot go to the left
- Elements > pivot go to the right
- Pivot is placed at its final sorted position

```
Before: [5, 3, 8, 4, 2, 7, 1, 6]  (pivot = 6)

After partition: [5, 3, 4, 2, 1, 6, 8, 7]
                  ^^^^^^^^^       ^^^^^
                  < 6              > 6
                         ^
                       pivot at final position
```

### Lomuto Partition Scheme

Simple and easy to understand, but slightly less efficient:

```python
def lomuto_partition(arr, low, high):
    pivot = arr[high]  # Pivot is last element
    i = low - 1        # Pointer for smaller elements

    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]

    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1
```

### Hoare Partition Scheme

More efficient (fewer swaps on average), but slightly more complex:

```python
def hoare_partition(arr, low, high):
    pivot = arr[(low + high) // 2]  # Pivot is middle element
    i = low - 1
    j = high + 1

    while True:
        i += 1
        while arr[i] < pivot:
            i += 1

        j -= 1
        while arr[j] > pivot:
            j -= 1

        if i >= j:
            return j

        arr[i], arr[j] = arr[j], arr[i]
```

### Pivot Selection Strategies

| Strategy | Description | Risk |
|----------|-------------|------|
| First/Last element | Simple | O(n²) on sorted input |
| Random element | Good average case | Randomization overhead |
| Median of three | First, middle, last | Handles sorted well |
| Median of medians | True median | O(n) overhead, guaranteed O(n log n) |

### Why Quick Sort is Fast

1. **In-place:** No extra array needed, good cache locality
2. **Few swaps:** Compared to bubble/insertion sort
3. **Branch prediction:** Simple comparisons with pivot
4. **Divide and conquer:** Parallelizable

## Implementation

```python
from typing import List
import random


def quick_sort(arr: List[int]) -> List[int]:
    """
    Sort array using quick sort algorithm.

    Uses Lomuto partition with random pivot for good average case.

    Args:
        arr: Array to sort (will be modified in place)

    Returns:
        The sorted array (same reference)

    Example:
        >>> quick_sort([5, 3, 8, 4, 2])
        [2, 3, 4, 5, 8]
    """
    def _quick_sort(low: int, high: int):
        if low < high:
            pivot_idx = partition_lomuto_random(arr, low, high)
            _quick_sort(low, pivot_idx - 1)
            _quick_sort(pivot_idx + 1, high)

    _quick_sort(0, len(arr) - 1)
    return arr


def partition_lomuto(arr: List[int], low: int, high: int) -> int:
    """
    Lomuto partition scheme.

    Pivot is last element. Elements <= pivot go left.

    Args:
        arr: Array to partition
        low: Starting index
        high: Ending index (inclusive)

    Returns:
        Final index of pivot
    """
    pivot = arr[high]
    i = low - 1  # Pointer for smaller elements

    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]

    # Place pivot after smaller elements
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1


def partition_lomuto_random(arr: List[int], low: int, high: int) -> int:
    """
    Lomuto partition with random pivot.

    Random pivot avoids O(n²) on sorted input.
    """
    pivot_idx = random.randint(low, high)
    arr[pivot_idx], arr[high] = arr[high], arr[pivot_idx]
    return partition_lomuto(arr, low, high)


def partition_hoare(arr: List[int], low: int, high: int) -> int:
    """
    Hoare partition scheme.

    More efficient - fewer swaps on average.
    Pivot is first element.

    Args:
        arr: Array to partition
        low: Starting index
        high: Ending index (inclusive)

    Returns:
        Partition index (not necessarily pivot's final position)
    """
    pivot = arr[low]
    i = low - 1
    j = high + 1

    while True:
        # Move i right until we find element >= pivot
        i += 1
        while arr[i] < pivot:
            i += 1

        # Move j left until we find element <= pivot
        j -= 1
        while arr[j] > pivot:
            j -= 1

        # If pointers crossed, return j
        if i >= j:
            return j

        # Swap elements
        arr[i], arr[j] = arr[j], arr[i]


def quick_sort_hoare(arr: List[int]) -> List[int]:
    """Quick sort using Hoare partition."""
    def _sort(low: int, high: int):
        if low < high:
            p = partition_hoare(arr, low, high)
            _sort(low, p)       # Note: includes p
            _sort(p + 1, high)

    _sort(0, len(arr) - 1)
    return arr


def partition_three_way(arr: List[int], low: int, high: int) -> tuple:
    """
    Three-way partition (Dutch National Flag).

    Handles duplicates efficiently by grouping equal elements.

    Returns:
        Tuple (lt, gt) where:
        - arr[low:lt] < pivot
        - arr[lt:gt+1] == pivot
        - arr[gt+1:high+1] > pivot
    """
    pivot = arr[low]
    lt = low      # arr[low:lt] < pivot
    gt = high     # arr[gt+1:high+1] > pivot
    i = low + 1   # Current element

    while i <= gt:
        if arr[i] < pivot:
            arr[lt], arr[i] = arr[i], arr[lt]
            lt += 1
            i += 1
        elif arr[i] > pivot:
            arr[i], arr[gt] = arr[gt], arr[i]
            gt -= 1
        else:
            i += 1

    return lt, gt


def quick_sort_three_way(arr: List[int]) -> List[int]:
    """
    Quick sort with three-way partition.

    Efficient for arrays with many duplicates.
    """
    def _sort(low: int, high: int):
        if low < high:
            lt, gt = partition_three_way(arr, low, high)
            _sort(low, lt - 1)
            _sort(gt + 1, high)

    _sort(0, len(arr) - 1)
    return arr


def quick_sort_iterative(arr: List[int]) -> List[int]:
    """
    Iterative quick sort using explicit stack.

    Avoids recursion overhead and stack overflow for large arrays.
    """
    stack = [(0, len(arr) - 1)]

    while stack:
        low, high = stack.pop()

        if low < high:
            pivot_idx = partition_lomuto_random(arr, low, high)

            # Push larger subarray first (tail recursion optimization)
            if pivot_idx - low < high - pivot_idx:
                stack.append((pivot_idx + 1, high))
                stack.append((low, pivot_idx - 1))
            else:
                stack.append((low, pivot_idx - 1))
                stack.append((pivot_idx + 1, high))

    return arr


def median_of_three(arr: List[int], low: int, high: int) -> int:
    """
    Find median of first, middle, and last elements.

    Good pivot selection that handles sorted arrays well.
    """
    mid = (low + high) // 2

    # Sort the three elements
    if arr[low] > arr[mid]:
        arr[low], arr[mid] = arr[mid], arr[low]
    if arr[low] > arr[high]:
        arr[low], arr[high] = arr[high], arr[low]
    if arr[mid] > arr[high]:
        arr[mid], arr[high] = arr[high], arr[mid]

    # Move median to high-1 for Lomuto partition
    arr[mid], arr[high - 1] = arr[high - 1], arr[mid]
    return arr[high - 1]


def quick_sort_median_of_three(arr: List[int]) -> List[int]:
    """Quick sort with median-of-three pivot selection."""
    def _sort(low: int, high: int):
        if high - low < 2:
            # Use insertion sort for tiny subarrays
            for i in range(low + 1, high + 1):
                key = arr[i]
                j = i - 1
                while j >= low and arr[j] > key:
                    arr[j + 1] = arr[j]
                    j -= 1
                arr[j + 1] = key
            return

        pivot = median_of_three(arr, low, high)
        i = low
        j = high - 1

        while True:
            i += 1
            while arr[i] < pivot:
                i += 1

            j -= 1
            while arr[j] > pivot:
                j -= 1

            if i >= j:
                break
            arr[i], arr[j] = arr[j], arr[i]

        # Restore pivot
        arr[i], arr[high - 1] = arr[high - 1], arr[i]

        _sort(low, i - 1)
        _sort(i + 1, high)

    if len(arr) > 1:
        _sort(0, len(arr) - 1)
    return arr


# Example usage
if __name__ == "__main__":
    # Basic quick sort
    arr1 = [10, 7, 8, 9, 1, 5]
    print(f"Original: {arr1}")
    print(f"Sorted: {quick_sort(arr1.copy())}")

    # Compare partition schemes
    print("\n=== Partition Schemes ===")
    arr2 = [4, 3, 5, 1, 2, 6]

    test_lomuto = arr2.copy()
    p1 = partition_lomuto(test_lomuto, 0, len(test_lomuto) - 1)
    print(f"Lomuto (pivot=6): {test_lomuto}, pivot at {p1}")

    test_hoare = arr2.copy()
    p2 = partition_hoare(test_hoare, 0, len(test_hoare) - 1)
    print(f"Hoare (pivot=4): {test_hoare}, partition at {p2}")

    # Three-way partition for duplicates
    print("\n=== Three-way Partition ===")
    arr3 = [4, 2, 4, 1, 4, 3, 4, 5, 4]
    print(f"With duplicates: {arr3}")
    print(f"Three-way sorted: {quick_sort_three_way(arr3.copy())}")

    # Iterative version
    print("\n=== Iterative Quick Sort ===")
    arr4 = [3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5]
    print(f"Iterative: {quick_sort_iterative(arr4.copy())}")

    # Worst case demonstration
    print("\n=== Worst Case Prevention ===")
    sorted_arr = list(range(20))
    print(f"Sorted input (bad for naive quick sort)")
    print(f"Random pivot: {quick_sort(sorted_arr.copy())}")
```

## Common Patterns

### Pattern 1: Dutch National Flag (Three-Way Partition)
**When to use:** Array has many duplicate elements.

**Approach:**
1. Partition into three regions: <pivot, ==pivot, >pivot
2. Only recurse on <pivot and >pivot regions
3. O(n) for arrays with few distinct elements

**Example problems:** Sort Colors, Sort array with many duplicates

### Pattern 2: Quick Select (Kth Element)
**When to use:** Find kth smallest/largest without full sort.

**Approach:**
1. Partition array
2. If pivot at position k, done
3. Otherwise, recurse only on relevant side
4. O(n) average time

**Example problems:** Kth Largest Element, Median of Two Sorted Arrays

### Pattern 3: Tail Recursion Optimization
**When to use:** Avoid stack overflow on large arrays.

**Approach:**
1. Use iterative version with explicit stack
2. Always push larger subarray first
3. Guarantees O(log n) stack space

**Example problems:** Any large-scale sorting

## Interview Tips

### Questions to Ask the Interviewer
- "Is the input likely to be nearly sorted?"
- "Are there many duplicate elements?"
- "Are there memory constraints?"

### Common Mistakes to Avoid
- Using first/last element as pivot (bad for sorted input)
- Infinite recursion with Hoare partition (wrong bounds)
- Not handling duplicates efficiently
- Off-by-one errors in partition bounds

### Optimization Opportunities
- Random pivot to avoid worst case
- Three-way partition for duplicates
- Insertion sort for small subarrays (n < 10)
- Iterative version to limit stack depth

### What Interviewers Look For
- Understanding of partition operation
- Knowledge of pivot selection strategies
- Awareness of worst-case scenarios
- Clean, correct implementation

## Corner Cases

- **Empty array:** Return immediately
- **Single element:** Already sorted
- **Two elements:** One comparison, at most one swap
- **Already sorted:** O(n²) with naive pivot, O(n log n) with random
- **All equal:** O(n²) with two-way partition, O(n) with three-way
- **Reverse sorted:** Same as already sorted

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sort an Array | Medium | [LeetCode 912](https://leetcode.com/problems/sort-an-array) | Standard quick sort |
| Sort Colors | Medium | [LeetCode 75](https://leetcode.com/problems/sort-colors) | Dutch National Flag |
| Kth Largest Element | Medium | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array) | Quick select |
| Wiggle Sort II | Medium | [LeetCode 324](https://leetcode.com/problems/wiggle-sort-ii) | Partition + rearrange |
| Top K Frequent Elements | Medium | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements) | Quick select on frequency |

### Recommended Practice Order
1. Start with "Sort Colors" to master three-way partition
2. Implement "Sort an Array" with quick sort
3. Solve "Kth Largest Element" using quick select
4. Study "Top K Frequent Elements" for practical application

## Related Topics

- [Sorting Basics](./01-sorting-basics.md) - Fundamentals and trade-offs
- [Merge Sort](./05-merge-sort.md) - Compare D&C approaches
- [Quick Select](./11-quick-select.md) - Selection using partition
- [Heap Sort](./07-heap-sort.md) - Another O(n log n) in-place sort
