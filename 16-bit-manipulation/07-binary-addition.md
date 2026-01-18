# Binary Addition

## Overview

Binary addition without using arithmetic operators is a classic bit manipulation problem that demonstrates the power of bitwise operations. By using XOR for sum and AND + shift for carry, we can add two numbers using only bit operations. This technique is fundamental to understanding how computers actually perform arithmetic at the hardware level.

The key insight is that addition can be decomposed into two parts: the sum without carrying (computed by XOR) and the carry (computed by AND, then shifted left). These are applied repeatedly until no carry remains. This is exactly how hardware adders work, making this problem both practically relevant and theoretically interesting.

This problem is an interview favorite because it tests understanding of binary arithmetic, bitwise operators, and iterative algorithm design. It appears frequently at companies like Google, Amazon, and Microsoft, often as a warm-up to more complex bit manipulation problems.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Add two integers | O(1) | O(1) | O(log n) | O(1) |
| Subtract | O(1) | O(1) | O(log n) | O(1) |
| Multiply | O(log n) | O(log n) | O((log n)^2) | O(1) |
| Divide | O(log n) | O(log n) | O(log n) | O(1) |

**Analysis:**
- For fixed-width integers (32/64 bit), all operations are O(1)
- The worst case is O(log n) iterations where n is the magnitude
- In practice, carry propagation is limited by bit width

## Key Concepts

### XOR as Addition Without Carry

XOR gives the sum of two bits without considering carry:

```
0 + 0 = 0  |  0 ^ 0 = 0
0 + 1 = 1  |  0 ^ 1 = 1
1 + 0 = 1  |  1 ^ 0 = 1
1 + 1 = 0  |  1 ^ 1 = 0  (sum is 0, carry is 1)
```

### AND + Shift as Carry

AND identifies where carries occur, shift moves them to the correct position:

```
1 + 1 = 10 (binary)
1 & 1 = 1 (carry exists at this position)
(1 & 1) << 1 = 10 (carry moved to next position)
```

### The Addition Algorithm

```
To compute a + b:
1. sum = a XOR b (addition without carry)
2. carry = (a AND b) << 1 (carry shifted left)
3. If carry != 0, repeat with a = sum, b = carry
4. Return sum when carry is 0
```

Visual example:
```
  5 + 3 = 8

  a = 101 (5)
  b = 011 (3)

  Iteration 1:
    sum   = 101 ^ 011 = 110 (6)
    carry = (101 & 011) << 1 = 001 << 1 = 010 (2)

  Iteration 2:
    a = 110, b = 010
    sum   = 110 ^ 010 = 100 (4)
    carry = (110 & 010) << 1 = 010 << 1 = 100 (4)

  Iteration 3:
    a = 100, b = 100
    sum   = 100 ^ 100 = 000 (0)
    carry = (100 & 100) << 1 = 100 << 1 = 1000 (8)

  Iteration 4:
    a = 000, b = 1000
    sum   = 000 ^ 1000 = 1000 (8)
    carry = (000 & 1000) << 1 = 0

  Result: 8
```

## Implementation

