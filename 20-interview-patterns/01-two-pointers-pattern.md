# Two Pointers Pattern

## Overview

The two pointers pattern uses two references that move through an array or string to solve problems efficiently. Instead of using nested loops (O(n²)), two pointers typically achieve O(n) time complexity by exploiting properties like sorted order or specific constraints.

This pattern appears in many variations: pointers moving toward each other (opposite ends), moving in the same direction (slow/fast), or operating on two separate arrays. The key insight is that certain relationships between elements let us eliminate multiple possibilities with each pointer movement.

Two pointers is one of the most frequently tested patterns in interviews. Companies love it because it tests your ability to recognize when brute force can be optimized and demonstrates understanding of invariants and loop termination.

## Time and Space Complexity

| Variation | Time | Space | Notes |
|-----------|------|-------|-------|
| Opposite ends | O(n) | O(1) | Single pass from both ends |
| Same direction | O(n) | O(1) | Fast/slow pointers |
| Two arrays | O(n + m) | O(1) | One pointer per array |

**Analysis:**
- Time is O(n) because each element is visited at most once by each pointer
- Space is O(1) because we only use two index variables regardless of input size
- The key invariant: pointers never backtrack, guaranteeing linear time

## Key Concepts

### Opposite Direction Pointers
Start one pointer at the beginning and one at the end. Move them toward each other based on a condition. Useful for sorted arrays where you need to find pairs with specific properties.

### Same Direction Pointers
Both pointers start at the beginning. The fast pointer explores ahead while the slow pointer marks a boundary. Useful for removing duplicates, partitioning, or maintaining a window.

### Two Array Pointers
One pointer per sorted array. Compare elements and advance the appropriate pointer. Used for merging, finding intersections, or comparing arrays.

## Implementation

```python
def two_sum_sorted(nums: list[int], target: int) -> list[int]:
    """
    Find two numbers in sorted array that sum to target.

    Args:
        nums: Sorted array of integers
        target: Target sum to find

    Returns:
        Indices of the two numbers (1-indexed per LeetCode convention)

    Example:
        >>> two_sum_sorted([2, 7, 11, 15], 9)
        [1, 2]
    """
    left, right = 0, len(nums) - 1

    while left < right:
        current_sum = nums[left] + nums[right]

        if current_sum == target:
            return [left + 1, right + 1]
        elif current_sum < target:
            # Need larger sum, move left pointer right
            left += 1
        else:
            # Need smaller sum, move right pointer left
            right -= 1

    return []  # No solution found


def remove_duplicates(nums: list[int]) -> int:
    """
    Remove duplicates from sorted array in-place.

    Args:
        nums: Sorted array (modified in-place)

    Returns:
        Length of array with duplicates removed

    Example:
        >>> nums = [1, 1, 2, 2, 3]
        >>> remove_duplicates(nums)
        3
        >>> nums[:3]
        [1, 2, 3]
    """
    if not nums:
        return 0

    # slow marks the position for next unique element
    slow = 0

    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]

    return slow + 1
```

### Variations

```python
def three_sum(nums: list[int]) -> list[list[int]]:
    """Find all unique triplets that sum to zero."""
    nums.sort()
    result = []

    for i in range(len(nums) - 2):
        # Skip duplicates for first element
        if i > 0 and nums[i] == nums[i - 1]:
            continue

        # Two pointers for remaining two elements
        left, right = i + 1, len(nums) - 1

        while left < right:
            total = nums[i] + nums[left] + nums[right]

            if total == 0:
                result.append([nums[i], nums[left], nums[right]])
                # Skip duplicates
                while left < right and nums[left] == nums[left + 1]:
                    left += 1
                while left < right and nums[right] == nums[right - 1]:
                    right -= 1
                left += 1
                right -= 1
            elif total < 0:
                left += 1
            else:
                right -= 1

    return result


def container_with_most_water(height: list[int]) -> int:
    """Find maximum water area between vertical lines."""
    left, right = 0, len(height) - 1
    max_area = 0

    while left < right:
        # Area = width * min height
        width = right - left
        h = min(height[left], height[right])
        max_area = max(max_area, width * h)

        # Move the shorter line inward
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1

    return max_area
```

