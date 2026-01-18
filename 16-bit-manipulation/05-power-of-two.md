# Power of Two

## Overview

Checking whether a number is a power of two is one of the most elegant applications of bit manipulation. A power of two (1, 2, 4, 8, 16, ...) has a unique binary representation: exactly one bit is set to 1, with all other bits being 0. This property enables an O(1) check using a simple bit trick.

The insight is that for any power of two n, the number n-1 has all the bits below the single set bit flipped. When we AND these together, we get zero. For example, 8 = 1000 in binary, and 7 = 0111. Their AND is 0000. This works for all powers of two and only for powers of two (among positive integers).

This problem and its variations (power of three, power of four, etc.) appear frequently in coding interviews. They test fundamental understanding of binary representation and the ability to apply bit tricks elegantly.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Power of 2 check | O(1) | O(1) | O(1) | O(1) |
| Power of 4 check | O(1) | O(1) | O(1) | O(1) |
| Power of 3 check (math) | O(1) | O(1) | O(1) | O(1) |
| Nearest power of 2 | O(1) | O(1) | O(1) | O(1) |

**Analysis:**
- All operations use constant-time bit operations
- No loops or recursion needed
- No additional space required

## Key Concepts

### Binary Representation of Powers of Two

Powers of two have exactly one bit set:

```
2^0 = 1   = 00001
2^1 = 2   = 00010
2^2 = 4   = 00100
2^3 = 8   = 01000
2^4 = 16  = 10000
```

### The n & (n-1) Pattern

Subtracting 1 from a power of two flips all bits from the set bit rightward:

```
n     = 16 = 10000
n - 1 = 15 = 01111
n & (n-1)  = 00000  ← Zero means power of two!

Non-power of two:
n     = 12 = 01100
n - 1 = 11 = 01011
n & (n-1)  = 01000  ← Not zero!
```

### Powers of Four

Powers of four are powers of two where the single set bit is at an even position (0, 2, 4, 6, ...):

```
4^0 = 1   = 00001  (bit 0)
4^1 = 4   = 00100  (bit 2)
4^2 = 16  = 10000  (bit 4)
```

## Implementation

```python
def is_power_of_two(n: int) -> bool:
    """
    Check if n is a power of two.

    Uses the property that powers of two have exactly one bit set,
    and n & (n-1) clears the rightmost set bit.

    Args:
        n: Integer to check

    Returns:
        True if n is a positive power of two

    Example:
        >>> is_power_of_two(16)
        True
        >>> is_power_of_two(15)
        False
        >>> is_power_of_two(0)
        False
    """
    return n > 0 and (n & (n - 1)) == 0


def is_power_of_two_alternative(n: int) -> bool:
    """
    Alternative using the property that -n flips bits and adds 1.

    For power of two, n & (-n) equals n itself.
    """
    return n > 0 and (n & -n) == n


def is_power_of_four(n: int) -> bool:
    """
    Check if n is a power of four.

    Power of four must be:
    1. A power of two (one bit set)
    2. That bit is at an even position (0, 2, 4, ...)

    The mask 0x55555555 has 1s at even positions.

    Args:
        n: Integer to check

    Returns:
        True if n is a positive power of four

    Example:
        >>> is_power_of_four(16)
        True
        >>> is_power_of_four(8)
        False
    """
    # Check: positive, power of two, bit at even position
    return n > 0 and (n & (n - 1)) == 0 and (n & 0x55555555) != 0


def is_power_of_four_mod(n: int) -> bool:
    """
    Alternative: Power of 4 leaves remainder 1 when divided by 3.

    4^k = (3+1)^k ≡ 1 (mod 3)
    """
    return n > 0 and (n & (n - 1)) == 0 and n % 3 == 1


def is_power_of_three(n: int) -> bool:
    """
    Check if n is a power of three.

    Uses the property that 3^19 = 1162261467 is the largest power
    of 3 that fits in a signed 32-bit integer.
    If n divides this number evenly, n is a power of 3.

    Args:
        n: Integer to check

    Returns:
        True if n is a positive power of three

    Example:
        >>> is_power_of_three(27)
        True
        >>> is_power_of_three(45)
        False
    """
    return n > 0 and 1162261467 % n == 0


def is_power_of_three_loop(n: int) -> bool:
    """
    Loop-based approach for power of three.
    """
    if n <= 0:
        return False
    while n % 3 == 0:
        n //= 3
    return n == 1


def nearest_power_of_two(n: int) -> int:
    """
    Find the nearest power of two >= n.

    Args:
        n: Positive integer

    Returns:
        Smallest power of two >= n

    Example:
        >>> nearest_power_of_two(5)
        8
        >>> nearest_power_of_two(8)
        8
    """
    if n <= 0:
        return 1
    if is_power_of_two(n):
        return n

    # Find position of highest set bit and round up
    n -= 1
    n |= n >> 1
    n |= n >> 2
    n |= n >> 4
    n |= n >> 8
    n |= n >> 16
    return n + 1


def largest_power_of_two_less_than(n: int) -> int:
    """
    Find the largest power of two strictly less than n.

    Example:
        >>> largest_power_of_two_less_than(10)
        8
        >>> largest_power_of_two_less_than(8)
        4
    """
    if n <= 1:
        return 0

    n = n - 1  # Make it strictly less than
    n |= n >> 1
    n |= n >> 2
    n |= n >> 4
    n |= n >> 8
    n |= n >> 16
    return (n + 1) >> 1


def floor_power_of_two(n: int) -> int:
    """
    Find the largest power of two <= n.

    Example:
        >>> floor_power_of_two(10)
        8
        >>> floor_power_of_two(8)
        8
    """
    if n <= 0:
        return 0

    n |= n >> 1
    n |= n >> 2
    n |= n >> 4
    n |= n >> 8
    n |= n >> 16
    return (n + 1) >> 1


def ceil_power_of_two(n: int) -> int:
    """
    Find the smallest power of two >= n.

    Example:
        >>> ceil_power_of_two(10)
        16
        >>> ceil_power_of_two(8)
        8
    """
    return nearest_power_of_two(n)
```

