# Sieve of Eratosthenes

## Overview

The Sieve of Eratosthenes is an ancient and elegant algorithm for finding all prime numbers up to a given limit. Named after the Greek mathematician Eratosthenes of Cyrene (c. 276-194 BCE), it works by iteratively marking the multiples of each prime number as composite (not prime).

The sieve is fundamental in competitive programming and interviews because it provides an efficient way to precompute primes. Once computed, you can answer "is N prime?" in O(1) time. This preprocessing approach transforms many problems from O(n√n) to O(n log log n + q), where q is the number of queries.

Beyond simple primality testing, the sieve can be modified to compute useful information like the smallest prime factor, count of prime factors, or sum of divisors for all numbers up to n. These variations appear frequently in interview problems involving number theory.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Basic Sieve | O(n log log n) | O(n log log n) | O(n log log n) | O(n) |
| Segmented Sieve | O(n log log n) | O(n log log n) | O(n log log n) | O(√n) |
| SPF Sieve | O(n log log n) | O(n log log n) | O(n log log n) | O(n) |
| Linear Sieve | O(n) | O(n) | O(n) | O(n) |

**Analysis:**
- The n log log n complexity comes from summing n/p for all primes p up to n
- This is because we mark n/2 + n/3 + n/5 + ... ≈ n log log n multiples
- Space is O(n) for the boolean array; can be reduced with bitwise storage

## Key Concepts

### Sieve Algorithm Logic
1. Create a boolean array of size n+1, initially all True
2. Mark 0 and 1 as not prime
3. For each number i from 2 to √n:
   - If i is still marked prime, mark all multiples of i as composite
   - Start marking from i² (smaller multiples already marked by smaller primes)

### Key Optimization: Starting from i²
When marking multiples of prime p, start from p² because:
- p × 2 was already marked when processing 2
- p × 3 was already marked when processing 3
- p × k for k < p was already marked when processing k

### Smallest Prime Factor (SPF) Sieve
A variation that stores the smallest prime factor for each number. This enables O(log n) factorization after O(n log log n) preprocessing.

## Implementation

```python
def sieve_of_eratosthenes(n: int) -> list[bool]:
    """
    Generate a boolean array where is_prime[i] indicates if i is prime.

    Args:
        n: Upper limit (inclusive)

    Returns:
        Boolean array of size n+1

    Example:
        >>> sieve = sieve_of_eratosthenes(10)
        >>> [i for i in range(11) if sieve[i]]
        [2, 3, 5, 7]
    """
    if n < 2:
        return [False] * (n + 1)

    is_prime = [True] * (n + 1)
    is_prime[0] = is_prime[1] = False

    # Only need to check up to sqrt(n)
    i = 2
    while i * i <= n:
        if is_prime[i]:
            # Mark multiples starting from i^2
            for j in range(i * i, n + 1, i):
                is_prime[j] = False
        i += 1

    return is_prime


def get_primes(n: int) -> list[int]:
    """
    Get list of all primes up to n.

    Example:
        >>> get_primes(20)
        [2, 3, 5, 7, 11, 13, 17, 19]
    """
    is_prime = sieve_of_eratosthenes(n)
    return [i for i in range(2, n + 1) if is_prime[i]]


def count_primes(n: int) -> int:
    """
    Count primes less than n.

    Example:
        >>> count_primes(10)  # 2, 3, 5, 7
        4
    """
    if n <= 2:
        return 0

    is_prime = sieve_of_eratosthenes(n - 1)
    return sum(is_prime)
```

### Variations

```python
def sieve_spf(n: int) -> list[int]:
    """
    Sieve that stores smallest prime factor for each number.
    Enables O(log n) factorization after O(n log log n) preprocessing.

    Example:
        >>> spf = sieve_spf(20)
        >>> spf[12]  # smallest prime factor of 12
        2
    """
    spf = list(range(n + 1))  # spf[i] = i initially

    i = 2
    while i * i <= n:
        if spf[i] == i:  # i is prime
            for j in range(i * i, n + 1, i):
                if spf[j] == j:  # not yet marked
                    spf[j] = i
        i += 1

    return spf


def factorize_with_spf(n: int, spf: list[int]) -> list[int]:
    """
    Factorize n in O(log n) using precomputed SPF.

    Example:
        >>> spf = sieve_spf(100)
        >>> factorize_with_spf(60, spf)
        [2, 2, 3, 5]
    """
    factors = []
    while n > 1:
        factors.append(spf[n])
        n //= spf[n]
    return factors


def sieve_count_prime_factors(n: int) -> list[int]:
    """
    Count distinct prime factors for each number up to n.

    Example:
        >>> counts = sieve_count_prime_factors(12)
        >>> counts[12]  # 12 = 2^2 * 3, has 2 distinct primes
        2
    """
    count = [0] * (n + 1)

    for i in range(2, n + 1):
        if count[i] == 0:  # i is prime
            for j in range(i, n + 1, i):
                count[j] += 1

    return count


def segmented_sieve(low: int, high: int) -> list[int]:
    """
    Find all primes in range [low, high] with O(sqrt(high)) space.
    Useful when range is large but window is small.

    Example:
        >>> segmented_sieve(10, 30)
        [11, 13, 17, 19, 23, 29]
    """
    import math

    limit = int(math.sqrt(high)) + 1
    base_primes = get_primes(limit)

    # Create sieve for the range
    size = high - low + 1
    is_prime = [True] * size

    # Mark 0 and 1 if in range
    if low == 0:
        is_prime[0] = False
    if low <= 1:
        is_prime[1 - low] = False

    # Mark composites
    for p in base_primes:
        # Find first multiple of p >= low
        start = max(p * p, ((low + p - 1) // p) * p)
        for j in range(start, high + 1, p):
            is_prime[j - low] = False

    return [i + low for i in range(size) if is_prime[i]]


def linear_sieve(n: int) -> tuple[list[int], list[int]]:
    """
    Linear sieve that visits each composite exactly once.
    Returns (primes, smallest_prime_factor).

    Time: O(n), better constant than standard sieve.
    """
    spf = [0] * (n + 1)
    primes = []

    for i in range(2, n + 1):
        if spf[i] == 0:
            spf[i] = i
            primes.append(i)

        # Mark composites
        for p in primes:
            if p > spf[i] or i * p > n:
                break
            spf[i * p] = p

    return primes, spf
```

