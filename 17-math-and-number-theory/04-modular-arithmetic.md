# Modular Arithmetic

## Overview

Modular arithmetic is a system of arithmetic for integers where numbers "wrap around" after reaching a certain value called the modulus. If we're working modulo m, then a mod m gives the remainder when a is divided by m. This concept is fundamental in cryptography, hashing, and solving problems involving very large numbers.

In interviews, modular arithmetic appears whenever the problem statement says "return the answer modulo 10^9 + 7" (a common prime modulus). This constraint indicates that intermediate results may overflow standard integer types, and you need to apply modular properties at each step to keep numbers manageable.

Understanding modular arithmetic is essential for problems involving counting, combinatorics, and number theory. The key insight is that many operations—addition, subtraction, multiplication, and even exponentiation—can be performed modulo m at each step without affecting the final result.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Modular Addition | O(1) | O(1) | O(1) | O(1) |
| Modular Multiplication | O(1) | O(1) | O(1) | O(1) |
| Modular Exponentiation | O(log exp) | O(log exp) | O(log exp) | O(1) iterative, O(log exp) recursive |
| Modular Inverse (Fermat) | O(log m) | O(log m) | O(log m) | O(1) |
| Modular Inverse (Ext. GCD) | O(log m) | O(log m) | O(log m) | O(log m) |

**Analysis:**
- Basic operations are O(1) with constant overhead
- Exponentiation uses binary exponentiation, reducing exp by half each iteration
- Inverse computation requires modular exponentiation or extended GCD

## Key Concepts

### Modular Arithmetic Properties
```
(a + b) mod m = ((a mod m) + (b mod m)) mod m
(a - b) mod m = ((a mod m) - (b mod m) + m) mod m
(a × b) mod m = ((a mod m) × (b mod m)) mod m
```

Note: Division does NOT follow this pattern. For (a / b) mod m, we need the modular inverse.

### Modular Inverse
The modular inverse of a modulo m (written a⁻¹ mod m) is a number x such that:
```
(a × x) mod m = 1
```
The inverse exists if and only if GCD(a, m) = 1.

For prime m, by Fermat's Little Theorem:
```
a⁻¹ ≡ a^(m-2) (mod m)
```

### Binary Exponentiation
To compute a^n mod m efficiently:
- If n is even: a^n = (a^(n/2))^2
- If n is odd: a^n = a × a^(n-1)

This reduces O(n) multiplications to O(log n).

### Why 10^9 + 7?
- It's prime (enables modular inverse via Fermat)
- Large enough to reduce collision probability
- Fits in 32-bit signed integer
- (10^9+7)^2 fits in 64-bit integer (important for multiplication)

## Implementation

```python
MOD = 10**9 + 7

def mod_add(a: int, b: int, m: int = MOD) -> int:
    """
    Modular addition: (a + b) % m

    Example:
        >>> mod_add(5, 8, 7)
        6
    """
    return (a % m + b % m) % m


def mod_sub(a: int, b: int, m: int = MOD) -> int:
    """
    Modular subtraction: (a - b) % m
    Handles negative results correctly.

    Example:
        >>> mod_sub(3, 8, 7)
        2  # (3 - 8) mod 7 = -5 mod 7 = 2
    """
    return (a % m - b % m + m) % m


def mod_mul(a: int, b: int, m: int = MOD) -> int:
    """
    Modular multiplication: (a * b) % m

    Example:
        >>> mod_mul(5, 8, 7)
        5
    """
    return (a % m * b % m) % m


def mod_pow(base: int, exp: int, m: int = MOD) -> int:
    """
    Fast modular exponentiation: (base^exp) % m
    Uses binary exponentiation for O(log exp) complexity.

    Args:
        base: The base number
        exp: The exponent (must be non-negative)
        m: The modulus

    Returns:
        (base^exp) % m

    Example:
        >>> mod_pow(2, 10, 1000)
        24  # 1024 % 1000
    """
    if exp < 0:
        raise ValueError("Exponent must be non-negative")

    result = 1
    base = base % m

    while exp > 0:
        if exp & 1:  # If exp is odd
            result = (result * base) % m
        exp >>= 1
        base = (base * base) % m

    return result


def mod_inverse(a: int, m: int = MOD) -> int:
    """
    Modular inverse using Fermat's Little Theorem.
    Only works when m is prime.

    Returns x such that (a * x) % m = 1

    Example:
        >>> mod_inverse(3, 7)
        5  # Because 3 * 5 = 15 ≡ 1 (mod 7)
    """
    return mod_pow(a, m - 2, m)


def mod_div(a: int, b: int, m: int = MOD) -> int:
    """
    Modular division: (a / b) % m
    Requires m to be prime.

    Example:
        >>> mod_div(6, 3, 7)
        2
    """
    return mod_mul(a, mod_inverse(b, m), m)
```

