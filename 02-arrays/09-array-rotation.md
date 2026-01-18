# Array Rotation

## Overview

Array rotation involves shifting all elements of an array by k positions, where elements that fall off one end wrap around to the other. This is a common operation that appears in many interview problems, from basic rotation to more complex problems like finding the minimum in a rotated sorted array.

Understanding rotation is important because it demonstrates proficiency with in-place array manipulation and introduces the powerful "reversal algorithm" technique. Many binary search problems involve rotated arrays, so mastering this concept helps with a broader category of problems.

There are three main approaches: using extra space (simple), the reversal algorithm (optimal), and cyclic replacement (also optimal but trickier). The reversal algorithm is most commonly expected in interviews due to its elegance and clarity.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Extra Array | O(n) | O(n) |
| Reversal Algorithm | O(n) | O(1) |
| Cyclic Replacement | O(n) | O(1) |
| Rotate One-by-One | O(n × k) | O(1) |

**Analysis:**
- Every element must move: O(n) minimum
- Extra array copies each element once: O(n) time and space
- Reversal does 3 passes (3n operations): O(n) time, O(1) space

## Key Concepts

### Understanding Rotation

```python
# Right rotation by k: each element moves k positions to the right
# Elements at the end wrap to the beginning

# Original:     [1, 2, 3, 4, 5, 6, 7]
# Rotate by 3:  [5, 6, 7, 1, 2, 3, 4]

# Left rotation by k: each element moves k positions to the left
# Original:     [1, 2, 3, 4, 5, 6, 7]
# Rotate by 3:  [4, 5, 6, 7, 1, 2, 3]

# Left rotation by k == Right rotation by (n - k)
```

### Handling k > n

```python
def normalize_k(k: int, n: int) -> int:
    """
    Handle cases where k is larger than array length.
    Rotation by n positions returns to original.
    """
    if n == 0:
        return 0
    k = k % n  # k = 10, n = 7 -> k = 3
    return k
```

### The Reversal Algorithm

The insight: reversing specific parts of the array achieves rotation.

```
Original:      [1, 2, 3, 4, 5, 6, 7], k = 3

Step 1: Reverse entire array
               [7, 6, 5, 4, 3, 2, 1]

Step 2: Reverse first k elements
               [5, 6, 7, 4, 3, 2, 1]

Step 3: Reverse remaining n-k elements
               [5, 6, 7, 1, 2, 3, 4]

Result: Right rotation by 3 ✓
```

## Implementation

```python
def rotate_right(nums: list, k: int) -> None:
    """
    Rotate array to the right by k positions in-place.

    Uses the reversal algorithm for O(n) time, O(1) space.

    Args:
        nums: List to rotate
        k: Number of positions to rotate right

    Example:
        >>> nums = [1, 2, 3, 4, 5, 6, 7]
        >>> rotate_right(nums, 3)
        >>> nums
        [5, 6, 7, 1, 2, 3, 4]
    """
    if not nums:
        return

    n = len(nums)
    k = k % n  # Handle k > n

    if k == 0:
        return

    def reverse(start: int, end: int) -> None:
        """Reverse nums[start:end+1] in place."""
        while start < end:
            nums[start], nums[end] = nums[end], nums[start]
            start += 1
            end -= 1

    # Three reversals
    reverse(0, n - 1)      # Reverse entire array
    reverse(0, k - 1)      # Reverse first k elements
    reverse(k, n - 1)      # Reverse remaining n-k elements


def rotate_left(nums: list, k: int) -> None:
    """
    Rotate array to the left by k positions in-place.

    Left rotation by k == Right rotation by (n - k)
    """
    if not nums:
        return

    n = len(nums)
    k = k % n

    if k == 0:
        return

    # Convert to right rotation
    rotate_right(nums, n - k)


def rotate_with_extra_space(nums: list, k: int) -> list:
    """
    Rotate using extra space (returns new array).

    Simpler but uses O(n) extra space.
    """
    if not nums:
        return []

    n = len(nums)
    k = k % n

    return nums[-k:] + nums[:-k]
```

### Cyclic Replacement

```python
def rotate_cyclic(nums: list, k: int) -> None:
    """
    Rotate using cyclic replacement.

    Each element is moved directly to its final position.
    Handle cycles when gcd(n, k) > 1.
    """
    import math

    n = len(nums)
    k = k % n

    if k == 0:
        return

    count = 0  # Number of elements placed correctly
    start = 0

    while count < n:
        current = start
        prev = nums[start]

        while True:
            next_idx = (current + k) % n
            nums[next_idx], prev = prev, nums[next_idx]
            current = next_idx
            count += 1

            if current == start:
                break

        start += 1  # Handle multiple cycles
```

### Finding Rotation Point

