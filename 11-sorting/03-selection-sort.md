# Selection Sort

## Overview

Selection sort is a simple comparison-based sorting algorithm that works by repeatedly finding the minimum element from the unsorted portion and placing it at the beginning. Unlike bubble sort which swaps adjacent elements many times, selection sort makes exactly n-1 swaps, making it efficient when write operations are expensive.

The algorithm divides the array into two parts: a sorted portion (initially empty) and an unsorted portion (initially the entire array). In each iteration, it selects the smallest element from the unsorted portion and swaps it with the first unsorted element, growing the sorted portion by one.

Selection sort has O(n²) time complexity regardless of input, making it unsuitable for large datasets. However, it's useful when memory writes are costly (like flash memory) since it minimizes swaps. It's also easy to understand and implement, making it a good teaching tool.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) |
| Comparisons | n(n-1)/2 | n(n-1)/2 | n(n-1)/2 | - |
| Swaps | n-1 | n-1 | n-1 | - |

**Analysis:**
- Time is always O(n²) because we scan the remaining array for each element
- Unlike bubble/insertion sort, selection sort is NOT adaptive—sorted input doesn't help
- Space is O(1) as we only use a few variables
- Number of swaps is always exactly n-1, which is optimal among in-place sorts

## Key Concepts

### How Selection Sort Works

```
Initial: [5, 3, 8, 4, 2]

Pass 1: Find minimum in [5, 3, 8, 4, 2] → 2 at index 4
        Swap with first element: [2, 3, 8, 4, 5]
        Sorted: [2] | Unsorted: [3, 8, 4, 5]

Pass 2: Find minimum in [3, 8, 4, 5] → 3 at index 0 (of unsorted)
        Already in place: [2, 3, 8, 4, 5]
        Sorted: [2, 3] | Unsorted: [8, 4, 5]

Pass 3: Find minimum in [8, 4, 5] → 4 at index 1 (of unsorted)
        Swap: [2, 3, 4, 8, 5]
        Sorted: [2, 3, 4] | Unsorted: [8, 5]

Pass 4: Find minimum in [8, 5] → 5 at index 1 (of unsorted)
        Swap: [2, 3, 4, 5, 8]
        Sorted: [2, 3, 4, 5] | Unsorted: [8]

Done: [2, 3, 4, 5, 8]
```

### Stability

Selection sort is **NOT stable** in its standard form. When we swap elements, we may move an element past other equal elements:

```python
# Example showing instability
arr = [(1, 'a'), (1, 'b'), (0, 'c')]
# Sort by first element

# Find minimum: (0, 'c') at index 2
# Swap with index 0: [(0, 'c'), (1, 'b'), (1, 'a')]
# Note: (1, 'a') is now after (1, 'b'), order changed!
```

You can make selection sort stable by using insertion instead of swapping, but this increases write operations.

### Comparison with Bubble Sort

| Property | Selection Sort | Bubble Sort |
|----------|---------------|-------------|
| Comparisons | Always n(n-1)/2 | Best: n-1, Worst: n(n-1)/2 |
| Swaps | Always n-1 | Best: 0, Worst: n(n-1)/2 |
| Adaptive | No | Yes (with optimization) |
| Stable | No | Yes |

Selection sort is better when swaps are expensive; bubble sort is better for nearly-sorted data.

## Implementation

