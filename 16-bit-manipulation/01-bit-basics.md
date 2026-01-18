# Bit Basics

## Overview

Bit manipulation is the act of algorithmically manipulating bits using bitwise operations. At its core, computers store and process all data as sequences of 0s and 1s (bits). Understanding how to work directly with these bits gives you powerful tools for writing efficient, elegant solutions to many programming problems.

Binary (base-2) is the foundation of all computing. Each bit represents a power of 2, and combining bits allows us to represent any integer. For example, the number 13 in binary is 1101, meaning 1×8 + 1×4 + 0×2 + 1×1 = 13. Mastering binary representation and bitwise operations is essential for systems programming, competitive programming, and technical interviews.

Bit manipulation questions appear frequently in interviews at top tech companies because they test your understanding of computer fundamentals and your ability to think at a low level. Companies like Google, Amazon, and Microsoft regularly ask problems involving XOR, bit counting, and binary arithmetic.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| AND, OR, XOR, NOT | O(1) | O(1) | O(1) | O(1) |
| Left/Right Shift | O(1) | O(1) | O(1) | O(1) |
| Get/Set/Clear Bit | O(1) | O(1) | O(1) | O(1) |
| Count Bits (naive) | O(b) | O(b) | O(b) | O(1) |

**Analysis:**
- All basic bitwise operations run in constant time on fixed-width integers
- In Python, integers have arbitrary precision, but typical operations remain O(1) for reasonably sized numbers
- The `b` in bit counting refers to the number of bits in the representation

## Key Concepts

### Binary Number System

Numbers are represented as sums of powers of 2. Each position represents 2^i where i is the position from right (starting at 0).

```
Decimal 42 = 32 + 8 + 2 = 2^5 + 2^3 + 2^1

Binary:  1  0  1  0  1  0
Position: 5  4  3  2  1  0
Value:   32 16  8  4  2  1
```

### Two's Complement (Signed Integers)

Negative numbers are represented using two's complement: flip all bits and add 1.

```
 5 in binary:  00000101
-5 in binary:  11111011  (flip bits: 11111010, add 1: 11111011)

This allows addition/subtraction to work uniformly for signed numbers.
```

### Bitwise Operators

The six fundamental bitwise operators:

| Operator | Name | Description |
|----------|------|-------------|
| `&` | AND | 1 if both bits are 1 |
| `\|` | OR | 1 if at least one bit is 1 |
| `^` | XOR | 1 if bits are different |
| `~` | NOT | Flips all bits |
| `<<` | Left Shift | Multiply by 2^n |
| `>>` | Right Shift | Divide by 2^n |

## Implementation

```python
def binary_representation(n: int, bits: int = 8) -> str:
    """
    Get binary representation of an integer.

    Args:
        n: Integer to convert
        bits: Number of bits to display

    Returns:
        Binary string with leading zeros

    Example:
        >>> binary_representation(5, 8)
        '00000101'
    """
    if n >= 0:
        return format(n, f'0{bits}b')
    else:
        # Handle negative numbers (two's complement)
        return format((1 << bits) + n, f'0{bits}b')


def demonstrate_operators():
    """Demonstrate all bitwise operators."""
    a = 5   # 0101
    b = 3   # 0011

    print(f"a = {a} ({bin(a)})")
    print(f"b = {b} ({bin(b)})")
    print()

    # AND: 1 only if both are 1
    # 0101 & 0011 = 0001 = 1
    print(f"a & b = {a & b} ({bin(a & b)})")

    # OR: 1 if at least one is 1
    # 0101 | 0011 = 0111 = 7
    print(f"a | b = {a | b} ({bin(a | b)})")

    # XOR: 1 if different
    # 0101 ^ 0011 = 0110 = 6
    print(f"a ^ b = {a ^ b} ({bin(a ^ b)})")

    # NOT: Flips all bits (gives -(n+1) in Python due to two's complement)
    # ~5 = -6
    print(f"~a = {~a}")

    # Left shift: Multiply by 2^n
    # 0101 << 2 = 010100 = 20
    print(f"a << 2 = {a << 2} ({bin(a << 2)})")

    # Right shift: Divide by 2^n (floor)
    # 0101 >> 1 = 010 = 2
    print(f"a >> 1 = {a >> 1} ({bin(a >> 1)})")


def left_shift(n: int, positions: int) -> int:
    """
    Left shift: Multiply n by 2^positions.

    Args:
        n: Number to shift
        positions: Number of positions to shift left

    Returns:
        Shifted value

    Example:
        >>> left_shift(3, 2)  # 3 * 4 = 12
        12
    """
    return n << positions


def right_shift(n: int, positions: int) -> int:
    """
    Right shift: Divide n by 2^positions (floor division).

    Args:
        n: Number to shift
        positions: Number of positions to shift right

    Returns:
        Shifted value

    Example:
        >>> right_shift(12, 2)  # 12 // 4 = 3
        3
    """
    return n >> positions


def multiply_by_power_of_two(n: int, power: int) -> int:
    """Multiply n by 2^power using left shift."""
    return n << power


def divide_by_power_of_two(n: int, power: int) -> int:
    """Divide n by 2^power using right shift (floor division)."""
    return n >> power
```

