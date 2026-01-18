# Merge Sort

## Overview

Merge sort is a divide-and-conquer algorithm that consistently achieves O(n log n) time complexity. It works by recursively dividing the array into halves, sorting each half, and then merging the sorted halves back together. The key insight is that merging two sorted arrays into one sorted array is an O(n) operation.

Merge sort is particularly valuable because it's **stable** (preserves relative order of equal elements) and guarantees O(n log n) time in all cases—best, average, and worst. This predictability makes it suitable for applications where consistent performance is critical.

The main trade-off is that standard merge sort requires O(n) additional space for the merge operation. However, it's the algorithm of choice for external sorting (data too large for memory), linked list sorting (where space isn't an issue), and any application requiring stability.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| In-place Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(1) |

**Analysis:**
- Time is always O(n log n): we make log n levels of recursion, each level doing O(n) work
- Standard implementation uses O(n) auxiliary space for merging
- Recursion uses O(log n) stack space
- In-place merge sort exists but is complex and slower in practice

## Key Concepts

### Divide and Conquer Strategy

```
merge_sort([5, 3, 8, 4, 2, 7, 1, 6])

              [5,3,8,4,2,7,1,6]
                    split
         [5,3,8,4]        [2,7,1,6]
            split            split
       [5,3]  [8,4]     [2,7]  [1,6]
        split  split     split  split
       [5][3] [8][4]    [2][7] [1][6]
        merge  merge     merge  merge
       [3,5]  [4,8]     [2,7]  [1,6]
           merge            merge
         [3,4,5,8]        [1,2,6,7]
                 merge
           [1,2,3,4,5,6,7,8]
```

### The Merge Operation

The core of merge sort is the merge function that combines two sorted arrays:

```python
def merge(left, right):
    result = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    # Append remaining elements
    result.extend(left[i:])
    result.extend(right[j:])

    return result
```

The merge is O(n) because each comparison adds one element to the result.

### Stability

Merge sort is stable when we use `<=` (not `<`) in the merge comparison:

```python
if left[i] <= right[j]:  # Use <= for stability
    result.append(left[i])
```

This ensures that when elements are equal, the one from the left array (earlier in original array) comes first.

### Why O(n log n)?

```
Level 0: 1 merge of n elements = O(n)
Level 1: 2 merges of n/2 elements = O(n)
Level 2: 4 merges of n/4 elements = O(n)
...
Level k: 2^k merges of n/2^k elements = O(n)

Total levels: log₂(n)
Total work: O(n log n)
```

## Implementation

