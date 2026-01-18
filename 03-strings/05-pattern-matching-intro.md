# Pattern Matching Intro

## Overview

Pattern matching is the problem of finding occurrences of a pattern string within a larger text string. This is one of the most fundamental problems in computer science with applications in text editors, search engines, bioinformatics, and data processing. Understanding the naive approach and its limitations motivates the need for more sophisticated algorithms.

The brute force approach compares the pattern at each position in the text, leading to O(n×m) time complexity where n is text length and m is pattern length. While simple to implement, this becomes slow for large inputs or repeated searches. Knowing when this is acceptable versus when optimization is needed is crucial interview knowledge.

This topic introduces the concepts and terminology needed to understand advanced pattern matching algorithms covered in [String Hashing](./06-string-hashing.md). Even the naive approach is useful and often sufficient for interview problems, so master it before moving to optimizations.

## Time and Space Complexity

| Algorithm | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Naive | O(n-m) | O(n×m) | O(n×m) | O(1) |
| Rabin-Karp | O(n+m) | O(n+m) | O(n×m) | O(1) |
| KMP | O(n+m) | O(n+m) | O(n+m) | O(m) |
| Python `in` / `find` | O(n-m) | O(n) | O(n×m) | O(1) |

**Analysis:**
- Naive worst case occurs with patterns like "aaa" in text "aaaaaab"
- Average case is much better when alphabet is large (random text)
- Python's built-in uses optimized hybrid algorithms
- For most interview problems, built-in methods are acceptable

## Key Concepts

### The Naive Algorithm

Check pattern at every position in text:

```python
def naive_search(text: str, pattern: str) -> list:
    """
    Find all occurrences of pattern in text using brute force.

    Time: O((n-m+1) × m) where n=len(text), m=len(pattern)
    Space: O(1) excluding output

    Args:
        text: String to search in
        pattern: Pattern to find

    Returns:
        List of starting indices where pattern occurs
    """
    if not pattern or len(pattern) > len(text):
        return []

    occurrences = []
    n, m = len(text), len(pattern)

    # Try pattern at each position
    for i in range(n - m + 1):
        # Check if pattern matches at position i
        match = True
        for j in range(m):
            if text[i + j] != pattern[j]:
                match = False
                break

        if match:
            occurrences.append(i)

    return occurrences


def naive_search_pythonic(text: str, pattern: str) -> list:
    """Pythonic version using slicing."""
    occurrences = []
    n, m = len(text), len(pattern)

    for i in range(n - m + 1):
        if text[i:i + m] == pattern:
            occurrences.append(i)

    return occurrences
```

### Why Naive Can Be Slow

```python
# Worst case example:
text = "a" * 10000 + "b"      # 10000 a's followed by b
pattern = "a" * 100 + "b"     # 100 a's followed by b

# At each position, we compare ~100 characters before finding mismatch
# Total comparisons: ~(10000-100) × 100 = ~990,000 comparisons

# This is O(n×m) behavior


# Best case example:
text = "abcdefghij" * 1000    # Random-looking text
pattern = "xyz"               # Pattern with unique first char

# Mismatch happens immediately at first character most times
# Average ~1 comparison per position = O(n) behavior
```

### Using Python Built-ins

Python provides efficient pattern matching:

```python
def find_with_builtins(text: str, pattern: str) -> list:
    """Use Python's built-in find method."""
    occurrences = []
    start = 0

    while True:
        pos = text.find(pattern, start)
        if pos == -1:
            break
        occurrences.append(pos)
        start = pos + 1

    return occurrences


# Other useful methods:
text = "hello world, hello universe"
pattern = "hello"

# Check if pattern exists
exists = pattern in text  # True - O(n) average

# Find first occurrence
first = text.find(pattern)  # 0

# Find last occurrence
last = text.rfind(pattern)  # 13

# Count occurrences
count = text.count(pattern)  # 2

# Find with start/end bounds
bounded = text.find(pattern, 5)  # 13 (starts searching from index 5)

# index() raises ValueError if not found (vs find() returns -1)
try:
    idx = text.index("xyz")
except ValueError:
    idx = -1
```

