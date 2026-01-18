# Palindromes

## Overview

A palindrome is a string that reads the same forwards and backwards. Examples include "racecar", "madam", and "A man a plan a canal Panama" (ignoring spaces and case). Palindrome problems are extremely common in technical interviews because they test fundamental string manipulation skills and can be solved with elegant algorithmic approaches.

Palindrome detection ranges from simple (check if string equals its reverse) to complex (find longest palindromic substring with optimal time complexity). Understanding the different approaches and their trade-offs is essential. Two pointers and dynamic programming are the primary techniques used.

These problems frequently appear at top tech companies because they can be asked at multiple difficulty levels, have clean optimal solutions, and test candidates' ability to optimize from brute force to efficient algorithms. Being comfortable with palindrome techniques will serve you well across many string problems.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Check palindrome (two pointers) | O(1) | O(n) | O(n) | O(1) |
| Check palindrome (reverse) | O(n) | O(n) | O(n) | O(n) |
| Longest palindromic substring (DP) | O(n²) | O(n²) | O(n²) | O(n²) |
| Longest palindromic substring (expand) | O(n²) | O(n²) | O(n²) | O(1) |
| Longest palindromic substring (Manacher) | O(n) | O(n) | O(n) | O(n) |

**Analysis:**
- Two pointers is O(1) space because we only use indices
- Reverse comparison requires O(n) space for the reversed string
- Expand around center is optimal for interviews (O(n²) time, O(1) space)
- Manacher's algorithm is O(n) but complex; rarely expected in interviews

## Key Concepts

### Basic Palindrome Check

Multiple approaches to verify a palindrome:

```python
def is_palindrome_reverse(s: str) -> bool:
    """Check palindrome by comparing with reverse. O(n) space."""
    return s == s[::-1]


def is_palindrome_two_pointers(s: str) -> bool:
    """Check palindrome with two pointers. O(1) space."""
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True


def is_palindrome_recursive(s: str) -> bool:
    """Check palindrome recursively. O(n) stack space."""
    if len(s) <= 1:
        return True
    if s[0] != s[-1]:
        return False
    return is_palindrome_recursive(s[1:-1])
```

### Handling Non-Alphanumeric Characters

Real-world palindrome checks often ignore punctuation and case:

```python
def is_palindrome_alphanumeric(s: str) -> bool:
    """
    Check if alphanumeric characters form palindrome.
    "A man, a plan, a canal: Panama" → True
    """
    left, right = 0, len(s) - 1

    while left < right:
        # Skip non-alphanumeric from left
        while left < right and not s[left].isalnum():
            left += 1
        # Skip non-alphanumeric from right
        while left < right and not s[right].isalnum():
            right -= 1

        # Compare (case insensitive)
        if s[left].lower() != s[right].lower():
            return False

        left += 1
        right -= 1

    return True


# Alternative: Clean first, then check
def is_palindrome_clean_first(s: str) -> bool:
    """Clean string first, then check."""
    cleaned = "".join(c.lower() for c in s if c.isalnum())
    return cleaned == cleaned[::-1]
```

### Expand Around Center

Key technique for finding palindromic substrings:

```python
def expand_around_center(s: str, left: int, right: int) -> str:
    """
    Expand outward while characters match.
    Returns the palindrome found.
    """
    while left >= 0 and right < len(s) and s[left] == s[right]:
        left -= 1
        right += 1

    # When loop ends, left and right are one past the palindrome
    return s[left + 1:right]


def get_all_palindromes_at(s: str, i: int) -> list:
    """Get all palindromes centered at index i."""
    palindromes = []

    # Odd length palindromes (single center)
    odd = expand_around_center(s, i, i)
    if len(odd) >= 1:
        palindromes.append(odd)

    # Even length palindromes (between i and i+1)
    if i + 1 < len(s):
        even = expand_around_center(s, i, i + 1)
        if len(even) >= 2:
            palindromes.append(even)

    return palindromes
```

### Dynamic Programming Approach

Build up solutions for all substrings:

```python
def palindrome_dp_table(s: str) -> list:
    """
    Create DP table where dp[i][j] = True if s[i:j+1] is palindrome.
    """
    n = len(s)
    dp = [[False] * n for _ in range(n)]

    # Single characters are palindromes
    for i in range(n):
        dp[i][i] = True

    # Check substrings of length 2
    for i in range(n - 1):
        dp[i][i + 1] = (s[i] == s[i + 1])

    # Check substrings of length 3 and more
    for length in range(3, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            dp[i][j] = (s[i] == s[j]) and dp[i + 1][j - 1]

    return dp
```