```python
from typing import List, TypeVar, Callable

T = TypeVar('T')


def merge_sort(arr: List[int]) -> List[int]:
    """
    Sort array using merge sort algorithm.

    Divide array in half, recursively sort each half,
    then merge sorted halves.

    Args:
        arr: Array to sort (will not be modified)

    Returns:
        New sorted array

    Example:
        >>> merge_sort([5, 3, 8, 4, 2])
        [2, 3, 4, 5, 8]
    """
    # Base case
    if len(arr) <= 1:
        return arr

    # Divide
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])

    # Conquer (merge)
    return merge(left, right)


def merge(left: List[int], right: List[int]) -> List[int]:
    """
    Merge two sorted arrays into one sorted array.

    Args:
        left: First sorted array
        right: Second sorted array

    Returns:
        Merged sorted array
    """
    result = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:  # <= for stability
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    # Append remaining elements
    result.extend(left[i:])
    result.extend(right[j:])

    return result


def merge_sort_in_place(arr: List[int], left: int = 0, right: int = None) -> List[int]:
    """
    In-place merge sort using auxiliary array.

    Modifies original array and uses temporary array for merging.
    More memory-efficient than creating new arrays at each level.

    Args:
        arr: Array to sort (will be modified)
        left: Starting index
        right: Ending index (exclusive)

    Returns:
        The sorted array (same reference)
    """
    if right is None:
        right = len(arr)

    if right - left <= 1:
        return arr

    mid = (left + right) // 2
    merge_sort_in_place(arr, left, mid)
    merge_sort_in_place(arr, mid, right)
    merge_in_place(arr, left, mid, right)

    return arr


def merge_in_place(arr: List[int], left: int, mid: int, right: int) -> None:
    """
    Merge two sorted subarrays in place.

    Args:
        arr: Array containing subarrays
        left: Start of first subarray
        mid: End of first subarray / start of second
        right: End of second subarray
    """
    # Create temporary arrays
    left_arr = arr[left:mid]
    right_arr = arr[mid:right]

    i = j = 0
    k = left

    while i < len(left_arr) and j < len(right_arr):
        if left_arr[i] <= right_arr[j]:
            arr[k] = left_arr[i]
            i += 1
        else:
            arr[k] = right_arr[j]
            j += 1
        k += 1

    while i < len(left_arr):
        arr[k] = left_arr[i]
        i += 1
        k += 1

    while j < len(right_arr):
        arr[k] = right_arr[j]
        j += 1
        k += 1


def merge_sort_bottom_up(arr: List[int]) -> List[int]:
    """
    Iterative (bottom-up) merge sort.

    Avoids recursion overhead. Starts with subarrays of size 1,
    doubles size each pass until array is sorted.

    Args:
        arr: Array to sort

    Returns:
        Sorted array

    Example:
        >>> merge_sort_bottom_up([5, 3, 8, 4, 2])
        [2, 3, 4, 5, 8]
    """
    arr = arr.copy()
    n = len(arr)

    # Start with subarrays of size 1, double each iteration
    size = 1
    while size < n:
        # Merge subarrays of current size
        for left in range(0, n, 2 * size):
            mid = min(left + size, n)
            right = min(left + 2 * size, n)

            if mid < right:
                merge_in_place(arr, left, mid, right)

        size *= 2

    return arr


def merge_sort_with_key(arr: List[T], key: Callable[[T], any] = lambda x: x,
                        reverse: bool = False) -> List[T]:
    """
    Merge sort with custom key function.

    Args:
        arr: Array to sort
        key: Function to extract comparison key
        reverse: Sort in descending order if True

    Returns:
        Sorted array

    Example:
        >>> merge_sort_with_key(['banana', 'apple', 'cherry'], key=len)
        ['apple', 'banana', 'cherry']
    """
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    left = merge_sort_with_key(arr[:mid], key, reverse)
    right = merge_sort_with_key(arr[mid:], key, reverse)

    return merge_with_key(left, right, key, reverse)


def merge_with_key(left: List[T], right: List[T],
                   key: Callable[[T], any], reverse: bool) -> List[T]:
    """Merge with custom key function."""
    result = []
    i = j = 0

    while i < len(left) and j < len(right):
        left_key = key(left[i])
        right_key = key(right[j])

        if reverse:
            take_left = left_key >= right_key
        else:
            take_left = left_key <= right_key

        if take_left:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    result.extend(left[i:])
    result.extend(right[j:])

    return result


def merge_k_sorted_arrays(arrays: List[List[int]]) -> List[int]:
    """
    Merge k sorted arrays using divide and conquer.

    Time: O(n log k) where n is total elements
    Better than iterative merge: O(nk)

    Args:
        arrays: List of sorted arrays

    Returns:
        Single sorted array with all elements
    """
    if not arrays:
        return []

    if len(arrays) == 1:
        return arrays[0]

    mid = len(arrays) // 2
    left = merge_k_sorted_arrays(arrays[:mid])
    right = merge_k_sorted_arrays(arrays[mid:])

    return merge(left, right)


def natural_merge_sort(arr: List[int]) -> List[int]:
    """
    Natural merge sort - exploits existing sorted runs.

    Adaptive: O(n) for already sorted input.
    Similar to Timsort's approach.

    Args:
        arr: Array to sort

    Returns:
        Sorted array
    """
    if len(arr) <= 1:
        return arr

    arr = arr.copy()
    n = len(arr)

    while True:
        # Find and merge natural runs
        runs = []
        i = 0

        while i < n:
            run_start = i
            i += 1
            # Extend run as long as elements are non-decreasing
            while i < n and arr[i] >= arr[i - 1]:
                i += 1
            runs.append((run_start, i))

        # If only one run, array is sorted
        if len(runs) == 1:
            break

        # Merge adjacent runs
        i = 0
        while i < len(runs) - 1:
            left_start, left_end = runs[i]
            right_start, right_end = runs[i + 1]
            merge_in_place(arr, left_start, left_end, right_end)
            i += 2

    return arr


# Example usage
if __name__ == "__main__":
    # Basic merge sort
    arr1 = [38, 27, 43, 3, 9, 82, 10]
    print(f"Original: {arr1}")
    print(f"Sorted: {merge_sort(arr1)}")

    # Stability demonstration
    print("\n=== Stability Demo ===")
    pairs = [(1, 'a'), (2, 'b'), (1, 'c'), (2, 'd')]
    sorted_pairs = merge_sort_with_key(pairs, key=lambda x: x[0])
    print(f"Original: {pairs}")
    print(f"Stable sorted: {sorted_pairs}")

    # Bottom-up vs recursive
    print("\n=== Bottom-up Merge Sort ===")
    arr2 = [5, 2, 4, 6, 1, 3]
    print(f"Bottom-up: {merge_sort_bottom_up(arr2)}")

    # Merge k sorted arrays
    print("\n=== Merge K Sorted Arrays ===")
    arrays = [[1, 4, 7], [2, 5, 8], [3, 6, 9]]
    print(f"Arrays: {arrays}")
    print(f"Merged: {merge_k_sorted_arrays(arrays)}")

    # Natural merge sort
    print("\n=== Natural Merge Sort ===")
    nearly_sorted = [1, 2, 3, 7, 6, 5, 4, 8, 9, 10]
    print(f"Nearly sorted: {nearly_sorted}")
    print(f"Result: {natural_merge_sort(nearly_sorted)}")
```

