# Substring Problems

## Overview

Substring problems involve finding, counting, or analyzing contiguous portions of a string that satisfy certain conditions. These are among the most common string problems in technical interviews, often combining string manipulation with sliding window techniques, hash maps, and dynamic programming.

The classic "longest substring" variants test your ability to efficiently track character frequencies while sliding through the string. Understanding when to expand and contract the window, and how to maintain state during these operations, is crucial for solving these problems optimally.

Substring problems are interview favorites because they have clean O(n) solutions that aren't immediately obvious, test multiple skills (hashing, two pointers, string manipulation), and have many variations with similar core techniques.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Longest without repeating | O(n) | O(n) | O(n) | O(min(n,k))* |
| Longest with k distinct | O(n) | O(n) | O(n) | O(k) |
| Minimum window substring | O(n) | O(n) | O(n) | O(m)** |
| All substrings count | O(n) | O(n²) | O(n²) | O(n) |

*k = alphabet size
**m = pattern length

**Analysis:**
- Sliding window achieves O(n) by visiting each character at most twice
- Hash map tracks character frequencies in O(1) per operation
- Naive approaches are O(n²) or O(n³) without sliding window
- Space depends on number of unique characters tracked

## Key Concepts

### Sliding Window with Hash Map

The core technique for substring problems:

```python
def longest_substring_without_repeating(s: str) -> int:
    """
    Find length of longest substring without repeating characters.
    LeetCode 3 - classic sliding window.

    Args:
        s: Input string

    Returns:
        Length of longest substring without repeating chars

    Example:
        >>> longest_substring_without_repeating("abcabcbb")
        3  # "abc"
    """
    char_index = {}  # Last seen index of each character
    max_length = 0
    left = 0

    for right, char in enumerate(s):
        # If char seen and within current window, shrink
        if char in char_index and char_index[char] >= left:
            left = char_index[char] + 1

        char_index[char] = right
        max_length = max(max_length, right - left + 1)

    return max_length
```

### At Most K Distinct Characters

Template for "at most k" problems:

```python
def longest_substring_k_distinct(s: str, k: int) -> int:
    """
    Longest substring with at most k distinct characters.

    Args:
        s: Input string
        k: Maximum distinct characters allowed

    Returns:
        Length of longest valid substring

    Example:
        >>> longest_substring_k_distinct("eceba", 2)
        3  # "ece"
    """
    if k == 0:
        return 0

    char_count = {}
    max_length = 0
    left = 0

    for right, char in enumerate(s):
        # Expand: add current char
        char_count[char] = char_count.get(char, 0) + 1

        # Contract: remove chars until ≤ k distinct
        while len(char_count) > k:
            left_char = s[left]
            char_count[left_char] -= 1
            if char_count[left_char] == 0:
                del char_count[left_char]
            left += 1

        max_length = max(max_length, right - left + 1)

    return max_length
```

### Minimum Window Containing Pattern

Find smallest window containing all pattern characters:

```python
def min_window_substring(s: str, t: str) -> str:
    """
    Find minimum window in s containing all characters of t.
    LeetCode 76 - Minimum Window Substring.

    Args:
        s: String to search in
        t: Pattern with required characters

    Returns:
        Minimum window substring, empty if none exists

    Example:
        >>> min_window_substring("ADOBECODEBANC", "ABC")
        "BANC"
    """
    if not s or not t:
        return ""

    from collections import Counter

    # Count required characters
    required = Counter(t)
    required_count = len(required)

    # Current window character counts
    window_counts = {}
    formed = 0  # How many required chars have enough count

    left = 0
    min_len = float('inf')
    min_window = ""

    for right, char in enumerate(s):
        # Expand window
        window_counts[char] = window_counts.get(char, 0) + 1

        # Check if current char satisfies requirement
        if char in required and window_counts[char] == required[char]:
            formed += 1

        # Contract while valid
        while formed == required_count:
            # Update minimum
            if right - left + 1 < min_len:
                min_len = right - left + 1
                min_window = s[left:right + 1]

            # Shrink from left
            left_char = s[left]
            window_counts[left_char] -= 1
            if left_char in required and window_counts[left_char] < required[left_char]:
                formed -= 1
            left += 1

    return min_window
```

### Count Substrings

Count substrings meeting certain criteria:

