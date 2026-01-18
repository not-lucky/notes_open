# Quick Select

## Overview

Quick select is a selection algorithm that finds the kth smallest (or largest) element in an unordered array. It uses the same partitioning strategy as quick sort but only recurses into the partition containing the target element, achieving O(n) average time complexity instead of O(n log n).

The algorithm partitions the array around a pivot, then determines which partition contains the kth element based on the pivot's final position. Unlike quick sort which recurses into both partitions, quick select only recurses into the relevant partition, reducing the expected work by half each time.

Quick select is the algorithm behind NumPy's `partition` and `argpartition` functions and is commonly used to find medians, percentiles, and top-K elements efficiently. Understanding when to use quick select versus a full sort or a heap is an important interview skill.

## Time and Space Complexity

| Case | Time | Space | Notes |
|------|------|-------|-------|
| Best | O(n) | O(1) | Pivot always at k |
| Average | O(n) | O(log n) | Good pivot selection |
| Worst | O(n²) | O(n) | Bad pivot (sorted input) |

**Analysis:**
- Average case: T(n) = T(n/2) + O(n) = O(n) (each recursion does half work)
- Worst case: T(n) = T(n-1) + O(n) = O(n²) (pivot always at extreme)
- Randomized pivot makes worst case unlikely
- Median-of-medians guarantees O(n) worst case but with high constants

## Key Concepts

### Quick Select vs Quick Sort

| Aspect | Quick Sort | Quick Select |
|--------|------------|--------------|
| Goal | Sort entire array | Find kth element |
| Recursion | Both partitions | One partition |
| Time | O(n log n) | O(n) average |
| Output | Sorted array | Single element (+ partially sorted) |

### How Quick Select Works

```
Find 3rd smallest in [7, 4, 6, 3, 9, 1, 2]
k = 3 (0-indexed: k = 2)

Step 1: Partition around pivot (say, 2)
[1, 2, 6, 3, 9, 7, 4]
     ^
     pivot at index 1

Index 1 < k=2, so search right partition

Step 2: Partition [6, 3, 9, 7, 4] around pivot (say, 4)
[3, 4, 9, 7, 6]
    ^
    pivot at index 3 (in full array)

Index 3 > k=2, so search left partition

Step 3: Partition [3] - single element
Index 2 == k=2 ✓

Answer: 3 (the 3rd smallest element)
```

### Pivot Selection Strategies

| Strategy | Worst Case | Average | Practical |
|----------|------------|---------|-----------|
| First element | O(n²) | O(n) | Poor for sorted |
| Random element | O(n²) | O(n) | Good in practice |
| Median of 3 | O(n²) | O(n) | Better than random |
| Median of medians | O(n) | O(n) | High constants |

### Partial Ordering

After quick select finds kth element:
- Elements before k are all smaller (but unsorted)
- Elements after k are all larger (but unsorted)
- The kth element is in its final sorted position

```python
# After quickselect(arr, k=3)
# arr = [1, 2, 3, 7, 9, 6, 4]
#        ↑     ↑     ↑
#      < k   kth   > k
```

## Implementation

