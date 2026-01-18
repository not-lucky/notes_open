# XOR Properties

## Overview

XOR (exclusive or) is perhaps the most powerful bitwise operator for solving algorithmic problems. Its unique properties—self-cancellation, commutativity, and associativity—make it ideal for finding unique elements, swapping values, and detecting differences. Unlike AND and OR, XOR is reversible: if you know the result and one input, you can recover the other.

The magic of XOR lies in its definition: the result is 1 if and only if the inputs differ. This means `a ^ a = 0` (same inputs give 0) and `a ^ 0 = a` (XOR with 0 is identity). These two properties are the foundation for nearly all XOR-based algorithms.

XOR problems are interview favorites at companies like Google and Facebook. The classic "Single Number" problem—find the one number that appears once when all others appear twice—has an elegant O(n) time, O(1) space solution using XOR. Mastering XOR transforms seemingly complex problems into one-liners.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| XOR two numbers | O(1) | O(1) | O(1) | O(1) |
| XOR n numbers | O(n) | O(n) | O(n) | O(1) |
| Find single number | O(n) | O(n) | O(n) | O(1) |
| Find two single numbers | O(n) | O(n) | O(n) | O(1) |

**Analysis:**
- Single XOR operations are O(1)
- Finding unique elements requires XORing all elements: O(n)
- Space is always O(1) since XOR accumulates into a single variable

## Key Concepts

### Fundamental XOR Properties

```
1. Identity:     a ^ 0 = a
2. Self-Inverse: a ^ a = 0
3. Commutative:  a ^ b = b ^ a
4. Associative:  (a ^ b) ^ c = a ^ (b ^ c)
```

These combine to give powerful results:

```python
# Cancellation: pairs cancel out
a ^ b ^ a = b
1 ^ 2 ^ 3 ^ 2 ^ 1 = 3

# Order doesn't matter
a ^ b ^ c = c ^ a ^ b = b ^ c ^ a
```

### XOR Truth Table

```
A | B | A ^ B
0 | 0 |   0
0 | 1 |   1
1 | 0 |   1
1 | 1 |   0

"1 if different, 0 if same"
```

### XOR as "Toggle"

XOR with 1 toggles a bit; XOR with 0 preserves it:

```
1010 ^ 1111 = 0101  (all bits toggled)
1010 ^ 0000 = 1010  (no change)
1010 ^ 1100 = 0110  (toggle selected bits)
```

## Implementation

```python
def single_number(nums: list[int]) -> int:
    """
    Find the number that appears exactly once (all others appear twice).

    Args:
        nums: List of integers where all but one appear twice

    Returns:
        The unique number

    Example:
        >>> single_number([4, 1, 2, 1, 2])
        4
    """
    result = 0
    for num in nums:
        result ^= num
    return result


def find_two_single_numbers(nums: list[int]) -> list[int]:
    """
    Find two numbers that appear exactly once (all others appear twice).

    Args:
        nums: List where exactly two numbers appear once

    Returns:
        The two unique numbers

    Example:
        >>> sorted(find_two_single_numbers([1, 2, 1, 3, 2, 5]))
        [3, 5]
    """
    # Step 1: XOR all numbers to get xor of the two unique numbers
    xor_result = 0
    for num in nums:
        xor_result ^= num

    # Step 2: Find a set bit (differentiating bit between the two)
    # Using rightmost set bit: xor_result & (-xor_result)
    diff_bit = xor_result & (-xor_result)

    # Step 3: Partition numbers into two groups based on diff_bit
    num1, num2 = 0, 0
    for num in nums:
        if num & diff_bit:
            num1 ^= num
        else:
            num2 ^= num

    return [num1, num2]


def missing_number(nums: list[int]) -> int:
    """
    Find the missing number in range [0, n].

    Args:
        nums: List containing n distinct numbers from [0, n]

    Returns:
        The missing number

    Example:
        >>> missing_number([3, 0, 1])
        2
    """
    n = len(nums)
    result = n  # Start with n since indices are 0 to n-1

    for i, num in enumerate(nums):
        result ^= i ^ num

    return result


def swap_xor(a: int, b: int) -> tuple[int, int]:
    """
    Swap two numbers using XOR without temporary variable.

    Example:
        >>> swap_xor(5, 10)
        (10, 5)
    """
    if a != b:  # Important: fails if a and b point to same memory
        a ^= b
        b ^= a
        a ^= b
    return a, b


def find_duplicate(nums: list[int]) -> int:
    """
    Find duplicate in array of n+1 integers in range [1, n].

    Uses Floyd's cycle detection combined with XOR logic.

    Example:
        >>> find_duplicate([1, 3, 4, 2, 2])
        2
    """
    # Floyd's tortoise and hare
    slow = nums[0]
    fast = nums[0]

    # Find intersection point
    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]
        if slow == fast:
            break

    # Find entrance to cycle
    slow = nums[0]
    while slow != fast:
        slow = nums[slow]
        fast = nums[fast]

    return slow


def xor_of_range(n: int) -> int:
    """
    Compute XOR of all numbers from 0 to n.

    Pattern:
    n % 4 == 0: result = n
    n % 4 == 1: result = 1
    n % 4 == 2: result = n + 1
    n % 4 == 3: result = 0

    Example:
        >>> xor_of_range(5)  # 0^1^2^3^4^5 = 1
        1
    """
    remainder = n % 4
    if remainder == 0:
        return n
    elif remainder == 1:
        return 1
    elif remainder == 2:
        return n + 1
    else:  # remainder == 3
        return 0


def xor_of_range_l_to_r(l: int, r: int) -> int:
    """
    Compute XOR of all numbers from l to r (inclusive).

    Uses: XOR(l to r) = XOR(0 to r) ^ XOR(0 to l-1)

    Example:
        >>> xor_of_range_l_to_r(3, 5)  # 3^4^5 = 2
        2
    """
    def xor_to_n(n):
        if n < 0:
            return 0
        remainder = n % 4
        if remainder == 0:
            return n
        elif remainder == 1:
            return 1
        elif remainder == 2:
            return n + 1
        else:
            return 0

    return xor_to_n(r) ^ xor_to_n(l - 1)
```

