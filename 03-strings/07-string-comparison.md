# String Comparison

## Overview

String comparison involves determining the relative ordering of strings, checking equality, or finding differences between them. Understanding lexicographic ordering and how to implement custom comparators is essential for many interview problems involving sorting strings or making decisions based on string order.

Lexicographic order (dictionary order) compares strings character by character using their ASCII/Unicode values. This is the default for most string sorting operations. However, many problems require custom comparison logic—like sorting numbers stored as strings, or ordering based on specific rules.

String comparison questions frequently appear in interviews because they test understanding of character encoding, comparison algorithms, and the ability to define custom ordering rules. These skills transfer to problems involving sorting, searching, and decision-making with string data.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Compare two strings | O(1) | O(n) | O(n) | O(1) |
| Sort n strings of length k | O(n×k) | O(n×k log n) | O(n×k log n) | O(log n) |
| Find longest common prefix | O(m) | O(m) | O(m) | O(1) |
| Lexicographic comparison | O(1) | O(min(n,m)) | O(min(n,m)) | O(1) |

**Analysis:**
- Comparison can terminate early on first difference (best case)
- Sorting strings is dominated by n log n comparisons, each O(k)
- Space for sorting is typically O(log n) for the recursion stack
- Common prefix finding is bounded by shorter string length

## Key Concepts

### Lexicographic Ordering

Strings are compared character by character:

```python
# Lexicographic comparison in Python
print("apple" < "banana")    # True ('a' < 'b')
print("apple" < "application")  # True (shorter prefix)
print("Apple" < "apple")     # True ('A' < 'a' in ASCII)

# ASCII values determine order
print(ord('A'))  # 65
print(ord('Z'))  # 90
print(ord('a'))  # 97
print(ord('z'))  # 122

# Comparison algorithm:
def lexicographic_compare(s1: str, s2: str) -> int:
    """
    Compare two strings lexicographically.

    Returns:
        -1 if s1 < s2
         0 if s1 == s2
         1 if s1 > s2
    """
    min_len = min(len(s1), len(s2))

    for i in range(min_len):
        if s1[i] < s2[i]:
            return -1
        elif s1[i] > s2[i]:
            return 1

    # All compared characters equal, shorter string is smaller
    if len(s1) < len(s2):
        return -1
    elif len(s1) > len(s2):
        return 1
    else:
        return 0
```

### Case-Insensitive Comparison

Compare ignoring case differences:

```python
def compare_case_insensitive(s1: str, s2: str) -> int:
    """Compare strings ignoring case."""
    s1_lower = s1.lower()
    s2_lower = s2.lower()

    if s1_lower < s2_lower:
        return -1
    elif s1_lower > s2_lower:
        return 1
    else:
        return 0


# Python sorting with case insensitivity
words = ["Apple", "banana", "Cherry", "apple"]
sorted_words = sorted(words, key=str.lower)
# ['Apple', 'apple', 'banana', 'Cherry']
```

### Custom Comparators

Define custom comparison rules:

```python
from functools import cmp_to_key

def custom_compare(s1: str, s2: str) -> int:
    """
    Custom comparator example.
    Returns negative if s1 < s2, positive if s1 > s2, zero if equal.
    """
    # Example: sort by length, then lexicographically
    if len(s1) != len(s2):
        return len(s1) - len(s2)
    if s1 < s2:
        return -1
    elif s1 > s2:
        return 1
    return 0


# Using custom comparator in sort
words = ["cat", "elephant", "be", "dog"]
sorted_words = sorted(words, key=cmp_to_key(custom_compare))
# ['be', 'cat', 'dog', 'elephant']


# Alternative: use key function (preferred in Python)
sorted_words = sorted(words, key=lambda x: (len(x), x))
# Same result
```

### Numeric String Comparison

Strings of numbers have tricky comparison:

