# Two Heaps Pattern

## Overview

The two heaps pattern uses a max heap and a min heap together to efficiently track the median of a stream of numbers. The max heap stores the smaller half of numbers, and the min heap stores the larger half. The median is derived from the tops of these heaps, giving O(1) access instead of O(n) for finding the middle of an unsorted list.

This pattern elegantly solves problems where you need to maintain the "middle" of a dynamically changing dataset. Beyond median, it extends to problems like sliding window median, finding the balance point, or any scenario where you need quick access to values around the center of a distribution.

Two heaps is a favorite interview topic because it tests multiple skills: understanding of both heap types, careful balance maintenance, and elegant complexity analysis. The solution is beautiful once understood but non-obvious to derive.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Add number | O(log n) | O(1) | Insert + rebalance |
| Find median | O(1) | O(1) | Peek at heap tops |
| Remove number | O(n) | O(1) | Search + remove |
| Build from n nums | O(n log n) | O(n) | n insertions |

**Analysis:**
- Insert is O(log n): add to one heap, potentially rebalance
- Median is O(1): just peek at top(s) of heaps
- Space is O(n) to store all elements across both heaps

## Key Concepts

### The Two Heap Structure

```
Max Heap (small half)     Min Heap (large half)
      [5]                       [6]
     /   \                     /   \
   [3]   [4]                 [8]   [7]
   /
 [1]

Elements: 1, 3, 4, 5 | 6, 7, 8

Invariants:
1. All elements in max_heap ≤ all elements in min_heap
2. Size difference ≤ 1
3. If sizes differ, max_heap has the extra element
```

### Invariants to Maintain

1. **Ordering:** Every element in max_heap ≤ every element in min_heap
2. **Balance:** |len(max_heap) - len(min_heap)| ≤ 1
3. **Bias:** When total count is odd, max_heap has the extra element

### Adding a Number

```python
def add_num(self, num):
    # Step 1: Add to appropriate heap
    if not self.max_heap or num <= -self.max_heap[0]:
        heapq.heappush(self.max_heap, -num)  # max heap via negation
    else:
        heapq.heappush(self.min_heap, num)

    # Step 2: Rebalance if needed
    if len(self.max_heap) > len(self.min_heap) + 1:
        val = -heapq.heappop(self.max_heap)
        heapq.heappush(self.min_heap, val)
    elif len(self.min_heap) > len(self.max_heap):
        val = heapq.heappop(self.min_heap)
        heapq.heappush(self.max_heap, -val)
```

### Finding the Median

```python
def find_median(self):
    if len(self.max_heap) > len(self.min_heap):
        return -self.max_heap[0]  # Odd total: median is max_heap top
    else:
        return (-self.max_heap[0] + self.min_heap[0]) / 2.0  # Average of tops
```

### Why This Works

- Max heap's top is the largest of the small half
- Min heap's top is the smallest of the large half
- Together they straddle the median
- For odd count: median is the single middle element (in max_heap)
- For even count: median is average of the two middle elements

## Implementation