### Variations

```python
def single_number_iii_alt(nums: list[int]) -> list[int]:
    """
    Alternative approach using any set bit, not just rightmost.
    """
    xor_all = 0
    for num in nums:
        xor_all ^= num

    # Find any set bit (here using highest set bit)
    # Could also use xor_all & -xor_all for lowest
    diff_bit = 1
    while not (xor_all & diff_bit):
        diff_bit <<= 1

    a, b = 0, 0
    for num in nums:
        if num & diff_bit:
            a ^= num
        else:
            b ^= num

    return [a, b]


def check_if_all_bits_set(n: int) -> bool:
    """
    Check if all bits in n are set (n is 2^k - 1 for some k).

    Example:
        >>> check_if_all_bits_set(7)  # 111
        True
        >>> check_if_all_bits_set(6)  # 110
        False
    """
    return n > 0 and (n & (n + 1)) == 0


def find_complement(n: int) -> int:
    """
    Find the complement of n (flip all significant bits).

    Example:
        >>> find_complement(5)  # 101 -> 010 = 2
        2
    """
    if n == 0:
        return 1

    # Create mask with all 1s of same length as n
    mask = n
    mask |= mask >> 1
    mask |= mask >> 2
    mask |= mask >> 4
    mask |= mask >> 8
    mask |= mask >> 16

    return n ^ mask
```

## Common Patterns

### Pattern 1: Find Single Unique Element
**When to use:** All elements appear k times except one

**Approach:**
1. For k=2: XOR all elements; pairs cancel to 0
2. For k=3: Count bits at each position mod 3
3. For two unique: Find differentiating bit, partition and XOR

**Example problems:** Single Number I/II/III, Find the Difference

### Pattern 2: Missing/Duplicate Detection
**When to use:** Find missing or duplicate in known range

**Approach:**
1. XOR all elements with XOR of expected range
2. Missing: result is the missing number
3. Duplicate: combine with index XOR

**Example problems:** Missing Number, Find the Duplicate Number

### Pattern 3: Swap and Toggle
**When to use:** Swap values or toggle bits

**Approach:**
1. Swap: `a ^= b; b ^= a; a ^= b`
2. Toggle specific bits: XOR with a mask
3. Flip all bits: XOR with all 1s

**Example problems:** Swap Without Temp, Single Number III

### Pattern 4: Range XOR
**When to use:** Compute XOR over a range of numbers

**Approach:**
1. Use the pattern: XOR(0 to n) follows 4-cycle
2. XOR(l to r) = XOR(0 to r) ^ XOR(0 to l-1)
3. Precompute prefix XOR for array range queries

**Example problems:** XOR Queries, Range XOR, Subarray XOR

## Interview Tips

### Questions to Ask the Interviewer
- How many times does each element appear?
- What's the range of the numbers?
- Are there negative numbers?
- Is there exactly one unique element or could there be zero or multiple?

### Common Mistakes to Avoid
- **Forgetting edge cases**: What if the array is empty? What if unique element is 0?
- **Wrong assumption about appearances**: XOR only works for pairs, not triples
- **Self-XOR bug**: In swap, `a ^= a` gives 0, so don't swap a variable with itself
- **Ignoring problem constraints**: Some "XOR" problems actually need different approaches

### Optimization Opportunities
- Use range XOR formula instead of loop for 0 to n
- For single number in sorted array, use binary search instead
- Prefix XOR array for multiple range queries

### What Interviewers Look For
- Quick recognition of XOR pattern applicability
- Clean implementation without edge case bugs
- Understanding of why XOR works (self-inverse property)
- Ability to extend to variations (two unique numbers)

## Corner Cases

- **Empty array**: Return 0 or handle as error
- **Single element**: That element is the answer
- **All zeros**: 0 is a valid unique number
- **Negative numbers**: XOR works correctly with two's complement
- **Integer overflow**: Not an issue with XOR

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Single Number | Easy | [LeetCode 136](https://leetcode.com/problems/single-number) | Classic XOR |
| Missing Number | Easy | [LeetCode 268](https://leetcode.com/problems/missing-number) | XOR with indices |
| Find the Difference | Easy | [LeetCode 389](https://leetcode.com/problems/find-the-difference) | XOR characters |
| Single Number III | Medium | [LeetCode 260](https://leetcode.com/problems/single-number-iii) | Two unique elements |
| Single Number II | Medium | [LeetCode 137](https://leetcode.com/problems/single-number-ii) | Bit counting (not pure XOR) |

### Recommended Practice Order
1. Start with Single Number for basic XOR pattern
2. Move to Missing Number to combine XOR with indices
3. Challenge yourself with Single Number III for advanced technique

## Related Topics

- [Bit Basics](./01-bit-basics.md) - Fundamental operators
- [Common Bit Tricks](./02-common-bit-tricks.md) - Other bit manipulations
- [Counting Bits](./04-counting-bits.md) - For Single Number II variant
- [Arrays](../02-arrays/README.md) - Array manipulation context