```python
# Lexicographic vs numeric ordering
nums = ["10", "2", "20", "1", "100"]
print(sorted(nums))               # ['1', '10', '100', '2', '20']
print(sorted(nums, key=int))      # ['1', '2', '10', '20', '100']


def compare_numeric_strings(s1: str, s2: str) -> int:
    """Compare numeric strings by their integer values."""
    # Handle leading zeros and different lengths
    n1, n2 = len(s1), len(s2)

    # Different lengths (assuming no leading zeros)
    if n1 != n2:
        return n1 - n2

    # Same length, compare lexicographically
    if s1 < s2:
        return -1
    elif s1 > s2:
        return 1
    return 0
```

## Implementation

```python
def largest_number(nums: list) -> str:
    """
    Arrange numbers to form the largest number.
    Classic interview problem (LeetCode 179).

    Args:
        nums: List of non-negative integers

    Returns:
        Largest number possible as string

    Example:
        >>> largest_number([3, 30, 34, 5, 9])
        '9534330'
    """
    from functools import cmp_to_key

    def compare(x: str, y: str) -> int:
        # Compare xy vs yx
        if x + y > y + x:
            return -1  # x should come first
        elif x + y < y + x:
            return 1   # y should come first
        return 0

    # Convert to strings and sort
    str_nums = [str(n) for n in nums]
    str_nums.sort(key=cmp_to_key(compare))

    # Handle leading zeros
    result = "".join(str_nums)
    return "0" if result[0] == "0" else result


def is_alien_sorted(words: list, order: str) -> bool:
    """
    Check if words are sorted lexicographically in alien language.

    Args:
        words: List of words
        order: Alien alphabet order (26 letters)

    Returns:
        True if words are sorted according to alien order

    Example:
        >>> is_alien_sorted(["hello","leetcode"], "hlabcdefgijkmnopqrstuvwxyz")
        True
    """
    # Create order mapping
    order_map = {c: i for i, c in enumerate(order)}

    def compare(word1: str, word2: str) -> bool:
        """Check if word1 <= word2 in alien order."""
        for c1, c2 in zip(word1, word2):
            if order_map[c1] < order_map[c2]:
                return True
            elif order_map[c1] > order_map[c2]:
                return False
        # All matched, shorter word should come first
        return len(word1) <= len(word2)

    for i in range(len(words) - 1):
        if not compare(words[i], words[i + 1]):
            return False

    return True


def compare_version_numbers(version1: str, version2: str) -> int:
    """
    Compare two version numbers.

    Args:
        version1: First version string (e.g., "1.0.1")
        version2: Second version string (e.g., "1.0.2")

    Returns:
        -1 if version1 < version2
         1 if version1 > version2
         0 if equal

    Example:
        >>> compare_version_numbers("1.01", "1.001")
        0  # Leading zeros don't matter
        >>> compare_version_numbers("1.0", "1.0.0")
        0  # Missing parts are 0
    """
    v1_parts = version1.split('.')
    v2_parts = version2.split('.')

    max_len = max(len(v1_parts), len(v2_parts))

    for i in range(max_len):
        # Get numeric value, treating missing parts as 0
        n1 = int(v1_parts[i]) if i < len(v1_parts) else 0
        n2 = int(v2_parts[i]) if i < len(v2_parts) else 0

        if n1 < n2:
            return -1
        elif n1 > n2:
            return 1

    return 0
```

### Longest Common Prefix

```python
def longest_common_prefix(strs: list) -> str:
    """
    Find longest common prefix among all strings.

    Args:
        strs: List of strings

    Returns:
        Longest common prefix

    Example:
        >>> longest_common_prefix(["flower", "flow", "flight"])
        'fl'
    """
    if not strs:
        return ""

    # Sort and compare first and last (they differ most)
    strs.sort()
    first, last = strs[0], strs[-1]

    prefix_len = 0
    for i in range(min(len(first), len(last))):
        if first[i] == last[i]:
            prefix_len += 1
        else:
            break

    return first[:prefix_len]


def longest_common_prefix_vertical(strs: list) -> str:
    """
    Vertical scanning approach - compare column by column.
    """
    if not strs:
        return ""

    for i in range(len(strs[0])):
        char = strs[0][i]
        for s in strs[1:]:
            if i >= len(s) or s[i] != char:
                return strs[0][:i]

    return strs[0]
```

