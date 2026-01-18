# Edit Distance

## Overview

Edit Distance (also called Levenshtein distance) measures the minimum number of single-character operations needed to transform one string into another. The three allowed operations are: insert a character, delete a character, and replace a character. Each operation has a cost of 1.

This problem is fundamental to computational linguistics, spell checkers, DNA sequence alignment, and diff algorithms. It elegantly demonstrates 2D string DP where each cell represents the cost to transform prefixes of both strings.

Edit Distance is a classic interview problem because it tests understanding of 2D DP, has clear state transitions with multiple choices, and has practical applications that interviewers can discuss. It's also a great stepping stone to more complex string DP problems.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | O(3^(m+n)) | O(m+n) | Exponential, unusable |
| Memoization | O(m × n) | O(m × n) | Standard approach |
| Tabulation | O(m × n) | O(m × n) | Standard approach |
| Space Optimized | O(m × n) | O(min(m, n)) | Keep two rows |

**Analysis:**
- For each of the m × n cells, we do O(1) work
- Space can be reduced since each row only depends on the previous row
- Further optimization: process shorter string as columns

## Key Concepts

### The Three Operations

At any position, we can:
1. **Insert:** Add a character to word1 → same as advancing in word2
2. **Delete:** Remove a character from word1 → advance in word1
3. **Replace:** Change a character in word1 → advance in both

```
word1 = "horse", word2 = "ros"

From dp[i][j] (cost to transform word1[:i] to word2[:j]):

Insert:  dp[i][j-1] + 1  → added char to match word2[j-1]
Delete:  dp[i-1][j] + 1  → removed word1[i-1]
Replace: dp[i-1][j-1] + 1 → changed word1[i-1] to word2[j-1]
Match:   dp[i-1][j-1] + 0 → characters already match!
```

### The Core Recurrence

```
If word1[i-1] == word2[j-1]:
    dp[i][j] = dp[i-1][j-1]  # No operation needed
Else:
    dp[i][j] = 1 + min(
        dp[i-1][j],    # Delete
        dp[i][j-1],    # Insert
        dp[i-1][j-1]   # Replace
    )
```

### Building the DP Table

```
word1 = "horse", word2 = "ros"

     ""  r  o  s
  "" 0   1  2  3   ← base case: insert all
  h  1   1  2  3
  o  2   2  1  2
  r  3   2  2  2
  s  4   3  3  2
  e  5   4  4  3

Answer: dp[5][3] = 3
Operations: horse → rorse → rose → ros
```

## Implementation

### Basic Tabulation

```python
def min_distance(word1: str, word2: str) -> int:
    """
    Calculate minimum edit distance between two words.

    State: dp[i][j] = min operations to convert word1[:i] to word2[:j]

    Time: O(m * n)
    Space: O(m * n)
    """
    m, n = len(word1), len(word2)

    # dp[i][j] = edit distance for word1[:i] and word2[:j]
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Base cases: transforming to/from empty string
    for i in range(m + 1):
        dp[i][0] = i  # Delete all characters
    for j in range(n + 1):
        dp[0][j] = j  # Insert all characters

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                # Characters match, no operation needed
                dp[i][j] = dp[i - 1][j - 1]
            else:
                # Take minimum of insert, delete, replace
                dp[i][j] = 1 + min(
                    dp[i][j - 1],     # Insert
                    dp[i - 1][j],     # Delete
                    dp[i - 1][j - 1]  # Replace
                )

    return dp[m][n]
```

### Space-Optimized Solution

```python
def min_distance_optimized(word1: str, word2: str) -> int:
    """
    Space-optimized version using two rows.

    Time: O(m * n)
    Space: O(min(m, n))
    """
    # Ensure word2 is shorter for space optimization
    if len(word1) < len(word2):
        word1, word2 = word2, word1

    m, n = len(word1), len(word2)
    prev = list(range(n + 1))  # Base case: insert all
    curr = [0] * (n + 1)

    for i in range(1, m + 1):
        curr[0] = i  # Delete all characters from word1[:i]

        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                curr[j] = prev[j - 1]
            else:
                curr[j] = 1 + min(
                    curr[j - 1],  # Insert
                    prev[j],      # Delete
                    prev[j - 1]   # Replace
                )

        prev, curr = curr, prev

    return prev[n]
```

### With Operation Recovery

```python
def min_distance_with_ops(word1: str, word2: str) -> tuple[int, list[str]]:
    """
    Return edit distance and the sequence of operations.

    Time: O(m * n)
    Space: O(m * n)
    """
    m, n = len(word1), len(word2)

    # Build DP table
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(dp[i][j - 1], dp[i - 1][j], dp[i - 1][j - 1])

    # Backtrack to find operations
    ops = []
    i, j = m, n

    while i > 0 or j > 0:
        if i > 0 and j > 0 and word1[i - 1] == word2[j - 1]:
            i -= 1
            j -= 1
        elif j > 0 and dp[i][j] == dp[i][j - 1] + 1:
            ops.append(f"Insert '{word2[j - 1]}' at position {i}")
            j -= 1
        elif i > 0 and dp[i][j] == dp[i - 1][j] + 1:
            ops.append(f"Delete '{word1[i - 1]}' at position {i - 1}")
            i -= 1
        else:
            ops.append(f"Replace '{word1[i - 1]}' with '{word2[j - 1]}' at position {i - 1}")
            i -= 1
            j -= 1

    ops.reverse()
    return dp[m][n], ops
```