```python
def count_substrings_k_distinct(s: str, k: int) -> int:
    """
    Count substrings with exactly k distinct characters.
    Uses: exactly(k) = at_most(k) - at_most(k-1)

    Args:
        s: Input string
        k: Exact number of distinct characters

    Returns:
        Count of substrings with exactly k distinct chars
    """
    def at_most_k(k: int) -> int:
        if k <= 0:
            return 0

        count = 0
        char_count = {}
        left = 0

        for right, char in enumerate(s):
            char_count[char] = char_count.get(char, 0) + 1

            while len(char_count) > k:
                left_char = s[left]
                char_count[left_char] -= 1
                if char_count[left_char] == 0:
                    del char_count[left_char]
                left += 1

            # All substrings ending at right with start in [left, right]
            count += right - left + 1

        return count

    return at_most_k(k) - at_most_k(k - 1)
```

## Implementation

```python
def length_of_longest_substring(s: str) -> int:
    """
    Length of longest substring without repeating characters.
    LeetCode 3.
    """
    seen = {}
    max_length = 0
    start = 0

    for end, char in enumerate(s):
        if char in seen and seen[char] >= start:
            start = seen[char] + 1
        seen[char] = end
        max_length = max(max_length, end - start + 1)

    return max_length


def find_substring(s: str, words: list) -> list:
    """
    Find all starting indices where concatenation of all words exists.
    LeetCode 30 - Substring with Concatenation of All Words.

    Args:
        s: String to search
        words: List of words (all same length)

    Returns:
        Starting indices of valid concatenations
    """
    if not s or not words:
        return []

    word_len = len(words[0])
    total_len = word_len * len(words)
    word_count = {}

    for word in words:
        word_count[word] = word_count.get(word, 0) + 1

    result = []

    # Try each starting offset
    for offset in range(word_len):
        left = offset
        current_count = {}
        valid_words = 0

        for right in range(offset, len(s) - word_len + 1, word_len):
            word = s[right:right + word_len]

            if word in word_count:
                current_count[word] = current_count.get(word, 0) + 1
                valid_words += 1

                # Too many of this word, shrink window
                while current_count[word] > word_count[word]:
                    left_word = s[left:left + word_len]
                    current_count[left_word] -= 1
                    valid_words -= 1
                    left += word_len

                # Found valid concatenation
                if valid_words == len(words):
                    result.append(left)
            else:
                # Invalid word, reset window
                current_count = {}
                valid_words = 0
                left = right + word_len

    return result


def longest_repeating_character_replacement(s: str, k: int) -> int:
    """
    Longest substring where you can replace at most k characters.
    LeetCode 424.

    Args:
        s: Input string
        k: Maximum replacements allowed

    Returns:
        Length of longest valid substring
    """
    count = {}
    max_count = 0  # Most frequent char count in window
    max_length = 0
    left = 0

    for right, char in enumerate(s):
        count[char] = count.get(char, 0) + 1
        max_count = max(max_count, count[char])

        # Window size - max_count > k means too many chars to replace
        while (right - left + 1) - max_count > k:
            count[s[left]] -= 1
            left += 1

        max_length = max(max_length, right - left + 1)

    return max_length
```

### Additional Substring Problems

```python
def min_window_subsequence(s: str, t: str) -> str:
    """
    Minimum window in s that contains t as subsequence.

    Args:
        s: String to search
        t: Subsequence pattern

    Returns:
        Minimum window containing t as subsequence
    """
    m, n = len(s), len(t)
    min_len = float('inf')
    min_window = ""

    i = 0  # Index in s

    while i < m:
        j = 0  # Index in t

        # Find subsequence going forward
        while i < m and j < n:
            if s[i] == t[j]:
                j += 1
            i += 1

        if j < n:
            break  # Couldn't find t

        # i is now one past end of subsequence
        end = i - 1

        # Go backward to find minimum window
        j = n - 1
        while j >= 0:
            if s[end] == t[j]:
                j -= 1
            end -= 1

        start = end + 1
        end = i - 1

        if end - start + 1 < min_len:
            min_len = end - start + 1
            min_window = s[start:end + 1]

        # Start next search from start + 1
        i = start + 1

    return min_window


def count_unique_substrings(s: str) -> int:
    """
    Count number of unique substrings.
    Uses set for O(n²) solution.
    """
    seen = set()

    for i in range(len(s)):
        for j in range(i + 1, len(s) + 1):
            seen.add(s[i:j])

    return len(seen)
```

## Common Patterns

### Pattern 1: Variable Window with Hash Map

**When to use:** Longest/shortest with constraint on characters

**Approach:**
1. Expand window by moving right pointer
2. Update state (char count, distinct count)
3. Contract when constraint violated
4. Track best valid window

