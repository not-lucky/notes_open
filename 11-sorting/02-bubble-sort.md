# Bubble Sort

## Overview

Bubble sort is the simplest comparison-based sorting algorithm. It works by repeatedly stepping through the array, comparing adjacent elements, and swapping them if they are in the wrong order. The algorithm gets its name because smaller elements "bubble" to the top (beginning) of the array with each pass.

While bubble sort has O(n²) time complexity and is not suitable for large datasets, it has educational value and some practical uses. It's easy to understand and implement, making it a good introduction to sorting algorithms. It can also be optimized to detect already-sorted arrays in O(n) time.

Bubble sort is often used as an interview question to test basic algorithm understanding and to discuss optimization opportunities. Being able to explain why bubble sort is inefficient and how to improve it demonstrates solid fundamentals.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
| Bubble Sort (unoptimized) | O(n²) | O(n²) | O(n²) | O(1) |

**Analysis:**
- Best case O(n) occurs when array is already sorted (with early termination optimization)
- Average and worst case O(n²) because we make n passes, each comparing up to n elements
- Space is O(1) because we only use a few variables for swapping
- Number of swaps can be as high as O(n²) in worst case (reverse sorted)

## Key Concepts

### How Bubble Sort Works

Each pass through the array moves the largest unsorted element to its final position:

```
Initial: [5, 3, 8, 4, 2]

Pass 1: Compare and swap adjacent pairs
[5, 3, 8, 4, 2] → [3, 5, 8, 4, 2] (swap 5,3)
[3, 5, 8, 4, 2] → [3, 5, 8, 4, 2] (5<8, no swap)
[3, 5, 8, 4, 2] → [3, 5, 4, 8, 2] (swap 8,4)
[3, 5, 4, 8, 2] → [3, 5, 4, 2, 8] (swap 8,2)
After Pass 1: [3, 5, 4, 2, 8] (8 is in place)

Pass 2:
[3, 5, 4, 2, 8] → [3, 5, 4, 2, 8] (3<5, no swap)
[3, 5, 4, 2, 8] → [3, 4, 5, 2, 8] (swap 5,4)
[3, 4, 5, 2, 8] → [3, 4, 2, 5, 8] (swap 5,2)
After Pass 2: [3, 4, 2, 5, 8] (5 is in place)

... continue until sorted
```

### Early Termination Optimization

If no swaps occur during a pass, the array is sorted and we can stop early:

```python
def bubble_sort_optimized(arr):
    n = len(arr)
    for i in range(n):
        swapped = False
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:  # No swaps = already sorted
            break
    return arr
```

### Stability

Bubble sort is **stable** because it only swaps adjacent elements when `arr[j] > arr[j+1]`. Equal elements are never swapped, preserving their relative order.

### Adaptive Behavior

Bubble sort is **adaptive**: it runs in O(n) time on already-sorted input when optimized with early termination. Each pass confirms the array is sorted if no swaps occur.

## Implementation

```python
from typing import List


def bubble_sort(arr: List[int]) -> List[int]:
    """
    Sort array using bubble sort algorithm.

    Repeatedly swap adjacent elements if they are in wrong order.
    After each pass, the largest unsorted element reaches its final position.

    Args:
        arr: Array to sort (will be modified in place)

    Returns:
        The sorted array (same reference as input)

    Example:
        >>> bubble_sort([5, 3, 8, 4, 2])
        [2, 3, 4, 5, 8]
    """
    n = len(arr)

    # Outer loop: number of passes
    for i in range(n):
        # Inner loop: compare adjacent elements
        # After i passes, last i elements are sorted
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                # Swap elements
                arr[j], arr[j + 1] = arr[j + 1], arr[j]

    return arr


def bubble_sort_optimized(arr: List[int]) -> List[int]:
    """
    Optimized bubble sort with early termination.

    If no swaps occur during a pass, the array is sorted.
    This makes best case O(n) for already-sorted arrays.

    Args:
        arr: Array to sort (will be modified in place)

    Returns:
        The sorted array

    Example:
        >>> bubble_sort_optimized([1, 2, 3, 4, 5])
        [1, 2, 3, 4, 5]  # Only one pass needed
    """
    n = len(arr)

    for i in range(n):
        swapped = False

        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True

        # If no swaps occurred, array is sorted
        if not swapped:
            break

    return arr


def bubble_sort_with_boundary(arr: List[int]) -> List[int]:
    """
    Further optimized bubble sort tracking last swap position.

    Instead of always reducing the range by 1, we track where
    the last swap occurred. Everything after that is sorted.

    Args:
        arr: Array to sort (will be modified in place)

    Returns:
        The sorted array

    Example:
        >>> bubble_sort_with_boundary([3, 2, 1, 4, 5, 6])
        [1, 2, 3, 4, 5, 6]  # Only compares up to index 2
    """
    n = len(arr)

    while n > 1:
        new_n = 0  # Track position of last swap

        for i in range(1, n):
            if arr[i - 1] > arr[i]:
                arr[i - 1], arr[i] = arr[i], arr[i - 1]
                new_n = i  # Update last swap position

        n = new_n  # Next pass only needs to go this far

    return arr


def bubble_sort_recursive(arr: List[int], n: int = None) -> List[int]:
    """
    Recursive implementation of bubble sort.

    Not practical (uses O(n) stack space) but demonstrates
    recursive thinking.

    Args:
        arr: Array to sort
        n: Current size of unsorted portion

    Returns:
        The sorted array
    """
    if n is None:
        n = len(arr)

    # Base case: array of size 1 is sorted
    if n <= 1:
        return arr

    # One pass of bubble sort
    for i in range(n - 1):
        if arr[i] > arr[i + 1]:
            arr[i], arr[i + 1] = arr[i + 1], arr[i]

    # Recursive call for remaining n-1 elements
    return bubble_sort_recursive(arr, n - 1)


def cocktail_shaker_sort(arr: List[int]) -> List[int]:
    """
    Bidirectional bubble sort (cocktail shaker sort).

    Alternates between bubbling up and bubbling down.
    Can be faster when small elements are at the end.

    Args:
        arr: Array to sort

    Returns:
        The sorted array
    """
    n = len(arr)
    start = 0
    end = n - 1
    swapped = True

    while swapped:
        swapped = False

        # Forward pass (like regular bubble sort)
        for i in range(start, end):
            if arr[i] > arr[i + 1]:
                arr[i], arr[i + 1] = arr[i + 1], arr[i]
                swapped = True

        if not swapped:
            break

        end -= 1
        swapped = False

        # Backward pass
        for i in range(end - 1, start - 1, -1):
            if arr[i] > arr[i + 1]:
                arr[i], arr[i + 1] = arr[i + 1], arr[i]
                swapped = True

        start += 1

    return arr


def count_swaps(arr: List[int]) -> int:
    """
    Count the number of swaps bubble sort would make.

    This equals the number of inversions in the array.

    Args:
        arr: Input array (will be modified)

    Returns:
        Number of swaps performed
    """
    arr = arr.copy()  # Don't modify original
    n = len(arr)
    swaps = 0

    for i in range(n):
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swaps += 1

    return swaps


# Example usage
if __name__ == "__main__":
    # Basic bubble sort
    arr1 = [64, 34, 25, 12, 22, 11, 90]
    print(f"Original: {arr1}")
    print(f"Sorted: {bubble_sort(arr1.copy())}")

    # Optimized version on sorted array
    arr2 = [1, 2, 3, 4, 5]
    print(f"\nAlready sorted: {arr2}")
    print(f"After optimized sort: {bubble_sort_optimized(arr2.copy())}")

    # Count swaps
    arr3 = [5, 4, 3, 2, 1]
    print(f"\nReverse sorted: {arr3}")
    print(f"Swaps needed: {count_swaps(arr3)}")  # Should be 10

    # Cocktail shaker sort
    arr4 = [5, 1, 4, 2, 8, 0, 2]
    print(f"\nCocktail shaker sort: {cocktail_shaker_sort(arr4.copy())}")
```

