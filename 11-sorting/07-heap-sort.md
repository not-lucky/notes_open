# Heap Sort

## Overview

Heap sort is a comparison-based sorting algorithm that uses a binary heap data structure. It works by first building a max-heap from the input array, then repeatedly extracting the maximum element and placing it at the end of the array. This process continues until all elements are sorted.

Heap sort combines the best of both merge sort (O(n log n) guaranteed) and quick sort (in-place). It provides O(n log n) worst-case time complexity while using only O(1) extra space. This makes it ideal when you need guaranteed performance with limited memory.

The main trade-off is that heap sort is typically slower than quick sort in practice due to poor cache locality—the heap accesses memory in a non-sequential pattern. However, it's valuable when worst-case guarantees are needed and when memory is constrained.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Build Heap | O(n) | O(n) | O(n) | O(1) |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) |
| Extract Max | O(log n) | O(log n) | O(log n) | O(1) |

**Analysis:**
- Build heap is O(n) using bottom-up heapify (see Heaps section)
- n extractions × O(log n) per extraction = O(n log n)
- Total: O(n) + O(n log n) = O(n log n)
- Space is O(1) as we sort in-place
- Not stable: equal elements may change relative order

## Key Concepts

### Heap Sort Process

```
Original: [4, 10, 3, 5, 1]

Step 1: Build Max Heap
        [10, 5, 3, 4, 1]

            10
           /  \
          5    3
         / \
        4   1

Step 2: Extract Max repeatedly
        Swap root with last, reduce heap size, heapify

        [10, 5, 3, 4, 1] → swap 10 with 1 → [1, 5, 3, 4, 10]
        Heapify: [5, 4, 3, 1, | 10]

        [5, 4, 3, 1, | 10] → swap 5 with 1 → [1, 4, 3, 5, | 10]
        Heapify: [4, 1, 3, | 5, 10]

        [4, 1, 3, | 5, 10] → swap 4 with 3 → [3, 1, 4, | 5, 10]
        Heapify: [3, 1, | 4, 5, 10]

        [3, 1, | 4, 5, 10] → swap 3 with 1 → [1, 3, | 4, 5, 10]
        Heapify: [1, | 3, 4, 5, 10]

Final: [1, 3, 4, 5, 10] ✓
```

### Array Representation of Heap

For an element at index `i`:
- Left child: `2*i + 1`
- Right child: `2*i + 2`
- Parent: `(i - 1) // 2`

```
Index:     0   1   2   3   4
Array:   [10,  5,  3,  4,  1]

Tree:
           10(0)
          /    \
       5(1)    3(2)
       / \
    4(3) 1(4)
```

### Heapify (Sift Down)

The core operation that maintains heap property:

```python
def heapify(arr, n, i):
    largest = i
    left = 2 * i + 1
    right = 2 * i + 2

    if left < n and arr[left] > arr[largest]:
        largest = left

    if right < n and arr[right] > arr[largest]:
        largest = right

    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        heapify(arr, n, largest)
```

### Not Stable

Heap sort is not stable because the extraction process can move equal elements past each other:

```
Original: [(1,'a'), (1,'b'), (2,'c')]
After heap sort: might become [(1,'b'), (1,'a'), (2,'c')]
```

## Implementation

