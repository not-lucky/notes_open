# Two Pointers

## Overview

The two pointers technique uses two indices (pointers) to traverse an array simultaneously, often moving towards each other or in the same direction. This approach transforms many O(n²) brute force solutions into O(n) solutions by eliminating redundant comparisons.

Two pointers is one of the most frequently tested patterns in technical interviews. It appears in problems involving sorted arrays, palindromes, container problems, and linked list cycle detection. The technique is elegant because it often reduces both time complexity and space complexity.

There are two main variants: **opposite direction** (pointers start at ends and move toward each other) and **same direction** (one fast, one slow pointer). Recognizing which variant to use is key to solving problems efficiently.

## Time and Space Complexity

| Pattern | Time | Space | When to Use |
|---------|------|-------|-------------|
| Opposite Direction | O(n) | O(1) | Sorted array, pair finding |
| Same Direction (Fast/Slow) | O(n) | O(1) | Remove duplicates, cycle detection |
| Sliding Window | O(n) | O(1) | Subarray/substring problems |

**Analysis:**
- Each pointer traverses the array at most once → O(n)
- Only two integer variables needed → O(1) space
- Eliminates nested loops that would be O(n²)

## Key Concepts

### Opposite Direction Pointers

Pointers start at opposite ends and move toward the center:

```python
def two_sum_sorted(arr: list, target: int) -> tuple:
    """
    Find two numbers that sum to target in sorted array.

    Uses opposite direction pointers because:
    - If sum too small, need larger number → move left pointer right
    - If sum too large, need smaller number → move right pointer left
    """
    left, right = 0, len(arr) - 1

    while left < right:
        current_sum = arr[left] + arr[right]

        if current_sum == target:
            return (left, right)
        elif current_sum < target:
            left += 1    # Need larger sum
        else:
            right -= 1   # Need smaller sum

    return (-1, -1)  # No solution found
```

### Same Direction Pointers (Fast/Slow)

Both pointers start at the beginning, one moves faster:

```python
def remove_duplicates(arr: list) -> int:
    """
    Remove duplicates in-place from sorted array.

    Slow pointer marks the position to write.
    Fast pointer scans for new unique elements.
    """
    if not arr:
        return 0

    slow = 0  # Position for next unique element

    for fast in range(1, len(arr)):
        if arr[fast] != arr[slow]:
            slow += 1
            arr[slow] = arr[fast]

    return slow + 1  # Length of unique portion
```

### When to Use Each Variant

**Opposite Direction:**
- Array is sorted
- Looking for pairs that satisfy a condition
- Problems involving "two ends" (container, palindrome)

**Same Direction:**
- Need to partition array
- Remove or count elements meeting criteria
- Linked list cycle detection

## Implementation

```python
def is_palindrome(s: str) -> bool:
    """
    Check if string is palindrome using two pointers.

    Args:
        s: Input string (may contain non-alphanumeric characters)

    Returns:
        True if s is a palindrome, False otherwise

    Example:
        >>> is_palindrome("A man, a plan, a canal: Panama")
        True
    """
    left, right = 0, len(s) - 1

    while left < right:
        # Skip non-alphanumeric characters
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1

        # Compare characters (case-insensitive)
        if s[left].lower() != s[right].lower():
            return False

        left += 1
        right -= 1

    return True


def three_sum(nums: list) -> list:
    """
    Find all unique triplets that sum to zero.

    Uses sorting + two pointers to achieve O(n²) instead of O(n³).

    Args:
        nums: List of integers

    Returns:
        List of triplets [a, b, c] where a + b + c = 0
    """
    nums.sort()
    result = []
    n = len(nums)

    for i in range(n - 2):
        # Skip duplicate first elements
        if i > 0 and nums[i] == nums[i - 1]:
            continue

        # Two pointers for remaining two elements
        left, right = i + 1, n - 1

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
```

### Container With Most Water

```python
def max_area(heights: list) -> int:
    """
    Find maximum water container area.

    Two walls at positions i and j can hold water of area:
    min(heights[i], heights[j]) * (j - i)

    We start with widest container and try to find taller walls.
    """
    left, right = 0, len(heights) - 1
    max_water = 0

    while left < right:
        # Calculate current area
        width = right - left
        height = min(heights[left], heights[right])
        max_water = max(max_water, width * height)

        # Move the shorter wall (keeping taller might find better match)
        if heights[left] < heights[right]:
            left += 1
        else:
            right -= 1

    return max_water
```

### Move Zeros

