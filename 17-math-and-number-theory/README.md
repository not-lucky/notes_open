# Math and Number Theory

Math and number theory form the foundation of many algorithmic problems. These topics cover essential mathematical concepts frequently tested in technical interviews, from computing GCD and LCM to modular arithmetic, combinatorics, and basic geometry. Understanding these concepts helps solve optimization problems and recognize patterns that simplify complex computations.

## Prerequisites

Before studying math and number theory, ensure you understand:
- [Big-O Notation](../01-fundamentals/01-big-o-notation.md)
- [Time Complexity](../01-fundamentals/02-time-complexity.md)
- Basic arithmetic operations and properties

## Core Mathematical Operations

| Operation | Description | Common Algorithm | Time Complexity |
|-----------|-------------|------------------|-----------------|
| GCD | Greatest Common Divisor | Euclidean Algorithm | O(log(min(a,b))) |
| LCM | Least Common Multiple | a * b / gcd(a,b) | O(log(min(a,b))) |
| Primality Test | Check if prime | Trial Division / Miller-Rabin | O(√n) / O(k log³n) |
| Modular Exponentiation | (base^exp) % mod | Binary Exponentiation | O(log exp) |
| nCr | Combinations | Pascal's Triangle / Formula | O(min(r, n-r)) |

## Topics in This Category

### Fundamentals (Topics 01-03)
| # | Topic | Description |
|---|-------|-------------|
| 01 | [GCD and LCM](./01-gcd-lcm.md) | Euclidean algorithm and applications |
| 02 | [Prime Numbers](./02-prime-numbers.md) | Primality testing, factorization |
| 03 | [Sieve of Eratosthenes](./03-sieve-of-eratosthenes.md) | Generate primes efficiently |

### Modular Arithmetic and Combinatorics (Topics 04-05)
| # | Topic | Description |
|---|-------|-------------|
| 04 | [Modular Arithmetic](./04-modular-arithmetic.md) | Mod properties, fast exponentiation |
| 05 | [Combinatorics](./05-combinatorics.md) | nCr, nPr, Pascal's triangle |

### Number Properties (Topics 06-08)
| # | Topic | Description |
|---|-------|-------------|
| 06 | [Factorial and Trailing Zeros](./06-factorial-trailing-zeros.md) | Count trailing zeros in n! |
| 07 | [Integer Operations](./07-integer-operations.md) | Reverse integer, palindrome number |
| 08 | [Random Algorithms](./08-random-algorithms.md) | Reservoir sampling, shuffle |

### Applied Math (Topics 09-10)
| # | Topic | Description |
|---|-------|-------------|
| 09 | [Geometry Basics](./09-geometry-basics.md) | Distance, area, line intersection |
| 10 | [Number Representation](./10-number-representation.md) | Roman to integer, Excel columns |

## Learning Path

### Day 1: Foundations
1. Start with [GCD and LCM](./01-gcd-lcm.md) to understand the Euclidean algorithm
2. Learn [Prime Numbers](./02-prime-numbers.md) for primality testing and factorization

### Day 2: Prime Generation and Modular Math
3. Study [Sieve of Eratosthenes](./03-sieve-of-eratosthenes.md) for efficient prime generation
4. Master [Modular Arithmetic](./04-modular-arithmetic.md) for handling large numbers

### Day 3: Counting and Number Properties
5. Learn [Combinatorics](./05-combinatorics.md) for counting problems
6. Study [Factorial and Trailing Zeros](./06-factorial-trailing-zeros.md) for factorial analysis

### Day 4: Integer and Random Operations
7. Practice [Integer Operations](./07-integer-operations.md) for common number manipulations
8. Study [Random Algorithms](./08-random-algorithms.md) for randomized solutions

### Day 5: Applied Math
9. Learn [Geometry Basics](./09-geometry-basics.md) for spatial problems
10. Master [Number Representation](./10-number-representation.md) for conversion problems

## Common Math Patterns in Interviews

