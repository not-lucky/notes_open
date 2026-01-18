# K-Way Merge Pattern

## Overview

The K-way merge pattern efficiently merges k sorted lists or arrays into a single sorted output. Instead of repeatedly merging pairs (which is less efficient), we use a min-heap to always get the globally smallest element across all k lists.

The key insight is that the next element in the merged output must be the minimum of all current front elements from each list. A heap of size k can find this minimum in O(log k) time.

K-way merge appears in problems involving multiple sorted sources, external sorting, and streaming data from multiple channels. It's essential for understanding merge sort's extension to k sources.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Merge k lists | O(n log k) | O(k) | n = total elements |
| Find kth smallest | O(k log k + k log k) | O(k) | Initial + k pops |
| Smallest range | O(n log k) | O(k) | Process all elements |

**Analysis:**
- Each of n total elements is pushed/popped from heap once: O(n log k)
- Heap always has at most k elements (one per list)
- Much better than pairwise merging which is O(n log k) but with different constant

## Key Concepts

### Heap Entry Structure
Each heap entry contains: the current value, which list it came from, and the index within that list. When we pop an element, we push the next element from the same list.

### Initialization
Push the first element from each list into the heap. Handle empty lists gracefully.

### Termination
When the heap is empty, all elements have been processed. Alternative: stop when we've found what we need (kth smallest, smallest range, etc.).

## Implementation

```python
import heapq
from typing import Optional


class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


def merge_k_sorted_lists(lists: list[Optional[ListNode]]) -> Optional[ListNode]:
    """
    Merge k sorted linked lists into one sorted list.

    Args:
        lists: List of k sorted linked list heads

    Returns:
        Head of merged sorted list

    Example:
        >>> # [[1,4,5], [1,3,4], [2,6]]
        >>> merge_k_sorted_lists([l1, l2, l3])
        >>> # [1,1,2,3,4,4,5,6]
    """
    # Min-heap of (value, list_index, node)
    # list_index is for tie-breaking (avoid comparing ListNode objects)
    heap = []

    # Initialize heap with first element from each list
    for i, head in enumerate(lists):
        if head:
            heapq.heappush(heap, (head.val, i, head))

    dummy = ListNode()
    current = dummy

    while heap:
        val, list_idx, node = heapq.heappop(heap)

        # Add to result
        current.next = node
        current = current.next

        # Push next element from same list
        if node.next:
            heapq.heappush(heap, (node.next.val, list_idx, node.next))

    return dummy.next


def merge_k_sorted_arrays(arrays: list[list[int]]) -> list[int]:
    """
    Merge k sorted arrays into one sorted array.

    Args:
        arrays: List of k sorted arrays

    Returns:
        Merged sorted array
    """
    result = []
    # Heap of (value, array_index, element_index)
    heap = []

    # Initialize with first element from each array
    for i, arr in enumerate(arrays):
        if arr:
            heapq.heappush(heap, (arr[0], i, 0))

    while heap:
        val, arr_idx, elem_idx = heapq.heappop(heap)
        result.append(val)

        # Push next element from same array
        if elem_idx + 1 < len(arrays[arr_idx]):
            next_val = arrays[arr_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, arr_idx, elem_idx + 1))

    return result
```

### Variations

```python
def kth_smallest_in_sorted_arrays(arrays: list[list[int]], k: int) -> int:
    """
    Find kth smallest element across k sorted arrays.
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

    return -1  # k is larger than total elements


def smallest_range_covering_k_lists(nums: list[list[int]]) -> list[int]:
    """
    Find smallest range [a, b] such that at least one number
    from each list is in range.
    """
    heap = []
    current_max = float('-inf')

    # Initialize with first element from each list
    for i, arr in enumerate(nums):
        heapq.heappush(heap, (arr[0], i, 0))
        current_max = max(current_max, arr[0])

    best_range = [float('-inf'), float('inf')]

    while len(heap) == len(nums):
        current_min, list_idx, elem_idx = heapq.heappop(heap)

        # Check if this range is better
        if current_max - current_min < best_range[1] - best_range[0]:
            best_range = [current_min, current_max]

        # Push next element from same list
        if elem_idx + 1 < len(nums[list_idx]):
            next_val = nums[list_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, list_idx, elem_idx + 1))
            current_max = max(current_max, next_val)
        else:
            break  # One list exhausted, can't improve

    return best_range


def find_k_pairs_with_smallest_sums(nums1: list[int], nums2: list[int],
                                     k: int) -> list[list[int]]:
    """
    Find k pairs with smallest sums from two sorted arrays.
    """
    if not nums1 or not nums2:
        return []

    result = []
    # Heap of (sum, index1, index2)
    heap = [(nums1[0] + nums2[0], 0, 0)]
    visited = {(0, 0)}

    while heap and len(result) < k:
        _, i, j = heapq.heappop(heap)
        result.append([nums1[i], nums2[j]])

        # Try (i+1, j)
        if i + 1 < len(nums1) and (i + 1, j) not in visited:
            heapq.heappush(heap, (nums1[i + 1] + nums2[j], i + 1, j))
            visited.add((i + 1, j))

        # Try (i, j+1)
        if j + 1 < len(nums2) and (i, j + 1) not in visited:
            heapq.heappush(heap, (nums1[i] + nums2[j + 1], i, j + 1))
            visited.add((i, j + 1))

    return result


def kth_smallest_in_multiplication_table(m: int, n: int, k: int) -> int:
    """
    Find kth smallest in m x n multiplication table.
    Use binary search on value (not k-way merge due to size).
    """
    def count_less_equal(x: int) -> int:
        count = 0
        for i in range(1, m + 1):
            count += min(x // i, n)
        return count

    left, right = 1, m * n

    while left < right:
        mid = left + (right - left) // 2
        if count_less_equal(mid) < k:
            left = mid + 1
        else:
            right = mid

    return left


class MergeKSortedIterators:
    """
    Iterator that merges k sorted iterators.
    Useful for external sorting or streaming.
    """
    def __init__(self, iterators):
        self.heap = []
        for i, it in enumerate(iterators):
            try:
                val = next(it)
                heapq.heappush(self.heap, (val, i, it))
            except StopIteration:
                pass

    def __iter__(self):
        return self

    def __next__(self):
        if not self.heap:
            raise StopIteration

        val, idx, it = heapq.heappop(self.heap)

        try:
            next_val = next(it)
            heapq.heappush(self.heap, (next_val, idx, it))
        except StopIteration:
            pass

        return val
```