```python
def add_binary_numbers(a: int, b: int) -> int:
    """
    Add two integers without using + or - operators.

    Uses XOR for sum without carry, AND + shift for carry.

    Args:
        a: First integer
        b: Second integer

    Returns:
        Sum of a and b

    Example:
        >>> add_binary_numbers(5, 3)
        8
    """
    # Mask for 32-bit integer (for handling negatives in Python)
    MASK = 0xFFFFFFFF
    MAX_INT = 0x7FFFFFFF

    while b != 0:
        # Sum without carry
        sum_without_carry = (a ^ b) & MASK
        # Carry (shifted left)
        carry = ((a & b) << 1) & MASK
        # Prepare for next iteration
        a = sum_without_carry
        b = carry

    # Handle negative result (Python-specific)
    if a > MAX_INT:
        a = ~(a ^ MASK)

    return a


def add_simple(a: int, b: int) -> int:
    """
    Simple addition for positive integers.

    Example:
        >>> add_simple(10, 20)
        30
    """
    while b:
        carry = a & b
        a = a ^ b
        b = carry << 1
    return a


def subtract(a: int, b: int) -> int:
    """
    Subtract b from a without using - operator.

    Uses the identity: a - b = a + (-b) = a + (~b + 1)

    Args:
        a: First integer
        b: Second integer

    Returns:
        a - b

    Example:
        >>> subtract(10, 3)
        7
    """
    # -b = ~b + 1 (two's complement negation)
    neg_b = add_binary_numbers(~b, 1)
    return add_binary_numbers(a, neg_b)


def negate(n: int) -> int:
    """
    Negate a number without using - operator.

    Uses two's complement: -n = ~n + 1

    Example:
        >>> negate(5)
        -5
    """
    return add_binary_numbers(~n, 1)


def multiply(a: int, b: int) -> int:
    """
    Multiply two integers using bit operations.

    Uses repeated addition with shifting (Russian Peasant method).

    Args:
        a: First integer
        b: Second integer

    Returns:
        a * b

    Example:
        >>> multiply(6, 7)
        42
    """
    # Handle signs
    negative = (a < 0) ^ (b < 0)
    a, b = abs(a), abs(b)

    result = 0
    while b:
        # If b is odd, add a to result
        if b & 1:
            result = add_binary_numbers(result, a)
        # Double a, halve b
        a <<= 1
        b >>= 1

    return negate(result) if negative else result


def divide(dividend: int, divisor: int) -> int:
    """
    Divide two integers using bit operations.

    Uses repeated subtraction with bit shifting.

    Args:
        dividend: Number to divide
        divisor: Number to divide by

    Returns:
        dividend // divisor (truncated toward zero)

    Example:
        >>> divide(43, 8)
        5
    """
    if divisor == 0:
        raise ValueError("Division by zero")

    # Handle signs
    negative = (dividend < 0) ^ (divisor < 0)
    dividend, divisor = abs(dividend), abs(divisor)

    quotient = 0
    temp = 0

    # Process from most significant bit
    for i in range(31, -1, -1):
        # Shift temp left and add next bit of dividend
        temp = (temp << 1) | ((dividend >> i) & 1)

        if temp >= divisor:
            temp = subtract(temp, divisor)
            quotient |= (1 << i)

    return negate(quotient) if negative else quotient


def add_binary_strings(a: str, b: str) -> str:
    """
    Add two binary strings.

    Args:
        a: Binary string (e.g., "11")
        b: Binary string (e.g., "1")

    Returns:
        Sum as binary string

    Example:
        >>> add_binary_strings("11", "1")
        '100'
    """
    result = []
    carry = 0
    i, j = len(a) - 1, len(b) - 1

    while i >= 0 or j >= 0 or carry:
        total = carry
        if i >= 0:
            total += int(a[i])
            i -= 1
        if j >= 0:
            total += int(b[j])
            j -= 1

        result.append(str(total % 2))
        carry = total // 2

    return ''.join(reversed(result))
```

### Variations

```python
def recursive_add(a: int, b: int) -> int:
    """
    Recursive version of binary addition.
    """
    if b == 0:
        return a
    return recursive_add(a ^ b, (a & b) << 1)


def add_with_mask_32bit(a: int, b: int) -> int:
    """
    32-bit addition handling Python's arbitrary precision.
    """
    MASK = 0xFFFFFFFF
    while b & MASK:
        carry = (a & b) << 1
        a = a ^ b
        b = carry
    return (a & MASK) if b > 0 else a


def increment(n: int) -> int:
    """
    Add 1 to a number without using + operator.

    Example:
        >>> increment(5)
        6
    """
    # Find rightmost 0, flip it and all 1s to its right
    mask = 1
    while n & mask:
        n ^= mask
        mask <<= 1
    return n | mask


def decrement(n: int) -> int:
    """
    Subtract 1 from a number without using - operator.

    Example:
        >>> decrement(6)
        5
    """
    # Find rightmost 1, flip it and all 0s to its right
    mask = 1
    while not (n & mask):
        n ^= mask
        mask <<= 1
    return n ^ mask


def get_absolute(n: int) -> int:
    """
    Get absolute value without branching.

    Uses the property that for negative n in two's complement,
    we can XOR with sign bit mask and subtract sign bit.
    """
    mask = n >> 31  # All 1s if negative, all 0s if positive
    return (n + mask) ^ mask
```