```python
def move_zeros(nums: list) -> None:
    """
    Move all zeros to end, maintaining relative order of non-zeros.

    In-place modification using same-direction two pointers.
    """
    slow = 0  # Position for next non-zero

    # Move all non-zeros to the front
    for fast in range(len(nums)):
        if nums[fast] != 0:
            nums[slow] = nums[fast]
            slow += 1

    # Fill remaining positions with zeros
    for i in range(slow, len(nums)):
        nums[i] = 0
```

## Common Patterns

### Pattern 1: Pair Sum in Sorted Array

**When to use:** Finding pairs with a specific sum in a sorted array

**Approach:**
1. Initialize left = 0, right = n - 1
2. Calculate sum of arr[left] + arr[right]
3. If sum < target, move left right; if sum > target, move right left
4. If sum == target, found the pair

**Example problems:** Two Sum II, Two Sum Less Than K

### Pattern 2: Partitioning

**When to use:** Rearranging array based on a condition

**Approach:**
1. Use slow pointer to track "boundary" of processed elements
2. Fast pointer scans all elements
3. When condition met, swap with slow and advance slow

**Example problems:** Move Zeros, Remove Element, Sort Colors

```python
def partition_by_condition(nums: list, condition) -> int:
    """Generic partition: elements meeting condition go first."""
    slow = 0
    for fast in range(len(nums)):
        if condition(nums[fast]):
            nums[slow], nums[fast] = nums[fast], nums[slow]
            slow += 1
    return slow
```

### Pattern 3: Squeezing from Both Ends

**When to use:** Optimization problems involving two ends

**Approach:**
1. Start at both ends
2. Calculate current value
3. Move the pointer that might lead to improvement

**Example problems:** Container With Most Water, Trapping Rain Water

## Interview Tips

### Questions to Ask the Interviewer

- "Is the array sorted?" (Opposite direction often needs sorted)
- "Should I modify the array in-place?" (Two pointers enables O(1) space)
- "Are there duplicates?" (May need to skip duplicates)
- "What if multiple solutions exist?" (Return first? All?)

### Common Mistakes to Avoid

- **Wrong termination condition:** `left < right` vs `left <= right`
- **Infinite loops:** Forgetting to move pointers
- **Off-by-one errors:** Be careful with boundaries
- **Not handling duplicates:** Can cause duplicate results or infinite loops
- **Using on unsorted arrays:** Opposite direction needs sorted input

### Optimization Opportunities

- **Sort first:** If not sorted, sorting + two pointers may be better than O(n²)
- **Skip duplicates:** Add duplicate skipping to avoid redundant work
- **Early termination:** Exit early when target found

### What Interviewers Look For

- Recognizing when two pointers applies
- Correctly choosing opposite vs same direction
- Clean loop termination conditions
- Handling edge cases (empty, single element)

## Corner Cases

- **Empty array:** Return appropriate default
- **Single element:** Often trivially true/false
- **All same elements:** Test duplicate handling
- **No valid pair exists:** Return indication (-1, None, empty list)
- **Target at boundaries:** Ensure pointers can reach ends

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Two Sum II - Input Array Is Sorted | Medium | [LeetCode 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted) | Classic opposite direction |
| Valid Palindrome | Easy | [LeetCode 125](https://leetcode.com/problems/valid-palindrome) | Opposite direction with skipping |
| Remove Duplicates from Sorted Array | Easy | [LeetCode 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array) | Same direction |
| Move Zeros | Easy | [LeetCode 283](https://leetcode.com/problems/move-zeroes) | Same direction partitioning |
| Container With Most Water | Medium | [LeetCode 11](https://leetcode.com/problems/container-with-most-water) | Greedy two pointers |
| 3Sum | Medium | [LeetCode 15](https://leetcode.com/problems/3sum) | Fixed + two pointers |
| Trapping Rain Water | Hard | [LeetCode 42](https://leetcode.com/problems/trapping-rain-water) | Two pointers or stack |

### Recommended Practice Order

1. Start with Two Sum II - foundational opposite direction
2. Move to Valid Palindrome - adds skipping logic
3. Practice Remove Duplicates - same direction basics
4. Challenge with 3Sum - combines loop with two pointers
5. Master Trapping Rain Water - advanced application

## Related Topics

- [Sliding Window](./04-sliding-window.md) - Extension of two pointers for subarray problems
- [Array Basics](./01-array-basics.md) - Foundation for all array techniques
- [Linked Lists](../05-linked-lists/README.md) - Two pointers for cycle detection
