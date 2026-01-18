# Common Bit Tricks

## Overview

Common bit tricks are idioms and techniques that solve specific problems using bitwise operations. These patterns appear repeatedly in interviews and competitive programming because they provide elegant O(1) solutions to problems that might otherwise require loops or additional data structures.

Mastering these tricks transforms bit manipulation from mysterious incantations into a powerful toolkit. Each trick exploits specific properties of binary arithmetic—like how subtracting 1 flips the rightmost 1-bit and all bits to its right, or how XOR with a number's complement inverts all bits. Once you understand the "why" behind each trick, you'll start recognizing opportunities to apply them.

These operations are interview favorites because they test fundamental CS knowledge and demonstrate coding sophistication. Interviewers love seeing candidates who can elegantly check if a number is a power of two with `n & (n-1) == 0` rather than using a loop or logarithm.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Get bit | O(1) | O(1) | O(1) | O(1) |
| Set bit | O(1) | O(1) | O(1) | O(1) |
| Clear bit | O(1) | O(1) | O(1) | O(1) |
| Toggle bit | O(1) | O(1) | O(1) | O(1) |
| Check power of 2 | O(1) | O(1) | O(1) | O(1) |
| Isolate rightmost 1 | O(1) | O(1) | O(1) | O(1) |

**Analysis:**
- All bit tricks operate in constant time on fixed-width integers
- No additional space required beyond the input
- These operations compile to single CPU instructions

## Key Concepts

### Bit Position Numbering

Bits are numbered from right to left, starting at position 0:

```
Number: 42 = 0b101010
Position:    5 4 3 2 1 0
Bit value:   1 0 1 0 1 0

Bit at position 1: 1
Bit at position 4: 0
Bit at position 5: 1
```

### The n-1 Trick

Subtracting 1 from a number flips the rightmost 1-bit and all bits to its right:

```
n     = 0b101000
n - 1 = 0b100111
        ^^^----  These bits changed

n & (n-1) = 0b100000  (Clears rightmost 1-bit)
```

This is the foundation for many bit tricks.

### Creating Masks

A mask is a number used to isolate or modify specific bits:

```python
# Mask with 1 at position i
mask = 1 << i

# Mask with 1s in positions 0 to i-1
mask = (1 << i) - 1

# Mask with 1s in positions i to j
mask = ((1 << (j - i + 1)) - 1) << i
```

## Implementation

