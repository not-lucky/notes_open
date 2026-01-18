# Top K Elements

## Overview

"Top K" problems are among the most common heap interview questions. The pattern involves finding the K largest, K smallest, K most frequent, or K closest elements from a collection. The key insight is counterintuitive: use a min heap of size K to find the K largest elements, and a max heap of size K to find the K smallest.

This pattern is efficient because maintaining a heap of size K means each operation is O(log K), not O(log n). For finding K elements among n, this gives O(n log K) instead of O(n log n) from sorting. When K << n, this is a significant improvement.

Top K problems appear constantly in interviews because they test heap mechanics, complexity analysis, and the ability to see non-obvious solutions. Being able to explain WHY you use a min heap for K largest demonstrates deep understanding.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Sort then slice | O(n log n) | O(n) or O(1) | Simple but slower |
| Heap of size K | O(n log K) | O(K) | Optimal for streaming |
| QuickSelect | O(n) average | O(1) | Best average case |
| Counting/Bucket | O(n) | O(n) | When range is limited |

**Analysis:**
- Heap approach: n elements × O(log K) per operation = O(n log K)
- When K is constant or K << n, O(n log K) ≈ O(n)
- QuickSelect is O(n) average but O(n²) worst case

## Key Concepts

### Min Heap for K Largest

To find K largest elements:
1. Build min heap of first K elements
2. For each remaining element:
   - If larger than heap minimum, replace minimum
3. Heap contains K largest; minimum of heap is Kth largest

```python
import heapq

def k_largest(nums, k):
    """Find K largest elements using min heap."""
    heap = []
    for num in nums:
        if len(heap) < k:
            heapq.heappush(heap, num)
        elif num > heap[0]:
            heapq.heapreplace(heap, num)
    return heap  # K largest (not sorted)
```

**Why min heap?** The minimum element in the heap is the "weakest" of the K largest. New elements compete against this minimum—if they're bigger, they deserve a spot.

### Max Heap for K Smallest

To find K smallest elements:
1. Build max heap of first K elements (using negation)
2. For each remaining element:
   - If smaller than heap maximum, replace maximum
3. Heap contains K smallest

```python
def k_smallest(nums, k):
    """Find K smallest elements using max heap."""
    max_heap = []  # Store negated values
    for num in nums:
        if len(max_heap) < k:
            heapq.heappush(max_heap, -num)
        elif num < -max_heap[0]:
            heapq.heapreplace(max_heap, -num)
    return [-x for x in max_heap]  # K smallest
```

### heapq.nlargest and nsmallest

Python provides built-in functions:

```python
import heapq

# K largest
largest = heapq.nlargest(k, nums)

# K smallest
smallest = heapq.nsmallest(k, nums)

# With key function
k_longest = heapq.nlargest(k, strings, key=len)
```

These automatically choose optimal algorithm based on K and n.

### Complexity Analysis

| K vs n | Best Approach | Time |
|--------|--------------|------|
| K = 1 | Single pass | O(n) |
| K = n | Sort | O(n log n) |
| K << n | Heap of size K | O(n log K) |
| K ≈ n/2 | QuickSelect or Sort | O(n) or O(n log n) |

## Implementation

