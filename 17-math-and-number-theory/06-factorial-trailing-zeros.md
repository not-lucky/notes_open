# Factorial and Trailing Zeros

## Overview

The factorial function (n!) is the product of all positive integers from 1 to n. It grows extremely fast—20! already exceeds 10^18. In interviews, direct factorial computation is rarely the goal; instead, problems focus on properties of factorials, particularly counting trailing zeros.

Trailing zeros in n! come from factors of 10, and since 10 = 2 × 5, we need to count pairs of (2, 5) in the prime factorization. There are always more factors of 2 than 5, so counting factors of 5 gives the number of trailing zeros. This insight transforms a seemingly complex problem into an elegant formula.

This topic tests mathematical reasoning and the ability to derive efficient solutions from first principles. Understanding why we count factors of 5 (and how to count them for all numbers 1 to n) is key to solving these problems in O(log n) time.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Count trailing zeros | O(log₅ n) | O(log₅ n) | O(log₅ n) | O(1) |
| Factorial computation | O(n) | O(n) | O(n) | O(1) or O(n) for result |
| Factorial digit count | O(n) | O(n) | O(n) | O(1) |
| Factorial mod m | O(n) | O(n) | O(n) | O(1) |

**Analysis:**
- Trailing zeros formula iterates through powers of 5: 5, 25, 125, ... up to n
- There are log₅(n) such powers, giving O(log n) complexity
- Actual factorial computation is O(n) multiplications; result has O(n log n) digits

## Key Concepts

### Why Trailing Zeros = Count of 5s
Every trailing zero requires a factor of 10 = 2 × 5. In n!:
- Factors of 2 come from every even number (2, 4, 6, 8, ...)
- Factors of 5 come from multiples of 5 (5, 10, 15, 20, ...)

Since there are many more even numbers than multiples of 5, counting 5s is sufficient.

### Counting Factors of 5
Not all multiples of 5 contribute equally:
- 5, 10, 15, 20 each contribute one factor of 5
- 25, 50, 75 contribute two factors (25 = 5²)
- 125, 250 contribute three factors (125 = 5³)

Formula: `floor(n/5) + floor(n/25) + floor(n/125) + ...`

### Legendre's Formula
For any prime p, the exponent of p in n! is:
```
floor(n/p) + floor(n/p²) + floor(n/p³) + ...
```

This generalizes the trailing zeros formula and is useful for prime factorization of n!.

## Implementation

```python
def trailing_zeros(n: int) -> int:
    """
    Count trailing zeros in n! (n factorial).

    The number of trailing zeros equals the number of times 10 divides n!.
    Since 10 = 2 × 5 and there are more factors of 2 than 5 in n!,
    count factors of 5.

    Args:
        n: Non-negative integer

    Returns:
        Number of trailing zeros in n!

    Example:
        >>> trailing_zeros(25)
        6  # 25! = 15511210043330985984000000
    """
    if n < 0:
        return 0

    count = 0
    power_of_5 = 5

    while power_of_5 <= n:
        count += n // power_of_5
        power_of_5 *= 5

    return count


def trailing_zeros_alt(n: int) -> int:
    """Alternative implementation dividing n repeatedly."""
    count = 0
    while n >= 5:
        n //= 5
        count += n
    return count


def prime_factor_in_factorial(n: int, p: int) -> int:
    """
    Count the exponent of prime p in the factorization of n!
    (Legendre's formula)

    Example:
        >>> prime_factor_in_factorial(10, 2)
        8  # 10! = 2^8 × 3^4 × 5^2 × 7
    """
    if p <= 1:
        raise ValueError("p must be prime > 1")

    count = 0
    power = p

    while power <= n:
        count += n // power
        power *= p

    return count
```

### Variations

