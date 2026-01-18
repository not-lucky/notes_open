# K-Way Merge

## Overview

K-way merge is a technique for combining K sorted sequences into a single sorted sequence. Using a min heap, we can efficiently find the next smallest element across all K sequences in O(log K) time, giving an overall complexity of O(n log K) where n is the total number of elements.

The pattern is powerful because it's more efficient than repeatedly merging pairs of lists (which would be O(n log K) but with worse constants) and much better than concatenating and sorting (O(n log n)). The heap acts as a "tournament" where K candidates compete to be the next output element.

K-way merge appears in systems programming (merge sort external phase, database joins), distributed systems (combining sorted streams), and interview problems involving multiple sorted sources.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Merge K lists | O(n log K) | O(K) | n = total elements |
| Build initial heap | O(K) | O(K) | K elements |
| Extract + insert | O(log K) | O(1) | Per element |

**Analysis:**
- Initial heap build: O(K)
- Processing n elements: n × O(log K) = O(n log K)
- Space: O(K) for heap, not O(n) because we don't store all elements
- Comparison: sorting would be O(n log n), this is O(n log K)

## Key Concepts

### The Heap Entry Structure

Each heap entry needs to track:
1. The current value to compare
2. Which sequence it came from
3. Position in that sequence (for getting next element)

```python
# Heap entry: (value, sequence_index, element_index)
# For linked lists: (value, list_pointer)
```

### The Merge Algorithm

1. Initialize heap with first element from each non-empty sequence
2. While heap is not empty:
   - Pop minimum element, add to result
   - If that sequence has more elements, push next element
3. Return result

```python
def merge_k(sequences):
    heap = []
    for i, seq in enumerate(sequences):
        if seq:
            heapq.heappush(heap, (seq[0], i, 0))

    result = []
    while heap:
        val, seq_idx, elem_idx = heapq.heappop(heap)
        result.append(val)

        if elem_idx + 1 < len(sequences[seq_idx]):
            next_val = sequences[seq_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, seq_idx, elem_idx + 1))

    return result
```

### Why O(n log K) is Optimal

- Each of n elements is pushed and popped once: O(log K) each
- Total: O(n log K)
- Can't do better because we must examine each element at least once (Ω(n))
- And each comparison involves K candidates

### Comparison with Alternatives

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| K-way heap merge | O(n log K) | O(K) | Optimal for streaming |
| Pairwise merge | O(n log K) | O(n) | Higher constants |
| Concat + sort | O(n log n) | O(n) | Worse when K << n |
| Divide & conquer merge | O(n log K) | O(log K) | Recursive pairing |

## Implementation

