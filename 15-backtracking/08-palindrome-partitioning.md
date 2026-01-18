# Palindrome Partitioning

## Overview

Palindrome Partitioning asks to divide a string into substrings where every substring is a palindrome. For example, "aab" can be partitioned as ["a", "a", "b"] or ["aa", "b"]. The problem typically asks for all possible such partitions.

This problem combines backtracking with string manipulation, demonstrating how to partition a sequence and validate each partition. It's a classic example of the "try all cuts" pattern where at each position you try all possible split points.

Palindrome Partitioning is popular in interviews because it tests understanding of both backtracking and palindrome checking. It also opens discussions about optimization through memoization and dynamic programming preprocessing.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Generate All | O(n × 2^n) | O(n × 2^n) | O(n × 2^n) | O(n) |
| With DP Preprocessing | O(n × 2^n) | O(n × 2^n) | O(n × 2^n) | O(n²) |
| Minimum Cuts (DP) | O(n²) | O(n²) | O(n²) | O(n²) |

**Analysis:**
- Worst case: string like "aaa..." has 2^(n-1) partition points, each checked
- Copying each partition takes O(n), giving O(n × 2^n)
- Palindrome check is O(n) naive, O(1) with preprocessing
- Stack depth is O(n)

## Key Concepts

### Partition Points

For a string of length n, there are n-1 potential cut points:
```
a | a | b
  ^   ^
  cut points
```

At each point, we decide: cut here or extend the current substring.

### Palindrome Check

A string is a palindrome if it reads the same forwards and backwards:
```python
def is_palindrome(s: str, left: int, right: int) -> bool:
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
```

### DP Preprocessing

Precompute `dp[i][j]` = True if s[i:j+1] is palindrome:
```
dp[i][j] = (s[i] == s[j]) and (j - i < 2 or dp[i+1][j-1])
```

## Implementation

```python
def partition(s: str) -> list[list[str]]:
    """
    Find all palindrome partitions of a string.

    Args:
        s: Input string

    Returns:
        List of all valid palindrome partitions

    Example:
        >>> partition("aab")
        [['a', 'a', 'b'], ['aa', 'b']]
    """
    result = []
    n = len(s)

    def is_palindrome(left: int, right: int) -> bool:
        while left < right:
            if s[left] != s[right]:
                return False
            left += 1
            right -= 1
        return True

    def backtrack(start: int, path: list):
        if start == n:
            result.append(path[:])
            return

        for end in range(start, n):
            # Try substring s[start:end+1]
            if is_palindrome(start, end):
                path.append(s[start:end + 1])
                backtrack(end + 1, path)
                path.pop()

    backtrack(0, [])
    return result


def partition_optimized(s: str) -> list[list[str]]:
    """
    Palindrome partition with DP preprocessing for O(1) palindrome check.

    Args:
        s: Input string

    Returns:
        List of all valid palindrome partitions
    """
    n = len(s)
    result = []

    # Precompute palindrome table
    dp = [[False] * n for _ in range(n)]

    for i in range(n - 1, -1, -1):
        for j in range(i, n):
            if s[i] == s[j] and (j - i < 2 or dp[i + 1][j - 1]):
                dp[i][j] = True

    def backtrack(start: int, path: list):
        if start == n:
            result.append(path[:])
            return

        for end in range(start, n):
            if dp[start][end]:  # O(1) check
                path.append(s[start:end + 1])
                backtrack(end + 1, path)
                path.pop()

    backtrack(0, [])
    return result
```

### Variations

```python
def min_cut(s: str) -> int:
    """
    Find minimum cuts needed to partition into palindromes.

    Args:
        s: Input string

    Returns:
        Minimum number of cuts

    Example:
        >>> min_cut("aab")
        1  # "aa" | "b"
    """
    n = len(s)

    # is_palindrome[i][j] = True if s[i:j+1] is palindrome
    is_pal = [[False] * n for _ in range(n)]
    for i in range(n - 1, -1, -1):
        for j in range(i, n):
            if s[i] == s[j] and (j - i < 2 or is_pal[i + 1][j - 1]):
                is_pal[i][j] = True

    # cuts[i] = min cuts for s[0:i+1]
    cuts = [0] * n

    for i in range(n):
        if is_pal[0][i]:
            cuts[i] = 0  # Entire prefix is palindrome
        else:
            cuts[i] = cuts[i - 1] + 1  # Worst case: cut before s[i]
            for j in range(1, i):
                if is_pal[j][i]:
                    cuts[i] = min(cuts[i], cuts[j - 1] + 1)

    return cuts[n - 1]


def partition_count(s: str) -> int:
    """
    Count number of palindrome partitions.

    Uses memoization instead of generating all partitions.

    Args:
        s: Input string

    Returns:
        Number of valid partitions
    """
    n = len(s)

    # Precompute palindromes
    is_pal = [[False] * n for _ in range(n)]
    for i in range(n - 1, -1, -1):
        for j in range(i, n):
            if s[i] == s[j] and (j - i < 2 or is_pal[i + 1][j - 1]):
                is_pal[i][j] = True

    # dp[i] = number of ways to partition s[i:]
    dp = [0] * (n + 1)
    dp[n] = 1  # Empty suffix: one way (empty partition)

    for i in range(n - 1, -1, -1):
        for j in range(i, n):
            if is_pal[i][j]:
                dp[i] += dp[j + 1]

    return dp[0]


def check_partition_possible(s: str, k: int) -> bool:
    """
    Check if string can be partitioned into exactly k palindromes.

    Args:
        s: Input string
        k: Required number of partitions

    Returns:
        True if k-partition exists
    """
    n = len(s)

    # Precompute palindromes
    is_pal = [[False] * n for _ in range(n)]
    for i in range(n - 1, -1, -1):
        for j in range(i, n):
            if s[i] == s[j] and (j - i < 2 or is_pal[i + 1][j - 1]):
                is_pal[i][j] = True

    # dp[i][j] = True if s[0:i] can be partitioned into j palindromes
    dp = [[False] * (k + 1) for _ in range(n + 1)]
    dp[0][0] = True

    for i in range(1, n + 1):
        for j in range(1, min(i, k) + 1):
            for m in range(j - 1, i):
                if dp[m][j - 1] and is_pal[m][i - 1]:
                    dp[i][j] = True
                    break

    return dp[n][k]
```

