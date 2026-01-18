# Top K Elements Pattern

## Overview

The Top K Elements pattern efficiently finds the k largest, smallest, or most frequent elements from a collection. Instead of sorting the entire collection (O(n log n)), we use a heap of size k to achieve O(n log k) time complexity.

The key insight is that a min-heap of size k naturally maintains the k largest elements seen so far. When a new element is larger than the heap's minimum, we replace the minimum. The same logic inverted (max-heap) works for k smallest.

Top K problems are interview favorites because they test understanding of heaps, trade-offs between time and space, and the ability to choose the right data structure for the problem.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Heap of size k | O(n log k) | O(k) | Optimal for streaming |
| Full sort | O(n log n) | O(n) | Simple but slower |
| Quickselect | O(n) average | O(1) | Fastest for single k |
| Bucket sort | O(n) | O(n) | For frequency problems |

**Analysis:**
- Heap approach: each of n elements may trigger O(log k) heap operation
- Space is O(k) for the heap
- Quickselect is O(n²) worst case but O(n) average
- For k close to n, sorting may be simpler

## Key Concepts

### Min-Heap for K Largest
Keep a min-heap of size k. The heap always contains the k largest elements seen so far. The smallest of these (heap top) is the kth largest overall.

### Max-Heap for K Smallest
Invert the logic: keep a max-heap of size k. The largest element (heap top) is the kth smallest overall.

### Frequency Counting
For "most frequent k elements," first count frequencies with a hashmap, then apply top-k on the frequencies. Can also use bucket sort for O(n) solution.

## Implementation

```python
import heapq
from collections import Counter


def find_k_largest(nums: list[int], k: int) -> list[int]:
    """
    Find k largest elements using min-heap of size k.

    Args:
        nums: Input array
        k: Number of largest elements to find

    Returns:
        List of k largest elements

    Example:
        >>> find_k_largest([3, 2, 1, 5, 6, 4], 2)
        [5, 6]
    """
    # Min-heap of size k
    heap = []

    for num in nums:
        if len(heap) < k:
            heapq.heappush(heap, num)
        elif num > heap[0]:
            heapq.heapreplace(heap, num)  # Pop and push in one operation

    return heap


def kth_largest(nums: list[int], k: int) -> int:
    """
    Find the kth largest element.

    Args:
        nums: Input array
        k: Position from largest

    Returns:
        The kth largest element

    Example:
        >>> kth_largest([3, 2, 3, 1, 2, 4, 5, 5, 6], 4)
        4
    """
    heap = []

    for num in nums:
        heapq.heappush(heap, num)
        if len(heap) > k:
            heapq.heappop(heap)

    return heap[0]


def top_k_frequent(nums: list[int], k: int) -> list[int]:
    """
    Find k most frequent elements.

    Args:
        nums: Input array
        k: Number of most frequent to find

    Returns:
        List of k most frequent elements

    Example:
        >>> top_k_frequent([1, 1, 1, 2, 2, 3], 2)
        [1, 2]
    """
    # Count frequencies
    count = Counter(nums)

    # Min-heap of size k based on frequency
    heap = []

    for num, freq in count.items():
        heapq.heappush(heap, (freq, num))
        if len(heap) > k:
            heapq.heappop(heap)

    return [num for freq, num in heap]
```

### Variations

```python
def top_k_frequent_bucket(nums: list[int], k: int) -> list[int]:
    """
    O(n) solution using bucket sort on frequencies.
    """
    count = Counter(nums)
    n = len(nums)

    # Buckets: index = frequency, value = list of numbers with that frequency
    buckets = [[] for _ in range(n + 1)]
    for num, freq in count.items():
        buckets[freq].append(num)

    # Collect k elements from highest frequency buckets
    result = []
    for freq in range(n, 0, -1):
        for num in buckets[freq]:
            result.append(num)
            if len(result) == k:
                return result

    return result


def k_closest_points(points: list[list[int]], k: int) -> list[list[int]]:
    """
    Find k closest points to origin.
    Use max-heap to track k smallest distances.
    """
    # Max-heap (negate distances) of size k
    heap = []

    for x, y in points:
        dist = -(x * x + y * y)  # Negate for max-heap behavior

        if len(heap) < k:
            heapq.heappush(heap, (dist, [x, y]))
        elif dist > heap[0][0]:  # Closer than current farthest
            heapq.heapreplace(heap, (dist, [x, y]))

    return [point for dist, point in heap]


def kth_smallest_in_sorted_matrix(matrix: list[list[int]], k: int) -> int:
    """
    Find kth smallest in row-wise and column-wise sorted matrix.
    Use min-heap with matrix positions.
    """
    n = len(matrix)
    # Heap of (value, row, col)
    heap = [(matrix[0][0], 0, 0)]
    visited = {(0, 0)}

    for _ in range(k):
        val, row, col = heapq.heappop(heap)

        # This is the kth smallest when k iterations done
        if _ == k - 1:
            return val

        # Add right neighbor
        if col + 1 < n and (row, col + 1) not in visited:
            heapq.heappush(heap, (matrix[row][col + 1], row, col + 1))
            visited.add((row, col + 1))

        # Add bottom neighbor
        if row + 1 < n and (row + 1, col) not in visited:
            heapq.heappush(heap, (matrix[row + 1][col], row + 1, col))
            visited.add((row + 1, col))

    return -1


def reorganize_string(s: str) -> str:
    """
    Reorganize string so no two adjacent chars are same.
    Uses max-heap to always place most frequent char.
    """
    count = Counter(s)

    # Max-heap of (-frequency, char)
    heap = [(-freq, char) for char, freq in count.items()]
    heapq.heapify(heap)

    result = []
    prev_freq, prev_char = 0, ''

    while heap:
        freq, char = heapq.heappop(heap)
        result.append(char)

        # Re-add previous character if still has count
        if prev_freq < 0:
            heapq.heappush(heap, (prev_freq, prev_char))

        # Update previous
        prev_freq = freq + 1  # Decrease count (freq is negative)
        prev_char = char

    return ''.join(result) if len(result) == len(s) else ""


class KthLargestStream:
    """
    Kth largest element in a stream.
    """
    def __init__(self, k: int, nums: list[int]):
        self.k = k
        self.heap = []
        for num in nums:
            self.add(num)

    def add(self, val: int) -> int:
        heapq.heappush(self.heap, val)
        if len(self.heap) > self.k:
            heapq.heappop(self.heap)
        return self.heap[0]
```