```python
def variable_window(s: str) -> int:
    char_count = {}
    left = 0
    result = 0

    for right, char in enumerate(s):
        # Update state
        char_count[char] = char_count.get(char, 0) + 1

        # Contract while invalid
        while not valid(char_count):  # Define valid for problem
            char_count[s[left]] -= 1
            if char_count[s[left]] == 0:
                del char_count[s[left]]
            left += 1

        result = max(result, right - left + 1)

    return result
```

### Pattern 2: Exactly K = AtMost(K) - AtMost(K-1)

**When to use:** Count with exact constraint

**Approach:**
1. Implement "at most k" counter
2. Subtract to get exactly k

```python
def exactly_k(s: str, k: int) -> int:
    def at_most(k):
        count = {}
        left = 0
        result = 0
        for right, c in enumerate(s):
            count[c] = count.get(c, 0) + 1
            while len(count) > k:
                count[s[left]] -= 1
                if count[s[left]] == 0:
                    del count[s[left]]
                left += 1
            result += right - left + 1
        return result

    return at_most(k) - at_most(k - 1)
```

### Pattern 3: Minimum Window with Required Characters

**When to use:** Find shortest substring containing pattern

**Approach:**
1. Count required characters
2. Expand until all required met
3. Contract while still valid
4. Track minimum valid window

```python
def min_window_pattern(s: str, pattern: str) -> str:
    from collections import Counter
    required = Counter(pattern)
    window = {}
    have, need = 0, len(required)
    result = ""
    left = 0

    for right, char in enumerate(s):
        window[char] = window.get(char, 0) + 1
        if char in required and window[char] == required[char]:
            have += 1

        while have == need:
            if not result or right - left + 1 < len(result):
                result = s[left:right + 1]
            window[s[left]] -= 1
            if s[left] in required and window[s[left]] < required[s[left]]:
                have -= 1
            left += 1

    return result
```

## Interview Tips

### Questions to Ask the Interviewer

- "What counts as a valid substring?" (Define constraints)
- "Should I find length, content, or count?"
- "Are there duplicates in the pattern?"
- "What to return if no valid substring exists?"
- "Is the input always valid (non-empty)?"

### Common Mistakes to Avoid

- **Wrong window update order:** Update before or after check matters
- **Off-by-one in window size:** right - left + 1, not right - left
- **Not deleting zero counts:** Affects distinct character count
- **Forgetting to track best result:** Update inside valid window
- **Inefficient shrinking:** Use while, not if, for contraction

### Optimization Opportunities

- Use array instead of dict for lowercase letters
- Track formed count to avoid recounting
- Early termination when pattern impossible
- Use "at most k" pattern for exact k problems

### What Interviewers Look For

- Clean sliding window implementation
- Correct window expansion/contraction
- Efficient state tracking
- Proper edge case handling

## Corner Cases

- **Empty string:** Return 0 or empty string
- **Single character:** May or may not be valid
- **Pattern longer than string:** Return empty/0
- **All same characters:** Test distinctness logic
- **No valid window:** Return appropriate default
- **Multiple valid windows:** Return any or all per problem

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Longest Substring Without Repeating | Medium | [LeetCode 3](https://leetcode.com/problems/longest-substring-without-repeating-characters) | Classic sliding window |
| Minimum Window Substring | Hard | [LeetCode 76](https://leetcode.com/problems/minimum-window-substring) | Required characters |
| Longest Repeating Character Replacement | Medium | [LeetCode 424](https://leetcode.com/problems/longest-repeating-character-replacement) | With k replacements |
| Subarrays with K Different Integers | Hard | [LeetCode 992](https://leetcode.com/problems/subarrays-with-k-different-integers) | Exactly k pattern |
| Permutation in String | Medium | [LeetCode 567](https://leetcode.com/problems/permutation-in-string) | Fixed window anagram |
| Substring with Concatenation of All Words | Hard | [LeetCode 30](https://leetcode.com/problems/substring-with-concatenation-of-all-words) | Word-based window |

### Recommended Practice Order

1. Start with Longest Without Repeating - master basic window
2. Try Permutation in String - fixed window variant
3. Move to Minimum Window Substring - more complex tracking
4. Challenge with Subarrays with K Different

## Related Topics

- [Sliding Window](../02-arrays/04-sliding-window.md) - Core technique
- [Hashing](../04-hashing/README.md) - Character counting
- [Two Pointers](../02-arrays/03-two-pointers.md) - Window pointers
- [Anagrams](./04-anagrams.md) - Related character counting