## Common Patterns

### Pattern 1: Early Termination Check
**When to use:** When input might already be sorted.

**Approach:**
1. Track if any swaps occurred in current pass
2. If no swaps, array is sorted—return early
3. Reduces best case from O(n²) to O(n)

**Example problems:** Sorting nearly-sorted data

### Pattern 2: Count Inversions via Swaps
**When to use:** Need to measure "unsortedness."

**Approach:**
1. Run bubble sort and count swaps
2. Number of swaps = number of inversions
3. Alternative: use merge sort for O(n log n)

**Example problems:** Minimum swaps to sort, inversion count

### Pattern 3: Adjacent Swaps Only
**When to use:** Can only swap adjacent elements.

**Approach:**
1. Bubble sort is optimal when only adjacent swaps allowed
2. Minimum swaps = inversion count
3. Sometimes appears in puzzle problems

**Example problems:** Minimum adjacent swaps to reach target

## Interview Tips

### Questions to Ask the Interviewer
- "Is the data nearly sorted or completely random?"
- "Are there any space constraints?"
- "Do I need to implement this or just describe it?"

### Common Mistakes to Avoid
- Forgetting the early termination optimization
- Off-by-one errors in the inner loop bound
- Using bubble sort when asked for an efficient solution
- Not considering that worst case is O(n²)

### Optimization Opportunities
- Add early termination with `swapped` flag
- Track last swap position to reduce comparisons
- Use cocktail shaker sort for "turtle" elements at end

### What Interviewers Look For
- Understanding of why bubble sort is inefficient
- Ability to optimize with early termination
- Knowledge of when bubble sort might be acceptable
- Clean, correct implementation

## Corner Cases

- **Empty array:** Return immediately, no work needed
- **Single element:** Already sorted, return immediately
- **Already sorted:** Should detect in O(n) with optimization
- **Reverse sorted:** Worst case, O(n²) comparisons and swaps
- **All equal:** No swaps needed, O(n) with optimization
- **Two elements:** One comparison, at most one swap

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sort an Array | Medium | [LeetCode 912](https://leetcode.com/problems/sort-an-array) | Bubble sort will TLE, but practice |
| Sort Colors | Medium | [LeetCode 75](https://leetcode.com/problems/sort-colors) | Related swapping concept |
| Minimum Swaps to Sort | Medium | [GeeksforGeeks](https://practice.geeksforgeeks.org/problems/minimum-swaps/1) | Inversion counting |
| Height Checker | Easy | [LeetCode 1051](https://leetcode.com/problems/height-checker) | Count misplacements |
| How Many Numbers Are Smaller Than Current | Easy | [LeetCode 1365](https://leetcode.com/problems/how-many-numbers-are-smaller-than-the-current-number) | Sorting-based solution |

### Recommended Practice Order
1. Start with "Height Checker" to understand simple counting
2. Move to "Sort Colors" for partitioning concepts
3. Challenge yourself with minimum swaps problems

## Related Topics

- [Sorting Basics](./01-sorting-basics.md) - Fundamentals and terminology
- [Selection Sort](./03-selection-sort.md) - Another O(n²) algorithm
- [Insertion Sort](./04-insertion-sort.md) - Better for nearly sorted data
- [Quick Sort](./06-quick-sort.md) - Efficient comparison-based sort
