# Max Heap

## Overview

A max heap is a complete binary tree where each parent node is greater than or equal to its children. The maximum element is always at the root, providing O(1) access to the largest element. While Python's `heapq` only provides a min heap implementation, we can achieve max heap behavior using the **negation trick**: negate values on insert and negate again on extract.

Max heaps are essential when you need repeated access to the maximum element—scenarios like finding the K smallest elements, implementing a "last stone weight" simulation, or building a max priority queue. The counterintuitive pattern is: use a max heap of size K for K smallest elements, and a min heap of size K for K largest elements.

Understanding the negation trick is crucial for Python interviews. It's a simple but error-prone technique—forgetting to negate on push or pop is a common bug. For complex objects, you might need custom comparison or wrapper classes.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Push (with negation) | O(log n) | O(1) | Same as min heap |
| Pop (with negation) | O(log n) | O(1) | Negate result |
| Peek (with negation) | O(1) | O(1) | Negate result |
| Build max heap | O(n) | O(1) | Negate all first |

**Analysis:**
- Same complexity as min heap—negation is O(1)
- Be careful: operations are the same, but values need transformation

## Key Concepts

### The Negation Trick

Python's heapq is a min heap. To get max heap behavior:
1. **Push:** Negate value before pushing: `heappush(heap, -value)`
2. **Pop:** Negate result after popping: `value = -heappop(heap)`
3. **Peek:** Negate when accessing: `max_val = -heap[0]`

```python
import heapq

# Max heap simulation
max_heap = []

# Push values (negate them)
heapq.heappush(max_heap, -5)
heapq.heappush(max_heap, -3)
heapq.heappush(max_heap, -8)

# Peek at maximum (negate back)
print(-max_heap[0])  # Output: 8

# Pop maximum (negate back)
print(-heapq.heappop(max_heap))  # Output: 8
```

### Tuple Comparison for Complex Objects

When heap elements are tuples, Python compares element by element. For max heap with tuples:

```python
import heapq

# For (priority, data) where we want max priority
max_heap = []
heapq.heappush(max_heap, (-priority, data))

# Extract
neg_priority, data = heapq.heappop(max_heap)
priority = -neg_priority
```

### Custom Wrapper Class

For more complex scenarios, create a wrapper class:

```python
import heapq


class MaxHeapItem:
    """Wrapper that inverts comparison for max heap behavior."""

    def __init__(self, val):
        self.val = val

    def __lt__(self, other):
        # Invert comparison: larger values come first
        return self.val > other.val

    def __eq__(self, other):
        return self.val == other.val


# Usage
max_heap = []
heapq.heappush(max_heap, MaxHeapItem(5))
heapq.heappush(max_heap, MaxHeapItem(3))
heapq.heappush(max_heap, MaxHeapItem(8))

max_val = heapq.heappop(max_heap).val  # Returns 8
```

### When to Use Max Heap vs Min Heap

| Goal | Use | Reason |
|------|-----|--------|
| K largest elements | Min heap (size K) | Evict smallest, keep K largest |
| K smallest elements | Max heap (size K) | Evict largest, keep K smallest |
| Process largest first | Max heap | Direct access to max |
| Process smallest first | Min heap | Direct access to min |
| Running maximum | Max heap | Track current max |
| Running minimum | Min heap | Track current min |

## Implementation

