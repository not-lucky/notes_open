# Priority Queue Introduction

## Overview

A priority queue is an abstract data type where each element has an associated priority, and elements are served based on their priority rather than their insertion order. Unlike regular queues (FIFO), a priority queue always provides the highest (or lowest) priority element first.

Priority queues are typically implemented using heaps, which provide efficient O(log n) insertion and O(log n) extraction of the highest priority element. The concept is fundamental to many algorithms including Dijkstra's shortest path, Huffman coding, and task scheduling systems.

In interviews, understanding the priority queue interface is essential even when using built-in implementations. This topic covers the concept and interface; the detailed heap implementation is covered in the [Heaps](../09-heaps/README.md) section.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Insert (push/heappush) | O(log n) | O(1) |
| Get min/max (peek) | O(1) | O(1) |
| Extract min/max (pop/heappop) | O(log n) | O(1) |
| Build from n elements | O(n) | O(n) |
| Search | O(n) | O(1) |
| Overall space | - | O(n) |

**Analysis:**
- Heap-based implementation maintains a complete binary tree property
- Insert and extract involve "bubbling" elements up or down the tree
- Peeking is O(1) because min/max is always at the root
- Heapify (build) is O(n) using bottom-up construction

## Key Concepts

### Priority Queue vs Regular Queue

| Feature | Regular Queue | Priority Queue |
|---------|---------------|----------------|
| Order | FIFO (First-In-First-Out) | By priority |
| Get next | Oldest element | Highest priority element |
| Insert | O(1) | O(log n) |
| Use case | BFS, scheduling | Dijkstra, top-k, merging |

### Min-Heap vs Max-Heap