```python
import heapq
from typing import List, Optional


class ListNode:
    """Node for linked list problems."""

    def __init__(self, val: int = 0, next: 'ListNode' = None):
        self.val = val
        self.next = next

    def __lt__(self, other: 'ListNode') -> bool:
        return self.val < other.val


def merge_k_sorted_arrays(arrays: List[List[int]]) -> List[int]:
    """
    Merge K sorted arrays into one sorted array.

    Args:
        arrays: List of sorted arrays

    Returns:
        Single sorted array with all elements

    Time: O(n log K) where n is total elements
    Space: O(K) for heap (O(n) for result)

    Example:
        >>> merge_k_sorted_arrays([[1, 4, 7], [2, 5, 8], [3, 6, 9]])
        [1, 2, 3, 4, 5, 6, 7, 8, 9]
    """
    if not arrays:
        return []

    # Heap entries: (value, array_index, element_index)
    heap = []
    for i, arr in enumerate(arrays):
        if arr:
            heapq.heappush(heap, (arr[0], i, 0))

    result = []
    while heap:
        val, arr_idx, elem_idx = heapq.heappop(heap)
        result.append(val)

        # Push next element from same array
        if elem_idx + 1 < len(arrays[arr_idx]):
            next_val = arrays[arr_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, arr_idx, elem_idx + 1))

    return result


def merge_k_sorted_lists(lists: List[Optional[ListNode]]) -> Optional[ListNode]:
    """
    Merge K sorted linked lists into one sorted list.

    Args:
        lists: List of sorted linked list heads

    Returns:
        Head of merged sorted list

    Time: O(n log K)
    Space: O(K)

    Example:
        >>> # Lists: [1->4->5], [1->3->4], [2->6]
        >>> # Result: 1->1->2->3->4->4->5->6
    """
    # Filter out empty lists
    heap = []
    for i, node in enumerate(lists):
        if node:
            heapq.heappush(heap, (node.val, i, node))

    dummy = ListNode()
    current = dummy

    counter = len(lists)  # For tie-breaking

    while heap:
        val, _, node = heapq.heappop(heap)
        current.next = node
        current = current.next

        if node.next:
            heapq.heappush(heap, (node.next.val, counter, node.next))
            counter += 1

    return dummy.next


def smallest_range(nums: List[List[int]]) -> List[int]:
    """
    Find smallest range that includes at least one number from each list.

    Args:
        nums: List of sorted lists

    Returns:
        [start, end] of smallest range

    Time: O(n log K)
    Space: O(K)

    Example:
        >>> smallest_range([[4, 10, 15, 24, 26], [0, 9, 12, 20], [5, 18, 22, 30]])
        [20, 24]
    """
    if not nums:
        return []

    k = len(nums)
    # Heap entries: (value, list_index, element_index)
    heap = []
    current_max = float("-inf")

    # Initialize with first element from each list
    for i, lst in enumerate(nums):
        if not lst:
            return []  # Can't form range if any list is empty
        heapq.heappush(heap, (lst[0], i, 0))
        current_max = max(current_max, lst[0])

    best_range = [float("-inf"), float("inf")]

    while True:
        current_min, list_idx, elem_idx = heapq.heappop(heap)

        # Update best range if current is better
        if current_max - current_min < best_range[1] - best_range[0]:
            best_range = [current_min, current_max]

        # Move to next element in the list that had minimum
        if elem_idx + 1 >= len(nums[list_idx]):
            # Can't continue - one list exhausted
            break

        next_val = nums[list_idx][elem_idx + 1]
        heapq.heappush(heap, (next_val, list_idx, elem_idx + 1))
        current_max = max(current_max, next_val)

    return best_range


def kth_smallest_in_m_sorted_arrays(
    arrays: List[List[int]], k: int
) -> int:
    """
    Find kth smallest element across M sorted arrays.

    Args:
        arrays: List of sorted arrays
        k: Position (1-indexed)

    Returns:
        The kth smallest element

    Time: O(k log M)
    Space: O(M)

    Example:
        >>> kth_smallest_in_m_sorted_arrays([[1, 3, 5], [2, 4, 6], [7, 8, 9]], 5)
        5
    """
    heap = []
    for i, arr in enumerate(arrays):
        if arr:
            heapq.heappush(heap, (arr[0], i, 0))

    count = 0
    while heap:
        val, arr_idx, elem_idx = heapq.heappop(heap)
        count += 1

        if count == k:
            return val

        if elem_idx + 1 < len(arrays[arr_idx]):
            next_val = arrays[arr_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, arr_idx, elem_idx + 1))

    raise ValueError(f"k={k} is larger than total elements")


def merge_k_sorted_iterators(iterators: List) -> List:
    """
    Merge K sorted iterators (generators).

    Useful for streaming/lazy evaluation.

    Args:
        iterators: List of sorted iterators

    Returns:
        List of all elements in sorted order

    Time: O(n log K)
    Space: O(K) plus result
    """
    heap = []

    # Initialize with first element from each iterator
    for i, it in enumerate(iterators):
        try:
            val = next(it)
            heapq.heappush(heap, (val, i, it))
        except StopIteration:
            pass  # Empty iterator

    result = []
    counter = len(iterators)  # For unique ordering

    while heap:
        val, _, it = heapq.heappop(heap)
        result.append(val)

        try:
            next_val = next(it)
            heapq.heappush(heap, (next_val, counter, it))
            counter += 1
        except StopIteration:
            pass  # Iterator exhausted

    return result


def kth_smallest_prime_fraction(arr: List[int], k: int) -> List[int]:
    """
    Find kth smallest fraction from sorted array of primes.

    Fractions are arr[i]/arr[j] where i < j.

    Args:
        arr: Sorted array of primes
        k: Position (1-indexed)

    Returns:
        [numerator, denominator] of kth smallest fraction

    Time: O(k log n)
    Space: O(n)

    Example:
        >>> kth_smallest_prime_fraction([1, 2, 3, 5], 3)
        [2, 5]
    """
    n = len(arr)
    # Heap entries: (fraction_value, numerator_idx, denominator_idx)
    # Start with all fractions using largest denominator
    heap = [(arr[i] / arr[n - 1], i, n - 1) for i in range(n - 1)]
    heapq.heapify(heap)

    for _ in range(k):
        frac, num_idx, den_idx = heapq.heappop(heap)

        # If we can decrease denominator (increase fraction slightly)
        if den_idx - 1 > num_idx:
            new_frac = arr[num_idx] / arr[den_idx - 1]
            heapq.heappush(heap, (new_frac, num_idx, den_idx - 1))

    return [arr[num_idx], arr[den_idx]]


# Example usage
if __name__ == "__main__":
    # Merge K sorted arrays
    print("=== Merge K Sorted Arrays ===")
    arrays = [[1, 4, 7], [2, 5, 8], [3, 6, 9]]
    print(f"Arrays: {arrays}")
    print(f"Merged: {merge_k_sorted_arrays(arrays)}")

    # Smallest range
    print("\n=== Smallest Range ===")
    nums = [[4, 10, 15, 24, 26], [0, 9, 12, 20], [5, 18, 22, 30]]
    print(f"Lists: {nums}")
    print(f"Smallest range: {smallest_range(nums)}")

    # Kth smallest across arrays
    print("\n=== Kth Smallest ===")
    arrays = [[1, 3, 5], [2, 4, 6], [7, 8, 9]]
    print(f"5th smallest in {arrays}: {kth_smallest_in_m_sorted_arrays(arrays, 5)}")

    # Merge iterators
    print("\n=== Merge Iterators ===")

    def gen1():
        for x in [1, 4, 7]:
            yield x

    def gen2():
        for x in [2, 5, 8]:
            yield x

    def gen3():
        for x in [3, 6, 9]:
            yield x

    print(f"Merged generators: {merge_k_sorted_iterators([gen1(), gen2(), gen3()])}")

    # Prime fractions
    print("\n=== Kth Smallest Prime Fraction ===")
    arr = [1, 2, 3, 5]
    print(f"3rd smallest fraction from {arr}: {kth_smallest_prime_fraction(arr, 3)}")
```

