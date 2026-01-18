# Reverse Bits

## Overview

Reversing the bits of an integer means mirroring its binary representation—the least significant bit becomes the most significant bit and vice versa. For a 32-bit integer, bit 0 and bit 31 swap positions, bit 1 and bit 30 swap, and so on. This operation is used in FFT algorithms, CRC calculations, and various low-level systems programming tasks.

The challenge is to perform this reversal efficiently. The naive approach processes one bit at a time for O(n) complexity where n is the bit width. More sophisticated approaches use divide-and-conquer bit swapping or lookup tables to achieve O(1) time (with O(1) space or O(256) for lookup tables).

This problem tests understanding of bit manipulation, particularly the ability to extract, reposition, and combine bits. It's a common interview question that can lead to interesting discussions about time-space tradeoffs and hardware optimization.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| One bit at a time | O(n) | O(1) | n = bit width |
| Divide and conquer | O(log n) | O(1) | 5 operations for 32-bit |
| Lookup table (8-bit) | O(1) | O(256) | 4 table lookups |
| Combined approach | O(1) | O(1) | Fixed operations |

**Analysis:**
- For fixed 32-bit integers, all approaches are effectively O(1)
- Lookup table trades space for fewer operations
- Divide-and-conquer is elegant and constant-time

## Key Concepts

### Bit Reversal Pattern

For an 8-bit number:
```
Original: 10110100 (bit 7 to bit 0)
Reversed: 00101101 (bit 0 to bit 7)

Position mapping:
bit 0 → bit 7
bit 1 → bit 6
bit 2 → bit 5
...
bit 7 → bit 0
```

### Divide and Conquer Strategy

Swap adjacent groups of increasing size:

```
Original:   abcd efgh
Swap 1s:    badc fehg  (swap adjacent single bits)
Swap 2s:    dcba hgfe  (swap adjacent pairs)
Swap 4s:    hgfe dcba  (swap nibbles)
Done!
```

For 32 bits, we do 5 rounds: swap 1s, 2s, 4s, 8s, 16s.

### Masks for Swapping

```
Swap adjacent bits:    mask = 0x55555555 (0101...)
Swap adjacent pairs:   mask = 0x33333333 (0011...)
Swap adjacent nibbles: mask = 0x0f0f0f0f (00001111...)
Swap adjacent bytes:   mask = 0x00ff00ff
Swap adjacent 16-bits: mask = 0x0000ffff
```

## Implementation

