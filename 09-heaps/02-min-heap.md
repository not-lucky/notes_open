# Min Heap

## Overview

A min heap is a complete binary tree where each parent node is less than or equal to its children. This ensures the minimum element is always at the root, providing O(1) access to the smallest element. Python's `heapq` module implements a min heap, making it the default choice for priority queue operations.

Min heaps excel when you need repeated access to the minimum element—scenarios like finding the K largest elements (counterintuitively), merging sorted lists, or implementing Dijkstra's algorithm. The key insight is that maintaining a min heap of size K gives you the K largest elements, since anything smaller gets evicted.

For interviews, min heaps are the workhorse data structure. Python's heapq is efficient and well-understood, but knowing how the underlying sift-up and sift-down operations work is essential for explaining your solutions and handling edge cases.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| heappush | O(log n) | O(1) | Sift up to root |
| heappop | O(log n) | O(1) | Sift down from root |
| heap[0] (peek) | O(1) | O(1) | Direct access |
| heapify | O(n) | O(1) | Bottom-up construction |
| heapreplace | O(log n) | O(1) | Pop then push |
| heappushpop | O(log n) | O(1) | Push then pop |

**Analysis:**
- Push/pop are O(log n) because elements traverse at most log n levels
- Heapify is O(n) due to mathematical properties of complete trees (more nodes at bottom, less work needed)
- Peek is O(1) since min is always at index 0

## Key Concepts

### Sift Up (Bubble Up)

When inserting a new element, we add it at the end of the array (maintaining the complete tree property) and then "sift up" by comparing with parent and swapping if smaller. This continues until the element finds its correct position.

```python
def sift_up(heap: list, i: int) -> None:
    """Move element at index i up until heap property is restored."""
    while i > 0:
        parent = (i - 1) // 2
        if heap[i] < heap[parent]:
            heap[i], heap[parent] = heap[parent], heap[i]
            i = parent
        else:
            break
```

### Sift Down (Bubble Down)

When extracting the minimum, we swap the root with the last element, remove the last element, and then "sift down" the new root. We compare with children and swap with the smaller child, continuing until the heap property is restored.

```python
def sift_down(heap: list, i: int) -> None:
    """Move element at index i down until heap property is restored."""
    n = len(heap)
    while True:
        smallest = i
        left = 2 * i + 1
        right = 2 * i + 2

        if left < n and heap[left] < heap[smallest]:
            smallest = left
        if right < n and heap[right] < heap[smallest]:
            smallest = right

        if smallest == i:
            break

        heap[i], heap[smallest] = heap[smallest], heap[i]
        i = smallest
```

### Python heapq Module

Python's `heapq` module provides heap operations on regular lists. The list itself is the heap—heapq functions just maintain the heap invariant.

```python
import heapq

# Key functions
heapq.heappush(heap, item)     # Add item, maintain heap
heapq.heappop(heap)            # Remove and return smallest
heapq.heapify(x)               # Transform list into heap in-place
heapq.heapreplace(heap, item)  # Pop smallest, push item (efficient)
heapq.heappushpop(heap, item)  # Push item, pop smallest (efficient)
heapq.nsmallest(n, iterable)   # Return n smallest elements
heapq.nlargest(n, iterable)    # Return n largest elements
```

### Heap with Custom Objects

For objects, heapq compares using `<` operator. Use tuples for custom priority:

```python
import heapq

# Tuple format: (priority, counter, item)
# Counter breaks ties when priorities are equal
heap = []
counter = 0

for item in items:
    heapq.heappush(heap, (item.priority, counter, item))
    counter += 1

# Extract item with lowest priority
priority, _, item = heapq.heappop(heap)
```

## Implementation

