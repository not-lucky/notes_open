# Sliding Window

## Overview

The sliding window technique maintains a "window" (a contiguous subarray or substring) that expands or contracts as you traverse the array. Instead of recalculating from scratch for each position, you update the window incrementally—adding new elements and removing old ones—achieving O(n) time for many problems that would otherwise require O(n²).

Sliding window is one of the most powerful array patterns for interview problems. It appears in problems involving subarrays, substrings, and sequences where you need to find optimal contiguous segments. The technique comes in two flavors: fixed-size windows and variable-size windows.

The key insight is recognizing when a problem asks for "contiguous" elements with some property (sum, length, character count). Once you identify this pattern, the implementation follows a predictable structure.

## Time and Space Complexity

| Pattern | Time | Space | When to Use |
|---------|------|-------|-------------|
| Fixed Window | O(n) | O(1) or O(k) | Window size is given |
| Variable Window | O(n) | O(1) or O(k) | Find min/max window with property |
| With Hash Map | O(n) | O(k) | Track element frequencies |

**Analysis:**
- Each element is added to window once, removed once → O(n)
- Only tracking window state (sum, count, map) → O(1) to O(k) space
- Much better than O(n²) brute force checking every subarray

## Key Concepts

### Fixed-Size Window

Window size is predetermined; slide it across the array:

```python
def max_sum_subarray_k(arr: list, k: int) -> int:
    """
    Find maximum sum of any subarray of size k.

    Fixed window: add right element, remove left element.
    """
    if len(arr) < k:
        return 0

    # Calculate sum of first window
    window_sum = sum(arr[:k])
    max_sum = window_sum

    # Slide window: add right, remove left
    for i in range(k, len(arr)):
        window_sum += arr[i]       # Add new element
        window_sum -= arr[i - k]   # Remove old element
        max_sum = max(max_sum, window_sum)

    return max_sum
```

### Variable-Size Window

Window expands and contracts to find optimal size:

```python
def min_subarray_sum(arr: list, target: int) -> int:
    """
    Find minimum length subarray with sum >= target.

    Variable window: expand right until valid, contract left to minimize.
    """
    n = len(arr)
    min_length = float('inf')
    window_sum = 0
    left = 0

    for right in range(n):
        window_sum += arr[right]  # Expand window

        while window_sum >= target:  # Contract while valid
            min_length = min(min_length, right - left + 1)
            window_sum -= arr[left]
            left += 1

    return min_length if min_length != float('inf') else 0
```

### Window State

Track what you need to know about current window:

```python
# Common window states:
window_sum = 0           # Sum of elements
window_count = 0         # Count of specific elements
window_freq = {}         # Frequency map of elements
window_set = set()       # Unique elements in window
window_min = float('inf') # Min/max in window (may need deque)
```

## Implementation

```python
def length_of_longest_substring(s: str) -> int:
    """
    Find length of longest substring without repeating characters.

    Variable window with character set to track uniqueness.

    Args:
        s: Input string

    Returns:
        Length of longest substring with all unique characters

    Example:
        >>> length_of_longest_substring("abcabcbb")
        3  # "abc"
    """
    char_index = {}  # Last seen index of each character
    max_length = 0
    left = 0

    for right, char in enumerate(s):
        # If char seen and within current window, shrink window
        if char in char_index and char_index[char] >= left:
            left = char_index[char] + 1

        char_index[char] = right
        max_length = max(max_length, right - left + 1)

    return max_length


def find_anagrams(s: str, p: str) -> list:
    """
    Find all start indices of p's anagrams in s.

    Fixed window of size len(p) with frequency matching.

    Args:
        s: String to search in
        p: Pattern to find anagrams of

    Returns:
        List of starting indices where anagrams occur
    """
    from collections import Counter

    if len(p) > len(s):
        return []

    p_count = Counter(p)
    window_count = Counter(s[:len(p)])
    result = []

    if window_count == p_count:
        result.append(0)

    # Slide window
    for i in range(len(p), len(s)):
        # Add new character
        window_count[s[i]] += 1

        # Remove old character
        old_char = s[i - len(p)]
        window_count[old_char] -= 1
        if window_count[old_char] == 0:
            del window_count[old_char]

        # Check if anagram
        if window_count == p_count:
            result.append(i - len(p) + 1)

    return result
```

### Minimum Window Substring

```python
def min_window(s: str, t: str) -> str:
    """
    Find minimum window in s that contains all characters of t.

    Variable window: expand until valid, contract to minimize.
    """
    from collections import Counter

    if not s or not t or len(s) < len(t):
        return ""

    t_count = Counter(t)
    required = len(t_count)  # Unique characters needed

    left = 0
    formed = 0  # Unique characters with required frequency
    window_count = {}

    # (window length, left, right)
    result = (float('inf'), 0, 0)

    for right, char in enumerate(s):
        # Add character to window
        window_count[char] = window_count.get(char, 0) + 1

        # Check if current character satisfies t requirement
        if char in t_count and window_count[char] == t_count[char]:
            formed += 1

        # Try to contract window
        while formed == required:
            # Update result if smaller window found
            if right - left + 1 < result[0]:
                result = (right - left + 1, left, right)

            # Remove left character
            left_char = s[left]
            window_count[left_char] -= 1
            if left_char in t_count and window_count[left_char] < t_count[left_char]:
                formed -= 1

            left += 1

    return "" if result[0] == float('inf') else s[result[1]:result[2] + 1]
```