```python
def get_bit(n: int, i: int) -> int:
    """
    Get the bit at position i.

    Args:
        n: The number
        i: Bit position (0-indexed from right)

    Returns:
        1 if bit is set, 0 otherwise

    Example:
        >>> get_bit(5, 0)  # 5 = 101, bit 0 is 1
        1
        >>> get_bit(5, 1)  # bit 1 is 0
        0
    """
    return (n >> i) & 1


def set_bit(n: int, i: int) -> int:
    """
    Set the bit at position i to 1.

    Args:
        n: The number
        i: Bit position to set

    Returns:
        Number with bit i set to 1

    Example:
        >>> set_bit(5, 1)  # 5 = 101 -> 111 = 7
        7
    """
    return n | (1 << i)


def clear_bit(n: int, i: int) -> int:
    """
    Clear the bit at position i (set to 0).

    Args:
        n: The number
        i: Bit position to clear

    Returns:
        Number with bit i set to 0

    Example:
        >>> clear_bit(7, 1)  # 7 = 111 -> 101 = 5
        5
    """
    return n & ~(1 << i)


def toggle_bit(n: int, i: int) -> int:
    """
    Toggle the bit at position i.

    Args:
        n: The number
        i: Bit position to toggle

    Returns:
        Number with bit i toggled

    Example:
        >>> toggle_bit(5, 0)  # 5 = 101 -> 100 = 4
        4
        >>> toggle_bit(5, 1)  # 5 = 101 -> 111 = 7
        7
    """
    return n ^ (1 << i)


def update_bit(n: int, i: int, value: int) -> int:
    """
    Update bit at position i to given value (0 or 1).

    Args:
        n: The number
        i: Bit position to update
        value: 0 or 1

    Returns:
        Number with bit i set to value

    Example:
        >>> update_bit(5, 1, 1)  # 5 = 101 -> 111 = 7
        7
    """
    # Clear the bit, then set if value is 1
    cleared = n & ~(1 << i)
    return cleared | (value << i)


def clear_rightmost_set_bit(n: int) -> int:
    """
    Clear the rightmost 1-bit.

    Example:
        >>> clear_rightmost_set_bit(12)  # 1100 -> 1000 = 8
        8
    """
    return n & (n - 1)


def isolate_rightmost_set_bit(n: int) -> int:
    """
    Isolate the rightmost 1-bit (all other bits become 0).

    Example:
        >>> isolate_rightmost_set_bit(12)  # 1100 -> 0100 = 4
        4
    """
    return n & (-n)


def isolate_rightmost_zero_bit(n: int) -> int:
    """
    Isolate the rightmost 0-bit.

    Example:
        >>> isolate_rightmost_zero_bit(5)  # 101 -> 010 = 2
        2
    """
    return ~n & (n + 1)


def turn_on_rightmost_zero(n: int) -> int:
    """
    Turn on the rightmost 0-bit.

    Example:
        >>> turn_on_rightmost_zero(5)  # 101 -> 111 = 7
        7
    """
    return n | (n + 1)


def is_power_of_two(n: int) -> bool:
    """
    Check if n is a power of 2.

    Args:
        n: Number to check

    Returns:
        True if n is a power of 2

    Example:
        >>> is_power_of_two(16)
        True
        >>> is_power_of_two(15)
        False
    """
    return n > 0 and (n & (n - 1)) == 0


def count_set_bits(n: int) -> int:
    """
    Count the number of 1-bits (Brian Kernighan's algorithm).

    Args:
        n: Number to count bits in

    Returns:
        Number of 1-bits

    Example:
        >>> count_set_bits(7)  # 111 has three 1s
        3
    """
    count = 0
    while n:
        n &= (n - 1)  # Clear rightmost set bit
        count += 1
    return count


def swap_without_temp(a: int, b: int) -> tuple[int, int]:
    """
    Swap two numbers without using a temporary variable.

    Example:
        >>> swap_without_temp(5, 3)
        (3, 5)
    """
    a = a ^ b
    b = a ^ b  # b = (a ^ b) ^ b = a
    a = a ^ b  # a = (a ^ b) ^ a = b
    return a, b
```

### Variations

```python
def clear_bits_msb_to_i(n: int, i: int) -> int:
    """Clear all bits from MSB through position i (inclusive)."""
    mask = (1 << i) - 1
    return n & mask


def clear_bits_i_to_0(n: int, i: int) -> int:
    """Clear all bits from position i through 0 (inclusive)."""
    mask = ~((1 << (i + 1)) - 1)
    return n & mask


def get_bits_range(n: int, i: int, j: int) -> int:
    """
    Extract bits from position i to j (inclusive).

    Example:
        >>> get_bits_range(0b11010110, 2, 5)  # Extract bits 2-5
        5  # 0b0101
    """
    mask = ((1 << (j - i + 1)) - 1) << i
    return (n & mask) >> i


def set_bits_range(n: int, m: int, i: int, j: int) -> int:
    """
    Set bits i through j in n to match the bits of m.

    Example:
        >>> bin(set_bits_range(0b11111111, 0b0101, 2, 5))
        '0b11010111'
    """
    # Clear bits i to j in n
    all_ones = ~0
    left = all_ones << (j + 1)
    right = (1 << i) - 1
    mask = left | right
    n_cleared = n & mask

    # Shift m into position and merge
    m_shifted = m << i
    return n_cleared | m_shifted
```

