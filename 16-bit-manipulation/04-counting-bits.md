# Counting Bits

## Overview

Counting the number of set bits (1s) in a binary representation is a fundamental operation in bit manipulation. Also known as computing the "Hamming weight" or "population count," this operation has applications in error detection, cryptography, and countless interview problems.

There are multiple approaches to counting bits, each with different time-space tradeoffs. The naive approach checks each bit individually in O(b) time where b is the bit width. Brian Kernighan's algorithm improves this to O(k) where k is the number of set bits. Lookup tables provide O(1) average time at the cost of extra space. Modern CPUs often have dedicated instructions (`POPCNT`) that make this truly O(1).

Bit counting appears frequently in technical interviews because it tests understanding of binary representation and algorithmic optimization. The progression from naive to optimal solutions demonstrates problem-solving skills and low-level knowledge.

## Time and Space Complexity

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Naive (check each bit) | O(b) | O(1) | b = bit width |
| Brian Kernighan | O(k) | O(1) | k = number of 1-bits |
| Lookup Table (8-bit) | O(1) | O(256) | Precomputed table |
| Python bin().count('1') | O(b) | O(b) | Creates string |
| Hardware POPCNT | O(1) | O(1) | CPU instruction |

**Analysis:**
- Brian Kernighan is optimal for sparse numbers (few 1s)
- Lookup table is optimal for dense numbers (many 1s)
- For fixed 32/64-bit integers, all approaches are effectively O(1)

## Key Concepts

### Hamming Weight

The Hamming weight is the number of 1-bits in a binary number:

```
Hamming weight of 5 (101) = 2
Hamming weight of 7 (111) = 3
Hamming weight of 8 (1000) = 1
```

### Brian Kernighan's Algorithm

The key insight: `n & (n-1)` clears the rightmost set bit.

```
n = 12 = 1100
n - 1 = 11 = 1011
n & (n-1) = 1000 = 8  (cleared rightmost 1)

Count operations = count of 1-bits
```

### Hamming Distance

The Hamming distance between two numbers is the count of positions where their bits differ. This equals the Hamming weight of their XOR:

```
Hamming distance(5, 7) = popcount(5 ^ 7)
5 = 101
7 = 111
XOR = 010
Distance = 1
```

## Implementation

```python
def count_bits_naive(n: int) -> int:
    """
    Count set bits by checking each bit position.

    Args:
        n: Non-negative integer

    Returns:
        Number of 1-bits

    Example:
        >>> count_bits_naive(7)
        3
    """
    count = 0
    while n:
        count += n & 1  # Check least significant bit
        n >>= 1         # Right shift to check next bit
    return count


def count_bits_kernighan(n: int) -> int:
    """
    Count set bits using Brian Kernighan's algorithm.

    Each iteration clears the rightmost 1-bit.
    Time: O(k) where k is the number of set bits.

    Args:
        n: Non-negative integer

    Returns:
        Number of 1-bits

    Example:
        >>> count_bits_kernighan(15)
        4
    """
    count = 0
    while n:
        n &= (n - 1)  # Clear rightmost set bit
        count += 1
    return count


def count_bits_lookup(n: int, lookup: list[int] = None) -> int:
    """
    Count set bits using a precomputed lookup table.

    Args:
        n: Non-negative integer (32-bit)
        lookup: Precomputed table (generated if None)

    Returns:
        Number of 1-bits

    Example:
        >>> count_bits_lookup(255)
        8
    """
    if lookup is None:
        # Generate lookup table for 8-bit values
        lookup = [0] * 256
        for i in range(1, 256):
            lookup[i] = lookup[i >> 1] + (i & 1)

    # Process 8 bits at a time
    count = 0
    while n:
        count += lookup[n & 0xFF]
        n >>= 8
    return count


def count_bits_pythonic(n: int) -> int:
    """
    Count set bits using Python's built-in methods.

    Example:
        >>> count_bits_pythonic(42)
        3
    """
    return bin(n).count('1')


def count_bits_bit_count(n: int) -> int:
    """
    Count set bits using Python 3.10+ int.bit_count().

    Example:
        >>> count_bits_bit_count(42)
        3
    """
    return n.bit_count()


def hamming_distance(x: int, y: int) -> int:
    """
    Calculate Hamming distance between two integers.

    The Hamming distance is the number of positions at which
    the corresponding bits are different.

    Args:
        x: First integer
        y: Second integer

    Returns:
        Number of differing bit positions

    Example:
        >>> hamming_distance(1, 4)  # 001 vs 100
        2
    """
    xor = x ^ y
    distance = 0
    while xor:
        xor &= (xor - 1)
        distance += 1
    return distance


def count_bits_range(n: int) -> list[int]:
    """
    Count bits for all numbers from 0 to n.

    Uses DP: count[i] = count[i >> 1] + (i & 1)

    Args:
        n: Upper bound (inclusive)

    Returns:
        List where result[i] = popcount(i)

    Example:
        >>> count_bits_range(5)
        [0, 1, 1, 2, 1, 2]
    """
    counts = [0] * (n + 1)
    for i in range(1, n + 1):
        # count[i] = count[i//2] + last_bit
        counts[i] = counts[i >> 1] + (i & 1)
    return counts


def count_bits_range_kernighan(n: int) -> list[int]:
    """
    Alternative DP using Kernighan's insight.

    count[i] = count[i & (i-1)] + 1

    Example:
        >>> count_bits_range_kernighan(5)
        [0, 1, 1, 2, 1, 2]
    """
    counts = [0] * (n + 1)
    for i in range(1, n + 1):
        counts[i] = counts[i & (i - 1)] + 1
    return counts
```

