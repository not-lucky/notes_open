# Heapify Analysis

## Overview

Building a heap from an unordered array can be done in O(n) time, not O(n log n) as you might expect from inserting n elements. This counterintuitive result—known as "heapify" or "build heap"—relies on the mathematical properties of complete binary trees. Understanding this analysis is a classic interview question and demonstrates deep algorithmic knowledge.

The key insight is that most nodes are near the bottom of the tree, where sift-down operations do little work. By building bottom-up with sift-down (not top-down with sift-up), we exploit the fact that half the nodes are leaves (no work), a quarter need at most 1 swap, an eighth need at most 2 swaps, and so on.

This topic often appears in interviews as a "gotcha" question: "Is heapify O(n) or O(n log n)?" Being able to explain why it's O(n) shows strong fundamentals.

## Time and Space Complexity

| Method | Time | Space | Notes |
|--------|------|-------|-------|
| Bottom-up heapify (sift-down) | O(n) | O(1) | Standard approach |
| Top-down build (sift-up) | O(n log n) | O(1) | Naive approach |
| In-place | O(n) | O(1) | Modifies input array |
| With copy | O(n) | O(n) | Creates new array |

**Analysis:**
- Bottom-up heapify is O(n) because work is concentrated at top (few nodes) not bottom (many nodes)
- Top-down build is O(n log n) because every insert traverses full height
- Space is O(1) if done in-place, O(n) if creating a copy

## Key Concepts

### Why Naive Approach is O(n log n)

If you insert elements one at a time using push:
- Each push is O(log n) in the worst case
- n pushes × O(log n) each = O(n log n)

```python
# Naive O(n log n) approach
def build_heap_naive(nums):
    heap = []
    for num in nums:  # n iterations
        heapq.heappush(heap, num)  # O(log n) each
    return heap
# Total: O(n log n)
```

### Bottom-Up Sift-Down is O(n)

Build heap from bottom up, applying sift-down to each non-leaf node:
- Leaves (half the nodes): no work needed
- Nodes at height 1: at most 1 swap
- Nodes at height 2: at most 2 swaps
- ...
- Root (1 node): at most log n swaps

The sum works out to O(n).

```python
# Optimal O(n) approach
def build_heap_optimal(nums):
    n = len(nums)
    # Start from last non-leaf node (parent of last element)
    for i in range(n // 2 - 1, -1, -1):
        sift_down(nums, i, n)
    return nums
# Total: O(n)
```

### Mathematical Proof

For a complete binary tree with n nodes:
- Nodes at height h: n / 2^(h+1)
- Work at height h: O(h) for sift-down
- Total work = Σ (n / 2^(h+1)) × h for h = 0 to log n

Let's compute:
```
Sum = n × Σ (h / 2^(h+1)) for h = 0 to log n
    = n × (1/4 + 2/8 + 3/16 + 4/32 + ...)
    = n × Σ (h / 2^(h+1))

Using the identity Σ (h × x^h) = x / (1-x)^2:
With x = 1/2: Σ (h / 2^h) = 2

Therefore: Sum = n × (1/2) × 2 = n = O(n)
```

### Visual Intuition

```
Height 0 (leaves):      16 nodes × 0 work = 0
Height 1:                8 nodes × 1 swap = 8
Height 2:                4 nodes × 2 swaps = 8
Height 3:                2 nodes × 3 swaps = 6
Height 4 (root):         1 node × 4 swaps = 4
                                     Total ≈ 26 (not 16×4 = 64)

For a tree with n nodes:
- Half the nodes do NO work (leaves)
- A quarter do 1 unit of work
- An eighth do 2 units
- Total work ≈ 2n = O(n)
```

### Sift-Down vs Sift-Up

| Approach | Per-Node Work | Node Count | Total |
|----------|---------------|------------|-------|
| Sift-Up (leaves to root) | High at leaves | Many leaves | O(n log n) |
| Sift-Down (root to leaves) | High at root | Few roots | O(n) |

Sift-down is better for build because:
- High-work nodes (root) are few
- Low-work nodes (leaves) are many

Sift-up is used for insert because:
- New elements go at bottom
- Must bubble up to find position

## Implementation