```python
from typing import List
import random


def quick_select(arr: List[int], k: int) -> int:
    """
    Find kth smallest element using quick select.

    Time: O(n) average, O(n²) worst
    Space: O(log n) average for recursion

    Args:
        arr: Input array (will be partially modified)
        k: Position to find (1-indexed, 1 = smallest)

    Returns:
        The kth smallest element

    Example:
        >>> quick_select([3, 2, 1, 5, 4], 2)
        2  # 2nd smallest
    """
    if k < 1 or k > len(arr):
        raise ValueError(f"k={k} out of range for array of size {len(arr)}")

    return _quick_select(arr, 0, len(arr) - 1, k - 1)


def _quick_select(arr: List[int], left: int, right: int, k: int) -> int:
    """
    Recursive quick select helper.

    Args:
        arr: Array to search
        left: Left bound (inclusive)
        right: Right bound (inclusive)
        k: Target index (0-indexed)

    Returns:
        Element at index k in sorted order
    """
    if left == right:
        return arr[left]

    # Random pivot for good average case
    pivot_idx = random.randint(left, right)
    pivot_idx = partition(arr, left, right, pivot_idx)

    if k == pivot_idx:
        return arr[k]
    elif k < pivot_idx:
        return _quick_select(arr, left, pivot_idx - 1, k)
    else:
        return _quick_select(arr, pivot_idx + 1, right, k)


def partition(arr: List[int], left: int, right: int, pivot_idx: int) -> int:
    """
    Partition array around pivot (Lomuto scheme).

    Moves pivot to end, partitions, moves pivot to final position.

    Args:
        arr: Array to partition
        left: Left bound
        right: Right bound
        pivot_idx: Initial pivot index

    Returns:
        Final position of pivot
    """
    pivot_val = arr[pivot_idx]

    # Move pivot to end
    arr[pivot_idx], arr[right] = arr[right], arr[pivot_idx]

    # Partition
    store_idx = left
    for i in range(left, right):
        if arr[i] < pivot_val:
            arr[store_idx], arr[i] = arr[i], arr[store_idx]
            store_idx += 1

    # Move pivot to final position
    arr[store_idx], arr[right] = arr[right], arr[store_idx]

    return store_idx


def quick_select_iterative(arr: List[int], k: int) -> int:
    """
    Iterative quick select (avoids recursion overhead).

    Args:
        arr: Input array
        k: Position to find (1-indexed)

    Returns:
        The kth smallest element
    """
    arr = arr.copy()
    k -= 1  # Convert to 0-indexed
    left, right = 0, len(arr) - 1

    while left < right:
        pivot_idx = random.randint(left, right)
        pivot_idx = partition(arr, left, right, pivot_idx)

        if k == pivot_idx:
            return arr[k]
        elif k < pivot_idx:
            right = pivot_idx - 1
        else:
            left = pivot_idx + 1

    return arr[left]


def quick_select_kth_largest(arr: List[int], k: int) -> int:
    """
    Find kth largest element.

    Args:
        arr: Input array
        k: Position from largest (1 = largest)

    Returns:
        The kth largest element

    Example:
        >>> quick_select_kth_largest([3, 2, 1, 5, 4], 2)
        4  # 2nd largest
    """
    n = len(arr)
    # kth largest = (n - k + 1)th smallest
    return quick_select(arr, n - k + 1)


def find_median(arr: List[int]) -> float:
    """
    Find median using quick select.

    Time: O(n) average

    Args:
        arr: Input array

    Returns:
        Median value
    """
    n = len(arr)
    arr = arr.copy()

    if n % 2 == 1:
        return quick_select(arr, n // 2 + 1)
    else:
        # For even length, average of two middle elements
        left = quick_select(arr, n // 2)
        right = quick_select(arr, n // 2 + 1)
        return (left + right) / 2


def top_k_smallest(arr: List[int], k: int) -> List[int]:
    """
    Find k smallest elements (not necessarily sorted).

    Uses quick select to partition, then takes left side.

    Time: O(n) average

    Args:
        arr: Input array
        k: Number of smallest elements to find

    Returns:
        List of k smallest elements (unsorted)
    """
    if k >= len(arr):
        return arr.copy()

    arr = arr.copy()
    _quick_select(arr, 0, len(arr) - 1, k - 1)

    # Elements before index k are the k smallest
    return arr[:k]


def top_k_largest(arr: List[int], k: int) -> List[int]:
    """
    Find k largest elements (not necessarily sorted).

    Args:
        arr: Input array
        k: Number of largest elements to find

    Returns:
        List of k largest elements (unsorted)
    """
    if k >= len(arr):
        return arr.copy()

    arr = arr.copy()
    n = len(arr)
    _quick_select(arr, 0, n - 1, n - k)

    # Elements from index n-k onward are the k largest
    return arr[n - k:]


def three_way_partition(arr: List[int], left: int, right: int,
                        pivot_val: int) -> tuple:
    """
    Three-way partition for handling duplicates.

    Partitions into: [< pivot | == pivot | > pivot]

    Returns:
        (lt, gt) where:
        - arr[left:lt] < pivot
        - arr[lt:gt+1] == pivot
        - arr[gt+1:right+1] > pivot
    """
    lt = left
    gt = right
    i = left

    while i <= gt:
        if arr[i] < pivot_val:
            arr[lt], arr[i] = arr[i], arr[lt]
            lt += 1
            i += 1
        elif arr[i] > pivot_val:
            arr[gt], arr[i] = arr[i], arr[gt]
            gt -= 1
        else:
            i += 1

    return lt, gt


def quick_select_three_way(arr: List[int], k: int) -> int:
    """
    Quick select with three-way partition for duplicates.

    More efficient when there are many duplicate elements.

    Args:
        arr: Input array
        k: Position to find (1-indexed)

    Returns:
        The kth smallest element
    """
    arr = arr.copy()
    k -= 1
    left, right = 0, len(arr) - 1

    while left < right:
        pivot_val = arr[random.randint(left, right)]
        lt, gt = three_way_partition(arr, left, right, pivot_val)

        if k < lt:
            right = lt - 1
        elif k > gt:
            left = gt + 1
        else:
            return arr[k]  # k is in the equal partition

    return arr[left]


# Example usage
if __name__ == "__main__":
    # Basic quick select
    arr1 = [7, 4, 6, 3, 9, 1, 2]
    print(f"Array: {arr1}")
    for k in range(1, len(arr1) + 1):
        print(f"  {k}th smallest: {quick_select(arr1.copy(), k)}")

    # Kth largest
    print("\n=== Kth Largest ===")
    arr2 = [3, 2, 1, 5, 6, 4]
    print(f"Array: {arr2}")
    print(f"2nd largest: {quick_select_kth_largest(arr2.copy(), 2)}")

    # Median
    print("\n=== Median ===")
    arr3 = [7, 4, 6, 3, 9, 1, 2]
    print(f"Median of {arr3}: {find_median(arr3)}")

    arr4 = [7, 4, 6, 3, 9, 1]
    print(f"Median of {arr4}: {find_median(arr4)}")

    # Top K
    print("\n=== Top K ===")
    arr5 = [3, 2, 1, 5, 6, 4]
    print(f"Array: {arr5}")
    print(f"Top 3 smallest: {top_k_smallest(arr5, 3)}")
    print(f"Top 3 largest: {top_k_largest(arr5, 3)}")

    # Three-way for duplicates
    print("\n=== Three-way Partition ===")
    arr6 = [5, 3, 5, 2, 5, 1, 5, 4]
    print(f"With duplicates: {arr6}")
    print(f"4th smallest: {quick_select_three_way(arr6, 4)}")
```