## Common Patterns

### Pattern 1: XOR + AND Iteration
**When to use:** Add two numbers without arithmetic operators

**Approach:**
1. XOR gives sum without carry
2. AND identifies carry positions
3. Shift carry left
4. Repeat until no carry

**Example problems:** Sum of Two Integers, Add Binary

### Pattern 2: Two's Complement Negation
**When to use:** Subtract or negate without minus operator

**Approach:**
1. Negate: `~n + 1`
2. Subtract: `a + (~b + 1)`
3. Handle using the addition algorithm

**Example problems:** Subtract without operator, Absolute value

### Pattern 3: Shift and Add Multiplication
**When to use:** Multiply without * operator

**Approach:**
1. While b > 0:
   - If b is odd, add a to result
   - Double a (left shift)
   - Halve b (right shift)

**Example problems:** Multiply without operator, Russian Peasant

### Pattern 4: Bit-by-bit Division
**When to use:** Divide without / operator

**Approach:**
1. Find how many times shifted divisor fits
2. Subtract and record quotient bits
3. Work from MSB to LSB

**Example problems:** Divide Two Integers

## Interview Tips

### Questions to Ask the Interviewer
- Should I handle negative numbers?
- What's the range of inputs? (32-bit, 64-bit?)
- Should I handle overflow?
- Can I assume both inputs are valid integers?

### Common Mistakes to Avoid
- **Infinite loop with negatives**: Python integers are infinite, need masking
- **Wrong precedence**: XOR has lower precedence than comparison
- **Forgetting about zero**: Edge case when one number is 0
- **Sign handling in multiply/divide**: XOR the signs for result sign

### Optimization Opportunities
- Early termination when b becomes 0
- Use 32-bit mask consistently for LeetCode
- Consider built-in functions when allowed

### What Interviewers Look For
- Understanding of how binary addition works
- Clean implementation of the carry propagation loop
- Proper handling of negative numbers
- Ability to extend to subtraction and multiplication

## Corner Cases

- **One or both inputs are zero**: Should return the other number
- **Negative numbers**: Need two's complement handling
- **Integer overflow**: 32-bit constraints (2^31 - 1)
- **Adding same number**: Works correctly (doubling)
- **Maximum values**: Check overflow handling

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sum of Two Integers | Medium | [LeetCode 371](https://leetcode.com/problems/sum-of-two-integers) | Core problem |
| Add Binary | Easy | [LeetCode 67](https://leetcode.com/problems/add-binary) | String version |
| Divide Two Integers | Medium | [LeetCode 29](https://leetcode.com/problems/divide-two-integers) | Without division |
| Multiply Strings | Medium | [LeetCode 43](https://leetcode.com/problems/multiply-strings) | String arithmetic |
| Missing Number | Easy | [LeetCode 268](https://leetcode.com/problems/missing-number) | Uses XOR |

### Recommended Practice Order
1. Start with Sum of Two Integers for core pattern
2. Move to Add Binary for string handling
3. Challenge with Divide Two Integers

## Related Topics

- [Bit Basics](./01-bit-basics.md) - Fundamental operators
- [XOR Properties](./03-xor-properties.md) - XOR fundamentals
- [Common Bit Tricks](./02-common-bit-tricks.md) - Related tricks
- [Math and Number Theory](../17-math-and-number-theory/README.md) - Arithmetic concepts
