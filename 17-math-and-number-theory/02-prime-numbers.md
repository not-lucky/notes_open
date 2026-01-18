# Prime Numbers

## Overview

A prime number is a natural number greater than 1 that has exactly two distinct positive divisors: 1 and itself. The study of prime numbers is fundamental to number theory and has important applications in cryptography, hashing, and many algorithmic problems.

Prime numbers play a crucial role in interview questions because they test mathematical reasoning and optimization skills. Problems involving primes often require efficient factorization, primality testing, or generating prime sequences. Understanding the distribution and properties of primes enables elegant solutions to seemingly complex problems.

The most common techniques include trial division for primality testing, prime factorization for finding divisors, and recognizing when a problem has prime-related structure. These skills are essential for problems involving GCD, LCM, counting divisors, and modular arithmetic.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Trial Division (primality) | O(1) | O(√n) | O(√n) | O(1) |
| Prime Factorization | O(log n) | O(√n) | O(√n) | O(log n) |
| Count Divisors | O(√n) | O(√n) | O(√n) | O(1) |
| Miller-Rabin Test | O(k log²n) | O(k log²n) | O(k log²n) | O(1) |

**Analysis:**
- Trial division checks divisibility up to √n because if n = a × b, one factor must be ≤ √n
- Prime factorization stores O(log n) factors since smallest prime is 2 and 2^log₂n = n
- Miller-Rabin is probabilistic but very fast for large numbers; k is the number of rounds

## Key Concepts

### Fundamental Theorem of Arithmetic
Every integer greater than 1 can be represented uniquely as a product of prime powers:
n = p₁^a₁ × p₂^a₂ × ... × pₖ^aₖ

This uniqueness is powerful for:
- Computing GCD/LCM from prime factorizations
- Counting divisors: (a₁+1) × (a₂+1) × ... × (aₖ+1)
- Sum of divisors formulas

### Prime Distribution
The Prime Number Theorem states that primes become less frequent as numbers grow:
- π(n) ≈ n / ln(n), where π(n) counts primes up to n
- Approximately every ln(n) numbers, one is prime

### Trial Division Optimization
To check if n is prime:
1. Handle small cases: n < 2 is not prime
2. Check divisibility by 2
3. Check odd divisors from 3 to √n
4. Optional: Skip multiples of 2 and 3 using 6k±1

## Implementation

```python
def is_prime(n: int) -> bool:
    """
    Check if a number is prime using trial division.

    Args:
        n: Integer to check

    Returns:
        True if n is prime, False otherwise

    Example:
        >>> is_prime(17)
        True
        >>> is_prime(18)
        False
    """
    if n < 2:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False

    # Check odd divisors up to sqrt(n)
    i = 3
    while i * i <= n:
        if n % i == 0:
            return False
        i += 2

    return True


def prime_factorization(n: int) -> list[tuple[int, int]]:
    """
    Find the prime factorization of n.

    Args:
        n: Positive integer to factorize

    Returns:
        List of (prime, exponent) tuples

    Example:
        >>> prime_factorization(60)
        [(2, 2), (3, 1), (5, 1)]  # 60 = 2² × 3 × 5
    """
    if n <= 1:
        return []

    factors = []

    # Handle factor of 2
    if n % 2 == 0:
        count = 0
        while n % 2 == 0:
            count += 1
            n //= 2
        factors.append((2, count))

    # Check odd factors
    i = 3
    while i * i <= n:
        if n % i == 0:
            count = 0
            while n % i == 0:
                count += 1
                n //= i
            factors.append((i, count))
        i += 2

    # Remaining prime factor > sqrt(original n)
    if n > 1:
        factors.append((n, 1))

    return factors


def count_divisors(n: int) -> int:
    """
    Count the number of divisors of n.

    Uses the formula: if n = p1^a1 × p2^a2 × ... × pk^ak
    then divisor count = (a1+1) × (a2+1) × ... × (ak+1)

    Example:
        >>> count_divisors(12)  # 1,2,3,4,6,12
        6
    """
    if n <= 0:
        return 0
    if n == 1:
        return 1

    count = 1

    # Factor of 2
    exp = 0
    while n % 2 == 0:
        exp += 1
        n //= 2
    count *= (exp + 1)

    # Odd factors
    i = 3
    while i * i <= n:
        exp = 0
        while n % i == 0:
            exp += 1
            n //= i
        count *= (exp + 1)
        i += 2

    # Remaining prime
    if n > 1:
        count *= 2

    return count
```

### Variations

```python
def is_prime_optimized(n: int) -> bool:
    """
    Optimized primality test using 6k±1 optimization.
    All primes > 3 are of the form 6k ± 1.
    """
    if n <= 1:
        return False
    if n <= 3:
        return True
    if n % 2 == 0 or n % 3 == 0:
        return False

    i = 5
    while i * i <= n:
        if n % i == 0 or n % (i + 2) == 0:
            return False
        i += 6

    return True


def get_all_divisors(n: int) -> list[int]:
    """
    Get all divisors of n in sorted order.

    Example:
        >>> get_all_divisors(12)
        [1, 2, 3, 4, 6, 12]
    """
    if n <= 0:
        return []

    small = []
    large = []

    i = 1
    while i * i <= n:
        if n % i == 0:
            small.append(i)
            if i != n // i:
                large.append(n // i)
        i += 1

    return small + large[::-1]


def smallest_prime_factor(n: int) -> int:
    """Find the smallest prime factor of n."""
    if n <= 1:
        return -1
    if n % 2 == 0:
        return 2

    i = 3
    while i * i <= n:
        if n % i == 0:
            return i
        i += 2

    return n  # n is prime


def largest_prime_factor(n: int) -> int:
    """Find the largest prime factor of n."""
    if n <= 1:
        return -1

    largest = -1

    # Factor out 2s
    while n % 2 == 0:
        largest = 2
        n //= 2

    # Check odd factors
    i = 3
    while i * i <= n:
        while n % i == 0:
            largest = i
            n //= i
        i += 2

    # Remaining prime
    if n > 1:
        largest = n

    return largest
```

