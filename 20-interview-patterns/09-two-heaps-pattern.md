# Two Heaps Pattern

## Overview

The two heaps pattern uses a max-heap and a min-heap together to efficiently track median or partition elements into two balanced groups. The max-heap holds the smaller half of elements, and the min-heap holds the larger half.

By maintaining both heaps at roughly equal size, we can find the median in O(1) time and add elements in O(log n) time. The pattern extends beyond median to any problem requiring efficient access to elements around a partition point.

Two heaps is a clever pattern that appears in streaming median problems, scheduling, and balanced partitioning. It demonstrates understanding of heap data structures and creative use of complementary data structures.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Add element | O(log n) | O(n) | Heap insertion + rebalancing |
| Find median | O(1) | O(n) | Access heap tops |
| Remove element | O(n) | O(n) | Linear search in heap |
| With lazy removal | O(log n) | O(n) | Delayed removal technique |

**Analysis:**
- Insertion is O(log n) for heap operations
- Finding median is O(1) - just look at heap tops
- Space is O(n) to store all elements
- Rebalancing is O(log n) when moving element between heaps

## Key Concepts

### Max-Heap for Lower Half
Store smaller half of elements in a max-heap. The top of this heap is the largest of the small elements, giving us quick access to the median candidate from the left side.

### Min-Heap for Upper Half
Store larger half of elements in a min-heap. The top of this heap is the smallest of the large elements, giving us the median candidate from the right side.

### Balancing Heaps
After each insertion, ensure heaps differ in size by at most 1. If one heap grows too large, move its top element to the other heap.

## Implementation

```python
import heapq


class MedianFinder:
    """
    Find median from a data stream efficiently.

    Example:
        >>> mf = MedianFinder()
        >>> mf.addNum(1)
        >>> mf.addNum(2)
        >>> mf.findMedian()
        1.5
        >>> mf.addNum(3)
        >>> mf.findMedian()
        2.0
    """

    def __init__(self):
        # Max heap for smaller half (invert values for max heap behavior)
        self.small = []  # max heap (store negatives)
        # Min heap for larger half
        self.large = []  # min heap

    def addNum(self, num: int) -> None:
        """Add a number to the data structure."""
        # Always add to small first
        heapq.heappush(self.small, -num)

        # Balance: largest of small should <= smallest of large
        if self.large and -self.small[0] > self.large[0]:
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)

        # Balance sizes: small can have at most 1 more than large
        if len(self.small) > len(self.large) + 1:
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
        elif len(self.large) > len(self.small):
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -val)

    def findMedian(self) -> float:
        """Return the median of all elements."""
        if len(self.small) > len(self.large):
            return -self.small[0]
        return (-self.small[0] + self.large[0]) / 2


def find_sliding_window_median(nums: list[int], k: int) -> list[float]:
    """
    Find median for each sliding window of size k.

    Uses two heaps with lazy removal.

    Args:
        nums: Input array
        k: Window size

    Returns:
        List of medians for each window position
    """
    from collections import defaultdict

    small = []  # max heap (negatives)
    large = []  # min heap
    to_remove = defaultdict(int)  # Count of elements to remove

    def add(num):
        if not small or num <= -small[0]:
            heapq.heappush(small, -num)
        else:
            heapq.heappush(large, num)

    def remove(num):
        to_remove[num] += 1

    def balance():
        # Balance sizes
        while len(small) > len(large) + 1:
            heapq.heappush(large, -heapq.heappop(small))
        while len(large) > len(small):
            heapq.heappush(small, -heapq.heappop(large))

        # Clean up invalid tops
        while small and to_remove[-small[0]]:
            to_remove[-small[0]] -= 1
            heapq.heappop(small)
        while large and to_remove[large[0]]:
            to_remove[large[0]] -= 1
            heapq.heappop(large)

    def get_median():
        if k % 2:
            return -small[0]
        return (-small[0] + large[0]) / 2

    result = []

    # Fill first window
    for i in range(k):
        add(nums[i])
        balance()
    result.append(get_median())

    # Slide window
    for i in range(k, len(nums)):
        remove(nums[i - k])  # Remove outgoing element
        add(nums[i])         # Add incoming element
        balance()
        result.append(get_median())

    return result
```

### Variations

