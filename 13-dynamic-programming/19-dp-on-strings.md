# DP on Strings

## Overview

DP on Strings encompasses problems involving string matching, transformation, and pattern analysis beyond the basic LCS and Edit Distance. This includes problems like distinct subsequences (counting how many ways to form one string from another), interleaving strings, wildcard matching, and regular expression matching.

These problems typically involve 2D DP where dp[i][j] represents some property of prefixes of two strings. The key insight is that string positions form natural subproblem boundaries, and each position can be processed based on character matches and mismatches.

String DP problems are interview favorites at top companies because they test careful thinking about string manipulation, often have tricky edge cases, and can range from medium to hard difficulty based on the matching rules.

## Time and Space Complexity

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Distinct Subsequences | O(n × m) | O(n × m) or O(m) | Count subsequences |
| Interleaving String | O(n × m) | O(n × m) or O(m) | String merging |
| Wildcard Matching | O(n × m) | O(n × m) or O(m) | Pattern with * and ? |
| Regular Expression | O(n × m) | O(n × m) or O(m) | Pattern with * and . |

**Analysis:**
- Most string DP is O(n × m) time for two strings of length n and m
- Space can usually be optimized to O(min(n, m)) using rolling arrays
- Pattern matching may have additional complexity from * handling

## Key Concepts

### Two-String DP Pattern

Most string DP follows this structure:
```
dp[i][j] = property for s[:i] and t[:j]

Common transitions:
- Characters match: Use dp[i-1][j-1] somehow
- Characters differ: Combine dp[i-1][j] and dp[i][j-1]
- Pattern has special char: Special handling
```

### Counting vs Boolean

- **Boolean:** Can we achieve the goal? (dp[i][j] = True/False)
- **Counting:** How many ways? (dp[i][j] = count)

Same structure, different aggregation:
- Boolean: use `or`, `and`
- Counting: use `+`, sum

### Pattern Matching Special Characters

Common special characters:
- `.` : Matches any single character
- `*` : Matches zero or more of preceding element (regex) OR any sequence (wildcard)
- `?` : Matches any single character (wildcard)

## Implementation

### Distinct Subsequences

```python
def num_distinct(s: str, t: str) -> int:
    """
    Count distinct subsequences of s that equal t.

    dp[i][j] = ways to form t[:j] from s[:i]

    If s[i-1] == t[j-1]:
        dp[i][j] = dp[i-1][j-1] + dp[i-1][j]
        (use s[i-1] to match t[j-1], or skip s[i-1])
    Else:
        dp[i][j] = dp[i-1][j]
        (must skip s[i-1])

    Time: O(n × m)
    Space: O(m)
    """
    n, m = len(s), len(t)

    # dp[j] = ways to form t[:j]
    dp = [0] * (m + 1)
    dp[0] = 1  # One way to form empty string

    for i in range(1, n + 1):
        # Iterate backwards to use old values
        for j in range(min(i, m), 0, -1):
            if s[i - 1] == t[j - 1]:
                dp[j] += dp[j - 1]

    return dp[m]


def num_distinct_2d(s: str, t: str) -> int:
    """
    2D DP version (clearer).

    Time: O(n × m)
    Space: O(n × m)
    """
    n, m = len(s), len(t)
    dp = [[0] * (m + 1) for _ in range(n + 1)]

    # Empty t can be formed from any prefix of s (one way)
    for i in range(n + 1):
        dp[i][0] = 1

    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if s[i - 1] == t[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + dp[i - 1][j]
            else:
                dp[i][j] = dp[i - 1][j]

    return dp[n][m]
```

### Interleaving String