```python
from typing import List, TypeVar, Callable

T = TypeVar('T')


def selection_sort(arr: List[int]) -> List[int]:
    """
    Sort array using selection sort algorithm.

    Repeatedly find minimum element and place at beginning.
    Makes exactly n-1 swaps regardless of input.

    Args:
        arr: Array to sort (will be modified in place)

    Returns:
        The sorted array (same reference as input)

    Example:
        >>> selection_sort([5, 3, 8, 4, 2])
        [2, 3, 4, 5, 8]
    """
    n = len(arr)

    for i in range(n - 1):
        # Find minimum in unsorted portion
        min_idx = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j

        # Swap if minimum is not at current position
        if min_idx != i:
            arr[i], arr[min_idx] = arr[min_idx], arr[i]

    return arr


def selection_sort_max(arr: List[int]) -> List[int]:
    """
    Selection sort by finding maximum (for descending or educational purpose).

    Places largest element at end in each pass.

    Args:
        arr: Array to sort

    Returns:
        The sorted array (ascending)
    """
    n = len(arr)

    for i in range(n - 1, 0, -1):
        # Find maximum in unsorted portion
        max_idx = 0
        for j in range(1, i + 1):
            if arr[j] > arr[max_idx]:
                max_idx = j

        # Swap maximum to end of unsorted portion
        if max_idx != i:
            arr[i], arr[max_idx] = arr[max_idx], arr[i]

    return arr


def selection_sort_stable(arr: List[int]) -> List[int]:
    """
    Stable version of selection sort using insertion instead of swap.

    Instead of swapping, insert minimum at correct position.
    This preserves relative order of equal elements.

    Args:
        arr: Array to sort

    Returns:
        The sorted array (stable)

    Note: This does more writes than standard selection sort.
    """
    n = len(arr)

    for i in range(n - 1):
        # Find minimum in unsorted portion
        min_idx = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j

        # Shift elements and insert minimum
        min_val = arr[min_idx]
        while min_idx > i:
            arr[min_idx] = arr[min_idx - 1]
            min_idx -= 1
        arr[i] = min_val

    return arr


def selection_sort_with_key(arr: List[T], key: Callable[[T], any] = lambda x: x) -> List[T]:
    """
    Selection sort with custom key function.

    Args:
        arr: Array to sort
        key: Function to extract comparison key

    Returns:
        The sorted array

    Example:
        >>> selection_sort_with_key(['banana', 'apple', 'cherry'], key=len)
        ['apple', 'banana', 'cherry']
    """
    n = len(arr)

    for i in range(n - 1):
        min_idx = i
        for j in range(i + 1, n):
            if key(arr[j]) < key(arr[min_idx]):
                min_idx = j

        if min_idx != i:
            arr[i], arr[min_idx] = arr[min_idx], arr[i]

    return arr


def double_selection_sort(arr: List[int]) -> List[int]:
    """
    Optimized selection sort that finds both min and max each pass.

    Reduces passes by half, but still O(n²).

    Args:
        arr: Array to sort

    Returns:
        The sorted array
    """
    n = len(arr)
    left = 0
    right = n - 1

    while left < right:
        min_idx = left
        max_idx = left

        # Find both min and max in one scan
        for i in range(left, right + 1):
            if arr[i] < arr[min_idx]:
                min_idx = i
            if arr[i] > arr[max_idx]:
                max_idx = i

        # Swap minimum to left
        arr[left], arr[min_idx] = arr[min_idx], arr[left]

        # Adjust max_idx if it was at left
        if max_idx == left:
            max_idx = min_idx

        # Swap maximum to right
        arr[right], arr[max_idx] = arr[max_idx], arr[right]

        left += 1
        right -= 1

    return arr


def find_kth_smallest(arr: List[int], k: int) -> int:
    """
    Find kth smallest element using partial selection sort.

    Only performs k iterations of selection sort.
    Time: O(k*n) which is good for small k.

    Args:
        arr: Input array (will be partially modified)
        k: Position (1-indexed) of element to find

    Returns:
        The kth smallest element

    Example:
        >>> find_kth_smallest([3, 1, 4, 1, 5, 9, 2, 6], 3)
        2
    """
    arr = arr.copy()  # Don't modify original
    n = len(arr)

    for i in range(min(k, n)):
        min_idx = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j
        arr[i], arr[min_idx] = arr[min_idx], arr[i]

    return arr[k - 1]


def count_comparisons_and_swaps(arr: List[int]) -> dict:
    """
    Count operations performed by selection sort.

    Args:
        arr: Input array

    Returns:
        Dictionary with comparison and swap counts
    """
    arr = arr.copy()
    n = len(arr)
    comparisons = 0
    swaps = 0

    for i in range(n - 1):
        min_idx = i
        for j in range(i + 1, n):
            comparisons += 1
            if arr[j] < arr[min_idx]:
                min_idx = j

        if min_idx != i:
            arr[i], arr[min_idx] = arr[min_idx], arr[i]
            swaps += 1

    return {
        "comparisons": comparisons,
        "swaps": swaps,
        "theoretical_comparisons": n * (n - 1) // 2,
        "max_swaps": n - 1
    }


# Example usage
if __name__ == "__main__":
    # Basic selection sort
    arr1 = [64, 25, 12, 22, 11]
    print(f"Original: {arr1}")
    print(f"Sorted: {selection_sort(arr1.copy())}")

    # Stability demonstration
    print("\n=== Stability Demo ===")
    pairs = [(1, 'a'), (0, 'b'), (1, 'c'), (0, 'd')]
    print(f"Original: {pairs}")

    # Standard (unstable)
    unstable = pairs.copy()
    n = len(unstable)
    for i in range(n - 1):
        min_idx = i
        for j in range(i + 1, n):
            if unstable[j][0] < unstable[min_idx][0]:
                min_idx = j
        unstable[i], unstable[min_idx] = unstable[min_idx], unstable[i]
    print(f"Unstable sort: {unstable}")

    # Stable version
    stable = selection_sort_stable([(1, 'a'), (0, 'b'), (1, 'c'), (0, 'd')])
    print(f"Stable sort: {stable}")

    # Operation counts
    print("\n=== Operation Counts ===")
    test_cases = [
        [1, 2, 3, 4, 5],  # Sorted
        [5, 4, 3, 2, 1],  # Reverse
        [3, 1, 4, 1, 5]   # Random
    ]
    for arr in test_cases:
        stats = count_comparisons_and_swaps(arr)
        print(f"{arr}: {stats['comparisons']} comparisons, {stats['swaps']} swaps")

    # Find kth smallest
    print("\n=== Find Kth Smallest ===")
    arr2 = [7, 10, 4, 3, 20, 15]
    for k in [1, 3, 6]:
        print(f"{k}th smallest in {arr2}: {find_kth_smallest(arr2, k)}")
```

