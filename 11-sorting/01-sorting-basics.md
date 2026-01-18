# Sorting Basics

## Overview

Sorting is the process of arranging elements in a specific order, typically ascending or descending. It is one of the most fundamental operations in computer science, serving as a building block for many other algorithms and data structures. Understanding sorting basics—including terminology like stability, in-place sorting, and comparison-based vs non-comparison-based algorithms—is essential for technical interviews.

Sorting appears in nearly every interview, either as a direct question ("implement quicksort") or as a prerequisite step in solving other problems. Interviewers expect you to know the trade-offs between different sorting algorithms and when to use each one.

This topic establishes the foundation for understanding all sorting algorithms covered in this section. Mastering these concepts allows you to make informed decisions about which algorithm to use in any given situation.

## Time and Space Complexity

| Category | Best Known | Average | Worst | Space | Notes |
|----------|-----------|---------|-------|-------|-------|
| Comparison-based | O(n log n) | O(n log n) | O(n log n) | O(1) to O(n) | Lower bound proven |
| Non-comparison | O(n) | O(n) | O(n) | O(n) | Special conditions |

**Analysis:**
- Comparison-based sorting has a theoretical lower bound of O(n log n) in the average and worst case
- This is proven using decision tree analysis: n! possible orderings require log(n!) = O(n log n) comparisons
- Non-comparison sorts like counting sort break this barrier but have constraints on input type

## Key Concepts

### Stability

A sorting algorithm is **stable** if elements with equal keys maintain their relative order in the sorted output.

```python
# Example: sorting by age
students = [("Alice", 20), ("Bob", 20), ("Charlie", 19)]

# Stable sort by age:
# [("Charlie", 19), ("Alice", 20), ("Bob", 20)]
# Alice still comes before Bob (original order preserved)

# Unstable sort might produce:
# [("Charlie", 19), ("Bob", 20), ("Alice", 20)]
# Bob now comes before Alice (order changed)
```

**Why stability matters:**
- Multi-key sorting: sort by secondary key first, then primary key
- Preserving previous sort order when adding new sort criteria
- Consistent, predictable behavior

**Stable algorithms:** Merge sort, Insertion sort, Bubble sort, Counting sort
**Unstable algorithms:** Quick sort, Heap sort, Selection sort

### In-Place Sorting

An **in-place** algorithm sorts the array using only O(1) or O(log n) extra space (excluding the input array). It modifies the original array rather than creating a new one.

```python
# In-place: swaps elements within the array
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
    return arr  # Same array, modified

# Not in-place: creates new arrays
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])   # New array
    right = merge_sort(arr[mid:])  # New array
    return merge(left, right)       # New array
```

**In-place algorithms:** Quick sort, Heap sort, Insertion sort, Bubble sort, Selection sort
**Not in-place:** Merge sort, Counting sort, Radix sort

### Comparison-Based vs Non-Comparison-Based

**Comparison-based sorting** uses only comparisons (<, >, ≤, ≥) between elements to determine order. Examples: Merge sort, Quick sort, Heap sort.

**Non-comparison-based sorting** uses properties of the elements themselves (like digit values) rather than comparisons. Examples: Counting sort, Radix sort, Bucket sort.

```python
# Comparison-based: only compares elements
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:  # Comparison!
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
    return arr

# Non-comparison: uses values as indices
def counting_sort(arr, max_val):
    count = [0] * (max_val + 1)
    for num in arr:
        count[num] += 1  # No comparison, direct indexing
    result = []
    for i, c in enumerate(count):
        result.extend([i] * c)
    return result
```

### Adaptive Sorting

An **adaptive** algorithm takes advantage of existing order in the input. It runs faster when the input is already partially sorted.

```python
# Insertion sort is adaptive
# Already sorted: O(n) - inner loop never runs
# Reverse sorted: O(n²) - inner loop runs every time

def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        # This loop skips entirely if arr[j] <= key
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
    return arr
```

**Adaptive algorithms:** Insertion sort, Bubble sort (with early exit), Timsort
**Non-adaptive:** Selection sort, Heap sort (always O(n log n))

### Internal vs External Sorting

**Internal sorting:** All data fits in memory. Most algorithms assume this.