### When to Use Each Approach

```python
# Use built-in `in` when:
# - Just checking existence
# - One-time search
if pattern in text:
    print("Found!")

# Use find() in loop when:
# - Need all occurrences
# - Simple enough for interview
positions = []
pos = 0
while (pos := text.find(pattern, pos)) != -1:
    positions.append(pos)
    pos += 1

# Implement naive when:
# - Interviewer asks for implementation
# - Need to understand/modify matching logic
# - Educational purposes

# Use advanced algorithms when:
# - Searching for same pattern many times
# - Very long texts with repetitive patterns
# - Performance is critical (rare in interviews)
```

## Implementation

```python
def str_str(haystack: str, needle: str) -> int:
    """
    Find first occurrence of needle in haystack.
    Classic interview problem (LeetCode 28).

    Args:
        haystack: String to search in
        needle: Pattern to find

    Returns:
        First index where needle starts, or -1 if not found

    Example:
        >>> str_str("hello", "ll")
        2
        >>> str_str("aaaaa", "bba")
        -1
    """
    if not needle:
        return 0

    n, m = len(haystack), len(needle)

    for i in range(n - m + 1):
        if haystack[i:i + m] == needle:
            return i

    return -1


def count_occurrences(text: str, pattern: str, overlapping: bool = False) -> int:
    """
    Count pattern occurrences in text.

    Args:
        text: String to search in
        pattern: Pattern to count
        overlapping: If True, count overlapping occurrences

    Example:
        >>> count_occurrences("aaa", "aa", overlapping=False)
        1
        >>> count_occurrences("aaa", "aa", overlapping=True)
        2
    """
    if not pattern or len(pattern) > len(text):
        return 0

    count = 0
    pos = 0

    while pos <= len(text) - len(pattern):
        idx = text.find(pattern, pos)
        if idx == -1:
            break
        count += 1
        pos = idx + (1 if overlapping else len(pattern))

    return count


def find_all_occurrences(text: str, pattern: str) -> list:
    """
    Find all starting positions of pattern in text.

    Args:
        text: String to search in
        pattern: Pattern to find

    Returns:
        List of starting indices

    Example:
        >>> find_all_occurrences("abcabc", "abc")
        [0, 3]
    """
    if not pattern:
        return list(range(len(text) + 1))

    positions = []
    pos = 0

    while True:
        idx = text.find(pattern, pos)
        if idx == -1:
            break
        positions.append(idx)
        pos = idx + 1  # Allow overlapping

    return positions
```

### Matching Variations

```python
def case_insensitive_search(text: str, pattern: str) -> list:
    """Find pattern ignoring case."""
    text_lower = text.lower()
    pattern_lower = pattern.lower()
    return find_all_occurrences(text_lower, pattern_lower)


def word_boundary_search(text: str, word: str) -> list:
    """Find word as complete word (not substring of another word)."""
    import re
    pattern = r'\b' + re.escape(word) + r'\b'
    return [m.start() for m in re.finditer(pattern, text)]


def wildcard_match(text: str, pattern: str) -> bool:
    """
    Match with ? (single char) and * (any sequence).
    Uses dynamic programming.
    """
    m, n = len(text), len(pattern)

    # dp[i][j] = True if text[:i] matches pattern[:j]
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True

    # Handle patterns starting with *
    for j in range(1, n + 1):
        if pattern[j - 1] == '*':
            dp[0][j] = dp[0][j - 1]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if pattern[j - 1] == '*':
                # * matches empty or one+ characters
                dp[i][j] = dp[i][j - 1] or dp[i - 1][j]
            elif pattern[j - 1] == '?' or pattern[j - 1] == text[i - 1]:
                # ? matches any single character
                dp[i][j] = dp[i - 1][j - 1]

    return dp[m][n]
```