```python
import heapq
from typing import List, Optional


class MedianFinder:
    """
    Find median from a stream of numbers.

    Uses two heaps:
    - max_heap: stores smaller half (negated for max heap)
    - min_heap: stores larger half

    Invariants:
    - All of max_heap ≤ all of min_heap
    - Sizes differ by at most 1
    - max_heap has extra element when odd total

    Example:
        >>> mf = MedianFinder()
        >>> mf.add_num(1)
        >>> mf.add_num(2)
        >>> mf.find_median()
        1.5
        >>> mf.add_num(3)
        >>> mf.find_median()
        2.0
    """

    def __init__(self):
        self.max_heap = []  # Smaller half (negated values)
        self.min_heap = []  # Larger half

    def add_num(self, num: int) -> None:
        """
        Add a number to the data structure.

        Time: O(log n)
        """
        # Add to max_heap if empty or num is in the smaller half
        if not self.max_heap or num <= -self.max_heap[0]:
            heapq.heappush(self.max_heap, -num)
        else:
            heapq.heappush(self.min_heap, num)

        # Rebalance: max_heap can have at most 1 more element
        if len(self.max_heap) > len(self.min_heap) + 1:
            val = -heapq.heappop(self.max_heap)
            heapq.heappush(self.min_heap, val)
        elif len(self.min_heap) > len(self.max_heap):
            val = heapq.heappop(self.min_heap)
            heapq.heappush(self.max_heap, -val)

    def find_median(self) -> float:
        """
        Return the median of all numbers added so far.

        Time: O(1)
        """
        if not self.max_heap:
            raise ValueError("No numbers added yet")

        if len(self.max_heap) > len(self.min_heap):
            # Odd count: median is the middle element
            return float(-self.max_heap[0])
        else:
            # Even count: median is average of two middle elements
            return (-self.max_heap[0] + self.min_heap[0]) / 2.0


class SlidingWindowMedian:
    """
    Find median in a sliding window.

    More complex because we need to remove elements too.
    Uses lazy deletion for efficiency.

    Example:
        >>> swm = SlidingWindowMedian()
        >>> swm.median_sliding_window([1, 3, -1, -3, 5, 3, 6, 7], 3)
        [1.0, -1.0, -1.0, 3.0, 5.0, 6.0]
    """

    def median_sliding_window(self, nums: List[int], k: int) -> List[float]:
        """
        Find medians of all sliding windows of size k.

        Time: O(n log k) average with lazy deletion
        Space: O(k)
        """
        from collections import defaultdict

        # Heaps with lazy deletion
        max_heap = []  # Small half (negated)
        min_heap = []  # Large half
        to_remove = defaultdict(int)  # Counts of elements to remove
        result = []

        # Balance: positive means max_heap has more "real" elements
        balance = 0

        def add_num(num: int):
            nonlocal balance
            if not max_heap or num <= -max_heap[0]:
                heapq.heappush(max_heap, -num)
                balance += 1
            else:
                heapq.heappush(min_heap, num)
                balance -= 1

        def remove_num(num: int):
            nonlocal balance
            to_remove[num] += 1
            if num <= -max_heap[0]:
                balance -= 1
            else:
                balance += 1

        def rebalance():
            nonlocal balance
            # Move elements to balance heaps
            while balance > 1:
                val = -heapq.heappop(max_heap)
                if to_remove[val] > 0:
                    to_remove[val] -= 1
                else:
                    heapq.heappush(min_heap, val)
                    balance -= 2

            while balance < 0:
                val = heapq.heappop(min_heap)
                if to_remove[val] > 0:
                    to_remove[val] -= 1
                else:
                    heapq.heappush(max_heap, -val)
                    balance += 2

            # Clean tops of heaps
            while max_heap and to_remove[-max_heap[0]] > 0:
                to_remove[-max_heap[0]] -= 1
                heapq.heappop(max_heap)
            while min_heap and to_remove[min_heap[0]] > 0:
                to_remove[min_heap[0]] -= 1
                heapq.heappop(min_heap)

        def get_median() -> float:
            if k % 2 == 1:
                return float(-max_heap[0])
            return (-max_heap[0] + min_heap[0]) / 2.0

        # Build initial window
        for i in range(k):
            add_num(nums[i])
            rebalance()

        result.append(get_median())

        # Slide window
        for i in range(k, len(nums)):
            remove_num(nums[i - k])  # Remove outgoing
            add_num(nums[i])  # Add incoming
            rebalance()
            result.append(get_median())

        return result


def ipo_problem(k: int, w: int, profits: List[int], capital: List[int]) -> int:
    """
    IPO problem: maximize capital after completing at most k projects.

    Two heaps approach:
    - min_heap: projects by required capital (not yet available)
    - max_heap: available projects by profit

    Args:
        k: Maximum number of projects
        w: Starting capital
        profits: Profit from each project
        capital: Capital required for each project

    Returns:
        Maximum capital achievable

    Time: O(n log n)
    Space: O(n)

    Example:
        >>> ipo_problem(2, 0, [1, 2, 3], [0, 1, 1])
        4
    """
    # Projects not yet available (min heap by capital required)
    unavailable = [(cap, prof) for cap, prof in zip(capital, profits)]
    heapq.heapify(unavailable)

    # Available projects (max heap by profit)
    available = []

    for _ in range(k):
        # Move newly available projects to available heap
        while unavailable and unavailable[0][0] <= w:
            cap, prof = heapq.heappop(unavailable)
            heapq.heappush(available, -prof)  # Negated for max heap

        if not available:
            break  # No available projects

        # Do the most profitable available project
        w += -heapq.heappop(available)

    return w


def find_right_interval(intervals: List[List[int]]) -> List[int]:
    """
    For each interval, find the smallest right interval.

    A right interval [c, d] of [a, b] has c >= b.
    Returns index of right interval or -1.

    Uses two heaps sorted by start and end.

    Time: O(n log n)
    Space: O(n)

    Example:
        >>> find_right_interval([[1, 2], [2, 3], [0, 1], [3, 4]])
        [1, 3, 0, -1]
    """
    n = len(intervals)
    result = [-1] * n

    # Min heap of (start, index)
    start_heap = [(interval[0], i) for i, interval in enumerate(intervals)]
    heapq.heapify(start_heap)

    # Min heap of (end, index)
    end_heap = [(interval[1], i) for i, interval in enumerate(intervals)]
    heapq.heapify(end_heap)

    while end_heap:
        end, end_idx = heapq.heappop(end_heap)

        # Find smallest start >= end
        while start_heap and start_heap[0][0] < end:
            heapq.heappop(start_heap)

        if start_heap:
            result[end_idx] = start_heap[0][1]

    return result


# Example usage
if __name__ == "__main__":
    # Median finder
    print("=== Median Finder ===")
    mf = MedianFinder()
    for num in [2, 3, 4]:
        mf.add_num(num)
        print(f"After adding {num}: median = {mf.find_median()}")

    # Sliding window median
    print("\n=== Sliding Window Median ===")
    swm = SlidingWindowMedian()
    nums = [1, 3, -1, -3, 5, 3, 6, 7]
    k = 3
    result = swm.median_sliding_window(nums, k)
    print(f"nums = {nums}, k = {k}")
    print(f"Medians: {result}")

    # IPO problem
    print("\n=== IPO Problem ===")
    max_capital = ipo_problem(2, 0, [1, 2, 3], [0, 1, 1])
    print(f"Maximum capital: {max_capital}")
```

