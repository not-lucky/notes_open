# Sliding Window Pattern

## Overview

The sliding window pattern maintains a subset of elements as a "window" that slides through an array or string. Instead of recalculating from scratch for each position, we update the window incrementally by adding new elements and removing old ones.

There are two main variations: fixed-size windows (find property of all k-length subarrays) and variable-size windows (find smallest/largest subarray satisfying a condition). Both achieve O(n) time by ensuring each element is added and removed from the window at most once.

This pattern dominates substring and subarray problems in interviews. It's a favorite because it tests your ability to maintain state efficiently and handle the window expansion/contraction logic correctly.

## Time and Space Complexity

| Variation | Time | Space | Notes |
|-----------|------|-------|-------|
| Fixed size | O(n) | O(1) or O(k) | Single pass, constant window |
| Variable size | O(n) | O(k) | k = distinct elements in window |
| With hashmap | O(n) | O(alphabet) | For character frequency problems |

**Analysis:**
- Time is O(n) because left and right pointers each move at most n times total
- Space depends on what state we track in the window (sum vs frequency map)
- Each element enters window once (right++) and exits once (left++)

## Key Concepts

### Fixed Size Window
Window size is known in advance. Slide by adding new element on right and removing old element on left simultaneously. Useful for "maximum sum of k elements" type problems.

### Variable Size Window - Find Minimum
Expand window until condition is met, then shrink from left to find minimum window satisfying condition. Used for "minimum window substring" problems.

### Variable Size Window - Find Maximum
Expand window while condition is valid. When condition breaks, shrink until valid again. Track maximum valid window size. Used for "longest substring" problems.

## Implementation

```python
def max_sum_subarray(nums: list[int], k: int) -> int:
    """
    Find maximum sum of any k consecutive elements.

    Args:
        nums: Array of integers
        k: Window size

    Returns:
        Maximum sum of k consecutive elements

    Example:
        >>> max_sum_subarray([2, 1, 5, 1, 3, 2], 3)
        9
    """
    if len(nums) < k:
        return 0

    # Calculate sum of first window
    window_sum = sum(nums[:k])
    max_sum = window_sum

    # Slide the window
    for i in range(k, len(nums)):
        # Add new element, remove old element
        window_sum += nums[i] - nums[i - k]
        max_sum = max(max_sum, window_sum)

    return max_sum


def min_subarray_sum(nums: list[int], target: int) -> int:
    """
    Find length of minimum subarray with sum >= target.

    Args:
        nums: Array of positive integers
        target: Target sum

    Returns:
        Minimum length, or 0 if no such subarray

    Example:
        >>> min_subarray_sum([2, 3, 1, 2, 4, 3], 7)
        2
    """
    min_length = float('inf')
    window_sum = 0
    left = 0

    for right in range(len(nums)):
        # Expand window
        window_sum += nums[right]

        # Contract window while condition is met
        while window_sum >= target:
            min_length = min(min_length, right - left + 1)
            window_sum -= nums[left]
            left += 1

    return min_length if min_length != float('inf') else 0
```

### Variations

```python
def longest_substring_k_distinct(s: str, k: int) -> int:
    """Find longest substring with at most k distinct characters."""
    char_count = {}
    left = 0
    max_length = 0

    for right in range(len(s)):
        # Add character to window
        char_count[s[right]] = char_count.get(s[right], 0) + 1

        # Shrink window if too many distinct characters
        while len(char_count) > k:
            char_count[s[left]] -= 1
            if char_count[s[left]] == 0:
                del char_count[s[left]]
            left += 1

        max_length = max(max_length, right - left + 1)

    return max_length


def min_window_substring(s: str, t: str) -> str:
    """Find minimum window in s containing all characters of t."""
    if not t or not s:
        return ""

    # Count characters needed
    need = {}
    for c in t:
        need[c] = need.get(c, 0) + 1

    required = len(need)  # Unique characters needed
    formed = 0  # Unique characters with required count in window
    window = {}

    left = 0
    min_len = float('inf')
    result = (0, 0)

    for right in range(len(s)):
        # Add character to window
        c = s[right]
        window[c] = window.get(c, 0) + 1

        if c in need and window[c] == need[c]:
            formed += 1

        # Contract window while valid
        while formed == required:
            # Update result
            if right - left + 1 < min_len:
                min_len = right - left + 1
                result = (left, right + 1)

            # Remove from left
            c = s[left]
            window[c] -= 1
            if c in need and window[c] < need[c]:
                formed -= 1
            left += 1

    return s[result[0]:result[1]] if min_len != float('inf') else ""
```