## Common Patterns

### Pattern 1: Precompute for Multiple Queries
**When to use:** Multiple primality checks or factorizations

**Approach:**
1. Determine max value in queries
2. Precompute sieve once
3. Answer each query in O(1) or O(log n)

**Example problems:** Count primes in ranges, sum of prime factors

```python
class PrimeOracle:
    def __init__(self, max_n: int):
        self.is_prime = sieve_of_eratosthenes(max_n)
        self.spf = sieve_spf(max_n)

    def is_prime(self, n: int) -> bool:
        return self.is_prime[n]

    def factorize(self, n: int) -> list[int]:
        return factorize_with_spf(n, self.spf)
```

### Pattern 2: Prime Counting in Ranges
**When to use:** Counting primes in [L, R] for multiple queries

**Approach:**
1. Compute sieve
2. Build prefix sum array of prime counts
3. Answer range queries with prefix[R] - prefix[L-1]

**Example problems:** Range prime count, prime sum queries

```python
def prime_prefix_sum(n: int) -> list[int]:
    """Build prefix sum of prime counts."""
    is_prime = sieve_of_eratosthenes(n)
    prefix = [0] * (n + 2)
    for i in range(1, n + 1):
        prefix[i] = prefix[i - 1] + (1 if is_prime[i] else 0)
    return prefix

# Count primes in [L, R]: prefix[R] - prefix[L-1]
```

### Pattern 3: Modified Sieve for Other Properties
**When to use:** Computing phi, divisor count, divisor sum for all numbers

**Approach:**
1. Use sieve-like iteration
2. For each prime, update all its multiples
3. Use multiplicative property of the function

**Example problems:** Euler's totient, sum of divisors

```python
def sieve_euler_totient(n: int) -> list[int]:
    """Compute Euler's totient function for all numbers up to n."""
    phi = list(range(n + 1))  # phi[i] = i initially

    for i in range(2, n + 1):
        if phi[i] == i:  # i is prime
            for j in range(i, n + 1, i):
                phi[j] -= phi[j] // i

    return phi
```

### Pattern 4: Segmented Sieve for Large Ranges
**When to use:** Finding primes in [L, R] where L is large but R-L is small

**Approach:**
1. Generate base primes up to √R
2. Create small array for range [L, R]
3. Mark composites using base primes

**Example problems:** Count primes in large range, nth prime

## Interview Tips

### Questions to Ask the Interviewer
- What is the range of n? (determines if sieve fits in memory)
- How many queries will there be? (one-time vs. multiple queries)
- Do I need just primality or also factorization?
- Is space a concern? (segmented sieve vs. standard)

### Common Mistakes to Avoid
- Starting marking from i instead of i² (correct but slower)
- Off-by-one: sieve(n) should include n, so use size n+1
- Not handling edge cases: n < 2 has no primes
- Using float sqrt (use i * i <= n instead)

### Optimization Opportunities
- Only store odd numbers (halves space, 2 is special case)
- Use bitwise array (8x space reduction)
- Segmented sieve for large n with limited memory
- Cache-efficient blocking for very large sieves

### What Interviewers Look For
- Understanding of why the algorithm works
- Knowledge of the i² optimization
- Ability to extend sieve for related problems
- Space-time tradeoff awareness

## Corner Cases

- **n < 2:** No primes, return empty or all False
- **n = 2:** Only prime is 2
- **Large n:** May need segmented sieve if memory is limited
- **Range queries [L, R]:** Use segmented sieve when L is large
- **Multiple queries:** Precompute once, answer many times

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Count Primes | Medium | [LeetCode 204](https://leetcode.com/problems/count-primes) | Classic sieve application |
| Prime Arrangements | Easy | [LeetCode 1175](https://leetcode.com/problems/prime-arrangements) | Count primes + factorial |
| Closest Prime Numbers in Range | Medium | [LeetCode 2523](https://leetcode.com/problems/closest-prime-numbers-in-range) | Sieve + twin primes |
| Count Ways to Make Array With Product | Hard | [LeetCode 1735](https://leetcode.com/problems/count-ways-to-make-array-with-product) | SPF sieve + combinatorics |
| K-th Smallest Prime Fraction | Medium | [LeetCode 786](https://leetcode.com/problems/k-th-smallest-prime-fraction) | Primes + binary search |
| Prime Subtraction Operation | Medium | [LeetCode 2601](https://leetcode.com/problems/prime-subtraction-operation) | Greedy + prime list |

### Recommended Practice Order
1. Start with Count Primes to implement basic sieve
2. Move to Prime Arrangements to combine with other concepts
3. Challenge yourself with Count Ways to Make Array for SPF sieve application

## Related Topics

- [Prime Numbers](./02-prime-numbers.md) - Primality testing and factorization
- [Modular Arithmetic](./04-modular-arithmetic.md) - Primes in modular operations
- [Dynamic Programming](../13-dynamic-programming/README.md) - SPF sieve for counting problems
- [GCD and LCM](./01-gcd-lcm.md) - Using sieve for coprime queries
