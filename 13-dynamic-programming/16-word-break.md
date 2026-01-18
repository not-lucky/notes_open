# Word Break

## Overview

Word Break problems ask whether a string can be segmented into valid dictionary words, or how to segment it optimally. The classic problem checks if a string can be completely broken into dictionary words, while variants ask for all possible segmentations, minimum number of words, or custom scoring functions.

This problem introduces the pattern of trying all possible prefixes and recursively solving the remainder. It's a fundamental example of string partitioning DP, where the decision at each position is "where to make the next cut."

Word Break is an interview favorite because it combines string manipulation with DP, has practical applications (spell checking, search query parsing), and has interesting time complexity analysis that tests understanding of string operations.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Brute Force | O(2^n) | O(n) | Exponential |
| Memoization | O(n² × k) | O(n) | k = max word length |
| Tabulation | O(n² × k) | O(n) | Standard approach |
| Trie + DP | O(n²) | O(n + dict) | Amortized word lookup |

**Analysis:**
- For each position, we try all possible word endings: O(n²)
- Each word check can be O(k) for string comparison
- Using a set for dictionary lookup: O(k) per lookup
- Using a trie: O(length of word being checked) per lookup

## Key Concepts

### The Core Recurrence

```
dp[i] = True if s[0:i] can be segmented into dictionary words

dp[i] = any(dp[j] and s[j:i] in wordDict for all j < i)

In words: s[0:i] is breakable if there exists a valid break point j
where s[0:j] is breakable AND s[j:i] is a dictionary word.
```

### Optimization: Check Only Valid Word Lengths

Instead of trying all j from 0 to i, only try lengths that match words in the dictionary:

```python
# If max word length is k, only check last k positions
for j in range(max(0, i - max_len), i):
    if dp[j] and s[j:i] in word_set:
        dp[i] = True
        break
```

### All Segmentations (Word Break II)

For returning all valid segmentations, use backtracking with memoization:
```python
def wordBreak(s, wordDict):
    memo = {}

    def backtrack(start):
        if start in memo:
            return memo[start]
        if start == len(s):
            return [[]]

        results = []
        for end in range(start + 1, len(s) + 1):
            word = s[start:end]
            if word in wordDict:
                for rest in backtrack(end):
                    results.append([word] + rest)

        memo[start] = results
        return results

    return [' '.join(words) for words in backtrack(0)]
```

## Implementation

### Word Break I (Boolean Check)

```python
def word_break(s: str, word_dict: list[str]) -> bool:
    """
    Check if s can be segmented into dictionary words.

    Time: O(n² × k) where k = average word length
    Space: O(n)
    """
    word_set = set(word_dict)
    max_len = max(len(w) for w in word_dict) if word_dict else 0
    n = len(s)

    # dp[i] = True if s[0:i] can be segmented
    dp = [False] * (n + 1)
    dp[0] = True  # Empty string is valid

    for i in range(1, n + 1):
        # Only check valid word lengths
        for j in range(max(0, i - max_len), i):
            if dp[j] and s[j:i] in word_set:
                dp[i] = True
                break

    return dp[n]


def word_break_memoized(s: str, word_dict: list[str]) -> bool:
    """
    Top-down memoization approach.

    Time: O(n² × k)
    Space: O(n)
    """
    word_set = set(word_dict)
    memo = {}

    def can_break(start: int) -> bool:
        if start == len(s):
            return True

        if start in memo:
            return memo[start]

        for end in range(start + 1, len(s) + 1):
            if s[start:end] in word_set and can_break(end):
                memo[start] = True
                return True

        memo[start] = False
        return False

    return can_break(0)
```

### Word Break II (All Segmentations)

```python
def word_break_ii(s: str, word_dict: list[str]) -> list[str]:
    """
    Return all valid segmentations of s.

    Time: O(2^n) worst case (exponential segmentations possible)
    Space: O(2^n) for storing all results
    """
    word_set = set(word_dict)
    memo = {}

    def backtrack(start: int) -> list[list[str]]:
        if start in memo:
            return memo[start]

        if start == len(s):
            return [[]]  # One valid segmentation (empty)

        results = []
        for end in range(start + 1, len(s) + 1):
            word = s[start:end]
            if word in word_set:
                for rest in backtrack(end):
                    results.append([word] + rest)

        memo[start] = results
        return results

    return [' '.join(words) for words in backtrack(0)]
```

### Word Break with BFS

```python
from collections import deque

def word_break_bfs(s: str, word_dict: list[str]) -> bool:
    """
    BFS approach - often faster for early termination.

    Time: O(n² × k)
    Space: O(n)
    """
    word_set = set(word_dict)
    max_len = max(len(w) for w in word_dict) if word_dict else 0
    n = len(s)

    queue = deque([0])
    visited = set([0])

    while queue:
        start = queue.popleft()

        if start == n:
            return True

        for end in range(start + 1, min(start + max_len + 1, n + 1)):
            if end not in visited and s[start:end] in word_set:
                visited.add(end)
                queue.append(end)

    return False
```

### Minimum Extra Characters