## Common Patterns

### Pattern 1: Counting with Prime Factorization
**When to use:** Problems asking about divisors, multiples, or GCD/LCM

**Approach:**
1. Find prime factorization
2. Apply formula based on factorization

**Example problems:** Count divisors, sum of divisors, perfect squares

```python
def sum_of_divisors(n: int) -> int:
    """Sum all divisors of n using prime factorization."""
    if n <= 0:
        return 0

    total = 1
    temp = n

    # For each prime p with exponent e:
    # contribution = (p^(e+1) - 1) / (p - 1)
    for i in range(2, int(temp ** 0.5) + 1):
        if temp % i == 0:
            exp = 0
            prime_power = 1
            while temp % i == 0:
                exp += 1
                prime_power *= i
                temp //= i
            # (p^(e+1) - 1) / (p - 1)
            total *= (prime_power * i - 1) // (i - 1)

    if temp > 1:
        total *= (temp + 1)  # (p^2 - 1) / (p - 1) = p + 1

    return total
```

### Pattern 2: GCD from Prime Factorization
**When to use:** When you need both GCD and LCM or have factorizations

**Approach:**
1. Factorize both numbers
2. GCD: take minimum exponent for each prime
3. LCM: take maximum exponent for each prime

**Example problems:** Fraction simplification, number theory

### Pattern 3: Checking Special Numbers
**When to use:** Problems about perfect numbers, abundant/deficient numbers

**Approach:**
1. Use divisor sum formula
2. Compare with original number

**Example problems:** Perfect number check, prime power check

```python
def is_perfect_number(n: int) -> bool:
    """Check if n equals the sum of its proper divisors."""
    return n > 0 and sum_of_divisors(n) == 2 * n


def is_prime_power(n: int) -> bool:
    """Check if n is a power of a prime."""
    if n <= 1:
        return False
    factors = prime_factorization(n)
    return len(factors) == 1
```

### Pattern 4: Smallest/Largest Prime Factor
**When to use:** Problems requiring incremental factorization

**Approach:**
1. Divide by smallest factors first
2. What remains after sqrt check is the largest

**Example problems:** Factor chains, number reduction

## Interview Tips

### Questions to Ask the Interviewer
- What is the range of input numbers? (affects algorithm choice)
- Do we need all factors or just primality check?
- For factorization, return format: list of primes with repetition or (prime, count) pairs?
- Should I handle the case where n = 1?

### Common Mistakes to Avoid
- Forgetting that 1 is NOT prime
- Not handling even numbers separately (2 is the only even prime)
- Missing the remaining factor > √n after the loop
- Off-by-one in sqrt check: use `i * i <= n`, not `i <= sqrt(n)` (avoids floating point issues)

### Optimization Opportunities
- Use 6k±1 optimization for primality testing
- Precompute primes with Sieve if testing many numbers
- Store smallest prime factor for each number for O(log n) factorization

### What Interviewers Look For
- Understanding why we only check up to √n
- Clean handling of the factor 2 separately
- Knowledge of prime number properties
- Ability to derive divisor count from factorization

## Corner Cases

- **n = 0 or 1:** Not prime, no prime factors
- **n = 2:** Only even prime, smallest prime
- **Large primes:** Algorithm runs to √n with no factors found
- **Prime powers:** e.g., 8 = 2³, only one distinct prime
- **Perfect squares:** The √n case where i * i == n exactly
- **Negative numbers:** Typically undefined for primes; use absolute value if needed

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Count Primes | Medium | [LeetCode 204](https://leetcode.com/problems/count-primes) | Use Sieve instead of trial division |
| Ugly Number | Easy | [LeetCode 263](https://leetcode.com/problems/ugly-number) | Check prime factors |
| Perfect Number | Easy | [LeetCode 507](https://leetcode.com/problems/perfect-number) | Sum of divisors |
| Largest Component Size by Common Factor | Hard | [LeetCode 952](https://leetcode.com/problems/largest-component-size-by-common-factor) | Union-Find + factorization |
| Closest Divisors | Medium | [LeetCode 1362](https://leetcode.com/problems/closest-divisors) | Find divisors near sqrt |
| Four Divisors | Medium | [LeetCode 1390](https://leetcode.com/problems/four-divisors) | Count divisors = 4 |

### Recommended Practice Order
1. Start with Ugly Number to understand prime factor checking
2. Move to Count Primes for Sieve practice
3. Challenge yourself with Largest Component Size for advanced application

## Related Topics

- [Sieve of Eratosthenes](./03-sieve-of-eratosthenes.md) - Efficient prime generation
- [GCD and LCM](./01-gcd-lcm.md) - Related through prime factorization
- [Modular Arithmetic](./04-modular-arithmetic.md) - Primes in modular inverse
- [Factorial and Trailing Zeros](./06-factorial-trailing-zeros.md) - Prime factors in factorial