## Common Patterns

### Pattern 1: Merge K Sorted Collections
**When to use:** Combine k sorted lists/arrays into one sorted output

**Approach:**
1. Initialize heap with first element from each list
2. Pop minimum, add to result
3. Push next element from same list
4. Continue until heap empty

**Example problems:** Merge K Sorted Lists, Merge K Sorted Arrays

### Pattern 2: Kth Smallest from K Sources
**When to use:** Find kth smallest without fully merging

**Approach:**
1. Initialize heap like merge
2. Pop k times to get kth smallest
3. No need to process remaining elements

**Example problems:** Kth Smallest in Sorted Matrix, Kth Smallest Sum

### Pattern 3: Smallest Range Covering K Lists
**When to use:** Find minimum range containing one element from each list

**Approach:**
1. Track both min (heap top) and max (maintained separately)
2. Move forward in list that has minimum
3. Update best range when all lists represented

**Example problems:** Smallest Range Covering Elements from K Lists

### Pattern 4: K Pairs with Smallest Sums
**When to use:** Generate pairs from two sorted arrays by sum order

**Approach:**
1. Start with (0, 0) pair
2. For each popped pair, try incrementing each index
3. Use visited set to avoid duplicates

**Example problems:** Find K Pairs with Smallest Sums, Kth Smallest Sum

## Interview Tips

### Questions to Ask the Interviewer
- Are all lists guaranteed to be sorted?
- Can lists be empty?
- Should I return a new list or modify existing?
- What's the relationship between k and total elements?

### Common Mistakes to Avoid
- Not handling empty lists during initialization
- Forgetting to check if there's a next element before pushing
- Comparing objects in heap without proper tie-breaking
- Off-by-one when finding kth element

### Optimization Opportunities
- For very long lists, consider lazy evaluation
- For k close to total, might be faster to sort all
- Use iterators for memory efficiency with streaming
- Binary search on value for implicit sorted structures

### What Interviewers Look For
- Understanding of why heap is efficient here
- Correct heap entry structure (value, source, index)
- Proper handling of list exhaustion
- Clean, modular code

## Corner Cases

- **Empty list in input:** Skip during initialization
- **All lists empty:** Return empty result
- **Single list:** Just return it (or its copy)
- **Lists of different lengths:** Handle exhaustion properly
- **k larger than total elements:** Return all or error
- **Duplicate values:** Works correctly with proper tie-breaking

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Merge K Sorted Lists | Hard | [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists) | Classic k-way merge |
| Kth Smallest in Sorted Matrix | Medium | [LeetCode 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix) | Matrix as k lists |
| Smallest Range Covering K Lists | Hard | [LeetCode 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists) | Track range |
| Find K Pairs with Smallest Sums | Medium | [LeetCode 373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums) | Pair generation |
| Merge Sorted Array | Easy | [LeetCode 88](https://leetcode.com/problems/merge-sorted-array) | Two-way merge (simpler) |
| Ugly Number II | Medium | [LeetCode 264](https://leetcode.com/problems/ugly-number-ii) | Generate by merging |

### Recommended Practice Order
1. Start with Merge K Sorted Lists for basic pattern
2. Practice Kth Smallest in Matrix for early termination
3. Master Find K Pairs for pair generation
4. Challenge with Smallest Range Covering K Lists

## Related Topics

- [Heaps](../09-heaps/README.md) - Foundation data structure
- [Linked Lists](../05-linked-lists/README.md) - Common application domain
- [Sorting](../11-sorting/README.md) - Merge sort relation
- [Top K Elements Pattern](./12-top-k-elements-pattern.md) - Related heap pattern