## Common Patterns

### Pattern 1: Single Bit Operations
**When to use:** Need to read, write, or toggle individual bits

**Approach:**
1. Create a mask with 1 at the target position: `1 << i`
2. Use AND to read, OR to set, AND with NOT to clear, XOR to toggle

**Example problems:** IP address manipulation, permission flags, feature toggles

### Pattern 2: The n & (n-1) Pattern
**When to use:** Work with the rightmost 1-bit

**Approach:**
1. `n & (n-1)` clears the rightmost 1-bit
2. Count iterations to count set bits
3. If result is 0 after one operation, n was a power of 2

**Example problems:** Power of Two, Counting Bits, Binary Watch

### Pattern 3: The n & (-n) Pattern
**When to use:** Isolate the rightmost 1-bit

**Approach:**
1. `-n` is the two's complement (flip all bits, add 1)
2. `n & (-n)` gives a number with only the rightmost 1-bit
3. Useful for binary indexed trees (Fenwick trees)

**Example problems:** Fenwick Tree updates, Finding least significant bit

### Pattern 4: XOR for Swapping/Canceling
**When to use:** Swap values or find unique elements

**Approach:**
1. `a ^ a = 0` (any number XORed with itself is 0)
2. `a ^ 0 = a` (any number XORed with 0 is itself)
3. XOR all pairs to find the unpaired element

**Example problems:** Single Number, Missing Number, Swap Without Temp

## Interview Tips

### Questions to Ask the Interviewer
- Are we working with 32-bit or 64-bit integers?
- Should I handle negative numbers (two's complement)?
- Is there a constraint on extra space (can I use arrays)?

### Common Mistakes to Avoid
- **Off-by-one in bit positions**: Bit positions are 0-indexed
- **Forgetting operator precedence**: `n & 1 == 1` parses as `n & (1 == 1)`. Use `(n & 1) == 1`
- **Overflow in bit shifts**: In Python it's fine, but in C/Java `1 << 32` overflows
- **Assuming fixed width**: Python integers are unbounded

### Optimization Opportunities
- Use `n & (n-1)` for O(k) bit counting where k is set bits
- Use `n & (-n)` instead of loops to find rightmost bit
- Combine operations when possible

### What Interviewers Look For
- Quick recognition of which bit trick applies
- Clean, bug-free implementation of basic operations
- Understanding of why each trick works
- Ability to apply tricks to novel problems

## Corner Cases

- **Zero**: `0 & (0-1) = 0 & (-1)` which wraps around in two's complement
- **Negative numbers**: Two's complement affects all operations
- **Position out of range**: Shifting by more than bit width is undefined in some languages
- **Maximum value**: All bits set may have special behavior
- **Single bit set**: Already a power of 2

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Power of Two | Easy | [LeetCode 231](https://leetcode.com/problems/power-of-two) | n & (n-1) trick |
| Number of 1 Bits | Easy | [LeetCode 191](https://leetcode.com/problems/number-of-1-bits) | Brian Kernighan |
| Counting Bits | Easy | [LeetCode 338](https://leetcode.com/problems/counting-bits) | DP with bit tricks |
| Sum of Two Integers | Medium | [LeetCode 371](https://leetcode.com/problems/sum-of-two-integers) | Add without + |
| Single Number II | Medium | [LeetCode 137](https://leetcode.com/problems/single-number-ii) | Bit counting per position |

### Recommended Practice Order
1. Start with Power of Two to learn n & (n-1)
2. Move to Number of 1 Bits for iterative application
3. Challenge yourself with Sum of Two Integers

## Related Topics

- [Bit Basics](./01-bit-basics.md) - Fundamental operators
- [XOR Properties](./03-xor-properties.md) - XOR-specific tricks
- [Power of Two](./05-power-of-two.md) - Detailed power checking
- [Counting Bits](./04-counting-bits.md) - Advanced counting techniques
