# Number Representation

## Overview

Number representation problems involve converting between different numerical formats: Roman numerals to integers, Excel column letters to numbers, base conversions, and string parsing. These problems test understanding of positional notation, encoding schemes, and careful string manipulation.

While conceptually straightforward, these problems require attention to edge cases and clean implementation. Roman numerals have subtraction rules (IV = 4, not IIII), Excel columns use 1-indexed base-26 (not 0-indexed), and integer parsing must handle signs, leading zeros, and overflow.

These problems appear frequently in interviews because they test fundamental programming skills without requiring advanced algorithms. The challenge is implementing correct, clean code under time pressure, handling all edge cases the interviewer might ask about.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Roman to Integer | O(n) | O(n) | O(n) | O(1) |
| Integer to Roman | O(1) | O(1) | O(1) | O(1) |
| Excel to Number | O(n) | O(n) | O(n) | O(1) |
| Number to Excel | O(log n) | O(log n) | O(log n) | O(log n) |
| Base Conversion | O(log n) | O(log n) | O(log n) | O(log n) |

**Analysis:**
- Roman numerals have bounded length (max ~15 characters for 3999)
- Excel columns: O(n) where n is the length of the column string
- Base conversion processes O(log n) digits

## Key Concepts

### Roman Numeral Rules
Values: I=1, V=5, X=10, L=50, C=100, D=500, M=1000

Subtraction rule: Smaller value before larger means subtract
- IV = 4 (5-1), IX = 9 (10-1)
- XL = 40, XC = 90
- CD = 400, CM = 900

### Excel Column Encoding
Excel columns are base-26 but 1-indexed:
- A = 1, B = 2, ..., Z = 26
- AA = 27 (26 + 1), AB = 28, ..., AZ = 52
- BA = 53, ...

This differs from standard base-26 where A would be 0.

### String to Integer (atoi)
Parse rules:
1. Skip leading whitespace
2. Handle optional +/- sign
3. Read digits until non-digit
4. Handle overflow by clamping to INT_MIN/INT_MAX

## Implementation

```python
def roman_to_int(s: str) -> int:
    """
    Convert Roman numeral to integer.

    Args:
        s: Roman numeral string (I, V, X, L, C, D, M)

    Returns:
        Integer value

    Example:
        >>> roman_to_int("MCMXCIV")
        1994
    """
    values = {
        'I': 1, 'V': 5, 'X': 10, 'L': 50,
        'C': 100, 'D': 500, 'M': 1000
    }

    result = 0
    prev_value = 0

    for char in reversed(s):
        curr_value = values[char]
        if curr_value < prev_value:
            result -= curr_value
        else:
            result += curr_value
        prev_value = curr_value

    return result


def int_to_roman(num: int) -> str:
    """
    Convert integer to Roman numeral.

    Args:
        num: Integer between 1 and 3999

    Returns:
        Roman numeral string

    Example:
        >>> int_to_roman(1994)
        "MCMXCIV"
    """
    values = [
        (1000, 'M'), (900, 'CM'), (500, 'D'), (400, 'CD'),
        (100, 'C'), (90, 'XC'), (50, 'L'), (40, 'XL'),
        (10, 'X'), (9, 'IX'), (5, 'V'), (4, 'IV'), (1, 'I')
    ]

    result = []

    for value, symbol in values:
        while num >= value:
            result.append(symbol)
            num -= value

    return ''.join(result)


def excel_column_number(column: str) -> int:
    """
    Convert Excel column letter to number.
    A = 1, B = 2, ..., Z = 26, AA = 27, AB = 28, ...

    Example:
        >>> excel_column_number("AB")
        28
    """
    result = 0

    for char in column:
        result = result * 26 + (ord(char) - ord('A') + 1)

    return result


def excel_column_title(n: int) -> str:
    """
    Convert number to Excel column title.

    Example:
        >>> excel_column_title(28)
        "AB"
    """
    result = []

    while n > 0:
        n -= 1  # Convert to 0-indexed
        result.append(chr(n % 26 + ord('A')))
        n //= 26

    return ''.join(reversed(result))
```