```python
def is_interleave(s1: str, s2: str, s3: str) -> bool:
    """
    Check if s3 is interleaving of s1 and s2.
    s3 is formed by interleaving s1 and s2, preserving order.

    dp[i][j] = can s1[:i] and s2[:j] form s3[:i+j]?

    Time: O(n × m)
    Space: O(m)
    """
    n, m = len(s1), len(s2)

    if n + m != len(s3):
        return False

    # dp[j] = can form s3[:i+j] using s1[:i] and s2[:j]
    dp = [False] * (m + 1)
    dp[0] = True

    # Initialize first row (only using s2)
    for j in range(1, m + 1):
        dp[j] = dp[j - 1] and s2[j - 1] == s3[j - 1]

    for i in range(1, n + 1):
        # First column (only using s1)
        dp[0] = dp[0] and s1[i - 1] == s3[i - 1]

        for j in range(1, m + 1):
            k = i + j - 1  # Current position in s3

            # Can come from s1 or s2
            from_s1 = dp[j] and s1[i - 1] == s3[k]
            from_s2 = dp[j - 1] and s2[j - 1] == s3[k]

            dp[j] = from_s1 or from_s2

    return dp[m]
```

### Wildcard Matching

```python
def is_match_wildcard(s: str, p: str) -> bool:
    """
    Wildcard pattern matching.
    '?' matches any single character.
    '*' matches any sequence (including empty).

    dp[i][j] = does s[:i] match p[:j]?

    Time: O(n × m)
    Space: O(m)
    """
    n, m = len(s), len(p)

    # dp[j] = does s[:i] match p[:j]
    dp = [False] * (m + 1)
    dp[0] = True

    # Pattern starting with * can match empty string
    for j in range(1, m + 1):
        if p[j - 1] == '*':
            dp[j] = dp[j - 1]
        else:
            break

    for i in range(1, n + 1):
        new_dp = [False] * (m + 1)

        for j in range(1, m + 1):
            if p[j - 1] == '*':
                # * matches empty (dp[j-1]) or one more char (dp[j])
                new_dp[j] = new_dp[j - 1] or dp[j]
            elif p[j - 1] == '?' or s[i - 1] == p[j - 1]:
                # Match single character
                new_dp[j] = dp[j - 1]

        dp = new_dp

    return dp[m]
```

### Regular Expression Matching

```python
def is_match_regex(s: str, p: str) -> bool:
    """
    Regular expression matching.
    '.' matches any single character.
    '*' matches zero or more of the PRECEDING element.

    dp[i][j] = does s[:i] match p[:j]?

    Time: O(n × m)
    Space: O(n × m)
    """
    n, m = len(s), len(p)

    # dp[i][j] = s[:i] matches p[:j]
    dp = [[False] * (m + 1) for _ in range(n + 1)]
    dp[0][0] = True

    # Patterns like a*, a*b*, a*b*c* can match empty string
    for j in range(2, m + 1):
        if p[j - 1] == '*':
            dp[0][j] = dp[0][j - 2]

    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if p[j - 1] == '*':
                # * means zero occurrences of p[j-2]
                dp[i][j] = dp[i][j - 2]

                # Or one or more occurrences
                if p[j - 2] == '.' or p[j - 2] == s[i - 1]:
                    dp[i][j] = dp[i][j] or dp[i - 1][j]

            elif p[j - 1] == '.' or p[j - 1] == s[i - 1]:
                dp[i][j] = dp[i - 1][j - 1]

    return dp[n][m]
```

### Longest Palindromic Subsequence (via LCS)

```python
def longest_palindrome_subseq(s: str) -> int:
    """
    LPS = LCS(s, reverse(s))

    Time: O(n²)
    Space: O(n)
    """
    n = len(s)
    rev = s[::-1]

    # LCS of s and reverse(s)
    dp = [0] * (n + 1)

    for i in range(1, n + 1):
        prev = 0
        for j in range(1, n + 1):
            temp = dp[j]
            if s[i - 1] == rev[j - 1]:
                dp[j] = prev + 1
            else:
                dp[j] = max(dp[j], dp[j - 1])
            prev = temp

    return dp[n]
```