### One Edit Distance

```python
def is_one_edit_distance(s: str, t: str) -> bool:
    """
    Check if two strings are exactly one edit apart.
    (Not 0, not 2+, exactly 1)

    Time: O(n)
    Space: O(1)
    """
    m, n = len(s), len(t)

    # Ensure s is the shorter string
    if m > n:
        return is_one_edit_distance(t, s)

    # Length difference > 1: impossible
    if n - m > 1:
        return False

    for i in range(m):
        if s[i] != t[i]:
            if m == n:
                # Replace: rest must match
                return s[i + 1:] == t[i + 1:]
            else:
                # Delete from t: s must match rest of t
                return s[i:] == t[i + 1:]

    # All matched, check if t has one extra char
    return m + 1 == n
```

### Delete Operation for Two Strings

```python
def min_delete_distance(word1: str, word2: str) -> int:
    """
    Minimum deletions to make both strings equal.
    (Only delete allowed, no insert or replace)

    Key insight: Answer = len(word1) + len(word2) - 2 * LCS

    Time: O(m * n)
    Space: O(m * n) -> optimizable to O(min(m, n))
    """
    m, n = len(word1), len(word2)

    # Find LCS length
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    lcs = dp[m][n]
    return m + n - 2 * lcs
```

## Common Patterns

### Pattern 1: Edit Distance with Three Operations

**When to use:** Transform one string to another with insert/delete/replace

**Approach:**
1. 2D DP: dp[i][j] = cost for word1[:i] to word2[:j]
2. Match: copy from dp[i-1][j-1]
3. Mismatch: 1 + min(insert, delete, replace)

**Example problems:** Edit Distance, One Edit Distance

### Pattern 2: Edit Distance Variants

**When to use:** Different operation sets or costs

**Approach:**
1. Modify recurrence based on allowed operations
2. Only delete: reduces to LCS formula
3. Different costs: multiply each by its cost

**Example problems:** Delete Operation, Min ASCII Delete Sum

### Pattern 3: Pattern Matching with Edits

**When to use:** Find pattern in text allowing some edits

**Approach:**
1. Modified DP where starting position can vary
2. Or use edit distance with all substrings

**Example problems:** Fuzzy matching, Approximate string matching

## Interview Tips

### Questions to Ask the Interviewer
- Are all operations (insert, delete, replace) allowed?
- Do all operations have the same cost?
- Do I need the operations themselves or just the count?
- What should I return if strings are already equal?

### Common Mistakes to Avoid
- **Wrong base cases:** dp[i][0] = i (delete all), dp[0][j] = j (insert all)
- **Confusing insert vs delete:** Think from word1's perspective
- **Off-by-one errors:** dp[i][j] uses word1[i-1] and word2[j-1]
- **Forgetting the match case:** No cost when characters match

### Optimization Opportunities
- Space: O(m×n) → O(min(m,n)) using two rows
- For very different length strings, can bound the search
- For similar strings, can use early termination

### What Interviewers Look For
- Clear explanation of three operations
- Correct handling of match vs mismatch
- Ability to trace through example
- Space optimization awareness

## Corner Cases

- **Both empty:** Distance is 0
- **One empty:** Distance is length of non-empty string
- **Equal strings:** Distance is 0
- **Single character strings:** 0, 1, or 2
- **One is substring of other:** Difference in lengths

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Edit Distance | Medium | [LeetCode 72](https://leetcode.com/problems/edit-distance) | Classic |
| One Edit Distance | Medium | [LeetCode 161](https://leetcode.com/problems/one-edit-distance) | O(n) check |
| Delete Operation for Two Strings | Medium | [LeetCode 583](https://leetcode.com/problems/delete-operation-for-two-strings) | Delete only |
| Min ASCII Delete Sum | Medium | [LeetCode 712](https://leetcode.com/problems/minimum-ascii-delete-sum-for-two-strings) | Weighted |
| Distinct Subsequences | Hard | [LeetCode 115](https://leetcode.com/problems/distinct-subsequences) | Count matches |

### Recommended Practice Order
1. Edit Distance - master the classic
2. Delete Operation - understand LCS connection
3. One Edit Distance - O(n) variant
4. Distinct Subsequences - harder counting variant

## Related Topics

- [Longest Common Subsequence](./09-longest-common-subsequence.md) - Related 2D string DP
- [DP on Strings](./19-dp-on-strings.md) - More string problems
- [Palindrome DP](./13-palindrome-dp.md) - Similar recurrence patterns