### Variations

```python
def string_to_int(s: str) -> int:
    """
    Implement atoi: string to integer conversion.
    Handles whitespace, sign, overflow.

    Example:
        >>> string_to_int("   -42abc")
        -42
    """
    INT_MIN, INT_MAX = -2**31, 2**31 - 1

    s = s.strip()
    if not s:
        return 0

    # Handle sign
    sign = 1
    start = 0
    if s[0] == '-':
        sign = -1
        start = 1
    elif s[0] == '+':
        start = 1

    # Parse digits
    result = 0
    for i in range(start, len(s)):
        if not s[i].isdigit():
            break
        digit = int(s[i])

        # Check overflow before adding
        if result > (INT_MAX - digit) // 10:
            return INT_MIN if sign == -1 else INT_MAX

        result = result * 10 + digit

    return sign * result


def base_convert(num_str: str, from_base: int, to_base: int) -> str:
    """
    Convert number from one base to another.

    Example:
        >>> base_convert("1010", 2, 10)
        "10"
        >>> base_convert("255", 10, 16)
        "FF"
    """
    # Convert to decimal first
    decimal = 0
    for char in num_str:
        if char.isdigit():
            digit = int(char)
        else:
            digit = ord(char.upper()) - ord('A') + 10
        decimal = decimal * from_base + digit

    # Convert from decimal to target base
    if decimal == 0:
        return "0"

    result = []
    while decimal > 0:
        remainder = decimal % to_base
        if remainder < 10:
            result.append(str(remainder))
        else:
            result.append(chr(ord('A') + remainder - 10))
        decimal //= to_base

    return ''.join(reversed(result))


def int_to_words(num: int) -> str:
    """
    Convert integer to English words.

    Example:
        >>> int_to_words(123)
        "One Hundred Twenty Three"
    """
    if num == 0:
        return "Zero"

    ones = ["", "One", "Two", "Three", "Four", "Five",
            "Six", "Seven", "Eight", "Nine", "Ten",
            "Eleven", "Twelve", "Thirteen", "Fourteen", "Fifteen",
            "Sixteen", "Seventeen", "Eighteen", "Nineteen"]

    tens = ["", "", "Twenty", "Thirty", "Forty", "Fifty",
            "Sixty", "Seventy", "Eighty", "Ninety"]

    thousands = ["", "Thousand", "Million", "Billion"]

    def helper(n: int) -> str:
        if n == 0:
            return ""
        elif n < 20:
            return ones[n]
        elif n < 100:
            return tens[n // 10] + (" " + ones[n % 10] if n % 10 else "")
        else:
            return ones[n // 100] + " Hundred" + (" " + helper(n % 100) if n % 100 else "")

    result = []
    i = 0

    while num > 0:
        if num % 1000 != 0:
            part = helper(num % 1000)
            if thousands[i]:
                part += " " + thousands[i]
            result.append(part)
        num //= 1000
        i += 1

    return " ".join(reversed(result))


def decode_zigzag(encoded: int) -> int:
    """
    Decode zigzag encoding (used in protocol buffers).
    Maps negative integers to odd values.
    0 -> 0, -1 -> 1, 1 -> 2, -2 -> 3, 2 -> 4, ...
    """
    return (encoded >> 1) ^ -(encoded & 1)


def encode_zigzag(n: int) -> int:
    """Encode integer with zigzag encoding."""
    return (n << 1) ^ (n >> 31)  # For 32-bit integers


def is_valid_number(s: str) -> bool:
    """
    Check if string is a valid number.
    Handles integers, decimals, exponents, signs.

    Example:
        >>> is_valid_number("2e10")
        True
        >>> is_valid_number("abc")
        False
    """
    s = s.strip()
    if not s:
        return False

    seen_digit = False
    seen_dot = False
    seen_e = False

    for i, c in enumerate(s):
        if c.isdigit():
            seen_digit = True
        elif c in ('+', '-'):
            if i > 0 and s[i - 1].lower() != 'e':
                return False
        elif c == '.':
            if seen_dot or seen_e:
                return False
            seen_dot = True
        elif c.lower() == 'e':
            if seen_e or not seen_digit:
                return False
            seen_e = True
            seen_digit = False  # Must have digits after e
        else:
            return False

    return seen_digit
```