## Common Patterns

### Pattern 1: Basic K-Way Merge
**When to use:** Combine K sorted sources into one sorted output.

**Approach:**
1. Initialize heap with first element from each source
2. Pop minimum, push next from same source
3. Repeat until all sources exhausted

**Example problems:** Merge K sorted lists/arrays, external sort

### Pattern 2: K-Way with Constraint
**When to use:** Merge while maintaining some property across all sources.

**Approach:**
1. Track both min and max in current window
2. Move pointer that has minimum
3. Update best answer as we go

**Example problems:** Smallest range covering K lists

### Pattern 3: Lazy K-Way Merge
**When to use:** Don't need all elements, just first K.

**Approach:**
1. Same heap structure
2. Stop after extracting K elements
3. Avoids processing entire input

**Example problems:** Kth smallest in sorted matrix, kth smallest pair sum

## Interview Tips

### Questions to Ask the Interviewer
- "Are all K sequences guaranteed to be sorted?"
- "Can sequences be empty?"
- "For linked lists, should I modify the original lists?"
- "Is K known in advance or dynamic?"

### Common Mistakes to Avoid
- Not handling empty sequences
- Forgetting to push next element after pop
- Incorrect tuple comparison (need tie-breaker)
- Memory issues with large K (iterator vs array)

### Optimization Opportunities
- For K=2, use simple two-pointer merge
- If sequences are similar length, divide-and-conquer can have better cache behavior
- Use iterators for memory efficiency with large sequences

### What Interviewers Look For
- Correct heap entry structure
- Proper handling of sequence exhaustion
- Understanding of O(n log K) vs alternatives
- Clean code for the merge loop

## Corner Cases

- **Empty input:** Return empty
- **Single sequence:** Return as-is
- **All sequences empty:** Return empty
- **One sequence empty:** Skip it, merge rest
- **K = 1:** No merging needed
- **Very large K:** Still O(log K) per operation
- **Duplicates across sequences:** Handled naturally

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Merge k Sorted Lists | Hard | [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists) | Classic K-way merge |
| Smallest Range Covering Elements from K Lists | Hard | [LeetCode 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists) | Merge with constraint |
| Kth Smallest Element in a Sorted Matrix | Medium | [LeetCode 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix) | 2D K-way |
| Find K Pairs with Smallest Sums | Medium | [LeetCode 373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums) | Virtual K-way |
| Kth Smallest Number in Multiplication Table | Hard | [LeetCode 668](https://leetcode.com/problems/kth-smallest-number-in-multiplication-table) | Binary search or heap |
| K-th Smallest Prime Fraction | Medium | [LeetCode 786](https://leetcode.com/problems/k-th-smallest-prime-fraction) | Fraction ordering |

### Recommended Practice Order
1. Start with "Merge K Sorted Lists" for core pattern
2. Move to "Smallest Range" for constrained merge
3. Practice "K Pairs Smallest Sums" for virtual sequences
4. Challenge with "Prime Fraction" for creative heap usage

## Related Topics

- [Min Heap](./02-min-heap.md) - Foundation for K-way merge
- [Top K Elements](./06-top-k-elements.md) - Related patterns
- [Linked Lists](../05-linked-lists/README.md) - For merge K lists
- [Sorting](../11-sorting/README.md) - External merge sort uses K-way
