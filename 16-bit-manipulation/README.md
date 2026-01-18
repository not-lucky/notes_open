# Bit Manipulation

Bit manipulation is the process of applying logical operations on a sequence of bits to achieve a desired result. It involves working directly with the binary representation of numbers using bitwise operators. These techniques are essential for writing efficient code and solving many interview problems elegantly.

## Prerequisites

Before studying bit manipulation, ensure you understand:
- [Big-O Notation](../01-fundamentals/01-big-o-notation.md)
- [Time Complexity](../01-fundamentals/02-time-complexity.md)
- Basic understanding of binary number system

## Core Operators

| Operator | Symbol | Description | Example |
|----------|--------|-------------|---------|
| AND | `&` | 1 if both bits are 1 | `5 & 3 = 1` (101 & 011 = 001) |
| OR | `\|` | 1 if either bit is 1 | `5 \| 3 = 7` (101 \| 011 = 111) |
| XOR | `^` | 1 if bits are different | `5 ^ 3 = 6` (101 ^ 011 = 110) |
| NOT | `~` | Flips all bits | `~5 = -6` (inverts all bits) |
| Left Shift | `<<` | Shifts bits left, fills with 0 | `5 << 1 = 10` (101 → 1010) |
| Right Shift | `>>` | Shifts bits right | `5 >> 1 = 2` (101 → 10) |

## Topics in This Category

### Foundations (Topics 01-02)
| # | Topic | Description |
|---|-------|-------------|
| 01 | [Bit Basics](./01-bit-basics.md) | AND, OR, XOR, NOT, shifts |
| 02 | [Common Bit Tricks](./02-common-bit-tricks.md) | Check/set/clear/toggle bits |

### XOR and Counting (Topics 03-04)
| # | Topic | Description |
|---|-------|-------------|
| 03 | [XOR Properties](./03-xor-properties.md) | XOR tricks, single number problems |
| 04 | [Counting Bits](./04-counting-bits.md) | Brian Kernighan, lookup table |

### Common Patterns (Topics 05-06)
| # | Topic | Description |
|---|-------|-------------|
| 05 | [Power of Two](./05-power-of-two.md) | Check if power of two/four |
| 06 | [Bit Masking](./06-bit-masking.md) | Subsets with bitmasks |

### Arithmetic and Manipulation (Topics 07-08)
| # | Topic | Description |
|---|-------|-------------|
| 07 | [Binary Addition](./07-binary-addition.md) | Add without arithmetic operators |
| 08 | [Reverse Bits](./08-reverse-bits.md) | Bit reversal techniques |

## Learning Path

### Day 1: Foundations
1. Start with [Bit Basics](./01-bit-basics.md) to understand binary representation and operators
2. Learn [Common Bit Tricks](./02-common-bit-tricks.md) for essential manipulation techniques

### Day 2: XOR Mastery
3. Study [XOR Properties](./03-xor-properties.md) for powerful XOR-based solutions
4. Master [Counting Bits](./04-counting-bits.md) for efficient bit counting

### Day 3: Practical Applications
5. Learn [Power of Two](./05-power-of-two.md) for common interview questions
6. Study [Bit Masking](./06-bit-masking.md) for subset generation

### Day 4: Advanced Techniques
7. Practice [Binary Addition](./07-binary-addition.md) for arithmetic without operators
8. Master [Reverse Bits](./08-reverse-bits.md) for manipulation puzzles

## Common Bit Manipulation Patterns

| Pattern | Example Problems | Key Insight |
|---------|------------------|-------------|
| XOR Pairing | Single Number | a ^ a = 0, a ^ 0 = a |
| Bit Counting | Hamming Weight | n & (n-1) removes rightmost 1 |
| Power Check | Power of Two | n & (n-1) == 0 for powers |
| Bit Masking | Subsets | Iterate 0 to 2^n - 1 |
| Bit Position | Get/Set/Clear | Use shifts and masks |

## Python-Specific Considerations

Python handles integers with arbitrary precision, which affects bit manipulation:

```python
# Python integers have unlimited size
big_num = 1 << 100  # No overflow

# For negative numbers, Python uses infinite sign extension
# ~5 = -6 (not 250 like in 8-bit systems)

# To get unsigned behavior, mask with all 1s
def unsigned_not(n, bits=32):
    return n ^ ((1 << bits) - 1)

# To view binary representation
print(bin(42))      # '0b101010'
print(f"{42:08b}")  # '00101010' (8-bit format)
```

## When to Use Bit Manipulation

### Bit Manipulation Shines When
1. **Space optimization**: Represent multiple booleans in one integer
2. **Performance critical**: Bit operations are extremely fast
3. **Subset enumeration**: Iterate through all subsets of a set
4. **Finding unique elements**: XOR-based single number problems
5. **Low-level operations**: Permissions, flags, hardware interaction

### Consider Alternatives When
1. Readability is more important than performance
2. Working with decimal/floating-point values
3. Problem has simpler mathematical solution

## Interview Strategy

### Recognizing Bit Manipulation Problems
1. Keywords: "without arithmetic operators", "binary representation"
2. Problems involving powers of 2
3. Finding unique/missing elements in pairs
4. Subset generation problems
5. Questions about number representations

### Problem-Solving Framework
1. **Visualize**: Draw out binary representations
2. **Pattern match**: Which bit operation applies?
3. **Test small cases**: Verify with examples
4. **Handle edge cases**: 0, negative numbers, overflow

## Complexity Reference

| Problem | Time | Space | Key Insight |
|---------|------|-------|-------------|
| Count Set Bits | O(1) / O(k) | O(1) | Brian Kernighan: k = number of 1s |
| Power of Two | O(1) | O(1) | n & (n-1) == 0 |
| Single Number | O(n) | O(1) | XOR all elements |
| Subsets (bitmask) | O(2^n * n) | O(1) | Iterate all masks |
| Reverse Bits | O(1) | O(1) | Bit swapping |

## Related Categories

- [Arrays](../02-arrays/README.md) - Often combined with bit operations
- [Dynamic Programming](../13-dynamic-programming/README.md) - Bitmask DP
- [Math and Number Theory](../17-math-and-number-theory/README.md) - Number representations
- [Backtracking](../15-backtracking/README.md) - Subset generation alternative