### Variations

```python
def unsigned_right_shift(n: int, positions: int, bits: int = 32) -> int:
    """
    Unsigned right shift (fills with 0s, not sign extension).

    Python's >> is arithmetic shift. This simulates logical shift.
    """
    if n >= 0:
        return n >> positions
    # Convert to unsigned, shift, mask
    mask = (1 << bits) - 1
    unsigned_n = n & mask
    return unsigned_n >> positions


def rotate_left(n: int, positions: int, bits: int = 32) -> int:
    """Rotate bits left (wrap around)."""
    positions = positions % bits
    mask = (1 << bits) - 1
    return ((n << positions) | (n >> (bits - positions))) & mask


def rotate_right(n: int, positions: int, bits: int = 32) -> int:
    """Rotate bits right (wrap around)."""
    positions = positions % bits
    mask = (1 << bits) - 1
    return ((n >> positions) | (n << (bits - positions))) & mask
```

## Common Patterns

### Pattern 1: Shift for Multiplication/Division
**When to use:** Need to multiply or divide by powers of 2

**Approach:**
1. Left shift by n is equivalent to multiplying by 2^n
2. Right shift by n is equivalent to floor dividing by 2^n
3. Be careful with negative numbers

**Example problems:** Fast multiplication, halving values, bit position extraction

### Pattern 2: AND for Masking
**When to use:** Extract specific bits or check if certain bits are set

**Approach:**
1. Create a mask with 1s in positions of interest
2. AND with the number to extract those bits
3. Result has 0s everywhere except the masked positions

**Example problems:** Check if bit is set, extract lower/upper nibble, parity checks

### Pattern 3: OR for Setting Bits
**When to use:** Set specific bits to 1 without affecting others

**Approach:**
1. Create a mask with 1s where you want to set bits
2. OR with the number to set those bits
3. Bits already set remain set

**Example problems:** Enable flags, combine bit fields, set specific positions

### Pattern 4: XOR for Toggling/Finding Differences
**When to use:** Toggle bits or find differences between numbers

**Approach:**
1. XOR with a mask toggles those bit positions
2. XOR of two numbers shows where they differ
3. XOR with same value twice cancels out

**Example problems:** Toggle flags, find single unique element, swap without temp

## Interview Tips

### Questions to Ask the Interviewer
- What is the size/range of the input numbers?
- Should I handle negative numbers?
- Is overflow a concern (usually not in Python)?
- Can I assume 32-bit or 64-bit integers?

### Common Mistakes to Avoid
- **Operator precedence**: Bitwise operators have lower precedence than comparison operators. Use parentheses: `(a & b) == 0`
- **Python's infinite integers**: `~5` gives `-6`, not `250` like in 8-bit systems
- **Confusing AND/OR with logical operators**: `&` is bitwise, `and` is logical
- **Forgetting about sign extension**: Python's right shift preserves sign

### Optimization Opportunities
- Use shift instead of multiplication/division by powers of 2
- Combine multiple bit operations when possible
- Use built-in functions like `bin()`, `int(s, 2)` for conversion

### What Interviewers Look For
- Understanding of binary representation
- Comfort with bitwise operators
- Ability to translate between decimal and binary mentally
- Knowledge of when bit manipulation provides advantages

## Corner Cases

- **Zero**: Often special case (e.g., no bits set)
- **Negative numbers**: Two's complement representation affects many operations
- **All bits set**: `~0` is -1 in Python (all 1s in two's complement)
- **Overflow**: Not an issue in Python but matters in other languages
- **Single bit numbers**: Powers of 2 have exactly one bit set

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Number of 1 Bits | Easy | [LeetCode 191](https://leetcode.com/problems/number-of-1-bits) | Count set bits |
| Reverse Bits | Easy | [LeetCode 190](https://leetcode.com/problems/reverse-bits) | Bit reversal |
| Single Number | Easy | [LeetCode 136](https://leetcode.com/problems/single-number) | XOR application |
| Power of Two | Easy | [LeetCode 231](https://leetcode.com/problems/power-of-two) | Bit trick |
| Bitwise AND of Range | Medium | [LeetCode 201](https://leetcode.com/problems/bitwise-and-of-numbers-range) | Bit patterns |

### Recommended Practice Order
1. Start with Number of 1 Bits to practice bit counting
2. Move to Single Number to understand XOR
3. Challenge yourself with Bitwise AND of Range for pattern recognition

## Related Topics

- [Common Bit Tricks](./02-common-bit-tricks.md) - Essential manipulation techniques
- [XOR Properties](./03-xor-properties.md) - XOR-based problem solving
- [Counting Bits](./04-counting-bits.md) - Efficient bit counting methods
- [Big-O Notation](../01-fundamentals/01-big-o-notation.md) - Complexity analysis
