# Palindrome DP

## Overview

Palindrome DP problems involve finding, counting, or creating palindromes using dynamic programming. Key problems include finding the longest palindromic substring, longest palindromic subsequence, and minimum insertions/deletions to make a string palindrome.

Palindrome problems demonstrate two important patterns: expand-around-center for substrings (O(n²) time, O(1) space) and interval DP for subsequences (O(n²) time and space). Understanding both approaches is essential for interviews.

These problems are interview favorites because they test string manipulation skills, have multiple solution approaches, and naturally lead to optimization discussions. Companies frequently ask palindrome problems as they're well-understood with clear correctness criteria.

## Time and Space Complexity

| Problem | Approach | Time | Space |
|---------|----------|------|-------|
| Longest Palindromic Substring | Expand around center | O(n²) | O(1) |
| Longest Palindromic Substring | DP | O(n²) | O(n²) |
| Longest Palindromic Substring | Manacher's | O(n) | O(n) |
| Longest Palindromic Subsequence | DP | O(n²) | O(n²) or O(n) |
| Min Insertions for Palindrome | DP | O(n²) | O(n²) or O(n) |

**Analysis:**
- Substring problems can often be solved optimally in O(1) space
- Subsequence problems require at least O(n) space
- Manacher's algorithm is optimal but rarely expected in interviews

## Key Concepts

### Substring vs Subsequence

```
String: "babad"

Substrings (contiguous): "bab", "aba", "bad", "b", "a", ...
Subsequences (can skip): "bab", "bad", "bb", "aad", ...

Longest Palindromic Substring of "babad": "bab" or "aba" (length 3)
Longest Palindromic Subsequence of "babad": "bab" or "aba" (length 3)

String: "cbbd"
Longest Palindromic Substring: "bb" (length 2)
Longest Palindromic Subsequence: "bb" (length 2)
```

### Palindrome Check: Two Approaches

1. **Two-Pointer/Expand:** O(1) space, check from outside in or inside out
2. **DP Table:** O(n²) space, dp[i][j] = is s[i:j+1] palindrome?

### The Subsequence Recurrence

For Longest Palindromic Subsequence (LPS):
```
If s[i] == s[j]:
    dp[i][j] = dp[i+1][j-1] + 2  # Include both endpoints
Else:
    dp[i][j] = max(dp[i+1][j], dp[i][j-1])  # Skip one endpoint
```

## Implementation

### Longest Palindromic Substring (Expand Around Center)

```python
def longest_palindrome_substring(s: str) -> str:
    """
    Find longest palindromic substring using expand-around-center.

    Time: O(n²) - each expansion is O(n), done O(n) times
    Space: O(1) - only store indices
    """
    if not s or len(s) == 1:
        return s

    def expand(left: int, right: int) -> tuple[int, int]:
        """Expand while palindrome, return final indices."""
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        return left + 1, right - 1

    start, end = 0, 0

    for i in range(len(s)):
        # Odd length palindrome (center at i)
        l1, r1 = expand(i, i)
        # Even length palindrome (center between i and i+1)
        l2, r2 = expand(i, i + 1)

        if r1 - l1 > end - start:
            start, end = l1, r1
        if r2 - l2 > end - start:
            start, end = l2, r2

    return s[start:end + 1]
```

### Longest Palindromic Substring (DP)

```python
def longest_palindrome_substring_dp(s: str) -> str:
    """
    Find longest palindromic substring using DP.

    dp[i][j] = True if s[i:j+1] is palindrome

    Time: O(n²)
    Space: O(n²)
    """
    n = len(s)
    if n <= 1:
        return s

    dp = [[False] * n for _ in range(n)]
    start, max_len = 0, 1

    # All single characters are palindromes
    for i in range(n):
        dp[i][i] = True

    # Check for length 2
    for i in range(n - 1):
        if s[i] == s[i + 1]:
            dp[i][i + 1] = True
            start = i
            max_len = 2

    # Check for lengths > 2
    for length in range(3, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1

            if s[i] == s[j] and dp[i + 1][j - 1]:
                dp[i][j] = True
                start = i
                max_len = length

    return s[start:start + max_len]
```

### Longest Palindromic Subsequence

```python
def longest_palindrome_subseq(s: str) -> int:
    """
    Find length of longest palindromic subsequence.

    Key insight: LPS(s) = LCS(s, reverse(s))
    But we'll use the direct DP approach here.

    dp[i][j] = length of LPS in s[i:j+1]

    Time: O(n²)
    Space: O(n²) -> can optimize to O(n)
    """
    n = len(s)
    if n <= 1:
        return n

    # dp[i][j] = LPS length for s[i:j+1]
    dp = [[0] * n for _ in range(n)]

    # Single characters
    for i in range(n):
        dp[i][i] = 1

    # Fill by increasing length
    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1

            if s[i] == s[j]:
                dp[i][j] = dp[i + 1][j - 1] + 2
            else:
                dp[i][j] = max(dp[i + 1][j], dp[i][j - 1])

    return dp[0][n - 1]


def longest_palindrome_subseq_optimized(s: str) -> int:
    """
    Space-optimized version using two arrays.

    Time: O(n²)
    Space: O(n)
    """
    n = len(s)
    if n <= 1:
        return n

    # Process from end to start
    dp = [1] * n  # LPS starting from each position
    prev = [0] * n

    for i in range(n - 2, -1, -1):
        prev, dp = dp, prev
        dp[i] = 1

        for j in range(i + 1, n):
            if s[i] == s[j]:
                dp[j] = prev[j - 1] + 2
            else:
                dp[j] = max(prev[j], dp[j - 1])

    return dp[n - 1]
```