```python
from typing import List


def sift_down(heap: List[int], i: int, n: int) -> None:
    """
    Sift element at index i down to restore min heap property.

    Args:
        heap: The heap array
        i: Index of element to sift down
        n: Heap size (may be less than len(heap) for in-place sort)
    """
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


def sift_up(heap: List[int], i: int) -> None:
    """
    Sift element at index i up to restore min heap property.

    Args:
        heap: The heap array
        i: Index of element to sift up
    """
    while i > 0:
        parent = (i - 1) // 2
        if heap[i] < heap[parent]:
            heap[i], heap[parent] = heap[parent], heap[i]
            i = parent
        else:
            break


def build_heap_sift_down(nums: List[int]) -> List[int]:
    """
    Build min heap using bottom-up sift-down.

    Time: O(n)
    Space: O(1) - modifies in place

    Args:
        nums: Array to heapify (will be modified)

    Returns:
        The heapified array (same reference as input)

    Example:
        >>> build_heap_sift_down([3, 1, 4, 1, 5, 9, 2, 6])
        [1, 1, 2, 3, 5, 9, 4, 6]
    """
    n = len(nums)
    # Start from last non-leaf node
    # Last element is at index n-1, its parent is at (n-2)//2 = n//2 - 1
    for i in range(n // 2 - 1, -1, -1):
        sift_down(nums, i, n)
    return nums


def build_heap_sift_up(nums: List[int]) -> List[int]:
    """
    Build min heap using top-down sift-up (naive approach).

    Time: O(n log n)
    Space: O(1) - modifies in place

    Args:
        nums: Array to heapify (will be modified)

    Returns:
        The heapified array

    Note: This is for demonstration - use sift-down in practice.
    """
    n = len(nums)
    # Insert each element as if into empty heap
    for i in range(1, n):
        sift_up(nums, i)
    return nums


def verify_heap_property(heap: List[int]) -> bool:
    """
    Verify that array satisfies min heap property.

    Time: O(n)
    """
    n = len(heap)
    for i in range(n):
        left = 2 * i + 1
        right = 2 * i + 2
        if left < n and heap[left] < heap[i]:
            return False
        if right < n and heap[right] < heap[i]:
            return False
    return True


def count_sift_operations(nums: List[int]) -> dict:
    """
    Count actual operations for sift-down vs sift-up builds.

    Returns dict with operation counts for analysis.
    """
    # Count for sift-down
    heap1 = nums.copy()
    n = len(heap1)
    sift_down_swaps = 0

    for i in range(n // 2 - 1, -1, -1):
        j = i
        while True:
            smallest = j
            left = 2 * j + 1
            right = 2 * j + 2

            if left < n and heap1[left] < heap1[smallest]:
                smallest = left
            if right < n and heap1[right] < heap1[smallest]:
                smallest = right

            if smallest == j:
                break

            heap1[j], heap1[smallest] = heap1[smallest], heap1[j]
            sift_down_swaps += 1
            j = smallest

    # Count for sift-up
    heap2 = nums.copy()
    sift_up_swaps = 0

    for i in range(1, n):
        j = i
        while j > 0:
            parent = (j - 1) // 2
            if heap2[j] < heap2[parent]:
                heap2[j], heap2[parent] = heap2[parent], heap2[j]
                sift_up_swaps += 1
                j = parent
            else:
                break

    return {
        "sift_down_swaps": sift_down_swaps,
        "sift_up_swaps": sift_up_swaps,
        "n": n,
        "n_log_n": n * (n.bit_length()),
        "ratio": sift_up_swaps / max(sift_down_swaps, 1)
    }


def heap_sort_in_place(nums: List[int]) -> List[int]:
    """
    Sort array in-place using heap sort.

    Process:
    1. Build max heap (O(n))
    2. Repeatedly extract max to end (O(n log n))

    Time: O(n log n)
    Space: O(1)

    Example:
        >>> heap_sort_in_place([3, 1, 4, 1, 5, 9, 2, 6])
        [1, 1, 2, 3, 4, 5, 6, 9]
    """
    n = len(nums)

    # Build max heap (modify sift_down for max heap)
    def sift_down_max(arr, i, size):
        while True:
            largest = i
            left = 2 * i + 1
            right = 2 * i + 2

            if left < size and arr[left] > arr[largest]:
                largest = left
            if right < size and arr[right] > arr[largest]:
                largest = right

            if largest == i:
                break

            arr[i], arr[largest] = arr[largest], arr[i]
            i = largest

    # Build max heap in O(n)
    for i in range(n // 2 - 1, -1, -1):
        sift_down_max(nums, i, n)

    # Extract elements from max heap
    for i in range(n - 1, 0, -1):
        # Move current max to end
        nums[0], nums[i] = nums[i], nums[0]
        # Restore heap property for reduced heap
        sift_down_max(nums, 0, i)

    return nums


# Example usage
if __name__ == "__main__":
    import random

    # Compare build methods
    print("=== Heapify Analysis ===\n")

    # Small example
    nums = [3, 1, 4, 1, 5, 9, 2, 6]
    print(f"Original: {nums}")

    heap1 = build_heap_sift_down(nums.copy())
    print(f"Sift-down result: {heap1}")
    print(f"Valid heap: {verify_heap_property(heap1)}")

    heap2 = build_heap_sift_up(nums.copy())
    print(f"Sift-up result: {heap2}")
    print(f"Valid heap: {verify_heap_property(heap2)}")

    # Operation count comparison
    print("\n=== Operation Counts ===")

    for size in [100, 1000, 10000]:
        test = [random.randint(1, 1000) for _ in range(size)]
        stats = count_sift_operations(test)
        print(f"\nn={size}:")
        print(f"  Sift-down swaps: {stats['sift_down_swaps']}")
        print(f"  Sift-up swaps: {stats['sift_up_swaps']}")
        print(f"  Ratio (up/down): {stats['ratio']:.2f}x")

    # Heap sort demo
    print("\n=== Heap Sort ===")
    test = [3, 1, 4, 1, 5, 9, 2, 6]
    print(f"Original: {test}")
    print(f"Sorted: {heap_sort_in_place(test.copy())}")
```