## Implementation

```python
def longest_palindromic_substring(s: str) -> str:
    """
    Find the longest palindromic substring.

    Args:
        s: Input string

    Returns:
        Longest palindrome found in s

    Example:
        >>> longest_palindromic_substring("babad")
        'bab'  # or 'aba'
    """
    if not s:
        return ""

    def expand(left: int, right: int) -> tuple:
        """Expand around center and return (start, length)."""
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        # Return start index and length
        return left + 1, right - left - 1

    start, max_len = 0, 1

    for i in range(len(s)):
        # Odd length palindrome
        odd_start, odd_len = expand(i, i)
        if odd_len > max_len:
            start, max_len = odd_start, odd_len

        # Even length palindrome
        even_start, even_len = expand(i, i + 1)
        if even_len > max_len:
            start, max_len = even_start, even_len

    return s[start:start + max_len]


def count_palindromic_substrings(s: str) -> int:
    """
    Count all palindromic substrings (not unique).

    Args:
        s: Input string

    Returns:
        Total count of palindromic substrings

    Example:
        >>> count_palindromic_substrings("abc")
        3  # "a", "b", "c"
        >>> count_palindromic_substrings("aaa")
        6  # "a", "a", "a", "aa", "aa", "aaa"
    """
    count = 0

    def expand_and_count(left: int, right: int) -> int:
        """Count palindromes by expanding from center."""
        count = 0
        while left >= 0 and right < len(s) and s[left] == s[right]:
            count += 1
            left -= 1
            right += 1
        return count

    for i in range(len(s)):
        # Count odd length palindromes
        count += expand_and_count(i, i)
        # Count even length palindromes
        count += expand_and_count(i, i + 1)

    return count


def valid_palindrome_ii(s: str) -> bool:
    """
    Check if string can become palindrome by removing at most one character.

    Args:
        s: Input string

    Returns:
        True if string is or can become palindrome with one deletion

    Example:
        >>> valid_palindrome_ii("aba")
        True
        >>> valid_palindrome_ii("abca")
        True  # Remove 'b' or 'c'
    """
    def is_palindrome(left: int, right: int) -> bool:
        while left < right:
            if s[left] != s[right]:
                return False
            left += 1
            right -= 1
        return True

    left, right = 0, len(s) - 1

    while left < right:
        if s[left] != s[right]:
            # Try removing either character
            return is_palindrome(left + 1, right) or is_palindrome(left, right - 1)
        left += 1
        right -= 1

    return True
```

### Palindrome Partitioning

```python
def partition_palindromes(s: str) -> list:
    """
    Partition string into palindromic substrings.
    Return all possible partitions.

    Example:
        >>> partition_palindromes("aab")
        [['a', 'a', 'b'], ['aa', 'b']]
    """
    result = []

    def is_palindrome(start: int, end: int) -> bool:
        while start < end:
            if s[start] != s[end]:
                return False
            start += 1
            end -= 1
        return True

    def backtrack(start: int, path: list):
        if start == len(s):
            result.append(path[:])
            return

        for end in range(start, len(s)):
            if is_palindrome(start, end):
                path.append(s[start:end + 1])
                backtrack(end + 1, path)
                path.pop()

    backtrack(0, [])
    return result


def min_cut_palindrome_partition(s: str) -> int:
    """
    Find minimum cuts needed to partition into palindromes.

    Example:
        >>> min_cut_palindrome_partition("aab")
        1  # "aa" + "b"
    """
    n = len(s)

    # is_palindrome[i][j] = True if s[i:j+1] is palindrome
    is_palindrome = [[False] * n for _ in range(n)]

    for i in range(n - 1, -1, -1):
        for j in range(i, n):
            if s[i] == s[j]:
                if j - i <= 2:
                    is_palindrome[i][j] = True
                else:
                    is_palindrome[i][j] = is_palindrome[i + 1][j - 1]

    # dp[i] = min cuts for s[0:i+1]
    dp = [float('inf')] * n

    for i in range(n):
        if is_palindrome[0][i]:
            dp[i] = 0
        else:
            for j in range(i):
                if is_palindrome[j + 1][i]:
                    dp[i] = min(dp[i], dp[j] + 1)

    return dp[n - 1]
```

