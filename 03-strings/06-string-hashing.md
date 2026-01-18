# String Hashing

## Overview

String hashing is a technique that converts strings into numeric values (hash codes) that can be compared quickly. The key insight is that if two strings have different hashes, they are definitely different; if they have the same hash, they are probably the same (with a small collision probability). This enables average O(1) string comparison and powers the Rabin-Karp pattern matching algorithm.

The most important application is rolling hash, where we can update the hash as we slide a window across the string in O(1) time. This transforms the naive O(n×m) pattern matching into O(n+m) average case. Understanding polynomial hashing and its properties is essential for advanced string algorithms.

String hashing problems appear in interviews at top tech companies, especially for substring-related problems. While you may not need to implement Rabin-Karp from scratch, understanding the concept helps you recognize when hashing can optimize your solution.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Compute hash | O(n) | O(n) | O(n) | O(1) |
| Rolling hash update | O(1) | O(1) | O(1) | O(1) |
| Rabin-Karp search | O(n+m) | O(n+m) | O(n×m) | O(1) |
| Hash comparison | O(1) | O(1) | O(n)* | O(1) |

*Worst case when verifying on hash collision

**Analysis:**
- Rolling hash update is O(1) by removing first char and adding new char
- Worst case Rabin-Karp occurs with many hash collisions
- Using large prime modulus reduces collision probability
- Double hashing further reduces false positives

## Key Concepts

### Polynomial Hashing

The standard approach using polynomial rolling hash:

```python
def polynomial_hash(s: str, base: int = 31, mod: int = 10**9 + 7) -> int:
    """
    Compute polynomial hash of string.

    hash = s[0]*base^(n-1) + s[1]*base^(n-2) + ... + s[n-1]*base^0

    Args:
        s: Input string
        base: Base for polynomial (typically prime > alphabet size)
        mod: Modulus to prevent overflow

    Returns:
        Hash value of string
    """
    hash_value = 0
    for char in s:
        hash_value = (hash_value * base + ord(char)) % mod
    return hash_value


# Properties:
# 1. Same string → same hash
# 2. Different strings → usually different hash (some collisions possible)
# 3. Can compute incrementally (rolling)

# Example:
# "abc" with base=31, mod=10^9+7
# hash = ord('a')*31^2 + ord('b')*31^1 + ord('c')*31^0
#      = 97*961 + 98*31 + 99*1 = 93217 + 3038 + 99 = 96354
```

### Rolling Hash

Update hash in O(1) when sliding window:

```python
class RollingHash:
    """
    Rolling hash for fixed-size window.
    Efficiently update hash as window slides.
    """

    def __init__(self, s: str, window_size: int,
                 base: int = 31, mod: int = 10**9 + 7):
        self.s = s
        self.window_size = window_size
        self.base = base
        self.mod = mod

        # Precompute base^(window_size-1) for removing leftmost char
        self.base_power = pow(base, window_size - 1, mod)

        # Compute initial hash for first window
        self.current_hash = 0
        for i in range(window_size):
            self.current_hash = (
                self.current_hash * base + ord(s[i])
            ) % mod

        self.left = 0  # Current window start

    def get_hash(self) -> int:
        """Get current window hash."""
        return self.current_hash

    def slide(self) -> int:
        """
        Slide window right by 1 and return new hash.
        Returns -1 if cannot slide further.
        """
        if self.left + self.window_size >= len(self.s):
            return -1

        # Remove leftmost character
        old_char = ord(self.s[self.left])
        # Add new character
        new_char = ord(self.s[self.left + self.window_size])

        # Update hash: remove old * base^(w-1), shift left, add new
        self.current_hash = (
            (self.current_hash - old_char * self.base_power) * self.base
            + new_char
        ) % self.mod

        self.left += 1
        return self.current_hash
```

### Handling Collisions

Multiple strategies to reduce false positives:

```python
def double_hash(s: str) -> tuple:
    """
    Use two different hash functions to reduce collision probability.
    Probability of collision = 1/(mod1 * mod2) ≈ 10^-18
    """
    mod1, mod2 = 10**9 + 7, 10**9 + 9
    base1, base2 = 31, 37

    hash1 = hash2 = 0
    for char in s:
        hash1 = (hash1 * base1 + ord(char)) % mod1
        hash2 = (hash2 * base2 + ord(char)) % mod2

    return (hash1, hash2)


def verify_match(text: str, pos: int, pattern: str) -> bool:
    """
    Verify actual match after hash match.
    Necessary to handle hash collisions correctly.
    """
    for i, char in enumerate(pattern):
        if text[pos + i] != char:
            return False
    return True
```

### Prefix Hashes for Substring Queries

Precompute hashes for O(1) substring hash queries:

```python
class SubstringHash:
    """
    Precompute prefix hashes for O(1) substring hash queries.
    """

    def __init__(self, s: str, base: int = 31, mod: int = 10**9 + 7):
        self.s = s
        self.base = base
        self.mod = mod
        n = len(s)

        # prefix_hash[i] = hash of s[0:i]
        self.prefix_hash = [0] * (n + 1)
        # powers[i] = base^i
        self.powers = [1] * (n + 1)

        for i in range(n):
            self.prefix_hash[i + 1] = (
                self.prefix_hash[i] * base + ord(s[i])
            ) % mod
            self.powers[i + 1] = (self.powers[i] * base) % mod

    def get_hash(self, left: int, right: int) -> int:
        """
        Get hash of substring s[left:right] in O(1).
        """
        # hash(s[left:right]) = prefix_hash[right] - prefix_hash[left] * base^(right-left)
        length = right - left
        result = (
            self.prefix_hash[right]
            - self.prefix_hash[left] * self.powers[length]
        ) % self.mod
        return result

    def equals(self, l1: int, r1: int, l2: int, r2: int) -> bool:
        """
        Check if s[l1:r1] == s[l2:r2] using hash comparison.
        """
        if r1 - l1 != r2 - l2:
            return False
        return self.get_hash(l1, r1) == self.get_hash(l2, r2)
```

## Implementation

```python
def rabin_karp(text: str, pattern: str) -> list:
    """
    Find all occurrences of pattern in text using Rabin-Karp.

    Args:
        text: String to search in
        pattern: Pattern to find

    Returns:
        List of starting indices where pattern occurs

    Example:
        >>> rabin_karp("abcabc", "abc")
        [0, 3]
    """
    if not pattern or len(pattern) > len(text):
        return []

    base = 31
    mod = 10**9 + 7
    n, m = len(text), len(pattern)

    # Compute pattern hash
    pattern_hash = 0
    for char in pattern:
        pattern_hash = (pattern_hash * base + ord(char)) % mod

    # Compute base^(m-1)
    base_power = pow(base, m - 1, mod)

    # Compute first window hash
    window_hash = 0
    for i in range(m):
        window_hash = (window_hash * base + ord(text[i])) % mod

    result = []

    # Check first window
    if window_hash == pattern_hash:
        if text[:m] == pattern:  # Verify to avoid false positive
            result.append(0)

    # Slide window
    for i in range(m, n):
        # Remove leftmost, add new
        old_char = ord(text[i - m])
        new_char = ord(text[i])

        window_hash = (
            (window_hash - old_char * base_power) * base + new_char
        ) % mod

        # Check for match
        if window_hash == pattern_hash:
            start = i - m + 1
            if text[start:start + m] == pattern:  # Verify
                result.append(start)

    return result


def count_distinct_substrings(s: str) -> int:
    """
    Count distinct substrings using hashing.

    Args:
        s: Input string

    Returns:
        Number of distinct substrings

    Example:
        >>> count_distinct_substrings("abc")
        6  # "", "a", "b", "c", "ab", "bc", "abc" minus ""
    """
    n = len(s)
    base = 31
    mod = 10**9 + 7

    seen = set()

    # For each starting position
    for i in range(n):
        hash_val = 0
        # For each ending position
        for j in range(i, n):
            hash_val = (hash_val * base + ord(s[j])) % mod
            seen.add((hash_val, j - i + 1))  # Include length to reduce collisions

    return len(seen)


def longest_duplicate_substring(s: str) -> str:
    """
    Find longest substring that appears at least twice.
    Uses binary search + rolling hash.

    Args:
        s: Input string

    Returns:
        Longest duplicate substring (empty if none)
    """
    n = len(s)
    base = 26
    mod = 2**63 - 1

    def search(length: int) -> int:
        """
        Check if there's a duplicate substring of given length.
        Returns starting index if found, -1 otherwise.
        """
        if length == 0:
            return 0

        # Compute hash of first window
        h = 0
        for i in range(length):
            h = (h * base + ord(s[i]) - ord('a')) % mod

        seen = {h: [0]}
        base_power = pow(base, length, mod)

        for i in range(1, n - length + 1):
            # Rolling hash
            h = (h * base - (ord(s[i - 1]) - ord('a')) * base_power
                 + ord(s[i + length - 1]) - ord('a')) % mod

            if h in seen:
                # Verify matches
                substring = s[i:i + length]
                for prev_idx in seen[h]:
                    if s[prev_idx:prev_idx + length] == substring:
                        return i
                seen[h].append(i)
            else:
                seen[h] = [i]

        return -1

    # Binary search on length
    left, right = 0, n - 1
    result_idx = -1

    while left <= right:
        mid = (left + right) // 2
        idx = search(mid)
        if idx != -1:
            result_idx = idx
            left = mid + 1
        else:
            right = mid - 1

    if result_idx == -1:
        return ""

    # Find actual length
    length = left - 1
    return s[result_idx:result_idx + length]
```

## Common Patterns

### Pattern 1: Rabin-Karp for Multiple Pattern Search

**When to use:** Searching for multiple patterns of same length

**Approach:**
1. Compute hash of all patterns
2. Store in set
3. Slide window and check hash membership