### Minimum Insertions to Make Palindrome

```python
def min_insertions(s: str) -> int:
    """
    Minimum insertions to make string a palindrome.

    Key insight: ans = len(s) - LPS(s)
    We keep the LPS and insert characters to match the rest.

    Time: O(n²)
    Space: O(n)
    """
    n = len(s)
    if n <= 1:
        return 0

    # Find LPS length
    dp = [1] * n
    prev = [0] * n

    for i in range(n - 2, -1, -1):
        prev, dp = dp, prev
        dp[i] = 1

        for j in range(i + 1, n):
            if s[i] == s[j]:
                dp[j] = prev[j - 1] + 2
            else:
                dp[j] = max(prev[j], dp[j - 1])

    lps = dp[n - 1]
    return n - lps
```

### Count Palindromic Substrings

```python
def count_palindromic_substrings(s: str) -> int:
    """
    Count total palindromic substrings (not subsequences).

    Time: O(n²)
    Space: O(1)
    """
    def count_palindromes(left: int, right: int) -> int:
        count = 0
        while left >= 0 and right < len(s) and s[left] == s[right]:
            count += 1
            left -= 1
            right += 1
        return count

    total = 0
    for i in range(len(s)):
        # Odd length
        total += count_palindromes(i, i)
        # Even length
        total += count_palindromes(i, i + 1)

    return total
```

### Palindrome Partitioning II (Min Cuts)

```python
def min_cut(s: str) -> int:
    """
    Minimum cuts to partition s into palindromes.

    Time: O(n²)
    Space: O(n²) for is_palin, O(n) for cuts
    """
    n = len(s)
    if n <= 1:
        return 0

    # Precompute palindrome table
    is_palin = [[False] * n for _ in range(n)]

    for i in range(n):
        is_palin[i][i] = True

    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            if length == 2:
                is_palin[i][j] = (s[i] == s[j])
            else:
                is_palin[i][j] = (s[i] == s[j] and is_palin[i + 1][j - 1])

    # cuts[i] = min cuts for s[0:i+1]
    cuts = list(range(n))  # Worst case: n-1 cuts

    for j in range(n):
        if is_palin[0][j]:
            cuts[j] = 0
        else:
            for i in range(1, j + 1):
                if is_palin[i][j]:
                    cuts[j] = min(cuts[j], cuts[i - 1] + 1)

    return cuts[n - 1]
```

## Common Patterns

### Pattern 1: Expand Around Center (Substrings)

**When to use:** Find/count palindromic substrings

**Approach:**
1. For each position, treat it as center
2. Expand outward while characters match
3. Handle both odd and even length cases

**Example problems:** Longest Palindromic Substring, Count Substrings

### Pattern 2: Interval DP (Subsequences)

**When to use:** Find palindromic subsequence

**Approach:**
1. dp[i][j] = answer for substring s[i:j+1]
2. If endpoints match: use dp[i+1][j-1]
3. Else: max of excluding either endpoint
4. Fill by increasing interval length

**Example problems:** LPS, Min Insertions, Count LPS

### Pattern 3: LPS Reduction

**When to use:** Transforms to LPS problem

**Approach:**
1. Min insertions = n - LPS
2. Min deletions = n - LPS
3. Both together = n - LPS (for each string)

**Example problems:** Min Insertions, Make Palindrome

## Interview Tips

### Questions to Ask the Interviewer
- Substring or subsequence?
- Find one, find all, or count them?
- Need the actual palindrome or just the length?
- Case sensitive? Include spaces?

### Common Mistakes to Avoid
- **Confusing substring vs subsequence:** Very different problems
- **Wrong expansion logic:** Check bounds before comparing
- **Off-by-one in interval DP:** Careful with i, j indices
- **Forgetting even-length palindromes:** Always expand from both i,i and i,i+1

### Optimization Opportunities
- Substring: expand-around-center gives O(1) space
- Subsequence: can reduce space from O(n²) to O(n)
- Manacher's algorithm for O(n) substring (rarely expected)

### What Interviewers Look For
- Understanding substring vs subsequence
- Clean expand-around-center implementation
- Correct interval DP for subsequence
- Space optimization awareness

## Corner Cases

- **Empty string:** Return "" or 0
- **Single character:** It's a palindrome
- **All same characters:** Entire string is palindrome
- **No palindrome > 1:** Every character is a palindrome of length 1
- **Even vs odd length:** Handle both expansion cases

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Longest Palindromic Substring | Medium | [LeetCode 5](https://leetcode.com/problems/longest-palindromic-substring) | Expand around center |
| Longest Palindromic Subsequence | Medium | [LeetCode 516](https://leetcode.com/problems/longest-palindromic-subsequence) | Interval DP |
| Palindromic Substrings | Medium | [LeetCode 647](https://leetcode.com/problems/palindromic-substrings) | Count substrings |
| Palindrome Partitioning II | Hard | [LeetCode 132](https://leetcode.com/problems/palindrome-partitioning-ii) | Min cuts |
| Min Insertions for Palindrome | Hard | [LeetCode 1312](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome) | LPS reduction |

### Recommended Practice Order
1. Longest Palindromic Substring - master expand technique
2. Palindromic Substrings - count using same technique
3. Longest Palindromic Subsequence - learn interval DP
4. Min Insertions - apply LPS reduction

## Related Topics

- [Matrix Chain Multiplication](./12-matrix-chain-multiplication.md) - Interval DP pattern
- [Longest Common Subsequence](./09-longest-common-subsequence.md) - LPS = LCS(s, reverse(s))
- [DP on Strings](./19-dp-on-strings.md) - More string problems