```python
def reverse_bits_naive(n: int) -> int:
    """
    Reverse bits of a 32-bit unsigned integer (one bit at a time).

    Args:
        n: 32-bit unsigned integer

    Returns:
        Number with reversed bits

    Example:
        >>> reverse_bits_naive(43261596)  # 00000010100101000001111010011100
        964176192  # 00111001011110000010100101000000
    """
    result = 0
    for i in range(32):
        # Extract bit i from n
        bit = (n >> i) & 1
        # Place it at position 31-i in result
        result |= bit << (31 - i)
    return result


def reverse_bits_swap(n: int) -> int:
    """
    Reverse bits using pairwise swapping approach.

    Build result by repeatedly extracting rightmost bit
    and shifting result left.

    Example:
        >>> reverse_bits_swap(43261596)
        964176192
    """
    result = 0
    for _ in range(32):
        result = (result << 1) | (n & 1)
        n >>= 1
    return result


def reverse_bits_divide_conquer(n: int) -> int:
    """
    Reverse bits using divide and conquer.

    Swap adjacent groups of 1, 2, 4, 8, 16 bits.

    Example:
        >>> reverse_bits_divide_conquer(43261596)
        964176192
    """
    # Swap adjacent single bits
    n = ((n & 0x55555555) << 1) | ((n & 0xAAAAAAAA) >> 1)
    # Swap adjacent pairs
    n = ((n & 0x33333333) << 2) | ((n & 0xCCCCCCCC) >> 2)
    # Swap adjacent nibbles (4 bits)
    n = ((n & 0x0F0F0F0F) << 4) | ((n & 0xF0F0F0F0) >> 4)
    # Swap adjacent bytes
    n = ((n & 0x00FF00FF) << 8) | ((n & 0xFF00FF00) >> 8)
    # Swap adjacent 16-bit halves
    n = ((n & 0x0000FFFF) << 16) | ((n & 0xFFFF0000) >> 16)

    return n


# Precomputed lookup table for 8-bit reversal
REVERSE_BYTE = [0] * 256
for i in range(256):
    reversed_byte = 0
    for j in range(8):
        if i & (1 << j):
            reversed_byte |= 1 << (7 - j)
    REVERSE_BYTE[i] = reversed_byte


def reverse_bits_lookup(n: int) -> int:
    """
    Reverse bits using precomputed lookup table.

    Reverse each byte and rearrange.

    Example:
        >>> reverse_bits_lookup(43261596)
        964176192
    """
    # Extract each byte, reverse it, place in reversed position
    byte0 = REVERSE_BYTE[n & 0xFF]
    byte1 = REVERSE_BYTE[(n >> 8) & 0xFF]
    byte2 = REVERSE_BYTE[(n >> 16) & 0xFF]
    byte3 = REVERSE_BYTE[(n >> 24) & 0xFF]

    # Reconstruct with bytes in reversed order
    return (byte0 << 24) | (byte1 << 16) | (byte2 << 8) | byte3


def reverse_bits_cached(n: int, cache: dict = {}) -> int:
    """
    Reverse bits with memoization for repeated calls.

    Useful when the same values are queried multiple times.
    """
    if n in cache:
        return cache[n]

    result = reverse_bits_divide_conquer(n)
    cache[n] = result
    return result


def reverse_byte(b: int) -> int:
    """
    Reverse bits of a single byte (8-bit).

    Example:
        >>> bin(reverse_byte(0b10110100))
        '0b101101'
    """
    # Swap adjacent bits
    b = ((b & 0x55) << 1) | ((b & 0xAA) >> 1)
    # Swap adjacent pairs
    b = ((b & 0x33) << 2) | ((b & 0xCC) >> 2)
    # Swap nibbles
    b = ((b & 0x0F) << 4) | ((b & 0xF0) >> 4)
    return b


def reverse_n_bits(n: int, num_bits: int) -> int:
    """
    Reverse the lower num_bits of n.

    Args:
        n: Integer
        num_bits: Number of bits to reverse

    Returns:
        Number with lower num_bits reversed

    Example:
        >>> reverse_n_bits(0b1010, 4)
        5  # 0b0101
    """
    result = 0
    for _ in range(num_bits):
        result = (result << 1) | (n & 1)
        n >>= 1
    return result
```

### Variations

```python
def swap_odd_even_bits(n: int) -> int:
    """
    Swap all odd and even bits.

    Example:
        >>> bin(swap_odd_even_bits(0b10101010))
        '0b1010101'  # 0b01010101
    """
    # Move odd bits left, even bits right
    odd_bits = (n & 0xAAAAAAAA) >> 1
    even_bits = (n & 0x55555555) << 1
    return odd_bits | even_bits


def reverse_in_groups(n: int, group_size: int, total_bits: int = 32) -> int:
    """
    Reverse bits within each group of group_size.

    Example:
        >>> bin(reverse_in_groups(0b11001010, 4, 8))
        '0b110101'  # Reverse each nibble: 0011 0101
    """
    result = 0
    for i in range(0, total_bits, group_size):
        # Extract group
        group = (n >> i) & ((1 << group_size) - 1)
        # Reverse group
        reversed_group = reverse_n_bits(group, group_size)
        # Place in result
        result |= reversed_group << i
    return result


def is_palindrome_binary(n: int) -> bool:
    """
    Check if binary representation is a palindrome.

    Example:
        >>> is_palindrome_binary(9)  # 1001
        True
        >>> is_palindrome_binary(10)  # 1010
        False
    """
    if n < 0:
        return False
    if n == 0:
        return True

    # Get number of bits
    num_bits = n.bit_length()

    # Reverse and compare
    reversed_n = reverse_n_bits(n, num_bits)
    return n == reversed_n


def next_power_of_two(n: int) -> int:
    """
    Find smallest power of two >= n using bit spreading.

    Example:
        >>> next_power_of_two(5)
        8
    """
    if n <= 0:
        return 1

    n -= 1
    n |= n >> 1
    n |= n >> 2
    n |= n >> 4
    n |= n >> 8
    n |= n >> 16
    return n + 1


def rotate_bits_left(n: int, k: int, bits: int = 32) -> int:
    """
    Rotate bits left by k positions.

    Example:
        >>> bin(rotate_bits_left(0b00001111, 2, 8))
        '0b111100'
    """
    k = k % bits
    mask = (1 << bits) - 1
    return ((n << k) | (n >> (bits - k))) & mask


def rotate_bits_right(n: int, k: int, bits: int = 32) -> int:
    """
    Rotate bits right by k positions.

    Example:
        >>> bin(rotate_bits_right(0b00001111, 2, 8))
        '0b11000011'
    """
    k = k % bits
    mask = (1 << bits) - 1
    return ((n >> k) | (n << (bits - k))) & mask
```