## Common Patterns

### Pattern 1: Fixed Size Maximum/Minimum
**When to use:** Find property (max/min/average) of all windows of size k

**Approach:**
1. Calculate initial window of size k
2. Slide by adding nums[right], removing nums[right - k]
3. Update answer at each position

**Example problems:** Max Sum Subarray, Maximum Average Subarray, Max of Min in Windows

### Pattern 2: Variable Size - Find Minimum
**When to use:** Minimum subarray/substring satisfying a condition

**Approach:**
1. Expand right until condition met
2. While condition met: update minimum, shrink left
3. Continue until right reaches end

**Example problems:** Minimum Size Subarray Sum, Minimum Window Substring

### Pattern 3: Variable Size - Find Maximum
**When to use:** Maximum/longest subarray/substring satisfying a condition

**Approach:**
1. Expand right, update window state
2. While condition violated: shrink left
3. Update maximum when condition valid

**Example problems:** Longest Substring Without Repeating, Longest Substring with K Distinct

### Pattern 4: Window with Frequency Map
**When to use:** Constraints involve character/element frequencies

**Approach:**
1. Use hashmap to track frequencies in window
2. Expand/contract based on frequency constraints
3. Update map on each add/remove

**Example problems:** Permutation in String, Find All Anagrams

## Interview Tips

### Questions to Ask the Interviewer
- Is window size fixed or do I need to find optimal size?
- What about empty input or target larger than array sum?
- Are all numbers positive? (Affects which problems are solvable)
- For string problems: case sensitive? ASCII only?

### Common Mistakes to Avoid
- Off-by-one errors in window size calculation
- Forgetting to update window state when contracting
- Not handling the case where no valid window exists
- Using wrong comparison (> vs >=) for sum conditions

### Optimization Opportunities
- Use array instead of hashmap for character frequencies (fixed alphabet)
- Early termination when minimum possible is found
- Deque for monotonic window problems

### What Interviewers Look For
- Recognizing that subarray/substring + contiguous = sliding window
- Correctly deciding fixed vs variable window
- Proper handling of window expansion and contraction
- Clean state management

## Corner Cases

- **Empty input:** Return 0 or empty string
- **k larger than array:** Return 0 or handle appropriately
- **No valid window:** Return sentinel value (0, -1, empty)
- **Single element:** Window of size 1, check if valid
- **All same characters:** Window might be entire string
- **Target larger than total sum:** No valid window exists

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Maximum Average Subarray I | Easy | [LeetCode 643](https://leetcode.com/problems/maximum-average-subarray-i) | Fixed window |
| Minimum Size Subarray Sum | Medium | [LeetCode 209](https://leetcode.com/problems/minimum-size-subarray-sum) | Variable - find minimum |
| Longest Substring Without Repeating | Medium | [LeetCode 3](https://leetcode.com/problems/longest-substring-without-repeating-characters) | Variable - find maximum |
| Permutation in String | Medium | [LeetCode 567](https://leetcode.com/problems/permutation-in-string) | Fixed window + frequency |
| Find All Anagrams in String | Medium | [LeetCode 438](https://leetcode.com/problems/find-all-anagrams-in-a-string) | Fixed window + frequency |
| Minimum Window Substring | Hard | [LeetCode 76](https://leetcode.com/problems/minimum-window-substring) | Variable window + frequency |
| Sliding Window Maximum | Hard | [LeetCode 239](https://leetcode.com/problems/sliding-window-maximum) | Monotonic deque |

### Recommended Practice Order
1. Start with Maximum Average Subarray for fixed window basics
2. Practice Minimum Size Subarray Sum for variable window
3. Master Longest Substring Without Repeating (most common in interviews)
4. Challenge with Minimum Window Substring

## Related Topics

- [Two Pointers Pattern](./01-two-pointers-pattern.md) - Related technique
- [Arrays](../02-arrays/README.md) - Foundation for sliding window
- [Strings](../03-strings/README.md) - Common sliding window domain
- [Hashing](../04-hashing/README.md) - Frequency tracking in window
