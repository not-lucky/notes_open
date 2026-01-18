# Combinatorics

## Overview

Combinatorics is the branch of mathematics dealing with counting, arrangement, and combination of objects. In the context of technical interviews, combinatorics provides formulas and techniques to count possibilities without explicit enumeration. Understanding when to apply combinations (nCr), permutations (nPr), or other counting principles can transform exponential brute-force solutions into elegant O(1) or O(n) calculations.

The fundamental counting problems involve: How many ways can we select r items from n? (combinations) How many ways can we arrange r items from n? (permutations) These concepts extend to more complex scenarios like counting paths, partitions, and arrangements with constraints.

In interviews, combinatorics appears in problems asking "count the number of ways" or "how many different sequences." The challenge is recognizing which counting principle applies and correctly applying formulas while handling edge cases like empty selections or constraints.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| nCr (formula) | O(min(r, n-r)) | O(min(r, n-r)) | O(min(r, n-r)) | O(1) |
| nPr (formula) | O(r) | O(r) | O(r) | O(1) |
| Pascal's Triangle row | O(n) | O(n) | O(n) | O(n) |
| Pascal's Triangle (full) | O(n²) | O(n²) | O(n²) | O(n²) |
| nCr with mod (precomputed) | O(1) | O(1) | O(1) | O(n) precompute |

**Analysis:**
- Direct formula nCr = n! / (r! × (n-r)!) requires O(n) for factorial if computed naively
- Optimized formula computes nCr iteratively in O(min(r, n-r))
- Pascal's Triangle allows O(1) queries after O(n²) preprocessing

## Key Concepts

### Combinations (nCr)
Selecting r items from n where order doesn't matter:
```
nCr = n! / (r! × (n-r)!)
```
Also written as C(n, r) or (n choose r). Pronounced "n choose r."

Examples:
- Choosing 3 cards from a deck of 52: C(52, 3) = 22,100
- Selecting a committee of 4 from 10 people: C(10, 4) = 210

### Permutations (nPr)
Arranging r items from n where order matters:
```
nPr = n! / (n-r)!
```

Examples:
- Arranging 3 books from 10 on a shelf: P(10, 3) = 720
- First, second, third place from 8 runners: P(8, 3) = 336

Relationship: nPr = nCr × r!

### Pascal's Triangle
Each entry is the sum of the two entries above it:
```
nCr = (n-1)C(r-1) + (n-1)Cr
```

Visual representation:
```
      1
     1 1
    1 2 1
   1 3 3 1
  1 4 6 4 1
```

### Key Identities
- Symmetry: nCr = nC(n-r)
- Sum of row: Sum of nC0 to nCn = 2^n
- Hockey stick: C(r,r) + C(r+1,r) + ... + C(n,r) = C(n+1, r+1)

## Implementation

```python
from math import factorial, comb, perm

def nCr(n: int, r: int) -> int:
    """
    Calculate combinations: n choose r.
    Number of ways to select r items from n without regard to order.

    Args:
        n: Total number of items
        r: Number of items to select

    Returns:
        Number of combinations

    Example:
        >>> nCr(5, 2)
        10
    """
    if r < 0 or r > n:
        return 0
    if r == 0 or r == n:
        return 1

    # Use symmetry to minimize operations
    r = min(r, n - r)

    # Compute iteratively to avoid large intermediate values
    result = 1
    for i in range(r):
        result = result * (n - i) // (i + 1)

    return result


def nPr(n: int, r: int) -> int:
    """
    Calculate permutations: n permute r.
    Number of ways to arrange r items from n items.

    Example:
        >>> nPr(5, 2)
        20
    """
    if r < 0 or r > n:
        return 0

    result = 1
    for i in range(r):
        result *= (n - i)

    return result


def pascals_triangle(n: int) -> list[list[int]]:
    """
    Generate Pascal's triangle up to row n (0-indexed).

    Example:
        >>> pascals_triangle(4)
        [[1], [1, 1], [1, 2, 1], [1, 3, 3, 1], [1, 4, 6, 4, 1]]
    """
    triangle = [[1]]

    for i in range(1, n + 1):
        row = [1]
        for j in range(1, i):
            row.append(triangle[i - 1][j - 1] + triangle[i - 1][j])
        row.append(1)
        triangle.append(row)

    return triangle


def pascals_row(n: int) -> list[int]:
    """
    Generate just row n of Pascal's triangle (0-indexed).
    Space efficient: O(n) instead of O(n²).

    Example:
        >>> pascals_row(4)
        [1, 4, 6, 4, 1]
    """
    row = [1]
    for k in range(1, n + 1):
        row.append(row[-1] * (n - k + 1) // k)
    return row
```

