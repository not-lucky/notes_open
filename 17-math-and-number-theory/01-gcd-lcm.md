# GCD and LCM

## Overview

The Greatest Common Divisor (GCD), also known as the Greatest Common Factor (GCF), is the largest positive integer that divides two or more numbers without leaving a remainder. The Least Common Multiple (LCM) is the smallest positive integer that is divisible by all the given numbers.

The Euclidean algorithm is the most efficient method for computing GCD. Dating back to ancient Greece (around 300 BCE), it remains one of the oldest algorithms still in common use. The key insight is that GCD(a, b) = GCD(b, a mod b), which reduces the problem size at each step until reaching the base case.

These concepts appear frequently in interviews, especially in problems involving fraction simplification, scheduling (finding common intervals), and number theory applications. Understanding GCD and LCM is fundamental to solving many mathematical problems efficiently.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| GCD (Euclidean) | O(1) | O(log min(a,b)) | O(log min(a,b)) | O(1) |
| GCD (Recursive) | O(1) | O(log min(a,b)) | O(log min(a,b)) | O(log min(a,b)) |
| LCM | O(log min(a,b)) | O(log min(a,b)) | O(log min(a,b)) | O(1) |
| GCD of array | O(n log M) | O(n log M) | O(n log M) | O(1) |

**Analysis:**
- The Euclidean algorithm runs in O(log min(a, b)) because each step reduces at least one of the numbers by at least half
- The worst case occurs with consecutive Fibonacci numbers (they require the maximum number of steps)
- Space is O(1) for iterative and O(log min(a,b)) for recursive due to call stack

## Key Concepts

### Euclidean Algorithm
The algorithm is based on the principle that GCD(a, b) = GCD(b, a mod b). This works because any common divisor of a and b must also divide their difference, and thus a mod b.

Example: GCD(48, 18)
- GCD(48, 18) = GCD(18, 48 mod 18) = GCD(18, 12)
- GCD(18, 12) = GCD(12, 18 mod 12) = GCD(12, 6)
- GCD(12, 6) = GCD(6, 12 mod 6) = GCD(6, 0)
- GCD(6, 0) = 6

### GCD-LCM Relationship
LCM and GCD have a fundamental relationship:
```
LCM(a, b) × GCD(a, b) = a × b
```
Therefore: LCM(a, b) = (a × b) / GCD(a, b)

To avoid overflow, calculate as: LCM(a, b) = a × (b / GCD(a, b))

### Extended Euclidean Algorithm
This algorithm finds x and y such that: ax + by = GCD(a, b)

This is useful for:
- Finding modular multiplicative inverse
- Solving linear Diophantine equations
- Cryptography applications

## Implementation

```python
def gcd(a: int, b: int) -> int:
    """
    Compute GCD using iterative Euclidean algorithm.

    Args:
        a: First positive integer
        b: Second positive integer

    Returns:
        Greatest common divisor of a and b

    Example:
        >>> gcd(48, 18)
        6
    """
    # Handle negative numbers
    a, b = abs(a), abs(b)

    # Euclidean algorithm
    while b:
        a, b = b, a % b

    return a


def lcm(a: int, b: int) -> int:
    """
    Compute LCM using GCD.

    Args:
        a: First positive integer
        b: Second positive integer

    Returns:
        Least common multiple of a and b

    Example:
        >>> lcm(4, 6)
        12
    """
    if a == 0 or b == 0:
        return 0

    # Divide first to prevent overflow (less relevant in Python)
    return abs(a) * (abs(b) // gcd(a, b))


def gcd_recursive(a: int, b: int) -> int:
    """Recursive GCD implementation."""
    if b == 0:
        return abs(a)
    return gcd_recursive(b, a % b)
```

### Variations

```python
import math

# Python built-in (preferred for production)
def gcd_builtin(a: int, b: int) -> int:
    """Use Python's built-in GCD."""
    return math.gcd(a, b)


def lcm_builtin(a: int, b: int) -> int:
    """Use Python's built-in LCM (Python 3.9+)."""
    return math.lcm(a, b)


def gcd_of_array(nums: list[int]) -> int:
    """
    Compute GCD of an array of numbers.

    Example:
        >>> gcd_of_array([12, 18, 24])
        6
    """
    from functools import reduce
    return reduce(math.gcd, nums)


def lcm_of_array(nums: list[int]) -> int:
    """
    Compute LCM of an array of numbers.

    Example:
        >>> lcm_of_array([4, 6, 8])
        24
    """
    from functools import reduce
    return reduce(math.lcm, nums)


def extended_gcd(a: int, b: int) -> tuple[int, int, int]:
    """
    Extended Euclidean Algorithm.
    Returns (gcd, x, y) such that a*x + b*y = gcd(a, b)

    Example:
        >>> extended_gcd(35, 15)
        (5, 1, -2)  # 35*1 + 15*(-2) = 5
    """
    if b == 0:
        return a, 1, 0

    gcd, x1, y1 = extended_gcd(b, a % b)
    x = y1
    y = x1 - (a // b) * y1

    return gcd, x, y
```