### Delete Operation for Two Strings

```python
def min_distance(word1: str, word2: str) -> int:
    """
    Min deletions from both strings to make them equal.
    Answer = len(word1) + len(word2) - 2 * LCS

    Time: O(n × m)
    Space: O(m)
    """
    n, m = len(word1), len(word2)

    # Find LCS
    dp = [0] * (m + 1)

    for i in range(1, n + 1):
        prev = 0
        for j in range(1, m + 1):
            temp = dp[j]
            if word1[i - 1] == word2[j - 1]:
                dp[j] = prev + 1
            else:
                dp[j] = max(dp[j], dp[j - 1])
            prev = temp

    lcs = dp[m]
    return n + m - 2 * lcs
```

## Common Patterns

### Pattern 1: Count Subsequences

**When to use:** "How many ways to form B from A?"

**Approach:**
1. dp[i][j] = ways to form t[:j] from s[:i]
2. Match: add dp[i-1][j-1] (use char) + dp[i-1][j] (skip)
3. No match: dp[i-1][j] (skip s[i])

**Example problems:** Distinct Subsequences

### Pattern 2: Interleaving Check

**When to use:** "Can C be formed by interleaving A and B?"

**Approach:**
1. dp[i][j] = can form c[:i+j] from a[:i] and b[:j]?
2. Check if next char in c matches next in a or b
3. Transitions come from using a or b

**Example problems:** Interleaving String

### Pattern 3: Pattern Matching

**When to use:** Matching with special characters (*, ?, .)

**Approach:**
1. dp[i][j] = does s[:i] match p[:j]?
2. Handle each special character specially
3. * is tricky: match zero or more

**Example problems:** Wildcard Matching, Regex Matching

## Interview Tips

### Questions to Ask the Interviewer
- What characters are in the pattern? What do they match?
- Can patterns be empty?
- Case sensitive?
- Return boolean, count, or actual matches?

### Common Mistakes to Avoid
- **Regex * vs Wildcard *:** Regex * modifies preceding char, wildcard * is standalone
- **Empty pattern handling:** Need correct base cases
- **Off-by-one errors:** dp indices vs string indices
- **Backward iteration for space optimization:** Be careful with dependencies

### Optimization Opportunities
- Space: O(n×m) → O(m) with rolling array
- For pattern matching: precompute valid * positions
- Early termination if mismatch is definite

### What Interviewers Look For
- Clear understanding of the matching rules
- Correct handling of special characters
- Proper base case initialization
- Space optimization awareness

## Corner Cases

- **Empty strings:** Handle both/either empty
- **Pattern all *:** Matches everything (wildcard) or depends on preceding (regex)
- **Consecutive * in regex:** a** is valid, means a followed by zero+ empty
- **String equals pattern:** Should match (unless pattern has *)
- **Long patterns:** May need optimization

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Distinct Subsequences | Hard | [LeetCode 115](https://leetcode.com/problems/distinct-subsequences) | Count |
| Interleaving String | Medium | [LeetCode 97](https://leetcode.com/problems/interleaving-string) | Boolean |
| Wildcard Matching | Hard | [LeetCode 44](https://leetcode.com/problems/wildcard-matching) | * and ? |
| Regular Expression Matching | Hard | [LeetCode 10](https://leetcode.com/problems/regular-expression-matching) | * and . |
| Scramble String | Hard | [LeetCode 87](https://leetcode.com/problems/scramble-string) | Recursive split |

### Recommended Practice Order
1. Distinct Subsequences - counting pattern
2. Interleaving String - merging pattern
3. Wildcard Matching - simpler pattern matching
4. Regular Expression Matching - harder pattern matching

## Related Topics

- [Longest Common Subsequence](./09-longest-common-subsequence.md) - Foundational string DP
- [Edit Distance](./11-edit-distance.md) - String transformation
- [Palindrome DP](./13-palindrome-dp.md) - String palindrome patterns