## Common Patterns

### Pattern 1: Generate All Partitions
**When to use:** Need all valid partitioning ways

**Approach:**
1. Try all possible end positions for current substring
2. Validate substring (is palindrome)
3. If valid, recurse on remainder
4. Backtrack and try longer substring

**Example problems:** Palindrome Partitioning, Word Break II

### Pattern 2: Minimum Cuts (DP)
**When to use:** Find optimal partition, not all partitions

**Approach:**
1. Precompute palindrome table
2. DP: cuts[i] = min cuts for prefix
3. For each position, try all valid palindrome suffixes

**Example problems:** Palindrome Partitioning II, Minimum Cost Tree

### Pattern 3: Count Partitions (DP)
**When to use:** Count valid partitions without enumeration

**Approach:**
1. dp[i] = number of ways to partition suffix s[i:]
2. Sum dp[j+1] for all valid palindromes s[i:j+1]
3. Build bottom-up from end

**Example problems:** Count partitions, Word Break counting

### Pattern 4: K-Partitioning
**When to use:** Partition into exactly k parts

**Approach:**
1. 2D DP: dp[i][j] = can partition s[0:i] into j palindromes
2. Transition: try all palindrome endings
3. Answer is dp[n][k]

**Example problems:** Palindrome Partitioning III, Split array problems

## Interview Tips

### Questions to Ask the Interviewer
- Need all partitions or just count/minimum?
- Is the empty string a valid input?
- Are there constraints on partition sizes?
- Should result be in any particular order?

### Common Mistakes to Avoid
- **Substring indices off-by-one**: Be careful with inclusive/exclusive bounds
- **Not considering single characters**: They're always palindromes
- **Inefficient palindrome check**: Use DP preprocessing
- **Forgetting to copy path**: Must copy list before adding to result

### Optimization Opportunities
- DP preprocessing for O(1) palindrome checks
- For min cuts, avoid generating all partitions
- Use memoization for counting
- Early termination if only checking existence

### What Interviewers Look For
- **Correct backtracking**: Clean try-all-cuts implementation
- **Palindrome logic**: Efficient checking method
- **Optimization awareness**: Know when to use DP
- **Complexity analysis**: Understand exponential nature

## Corner Cases

- **Empty string:** Return [[]] or [] depending on interpretation
- **Single character:** Return [[char]] (always palindrome)
- **All same characters:** Many partitions (2^(n-1))
- **No palindromic substrings except single chars:** Still valid partitions
- **Very long string:** May time out without optimization

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Palindrome Partitioning | Medium | [LeetCode 131](https://leetcode.com/problems/palindrome-partitioning) | Generate all |
| Palindrome Partitioning II | Hard | [LeetCode 132](https://leetcode.com/problems/palindrome-partitioning-ii) | Minimum cuts |
| Palindrome Partitioning III | Hard | [LeetCode 1278](https://leetcode.com/problems/palindrome-partitioning-iii) | K partitions with changes |
| Word Break | Medium | [LeetCode 139](https://leetcode.com/problems/word-break) | Similar partition pattern |
| Word Break II | Hard | [LeetCode 140](https://leetcode.com/problems/word-break-ii) | Generate all sentences |

### Recommended Practice Order
1. Start with Palindrome Partitioning for backtracking
2. Solve Palindrome Partitioning II for DP optimization
3. Try Word Break for similar partition-and-validate pattern

## Related Topics

- [Backtracking Introduction](./01-backtracking-intro.md) - Core concepts
- [Subsets](./04-subsets.md) - Similar enumeration pattern
- [Dynamic Programming](../13-dynamic-programming/README.md) - Optimization approach
- [Strings](../03-strings/README.md) - Palindrome fundamentals