### Variations

```python
def mod_inverse_ext_gcd(a: int, m: int) -> int:
    """
    Modular inverse using Extended Euclidean Algorithm.
    Works for any m where gcd(a, m) = 1.
    """
    def extended_gcd(a: int, b: int) -> tuple[int, int, int]:
        if b == 0:
            return a, 1, 0
        gcd, x1, y1 = extended_gcd(b, a % b)
        return gcd, y1, x1 - (a // b) * y1

    gcd, x, _ = extended_gcd(a % m, m)
    if gcd != 1:
        raise ValueError(f"Inverse doesn't exist: gcd({a}, {m}) = {gcd}")
    return (x % m + m) % m


def mod_pow_recursive(base: int, exp: int, m: int) -> int:
    """Recursive binary exponentiation."""
    if exp == 0:
        return 1

    half = mod_pow_recursive(base, exp // 2, m)
    half_squared = (half * half) % m

    if exp % 2 == 1:
        return (half_squared * base) % m
    return half_squared


def precompute_factorials(n: int, m: int = MOD) -> tuple[list[int], list[int]]:
    """
    Precompute factorials and inverse factorials for nCr queries.

    Returns:
        (fact, inv_fact) where fact[i] = i! % m, inv_fact[i] = (i!)^(-1) % m
    """
    fact = [1] * (n + 1)
    for i in range(1, n + 1):
        fact[i] = (fact[i - 1] * i) % m

    # Compute inverse of n! then work backwards
    inv_fact = [1] * (n + 1)
    inv_fact[n] = mod_pow(fact[n], m - 2, m)
    for i in range(n - 1, -1, -1):
        inv_fact[i] = (inv_fact[i + 1] * (i + 1)) % m

    return fact, inv_fact


def nCr_mod(n: int, r: int, fact: list[int], inv_fact: list[int],
            m: int = MOD) -> int:
    """
    Compute nCr % m using precomputed factorials.

    Example:
        >>> fact, inv_fact = precompute_factorials(100)
        >>> nCr_mod(10, 3, fact, inv_fact)
        120
    """
    if r < 0 or r > n:
        return 0
    return (fact[n] * inv_fact[r] % m) * inv_fact[n - r] % m


# Python's built-in pow is optimized for modular exponentiation
def native_mod_pow(base: int, exp: int, m: int) -> int:
    """Use Python's built-in three-argument pow."""
    return pow(base, exp, m)
```

## Common Patterns

### Pattern 1: Keeping Results in Range
**When to use:** Any computation that might overflow, "return answer mod 10^9+7"

**Approach:**
1. Apply mod after every operation
2. Handle subtraction carefully (add m before mod)

**Example problems:** Counting paths, number of ways, sum of products

```python
def sum_of_products_mod(arr: list[int], m: int = MOD) -> int:
    """Sum of all pairwise products, mod m."""
    total = 0
    prefix_sum = 0
    for x in arr:
        total = (total + prefix_sum * x) % m
        prefix_sum = (prefix_sum + x) % m
    return total
```

### Pattern 2: Computing Large Combinations
**When to use:** nCr for large n, counting problems

**Approach:**
1. Precompute factorials and inverse factorials
2. Use nCr = n! / (r! × (n-r)!)

**Example problems:** Paths in grid, choose k elements, Pascal's triangle

### Pattern 3: Matrix Exponentiation
**When to use:** Linear recurrences like Fibonacci with huge n