## Common Patterns

### Pattern 1: Bit-by-Bit Extraction
**When to use:** Simple implementation, variable bit width

**Approach:**
1. Loop through each bit position
2. Extract bit from input
3. Place in mirrored position in output

**Example problems:** Reverse Bits, Reverse N bits

### Pattern 2: Divide and Conquer Swapping
**When to use:** Fixed bit width, optimal for 32/64-bit

**Approach:**
1. Swap adjacent single bits
2. Swap adjacent pairs
3. Continue doubling group size
4. 5 operations for 32-bit

**Example problems:** Reverse Bits (optimal), Swap Even Odd bits

### Pattern 3: Lookup Table
**When to use:** Many repeated queries, space available

**Approach:**
1. Precompute reversed values for bytes (256 entries)
2. Split number into bytes
3. Look up each reversed byte
4. Reassemble in reversed order

**Example problems:** Multiple reverse bit queries, Performance-critical code

### Pattern 4: Bit Rotation
**When to use:** Circular shift of bits

**Approach:**
1. Left rotate: (n << k) | (n >> (bits - k))
2. Right rotate: (n >> k) | (n << (bits - k))
3. Mask to correct bit width

**Example problems:** Rotate Array, Circular buffer operations

## Interview Tips

### Questions to Ask the Interviewer
- How many bits? (8, 16, 32, 64?)
- Is input unsigned or signed?
- Will this be called multiple times? (affects caching strategy)
- Should I optimize for time or space?

### Common Mistakes to Avoid
- **Forgetting about bit width**: Must specify 32-bit, 64-bit, etc.
- **Wrong loop count**: For 32 bits, loop 32 times, not 31
- **Mask overflow**: Use appropriate mask for target width
- **Confusing reverse with rotate**: Reverse mirrors; rotate wraps

### Optimization Opportunities
- Use divide-and-conquer for fixed width
- Use lookup table for repeated queries
- Cache results if same inputs expected
- Use hardware intrinsics when available

### What Interviewers Look For
- Clean implementation of basic approach
- Knowledge of divide-and-conquer optimization
- Understanding of time-space tradeoffs
- Ability to discuss hardware-level considerations

## Corner Cases

- **Zero**: Reversing 0 gives 0
- **All ones**: Reversing all 1s gives all 1s
- **Single bit set**: Power of 2 reverses to different power of 2
- **Palindrome**: Some numbers equal their reverse
- **Maximum value**: 2^32 - 1 stays the same

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Reverse Bits | Easy | [LeetCode 190](https://leetcode.com/problems/reverse-bits) | Core problem |
| Number of 1 Bits | Easy | [LeetCode 191](https://leetcode.com/problems/number-of-1-bits) | Related counting |
| Palindrome Number | Easy | [LeetCode 9](https://leetcode.com/problems/palindrome-number) | Decimal version |
| Rotate Array | Medium | [LeetCode 189](https://leetcode.com/problems/rotate-array) | Related rotation |
| Bitwise AND of Range | Medium | [LeetCode 201](https://leetcode.com/problems/bitwise-and-of-numbers-range) | Bit manipulation |

### Recommended Practice Order
1. Start with Reverse Bits to learn the core technique
2. Move to Number of 1 Bits for related bit manipulation
3. Try implementing binary palindrome check

## Related Topics

- [Bit Basics](./01-bit-basics.md) - Fundamental operators
- [Common Bit Tricks](./02-common-bit-tricks.md) - Related tricks
- [Counting Bits](./04-counting-bits.md) - Hamming weight
- [Power of Two](./05-power-of-two.md) - Single bit operations