### Variations

```python
# Using Python built-ins (Python 3.8+)
def nCr_builtin(n: int, r: int) -> int:
    """Use Python's built-in comb function."""
    return comb(n, r) if 0 <= r <= n else 0


def nPr_builtin(n: int, r: int) -> int:
    """Use Python's built-in perm function."""
    return perm(n, r) if 0 <= r <= n else 0


# Modular combinatorics
MOD = 10**9 + 7

def precompute_comb(max_n: int, m: int = MOD) -> tuple[list[int], list[int]]:
    """
    Precompute factorials and inverse factorials for modular nCr.
    """
    fact = [1] * (max_n + 1)
    for i in range(1, max_n + 1):
        fact[i] = fact[i - 1] * i % m

    inv_fact = [1] * (max_n + 1)
    inv_fact[max_n] = pow(fact[max_n], m - 2, m)
    for i in range(max_n - 1, -1, -1):
        inv_fact[i] = inv_fact[i + 1] * (i + 1) % m

    return fact, inv_fact


def nCr_mod(n: int, r: int, fact: list[int], inv_fact: list[int],
            m: int = MOD) -> int:
    """Compute nCr mod m using precomputed factorials."""
    if r < 0 or r > n:
        return 0
    return fact[n] * inv_fact[r] % m * inv_fact[n - r] % m


def catalan(n: int) -> int:
    """
    Compute the nth Catalan number.
    C_n = (2n)! / ((n+1)! * n!) = C(2n, n) / (n+1)

    Applications: valid parentheses, BST shapes, non-crossing partitions

    Example:
        >>> catalan(5)
        42
    """
    return nCr(2 * n, n) // (n + 1)


def derangements(n: int) -> int:
    """
    Count permutations where no element is in its original position.
    D(n) = (n-1) * (D(n-1) + D(n-2))

    Example:
        >>> derangements(4)  # !4
        9
    """
    if n == 0:
        return 1
    if n == 1:
        return 0

    dp = [1, 0]
    for i in range(2, n + 1):
        dp.append((i - 1) * (dp[-1] + dp[-2]))
        dp.pop(0)

    return dp[-1]


def stirling_second(n: int, k: int) -> int:
    """
    Stirling number of the second kind: ways to partition n elements into k non-empty subsets.
    S(n, k) = k * S(n-1, k) + S(n-1, k-1)

    Example:
        >>> stirling_second(4, 2)  # {1,2}{3,4}, {1,3}{2,4}, etc.
        7
    """
    if n == 0 and k == 0:
        return 1
    if n == 0 or k == 0:
        return 0
    if k > n:
        return 0

    # DP approach
    dp = [[0] * (k + 1) for _ in range(n + 1)]
    dp[0][0] = 1

    for i in range(1, n + 1):
        for j in range(1, min(i, k) + 1):
            dp[i][j] = j * dp[i - 1][j] + dp[i - 1][j - 1]

    return dp[n][k]
```

## Common Patterns

### Pattern 1: Grid Paths
**When to use:** Count paths from (0,0) to (m,n) moving only right/down

**Approach:**
Total moves = m + n, need to choose m right moves (or n down moves)
Answer = C(m+n, m) = C(m+n, n)

**Example problems:** Unique Paths, Pascal's Triangle

```python
def unique_paths(m: int, n: int) -> int:
    """Count paths in m×n grid from top-left to bottom-right."""
    return nCr(m + n - 2, m - 1)
```

### Pattern 2: Distributing Items
**When to use:** Dividing n identical items into k groups

**Approach:**
Stars and Bars: C(n + k - 1, k - 1)

**Example problems:** Ways to sum to n, distribute candies

