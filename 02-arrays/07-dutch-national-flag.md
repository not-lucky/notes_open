# Dutch National Flag

## Overview

The Dutch National Flag algorithm, invented by Edsger Dijkstra, is a three-way partitioning algorithm that sorts an array containing only three distinct values in a single pass. Named after the Dutch flag (which has three horizontal stripes), this algorithm partitions elements into three groups using three pointers.

This technique is essential for interview problems like "Sort Colors" where you need to sort an array with three distinct values in O(n) time and O(1) space. It's more efficient than general sorting algorithms because it exploits the constraint of having exactly three unique values.

The algorithm extends the two-pointer partitioning technique by maintaining three regions: elements less than pivot, elements equal to pivot, and elements greater than pivot. Understanding this pattern helps with quicksort variants and other partitioning problems.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Counting Sort | O(n) | O(1) |
| Dutch National Flag | O(n) | O(1) |
| General Sort | O(n log n) | O(log n) |

**Analysis:**
- Single pass through array: O(n)
- Only three pointers used: O(1) space
- Each element examined and potentially swapped once

## Key Concepts

### Three Regions

The algorithm maintains three regions:
- `[0, low)`: Values less than pivot (e.g., 0s)
- `[low, mid)`: Values equal to pivot (e.g., 1s)
- `(high, n-1]`: Values greater than pivot (e.g., 2s)
- `[mid, high]`: Unprocessed elements

```
Initial:    [2, 0, 2, 1, 1, 0]
            low=0, mid=0, high=5

            |--------------|
            ^              ^
           mid            high

Goal:      [0, 0, 1, 1, 2, 2]
           |--0s-|--1s-|--2s-|
```

### Three Pointers

```python
# low: boundary for 0s (next position for 0)
# mid: current element being examined
# high: boundary for 2s (next position for 2)

# Invariants at all times:
# arr[0:low] contains only 0s
# arr[low:mid] contains only 1s
# arr[high+1:] contains only 2s
# arr[mid:high+1] is unprocessed
```

### The Algorithm

```python
def sort_colors_explained(nums: list) -> None:
    """
    Three-way partition with step-by-step logic.
    """
    low = mid = 0
    high = len(nums) - 1

    while mid <= high:
        if nums[mid] == 0:
            # Move 0 to the front
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1  # Safe to advance, we know what came from low
        elif nums[mid] == 2:
            # Move 2 to the back
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1
            # Don't advance mid! We haven't examined what came from high
        else:
            # It's a 1, just advance
            mid += 1
```

## Implementation

```python
def sort_colors(nums: list) -> None:
    """
    Sort array containing only 0s, 1s, and 2s in-place.

    Uses Dutch National Flag algorithm for O(n) time, O(1) space.

    Args:
        nums: List containing only values 0, 1, 2

    Returns:
        None (modifies in-place)

    Example:
        >>> nums = [2, 0, 2, 1, 1, 0]
        >>> sort_colors(nums)
        >>> nums
        [0, 0, 1, 1, 2, 2]
    """
    low = 0        # Boundary for 0s
    mid = 0        # Current element
    high = len(nums) - 1  # Boundary for 2s

    while mid <= high:
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 2:
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1
        else:  # nums[mid] == 1
            mid += 1


def three_way_partition(nums: list, pivot: int) -> None:
    """
    Generic three-way partition around a pivot value.

    Elements less than pivot come first, then equal, then greater.

    Args:
        nums: List to partition
        pivot: Value to partition around
    """
    low = mid = 0
    high = len(nums) - 1

    while mid <= high:
        if nums[mid] < pivot:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] > pivot:
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1
        else:
            mid += 1
```

### Trace Through Example

```python
def sort_colors_traced(nums: list) -> None:
    """Sort colors with trace output."""
    low = mid = 0
    high = len(nums) - 1

    print(f"Initial: {nums}")
    print(f"low={low}, mid={mid}, high={high}\n")

    step = 0
    while mid <= high:
        step += 1
        print(f"Step {step}: Examining nums[{mid}] = {nums[mid]}")

        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            print(f"  Swapped with low, low++ mid++")
            low += 1
            mid += 1
        elif nums[mid] == 2:
            nums[mid], nums[high] = nums[high], nums[mid]
            print(f"  Swapped with high, high--")
            high -= 1
        else:
            print(f"  It's 1, mid++")
            mid += 1

        print(f"  Result: {nums}, low={low}, mid={mid}, high={high}\n")

# Example:
# sort_colors_traced([2, 0, 2, 1, 1, 0])
```

### Variations