```python
def find_rotation_count(nums: list) -> int:
    """
    Find how many times a sorted array was rotated.

    This equals the index of the minimum element.
    Uses binary search for O(log n) time.

    Args:
        nums: Rotated sorted array with unique elements

    Returns:
        Number of rotations (index of minimum)
    """
    if not nums:
        return 0

    left, right = 0, len(nums) - 1

    # Already sorted (not rotated)
    if nums[left] <= nums[right]:
        return 0

    while left < right:
        mid = (left + right) // 2

        if nums[mid] > nums[right]:
            # Minimum is in right half
            left = mid + 1
        else:
            # Minimum is in left half (including mid)
            right = mid

    return left


def find_minimum_in_rotated(nums: list) -> int:
    """Find minimum element in rotated sorted array."""
    rotation_count = find_rotation_count(nums)
    return nums[rotation_count] if nums else 0
```

### Search in Rotated Array

```python
def search_rotated(nums: list, target: int) -> int:
    """
    Search for target in rotated sorted array.

    Uses modified binary search.
    One half is always sorted - determine which and search accordingly.

    Time: O(log n)
    """
    if not nums:
        return -1

    left, right = 0, len(nums) - 1

    while left <= right:
        mid = (left + right) // 2

        if nums[mid] == target:
            return mid

        # Left half is sorted
        if nums[left] <= nums[mid]:
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        # Right half is sorted
        else:
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1

    return -1
```

## Common Patterns

### Pattern 1: Reversal for Rotation

**When to use:** Rotate array in-place

**Approach:**
1. Reverse entire array
2. Reverse first k elements
3. Reverse remaining n-k elements

**Example problems:** Rotate Array, Rotate String

```python
def rotate_string(s: str, goal: str) -> bool:
    """Check if goal is a rotation of s."""
    if len(s) != len(goal):
        return False
    return goal in s + s  # Clever: rotation exists in doubled string
```

### Pattern 2: Binary Search in Rotated Array

**When to use:** Search or find properties in rotated sorted array

**Approach:**
1. Find which half is sorted
2. Check if target is in sorted half
3. Eliminate half based on check

**Example problems:** Search in Rotated Sorted Array, Find Minimum

### Pattern 3: Using Modular Arithmetic

**When to use:** Calculate new positions after rotation

**Approach:**
1. New position = (old position + k) % n
2. Works for any rotation amount

**Example problems:** Rotate Array (cyclic replacement)

```python
def get_rotated_index(i: int, k: int, n: int) -> int:
    """Get new index after rotating right by k."""
    return (i + k) % n

def get_original_index(rotated_i: int, k: int, n: int) -> int:
    """Get original index given rotated index."""
    return (rotated_i - k + n) % n
```

## Interview Tips

### Questions to Ask the Interviewer

- "Rotate left or right?" (Direction matters)
- "Should I modify in-place?" (Determines extra space)
- "Can k be larger than array length?" (Need modulo)
- "Are there duplicates?" (Affects rotated array search)

### Common Mistakes to Avoid

- **Forgetting k % n:** Essential when k > n
- **Off-by-one in reversal:** Use inclusive end index
- **Wrong rotation direction:** Left vs right are different
- **Not handling k = 0:** No rotation needed

### Optimization Opportunities

- **Use built-in slicing:** For simple cases where extra space is okay
- **Reversal algorithm:** Always optimal for in-place rotation
- **Binary search:** O(log n) for finding in rotated arrays

### What Interviewers Look For

- Understanding the reversal algorithm
- Clean helper function for reversal
- Handling edge cases (empty, k=0, k>n)
- Binary search adaptation for rotated arrays

## Corner Cases

- **Empty array:** Nothing to rotate
- **Single element:** Already rotated
- **k = 0:** No change needed
- **k = n:** Returns to original
- **k > n:** Use k % n
- **All same elements:** Rotation has no visible effect

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Rotate Array | Medium | [LeetCode 189](https://leetcode.com/problems/rotate-array) | Classic reversal |
| Rotate String | Easy | [LeetCode 796](https://leetcode.com/problems/rotate-string) | String rotation check |
| Search in Rotated Sorted Array | Medium | [LeetCode 33](https://leetcode.com/problems/search-in-rotated-sorted-array) | Binary search |
| Find Minimum in Rotated Sorted Array | Medium | [LeetCode 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array) | Find rotation point |
| Search in Rotated Sorted Array II | Medium | [LeetCode 81](https://leetcode.com/problems/search-in-rotated-sorted-array-ii) | With duplicates |
| Find Rotation Count | Medium | [GfG](https://practice.geeksforgeeks.org/problems/rotation4723/1) | Count rotations |

### Recommended Practice Order

1. Start with Rotate Array - master reversal algorithm
2. Move to Rotate String - simple application
3. Practice Find Minimum in Rotated Sorted Array - binary search
4. Challenge with Search in Rotated Sorted Array - combined skills
5. Master version with duplicates for edge case handling

## Related Topics

- [Array Basics](./01-array-basics.md) - Foundation for manipulation
- [Binary Search](../12-searching/02-binary-search.md) - For rotated array search
- [Two Pointers](./03-two-pointers.md) - Reversal uses two pointers
- [Strings](../03-strings/README.md) - String rotation problems