**External sorting:** Data is too large for memory, stored on disk. Merge sort is ideal because:
- Sequential access pattern (good for disk I/O)
- Can merge sorted chunks without random access

## Implementation

```python
from typing import List, TypeVar, Callable

T = TypeVar('T')


def is_sorted(arr: List[T], key: Callable[[T], any] = lambda x: x,
              reverse: bool = False) -> bool:
    """
    Check if an array is sorted.

    Args:
        arr: Array to check
        key: Function to extract comparison key
        reverse: If True, check descending order

    Returns:
        True if sorted, False otherwise

    Example:
        >>> is_sorted([1, 2, 3, 4, 5])
        True
        >>> is_sorted([5, 4, 3, 2, 1])
        False
        >>> is_sorted([5, 4, 3, 2, 1], reverse=True)
        True
    """
    if len(arr) <= 1:
        return True

    for i in range(len(arr) - 1):
        if reverse:
            if key(arr[i]) < key(arr[i + 1]):
                return False
        else:
            if key(arr[i]) > key(arr[i + 1]):
                return False
    return True


def count_inversions(arr: List[int]) -> int:
    """
    Count the number of inversions in an array.

    An inversion is a pair (i, j) where i < j but arr[i] > arr[j].
    More inversions = less sorted.

    Args:
        arr: Input array

    Returns:
        Number of inversions

    Example:
        >>> count_inversions([1, 2, 3])  # Sorted
        0
        >>> count_inversions([3, 2, 1])  # Reverse sorted
        3
        >>> count_inversions([2, 1, 3])  # One inversion: (2,1)
        1
    """
    count = 0
    n = len(arr)
    for i in range(n):
        for j in range(i + 1, n):
            if arr[i] > arr[j]:
                count += 1
    return count


def count_inversions_fast(arr: List[int]) -> int:
    """
    Count inversions in O(n log n) using modified merge sort.

    Args:
        arr: Input array (will not be modified)

    Returns:
        Number of inversions
    """
    def merge_count(arr: List[int], temp: List[int], left: int,
                    mid: int, right: int) -> int:
        i = left
        j = mid + 1
        k = left
        inversions = 0

        while i <= mid and j <= right:
            if arr[i] <= arr[j]:
                temp[k] = arr[i]
                i += 1
            else:
                temp[k] = arr[j]
                # All remaining elements in left half are greater than arr[j]
                inversions += (mid - i + 1)
                j += 1
            k += 1

        while i <= mid:
            temp[k] = arr[i]
            i += 1
            k += 1

        while j <= right:
            temp[k] = arr[j]
            j += 1
            k += 1

        for i in range(left, right + 1):
            arr[i] = temp[i]

        return inversions

    def sort_count(arr: List[int], temp: List[int],
                   left: int, right: int) -> int:
        inversions = 0
        if left < right:
            mid = (left + right) // 2
            inversions += sort_count(arr, temp, left, mid)
            inversions += sort_count(arr, temp, mid + 1, right)
            inversions += merge_count(arr, temp, left, mid, right)
        return inversions

    arr_copy = arr.copy()
    temp = [0] * len(arr)
    return sort_count(arr_copy, temp, 0, len(arr) - 1)


def make_stable_key(arr: List[T], key: Callable[[T], any]) -> List[tuple]:
    """
    Create (key, original_index) pairs to make any sort stable.

    By including the original index as a tiebreaker, we ensure
    equal elements maintain their relative order.

    Args:
        arr: Original array
        key: Key function for comparison

    Returns:
        List of (key_value, index, element) tuples
    """
    return [(key(x), i, x) for i, x in enumerate(arr)]


def sort_stability_demo():
    """Demonstrate the difference between stable and unstable sorts."""
    from functools import cmp_to_key

    # Students with (name, grade)
    students = [
        ("Alice", "B"),
        ("Bob", "A"),
        ("Charlie", "B"),
        ("Diana", "A"),
        ("Eve", "C")
    ]

    # Sort by grade (stable sort)
    # Python's sorted is stable, so students with same grade
    # keep their original relative order
    by_grade = sorted(students, key=lambda x: x[1])
    print("Stable sort by grade:")
    for s in by_grade:
        print(f"  {s}")
    # Output shows: Bob before Diana (both A), Alice before Charlie (both B)

    return by_grade


# Example usage
if __name__ == "__main__":
    # Test is_sorted
    print("=== is_sorted tests ===")
    print(f"[1,2,3,4,5] sorted: {is_sorted([1, 2, 3, 4, 5])}")
    print(f"[5,4,3,2,1] sorted: {is_sorted([5, 4, 3, 2, 1])}")
    print(f"[5,4,3,2,1] reverse sorted: {is_sorted([5, 4, 3, 2, 1], reverse=True)}")

    # Test inversions
    print("\n=== Inversion counts ===")
    test_cases = [[1, 2, 3], [3, 2, 1], [2, 1, 3], [1, 3, 2, 4]]
    for arr in test_cases:
        print(f"{arr}: {count_inversions(arr)} inversions")

    # Test fast inversion count
    print("\n=== Fast inversion count (O(n log n)) ===")
    large = list(range(100, 0, -1))  # Reverse sorted
    print(f"Inversions in [100..1]: {count_inversions_fast(large)}")

    # Stability demo
    print("\n=== Stability demo ===")
    sort_stability_demo()
```