## Common Patterns

### Pattern 1: Custom Sort Key

**When to use:** Sorting with specific rules

**Approach:**
1. Define key function that extracts comparison key
2. Use sorted() with key parameter
3. For complex comparisons, use cmp_to_key

```python
# Sort by multiple criteria
def sort_by_criteria(words: list) -> list:
    """Sort by length, then alphabetically, then by number of vowels."""
    def key_func(word):
        vowels = sum(1 for c in word if c in 'aeiouAEIOU')
        return (len(word), word.lower(), -vowels)

    return sorted(words, key=key_func)
```

### Pattern 2: Pairwise Comparison

**When to use:** Verify order, find violations

**Approach:**
1. Compare adjacent elements
2. Check if comparison satisfies required condition
3. Return False on first violation

```python
def is_sorted(words: list, comparator) -> bool:
    """Check if list is sorted according to comparator."""
    for i in range(len(words) - 1):
        if comparator(words[i], words[i + 1]) > 0:
            return False
    return True
```

### Pattern 3: Concatenation Comparison

**When to use:** Finding optimal arrangement

**Approach:**
1. Compare a+b vs b+a
2. Choose order that produces better result
3. Use as sort comparator

```python
def compare_concatenation(a: str, b: str) -> int:
    """Compare by which concatenation order is better."""
    ab, ba = a + b, b + a
    if ab < ba:
        return -1
    elif ab > ba:
        return 1
    return 0
```

## Interview Tips

### Questions to Ask the Interviewer

- "Should comparison be case-sensitive?"
- "How should I handle numbers in strings?"
- "What about special characters or spaces?"
- "Is there a custom alphabet or ordering?"
- "Should empty strings be handled specially?"

### Common Mistakes to Avoid

- **Forgetting case sensitivity:** "Apple" < "banana" in ASCII
- **Numeric string comparison:** "10" < "2" lexicographically
- **Not handling different lengths:** Short string can be prefix
- **Modifying during iteration:** Don't change list while comparing
- **Unstable sort issues:** Use stable sort if order of equals matters

### Optimization Opportunities

- Sort once, query many times
- Use radix sort for fixed-length strings
- Precompute keys for repeated comparisons
- Use tries for common prefix operations

### What Interviewers Look For

- Understanding of lexicographic order
- Ability to define custom comparison logic
- Clean implementation of comparator
- Correct handling of edge cases

## Corner Cases

- **Empty strings:** Usually smallest in lexicographic order
- **Single character:** Compare ASCII values directly
- **Same prefix:** Shorter string is typically "smaller"
- **All same strings:** Order is stable if sort is stable
- **Case differences:** 'A' (65) < 'a' (97) in ASCII
- **Numbers in strings:** "2" > "10" lexicographically

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Largest Number | Medium | [LeetCode 179](https://leetcode.com/problems/largest-number) | Custom comparator |
| Verifying an Alien Dictionary | Easy | [LeetCode 953](https://leetcode.com/problems/verifying-an-alien-dictionary) | Custom alphabet |
| Compare Version Numbers | Medium | [LeetCode 165](https://leetcode.com/problems/compare-version-numbers) | Numeric parts |
| Longest Common Prefix | Easy | [LeetCode 14](https://leetcode.com/problems/longest-common-prefix) | Prefix finding |
| Custom Sort String | Medium | [LeetCode 791](https://leetcode.com/problems/custom-sort-string) | Custom ordering |

### Recommended Practice Order

1. Start with Longest Common Prefix - simple comparison
2. Try Verifying an Alien Dictionary - custom alphabet
3. Move to Largest Number - tricky comparator
4. Challenge with Compare Version Numbers

## Related Topics

- [String Basics](./01-string-basics.md) - Character encoding
- [Sorting](../11-sorting/README.md) - Sorting algorithms
- [Tries](../18-tries/README.md) - Prefix-based operations