```python
def search_multiple_patterns(text: str, patterns: list) -> dict:
    """Find all occurrences of multiple same-length patterns."""
    if not patterns:
        return {}

    m = len(patterns[0])
    base, mod = 31, 10**9 + 7

    # Hash all patterns
    pattern_hashes = {}
    for p in patterns:
        h = 0
        for c in p:
            h = (h * base + ord(c)) % mod
        pattern_hashes[h] = pattern_hashes.get(h, []) + [p]

    # Find matches
    result = {p: [] for p in patterns}
    base_power = pow(base, m - 1, mod)

    window_hash = 0
    for i, c in enumerate(text):
        if i >= m:
            window_hash = (window_hash - ord(text[i - m]) * base_power) % mod
        window_hash = (window_hash * base + ord(c)) % mod

        if i >= m - 1 and window_hash in pattern_hashes:
            start = i - m + 1
            substring = text[start:i + 1]
            if substring in result:
                result[substring].append(start)

    return result
```

### Pattern 2: Binary Search + Hash for Longest Match

**When to use:** Finding longest substring with some property

**Approach:**
1. Binary search on length
2. Use hashing to check existence
3. Verify actual matches

```python
def longest_common_substring(s1: str, s2: str) -> str:
    """Find longest common substring using binary search + hashing."""
    def has_common(length: int) -> str:
        base, mod = 31, 10**9 + 7
        base_power = pow(base, length, mod)

        # Hash all substrings of s1
        h = 0
        for i in range(length):
            h = (h * base + ord(s1[i])) % mod

        s1_hashes = {h: 0}

        for i in range(length, len(s1)):
            h = ((h - ord(s1[i - length]) * base_power) * base
                 + ord(s1[i])) % mod
            s1_hashes[h] = i - length + 1

        # Check s2 substrings
        h = 0
        for i in range(length):
            h = (h * base + ord(s2[i])) % mod

        if h in s1_hashes:
            if s1[s1_hashes[h]:s1_hashes[h] + length] == s2[:length]:
                return s2[:length]

        for i in range(length, len(s2)):
            h = ((h - ord(s2[i - length]) * base_power) * base
                 + ord(s2[i])) % mod
            if h in s1_hashes:
                substring = s2[i - length + 1:i + 1]
                if s1[s1_hashes[h]:s1_hashes[h] + length] == substring:
                    return substring

        return ""

    left, right = 0, min(len(s1), len(s2))
    result = ""

    while left <= right:
        mid = (left + right) // 2
        common = has_common(mid)
        if common:
            result = common
            left = mid + 1
        else:
            right = mid - 1

    return result
```

### Pattern 3: Substring Hash for Quick Comparison

**When to use:** Many substring comparisons needed

**Approach:**
1. Precompute prefix hashes
2. Query substring hash in O(1)
3. Compare hashes instead of strings

```python
def count_matching_substrings(s: str, positions: list, length: int) -> int:
    """Count how many substrings at given positions match."""
    hasher = SubstringHash(s)
    reference_hash = hasher.get_hash(positions[0], positions[0] + length)
    return sum(1 for pos in positions
               if hasher.get_hash(pos, pos + length) == reference_hash)
```

## Interview Tips

### Questions to Ask the Interviewer

- "Is there a constraint on string length that affects algorithm choice?"
- "Are we looking for exact match or approximate?"
- "Should I handle hash collisions with verification?"
- "Is it acceptable to use Python's built-in hashing?"

### Common Mistakes to Avoid

- **Forgetting modulo:** Causes overflow in other languages, needed for consistency
- **Wrong base power calculation:** Off-by-one errors common
- **Not verifying matches:** Hash collisions cause false positives
- **Negative modulo:** Python handles this, but be careful in logic
- **Not handling empty pattern:** Edge case to check first

### Optimization Opportunities

- Use double hashing to reduce collision verification
- Precompute powers if doing many queries
- Choose base > alphabet size (typically 31 or 37)
- Use Mersenne prime for faster modulo

### What Interviewers Look For

- Understanding of hash collision concept
- Correct rolling hash update formula
- Clean separation of hashing and verification
- Knowledge of when hashing helps

## Corner Cases

- **Empty pattern:** Return 0 or appropriate value
- **Pattern longer than text:** Return empty result
- **Single character:** Works but trivial
- **All same characters:** High collision risk
- **Very long strings:** Verify modulo arithmetic
- **Hash collision:** Must verify actual match

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Find the Index of the First Occurrence | Easy | [LeetCode 28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string) | Can use Rabin-Karp |
| Repeated DNA Sequences | Medium | [LeetCode 187](https://leetcode.com/problems/repeated-dna-sequences) | Fixed-length substring hashing |
| Longest Duplicate Substring | Hard | [LeetCode 1044](https://leetcode.com/problems/longest-duplicate-substring) | Binary search + hashing |
| Distinct Echo Substrings | Hard | [LeetCode 1316](https://leetcode.com/problems/distinct-echo-substrings) | Hashing for comparison |

### Recommended Practice Order

1. Start with basic Rabin-Karp implementation
2. Try Repeated DNA Sequences - practice rolling hash
3. Challenge with Longest Duplicate Substring

## Related Topics

- [Pattern Matching Intro](./05-pattern-matching-intro.md) - Foundation concepts
- [Hashing](../04-hashing/README.md) - General hash table concepts
- [Searching](../12-searching/README.md) - Binary search techniques