## Common Patterns

### Pattern 1: K Largest/Smallest Elements
**When to use:** Find k extreme elements from collection

**Approach:**
1. Use min-heap for k largest, max-heap for k smallest
2. Maintain heap of size k
3. Update heap as you scan elements

**Example problems:** Kth Largest Element, K Closest Points

### Pattern 2: K Most Frequent
**When to use:** Find k elements with highest frequency

**Approach:**
1. Count frequencies with hashmap
2. Apply top-k pattern on frequencies
3. Or use bucket sort for O(n)

**Example problems:** Top K Frequent Elements, Top K Frequent Words

### Pattern 3: Streaming Top K
**When to use:** Maintain top k while elements arrive continuously

**Approach:**
1. Keep heap of size k
2. For each new element, compare with heap top
3. Replace if new element qualifies

**Example problems:** Kth Largest Element in Stream

### Pattern 4: Scheduling/Reorganization
**When to use:** Process elements by priority/frequency

**Approach:**
1. Use heap to always get highest priority element
2. Track "cooling" or constraints
3. Re-add elements to heap after constraint satisfied

**Example problems:** Reorganize String, Task Scheduler

## Interview Tips

### Questions to Ask the Interviewer
- What's the relationship between k and n?
- Is this a one-time query or streaming?
- How should ties be handled?
- What if k > number of unique elements?

### Common Mistakes to Avoid
- Using wrong heap type (min vs max)
- Forgetting Python heapq is min-heap only
- Not handling k > n case
- Off-by-one when extracting elements

### Optimization Opportunities
- For k << n, heap is much faster than sorting
- For k close to n, just sort
- Bucket sort for frequency problems gives O(n)
- Quickselect for single kth element in-place

### What Interviewers Look For
- Understanding of when heap is the right tool
- Correct heap size maintenance
- Clean handling of Python's min-heap limitation
- Awareness of alternative approaches and trade-offs

## Corner Cases

- **k = 0:** Return empty result
- **k >= n:** Return all elements
- **All same elements:** Frequency is n
- **Negative numbers:** Heap works correctly
- **Streaming with deletions:** More complex heap management
- **Ties in frequency:** May need to break ties somehow

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Kth Largest Element | Medium | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array) | Classic top-k |
| Top K Frequent Elements | Medium | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements) | Frequency counting |
| K Closest Points to Origin | Medium | [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin) | Distance metric |
| Kth Largest in Stream | Easy | [LeetCode 703](https://leetcode.com/problems/kth-largest-element-in-a-stream) | Streaming variant |
| Top K Frequent Words | Medium | [LeetCode 692](https://leetcode.com/problems/top-k-frequent-words) | With tie-breaking |
| Reorganize String | Medium | [LeetCode 767](https://leetcode.com/problems/reorganize-string) | Greedy with heap |
| Task Scheduler | Medium | [LeetCode 621](https://leetcode.com/problems/task-scheduler) | Scheduling variant |

### Recommended Practice Order
1. Start with Kth Largest Element for basic pattern
2. Practice Top K Frequent Elements for frequency variant
3. Master K Closest Points for custom comparator
4. Challenge with Reorganize String

## Related Topics

- [Heaps](../09-heaps/README.md) - Heap fundamentals
- [Hashing](../04-hashing/README.md) - Frequency counting
- [Sorting](../11-sorting/README.md) - Alternative approach
- [Two Heaps Pattern](./09-two-heaps-pattern.md) - Related pattern
- [Quickselect](../12-searching/03-quickselect.md) - O(n) alternative
