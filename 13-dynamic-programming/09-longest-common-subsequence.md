# Longest Common Subsequence

## Overview

The Longest Common Subsequence (LCS) problem asks: given two sequences, find the length of the longest subsequence present in both. A subsequence maintains relative order but doesn't have to be contiguous. For example, "ace" is a subsequence of "abcde" but "aec" is not.

LCS is a cornerstone of sequence comparison algorithms. It's used in diff tools (comparing file versions), bioinformatics (DNA sequence alignment), and plagiarism detection. The classic 2D DP solution elegantly demonstrates how to compare two sequences character by character.

This problem is an interview favorite because it tests understanding of 2D DP, has clear state transitions, and naturally leads to discussions about space optimization and reconstructing the actual subsequence.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | O(2^n × 2^m) | O(n + m) | Check all subsequences |
| Memoization | O(n × m) | O(n × m) | Standard approach |
| Tabulation | O(n × m) | O(n × m) | Standard approach |
| Space Optimized | O(n × m) | O(min(n, m)) | Keep two rows |

**Analysis:**
- Each cell in the n × m table is computed once with O(1) work
- Space optimization is possible because each row only depends on the previous row
- Can further optimize to O(min(n, m)) by processing shorter string as columns

## Key Concepts

### Subsequence vs Substring

```
String: "abcde"
Subsequences: "ace", "bd", "abcde", "", "a", "e", ...
Substrings: "abc", "bcd", "cde", "ab", "a", ...

Key difference: Subsequence can skip characters, substring cannot.
```

### The Core Recurrence

At each position (i, j), compare characters from both strings:

```
If text1[i] == text2[j]:
    LCS(i, j) = 1 + LCS(i-1, j-1)  # Match! Include and move both
Else:
    LCS(i, j) = max(LCS(i-1, j), LCS(i, j-1))  # Skip one or the other
```

### Building the DP Table

```
text1 = "abcde", text2 = "ace"

     ""  a  c  e
  "" 0   0  0  0
  a  0   1  1  1
  b  0   1  1  1
  c  0   1  2  2
  d  0   1  2  2
  e  0   1  2  3

LCS length = 3 ("ace")
```

## Implementation

### Basic LCS with Tabulation

```python
def longest_common_subsequence(text1: str, text2: str) -> int:
    """
    Find length of longest common subsequence.

    State: dp[i][j] = LCS length of text1[:i] and text2[:j]
    Recurrence:
        If text1[i-1] == text2[j-1]: dp[i][j] = dp[i-1][j-1] + 1
        Else: dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    Time: O(m * n)
    Space: O(m * n)
    """
    m, n = len(text1), len(text2)

    # dp[i][j] = LCS of text1[:i] and text2[:j]
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    return dp[m][n]
```

### Space-Optimized LCS

```python
def lcs_space_optimized(text1: str, text2: str) -> int:
    """
    Space-optimized version using two rows.

    Time: O(m * n)
    Space: O(min(m, n))
    """
    # Ensure text2 is shorter for space optimization
    if len(text1) < len(text2):
        text1, text2 = text2, text1

    m, n = len(text1), len(text2)
    prev = [0] * (n + 1)
    curr = [0] * (n + 1)

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                curr[j] = prev[j - 1] + 1
            else:
                curr[j] = max(prev[j], curr[j - 1])
        prev, curr = curr, prev

    return prev[n]
```

### LCS with Memoization

```python
def lcs_memoized(text1: str, text2: str) -> int:
    """
    Top-down memoization approach.

    Time: O(m * n)
    Space: O(m * n)
    """
    from functools import lru_cache

    @lru_cache(maxsize=None)
    def dp(i: int, j: int) -> int:
        # Base case: empty string
        if i == 0 or j == 0:
            return 0

        if text1[i - 1] == text2[j - 1]:
            return 1 + dp(i - 1, j - 1)
        else:
            return max(dp(i - 1, j), dp(i, j - 1))

    return dp(len(text1), len(text2))
```

### Reconstructing the LCS

```python
def lcs_with_string(text1: str, text2: str) -> tuple[int, str]:
    """
    Return both LCS length and the actual LCS string.

    Time: O(m * n)
    Space: O(m * n)
    """
    m, n = len(text1), len(text2)

    # Build DP table
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    # Backtrack to find the LCS string
    lcs = []
    i, j = m, n
    while i > 0 and j > 0:
        if text1[i - 1] == text2[j - 1]:
            lcs.append(text1[i - 1])
            i -= 1
            j -= 1
        elif dp[i - 1][j] > dp[i][j - 1]:
            i -= 1
        else:
            j -= 1

    lcs.reverse()
    return dp[m][n], ''.join(lcs)
```

