# Insertion Sort

## Overview

Insertion sort is a simple comparison-based sorting algorithm that builds the final sorted array one element at a time. It works similarly to how you might sort a hand of playing cards: you pick up each card and insert it into its correct position among the cards you've already sorted.

The algorithm maintains a sorted portion at the beginning of the array. For each new element, it finds the correct position within the sorted portion and shifts elements to make room for insertion. This makes insertion sort highly efficient for small or nearly-sorted arrays.

Insertion sort is frequently used as a subroutine in more advanced algorithms (like Timsort and Introsort) because of its efficiency on small arrays and nearly-sorted data. It's also the algorithm of choice when sorting elements as they arrive (online sorting).

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
| Comparisons | n-1 | n²/4 | n(n-1)/2 | - |
| Shifts/Swaps | 0 | n²/4 | n(n-1)/2 | - |

**Analysis:**
- Best case O(n) occurs when array is already sorted (inner loop never runs)
- Average case O(n²) when elements are randomly ordered
- Worst case O(n²) when array is reverse sorted (every element shifts to start)
- Space is O(1) as we only use a few variables
- Number of shifts equals number of inversions in the input

## Key Concepts

### How Insertion Sort Works

```
Initial: [5, 3, 8, 4, 2]
Sorted portion starts with first element: [5]

Insert 3 into [5]:
  3 < 5, shift 5 right → [_, 5, 8, 4, 2]
  Insert 3 → [3, 5, 8, 4, 2]

Insert 8 into [3, 5]:
  8 > 5, no shift needed → [3, 5, 8, 4, 2]

Insert 4 into [3, 5, 8]:
  4 < 8, shift 8 → [3, 5, _, 8, 2]
  4 < 5, shift 5 → [3, _, 5, 8, 2]
  4 > 3, stop → [3, 4, 5, 8, 2]

Insert 2 into [3, 4, 5, 8]:
  2 < 8, shift 8 → [3, 4, 5, _, 8]
  2 < 5, shift 5 → [3, 4, _, 5, 8]
  2 < 4, shift 4 → [3, _, 4, 5, 8]
  2 < 3, shift 3 → [_, 3, 4, 5, 8]
  Insert 2 → [2, 3, 4, 5, 8]

Done: [2, 3, 4, 5, 8]
```

### Stability

Insertion sort is **stable**. Equal elements maintain their relative order because:
1. We only shift elements that are greater (not greater-or-equal) than the key
2. The key is inserted after any equal elements

```python
# When arr[j] > key, we shift
# When arr[j] == key, we stop (key goes after equal elements)
while j >= 0 and arr[j] > key:  # Note: > not >=
    arr[j + 1] = arr[j]
    j -= 1
```

### Adaptive Behavior

Insertion sort is **adaptive**: it runs faster on partially sorted input. Specifically:
- Time complexity is O(n + d) where d = number of inversions
- Already sorted: d = 0, time = O(n)
- Nearly sorted (few inversions): nearly O(n)
- Random: d ≈ n²/4, time = O(n²)

This makes insertion sort ideal for:
- Small arrays
- Arrays that are "almost sorted"
- Online sorting (sorting as elements arrive)

### When Insertion Sort is Best

1. **Small arrays (n < 10-20):** Overhead of advanced algorithms not worth it
2. **Nearly sorted arrays:** O(n + d) beats O(n log n) when d is small
3. **Online sorting:** Can sort as elements arrive
4. **As a subroutine:** Timsort uses insertion sort for small runs

## Implementation