```python
def distribute(n: int, k: int) -> int:
    """Ways to distribute n identical items into k distinct boxes (can be empty)."""
    return nCr(n + k - 1, k - 1)


def distribute_non_empty(n: int, k: int) -> int:
    """Ways to distribute n items into k boxes (each non-empty)."""
    if n < k:
        return 0
    return nCr(n - 1, k - 1)
```

### Pattern 3: Counting Strings/Sequences
**When to use:** Count strings with certain character frequencies

**Approach:**
Multinomial coefficient: n! / (n₁! × n₂! × ... × nₖ!)

**Example problems:** Count anagrams, arrangements with repetition

```python
def count_anagrams(s: str) -> int:
    """Count distinct anagrams of string s."""
    from collections import Counter

    counts = Counter(s)
    n = len(s)

    result = factorial(n)
    for count in counts.values():
        result //= factorial(count)

    return result
```

### Pattern 4: Inclusion-Exclusion
**When to use:** Counting with overlapping constraints

**Approach:**
|A ∪ B ∪ C| = |A| + |B| + |C| - |A∩B| - |B∩C| - |A∩C| + |A∩B∩C|

**Example problems:** Count numbers divisible by at least one of several primes

```python
def count_multiples(n: int, divisors: list[int]) -> int:
    """Count numbers from 1 to n divisible by at least one divisor."""
    from math import lcm
    from functools import reduce
    from itertools import combinations

    total = 0
    for size in range(1, len(divisors) + 1):
        for combo in combinations(divisors, size):
            l = reduce(lcm, combo)
            if size % 2 == 1:
                total += n // l
            else:
                total -= n // l

    return total
```

## Interview Tips

### Questions to Ask the Interviewer
- Are the items distinguishable or identical?
- Does order matter? (permutation vs. combination)
- Can items be repeated? (with vs. without replacement)
- What are the constraints on n and r? (affects algorithm choice)

### Common Mistakes to Avoid
- Confusing permutations and combinations (order matters vs. not)
- Forgetting edge cases: r = 0, r = n, r > n
- Integer overflow in factorial calculations (use iterative or modular)
- Off-by-one errors in grid path problems

### Optimization Opportunities
- Use symmetry: nCr = nC(n-r), compute with smaller of r and n-r
- Precompute factorials for multiple queries
- Use Pascal's Triangle for small n with many queries
- Iterative computation avoids factorial overflow

### What Interviewers Look For
- Recognition of which counting principle applies
- Clean formula derivation for novel problems
- Efficient implementation avoiding overflow
- Handling of edge cases

## Corner Cases

- **r = 0:** nC0 = 1 (one way to choose nothing), nP0 = 1
- **r = n:** nCn = 1, nPn = n!
- **r > n:** nCr = 0 (impossible to choose more than available)
- **n = 0:** 0C0 = 1, 0Cr = 0 for r > 0
- **Negative values:** Typically return 0
- **Large factorials:** Use modular arithmetic or iterative computation

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Pascal's Triangle | Easy | [LeetCode 118](https://leetcode.com/problems/pascals-triangle) | Build full triangle |
| Pascal's Triangle II | Easy | [LeetCode 119](https://leetcode.com/problems/pascals-triangle-ii) | Generate single row efficiently |
| Unique Paths | Medium | [LeetCode 62](https://leetcode.com/problems/unique-paths) | Grid paths = nCr |
| Letter Combinations of a Phone Number | Medium | [LeetCode 17](https://leetcode.com/problems/letter-combinations-of-a-phone-number) | Counting with constraints |
| Count Sorted Vowel Strings | Medium | [LeetCode 1641](https://leetcode.com/problems/count-sorted-vowel-strings) | Stars and bars |
| Count Anagrams | Hard | [LeetCode 2514](https://leetcode.com/problems/count-anagrams) | Multinomial with mod |

### Recommended Practice Order
1. Start with Pascal's Triangle to understand the structure
2. Move to Unique Paths to apply nCr formula
3. Challenge yourself with Count Anagrams for modular combinatorics

## Related Topics

- [Modular Arithmetic](./04-modular-arithmetic.md) - nCr with large numbers
- [Dynamic Programming](../13-dynamic-programming/README.md) - Counting problems
- [Backtracking](../15-backtracking/README.md) - Generating combinations
- [Factorial and Trailing Zeros](./06-factorial-trailing-zeros.md) - Factorial properties