## Common Patterns

### Pattern 1: Simple Substring Check

**When to use:** Just need to know if pattern exists

**Approach:**
1. Use Python's `in` operator
2. O(n) average case with built-in optimization

```python
def contains(text: str, pattern: str) -> bool:
    return pattern in text
```

### Pattern 2: Find All with Built-in Loop

**When to use:** Need all occurrences, simple implementation

**Approach:**
1. Use find() in a loop
2. Update start position after each find
3. Continue until find() returns -1

```python
def find_all(text: str, pattern: str) -> list:
    result = []
    start = 0
    while (pos := text.find(pattern, start)) != -1:
        result.append(pos)
        start = pos + 1
    return result
```

### Pattern 3: Manual Comparison When Required

**When to use:** Interviewer wants to see algorithm

**Approach:**
1. Outer loop over text positions
2. Inner loop compares pattern characters
3. Break early on mismatch

```python
def manual_search(text: str, pattern: str) -> int:
    for i in range(len(text) - len(pattern) + 1):
        for j in range(len(pattern)):
            if text[i + j] != pattern[j]:
                break
        else:  # No break = complete match
            return i
    return -1
```

## Interview Tips

### Questions to Ask the Interviewer

- "Can I use built-in methods like find() or in?"
- "Should I find first occurrence or all occurrences?"
- "How should I handle empty pattern/text?"
- "Is the search case-sensitive?"
- "Do overlapping matches count?"

### Common Mistakes to Avoid

- **Off-by-one in loop bounds:** Range should be `n - m + 1`
- **Not handling empty pattern:** Usually returns 0 or all positions
- **Forgetting overlapping cases:** "aaa".find("aa") finds index 0, but there's also index 1
- **Using index() when find() is safer:** index() raises exception
- **Inefficient re-search:** Don't restart from beginning each time

### Optimization Opportunities

- For single search, built-ins are usually best
- For multiple patterns, consider Aho-Corasick
- For same pattern multiple times, preprocess pattern (KMP)
- For approximate matching, different algorithms apply

### What Interviewers Look For

- Correct loop bounds and indexing
- Clean code structure
- Understanding of when naive is sufficient
- Knowledge that better algorithms exist

## Corner Cases

- **Empty pattern:** Return 0 (found at start) or all positions
- **Empty text:** Return -1 or empty list
- **Pattern longer than text:** Return -1 or empty list
- **Pattern equals text:** Return [0]
- **No match:** Return -1 or empty list
- **Overlapping occurrences:** "aaa" with pattern "aa" → [0, 1]
- **Single character:** Handle correctly
- **All same characters:** Potential worst case

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Find the Index of the First Occurrence | Easy | [LeetCode 28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string) | Classic strStr problem |
| Repeated Substring Pattern | Easy | [LeetCode 459](https://leetcode.com/problems/repeated-substring-pattern) | Check if s = pattern × n |
| Rotate String | Easy | [LeetCode 796](https://leetcode.com/problems/rotate-string) | s2 in (s1 + s1) |
| Wildcard Matching | Hard | [LeetCode 44](https://leetcode.com/problems/wildcard-matching) | Pattern with ? and * |
| Regular Expression Matching | Hard | [LeetCode 10](https://leetcode.com/problems/regular-expression-matching) | Pattern with . and * |

### Recommended Practice Order

1. Start with Find First Occurrence - basic implementation
2. Try Repeated Substring - creative use of pattern matching
3. Move to Rotate String - elegant solution using concatenation
4. Challenge with Wildcard Matching

## Related Topics

- [String Basics](./01-string-basics.md) - String operations foundation
- [String Hashing](./06-string-hashing.md) - Rabin-Karp algorithm
- [Dynamic Programming](../13-dynamic-programming/README.md) - For wildcard/regex matching
- [Tries](../18-tries/README.md) - Multiple pattern matching
