# Anagrams

## Overview

An anagram is a word or phrase formed by rearranging the letters of another word or phrase, using all original letters exactly once. For example, "listen" and "silent" are anagrams. Anagram problems test your understanding of character frequency counting and efficient comparison techniques.

Anagram detection is a fundamental string problem that appears frequently in technical interviews. The core insight is that two strings are anagrams if and only if they have the same character frequencies. This leads to elegant solutions using hash maps or sorted comparisons.

These problems are popular because they have multiple solution approaches with different time-space trade-offs, allowing interviewers to assess your ability to optimize. Understanding anagram techniques also prepares you for more complex problems involving character matching and permutations.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Check anagram (sorting) | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Check anagram (counting) | O(n) | O(n) | O(n) | O(1)* |
| Group anagrams | O(n×k log k) | O(n×k log k) | O(n×k log k) | O(n×k) |
| Find all anagrams | O(n) | O(n) | O(n) | O(1)* |

*O(1) when alphabet size is fixed (26 lowercase letters)

**Analysis:**
- Sorting approach is O(n log n) due to sort operation
- Counting approach is O(n) and preferred for most cases
- Space is O(1) if we only count fixed alphabet (26 letters)
- Sliding window allows O(n) for finding all anagram substrings

## Key Concepts

### Sorting Approach

Two strings are anagrams if their sorted versions are identical:

```python
def is_anagram_sort(s: str, t: str) -> bool:
    """Check anagram by sorting. O(n log n) time, O(n) space."""
    if len(s) != len(t):
        return False
    return sorted(s) == sorted(t)


def get_anagram_key(s: str) -> str:
    """Get canonical form of string for anagram grouping."""
    return "".join(sorted(s))
```

### Counting Approach

Compare character frequencies directly:

```python
from collections import Counter

def is_anagram_counter(s: str, t: str) -> bool:
    """Check anagram using Counter. O(n) time, O(k) space."""
    if len(s) != len(t):
        return False
    return Counter(s) == Counter(t)


def is_anagram_dict(s: str, t: str) -> bool:
    """Check anagram with manual counting."""
    if len(s) != len(t):
        return False

    count = {}

    # Count characters in s
    for c in s:
        count[c] = count.get(c, 0) + 1

    # Subtract characters in t
    for c in t:
        if c not in count:
            return False
        count[c] -= 1
        if count[c] < 0:
            return False

    return True
```

### Array-Based Counting

For lowercase letters, use fixed-size array:

```python
def is_anagram_array(s: str, t: str) -> bool:
    """
    Check anagram using array for lowercase letters.
    O(n) time, O(1) space (fixed 26-element array).
    """
    if len(s) != len(t):
        return False

    count = [0] * 26

    for i in range(len(s)):
        count[ord(s[i]) - ord('a')] += 1
        count[ord(t[i]) - ord('a')] -= 1

    return all(c == 0 for c in count)


def get_frequency_tuple(s: str) -> tuple:
    """Get frequency tuple as hashable key for grouping."""
    count = [0] * 26
    for c in s:
        count[ord(c) - ord('a')] += 1
    return tuple(count)
```

### Sliding Window for Anagram Search

Find all anagram occurrences in a string:

```python
def find_all_anagrams(s: str, p: str) -> list:
    """
    Find all start indices where anagram of p begins in s.
    Uses sliding window with character count comparison.
    """
    if len(p) > len(s):
        return []

    result = []
    p_count = [0] * 26
    s_count = [0] * 26

    # Count pattern characters
    for c in p:
        p_count[ord(c) - ord('a')] += 1

    # Initialize window
    for i in range(len(p)):
        s_count[ord(s[i]) - ord('a')] += 1

    if s_count == p_count:
        result.append(0)

    # Slide window
    for i in range(len(p), len(s)):
        # Add new character
        s_count[ord(s[i]) - ord('a')] += 1
        # Remove old character
        s_count[ord(s[i - len(p)]) - ord('a')] -= 1

        if s_count == p_count:
            result.append(i - len(p) + 1)

    return result
```

## Implementation