## Common Patterns

### Pattern 1: Running Median
**When to use:** Track median as numbers are added.

**Approach:**
1. Maintain two heaps with size balance
2. Add to appropriate heap based on value
3. Rebalance after each add
4. Median is from heap top(s)

**Example problems:** Find Median from Data Stream, Statistics from Large Sample

### Pattern 2: Sliding Window Median
**When to use:** Track median in a sliding window.

**Approach:**
1. Same two heaps structure
2. Add lazy deletion for removing elements
3. Track "balance" accounting for removed elements
4. Clean heap tops before reading median

**Example problems:** Sliding Window Median, Sliding Window Maximum

### Pattern 3: Two Heaps for Greedy
**When to use:** Need to efficiently access both ends of a range.

**Approach:**
1. One heap tracks resources/constraints
2. Other heap tracks opportunities
3. Move between heaps as constraints change

**Example problems:** IPO, Meeting Rooms III

## Interview Tips

### Questions to Ask the Interviewer
- "Should I handle the case where no numbers have been added?"
- "What precision is expected for the median?"
- "For sliding window: can k be larger than n?"

### Common Mistakes to Avoid
- Forgetting to negate for max heap
- Wrong rebalancing direction
- Not handling odd vs even count correctly
- For sliding window: not properly tracking removed elements

### Optimization Opportunities
- Use balanced BST (like SortedList) for O(log n) deletion
- For fixed window, can use sorted container
- Lazy deletion amortizes removal cost

### What Interviewers Look For
- Understanding of why two heaps work
- Correct balance maintenance
- Clean handling of odd/even cases
- Ability to extend to sliding window

## Corner Cases

- **Single element:** Median is that element
- **Two elements:** Median is average
- **All same elements:** Works correctly
- **Negative numbers:** Works correctly
- **Sliding window k=1:** Median is each element itself
- **Empty after removals:** Handle gracefully

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Find Median from Data Stream | Hard | [LeetCode 295](https://leetcode.com/problems/find-median-from-data-stream) | Classic two heaps |
| Sliding Window Median | Hard | [LeetCode 480](https://leetcode.com/problems/sliding-window-median) | With removals |
| IPO | Hard | [LeetCode 502](https://leetcode.com/problems/ipo) | Two heaps greedy |
| Find Right Interval | Medium | [LeetCode 436](https://leetcode.com/problems/find-right-interval) | Two heaps matching |
| Meeting Rooms III | Hard | [LeetCode 2402](https://leetcode.com/problems/meeting-rooms-iii) | Room assignment |

### Recommended Practice Order
1. Start with "Find Median from Data Stream" for core pattern
2. Move to "IPO" for two heaps greedy
3. Challenge with "Sliding Window Median" for deletion handling

## Related Topics

- [Min Heap](./02-min-heap.md) - For the larger half
- [Max Heap](./03-max-heap.md) - For the smaller half
- [Top K Elements](./06-top-k-elements.md) - Related heap patterns
- [Sliding Window](../02-arrays/04-sliding-window.md) - Window techniques