```python
def min_extra_characters(s: str, dictionary: list[str]) -> int:
    """
    Minimum characters NOT covered by dictionary words.

    dp[i] = min extra chars for s[0:i]
    dp[i] = min(dp[j] + (i-j if s[j:i] not in dict else 0))

    Time: O(n² × k)
    Space: O(n)
    """
    n = len(s)
    word_set = set(dictionary)
    max_len = max((len(w) for w in dictionary), default=0)

    # dp[i] = min extra chars for s[0:i]
    dp = [0] * (n + 1)

    for i in range(1, n + 1):
        # Worst case: current char is extra
        dp[i] = dp[i - 1] + 1

        # Try all possible dictionary words ending at i
        for j in range(max(0, i - max_len), i):
            if s[j:i] in word_set:
                dp[i] = min(dp[i], dp[j])

    return dp[n]
```

### Concatenated Words

```python
def find_all_concatenated_words(words: list[str]) -> list[str]:
    """
    Find words that are concatenations of other words in the list.

    Time: O(n × L²) where L = max word length, n = number of words
    Space: O(total characters)
    """
    word_set = set(words)
    result = []

    def can_form(word: str) -> bool:
        if not word:
            return False

        n = len(word)
        dp = [False] * (n + 1)
        dp[0] = True

        for i in range(1, n + 1):
            for j in range(i):
                # s[j:i] must be in dict and not the whole word
                if dp[j] and (j > 0 or i < n) and word[j:i] in word_set:
                    dp[i] = True
                    break

        return dp[n]

    for word in words:
        if can_form(word):
            result.append(word)

    return result
```

### Extra Characters in String

```python
def min_extra_chars(s: str, dictionary: list[str]) -> int:
    """
    LeetCode 2707: Minimum extra characters left over.

    Time: O(n² × k) with set, O(n²) with trie
    Space: O(n)
    """
    word_set = set(dictionary)
    n = len(s)

    # dp[i] = min extra chars for s[i:]
    dp = [0] * (n + 1)

    for i in range(n - 1, -1, -1):
        # Option 1: skip s[i], it's extra
        dp[i] = dp[i + 1] + 1

        # Option 2: use a dictionary word starting at i
        for j in range(i + 1, n + 1):
            if s[i:j] in word_set:
                dp[i] = min(dp[i], dp[j])

    return dp[0]
```

## Common Patterns

### Pattern 1: Boolean Word Break

**When to use:** Check if string can be fully segmented

**Approach:**
1. dp[i] = can s[0:i] be segmented?
2. Try all valid word endings
3. Short-circuit on first valid segmentation

**Example problems:** Word Break I

### Pattern 2: All Segmentations

**When to use:** Find all possible ways to segment

**Approach:**
1. Backtracking with memoization
2. Each position returns list of possible segmentations
3. Build results by concatenating

**Example problems:** Word Break II

### Pattern 3: Optimal Segmentation

**When to use:** Minimize/maximize some metric

**Approach:**
1. dp[i] = optimal value for s[0:i]
2. Try all words, compute metric for each
3. Keep the optimal one

**Example problems:** Min Extra Characters, Max Words Score

## Interview Tips

### Questions to Ask the Interviewer
- Can dictionary words overlap in the input?
- Can we use the same dictionary word multiple times?
- Are there duplicate words in the dictionary?
- What if the dictionary is empty?

### Common Mistakes to Avoid
- **O(n³) complexity:** String comparison inside loop adds O(k), not O(n)
- **Not using word length optimization:** Check only valid lengths
- **Missing base case:** dp[0] = True (empty string is valid)
- **Word Break II memory:** May need to first check if breakable

### Optimization Opportunities
- Use max word length to limit inner loop
- Use Trie for faster word lookups
- For Word Break II, first run Word Break I to check feasibility
- BFS can find solution faster with early termination

### What Interviewers Look For
- Clean state definition
- Correct handling of string indices
- Time complexity analysis
- Awareness of Word Break II pitfalls

## Corner Cases

- **Empty string:** Typically return True (nothing to segment)
- **Empty dictionary:** Return False unless s is empty
- **Single character s:** Check if it's in dictionary
- **Word longer than s:** Skip it in checks
- **Duplicate words in dict:** Use set to deduplicate

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Word Break | Medium | [LeetCode 139](https://leetcode.com/problems/word-break) | Classic boolean |
| Word Break II | Hard | [LeetCode 140](https://leetcode.com/problems/word-break-ii) | All segmentations |
| Extra Characters in String | Medium | [LeetCode 2707](https://leetcode.com/problems/extra-characters-in-a-string) | Optimization |
| Concatenated Words | Hard | [LeetCode 472](https://leetcode.com/problems/concatenated-words) | Multi-word check |
| Word Pattern II | Hard | [LeetCode 291](https://leetcode.com/problems/word-pattern-ii) | Pattern matching |

### Recommended Practice Order
1. Word Break I - master basic pattern
2. Extra Characters - optimization variant
3. Word Break II - backtracking extension
4. Concatenated Words - applying to multiple strings

## Related Topics

- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
- [Partition Problems](./17-partition-problems.md) - Related partitioning patterns
- [DP on Strings](./19-dp-on-strings.md) - More string DP problems