```python
import math

def factorial_digit_count(n: int) -> int:
    """
    Count the number of digits in n!
    Uses Stirling's approximation: log10(n!) ≈ n*log10(n/e) + 0.5*log10(2πn)

    Example:
        >>> factorial_digit_count(100)
        158
    """
    if n < 0:
        return 0
    if n <= 1:
        return 1

    # Kamenetsky's formula
    # digits = floor(log10(n!)) + 1
    # Using: log10(n!) = sum of log10(i) for i = 1 to n
    # Or Stirling: log10(n!) ≈ n*log10(n) - n*log10(e) + 0.5*log10(2πn)

    log_sum = 0
    for i in range(2, n + 1):
        log_sum += math.log10(i)

    return int(log_sum) + 1


def factorial_mod(n: int, m: int) -> int:
    """
    Compute n! mod m.
    Note: If m has prime factors ≤ n, result is 0.

    Example:
        >>> factorial_mod(10, 10**9 + 7)
        3628800
    """
    if n < 0:
        return 0

    result = 1
    for i in range(2, n + 1):
        result = (result * i) % m

    return result


def find_n_with_k_trailing_zeros(k: int) -> int:
    """
    Find smallest n such that n! has at least k trailing zeros.
    Uses binary search.

    Example:
        >>> find_n_with_k_trailing_zeros(6)
        25  # 25! has exactly 6 trailing zeros
    """
    if k == 0:
        return 0

    # Binary search: n! has roughly n/4 trailing zeros
    left, right = 0, 5 * k

    while left < right:
        mid = (left + right) // 2
        if trailing_zeros(mid) < k:
            left = mid + 1
        else:
            right = mid

    return left


def predigit_factorial(n: int) -> int:
    """
    Find the last non-zero digit of n! (a harder variant).
    This is complex and uses cycle patterns.
    """
    if n < 2:
        return 1

    # Table for last non-zero digit of factorials 0-9
    table = [1, 1, 2, 6, 4, 2, 2, 4, 2, 8]

    if n < 10:
        return table[n]

    # Based on formula involving cycle of 5
    # Last digit follows pattern based on (n // 5) % 4
    q, r = divmod(n, 5)

    cycle = [1, 1, 2, 6, 4]
    result = (predigit_factorial(q) * table[r] * cycle[q % 4]) % 10

    return result


def factorial_prime_factorization(n: int) -> dict[int, int]:
    """
    Get complete prime factorization of n!

    Example:
        >>> factorial_prime_factorization(10)
        {2: 8, 3: 4, 5: 2, 7: 1}
    """
    # Get primes up to n
    def sieve(limit):
        is_prime = [True] * (limit + 1)
        is_prime[0] = is_prime[1] = False
        for i in range(2, int(limit ** 0.5) + 1):
            if is_prime[i]:
                for j in range(i * i, limit + 1, i):
                    is_prime[j] = False
        return [i for i in range(2, limit + 1) if is_prime[i]]

    primes = sieve(n)
    factorization = {}

    for p in primes:
        factorization[p] = prime_factor_in_factorial(n, p)

    return factorization
```

## Common Patterns

### Pattern 1: Counting Trailing Zeros
**When to use:** Problems asking about trailing zeros in factorial

**Approach:**
1. Count factors of 5 using formula
2. Iterate powers of 5 until power > n

**Example problems:** Trailing zeros in n!, in products

```python
def trailing_zeros_in_product(nums: list[int]) -> int:
    """Count trailing zeros in the product of a list of numbers."""
    twos = fives = 0

    for num in nums:
        while num % 2 == 0:
            twos += 1
            num //= 2
        while num % 5 == 0:
            fives += 1
            num //= 5

    return min(twos, fives)
```

### Pattern 2: Finding n Given Trailing Zeros
**When to use:** Reverse problem—find factorial from property

**Approach:**
1. Binary search on n
2. Use trailing_zeros(n) to check

**Example problems:** Preimage size of factorial zeros function

```python
def count_n_with_k_zeros(k: int) -> int:
    """
    Count how many n give exactly k trailing zeros in n!
    Answer is always 0 or 5 (since factorial adds zeros in groups of 5).
    """
    def count_zeros(n):
        count = 0
        while n >= 5:
            n //= 5
            count += n
        return count

    # Binary search for first n with k zeros
    left, right = 0, 5 * k + 1
    while left < right:
        mid = (left + right) // 2
        if count_zeros(mid) < k:
            left = mid + 1
        else:
            right = mid

    # Check if exactly k zeros exist
    if count_zeros(left) != k:
        return 0
    return 5
```