```python
def maximize_capital(k: int, w: int, profits: list[int],
                     capital: list[int]) -> int:
    """
    Maximize capital by selecting up to k projects.
    Can only start project if we have enough capital.
    Two heaps: min-heap for capital required, max-heap for available profits.
    """
    n = len(profits)

    # Min heap of (capital_needed, index)
    min_capital_heap = [(capital[i], i) for i in range(n)]
    heapq.heapify(min_capital_heap)

    # Max heap of available project profits
    max_profit_heap = []

    for _ in range(k):
        # Move all affordable projects to profit heap
        while min_capital_heap and min_capital_heap[0][0] <= w:
            cap, idx = heapq.heappop(min_capital_heap)
            heapq.heappush(max_profit_heap, -profits[idx])

        # Pick most profitable available project
        if not max_profit_heap:
            break

        w += -heapq.heappop(max_profit_heap)

    return w


class SlidingWindowMedian:
    """
    More complete implementation with proper removal tracking.
    """
    def __init__(self):
        self.small = []  # max heap (negatives)
        self.large = []  # min heap
        self.delayed = {}  # Delayed removals
        self.small_size = 0
        self.large_size = 0

    def add(self, num: int) -> None:
        if not self.small or num <= -self.small[0]:
            heapq.heappush(self.small, -num)
            self.small_size += 1
        else:
            heapq.heappush(self.large, num)
            self.large_size += 1
        self._balance()

    def remove(self, num: int) -> None:
        self.delayed[num] = self.delayed.get(num, 0) + 1
        if num <= -self.small[0]:
            self.small_size -= 1
        else:
            self.large_size -= 1
        self._balance()

    def _prune(self, heap, is_max=False):
        while heap:
            val = -heap[0] if is_max else heap[0]
            if val in self.delayed and self.delayed[val] > 0:
                self.delayed[val] -= 1
                if self.delayed[val] == 0:
                    del self.delayed[val]
                heapq.heappop(heap)
            else:
                break

    def _balance(self):
        if self.small_size > self.large_size + 1:
            heapq.heappush(self.large, -heapq.heappop(self.small))
            self.small_size -= 1
            self.large_size += 1
            self._prune(self.small, True)
        elif self.large_size > self.small_size:
            heapq.heappush(self.small, -heapq.heappop(self.large))
            self.large_size -= 1
            self.small_size += 1
            self._prune(self.large, False)

    def get_median(self) -> float:
        self._prune(self.small, True)
        if self.small_size > self.large_size:
            return -self.small[0]
        return (-self.small[0] + self.large[0]) / 2
```

## Common Patterns

### Pattern 1: Streaming Median
**When to use:** Find median from continuously arriving elements

**Approach:**
1. Maintain max-heap for smaller half, min-heap for larger half
2. Add to appropriate heap based on value
3. Rebalance to keep sizes equal (±1)
4. Median from heap tops

**Example problems:** Find Median from Data Stream

### Pattern 2: Sliding Window Median
**When to use:** Median of fixed-size sliding window

**Approach:**
1. Use two heaps with lazy removal
2. Mark elements for removal instead of actually removing
3. Prune invalid tops when accessing
4. Track actual sizes separately

**Example problems:** Sliding Window Median

### Pattern 3: Maximize with Constraints
**When to use:** Greedy selection where availability changes

**Approach:**
1. Min-heap for constraint (what becomes available)
2. Max-heap for value (what to choose)
3. Move from constraint heap to value heap as resources allow

**Example problems:** IPO (Maximize Capital)

### Pattern 4: Scheduling with Two Priorities
**When to use:** Schedule events considering both start and value

**Approach:**
1. One heap for ordering (by time/dependency)
2. One heap for selection (by value/priority)
3. Process in order, select optimally from available

**Example problems:** Meeting Scheduler, Task Assignment

## Interview Tips

### Questions to Ask the Interviewer
- Is data streaming or all available upfront?
- Can we assume data fits in memory?
- For sliding window: what about duplicates?
- What precision needed for median?

### Common Mistakes to Avoid
- Forgetting Python heapq is min-heap only (negate for max-heap)
- Incorrect balancing logic (off by one in size comparison)
- Not handling removal properly in sliding window
- Floating point issues with even/odd size check

### Optimization Opportunities
- Lazy removal for sliding window (avoid O(n) removal)
- Use tuple (value, counter) for handling duplicates
- For fixed elements, can use sorted container instead
- Multiset (if available) can simplify removal

### What Interviewers Look For
- Understanding of when two heaps is the right approach
- Correct heap balancing logic
- Proper handling of Python's min-heap limitation
- Clean, well-organized class design

## Corner Cases

- **Empty heaps:** Handle before accessing tops
- **Single element:** Median is the element itself
- **Even vs odd count:** Different median calculation
- **All same elements:** Works correctly
- **Large negative numbers:** Max-heap with negation still works
- **Window size 1:** Median is each element

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Find Median from Data Stream | Hard | [LeetCode 295](https://leetcode.com/problems/find-median-from-data-stream) | Classic two heaps |
| Sliding Window Median | Hard | [LeetCode 480](https://leetcode.com/problems/sliding-window-median) | With lazy removal |
| IPO | Hard | [LeetCode 502](https://leetcode.com/problems/ipo) | Two heaps for scheduling |
| Meeting Rooms III | Hard | [LeetCode 2402](https://leetcode.com/problems/meeting-rooms-iii) | Complex scheduling |
| Smallest Range Covering K Lists | Hard | [LeetCode 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists) | Heap-based range |

### Recommended Practice Order
1. Start with Find Median from Data Stream - foundational
2. Practice Sliding Window Median for removal technique
3. Master IPO for scheduling variant
4. Challenge with Meeting Rooms III

## Related Topics

- [Heaps](../09-heaps/README.md) - Heap fundamentals
- [Top K Elements Pattern](./12-top-k-elements-pattern.md) - Related heap pattern
- [Sliding Window Pattern](./02-sliding-window-pattern.md) - Window management
- [Sorting](../11-sorting/README.md) - Alternative for static data