## Common Patterns

### Pattern 1: Fraction Simplification
**When to use:** Reducing fractions to lowest terms

**Approach:**
1. Find GCD of numerator and denominator
2. Divide both by GCD

**Example problems:** Add fractions, compare fractions

```python
def simplify_fraction(num: int, den: int) -> tuple[int, int]:
    """Reduce fraction to lowest terms."""
    g = math.gcd(abs(num), abs(den))
    # Handle sign
    sign = -1 if (num < 0) ^ (den < 0) else 1
    return sign * abs(num) // g, abs(den) // g
```

### Pattern 2: Finding Common Intervals
**When to use:** Scheduling problems, synchronization

**Approach:**
1. Use LCM to find when events coincide
2. Use GCD to find possible interval divisions

**Example problems:** Least common time, scheduling meetings

### Pattern 3: Coprime Check
**When to use:** Checking if numbers share no common factors

**Approach:**
1. Calculate GCD
2. Check if GCD equals 1

**Example problems:** Visible points, fraction count

```python
def are_coprime(a: int, b: int) -> bool:
    """Check if two numbers are coprime (share no common factors)."""
    return math.gcd(a, b) == 1
```

### Pattern 4: Array GCD/LCM
**When to use:** Finding common divisor or multiple of multiple numbers

**Approach:**
1. Use reduce to iteratively apply GCD/LCM
2. GCD(a, b, c) = GCD(GCD(a, b), c)

**Example problems:** Array problems, sequence analysis

## Interview Tips

### Questions to Ask the Interviewer
- Are the input numbers always positive?
- What should be returned for GCD(0, 0) or LCM with zeros?
- Are we dealing with numbers that might overflow? (less relevant in Python)
- Should I handle negative numbers?

### Common Mistakes to Avoid
- Forgetting to handle zero inputs (GCD(a, 0) = a, but LCM with 0 is typically 0)
- Not handling negative numbers (use absolute values)
- Computing LCM as a*b/gcd(a,b) which could overflow in other languages
- Confusing GCD with LCM in the problem

### Optimization Opportunities
- Use Python's built-in `math.gcd` and `math.lcm` for better performance
- For repeated GCD queries, consider preprocessing if possible
- Binary GCD (Stein's algorithm) can be faster on some architectures

### What Interviewers Look For
- Understanding of the Euclidean algorithm and why it works
- Knowledge of the GCD-LCM relationship
- Ability to apply these concepts to novel problems
- Clean, bug-free implementation

## Corner Cases

- **Zero input:** GCD(a, 0) = a, GCD(0, 0) is undefined (return 0 by convention), LCM(a, 0) = 0
- **Equal numbers:** GCD(a, a) = a, LCM(a, a) = a
- **One is 1:** GCD(a, 1) = 1, LCM(a, 1) = a
- **Negative numbers:** Use absolute values for GCD/LCM
- **Large numbers:** Python handles arbitrary precision, but division first for LCM in other languages
- **Coprime numbers:** GCD = 1, LCM = a * b

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Greatest Common Divisor of Strings | Easy | [LeetCode 1071](https://leetcode.com/problems/greatest-common-divisor-of-strings) | GCD applied to strings |
| Water Bottles | Easy | [LeetCode 1518](https://leetcode.com/problems/water-bottles) | Division and remainder |
| X of a Kind in a Deck of Cards | Easy | [LeetCode 914](https://leetcode.com/problems/x-of-a-kind-in-a-deck-of-cards) | GCD of counts |
| Fraction Addition and Subtraction | Medium | [LeetCode 592](https://leetcode.com/problems/fraction-addition-and-subtraction) | LCM for common denominator |
| Ugly Number III | Medium | [LeetCode 1201](https://leetcode.com/problems/ugly-number-iii) | LCM with inclusion-exclusion |
| Nth Magical Number | Hard | [LeetCode 878](https://leetcode.com/problems/nth-magical-number) | Binary search + LCM |

### Recommended Practice Order
1. Start with Greatest Common Divisor of Strings to understand GCD concept
2. Move to X of a Kind to practice array GCD
3. Challenge yourself with Nth Magical Number combining LCM with binary search

## Related Topics

- [Prime Numbers](./02-prime-numbers.md) - Prime factorization relates to GCD
- [Modular Arithmetic](./04-modular-arithmetic.md) - Extended GCD for modular inverse
- [Combinatorics](./05-combinatorics.md) - GCD in fraction simplification