- **Min-Heap:** Smallest element has highest priority (default in Python's `heapq`)
- **Max-Heap:** Largest element has highest priority (negate values in Python)

```python
import heapq

# Min-heap (default)
min_heap = [3, 1, 4, 1, 5]
heapq.heapify(min_heap)
heapq.heappop(min_heap)  # Returns 1 (smallest)

# Max-heap (negate values)
max_heap = [-3, -1, -4, -1, -5]
heapq.heapify(max_heap)
-heapq.heappop(max_heap)  # Returns 5 (largest)
```

### Common Interface

Most priority queue implementations provide:
- `push(item)` / `insert(item)` - Add element
- `pop()` / `extract()` - Remove and return highest priority element
- `peek()` / `top()` - Return highest priority without removing
- `is_empty()` - Check if queue is empty

## Implementation

### Using Python's heapq

```python
import heapq
from typing import List, Tuple, Any


class PriorityQueue:
    """
    Priority queue wrapper around heapq.

    Provides a cleaner interface than raw heapq functions.
    Uses min-heap by default (smallest = highest priority).
    """

    def __init__(self):
        """Initialize empty priority queue."""
        self._heap: List[Any] = []

    def push(self, item: Any) -> None:
        """
        Add item to priority queue.

        Args:
            item: Item to add (must be comparable)

        Time: O(log n)
        """
        heapq.heappush(self._heap, item)

    def pop(self) -> Any:
        """
        Remove and return smallest item.

        Returns:
            Smallest item in queue

        Raises:
            IndexError: If queue is empty

        Time: O(log n)
        """
        if self.is_empty():
            raise IndexError("Pop from empty priority queue")
        return heapq.heappop(self._heap)

    def peek(self) -> Any:
        """
        Return smallest item without removing.

        Returns:
            Smallest item in queue

        Raises:
            IndexError: If queue is empty

        Time: O(1)
        """
        if self.is_empty():
            raise IndexError("Peek from empty priority queue")
        return self._heap[0]

    def is_empty(self) -> bool:
        """Check if queue is empty. Time: O(1)."""
        return len(self._heap) == 0

    def __len__(self) -> int:
        """Return number of items."""
        return len(self._heap)


# Example usage
pq = PriorityQueue()
pq.push(3)
pq.push(1)
pq.push(4)
print(pq.pop())  # 1
print(pq.pop())  # 3
print(pq.pop())  # 4
```

### Priority Queue with Custom Priority

```python
import heapq
from typing import List, Tuple, Any


def merge_k_sorted_lists(lists: List[List[int]]) -> List[int]:
    """
    Merge k sorted lists using priority queue.

    Uses heap to always get the smallest element across all lists.

    Args:
        lists: List of sorted lists

    Returns:
        Single merged sorted list

    Time: O(n log k) where n = total elements, k = number of lists
    Space: O(k) for the heap

    Example:
        >>> merge_k_sorted_lists([[1,4,5], [1,3,4], [2,6]])
        [1, 1, 2, 3, 4, 4, 5, 6]
    """
    result = []
    heap: List[Tuple[int, int, int]] = []  # (value, list_index, element_index)

    # Initialize heap with first element of each list
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))

    while heap:
        val, list_idx, elem_idx = heapq.heappop(heap)
        result.append(val)

        # If there's a next element in this list, add it
        if elem_idx + 1 < len(lists[list_idx]):
            next_val = lists[list_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, list_idx, elem_idx + 1))

    return result


def top_k_frequent(nums: List[int], k: int) -> List[int]:
    """
    Find k most frequent elements.

    Uses min-heap of size k to track top k elements.

    Args:
        nums: Input array
        k: Number of top frequent elements to return

    Returns:
        List of k most frequent elements

    Time: O(n log k)
    Space: O(n) for frequency map

    Example:
        >>> top_k_frequent([1,1,1,2,2,3], 2)
        [1, 2]
    """
    from collections import Counter

    freq = Counter(nums)

    # Use min-heap to keep top k
    # Heap contains (frequency, element)
    heap: List[Tuple[int, int]] = []

    for num, count in freq.items():
        heapq.heappush(heap, (count, num))
        if len(heap) > k:
            heapq.heappop(heap)  # Remove smallest frequency

    return [num for count, num in heap]
```

### Max Priority Queue

```python
import heapq
from typing import List, Any


class MaxPriorityQueue:
    """
    Max priority queue (largest element has highest priority).

    Negates values internally to use min-heap as max-heap.
    """

    def __init__(self):
        """Initialize empty max priority queue."""
        self._heap: List[int] = []

    def push(self, item: int) -> None:
        """Add item. Time: O(log n)."""
        heapq.heappush(self._heap, -item)

    def pop(self) -> int:
        """Remove and return largest item. Time: O(log n)."""
        if self.is_empty():
            raise IndexError("Pop from empty priority queue")
        return -heapq.heappop(self._heap)

    def peek(self) -> int:
        """Return largest item without removing. Time: O(1)."""
        if self.is_empty():
            raise IndexError("Peek from empty priority queue")
        return -self._heap[0]

    def is_empty(self) -> bool:
        """Check if queue is empty."""
        return len(self._heap) == 0
```

## Common Patterns

### Pattern 1: Top K Elements
**When to use:** Find k largest/smallest/most frequent elements

**Approach:**
1. Use min-heap of size k for top k largest
2. Use max-heap of size k for top k smallest
3. Each element: push, then pop if size > k

**Example problems:** Top K Frequent Elements, Kth Largest Element, K Closest Points

### Pattern 2: Merge K Sorted Sequences
**When to use:** Merge multiple sorted lists/streams

**Approach:**
1. Add first element from each sequence to heap
2. Pop smallest, add next from that sequence
3. Repeat until heap is empty

**Example problems:** Merge K Sorted Lists, Smallest Range Covering K Lists

### Pattern 3: Shortest Path (Dijkstra's)
**When to use:** Find shortest path in weighted graph

**Approach:**
1. Priority queue ordered by distance
2. Pop node with smallest distance
3. Update neighbors' distances, push to heap
4. Skip if already processed with shorter distance

**Example problems:** Network Delay Time, Cheapest Flights Within K Stops

## Interview Tips

### Questions to Ask the Interviewer
- Should I optimize for smallest or largest (min vs max heap)?
- Can I use the built-in heapq module?
- Are there ties in priority? How should they be handled?

### Common Mistakes to Avoid
- Forgetting that Python's heapq is a min-heap
- Using regular list operations instead of heapq functions after heapify
- Not handling the case where you need custom comparison

### Optimization Opportunities
- Use `heapq.nlargest(k, items)` / `heapq.nsmallest(k, items)` for one-time queries
- For top-k, maintain heap of size k instead of n
- Use `heapq.heapreplace` (pop then push) for efficiency

### What Interviewers Look For
- Understanding when priority queue is the right tool
- Correct handling of min vs max heap
- Ability to use custom priority (tuples, negation)

## Corner Cases

- **Empty queue:** Pop/peek operations should handle gracefully
- **Single element:** Should work correctly
- **All same priority:** Elements may come out in any order (not stable)
- **Negative numbers:** Work fine with heapq
- **Tuples as elements:** Compared lexicographically

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Kth Largest Element in Array | Medium | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array) | Top k pattern |
| Top K Frequent Elements | Medium | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements) | Frequency + heap |
| Merge K Sorted Lists | Hard | [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists) | Classic merge pattern |
| Find Median from Data Stream | Hard | [LeetCode 295](https://leetcode.com/problems/find-median-from-data-stream) | Two heaps |
| Task Scheduler | Medium | [LeetCode 621](https://leetcode.com/problems/task-scheduler) | Greedy with max heap |

### Recommended Practice Order
1. Start with "Kth Largest Element" to understand basic heap usage
2. Move to "Top K Frequent Elements" for custom priorities
3. Master "Merge K Sorted Lists" for the merge pattern

## Related Topics

- [Heaps](../09-heaps/README.md) - Detailed heap implementation and theory
- [Queue Basics](./01-queue-basics.md) - Standard FIFO queue
- [Graphs](../10-graphs/README.md) - Dijkstra's algorithm using priority queue
- [Sorting](../11-sorting/README.md) - Heap sort algorithm