| Pattern | Example Problems | Key Insight |
|---------|------------------|-------------|
| GCD/LCM | Fraction Simplification | gcd(a, b) = gcd(b, a % b) |
| Modular Arithmetic | Large Exponents | (a * b) % m = ((a % m) * (b % m)) % m |
| Prime Factorization | Count Divisors | Iterate up to √n |
| Counting | Unique Paths | nCr = n! / (r! * (n-r)!) |
| Trailing Zeros | Factorial Analysis | Count factors of 5 in n! |

## Python-Specific Considerations

Python provides excellent support for mathematical operations:

```python
import math

# GCD and LCM (Python 3.9+)
gcd = math.gcd(48, 18)        # 6
lcm = math.lcm(4, 6)          # 12

# For earlier versions
def lcm(a, b):
    return a * b // math.gcd(a, b)

# Python handles arbitrary precision integers
factorial_100 = math.factorial(100)  # No overflow!

# Modular exponentiation (built-in)
result = pow(2, 100, 10**9 + 7)  # (2^100) % (10^9 + 7)

# Combinatorics (Python 3.8+)
from math import comb, perm
combinations = comb(10, 3)  # 120
permutations = perm(10, 3)  # 720
```

## Overflow Handling in Python

Unlike languages like Java or C++, Python integers have unlimited precision. However, you still need to consider:

```python
# Python handles large numbers natively
big_num = 10**1000  # Works fine!

# For modular arithmetic, always mod at each step to avoid slowdown
MOD = 10**9 + 7

def mod_multiply(a, b):
    return (a % MOD * b % MOD) % MOD

# When working with floating-point, be careful of precision
# Use integer division when possible
# floor_div = a // b (integer division)
# not: int(a / b) (may lose precision for large numbers)
```

## Common Interview Math Tricks

### Divisibility Rules
- Divisible by 2: Last digit is even
- Divisible by 3: Sum of digits divisible by 3
- Divisible by 5: Last digit is 0 or 5
- Divisible by 9: Sum of digits divisible by 9

### Quick Calculations
```python
# Check if power of 2
def is_power_of_2(n):
    return n > 0 and (n & (n - 1)) == 0

# Count set bits
def count_bits(n):
    return bin(n).count('1')

# Integer square root
def isqrt(n):
    return int(n ** 0.5)  # or use math.isqrt(n) in Python 3.8+
```

## When to Use Math Approaches

### Math Solutions Shine When
1. **Optimization**: Direct formula vs iteration
2. **Large inputs**: Modular arithmetic prevents overflow
3. **Counting problems**: Combinatorics gives O(1) or O(n) solutions
4. **Number theory**: Prime-based problems need mathematical insights

### Consider Alternatives When
1. Problem requires iteration through all possibilities anyway
2. Mathematical formula is complex and error-prone
3. Simpler simulation approach works within constraints

## Interview Strategy

### Recognizing Math Problems
1. Keywords: "count", "divide", "remainder", "prime", "factorial"
2. Problems involving very large numbers
3. Questions about number patterns or sequences
4. Optimization problems with mathematical structure

### Problem-Solving Framework
1. **Identify pattern**: What mathematical concept applies?
2. **Handle edge cases**: 0, 1, negative numbers, overflow
3. **Simplify**: Can a formula replace iteration?
4. **Verify**: Test with small examples

## Complexity Reference

| Problem | Time | Space | Key Insight |
|---------|------|-------|-------------|
| GCD (Euclidean) | O(log min(a,b)) | O(1) | Repeated modulo |
| Prime Check | O(√n) | O(1) | Check up to sqrt |
| Sieve of Eratosthenes | O(n log log n) | O(n) | Mark multiples |
| Modular Exponentiation | O(log exp) | O(1) | Binary method |
| nCr (Pascal) | O(n²) build / O(1) query | O(n²) | Dynamic programming |

## Related Categories

- [Dynamic Programming](../13-dynamic-programming/README.md) - Often uses math patterns
- [Bit Manipulation](../16-bit-manipulation/README.md) - Binary representations
- [Arrays](../02-arrays/README.md) - Counting and prefix sums
- [Searching](../12-searching/README.md) - Binary search for math bounds