```python
def move_zeros_to_end(nums: list) -> None:
    """
    Two-way partition: non-zeros first, zeros last.
    Simpler than three-way, just two regions.
    """
    non_zero = 0

    for i in range(len(nums)):
        if nums[i] != 0:
            nums[non_zero], nums[i] = nums[i], nums[non_zero]
            non_zero += 1


def partition_odd_even(nums: list) -> None:
    """
    Partition odd and even numbers.
    Two-way partition variant.
    """
    left = 0
    right = len(nums) - 1

    while left < right:
        while left < right and nums[left] % 2 == 0:
            left += 1
        while left < right and nums[right] % 2 == 1:
            right -= 1

        if left < right:
            nums[left], nums[right] = nums[right], nums[left]


def wiggle_sort(nums: list) -> None:
    """
    Reorder so nums[0] <= nums[1] >= nums[2] <= nums[3]...

    Uses three-way partition + interleaving.
    """
    import statistics
    median = statistics.median(nums)

    # Three-way partition around median
    n = len(nums)
    low = 0
    mid = 0
    high = n - 1

    while mid <= high:
        if nums[mid] < median:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] > median:
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1
        else:
            mid += 1
```

## Common Patterns

### Pattern 1: Sort Three Values

**When to use:** Array contains exactly three distinct values

**Approach:**
1. Use three pointers: low, mid, high
2. Process mid until it crosses high
3. Swap 0s to low, 2s to high, skip 1s

**Example problems:** Sort Colors, Sort Array By Parity II

### Pattern 2: Partition Around Pivot

**When to use:** Divide array into groups based on comparison with pivot

**Approach:**
1. Choose pivot value
2. Apply three-way partition
3. Elements < pivot, = pivot, > pivot

**Example problems:** Quicksort partitioning, Wiggle Sort II

### Pattern 3: Two-Way Partition

**When to use:** Only two groups needed (simpler case)

**Approach:**
1. Use two pointers: left and right
2. Move elements to appropriate side

**Example problems:** Move Zeros, Partition Array, Sort Array By Parity

```python
def two_way_partition(nums: list, condition) -> int:
    """
    Generic two-way partition.
    Elements satisfying condition come first.
    Returns boundary index.
    """
    left = 0
    for right in range(len(nums)):
        if condition(nums[right]):
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
    return left
```

## Interview Tips

### Questions to Ask the Interviewer

- "How many distinct values are there?" (Determines if DNF applies)
- "Should I sort in-place?" (Usually yes for this algorithm)
- "Is the order within each group important?" (Affects approach)
- "What are the possible values?" (Helps choose pivot)

### Common Mistakes to Avoid

- **Advancing mid after swapping with high:** Don't know what came from high
- **Wrong termination condition:** Should be `mid <= high`, not `mid < high`
- **Forgetting to swap:** Just updating pointers doesn't move elements
- **Wrong pointer updates:** low moves with mid for 0s, not for 2s

### Optimization Opportunities

- **Two-way when possible:** If only two groups, simpler algorithm works
- **Count first:** Sometimes counting then filling is clearer
- **Stable partition:** DNF is not stable; if stability needed, different approach

### What Interviewers Look For

- Understanding of invariants (what each region contains)
- Correct handling of all three cases
- Explaining why mid doesn't advance when swapping with high
- Clean, bug-free implementation

## Corner Cases

- **Empty array:** Nothing to sort
- **Single element:** Already sorted
- **All same value:** Already sorted (all 0s, all 1s, or all 2s)
- **Already sorted:** Algorithm still works, just fewer swaps
- **Reverse sorted:** Most swaps needed

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sort Colors | Medium | [LeetCode 75](https://leetcode.com/problems/sort-colors) | Classic DNF |
| Move Zeroes | Easy | [LeetCode 283](https://leetcode.com/problems/move-zeroes) | Two-way partition |
| Sort Array By Parity | Easy | [LeetCode 905](https://leetcode.com/problems/sort-array-by-parity) | Two-way partition |
| Sort Array By Parity II | Easy | [LeetCode 922](https://leetcode.com/problems/sort-array-by-parity-ii) | Interleaved partition |
| Wiggle Sort II | Medium | [LeetCode 324](https://leetcode.com/problems/wiggle-sort-ii) | DNF + interleaving |
| Partition Array According to Given Pivot | Medium | [LeetCode 2161](https://leetcode.com/problems/partition-array-according-to-given-pivot) | Stable three-way |

### Recommended Practice Order

1. Start with Sort Colors - pure Dutch National Flag
2. Move to Move Zeroes - two-way partition warmup
3. Practice Sort Array By Parity - two-way variant
4. Challenge with Wiggle Sort II - combines DNF with other techniques

## Related Topics

- [Two Pointers](./03-two-pointers.md) - Foundation for partitioning
- [Array Manipulation](./11-array-manipulation.md) - More in-place operations
- [Sorting](../11-sorting/README.md) - General sorting algorithms
- [Quicksort](../11-sorting/04-quicksort.md) - Uses partitioning