### Maximum of Sliding Window

```python
from collections import deque

def max_sliding_window(nums: list, k: int) -> list:
    """
    Find maximum in each sliding window of size k.

    Uses monotonic deque to track potential maximums.
    """
    if not nums or k == 0:
        return []

    dq = deque()  # Stores indices, values are decreasing
    result = []

    for i in range(len(nums)):
        # Remove indices outside window
        while dq and dq[0] < i - k + 1:
            dq.popleft()

        # Remove smaller elements (they can't be maximum)
        while dq and nums[dq[-1]] < nums[i]:
            dq.pop()

        dq.append(i)

        # Add to result once window is fully formed
        if i >= k - 1:
            result.append(nums[dq[0]])

    return result
```

## Common Patterns

### Pattern 1: Fixed Window - Calculate Property

**When to use:** Window size k is given, calculate property of each window

**Approach:**
1. Initialize window with first k elements
2. Calculate initial property (sum, max, etc.)
3. Slide: add right element, remove left element, update property

**Example problems:** Maximum Average Subarray, Find All Anagrams

```python
def fixed_window_template(arr: list, k: int):
    """Template for fixed-size sliding window."""
    # Initialize first window
    window_property = calculate(arr[:k])
    result = window_property

    # Slide window
    for i in range(k, len(arr)):
        # Add arr[i], remove arr[i-k]
        update_window(arr[i], arr[i - k])
        result = combine(result, window_property)

    return result
```

### Pattern 2: Variable Window - Find Optimal

**When to use:** Find shortest/longest window satisfying a condition

**Approach:**
1. Expand right until condition is met
2. Contract left while condition still holds (for minimum) or until it breaks (for maximum)
3. Track best window found

**Example problems:** Minimum Size Subarray Sum, Longest Substring Without Repeating

```python
def variable_window_template(arr: list, target):
    """Template for variable-size sliding window."""
    left = 0
    window_state = initial_state()
    result = initial_result()

    for right in range(len(arr)):
        # Expand: add arr[right] to window
        update_state(arr[right])

        # Contract: while window is valid/invalid (depending on problem)
        while should_contract(window_state, target):
            # Update result if needed
            result = update_result(left, right)
            # Remove arr[left] from window
            remove_from_state(arr[left])
            left += 1

    return result
```

### Pattern 3: Window with Frequency Map

**When to use:** Tracking counts of elements in window

**Approach:**
1. Use dict/Counter for frequency tracking
2. Increment count when adding, decrement when removing
3. Delete keys when count reaches 0 (for accurate len())

**Example problems:** Permutation in String, Minimum Window Substring

## Interview Tips

### Questions to Ask the Interviewer

- "Are we looking for a contiguous subarray/substring?" (Confirms sliding window)
- "Is the window size fixed or do I need to find optimal size?"
- "Are all elements positive?" (Affects whether two-pointer approach works)
- "What if no valid window exists?"

### Common Mistakes to Avoid

- **Forgetting to shrink window:** Variable window must contract
- **Off-by-one in window size:** `right - left + 1` is the size
- **Not removing zero-count keys:** Affects frequency map comparison
- **Using wrong loop condition:** `while` for contraction, `for` for expansion

### Optimization Opportunities

- **Use Counter:** Python's Counter simplifies frequency tracking
- **Early termination:** Stop if optimal found
- **Avoid recalculation:** Update incrementally, don't recalculate from scratch

### What Interviewers Look For

- Identifying sliding window pattern
- Correct expansion and contraction logic
- Efficient state management (O(1) updates)
- Clean handling of window boundaries

## Corner Cases

- **Empty array:** Return appropriate default
- **k larger than array:** Handle invalid window size
- **No valid window:** Return indication (0, -1, empty string)
- **Single element window:** Works for k=1
- **Entire array is the window:** Handle k=n case

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Maximum Average Subarray I | Easy | [LeetCode 643](https://leetcode.com/problems/maximum-average-subarray-i) | Fixed window |
| Longest Substring Without Repeating | Medium | [LeetCode 3](https://leetcode.com/problems/longest-substring-without-repeating-characters) | Variable window |
| Find All Anagrams in a String | Medium | [LeetCode 438](https://leetcode.com/problems/find-all-anagrams-in-a-string) | Fixed window + frequency |
| Minimum Size Subarray Sum | Medium | [LeetCode 209](https://leetcode.com/problems/minimum-size-subarray-sum) | Variable window |
| Sliding Window Maximum | Hard | [LeetCode 239](https://leetcode.com/problems/sliding-window-maximum) | Monotonic deque |
| Minimum Window Substring | Hard | [LeetCode 76](https://leetcode.com/problems/minimum-window-substring) | Variable + frequency |

### Recommended Practice Order

1. Start with Maximum Average Subarray - simple fixed window
2. Move to Longest Substring Without Repeating - variable window
3. Practice Find All Anagrams - fixed window with frequency
4. Challenge with Minimum Window Substring - variable + frequency
5. Master Sliding Window Maximum - monotonic deque technique

## Related Topics

- [Two Pointers](./03-two-pointers.md) - Foundation for sliding window
- [Prefix Sum](./05-prefix-sum.md) - Alternative for range queries
- [Hashing](../04-hashing/README.md) - For frequency tracking
- [Strings](../03-strings/README.md) - Substring problems