```python
from collections import defaultdict

def is_anagram(s: str, t: str) -> bool:
    """
    Determine if t is an anagram of s.

    Args:
        s: First string
        t: Second string

    Returns:
        True if t is an anagram of s

    Example:
        >>> is_anagram("anagram", "nagaram")
        True
        >>> is_anagram("rat", "car")
        False
    """
    if len(s) != len(t):
        return False

    count = [0] * 26

    for i in range(len(s)):
        count[ord(s[i]) - ord('a')] += 1
        count[ord(t[i]) - ord('a')] -= 1

    for c in count:
        if c != 0:
            return False

    return True


def group_anagrams(strs: list) -> list:
    """
    Group strings that are anagrams of each other.

    Args:
        strs: List of strings

    Returns:
        List of groups, where each group contains anagrams

    Example:
        >>> group_anagrams(["eat","tea","tan","ate","nat","bat"])
        [['eat', 'tea', 'ate'], ['tan', 'nat'], ['bat']]
    """
    groups = defaultdict(list)

    for s in strs:
        # Use sorted string as key
        key = "".join(sorted(s))
        groups[key].append(s)

    return list(groups.values())


def group_anagrams_optimal(strs: list) -> list:
    """
    Group anagrams using frequency tuple as key.
    Avoids O(k log k) sorting for each string.

    Args:
        strs: List of strings

    Returns:
        List of anagram groups
    """
    groups = defaultdict(list)

    for s in strs:
        # Create frequency tuple as key
        count = [0] * 26
        for c in s:
            count[ord(c) - ord('a')] += 1
        key = tuple(count)
        groups[key].append(s)

    return list(groups.values())


def find_anagrams(s: str, p: str) -> list:
    """
    Find all start indices of p's anagrams in s.

    Args:
        s: String to search in
        p: Pattern to find anagrams of

    Returns:
        List of starting indices

    Example:
        >>> find_anagrams("cbaebabacd", "abc")
        [0, 6]
    """
    if len(p) > len(s):
        return []

    result = []
    p_count = {}
    window_count = {}

    # Count pattern characters
    for c in p:
        p_count[c] = p_count.get(c, 0) + 1

    # Initialize window
    for i in range(len(p)):
        c = s[i]
        window_count[c] = window_count.get(c, 0) + 1

    if window_count == p_count:
        result.append(0)

    # Slide window
    for i in range(len(p), len(s)):
        # Add new character
        c = s[i]
        window_count[c] = window_count.get(c, 0) + 1

        # Remove old character
        old = s[i - len(p)]
        window_count[old] -= 1
        if window_count[old] == 0:
            del window_count[old]

        if window_count == p_count:
            result.append(i - len(p) + 1)

    return result
```

### Advanced Anagram Problems

```python
def min_steps_anagram(s: str, t: str) -> int:
    """
    Minimum steps to make t an anagram of s.
    Each step replaces a character in t.

    Example:
        >>> min_steps_anagram("bab", "aba")
        1  # Replace one 'a' with 'b'
    """
    if len(s) != len(t):
        return -1

    s_count = [0] * 26
    t_count = [0] * 26

    for c in s:
        s_count[ord(c) - ord('a')] += 1
    for c in t:
        t_count[ord(c) - ord('a')] += 1

    steps = 0
    for i in range(26):
        if t_count[i] > s_count[i]:
            steps += t_count[i] - s_count[i]

    return steps


def anagram_mappings(nums1: list, nums2: list) -> list:
    """
    Find an anagram mapping from nums1 to nums2.
    Returns list where result[i] is index j such that nums1[i] == nums2[j].
    """
    from collections import defaultdict

    # Map value to list of indices in nums2
    index_map = defaultdict(list)
    for i, num in enumerate(nums2):
        index_map[num].append(i)

    result = []
    for num in nums1:
        result.append(index_map[num].pop())

    return result


def largest_anagram_group_size(words: list) -> int:
    """Find size of largest group of anagrams."""
    from collections import Counter

    groups = Counter()

    for word in words:
        key = tuple(sorted(word))
        groups[key] += 1

    return max(groups.values()) if groups else 0
```

## Common Patterns