## Common Patterns

### Pattern 1: Kth Largest/Smallest Element
**When to use:** Need single element by rank without full sort.

**Approach:**
1. Use quick select with appropriate k
2. For kth largest, convert to (n-k+1)th smallest
3. O(n) average vs O(n log n) for full sort

**Example problems:** LeetCode 215 Kth Largest Element

### Pattern 2: Find Median
**When to use:** Find median without sorting.

**Approach:**
1. For odd n: quick select for (n+1)/2
2. For even n: average of n/2 and n/2+1
3. O(n) average time

**Example problems:** Find median, median of two sorted arrays

### Pattern 3: Top K Elements (Unsorted)
**When to use:** Need k smallest/largest elements but order doesn't matter.

**Approach:**
1. Quick select for kth position
2. All elements before/after are in correct partition
3. O(n) vs O(k log n) for heap or O(n log n) for sort

**Example problems:** Top K frequent, K closest points

## Interview Tips

### Questions to Ask the Interviewer
- "Do I need the elements sorted or just identified?"
- "Are there many duplicates?"
- "Is worst-case O(n) required?"

### Common Mistakes to Avoid
- Off-by-one errors (0-indexed vs 1-indexed k)
- Not using random pivot (causes O(n²) on sorted input)
- Forgetting to handle equal elements with three-way partition
- Modifying input when you shouldn't

### Optimization Opportunities
- Random pivot to avoid worst case
- Three-way partition for duplicates
- Iterative version to avoid stack overflow

### What Interviewers Look For
- Understanding of relationship to quick sort
- Correct time complexity analysis
- Awareness of worst case and how to avoid it
- Clean partition implementation

## Corner Cases

- **Empty array:** Handle error
- **k out of range:** Handle error
- **Single element:** Return immediately
- **k = 1 or k = n:** Works like finding min/max
- **All equal elements:** Three-way partition helps
- **Sorted input:** Random pivot prevents O(n²)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Kth Largest Element | Medium | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array) | Classic quick select |
| Top K Frequent Elements | Medium | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements) | Quick select on frequencies |
| K Closest Points to Origin | Medium | [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin) | Quick select by distance |
| Wiggle Sort II | Medium | [LeetCode 324](https://leetcode.com/problems/wiggle-sort-ii) | Find median + partition |
| Find Median from Data Stream | Hard | [LeetCode 295](https://leetcode.com/problems/find-median-from-data-stream) | Compare approaches |

### Recommended Practice Order
1. Start with "Kth Largest Element" for basic quick select
2. Solve "K Closest Points" for custom comparison
3. Study "Top K Frequent" for practical application
4. Challenge yourself with "Wiggle Sort II" which uses median

## Related Topics

- [Quick Sort](./06-quick-sort.md) - Same partition operation
- [Sorting Basics](./01-sorting-basics.md) - Comparison with full sort
- [Heaps](../09-heaps/README.md) - Alternative for top K
- [Two Heaps Pattern](../09-heaps/07-two-heaps-pattern.md) - For streaming median