```python
from typing import List


def heap_sort(arr: List[int]) -> List[int]:
    """
    Sort array using heap sort algorithm.

    Build max heap, then repeatedly extract maximum.

    Args:
        arr: Array to sort (will be modified in place)

    Returns:
        The sorted array (same reference)

    Example:
        >>> heap_sort([4, 10, 3, 5, 1])
        [1, 3, 4, 5, 10]
    """
    n = len(arr)

    # Build max heap (rearrange array)
    # Start from last non-leaf node
    for i in range(n // 2 - 1, -1, -1):
        heapify_max(arr, n, i)

    # Extract elements from heap one by one
    for i in range(n - 1, 0, -1):
        # Move current root (max) to end
        arr[0], arr[i] = arr[i], arr[0]

        # Heapify reduced heap
        heapify_max(arr, i, 0)

    return arr


def heapify_max(arr: List[int], n: int, i: int) -> None:
    """
    Heapify subtree rooted at index i (max heap).

    Assumes subtrees are already heaps.

    Args:
        arr: Array representing heap
        n: Size of heap (may be less than len(arr))
        i: Index of root of subtree to heapify
    """
    largest = i
    left = 2 * i + 1
    right = 2 * i + 2

    # Check if left child is larger than root
    if left < n and arr[left] > arr[largest]:
        largest = left

    # Check if right child is larger
    if right < n and arr[right] > arr[largest]:
        largest = right

    # If largest is not root, swap and continue heapifying
    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        heapify_max(arr, n, largest)


def heap_sort_iterative(arr: List[int]) -> List[int]:
    """
    Heap sort with iterative heapify (no recursion).

    Avoids recursion overhead for large arrays.
    """
    n = len(arr)

    def heapify_iter(size: int, root: int):
        while True:
            largest = root
            left = 2 * root + 1
            right = 2 * root + 2

            if left < size and arr[left] > arr[largest]:
                largest = left
            if right < size and arr[right] > arr[largest]:
                largest = right

            if largest == root:
                break

            arr[root], arr[largest] = arr[largest], arr[root]
            root = largest

    # Build max heap
    for i in range(n // 2 - 1, -1, -1):
        heapify_iter(n, i)

    # Extract elements
    for i in range(n - 1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]
        heapify_iter(i, 0)

    return arr


def heap_sort_min(arr: List[int]) -> List[int]:
    """
    Heap sort producing descending order (using min heap).

    Args:
        arr: Array to sort

    Returns:
        Array sorted in descending order
    """
    n = len(arr)

    def heapify_min(size: int, i: int):
        smallest = i
        left = 2 * i + 1
        right = 2 * i + 2

        if left < size and arr[left] < arr[smallest]:
            smallest = left
        if right < size and arr[right] < arr[smallest]:
            smallest = right

        if smallest != i:
            arr[i], arr[smallest] = arr[smallest], arr[i]
            heapify_min(size, smallest)

    # Build min heap
    for i in range(n // 2 - 1, -1, -1):
        heapify_min(n, i)

    # Extract elements (smallest to end = descending)
    for i in range(n - 1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]
        heapify_min(i, 0)

    return arr


def partial_heap_sort(arr: List[int], k: int) -> List[int]:
    """
    Find k largest elements using partial heap sort.

    Time: O(n + k log n)

    Args:
        arr: Input array
        k: Number of largest elements to find

    Returns:
        Array with k largest elements at the end, sorted
    """
    n = len(arr)
    k = min(k, n)

    # Build max heap
    for i in range(n // 2 - 1, -1, -1):
        heapify_max(arr, n, i)

    # Extract k largest
    for i in range(n - 1, n - k - 1, -1):
        arr[0], arr[i] = arr[i], arr[0]
        heapify_max(arr, i, 0)

    return arr


def heap_sort_with_comparator(arr: List, key=lambda x: x) -> List:
    """
    Heap sort with custom key function.

    Args:
        arr: Array to sort
        key: Function to extract comparison key

    Returns:
        Sorted array
    """
    n = len(arr)

    def heapify(size: int, i: int):
        largest = i
        left = 2 * i + 1
        right = 2 * i + 2

        if left < size and key(arr[left]) > key(arr[largest]):
            largest = left
        if right < size and key(arr[right]) > key(arr[largest]):
            largest = right

        if largest != i:
            arr[i], arr[largest] = arr[largest], arr[i]
            heapify(size, largest)

    for i in range(n // 2 - 1, -1, -1):
        heapify(n, i)

    for i in range(n - 1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]
        heapify(i, 0)

    return arr


def verify_heap_property(arr: List[int], n: int = None, is_max: bool = True) -> bool:
    """
    Verify array satisfies heap property.

    Args:
        arr: Array to check
        n: Size of heap (default: len(arr))
        is_max: Check max heap if True, min heap if False

    Returns:
        True if valid heap
    """
    if n is None:
        n = len(arr)

    for i in range(n):
        left = 2 * i + 1
        right = 2 * i + 2

        if is_max:
            if left < n and arr[left] > arr[i]:
                return False
            if right < n and arr[right] > arr[i]:
                return False
        else:
            if left < n and arr[left] < arr[i]:
                return False
            if right < n and arr[right] < arr[i]:
                return False

    return True


# Example usage
if __name__ == "__main__":
    # Basic heap sort
    arr1 = [12, 11, 13, 5, 6, 7]
    print(f"Original: {arr1}")
    print(f"Sorted: {heap_sort(arr1.copy())}")

    # Verify heap building
    print("\n=== Heap Building ===")
    arr2 = [4, 10, 3, 5, 1]
    arr2_copy = arr2.copy()
    n = len(arr2_copy)
    for i in range(n // 2 - 1, -1, -1):
        heapify_max(arr2_copy, n, i)
    print(f"Original: {arr2}")
    print(f"Max heap: {arr2_copy}")
    print(f"Valid max heap: {verify_heap_property(arr2_copy)}")

    # Iterative version
    print("\n=== Iterative Heap Sort ===")
    arr3 = [3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5]
    print(f"Iterative: {heap_sort_iterative(arr3.copy())}")

    # Partial sort for top K
    print("\n=== Partial Heap Sort (Top 3) ===")
    arr4 = [3, 1, 4, 1, 5, 9, 2, 6, 5, 3, 5]
    result = partial_heap_sort(arr4.copy(), 3)
    print(f"Array with top 3 at end: {result}")
    print(f"Top 3: {result[-3:]}")

    # Custom key
    print("\n=== Custom Key Sort ===")
    words = ["banana", "apple", "cherry", "date"]
    sorted_words = heap_sort_with_comparator(words.copy(), key=len)
    print(f"By length: {sorted_words}")
```