### Pattern 1: Character Frequency Comparison

**When to use:** Basic anagram check

**Approach:**
1. Count characters in both strings
2. Compare frequency counts
3. Use array for lowercase, dict for unicode

```python
def anagram_check(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False
    return Counter(s) == Counter(t)
```

### Pattern 2: Sorted Canonical Form

**When to use:** Grouping anagrams, using as hash key

**Approach:**
1. Sort characters to get canonical form
2. Use sorted string as dictionary key
3. Group by key

```python
def group_by_anagram(words: list) -> dict:
    groups = defaultdict(list)
    for word in words:
        key = "".join(sorted(word))
        groups[key].append(word)
    return groups
```

### Pattern 3: Sliding Window Anagram Search

**When to use:** Find all anagram occurrences

**Approach:**
1. Use fixed-size window equal to pattern length
2. Maintain window character count
3. Compare with pattern count as window slides

```python
def sliding_window_anagram(text: str, pattern: str) -> list:
    result = []
    if len(pattern) > len(text):
        return result

    p_count = Counter(pattern)
    window = Counter(text[:len(pattern)])

    if window == p_count:
        result.append(0)

    for i in range(len(pattern), len(text)):
        window[text[i]] += 1
        left_char = text[i - len(pattern)]
        window[left_char] -= 1
        if window[left_char] == 0:
            del window[left_char]

        if window == p_count:
            result.append(i - len(pattern) + 1)

    return result
```

## Interview Tips

### Questions to Ask the Interviewer

- "Are we dealing only with lowercase letters?"
- "Should empty strings be considered anagrams?"
- "Are spaces and punctuation included?"
- "Is the comparison case-sensitive?"
- "For grouping, what order should the output be in?"

### Common Mistakes to Avoid

- **Not checking lengths first:** Quick O(1) check before counting
- **Forgetting to delete zero counts:** In sliding window with dict
- **Using Counter where array works:** Slower and more memory
- **Not handling empty strings:** Clarify expected behavior
- **Case sensitivity:** Clarify and normalize if needed

### Optimization Opportunities

- Use array `[0] * 26` instead of dict for lowercase letters
- Use frequency tuple as key instead of sorted string
- Delete zero-count entries when comparing dictionaries
- Early termination if character not in pattern

### What Interviewers Look For

- Understanding of character frequency counting
- Knowledge of time-space trade-offs (sort vs count)
- Clean implementation of sliding window
- Proper edge case handling

## Corner Cases

- **Empty strings:** Two empty strings are anagrams
- **Single character:** "a" and "a" are anagrams
- **Different lengths:** Cannot be anagrams (early return)
- **All same characters:** "aaa" and "aaa" are anagrams
- **Case sensitivity:** "Abc" vs "abc" - clarify handling
- **Spaces/punctuation:** Usually ignored but clarify
- **Unicode characters:** Use dict instead of array

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Valid Anagram | Easy | [LeetCode 242](https://leetcode.com/problems/valid-anagram) | Basic frequency counting |
| Group Anagrams | Medium | [LeetCode 49](https://leetcode.com/problems/group-anagrams) | Grouping with hash map |
| Find All Anagrams in a String | Medium | [LeetCode 438](https://leetcode.com/problems/find-all-anagrams-in-a-string) | Sliding window |
| Minimum Number of Steps to Make Two Strings Anagram | Medium | [LeetCode 1347](https://leetcode.com/problems/minimum-number-of-steps-to-make-two-strings-anagram) | Count differences |
| Permutation in String | Medium | [LeetCode 567](https://leetcode.com/problems/permutation-in-string) | Check if anagram exists |

### Recommended Practice Order

1. Start with Valid Anagram - master counting technique
2. Try Group Anagrams - practice grouping with hash map
3. Move to Find All Anagrams - apply sliding window
4. Challenge with Minimum Steps

## Related Topics

- [String Basics](./01-string-basics.md) - Character operations
- [Hashing](../04-hashing/README.md) - Hash maps for grouping
- [Sliding Window](../02-arrays/04-sliding-window.md) - Window techniques
- [Sorting](../11-sorting/README.md) - Sorted canonical form
