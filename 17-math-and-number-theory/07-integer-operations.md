# Integer Operations

## Overview

Integer operations encompass a variety of numerical manipulations that appear frequently in coding interviews. These include reversing digits, checking for palindrome numbers, handling overflow, and performing arithmetic operations with constraints. While seemingly simple, these problems test attention to detail, edge case handling, and understanding of integer representation.

The challenges in integer operations often come from edge cases: negative numbers, zeros, overflow conditions, and numbers with leading zeros when reversed. Problems like "Reverse Integer" are deceptively simple until you consider that reversing 2147483647 would overflow a 32-bit integer.

Understanding how integers are represented and stored helps solve these problems correctly. In Python, integers have arbitrary precision, but many problems explicitly require handling 32-bit or 64-bit integer constraints, simulating what would happen in languages like Java or C++.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Reverse Integer | O(log n) | O(log n) | O(log n) | O(1) |
| Palindrome Check | O(log n) | O(log n) | O(log n) | O(1) |
| Digit Count | O(log n) | O(log n) | O(log n) | O(1) |
| Integer to String | O(log n) | O(log n) | O(log n) | O(log n) |

**Analysis:**
- Most operations process each digit once, giving O(log n) where n is the number
- log₁₀(n) represents the number of digits in n
- Space is O(1) for most operations; string conversion uses O(log n)

## Key Concepts

### 32-bit Integer Bounds
When problems mention "assume 32-bit signed integer":
- Minimum: -2^31 = -2147483648
- Maximum: 2^31 - 1 = 2147483647

Overflow occurs when result exceeds these bounds.

### Digit Extraction
Extract digits from right to left:
```python
while n > 0:
    digit = n % 10  # Get last digit
    n //= 10        # Remove last digit
```

### Python Integer Behavior
Python handles negative modulo differently than other languages:
- Python: -7 % 10 = 3 (always non-negative for positive divisor)
- C/Java: -7 % 10 = -7

For interview problems targeting other languages, handle negatives explicitly.

## Implementation

```python
def reverse_integer(x: int) -> int:
    """
    Reverse digits of a 32-bit signed integer.
    Return 0 if the result overflows.

    Args:
        x: Integer to reverse

    Returns:
        Reversed integer, or 0 if overflow

    Example:
        >>> reverse_integer(123)
        321
        >>> reverse_integer(-123)
        -321
        >>> reverse_integer(1534236469)
        0  # Would overflow
    """
    INT_MIN, INT_MAX = -2**31, 2**31 - 1

    sign = -1 if x < 0 else 1
    x = abs(x)

    result = 0
    while x:
        digit = x % 10
        x //= 10

        # Check for overflow before adding digit
        if result > (INT_MAX - digit) // 10:
            return 0

        result = result * 10 + digit

    return sign * result


def is_palindrome_number(x: int) -> bool:
    """
    Check if an integer is a palindrome.
    Negative numbers are not palindromes.

    Example:
        >>> is_palindrome_number(121)
        True
        >>> is_palindrome_number(-121)
        False
    """
    # Negative numbers and numbers ending in 0 (except 0) are not palindromes
    if x < 0 or (x % 10 == 0 and x != 0):
        return False

    # Reverse half of the number
    reversed_half = 0
    while x > reversed_half:
        reversed_half = reversed_half * 10 + x % 10
        x //= 10

    # Compare: x == reversed_half (even digits) or x == reversed_half // 10 (odd digits)
    return x == reversed_half or x == reversed_half // 10


def count_digits(n: int) -> int:
    """
    Count the number of digits in n.

    Example:
        >>> count_digits(12345)
        5
    """
    if n == 0:
        return 1

    n = abs(n)
    count = 0
    while n:
        count += 1
        n //= 10

    return count


def sum_of_digits(n: int) -> int:
    """
    Sum all digits of n.

    Example:
        >>> sum_of_digits(12345)
        15
    """
    n = abs(n)
    total = 0
    while n:
        total += n % 10
        n //= 10
    return total
```

### Variations

```python
def add_digits(n: int) -> int:
    """
    Repeatedly add digits until single digit (digital root).
    Formula: 1 + (n - 1) % 9 for n > 0

    Example:
        >>> add_digits(38)  # 3+8=11, 1+1=2
        2
    """
    if n == 0:
        return 0
    return 1 + (n - 1) % 9


def multiply_digits(n: int) -> int:
    """Multiply all non-zero digits."""
    n = abs(n)
    if n == 0:
        return 0

    result = 1
    while n:
        digit = n % 10
        if digit != 0:
            result *= digit
        n //= 10

    return result


def get_digit_at_position(n: int, pos: int) -> int:
    """
    Get digit at position (0 = rightmost).

    Example:
        >>> get_digit_at_position(12345, 2)
        3
    """
    n = abs(n)
    return (n // (10 ** pos)) % 10


def set_digit_at_position(n: int, pos: int, digit: int) -> int:
    """Replace digit at position with new digit."""
    n = abs(n)
    current = get_digit_at_position(n, pos)
    power = 10 ** pos
    return n - current * power + digit * power


def next_greater_same_digits(n: int) -> int:
    """
    Find next greater number with same digits.
    Return -1 if not possible.

    Example:
        >>> next_greater_same_digits(1234)
        1243
        >>> next_greater_same_digits(4321)
        -1
    """
    digits = list(str(n))
    length = len(digits)

    # Find rightmost digit smaller than its next digit
    i = length - 2
    while i >= 0 and digits[i] >= digits[i + 1]:
        i -= 1

    if i < 0:
        return -1  # No greater permutation

    # Find smallest digit larger than digits[i] to its right
    j = length - 1
    while digits[j] <= digits[i]:
        j -= 1

    # Swap
    digits[i], digits[j] = digits[j], digits[i]

    # Reverse suffix
    digits[i + 1:] = reversed(digits[i + 1:])

    result = int(''.join(digits))

    # Check 32-bit overflow
    if result > 2**31 - 1:
        return -1

    return result


def count_specific_digit(n: int, d: int) -> int:
    """
    Count occurrences of digit d in number n.

    Example:
        >>> count_specific_digit(122333, 3)
        3
    """
    n = abs(n)
    count = 0

    if n == 0 and d == 0:
        return 1

    while n:
        if n % 10 == d:
            count += 1
        n //= 10

    return count


def is_armstrong_number(n: int) -> bool:
    """
    Check if n is an Armstrong number (narcissistic number).
    Sum of digits each raised to power of digit count equals n.

    Example:
        >>> is_armstrong_number(153)  # 1^3 + 5^3 + 3^3 = 153
        True
    """
    if n < 0:
        return False

    digits = list(str(n))
    power = len(digits)
    total = sum(int(d) ** power for d in digits)

    return total == n
```