## Common Patterns

### Pattern 1: Two Pointers from Ends

**When to use:** Simple palindrome check

**Approach:**
1. Initialize left and right pointers
2. Compare characters moving inward
3. Handle non-alphanumeric if needed

```python
def check_palindrome(s: str) -> bool:
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
```

### Pattern 2: Expand Around Center

**When to use:** Finding palindromic substrings, longest palindrome

**Approach:**
1. Treat each index as potential center
2. Handle both odd and even length cases
3. Expand while characters match

```python
def longest_from_centers(s: str) -> str:
    best = ""
    for i in range(len(s)):
        # Odd length
        odd = expand(s, i, i)
        if len(odd) > len(best):
            best = odd
        # Even length
        even = expand(s, i, i + 1)
        if len(even) > len(best):
            best = even
    return best
```

### Pattern 3: DP for Substring Palindromes

**When to use:** Need to know all palindromic substrings

**Approach:**
1. Build 2D table dp[i][j]
2. Base case: single chars and pairs
3. Fill table for longer substrings

```python
def palindrome_substrings_dp(s: str) -> list:
    n = len(s)
    dp = [[False] * n for _ in range(n)]
    result = []

    for length in range(1, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            if length == 1:
                dp[i][j] = True
            elif length == 2:
                dp[i][j] = s[i] == s[j]
            else:
                dp[i][j] = s[i] == s[j] and dp[i+1][j-1]

            if dp[i][j]:
                result.append(s[i:j+1])

    return result
```

## Interview Tips

### Questions to Ask the Interviewer

- "Should I consider only alphanumeric characters?"
- "Is the comparison case-sensitive?"
- "What should I return for empty string?"
- "For longest palindrome, if there are ties, return any?"
- "Do single characters count as palindromes?"

### Common Mistakes to Avoid

- **Not handling both odd and even lengths:** Expand around center needs both
- **Off-by-one in expand:** Be careful with indices after expansion
- **Forgetting empty string:** Check at start of function
- **Case sensitivity:** Clarify and handle consistently
- **Modifying string:** Remember strings are immutable

### Optimization Opportunities

- Use two pointers instead of creating reversed string
- Expand around center is preferred over DP for longest palindrome
- Memoize repeated palindrome checks in backtracking
- For very advanced: Manacher's algorithm (O(n))

### What Interviewers Look For

- Correct handling of odd vs even length palindromes
- Efficient expand around center technique
- Clean code with proper edge case handling
- Understanding of time-space trade-offs

## Corner Cases

- **Empty string:** Usually considered palindrome (vacuously true)
- **Single character:** Always a palindrome
- **Two characters:** Palindrome if both same
- **All same characters:** "aaaa" is a palindrome
- **Spaces/punctuation:** Handle based on problem requirements
- **Case:** "Aa" - clarify if case-insensitive
- **Unicode:** Non-ASCII characters (rare in interviews)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Valid Palindrome | Easy | [LeetCode 125](https://leetcode.com/problems/valid-palindrome) | Two pointers with cleanup |
| Valid Palindrome II | Easy | [LeetCode 680](https://leetcode.com/problems/valid-palindrome-ii) | Allow one deletion |
| Longest Palindromic Substring | Medium | [LeetCode 5](https://leetcode.com/problems/longest-palindromic-substring) | Expand around center |
| Palindromic Substrings | Medium | [LeetCode 647](https://leetcode.com/problems/palindromic-substrings) | Count all palindromes |
| Palindrome Partitioning | Medium | [LeetCode 131](https://leetcode.com/problems/palindrome-partitioning) | Backtracking |
| Longest Palindromic Subsequence | Medium | [LeetCode 516](https://leetcode.com/problems/longest-palindromic-subsequence) | DP approach |

### Recommended Practice Order

1. Start with Valid Palindrome - master two-pointer technique
2. Try Valid Palindrome II - practice deletion logic
3. Move to Longest Palindromic Substring - expand around center
4. Challenge with Palindrome Partitioning

## Related Topics

- [String Basics](./01-string-basics.md) - Foundation for string operations
- [Two Pointers](../02-arrays/03-two-pointers.md) - Core technique for palindromes
- [Dynamic Programming](../13-dynamic-programming/README.md) - DP approaches for palindromes
- [Backtracking](../15-backtracking/README.md) - Palindrome partitioning