## Common Patterns

### Pattern 1: Guaranteed O(n log n) Performance
**When to use:** Need worst-case guarantee, can't risk O(n²).

**Approach:**
1. Use heap sort instead of quick sort
2. Especially important in real-time systems
3. Combines with introsort (switch from quick sort when depth exceeds limit)

**Example problems:** Real-time systems, security-critical applications

### Pattern 2: In-Place Sorting with Space Constraints
**When to use:** Can't afford O(n) extra space like merge sort.

**Approach:**
1. Heap sort uses only O(1) extra space
2. Trades stability for space efficiency
3. Good for embedded systems with limited memory

**Example problems:** Sort large files with limited RAM

### Pattern 3: Top K Elements
**When to use:** Need k largest/smallest from large dataset.

**Approach:**
1. Build heap in O(n)
2. Extract k elements in O(k log n)
3. Total: O(n + k log n), better than full sort if k << n

**Example problems:** Find top K largest, K closest points

## Interview Tips

### Questions to Ask the Interviewer
- "Are there memory constraints?"
- "Is stability required?"
- "Do I need worst-case guarantees?"

### Common Mistakes to Avoid
- Forgetting that heap sort is not stable
- Using wrong index formulas for children/parent
- Off-by-one errors in heap size during extraction
- Not handling empty or single-element arrays

### Optimization Opportunities
- Use iterative heapify to avoid recursion overhead
- For partial sort, only extract needed elements
- Consider Floyd's build-heap for O(n) construction

### What Interviewers Look For
- Understanding of heap data structure
- Knowledge of why heapify is O(log n) and build heap is O(n)
- Awareness of trade-offs vs quick sort and merge sort
- Clean implementation of heapify

## Corner Cases

- **Empty array:** Return immediately
- **Single element:** Already sorted
- **Two elements:** One comparison, at most one swap
- **Already sorted:** Same O(n log n) complexity (not adaptive)
- **All equal:** Still O(n log n), order may change (not stable)
- **Large arrays:** Iterative version avoids stack overflow

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sort an Array | Medium | [LeetCode 912](https://leetcode.com/problems/sort-an-array) | Heap sort works well |
| Kth Largest Element | Medium | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array) | Partial heap sort |
| Top K Frequent Elements | Medium | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements) | Heap-based selection |
| K Closest Points to Origin | Medium | [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin) | Max heap of size K |
| Find Median from Data Stream | Hard | [LeetCode 295](https://leetcode.com/problems/find-median-from-data-stream) | Two heaps technique |

### Recommended Practice Order
1. Start with "Sort an Array" using heap sort
2. Solve "Kth Largest" with partial heap sort
3. Study "K Closest Points" for top K pattern
4. Master "Find Median" for advanced heap usage

## Related Topics

- [Heaps](../09-heaps/README.md) - Heap data structure fundamentals
- [Heapify Analysis](../09-heaps/05-heapify-analysis.md) - Why build heap is O(n)
- [Sorting Basics](./01-sorting-basics.md) - Comparison with other sorts
- [Quick Sort](./06-quick-sort.md) - Compare in-place O(n log n) sorts