```python
from typing import List, TypeVar, Callable

T = TypeVar('T')


def insertion_sort(arr: List[int]) -> List[int]:
    """
    Sort array using insertion sort algorithm.

    Build sorted portion by inserting each element at correct position.
    Efficient for small or nearly-sorted arrays.

    Args:
        arr: Array to sort (will be modified in place)

    Returns:
        The sorted array (same reference as input)

    Example:
        >>> insertion_sort([5, 3, 8, 4, 2])
        [2, 3, 4, 5, 8]
    """
    n = len(arr)

    for i in range(1, n):
        key = arr[i]  # Element to insert
        j = i - 1

        # Shift elements greater than key to the right
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1

        # Insert key at correct position
        arr[j + 1] = key

    return arr


def insertion_sort_binary_search(arr: List[int]) -> List[int]:
    """
    Insertion sort using binary search to find insertion point.

    Reduces comparisons from O(n) to O(log n) per element,
    but shifts still take O(n), so overall still O(n²).

    Args:
        arr: Array to sort

    Returns:
        The sorted array
    """
    import bisect

    n = len(arr)

    for i in range(1, n):
        key = arr[i]

        # Binary search for insertion point
        pos = bisect.bisect_left(arr, key, 0, i)

        # Shift elements to make room
        for j in range(i, pos, -1):
            arr[j] = arr[j - 1]

        arr[pos] = key

    return arr


def insertion_sort_recursive(arr: List[int], n: int = None) -> List[int]:
    """
    Recursive implementation of insertion sort.

    Not practical (O(n) stack space) but demonstrates recursive thinking.

    Args:
        arr: Array to sort
        n: Number of elements to consider

    Returns:
        The sorted array
    """
    if n is None:
        n = len(arr)

    # Base case
    if n <= 1:
        return arr

    # Sort first n-1 elements
    insertion_sort_recursive(arr, n - 1)

    # Insert nth element into sorted portion
    key = arr[n - 1]
    j = n - 2

    while j >= 0 and arr[j] > key:
        arr[j + 1] = arr[j]
        j -= 1

    arr[j + 1] = key

    return arr


def insertion_sort_with_key(arr: List[T], key: Callable[[T], any] = lambda x: x,
                            reverse: bool = False) -> List[T]:
    """
    Insertion sort with custom key function and reverse option.

    Args:
        arr: Array to sort
        key: Function to extract comparison key
        reverse: If True, sort in descending order

    Returns:
        The sorted array

    Example:
        >>> insertion_sort_with_key(['banana', 'apple', 'cherry'], key=len)
        ['apple', 'banana', 'cherry']
    """
    n = len(arr)

    for i in range(1, n):
        item = arr[i]
        item_key = key(item)
        j = i - 1

        # Comparison depends on reverse flag
        while j >= 0:
            if reverse:
                if key(arr[j]) >= item_key:
                    break
            else:
                if key(arr[j]) <= item_key:
                    break
            arr[j + 1] = arr[j]
            j -= 1

        arr[j + 1] = item

    return arr


def insertion_sort_range(arr: List[int], left: int, right: int) -> List[int]:
    """
    Sort a subarray using insertion sort.

    Used as subroutine in hybrid sorts like Timsort and Introsort.

    Args:
        arr: Array containing subarray to sort
        left: Starting index (inclusive)
        right: Ending index (inclusive)

    Returns:
        The array with subarray sorted
    """
    for i in range(left + 1, right + 1):
        key = arr[i]
        j = i - 1

        while j >= left and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1

        arr[j + 1] = key

    return arr


def insertion_sort_linked_list(head):
    """
    Insertion sort for linked list.

    Creates new sorted list by inserting each node at correct position.

    Args:
        head: Head of linked list

    Returns:
        Head of sorted linked list
    """
    # Definition assumed:
    # class ListNode:
    #     def __init__(self, val=0, next=None):
    #         self.val = val
    #         self.next = next

    dummy = type('ListNode', (), {'val': float('-inf'), 'next': None})()
    curr = head

    while curr:
        # Find position to insert
        prev = dummy
        while prev.next and prev.next.val < curr.val:
            prev = prev.next

        # Insert current node
        next_node = curr.next
        curr.next = prev.next
        prev.next = curr
        curr = next_node

    return dummy.next


def count_shifts(arr: List[int]) -> int:
    """
    Count the number of shifts insertion sort would make.

    This equals the number of inversions in the array.

    Args:
        arr: Input array

    Returns:
        Number of shifts
    """
    arr = arr.copy()
    n = len(arr)
    shifts = 0

    for i in range(1, n):
        key = arr[i]
        j = i - 1

        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
            shifts += 1

        arr[j + 1] = key

    return shifts


def is_nearly_sorted(arr: List[int], threshold: float = 0.1) -> bool:
    """
    Check if array is nearly sorted (good candidate for insertion sort).

    Args:
        arr: Input array
        threshold: Maximum inversions as fraction of n²/2

    Returns:
        True if array has few inversions
    """
    inversions = count_shifts(arr.copy())
    max_inversions = len(arr) * (len(arr) - 1) / 2
    return inversions <= max_inversions * threshold


# Example usage
if __name__ == "__main__":
    # Basic insertion sort
    arr1 = [5, 2, 4, 6, 1, 3]
    print(f"Original: {arr1}")
    print(f"Sorted: {insertion_sort(arr1.copy())}")

    # Adaptive behavior demonstration
    print("\n=== Adaptive Behavior ===")
    test_cases = [
        [1, 2, 3, 4, 5],     # Sorted
        [2, 1, 3, 4, 5],     # Almost sorted
        [5, 4, 3, 2, 1],     # Reverse sorted
        [3, 1, 4, 1, 5, 9]   # Random
    ]

    for arr in test_cases:
        shifts = count_shifts(arr.copy())
        print(f"{arr}: {shifts} shifts")

    # Sort with key
    print("\n=== Custom Key Sort ===")
    words = ["banana", "apple", "cherry", "date"]
    sorted_words = insertion_sort_with_key(words.copy(), key=len)
    print(f"By length: {sorted_words}")

    # Binary search optimization
    print("\n=== Binary Search Variant ===")
    arr2 = [5, 2, 4, 6, 1, 3]
    print(f"Binary search insert: {insertion_sort_binary_search(arr2.copy())}")

    # Nearly sorted check
    print("\n=== Nearly Sorted Detection ===")
    nearly = [1, 2, 4, 3, 5, 6]
    random = [6, 3, 1, 5, 2, 4]
    print(f"{nearly} nearly sorted: {is_nearly_sorted(nearly)}")
    print(f"{random} nearly sorted: {is_nearly_sorted(random)}")
```