### Variations

```python
def count_powers_of_two_in_range(low: int, high: int) -> int:
    """
    Count powers of two in range [low, high].

    Example:
        >>> count_powers_of_two_in_range(1, 16)
        5  # 1, 2, 4, 8, 16
    """
    if high < 1:
        return 0

    low = max(low, 1)

    # Find log2 of bounds
    count = 0
    power = 1
    while power <= high:
        if power >= low:
            count += 1
        power *= 2

    return count


def divide_by_power_of_two(n: int, k: int) -> int:
    """
    Divide n by 2^k using right shift.

    Example:
        >>> divide_by_power_of_two(100, 3)  # 100 / 8 = 12
        12
    """
    return n >> k


def multiply_by_power_of_two(n: int, k: int) -> int:
    """
    Multiply n by 2^k using left shift.

    Example:
        >>> multiply_by_power_of_two(5, 3)  # 5 * 8 = 40
        40
    """
    return n << k


def is_power_of_k(n: int, k: int) -> bool:
    """
    Check if n is a power of k (general case).

    Args:
        n: Number to check
        k: Base (must be > 1)

    Returns:
        True if n = k^m for some non-negative integer m

    Example:
        >>> is_power_of_k(125, 5)
        True
    """
    if n <= 0 or k <= 1:
        return False
    while n % k == 0:
        n //= k
    return n == 1


def highest_power_of_two_dividing(n: int) -> int:
    """
    Find the highest power of 2 that divides n.

    Uses n & (-n) to isolate rightmost set bit.

    Example:
        >>> highest_power_of_two_dividing(24)  # 24 = 8 * 3
        8
    """
    if n == 0:
        return 0
    return n & (-n)
```

## Common Patterns

### Pattern 1: Single Bit Check with n & (n-1)
**When to use:** Verify exactly one bit is set

**Approach:**
1. Check n > 0 (exclude 0 and negatives)
2. Check n & (n-1) == 0
3. True means exactly one bit set

**Example problems:** Power of Two, Is Binary Number valid

### Pattern 2: Bit Position Check with Mask
**When to use:** Verify the set bit is in specific positions

**Approach:**
1. First verify it's a power of two
2. AND with a mask having 1s at valid positions
3. Non-zero result means bit is at valid position

**Example problems:** Power of Four (even positions)

### Pattern 3: Bit Smearing for Nearest Power
**When to use:** Round up to next power of two

**Approach:**
1. Decrement n by 1
2. OR with right-shifted versions (1, 2, 4, 8, 16 positions)
3. Add 1 to get next power of two

**Example problems:** Memory allocation, hash table sizing

### Pattern 4: Modular Arithmetic for Non-Powers of Two
**When to use:** Check powers of bases that aren't 2

**Approach:**
1. For power of 3: use largest power of 3 that fits, check divisibility
2. For general k: loop dividing by k until remainder or 1

**Example problems:** Power of Three, Power of Any Base

## Interview Tips

### Questions to Ask the Interviewer
- Should I handle n = 0? (Usually return False)
- What about negative numbers?
- Is n guaranteed to fit in 32/64 bits?
- Is there a constraint on using loops or recursion?

### Common Mistakes to Avoid
- **Forgetting n > 0 check**: 0 & (0-1) = 0 but 0 is not a power of 2
- **Wrong operator precedence**: `n > 0 && n & (n-1) == 0` vs `n > 0 && (n & (n-1)) == 0`
- **Confusion about power of 4 mask**: 0x55555555 for 32-bit, different for 64-bit
- **Integer overflow**: When computing nearest power of 2 for large n

### Optimization Opportunities
- Use bit operations instead of loops or log
- For power of 3, use modular arithmetic instead of loop
- Use built-in bit_length() in Python for log2

### What Interviewers Look For
- Knowledge of the n & (n-1) trick
- Understanding of why it works
- Ability to extend to power of 4 and other variations
- Clean handling of edge cases (0, 1, negative)

## Corner Cases

- **Zero**: Not a power of any positive integer
- **One**: Is 2^0, 3^0, 4^0, etc. (power of everything)
- **Negative numbers**: Never powers of two in standard definition
- **Large numbers**: May need to handle overflow in some languages
- **Power of 1**: Every positive integer is a "power of 1"

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Power of Two | Easy | [LeetCode 231](https://leetcode.com/problems/power-of-two) | Classic bit trick |
| Power of Three | Easy | [LeetCode 326](https://leetcode.com/problems/power-of-three) | Modular approach |
| Power of Four | Easy | [LeetCode 342](https://leetcode.com/problems/power-of-four) | Bit position check |
| Count Primes | Medium | [LeetCode 204](https://leetcode.com/problems/count-primes) | Related to powers |
| Smallest Power of 2 >= N | N/A | Common interview | Bit smearing |

### Recommended Practice Order
1. Start with Power of Two for the basic trick
2. Move to Power of Four to add position checking
3. Try Power of Three for modular approach

## Related Topics

- [Bit Basics](./01-bit-basics.md) - Fundamental operators
- [Common Bit Tricks](./02-common-bit-tricks.md) - Related bit tricks
- [Counting Bits](./04-counting-bits.md) - Hamming weight concepts
- [Math and Number Theory](../17-math-and-number-theory/README.md) - Number properties