### Variations

```python
# Precomputed 8-bit lookup table (generated once)
LOOKUP_TABLE = [0] * 256
for i in range(1, 256):
    LOOKUP_TABLE[i] = LOOKUP_TABLE[i >> 1] + (i & 1)


def count_bits_optimized_32(n: int) -> int:
    """
    Optimized bit counting for 32-bit integers.
    Uses parallel bit counting technique.
    """
    # Mask constants
    m1 = 0x55555555   # 0101...
    m2 = 0x33333333   # 0011...
    m4 = 0x0f0f0f0f   # 00001111...

    # Count bits in pairs
    n = (n & m1) + ((n >> 1) & m1)
    # Count in groups of 4
    n = (n & m2) + ((n >> 2) & m2)
    # Count in groups of 8
    n = (n & m4) + ((n >> 4) & m4)
    # Sum all bytes
    n = (n * 0x01010101) >> 24

    return n


def total_hamming_distance(nums: list[int]) -> int:
    """
    Calculate total Hamming distance between all pairs.

    For each bit position, count how many 0s and 1s.
    Contribution = count_0 * count_1

    Args:
        nums: List of integers

    Returns:
        Sum of Hamming distances for all pairs

    Example:
        >>> total_hamming_distance([4, 14, 2])
        6
    """
    if not nums:
        return 0

    total = 0
    n = len(nums)

    # Check each bit position (assume 32-bit integers)
    for bit in range(32):
        count_ones = sum(1 for num in nums if num & (1 << bit))
        count_zeros = n - count_ones
        total += count_ones * count_zeros

    return total
```

## Common Patterns

### Pattern 1: Brian Kernighan for Sparse Numbers
**When to use:** Number expected to have few 1-bits

**Approach:**
1. Initialize count to 0
2. While n > 0: n &= (n-1), count++
3. Return count

**Example problems:** Number of 1 Bits, Power of Two check

### Pattern 2: DP for Range Counting
**When to use:** Need popcount for all numbers in a range

**Approach:**
1. count[i] = count[i >> 1] + (i & 1)
2. Or: count[i] = count[i & (i-1)] + 1
3. Build array from 0 to n

**Example problems:** Counting Bits, Binary Watch

### Pattern 3: Bit Position Counting
**When to use:** Count contribution of each bit position

**Approach:**
1. For each bit position 0 to 31
2. Count how many numbers have that bit set
3. Aggregate based on problem requirements

**Example problems:** Total Hamming Distance, Bitwise AND/OR of range

### Pattern 4: Lookup Table
**When to use:** Performance critical, fixed bit width

**Approach:**
1. Precompute counts for 8-bit values (256 entries)
2. Break larger numbers into bytes
3. Sum counts from table lookups

**Example problems:** High-performance systems, competitive programming

## Interview Tips

### Questions to Ask the Interviewer
- What's the range of input numbers?
- Is this a single query or will I count bits for many numbers?
- Is extra space (for lookup table) acceptable?
- Should I handle negative numbers?

### Common Mistakes to Avoid
- **Infinite loop with negative numbers**: In Python, negatives have infinite 1-bits conceptually
- **Off-by-one in range DP**: Make sure to include n in the range
- **Wrong bit width assumption**: Don't assume 32 bits if not specified
- **Using slow methods in loops**: Don't call bin() in tight loops

### Optimization Opportunities
- Use Brian Kernighan for sparse numbers
- Use lookup table for repeated queries
- Use DP when computing counts for a range
- Use Python's int.bit_count() (3.10+) for simplicity

### What Interviewers Look For
- Knowledge of Brian Kernighan's algorithm
- Understanding of why n & (n-1) clears rightmost bit
- Ability to choose appropriate algorithm for context
- Clean, bug-free implementation

## Corner Cases

- **Zero**: Has 0 set bits
- **Powers of two**: Have exactly 1 set bit
- **All bits set**: n = 2^k - 1 has k set bits
- **Negative numbers**: In Python, use bit_length() or mask to fixed width
- **Large numbers**: Python handles arbitrary precision

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Number of 1 Bits | Easy | [LeetCode 191](https://leetcode.com/problems/number-of-1-bits) | Basic counting |
| Counting Bits | Easy | [LeetCode 338](https://leetcode.com/problems/counting-bits) | DP approach |
| Hamming Distance | Easy | [LeetCode 461](https://leetcode.com/problems/hamming-distance) | XOR then count |
| Total Hamming Distance | Medium | [LeetCode 477](https://leetcode.com/problems/total-hamming-distance) | Bit position counting |
| Binary Watch | Easy | [LeetCode 401](https://leetcode.com/problems/binary-watch) | Count bits constraint |

### Recommended Practice Order
1. Start with Number of 1 Bits to learn Brian Kernighan
2. Move to Counting Bits for DP approach
3. Try Total Hamming Distance for bit position pattern

## Related Topics

- [Bit Basics](./01-bit-basics.md) - Fundamental operators
- [Common Bit Tricks](./02-common-bit-tricks.md) - Related tricks
- [Power of Two](./05-power-of-two.md) - Uses bit counting insight
- [XOR Properties](./03-xor-properties.md) - For Hamming distance