```python
import heapq
from typing import List, Optional, Any


class MaxHeap:
    """
    Max heap implementation using negation trick.

    All operations maintain the max heap property by negating values
    before storing and after retrieving.
    """

    def __init__(self, items: Optional[List[int]] = None):
        """
        Initialize max heap, optionally from existing list.

        Args:
            items: Optional list to initialize from

        Example:
            >>> h = MaxHeap([3, 1, 4, 1, 5])
            >>> h.peek()
            5
        """
        if items is None:
            self.heap = []
        else:
            # Negate all values and heapify
            self.heap = [-x for x in items]
            heapq.heapify(self.heap)

    def push(self, val: int) -> None:
        """
        Insert value into max heap.

        Time: O(log n)
        """
        heapq.heappush(self.heap, -val)

    def pop(self) -> int:
        """
        Remove and return maximum value.

        Time: O(log n)
        Raises: IndexError if empty
        """
        return -heapq.heappop(self.heap)

    def peek(self) -> int:
        """
        Return maximum value without removing.

        Time: O(1)
        Raises: IndexError if empty
        """
        return -self.heap[0]

    def push_pop(self, val: int) -> int:
        """
        Push value then pop maximum.

        Time: O(log n)
        """
        return -heapq.heappushpop(self.heap, -val)

    def replace(self, val: int) -> int:
        """
        Pop maximum then push value.

        Time: O(log n)
        Raises: IndexError if empty
        """
        return -heapq.heapreplace(self.heap, -val)

    def __len__(self) -> int:
        return len(self.heap)

    def __bool__(self) -> bool:
        return bool(self.heap)


def k_smallest_with_max_heap(nums: List[int], k: int) -> List[int]:
    """
    Find k smallest elements using max heap of size k.

    Key insight: Maintain max heap of size k. When new element is smaller
    than current max, replace max with new element.

    Args:
        nums: List of numbers
        k: Number of smallest elements to find

    Returns:
        List of k smallest elements (not necessarily sorted)

    Time: O(n log k)
    Space: O(k)

    Example:
        >>> k_smallest_with_max_heap([3, 1, 4, 1, 5, 9, 2, 6], 3)
        [1, 2, 1]
    """
    if k <= 0:
        return []
    if k >= len(nums):
        return nums[:]

    # Max heap (using negation)
    max_heap = []

    for num in nums:
        if len(max_heap) < k:
            heapq.heappush(max_heap, -num)
        elif num < -max_heap[0]:  # num is smaller than current max
            heapq.heapreplace(max_heap, -num)

    return [-x for x in max_heap]


def last_stone_weight(stones: List[int]) -> int:
    """
    Simulate stone smashing game using max heap.

    Rules:
    - Pick two heaviest stones
    - If equal weight, both destroyed
    - If different, lighter destroyed, heavier reduced by lighter weight
    - Return weight of last stone (or 0 if none)

    Args:
        stones: List of stone weights

    Returns:
        Weight of last remaining stone, or 0

    Time: O(n log n)
    Space: O(n)

    Example:
        >>> last_stone_weight([2, 7, 4, 1, 8, 1])
        1
    """
    if not stones:
        return 0
    if len(stones) == 1:
        return stones[0]

    # Create max heap using negation
    max_heap = [-s for s in stones]
    heapq.heapify(max_heap)

    while len(max_heap) > 1:
        # Get two heaviest stones
        stone1 = -heapq.heappop(max_heap)
        stone2 = -heapq.heappop(max_heap)

        if stone1 != stone2:
            # Push the difference back
            heapq.heappush(max_heap, -(stone1 - stone2))

    return -max_heap[0] if max_heap else 0


def find_k_largest(nums: List[int], k: int) -> List[int]:
    """
    Find k largest elements.

    Note: We use MIN heap of size k (not max heap).
    The min heap holds the k largest seen so far.
    Smaller elements get evicted.

    Args:
        nums: List of numbers
        k: Number of largest elements to find

    Returns:
        List of k largest elements (not necessarily sorted)

    Time: O(n log k)
    Space: O(k)

    Example:
        >>> find_k_largest([3, 1, 4, 1, 5, 9, 2, 6], 3)
        [5, 9, 6]
    """
    if k <= 0:
        return []
    if k >= len(nums):
        return nums[:]

    # Min heap of size k
    min_heap = []

    for num in nums:
        if len(min_heap) < k:
            heapq.heappush(min_heap, num)
        elif num > min_heap[0]:  # num is larger than current min
            heapq.heapreplace(min_heap, num)

    return min_heap


def k_largest_stream():
    """
    Example: Track k largest elements in a stream.

    Returns a class that can add elements and query k largest.
    """

    class KLargestStream:
        def __init__(self, k: int, initial: Optional[List[int]] = None):
            self.k = k
            self.min_heap = []

            if initial:
                for num in initial:
                    self.add(num)

        def add(self, num: int) -> int:
            """Add element and return kth largest."""
            if len(self.min_heap) < self.k:
                heapq.heappush(self.min_heap, num)
            elif num > self.min_heap[0]:
                heapq.heapreplace(self.min_heap, num)

            return self.min_heap[0] if len(self.min_heap) == self.k else -1

        def get_kth_largest(self) -> int:
            """Return kth largest, or -1 if fewer than k elements."""
            return self.min_heap[0] if len(self.min_heap) == self.k else -1

    return KLargestStream


# Example usage
if __name__ == "__main__":
    # Max heap operations
    max_heap = MaxHeap([5, 3, 8, 1, 2])
    print(f"Initial max heap, max = {max_heap.peek()}")  # 8

    max_heap.push(10)
    print(f"After push(10), max = {max_heap.peek()}")  # 10

    print(f"Pop: {max_heap.pop()}")  # 10
    print(f"New max: {max_heap.peek()}")  # 8

    # K smallest with max heap
    nums = [3, 1, 4, 1, 5, 9, 2, 6]
    print(f"\n3 smallest of {nums}: {k_smallest_with_max_heap(nums, 3)}")

    # Last stone weight
    stones = [2, 7, 4, 1, 8, 1]
    print(f"\nLast stone weight of {stones}: {last_stone_weight(stones)}")

    # K largest (uses min heap!)
    print(f"\n3 largest of {nums}: {find_k_largest(nums, 3)}")
```