```python
import heapq
from typing import List, Tuple
from collections import Counter
import math


def find_k_largest(nums: List[int], k: int) -> List[int]:
    """
    Find k largest elements using min heap.

    Args:
        nums: List of numbers
        k: Number of largest elements

    Returns:
        List of k largest elements (not necessarily sorted)

    Time: O(n log k)
    Space: O(k)

    Example:
        >>> find_k_largest([3, 1, 4, 1, 5, 9, 2, 6], 3)
        [5, 6, 9]
    """
    if k <= 0:
        return []
    if k >= len(nums):
        return nums[:]

    min_heap = []
    for num in nums:
        if len(min_heap) < k:
            heapq.heappush(min_heap, num)
        elif num > min_heap[0]:
            heapq.heapreplace(min_heap, num)

    return min_heap


def find_kth_largest(nums: List[int], k: int) -> int:
    """
    Find the kth largest element.

    Args:
        nums: List of numbers
        k: Position (1-indexed)

    Returns:
        The kth largest element

    Time: O(n log k)
    Space: O(k)

    Example:
        >>> find_kth_largest([3, 1, 4, 1, 5, 9, 2, 6], 3)
        5
    """
    min_heap = []
    for num in nums:
        heapq.heappush(min_heap, num)
        if len(min_heap) > k:
            heapq.heappop(min_heap)

    return min_heap[0]


def top_k_frequent(nums: List[int], k: int) -> List[int]:
    """
    Find k most frequent elements.

    Args:
        nums: List of numbers
        k: Number of most frequent

    Returns:
        List of k most frequent elements

    Time: O(n log k)
    Space: O(n) for counter

    Example:
        >>> top_k_frequent([1, 1, 1, 2, 2, 3], 2)
        [1, 2]
    """
    if k <= 0:
        return []

    # Count frequencies
    freq = Counter(nums)

    # Use min heap of size k with (frequency, num) tuples
    min_heap = []
    for num, count in freq.items():
        if len(min_heap) < k:
            heapq.heappush(min_heap, (count, num))
        elif count > min_heap[0][0]:
            heapq.heapreplace(min_heap, (count, num))

    return [num for count, num in min_heap]


def k_closest_points(points: List[List[int]], k: int) -> List[List[int]]:
    """
    Find k points closest to origin.

    Args:
        points: List of [x, y] coordinates
        k: Number of closest points

    Returns:
        List of k closest points

    Time: O(n log k)
    Space: O(k)

    Example:
        >>> k_closest_points([[1, 3], [-2, 2]], 1)
        [[-2, 2]]
    """
    # Use max heap (negated distances) of size k
    # We want k smallest distances, so use max heap
    max_heap = []  # (-distance, point)

    for point in points:
        dist = point[0] ** 2 + point[1] ** 2  # No need for sqrt
        if len(max_heap) < k:
            heapq.heappush(max_heap, (-dist, point))
        elif dist < -max_heap[0][0]:
            heapq.heapreplace(max_heap, (-dist, point))

    return [point for _, point in max_heap]


def k_largest_in_stream():
    """
    Return class for tracking kth largest in a stream.
    """

    class KthLargest:
        """
        Track kth largest element as numbers are added.

        Example:
            >>> kth = KthLargest(3, [4, 5, 8, 2])
            >>> kth.add(3)  # Returns 4
            >>> kth.add(5)  # Returns 5
            >>> kth.add(10) # Returns 5
        """

        def __init__(self, k: int, nums: List[int]):
            self.k = k
            self.heap = []

            for num in nums:
                self.add(num)

        def add(self, val: int) -> int:
            """Add element and return kth largest."""
            if len(self.heap) < self.k:
                heapq.heappush(self.heap, val)
            elif val > self.heap[0]:
                heapq.heapreplace(self.heap, val)

            return self.heap[0] if len(self.heap) == self.k else -1

    return KthLargest


def find_k_pairs_smallest_sums(
    nums1: List[int], nums2: List[int], k: int
) -> List[Tuple[int, int]]:
    """
    Find k pairs with smallest sums from two sorted arrays.

    Args:
        nums1: First sorted array
        nums2: Second sorted array
        k: Number of pairs

    Returns:
        List of k pairs with smallest sums

    Time: O(k log k) - at most k pairs added to heap
    Space: O(k)

    Example:
        >>> find_k_pairs_smallest_sums([1, 7, 11], [2, 4, 6], 3)
        [(1, 2), (1, 4), (1, 6)]
    """
    if not nums1 or not nums2 or k <= 0:
        return []

    # Start with pairs using first element of nums1 with all elements of nums2
    # Heap entries: (sum, index1, index2)
    heap = []
    for j in range(min(k, len(nums2))):
        heapq.heappush(heap, (nums1[0] + nums2[j], 0, j))

    result = []
    while heap and len(result) < k:
        total, i, j = heapq.heappop(heap)
        result.append((nums1[i], nums2[j]))

        # Add next pair with incremented index in nums1
        if i + 1 < len(nums1):
            heapq.heappush(heap, (nums1[i + 1] + nums2[j], i + 1, j))

    return result


def sort_characters_by_frequency(s: str) -> str:
    """
    Sort string characters by frequency (most frequent first).

    Args:
        s: Input string

    Returns:
        String with characters sorted by frequency

    Time: O(n log k) where k is unique characters
    Space: O(n)

    Example:
        >>> sort_characters_by_frequency("tree")
        'eert'
    """
    freq = Counter(s)

    # Max heap by frequency (negate for max heap)
    max_heap = [(-count, char) for char, count in freq.items()]
    heapq.heapify(max_heap)

    result = []
    while max_heap:
        count, char = heapq.heappop(max_heap)
        result.append(char * (-count))

    return "".join(result)


# Example usage
if __name__ == "__main__":
    # K largest
    nums = [3, 1, 4, 1, 5, 9, 2, 6]
    print(f"3 largest of {nums}: {find_k_largest(nums, 3)}")
    print(f"3rd largest: {find_kth_largest(nums, 3)}")

    # Top K frequent
    freq_nums = [1, 1, 1, 2, 2, 3]
    print(f"\n2 most frequent in {freq_nums}: {top_k_frequent(freq_nums, 2)}")

    # K closest points
    points = [[1, 3], [-2, 2], [5, 8], [0, 1]]
    print(f"\n2 closest to origin: {k_closest_points(points, 2)}")

    # K pairs smallest sums
    nums1 = [1, 7, 11]
    nums2 = [2, 4, 6]
    print(f"\n3 pairs with smallest sums: {find_k_pairs_smallest_sums(nums1, nums2, 3)}")

    # Sort by frequency
    print(f"\nSort 'tree' by frequency: {sort_characters_by_frequency('tree')}")
```