```python
import heapq
from typing import List, Optional, Any, Tuple


class MinHeapWrapper:
    """
    Wrapper around heapq providing a cleaner interface.

    Demonstrates heap operations while leveraging Python's efficient
    heapq implementation.
    """

    def __init__(self, items: Optional[List[int]] = None):
        """
        Initialize heap, optionally from existing list.

        Args:
            items: Optional list to heapify (will be modified in-place)

        Example:
            >>> h = MinHeapWrapper([3, 1, 4, 1, 5])
            >>> h.peek()
            1
        """
        if items is None:
            self.heap = []
        else:
            self.heap = items
            heapq.heapify(self.heap)  # O(n) construction

    def push(self, val: int) -> None:
        """
        Insert value into heap.

        Time: O(log n)
        """
        heapq.heappush(self.heap, val)

    def pop(self) -> int:
        """
        Remove and return minimum value.

        Time: O(log n)
        Raises: IndexError if empty
        """
        return heapq.heappop(self.heap)

    def peek(self) -> int:
        """
        Return minimum value without removing.

        Time: O(1)
        Raises: IndexError if empty
        """
        return self.heap[0]

    def push_pop(self, val: int) -> int:
        """
        Push value then pop minimum (more efficient than separate ops).

        Time: O(log n)
        """
        return heapq.heappushpop(self.heap, val)

    def replace(self, val: int) -> int:
        """
        Pop minimum then push value (more efficient than separate ops).

        Time: O(log n)
        Raises: IndexError if empty
        """
        return heapq.heapreplace(self.heap, val)

    def __len__(self) -> int:
        return len(self.heap)

    def __bool__(self) -> bool:
        return bool(self.heap)


def k_smallest(nums: List[int], k: int) -> List[int]:
    """
    Find k smallest elements using min heap.

    Args:
        nums: List of numbers
        k: Number of smallest elements to find

    Returns:
        List of k smallest elements (not necessarily sorted)

    Time: O(n + k log n) - heapify is O(n), k pops are O(k log n)
    Space: O(1) if we can modify input, else O(n)

    Example:
        >>> k_smallest([3, 1, 4, 1, 5, 9, 2, 6], 3)
        [1, 1, 2]
    """
    if k <= 0:
        return []
    if k >= len(nums):
        return sorted(nums)

    # Use heapq.nsmallest for simplicity
    return heapq.nsmallest(k, nums)


def merge_sorted_arrays(arrays: List[List[int]]) -> List[int]:
    """
    Merge k sorted arrays using min heap.

    Args:
        arrays: List of sorted arrays

    Returns:
        Single sorted array containing all elements

    Time: O(n log k) where n is total elements, k is number of arrays
    Space: O(k) for the heap

    Example:
        >>> merge_sorted_arrays([[1, 4, 7], [2, 5, 8], [3, 6, 9]])
        [1, 2, 3, 4, 5, 6, 7, 8, 9]
    """
    if not arrays:
        return []

    # Heap entries: (value, array_index, element_index)
    heap = []
    for i, arr in enumerate(arrays):
        if arr:  # Skip empty arrays
            heapq.heappush(heap, (arr[0], i, 0))

    result = []
    while heap:
        val, arr_idx, elem_idx = heapq.heappop(heap)
        result.append(val)

        # Push next element from same array if exists
        if elem_idx + 1 < len(arrays[arr_idx]):
            next_val = arrays[arr_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, arr_idx, elem_idx + 1))

    return result


def kth_smallest_in_sorted_matrix(matrix: List[List[int]], k: int) -> int:
    """
    Find kth smallest element in row and column sorted matrix.

    Args:
        matrix: n x n matrix where rows and columns are sorted
        k: Position (1-indexed) of element to find

    Returns:
        The kth smallest element

    Time: O(k log n) where n is matrix dimension
    Space: O(n) for the heap

    Example:
        >>> matrix = [[1, 5, 9], [10, 11, 13], [12, 13, 15]]
        >>> kth_smallest_in_sorted_matrix(matrix, 8)
        13
    """
    n = len(matrix)
    if n == 0 or k <= 0:
        return -1

    # Start with first element of each row
    # Heap entries: (value, row, col)
    heap = [(matrix[i][0], i, 0) for i in range(min(n, k))]
    heapq.heapify(heap)

    result = 0
    for _ in range(k):
        result, row, col = heapq.heappop(heap)
        if col + 1 < n:
            heapq.heappush(heap, (matrix[row][col + 1], row, col + 1))

    return result


# Example usage
if __name__ == "__main__":
    # Basic min heap operations
    heap = MinHeapWrapper([5, 3, 8, 1, 2])
    print(f"Initial heap: {heap.heap}")
    print(f"Min: {heap.peek()}")

    heap.push(0)
    print(f"After push(0): min = {heap.peek()}")

    print(f"Pop: {heap.pop()}")
    print(f"New min: {heap.peek()}")

    # K smallest
    nums = [3, 1, 4, 1, 5, 9, 2, 6]
    print(f"\n3 smallest of {nums}: {k_smallest(nums, 3)}")

    # Merge sorted arrays
    arrays = [[1, 4, 7], [2, 5, 8], [3, 6, 9]]
    print(f"\nMerged: {merge_sorted_arrays(arrays)}")
```