## Common Patterns

### Pattern 1: Digit-by-Digit Processing
**When to use:** Reversing, summing, or analyzing digits

**Approach:**
1. Extract rightmost digit with n % 10
2. Remove it with n //= 10
3. Build result or accumulate value

**Example problems:** Reverse integer, digit sum, palindrome

```python
def process_digits(n: int) -> list[int]:
    """Extract all digits (right to left)."""
    if n == 0:
        return [0]
    n = abs(n)
    digits = []
    while n:
        digits.append(n % 10)
        n //= 10
    return digits  # Reversed order
```

### Pattern 2: Overflow Prevention
**When to use:** When result might exceed integer bounds

**Approach:**
1. Check BEFORE the operation would cause overflow
2. Compare against (MAX - digit) / 10

**Example problems:** Reverse integer, string to integer (atoi)

```python
def safe_multiply_add(current: int, multiplier: int, addition: int,
                      max_val: int) -> tuple[int, bool]:
    """Safely perform current * multiplier + addition."""
    if current > (max_val - addition) // multiplier:
        return 0, True  # Would overflow
    return current * multiplier + addition, False
```

### Pattern 3: Half-Reversal for Palindrome
**When to use:** Palindrome check without string conversion

**Approach:**
1. Reverse only half the digits
2. Compare original half with reversed half
3. Handle odd-length numbers

**Example problems:** Palindrome number, happy number

### Pattern 4: Digit Manipulation for Next/Previous
**When to use:** Finding next permutation with same digits

**Approach:**
1. Find rightmost ascending pair
2. Swap with smallest larger digit to right
3. Reverse suffix

**Example problems:** Next greater element III, next permutation

## Interview Tips

### Questions to Ask the Interviewer
- What should I return for negative numbers?
- Should I handle 32-bit overflow or use arbitrary precision?
- Is the input guaranteed to be valid?
- Should I convert to string or use pure arithmetic?

### Common Mistakes to Avoid
- Forgetting that reversing might cause overflow
- Not handling negative numbers correctly with modulo
- Off-by-one in digit position indexing
- Forgetting that 0 is a valid single digit

### Optimization Opportunities
- Reverse only half for palindrome check
- Use digital root formula instead of iteration (add_digits)
- Early termination when impossible (e.g., number ending in 0)

### What Interviewers Look For
- Careful handling of edge cases (0, negatives, overflow)
- Clean digit extraction loop
- Understanding of overflow checking
- Ability to work without string conversion when required

## Corner Cases

- **Zero:** Has 1 digit, is a palindrome, reverses to 0
- **Negative numbers:** Not palindromes; reverse preserves sign
- **Numbers ending in 0:** 100 reverses to 1 (leading zeros dropped)
- **Single digit:** Always palindrome, reverses to itself
- **Overflow:** 2147483647 reversed would be > 2^31-1
- **INT_MIN:** -2147483648 has no positive equivalent in 32-bit

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Reverse Integer | Medium | [LeetCode 7](https://leetcode.com/problems/reverse-integer) | Handle overflow |
| Palindrome Number | Easy | [LeetCode 9](https://leetcode.com/problems/palindrome-number) | Half reversal technique |
| Add Digits | Easy | [LeetCode 258](https://leetcode.com/problems/add-digits) | Digital root formula |
| Happy Number | Easy | [LeetCode 202](https://leetcode.com/problems/happy-number) | Digit squares + cycle detection |
| String to Integer (atoi) | Medium | [LeetCode 8](https://leetcode.com/problems/string-to-integer-atoi) | Parsing + overflow |
| Next Greater Element III | Medium | [LeetCode 556](https://leetcode.com/problems/next-greater-element-iii) | Next permutation |

### Recommended Practice Order
1. Start with Palindrome Number for basic digit handling
2. Move to Reverse Integer to practice overflow handling
3. Challenge yourself with Next Greater Element III for permutation logic

## Related Topics

- [Number Representation](./10-number-representation.md) - Converting between formats
- [Bit Manipulation](../16-bit-manipulation/README.md) - Binary representations
- [Modular Arithmetic](./04-modular-arithmetic.md) - Working with remainders
- [Strings](../03-strings/README.md) - String-based number manipulation