## Common Patterns

### Pattern 1: K Smallest with Max Heap
**When to use:** Find K smallest elements, especially in streaming scenarios.

**Approach:**
1. Maintain max heap of size K
2. For each new element, if smaller than max, replace max
3. Heap always contains K smallest seen so far

**Example problems:** K closest points, K smallest pairs

### Pattern 2: Simulation with Max Heap
**When to use:** Game or simulation requiring repeated access to maximum.

**Approach:**
1. Build max heap from initial state
2. Extract max, process, potentially push back modified value
3. Continue until termination condition

**Example problems:** Last stone weight, reduce array size to half

### Pattern 3: Running Maximum
**When to use:** Track maximum element as elements are added.

**Approach:**
1. Push each new element with negation
2. Peek at max with negation
3. Handle removals if needed (lazy deletion)

**Example problems:** Sliding window maximum (with lazy deletion)

## Interview Tips

### Questions to Ask the Interviewer
- "Should I implement max heap from scratch or can I use negation trick?"
- "Are there edge cases with negative numbers I should handle?"
- "Is it a stream or fixed input?"

### Common Mistakes to Avoid
- Forgetting to negate on push OR pop (must do both)
- Using max heap for K largest (should use min heap)
- Double negation errors with negative input numbers
- Not handling empty heap cases

### Optimization Opportunities
- heappushpop is faster than push + pop separately
- heapreplace is faster than pop + push (for maintaining size)
- For mixed operations, batch when possible

### What Interviewers Look For
- Correct application of negation trick
- Understanding when to use max vs min heap
- Clean handling of the inversion
- Proper edge case handling

## Corner Cases

- **Empty input:** Return 0 or empty as appropriate
- **Single element:** Return that element
- **All equal values:** Works correctly
- **Negative numbers:** Extra care with negation: -(-5) = 5
- **Very large/small values:** No overflow in Python
- **K = 0:** Return empty result
- **K > n:** Return all elements

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Last Stone Weight | Easy | [LeetCode 1046](https://leetcode.com/problems/last-stone-weight) | Classic max heap simulation |
| Kth Largest Element in an Array | Medium | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array) | Min heap of size K |
| K Closest Points to Origin | Medium | [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin) | Max heap for K smallest |
| Reduce Array Size to Half | Medium | [LeetCode 1338](https://leetcode.com/problems/reduce-array-size-to-the-half) | Greedy with max heap |
| Maximum Score from Removing Stones | Medium | [LeetCode 1753](https://leetcode.com/problems/maximum-score-from-removing-stones) | Greedy selection |

### Recommended Practice Order
1. Start with "Last Stone Weight" for basic max heap usage
2. Move to "Kth Largest" to understand min heap for K largest
3. Practice "K Closest Points" for the K smallest pattern

## Related Topics

- [Min Heap](./02-min-heap.md) - Foundation for max heap trick
- [Top K Elements](./06-top-k-elements.md) - Detailed K largest/smallest patterns
- [Two Heaps Pattern](./07-two-heaps-pattern.md) - Combining min and max heaps
- [Heap Basics](./01-heap-basics.md) - Fundamental concepts