## Common Patterns

### Pattern 1: Merge K Sorted Lists
**When to use:** Combining multiple sorted sequences.

**Approach:**
1. Use divide and conquer on the lists themselves
2. Or use min-heap for O(n log k) solution
3. Merge pairs of lists, reducing count by half each round

**Example problems:** Merge K Sorted Lists, External Sort

### Pattern 2: Count Inversions
**When to use:** Measure "unsortedness" of array.

**Approach:**
1. During merge, count inversions
2. When taking from right array, add remaining left count
3. Total inversions = work done by merge sort

**Example problems:** Count Inversions, Count of Smaller Numbers After Self

### Pattern 3: External Sorting
**When to use:** Data too large for memory.

**Approach:**
1. Divide data into chunks that fit in memory
2. Sort each chunk, write to disk
3. Merge sorted chunks using merge operation
4. Sequential access = efficient disk I/O

**Example problems:** Sort 100GB file with 1GB memory

## Interview Tips

### Questions to Ask the Interviewer
- "Can I use O(n) extra space?"
- "Is the input a linked list or array?"
- "Is stability required?"

### Common Mistakes to Avoid
- Using `<` instead of `<=` in merge (breaks stability)
- Forgetting base case (len <= 1)
- Creating too many intermediate arrays
- Not handling empty subarrays in merge

### Optimization Opportunities
- Use insertion sort for small subarrays (n < 10)
- Reuse temporary array instead of creating new ones
- Use bottom-up for iterative version (no recursion overhead)
- Natural merge sort for partially sorted data

### What Interviewers Look For
- Understanding of divide and conquer
- Clean merge implementation
- Awareness of stability
- Knowledge of space complexity

## Corner Cases

- **Empty array:** Return empty array
- **Single element:** Return as-is (already sorted)
- **Two elements:** One comparison, one merge
- **Already sorted:** Same time complexity, but natural merge sort is O(n)
- **All equal:** Stable sort preserves order
- **Large arrays:** Recursion depth is O(log n), usually fine

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sort an Array | Medium | [LeetCode 912](https://leetcode.com/problems/sort-an-array) | Standard merge sort |
| Merge Sorted Array | Easy | [LeetCode 88](https://leetcode.com/problems/merge-sorted-array) | Core merge operation |
| Sort List | Medium | [LeetCode 148](https://leetcode.com/problems/sort-list) | Linked list merge sort |
| Merge K Sorted Lists | Hard | [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists) | D&C or heap |
| Count of Smaller Numbers After Self | Hard | [LeetCode 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self) | Modified merge sort |

### Recommended Practice Order
1. Start with "Merge Sorted Array" for merge fundamentals
2. Implement "Sort an Array" with merge sort
3. Solve "Sort List" for linked list variation
4. Challenge yourself with "Count of Smaller Numbers"

## Related Topics

- [Sorting Basics](./01-sorting-basics.md) - Stability and fundamentals
- [Quick Sort](./06-quick-sort.md) - Compare D&C approaches
- [Heap Sort](./07-heap-sort.md) - Another O(n log n) sort
- [Counting Sort](./08-counting-sort.md) - Linear time alternative