## Common Patterns

### Pattern 1: Sort Small Subarrays
**When to use:** As optimization in merge sort, quick sort.

**Approach:**
1. When subarray size falls below threshold (10-20 elements)
2. Switch from recursive algorithm to insertion sort
3. Reduces overhead and leverages cache locality

**Example problems:** Hybrid sorting implementations

### Pattern 2: Online Sorting
**When to use:** Sort elements as they arrive.

**Approach:**
1. Maintain sorted array of received elements
2. Insert each new element at correct position
3. O(n) per insertion, but no need to wait for all elements

**Example problems:** Real-time data processing, streaming

### Pattern 3: Sort Nearly Sorted Data
**When to use:** Input is known to have few inversions.

**Approach:**
1. Detect if data is nearly sorted (few inversions)
2. Use insertion sort for O(n) instead of O(n log n)
3. Common after incremental updates to sorted data

**Example problems:** Re-sorting after small updates, leaderboards

## Interview Tips

### Questions to Ask the Interviewer
- "Is the input likely to be partially sorted?"
- "What's the typical size of the input?"
- "Is this for online or batch processing?"

### Common Mistakes to Avoid
- Using `>=` instead of `>` in comparison (breaks stability)
- Forgetting to save the key before shifting
- Off-by-one errors in loop bounds
- Using insertion sort for large random data

### Optimization Opportunities
- Use binary search to find insertion point (fewer comparisons)
- Use as subroutine in hybrid sorts for small arrays
- Detect nearly-sorted input and prefer insertion sort

### What Interviewers Look For
- Understanding of adaptive behavior
- Awareness of when insertion sort excels
- Clean, bug-free implementation
- Ability to analyze inversions

## Corner Cases

- **Empty array:** Return empty array immediately
- **Single element:** Already sorted, return as-is
- **Already sorted:** O(n) time, no shifts needed
- **Reverse sorted:** O(n²) time, maximum shifts
- **All equal:** O(n) time, no shifts (stable)
- **Two elements:** One comparison, at most one shift

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Insertion Sort List | Medium | [LeetCode 147](https://leetcode.com/problems/insertion-sort-list) | Linked list version |
| Sort an Array | Medium | [LeetCode 912](https://leetcode.com/problems/sort-an-array) | Insertion sort TLEs on random |
| Sort Nearly Sorted Array | Easy | [GeeksforGeeks](https://practice.geeksforgeeks.org/problems/nearly-sorted-algorithm/0) | K-sorted array |
| Count Inversions | Medium | [GeeksforGeeks](https://practice.geeksforgeeks.org/problems/inversion-of-array-1587115620/1) | Equals number of shifts |
| Merge Sorted Arrays | Easy | [LeetCode 88](https://leetcode.com/problems/merge-sorted-array) | Related insertion concept |

### Recommended Practice Order
1. Start with "Insertion Sort List" for linked list practice
2. Solve "Sort Nearly Sorted Array" to understand adaptive behavior
3. Study "Count Inversions" for the inversion-shift relationship

## Related Topics

- [Sorting Basics](./01-sorting-basics.md) - Fundamentals and stability
- [Bubble Sort](./02-bubble-sort.md) - Another simple O(n²) sort
- [Selection Sort](./03-selection-sort.md) - Comparison of O(n²) sorts
- [Merge Sort](./05-merge-sort.md) - Uses insertion sort for small subarrays in Timsort