## Common Patterns

### Pattern 1: Build Then Extract
**When to use:** Sort elements or process in priority order.

**Approach:**
1. Heapify in O(n)
2. Extract min/max repeatedly in O(n log n)
3. Total: O(n log n) but with good constants

**Example problems:** Heap sort, top K from large dataset

### Pattern 2: Efficient Initialization
**When to use:** Creating heap from existing data.

**Approach:**
1. Use heapify instead of repeated pushes
2. O(n) vs O(n log n)
3. Especially important for large datasets

**Example problems:** Any problem starting with bulk data

### Pattern 3: Partial Heapify
**When to use:** Only need to heapify part of array.

**Approach:**
1. Heapify relevant portion only
2. For top K: heapify first K elements only
3. Then compare remaining with heap

**Example problems:** K-th element problems

## Interview Tips

### Questions to Ask the Interviewer
- "Should I explain the O(n) heapify complexity?"
- "Is asymptotic complexity sufficient or do you want the proof?"
- "Can I use Python's heapq.heapify?"

### Common Mistakes to Avoid
- Claiming heapify is O(n log n)
- Using sift-up for build (wrong direction)
- Starting from wrong index (leaves instead of last internal node)
- Off-by-one in non-leaf node calculation

### Optimization Opportunities
- Always use heapify() instead of repeated pushes
- For top K, consider partial sort alternatives
- Heap sort is in-place but not stable

### What Interviewers Look For
- Knowledge that heapify is O(n)
- Ability to explain WHY it's O(n)
- Understanding of sift-up vs sift-down
- Clean implementation

## Corner Cases

- **Empty array:** Valid heap, no work needed
- **Single element:** Valid heap, no work needed
- **Two elements:** One comparison at most
- **All equal:** Valid heap, some swaps may occur
- **Already a heap:** Still O(n) to verify
- **Reverse sorted:** Most work, but still O(n)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Kth Largest Element in an Array | Medium | [LeetCode 215](https://leetcode.com/problems/kth-largest-element-in-an-array) | Build heap + extract |
| Sort an Array | Medium | [LeetCode 912](https://leetcode.com/problems/sort-an-array) | Heap sort option |
| Maximum Product of Two Elements | Easy | [LeetCode 1464](https://leetcode.com/problems/maximum-product-of-two-elements-in-an-array) | Build + extract 2 |
| Minimum Cost to Connect Sticks | Medium | [LeetCode 1167](https://leetcode.com/problems/minimum-cost-to-connect-sticks) | Heapify then process |
| The Skyline Problem | Hard | [LeetCode 218](https://leetcode.com/problems/the-skyline-problem) | Uses heap heavily |

### Recommended Practice Order
1. Start with "Kth Largest" to see heapify in action
2. Implement "Sort an Array" using heap sort
3. Study "Skyline Problem" for advanced heap usage

## Related Topics

- [Heap Basics](./01-heap-basics.md) - Fundamental structure
- [Heap Operations](./04-heap-operations.md) - Individual operations
- [Min Heap](./02-min-heap.md) - Python heapq.heapify()
- [Sorting](../11-sorting/README.md) - Heap sort comparison