## Common Patterns

### Pattern 1: Positional Notation
**When to use:** Base conversions, column numbers

**Approach:**
1. Process characters from left to right (or right to left)
2. Multiply running total by base
3. Add current digit value

**Example problems:** Excel column, base conversion

```python
def string_to_base_n(s: str, base: int, char_map: dict) -> int:
    """Generic string to number in base n."""
    result = 0
    for c in s:
        result = result * base + char_map[c]
    return result
```

### Pattern 2: Greedy Decomposition
**When to use:** Integer to Roman, number to words

**Approach:**
1. List values in decreasing order
2. Greedily subtract largest possible value
3. Append corresponding symbol

**Example problems:** Integer to Roman, coin decomposition

### Pattern 3: Handling Subtraction Cases
**When to use:** Roman numerals, special encoding

**Approach:**
1. When current < next, subtract current
2. Or predefine subtraction pairs (CM, XC, etc.)

**Example problems:** Roman to integer

### Pattern 4: Overflow-Safe Parsing
**When to use:** String to integer with bounds

**Approach:**
1. Check BEFORE each operation
2. Compare against (MAX - digit) / 10
3. Clamp to bounds if exceeded

**Example problems:** atoi, string to integer

## Interview Tips

### Questions to Ask the Interviewer
- What is the valid input range?
- Should I handle invalid input (return 0, throw error)?
- Are there specific formatting rules (leading zeros, whitespace)?
- For Excel columns: what's the maximum column?

### Common Mistakes to Avoid
- Off-by-one in 1-indexed systems (Excel is 1-indexed!)
- Forgetting subtraction rule in Roman numerals
- Not handling negative numbers in atoi
- Overflow when building result digit by digit

### Optimization Opportunities
- Use lookup tables for Roman values
- Process from right to left for easier subtraction handling
- Precompute powers for faster base conversion

### What Interviewers Look For
- Clean, readable implementation
- Proper edge case handling
- Understanding of the encoding scheme
- Ability to explain the algorithm

## Corner Cases

- **Zero:** Often special case (Roman numerals don't have zero)
- **Negative numbers:** Roman numerals are positive only; atoi handles sign
- **Empty string:** Return 0 or handle as invalid
- **Leading/trailing whitespace:** atoi typically strips whitespace
- **Overflow:** Clamp to INT_MIN/INT_MAX
- **Invalid characters:** Return 0 or error
- **Single character:** 'A' = 1, 'I' = 1

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Roman to Integer | Easy | [LeetCode 13](https://leetcode.com/problems/roman-to-integer) | Subtraction rule |
| Integer to Roman | Medium | [LeetCode 12](https://leetcode.com/problems/integer-to-roman) | Greedy decomposition |
| Excel Sheet Column Number | Easy | [LeetCode 171](https://leetcode.com/problems/excel-sheet-column-number) | Base-26 conversion |
| Excel Sheet Column Title | Easy | [LeetCode 168](https://leetcode.com/problems/excel-sheet-column-title) | 1-indexed base-26 |
| String to Integer (atoi) | Medium | [LeetCode 8](https://leetcode.com/problems/string-to-integer-atoi) | Parsing + overflow |
| Integer to English Words | Hard | [LeetCode 273](https://leetcode.com/problems/integer-to-english-words) | Complex formatting |

### Recommended Practice Order
1. Start with Roman to Integer to understand value mapping
2. Move to Excel Column Number for base conversion
3. Challenge yourself with String to Integer for edge case handling

## Related Topics

- [Integer Operations](./07-integer-operations.md) - Digit manipulation
- [Strings](../03-strings/README.md) - String parsing
- [Bit Manipulation](../16-bit-manipulation/README.md) - Binary representation
- [Modular Arithmetic](./04-modular-arithmetic.md) - Base conversion math