**Approach:**
1. Express recurrence as matrix multiplication
2. Use binary exponentiation on the matrix
3. Apply mod at each matrix multiplication

**Example problems:** Fibonacci, count paths of length k, linear recurrence

```python
def matrix_mult(A: list[list[int]], B: list[list[int]], m: int = MOD) -> list[list[int]]:
    """Multiply two matrices mod m."""
    n = len(A)
    result = [[0] * n for _ in range(n)]
    for i in range(n):
        for j in range(n):
            for k in range(n):
                result[i][j] = (result[i][j] + A[i][k] * B[k][j]) % m
    return result


def matrix_pow(M: list[list[int]], p: int, m: int = MOD) -> list[list[int]]:
    """Compute M^p mod m using binary exponentiation."""
    n = len(M)
    result = [[1 if i == j else 0 for j in range(n)] for i in range(n)]  # Identity

    while p > 0:
        if p & 1:
            result = matrix_mult(result, M, m)
        M = matrix_mult(M, M, m)
        p >>= 1

    return result
```

### Pattern 4: Modular Inverse for Division
**When to use:** Dividing under modular arithmetic

**Approach:**
1. Compute inverse using Fermat's theorem (if mod is prime)
2. Multiply by inverse instead of dividing

**Example problems:** Probability mod p, expected value, division in mod space

## Interview Tips

### Questions to Ask the Interviewer
- Is the modulus guaranteed to be prime? (affects inverse computation)
- What is the range of inputs? (determines if precomputation helps)
- Are there multiple operations, or just one result? (precompute vs. on-the-fly)

### Common Mistakes to Avoid
- Forgetting to mod after each operation (overflow)
- Using simple subtraction without adding m (negative remainders)
- Trying to compute inverse when gcd(a, m) ≠ 1
- Using float division instead of modular inverse

### Optimization Opportunities
- Precompute factorials for multiple nCr queries
- Use Python's built-in `pow(a, b, m)` which is optimized
- For many inverses of 1..n, use linear precomputation
- Cache frequently used values

### What Interviewers Look For
- Understanding of why we mod at each step
- Correct handling of subtraction (negative numbers)
- Knowledge of modular inverse and when it's needed
- Clean implementation of binary exponentiation

## Corner Cases

- **Zero base:** 0^n = 0 for n > 0, 0^0 is typically defined as 1
- **Zero exponent:** a^0 = 1
- **Modulus 1:** Everything is 0 mod 1
- **Negative numbers:** Need careful handling; normalize before operations
- **Overflow in intermediate steps:** Always mod after each multiplication
- **Inverse of 0:** Does not exist
- **Non-prime modulus:** Inverse exists only if gcd(a, m) = 1

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Pow(x, n) | Medium | [LeetCode 50](https://leetcode.com/problems/powx-n) | Binary exponentiation basics |
| Super Pow | Medium | [LeetCode 372](https://leetcode.com/problems/super-pow) | Modular exponentiation |
| Unique Paths | Medium | [LeetCode 62](https://leetcode.com/problems/unique-paths) | nCr with mod |
| Knight Probability in Chessboard | Medium | [LeetCode 688](https://leetcode.com/problems/knight-probability-in-chessboard) | Probability with mod |
| Count Vowels Permutation | Hard | [LeetCode 1220](https://leetcode.com/problems/count-vowels-permutation) | Matrix exponentiation |
| Count All Valid Pickup and Delivery Options | Hard | [LeetCode 1359](https://leetcode.com/problems/count-all-valid-pickup-and-delivery-options) | Factorial with mod |

### Recommended Practice Order
1. Start with Pow(x, n) to understand binary exponentiation
2. Move to Unique Paths to practice nCr computation
3. Challenge yourself with Count Vowels Permutation for matrix exponentiation

## Related Topics

- [GCD and LCM](./01-gcd-lcm.md) - Extended GCD for modular inverse
- [Combinatorics](./05-combinatorics.md) - nCr with modular arithmetic
- [Prime Numbers](./02-prime-numbers.md) - Prime modulus for Fermat's theorem
- [Dynamic Programming](../13-dynamic-programming/README.md) - Counting problems with mod