### Shortest Common Supersequence

```python
def shortest_common_supersequence(str1: str, str2: str) -> str:
    """
    Find shortest string that has both str1 and str2 as subsequences.

    Key insight: SCS length = len(str1) + len(str2) - LCS length

    Time: O(m * n)
    Space: O(m * n)
    """
    m, n = len(str1), len(str2)

    # Build LCS table
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if str1[i - 1] == str2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    # Build SCS by backtracking
    result = []
    i, j = m, n

    while i > 0 and j > 0:
        if str1[i - 1] == str2[j - 1]:
            result.append(str1[i - 1])
            i -= 1
            j -= 1
        elif dp[i - 1][j] > dp[i][j - 1]:
            result.append(str1[i - 1])
            i -= 1
        else:
            result.append(str2[j - 1])
            j -= 1

    # Add remaining characters
    while i > 0:
        result.append(str1[i - 1])
        i -= 1
    while j > 0:
        result.append(str2[j - 1])
        j -= 1

    return ''.join(reversed(result))
```

## Common Patterns

### Pattern 1: Two-Sequence Comparison

**When to use:** Comparing two strings/arrays for common structure

**Approach:**
1. Create 2D DP table: dp[i][j] for prefixes of both sequences
2. Match case: dp[i-1][j-1] + 1
3. Mismatch case: max(dp[i-1][j], dp[i][j-1])

**Example problems:** LCS, Edit Distance, Uncrossed Lines

### Pattern 2: LCS Variants

**When to use:** Problems reducible to LCS

**Approach:**
1. Identify if problem asks for common structure in two sequences
2. May need transformation (e.g., delete operations = LCS)
3. Use LCS formula: deletions needed = len(s1) + len(s2) - 2*LCS

**Example problems:** Delete Operation for Two Strings, Min ASCII Delete Sum

### Pattern 3: Reconstruction Problems

**When to use:** Need actual subsequence, not just length

**Approach:**
1. Build the DP table normally
2. Backtrack from dp[m][n] to reconstruct answer
3. Follow path: match→diagonal, mismatch→larger neighbor

**Example problems:** Print LCS, Shortest Common Supersequence

## Interview Tips

### Questions to Ask the Interviewer
- Should I return the length or the actual subsequence?
- Are there multiple valid LCS of the same length?
- What if one string is empty?
- Case sensitive comparison?

### Common Mistakes to Avoid
- **Confusing subsequence with substring:** Subsequence can skip characters
- **Off-by-one in table indices:** dp[i][j] uses text1[i-1] and text2[j-1]
- **Wrong backtracking direction:** Start from dp[m][n], move towards [0][0]
- **Forgetting base cases:** First row and column are all 0s

### Optimization Opportunities
- Space: O(m×n) → O(min(m, n)) using two rows
- For very long strings with small alphabet, specialized algorithms exist
- If only checking if LCS >= k, can early terminate

### What Interviewers Look For
- Clear explanation of the recurrence relation
- Understanding of match vs mismatch cases
- Correct handling of indices
- Space optimization awareness
- Ability to reconstruct the solution

## Corner Cases

- **Empty string(s):** LCS length is 0
- **Identical strings:** LCS is the string itself
- **No common characters:** LCS length is 0
- **One character strings:** 0 or 1
- **Very different lengths:** Space optimize on shorter string

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Longest Common Subsequence | Medium | [LeetCode 1143](https://leetcode.com/problems/longest-common-subsequence) | Classic LCS |
| Delete Operation for Two Strings | Medium | [LeetCode 583](https://leetcode.com/problems/delete-operation-for-two-strings) | Min deletions |
| Shortest Common Supersequence | Hard | [LeetCode 1092](https://leetcode.com/problems/shortest-common-supersequence) | Build SCS |
| Uncrossed Lines | Medium | [LeetCode 1035](https://leetcode.com/problems/uncrossed-lines) | LCS in disguise |
| Max Dot Product of Two Subsequences | Hard | [LeetCode 1458](https://leetcode.com/problems/max-dot-product-of-two-subsequences) | LCS variant |

### Recommended Practice Order
1. LCS (basic) - understand the core recurrence
2. Delete Operation - apply LCS formula
3. Uncrossed Lines - recognize LCS in disguise
4. Shortest Common Supersequence - reconstruction

## Related Topics

- [Edit Distance](./11-edit-distance.md) - Similar 2D string DP
- [Longest Increasing Subsequence](./10-longest-increasing-subsequence.md) - Single-sequence variant
- [DP on Strings](./19-dp-on-strings.md) - More string problems