## Common Patterns

### Pattern 1: Streaming K Smallest
**When to use:** Processing elements one at a time, need to track K smallest seen so far.

**Approach:**
1. Use min heap (actually max heap of size K works better—see Max Heap topic)
2. For k smallest in stream: maintain max heap of size k
3. For k largest in stream: maintain min heap of size k

**Example problems:** Kth largest in stream, top K frequent words

### Pattern 2: Merge K Sorted Sequences
**When to use:** Multiple sorted inputs need to be merged.

**Approach:**
1. Initialize heap with first element from each sequence
2. Pop smallest, push next from that sequence
3. Repeat until heap is empty

**Example problems:** Merge K sorted lists, smallest range covering K lists

### Pattern 3: Greedy Selection with Heap
**When to use:** Need to repeatedly select minimum element in a greedy algorithm.

**Approach:**
1. Build heap from initial elements
2. Repeatedly extract min, process, push new elements
3. Continue until done

**Example problems:** Meeting rooms II, task scheduler

## Interview Tips

### Questions to Ask the Interviewer
- "Is the data streaming or all available upfront?"
- "Should I return elements in sorted order or any order?"
- "Can I modify the input array?"

### Common Mistakes to Avoid
- Using min heap for K largest (should use max heap of size K for efficiency)
- Forgetting heapq modifies lists in-place
- Not handling empty heap cases
- Using heappush instead of heapify for bulk initialization

### Optimization Opportunities
- Use heapify() instead of n × heappush() for O(n) vs O(n log n)
- Use heapreplace/heappushpop for combined operations
- For nsmallest/nlargest with small n, consider sorting instead

### What Interviewers Look For
- Correct use of heapq functions
- Understanding of time complexity tradeoffs
- Proper handling of edge cases
- Clean tuple packing for custom priorities

## Corner Cases

- **Empty input:** Return empty result or raise error as appropriate
- **K larger than n:** Return all n elements
- **K equals zero:** Return empty result
- **Single element:** Trivial heap
- **Negative numbers:** Work correctly
- **Duplicate values:** Heap handles naturally
- **All elements equal:** Valid heap, same complexity

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Kth Largest Element in a Stream | Easy | [LeetCode 703](https://leetcode.com/problems/kth-largest-element-in-a-stream) | Min heap of size K |
| Merge k Sorted Lists | Hard | [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists) | Classic merge pattern |
| Kth Smallest Element in a Sorted Matrix | Medium | [LeetCode 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix) | 2D heap traversal |
| Find K Pairs with Smallest Sums | Medium | [LeetCode 373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums) | Heap with pruning |
| Smallest Range Covering Elements from K Lists | Hard | [LeetCode 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists) | Min heap + sliding window |

### Recommended Practice Order
1. Start with "Kth Largest in Stream" for basic heap size management
2. Move to "Merge K Sorted Lists" for the merge pattern
3. Challenge yourself with "Smallest Range" for complex heap usage

## Related Topics

- [Heap Basics](./01-heap-basics.md) - Fundamental concepts
- [Max Heap](./03-max-heap.md) - Negation trick for max heap
- [K-Way Merge](./08-k-way-merge.md) - Detailed merge pattern
- [Top K Elements](./06-top-k-elements.md) - Finding K largest/smallest