## Common Patterns

### Pattern 1: Sort as Preprocessing
**When to use:** Problem becomes easier with sorted input.

**Approach:**
1. Sort the array first
2. Apply algorithm (binary search, two pointers, etc.)
3. Total time: O(n log n) + algorithm time

**Example problems:** Two Sum (sorted variant), 3Sum, meeting rooms

### Pattern 2: Custom Sort Order
**When to use:** Need non-standard ordering.

**Approach:**
1. Define key function or comparator
2. Use sorted() with key parameter
3. For complex comparisons, use functools.cmp_to_key

**Example problems:** Largest number, custom ordering

### Pattern 3: Counting Inversions
**When to use:** Measure "unsortedness" of array.

**Approach:**
1. Use modified merge sort
2. Count inversions during merge step
3. O(n log n) time

**Example problems:** Count inversions, count smaller numbers after self

## Interview Tips

### Questions to Ask the Interviewer
- "Can I assume the array fits in memory?"
- "Are there constraints on the values (integers only, bounded range)?"
- "Does the relative order of equal elements matter (stability)?"
- "Is there a space constraint?"

### Common Mistakes to Avoid
- Forgetting that quick sort is not stable
- Assuming all O(n log n) sorts are equivalent
- Not considering space complexity
- Using bubble sort when interviewer expects efficient solution

### Optimization Opportunities
- Use insertion sort for small subarrays in merge/quick sort
- Consider counting sort for small integer ranges
- Use Timsort (Python's built-in) which exploits existing order

### What Interviewers Look For
- Understanding of when to use which algorithm
- Awareness of stability and in-place constraints
- Ability to analyze trade-offs
- Clean, bug-free implementation

## Corner Cases

- **Empty array:** Should return empty array (already sorted)
- **Single element:** Already sorted, return as-is
- **All equal elements:** Should preserve order (if stable) or return any valid order
- **Already sorted:** Adaptive algorithms should be fast
- **Reverse sorted:** Worst case for some algorithms (insertion sort)
- **Large range of values:** Counting sort may not be suitable

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sort an Array | Medium | [LeetCode 912](https://leetcode.com/problems/sort-an-array) | Implement your own sort |
| Sort Colors | Medium | [LeetCode 75](https://leetcode.com/problems/sort-colors) | Dutch flag partition |
| Valid Anagram | Easy | [LeetCode 242](https://leetcode.com/problems/valid-anagram) | Sort-based approach |
| Group Anagrams | Medium | [LeetCode 49](https://leetcode.com/problems/group-anagrams) | Sort as key |
| Count of Smaller Numbers After Self | Hard | [LeetCode 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self) | Modified merge sort |

### Recommended Practice Order
1. Start with "Sort an Array" to implement basic sorting
2. Move to "Sort Colors" for in-place partitioning
3. Challenge yourself with "Count of Smaller Numbers" for advanced technique

## Related Topics

- [Merge Sort](./05-merge-sort.md) - Stable O(n log n) divide and conquer
- [Quick Sort](./06-quick-sort.md) - In-place O(n log n) with partitioning
- [Counting Sort](./08-counting-sort.md) - Linear time for integers
- [Custom Comparators](./12-custom-comparators.md) - Defining sort order