### Pattern 3: Divisibility of Factorial
**When to use:** Checking if n! is divisible by some number

**Approach:**
1. Factor the divisor
2. Check each prime factor's exponent in n! using Legendre

**Example problems:** Is n! divisible by k?, factorization questions

```python
def factorial_divisible_by(n: int, k: int) -> bool:
    """Check if n! is divisible by k."""
    if k <= 0:
        return False
    if k == 1:
        return True

    # Factor k and check each prime
    temp = k
    for p in range(2, int(k ** 0.5) + 1):
        if temp % p == 0:
            needed = 0
            while temp % p == 0:
                needed += 1
                temp //= p
            if prime_factor_in_factorial(n, p) < needed:
                return False

    if temp > 1:  # Remaining prime factor
        if prime_factor_in_factorial(n, temp) < 1:
            return False

    return True
```

### Pattern 4: Factorial Properties in Combinatorics
**When to use:** Computing nCr with factorial analysis

**Approach:**
1. Use Legendre's formula to compute prime exponents
2. Verify divisibility or compute exact values

**Example problems:** nCr divisibility, factorization of binomial coefficients

## Interview Tips

### Questions to Ask the Interviewer
- Should I compute the actual factorial or just count properties like trailing zeros?
- What's the range of n? (affects overflow handling)
- Is the answer expected modulo some number?

### Common Mistakes to Avoid
- Trying to compute n! for large n (will overflow or be slow)
- Forgetting that 25, 125, etc. contribute multiple factors of 5
- Off-by-one: 5! has 1 trailing zero, not 0
- Not handling n = 0 (0! = 1, which has 0 trailing zeros)

### Optimization Opportunities
- Use the division-based formula (n //= 5 in loop) for cleaner code
- Binary search for reverse problems (find n given trailing zeros)
- Precompute factorials modulo m for multiple queries

### What Interviewers Look For
- Deriving the formula from first principles (counting pairs of 2 and 5)
- Recognizing that only factors of 5 need counting
- Clean, efficient implementation
- Understanding of Legendre's formula generalization

## Corner Cases

- **n = 0:** 0! = 1, which has 0 trailing zeros
- **n = 1:** 1! = 1, which has 0 trailing zeros
- **n = 5:** 5! = 120, which has 1 trailing zero
- **n = 25:** 25! has 6 trailing zeros (25 contributes 2)
- **Large n:** Use formula, never compute factorial directly
- **Negative n:** Factorial undefined; return 0 or handle as error

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Factorial Trailing Zeroes | Medium | [LeetCode 172](https://leetcode.com/problems/factorial-trailing-zeroes) | Classic counting 5s |
| Preimage Size of Factorial Zeroes Function | Hard | [LeetCode 793](https://leetcode.com/problems/preimage-size-of-factorial-zeroes-function) | Binary search + zeros |
| Clumsy Factorial | Medium | [LeetCode 1006](https://leetcode.com/problems/clumsy-factorial) | Modified factorial |
| Number of Digit One | Hard | [LeetCode 233](https://leetcode.com/problems/number-of-digit-one) | Counting digit occurrences |
| Largest Factorial That Divides n | - | Custom | Use Legendre's formula |
| Count Digits in Factorial | - | Custom | Log formula |

### Recommended Practice Order
1. Start with Factorial Trailing Zeroes to understand the core concept
2. Move to Preimage Size for the reverse binary search problem
3. Challenge yourself with Number of Digit One for related counting

## Related Topics

- [Prime Numbers](./02-prime-numbers.md) - Prime factorization
- [Combinatorics](./05-combinatorics.md) - Factorials in nCr
- [Modular Arithmetic](./04-modular-arithmetic.md) - Factorial mod m
- [Integer Operations](./07-integer-operations.md) - Number manipulation