## Common Patterns

### Pattern 1: Fixed Size Heap
**When to use:** K is known and fixed.

**Approach:**
1. Maintain heap of exactly size K
2. Use heapreplace when new element beats heap's threshold
3. Result is in heap after processing all elements

**Example problems:** Kth largest, top K frequent

### Pattern 2: Streaming Top K
**When to use:** Elements arrive one at a time.

**Approach:**
1. Same as fixed size heap
2. Each add() returns current Kth value
3. Handle initialization period (< K elements)

**Example problems:** Kth largest in stream, moving average

### Pattern 3: Custom Comparison
**When to use:** Comparing by derived value (distance, frequency, etc.)

**Approach:**
1. Compute comparison key once
2. Store as tuple (key, original)
3. Remember to negate key for max heap behavior

**Example problems:** K closest points, K frequent elements

## Interview Tips

### Questions to Ask the Interviewer
- "Is K guaranteed to be ≤ n?"
- "Do you want the result sorted or any order is fine?"
- "For ties (same frequency/distance), how should I break them?"
- "Is this streaming or batch?"

### Common Mistakes to Avoid
- Using max heap for K largest (inefficient: O(n log n))
- Forgetting to handle K > n case
- Not using heapreplace (doing pop + push separately)
- Sorting the result when not required

### Optimization Opportunities
- Use heapq.nlargest/nsmallest for clean code
- For K = 1, just find max/min: O(n)
- For K = n, just sort: O(n log n)
- Consider QuickSelect for O(n) average single element

### What Interviewers Look For
- Correct choice of min vs max heap
- Understanding of O(n log K) complexity
- Clean handling of edge cases
- Ability to explain the counterintuitive choice

## Corner Cases

- **K = 0:** Return empty result
- **K > n:** Return all elements
- **K = 1:** Just find max/min
- **K = n:** Sorting might be clearer
- **Empty input:** Return empty
- **Duplicates:** Handle naturally
- **Negative numbers:** Work correctly

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Kth Largest Element in an Array | Medium | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array) | Classic Top K |
| Top K Frequent Elements | Medium | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements) | Count + heap |
| K Closest Points to Origin | Medium | [LeetCode 973](https://leetcode.com/problems/k-closest-points-to-origin) | Distance as key |
| Kth Largest Element in a Stream | Easy | [LeetCode 703](https://leetcode.com/problems/kth-largest-element-in-a-stream) | Streaming pattern |
| Top K Frequent Words | Medium | [LeetCode 692](https://leetcode.com/problems/top-k-frequent-words) | Tiebreaker handling |
| Find K Pairs with Smallest Sums | Medium | [LeetCode 373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums) | Two arrays |

### Recommended Practice Order
1. Start with "Kth Largest in Array" for core pattern
2. Move to "Top K Frequent" for custom key
3. Practice "K Closest Points" for distance calculation
4. Challenge with "Find K Pairs" for advanced heap usage

## Related Topics

- [Min Heap](./02-min-heap.md) - Foundation for Top K
- [Max Heap](./03-max-heap.md) - For K smallest pattern
- [Two Heaps Pattern](./07-two-heaps-pattern.md) - Median problems
- [Searching](../12-searching/README.md) - QuickSelect alternative