## Common Patterns

### Pattern 1: Pair Sum in Sorted Array
**When to use:** Finding two elements with a specific sum/difference in a sorted array

**Approach:**
1. Initialize left at 0, right at end
2. Calculate sum/difference
3. Move left right if too small, right left if too large
4. Stop when condition met or pointers meet

**Example problems:** Two Sum II, Two Sum Less Than K, 3Sum Closest

### Pattern 2: Remove/Partition Elements
**When to use:** Modifying array in-place, removing elements, or partitioning

**Approach:**
1. Slow pointer marks boundary of "good" elements
2. Fast pointer scans through array
3. When fast finds valid element, copy to slow position
4. Return slow + 1 as new length

**Example problems:** Remove Duplicates, Remove Element, Move Zeros

### Pattern 3: Container/Area Problems
**When to use:** Maximizing area or volume between two points

**Approach:**
1. Start from widest possible (ends of array)
2. Calculate current area
3. Move the smaller side inward (can only improve)
4. Continue until pointers meet

**Example problems:** Container With Most Water, Trapping Rain Water

### Pattern 4: Two Array Comparison
**When to use:** Merging sorted arrays or finding common elements

**Approach:**
1. One pointer per array, both start at 0
2. Compare elements, process smaller one
3. Advance the pointer of the processed element
4. Handle remaining elements when one array exhausted

**Example problems:** Merge Sorted Array, Intersection of Two Arrays

## Interview Tips

### Questions to Ask the Interviewer
- Is the input array sorted? (Crucial for two pointers)
- Can there be duplicates?
- Should I modify in-place or return a new array?
- What if there's no valid answer?

### Common Mistakes to Avoid
- Forgetting to handle duplicates (especially in 3Sum)
- Off-by-one errors in loop termination (`left < right` vs `left <= right`)
- Not considering empty array or single element cases
- Modifying pointers incorrectly in same-direction pattern

### Optimization Opportunities
- Two pointers often optimizes O(n²) brute force to O(n)
- Can sometimes avoid sorting by using hashmap (trade-off)
- For k-sum problems, reduce to two-sum with recursion

### What Interviewers Look For
- Recognition that sorted + pair finding = two pointers
- Correct loop invariants and termination conditions
- Handling duplicates cleanly
- Explaining why each pointer moves as it does

## Corner Cases

- **Empty input:** Return empty/0 immediately
- **Single element:** Usually can't form pairs, return early
- **All duplicates:** Same-direction pattern must handle correctly
- **No valid answer:** Return appropriate sentinel value
- **Negative numbers:** Two pointers works fine with negatives in sorted arrays
- **Large input:** O(n) is efficient, but verify no overflow in sum calculations

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Two Sum II | Easy | [LeetCode 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted) | Classic sorted two sum |
| Remove Duplicates from Sorted Array | Easy | [LeetCode 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array) | Same direction pattern |
| Move Zeroes | Easy | [LeetCode 283](https://leetcode.com/problems/move-zeroes) | Partition pattern |
| 3Sum | Medium | [LeetCode 15](https://leetcode.com/problems/3sum) | Two pointers + iteration |
| Container With Most Water | Medium | [LeetCode 11](https://leetcode.com/problems/container-with-most-water) | Greedy + two pointers |
| Trapping Rain Water | Hard | [LeetCode 42](https://leetcode.com/problems/trapping-rain-water) | Two pointer optimization |
| 4Sum | Medium | [LeetCode 18](https://leetcode.com/problems/4sum) | Generalized k-sum |

### Recommended Practice Order
1. Start with Two Sum II to understand basic opposite-direction pointers
2. Practice Remove Duplicates for same-direction pattern
3. Master 3Sum - combines iteration with two pointers
4. Challenge yourself with Trapping Rain Water

## Related Topics

- [Arrays](../02-arrays/README.md) - Foundation for two pointers
- [Sliding Window Pattern](./02-sliding-window-pattern.md) - Related same-direction technique
- [Fast Slow Pointers](./03-fast-slow-pointers.md) - Specialized two pointer variant
- [Binary Search](../12-searching/01-binary-search.md) - Another O(log n) search technique