## Common Patterns

### Pattern 1: Partial Selection Sort for Kth Element
**When to use:** Need kth smallest/largest element.

**Approach:**
1. Run k iterations of selection sort
2. After k iterations, first k elements are sorted
3. Return element at position k-1

**Example problems:** Kth smallest element (for small k)

### Pattern 2: Minimize Writes
**When to use:** Writing to storage is expensive (flash memory, network).

**Approach:**
1. Selection sort makes minimum number of writes
2. Exactly n-1 swaps regardless of input
3. Compare with bubble sort's up to n(n-1)/2 swaps

**Example problems:** Sorting on embedded systems with limited write cycles

### Pattern 3: Find Multiple Extrema
**When to use:** Need several smallest/largest elements.

**Approach:**
1. Run partial selection sort
2. Or use double selection sort variant
3. Consider heap for better efficiency

**Example problems:** Top K elements (when k is small)

## Interview Tips

### Questions to Ask the Interviewer
- "Are writes to memory expensive in this context?"
- "Do I need a stable sort?"
- "What's the typical size of the input?"

### Common Mistakes to Avoid
- Assuming selection sort is adaptive (it's not)
- Claiming selection sort is stable (standard version is not)
- Using selection sort for large datasets
- Off-by-one errors in the loop bounds

### Optimization Opportunities
- Use double selection sort to halve the passes
- Stop early if only first k elements needed
- Consider heap-based selection for better complexity

### What Interviewers Look For
- Understanding of why selection sort uses fewer swaps
- Awareness that it's not adaptive or stable
- Ability to compare with other O(n²) sorts
- Clean implementation

## Corner Cases

- **Empty array:** Return empty array immediately
- **Single element:** Already sorted, no work needed
- **Already sorted:** Still O(n²) - selection sort is not adaptive
- **Reverse sorted:** Still O(n²), same number of comparisons
- **All equal:** n-1 comparisons, 0 swaps (no swap if min_idx == i)
- **Two elements:** One comparison, at most one swap

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Kth Largest Element | Medium | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array) | Partial selection possible |
| Sort an Array | Medium | [LeetCode 912](https://leetcode.com/problems/sort-an-array) | Selection sort TLEs |
| Third Maximum Number | Easy | [LeetCode 414](https://leetcode.com/problems/third-maximum-number) | Partial sort idea |
| Minimum Moves to Equal Array Elements II | Medium | [LeetCode 462](https://leetcode.com/problems/minimum-moves-to-equal-array-elements-ii) | Find median |
| Wiggle Sort | Medium | [LeetCode 280](https://leetcode.com/problems/wiggle-sort) | Rearrangement problem |

### Recommended Practice Order
1. Start with "Third Maximum" for partial selection concept
2. Move to "Kth Largest" and compare with heap solution
3. Study when partial selection is better than full sort

## Related Topics

- [Sorting Basics](./01-sorting-basics.md) - Fundamentals and stability
- [Bubble Sort](./02-bubble-sort.md) - Another O(n²) algorithm
- [Insertion Sort](./04-insertion-sort.md) - Adaptive O(n²) algorithm
- [Quick Select](./11-quick-select.md) - O(n) average for Kth element
