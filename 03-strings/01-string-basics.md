# String Basics

## Overview

A string is a sequence of characters, typically used to represent text. In Python, strings are immutable sequences, meaning once created, their contents cannot be changed. This fundamental property has significant implications for algorithm design and performance.

Understanding string internals is crucial for technical interviews. Many candidates waste time and memory by not understanding that string concatenation in a loop creates new strings each time. Knowing when to use lists for building strings and when immutability works in your favor distinguishes strong candidates.

Python strings support Unicode by default, making them versatile but also requiring awareness of character encodings. For interview purposes, most problems assume ASCII characters (a-z, A-Z, 0-9), but always clarify with your interviewer.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Access by index | O(1) | O(1) | O(1) | O(1) |
| Search (substring) | O(1) | O(n×m) | O(n×m) | O(1) |
| Concatenation | O(n+m) | O(n+m) | O(n+m) | O(n+m) |
| Slice | O(k) | O(k) | O(k) | O(k) |
| Length | O(1) | O(1) | O(1) | O(1) |
| Comparison | O(1) | O(n) | O(n) | O(1) |

**Analysis:**
- O(1) access because Python strings are arrays of characters internally
- Concatenation is O(n+m) because a new string must be created
- Length is O(1) because Python caches the length
- Substring search is O(n×m) for naive approach; optimized algorithms exist

## Key Concepts

### Immutability

Strings in Python cannot be modified after creation:

```python
s = "hello"
# s[0] = 'H'  # TypeError: 'str' object does not support item assignment

# Instead, create a new string
s = 'H' + s[1:]  # "Hello" - this creates a new string object

# Immutability implications
s1 = "hello"
s2 = "hello"
print(s1 is s2)  # True - Python interns common strings

# Be careful with loops - each iteration creates new string
# BAD - O(n²) time complexity:
result = ""
for char in "hello":
    result += char  # Creates new string each time!

# GOOD - O(n) time complexity:
chars = []
for char in "hello":
    chars.append(char)
result = "".join(chars)  # Single string creation at the end
```

### Character Encoding

Python 3 strings are Unicode by default:

```python
# ASCII characters (0-127)
ascii_str = "Hello"
print(ord('A'))  # 65 - ASCII code
print(chr(65))   # 'A' - character from code

# Character arithmetic
def is_lowercase(c: str) -> bool:
    return 'a' <= c <= 'z'

def to_uppercase(c: str) -> str:
    if 'a' <= c <= 'z':
        return chr(ord(c) - 32)  # 'a' is 97, 'A' is 65
    return c

# Common character ranges
# 'a'-'z': 97-122
# 'A'-'Z': 65-90
# '0'-'9': 48-57
```

### String Methods

Python provides rich string methods:

```python
s = "  Hello, World!  "

# Case operations
s.lower()        # "  hello, world!  "
s.upper()        # "  HELLO, WORLD!  "
s.capitalize()   # "  hello, world!  " (first char of whole string)
s.title()        # "  Hello, World!  "
s.swapcase()     # "  hELLO, wORLD!  "

# Whitespace
s.strip()        # "Hello, World!" (removes both ends)
s.lstrip()       # "Hello, World!  " (left only)
s.rstrip()       # "  Hello, World!" (right only)

# Search
s.find("World")      # 9 (index or -1 if not found)
s.index("World")     # 9 (raises ValueError if not found)
s.count("l")         # 3
s.startswith("  He") # True
s.endswith("!  ")    # True

# Checks
"hello".isalpha()    # True (letters only)
"12345".isdigit()    # True (digits only)
"hello123".isalnum() # True (alphanumeric)
"   ".isspace()      # True (whitespace only)
"HELLO".isupper()    # True
"hello".islower()    # True

# Split and Join
"a,b,c".split(",")       # ['a', 'b', 'c']
" ".join(['a', 'b', 'c']) # "a b c"
"hello\nworld".splitlines() # ['hello', 'world']

# Replace
"hello".replace("l", "L")     # "heLLo"
"hello".replace("l", "L", 1)  # "heLlo" (max replacements)
```

### String Slicing

Powerful slicing syntax inherited from sequences:

```python
s = "Hello, World!"

# Basic slicing [start:end:step]
s[0:5]      # "Hello" (indices 0-4)
s[7:]       # "World!" (from 7 to end)
s[:5]       # "Hello" (from start to 4)
s[-1]       # "!" (last character)
s[-6:-1]    # "World" (negative indexing)

# Step
s[::2]      # "Hlo ol!" (every 2nd char)
s[::-1]     # "!dlroW ,olleH" (reverse)

# Copying
copy = s[:]  # Creates a new string (though immutable, so same object)
```

## Implementation

```python
def string_operations_demo(s: str) -> dict:
    """
    Demonstrate basic string operations with complexity notes.

    Args:
        s: Input string to demonstrate operations on

    Returns:
        Dictionary with results of various operations
    """
    if not s:
        return {"error": "Empty string"}

    results = {}

    # O(1) - Access by index
    results["first_char"] = s[0]
    results["last_char"] = s[-1]

    # O(1) - Length (cached)
    results["length"] = len(s)

    # O(n) - Character frequency
    from collections import Counter
    results["char_freq"] = dict(Counter(s))

    # O(n) - Check properties
    results["is_alpha"] = s.isalpha()
    results["is_digit"] = s.isdigit()

    return results


def efficient_string_building(chars: list) -> str:
    """
    Build a string efficiently from characters.

    Args:
        chars: List of characters to join

    Returns:
        Joined string

    Example:
        >>> efficient_string_building(['h', 'e', 'l', 'l', 'o'])
        'hello'
    """
    # EFFICIENT: O(n) - single pass to join
    return "".join(chars)

    # INEFFICIENT: O(n²) - creates new string each iteration
    # result = ""
    # for c in chars:
    #     result += c
    # return result


def reverse_string(s: str) -> str:
    """
    Reverse a string.

    Args:
        s: Input string

    Returns:
        Reversed string

    Example:
        >>> reverse_string("hello")
        'olleh'
    """
    # Method 1: Slicing (Pythonic, O(n))
    return s[::-1]

    # Method 2: Reversed + join (O(n))
    # return "".join(reversed(s))

    # Method 3: List conversion (when in-place required for array)
    # chars = list(s)
    # left, right = 0, len(chars) - 1
    # while left < right:
    #     chars[left], chars[right] = chars[right], chars[left]
    #     left += 1
    #     right -= 1
    # return "".join(chars)
```

### Character Array Conversion

```python
def string_as_array(s: str) -> list:
    """
    Work with string as mutable character array.

    Many interview problems require in-place modification.
    Convert to list, modify, convert back.
    """
    # Convert to list for mutability
    chars = list(s)

    # Now we can modify in-place
    for i in range(len(chars)):
        if chars[i].islower():
            chars[i] = chars[i].upper()

    # Convert back to string
    return "".join(chars)


def swap_characters(s: str, i: int, j: int) -> str:
    """
    Swap characters at positions i and j.

    Since strings are immutable, we create a new string.
    """
    chars = list(s)
    chars[i], chars[j] = chars[j], chars[i]
    return "".join(chars)
```

## Common Patterns

### Pattern 1: Character Frequency Counting

**When to use:** Anagrams, character matching, frequency-based problems

**Approach:**
1. Use a dictionary or Counter to count characters
2. Compare frequencies for matching problems
3. Use array of size 26 for lowercase letters (more efficient)

```python
from collections import Counter

def char_frequency(s: str) -> dict:
    """Count character frequencies."""
    return Counter(s)

def char_frequency_array(s: str) -> list:
    """Count lowercase letter frequencies using array."""
    freq = [0] * 26
    for c in s:
        if 'a' <= c <= 'z':
            freq[ord(c) - ord('a')] += 1
    return freq
```

### Pattern 2: Two Pointer String Traversal

**When to use:** Palindrome check, reversal, comparison from both ends

**Approach:**
1. Initialize left and right pointers
2. Move towards center while checking condition
3. Handle odd/even length automatically

```python
def is_palindrome(s: str) -> bool:
    """Check if string is a palindrome using two pointers."""
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
```

### Pattern 3: Build Result with StringBuilder Pattern

**When to use:** When constructing strings incrementally

**Approach:**
1. Use a list to collect characters/substrings
2. Join at the end for O(n) total complexity
3. Avoid += in loops

```python
def transform_string(s: str) -> str:
    """Transform string using builder pattern."""
    result = []
    for char in s:
        if char.isalpha():
            result.append(char.upper())
        elif char.isdigit():
            result.append(char)
    return "".join(result)
```

## Interview Tips

### Questions to Ask the Interviewer

- "Are we dealing with ASCII or Unicode characters?"
- "Should I consider case sensitivity?" (often 'A' != 'a')
- "Should I ignore spaces/punctuation for comparison?"
- "What should I return for empty string input?"
- "Is the input guaranteed to be valid?"

### Common Mistakes to Avoid

- **String concatenation in loops:** Use list + join instead of +=
- **Forgetting immutability:** Trying to modify string in-place
- **Off-by-one in slicing:** Remember end index is exclusive
- **Ignoring empty string:** Always check `if not s`
- **Case sensitivity:** Clarify and handle consistently

### Optimization Opportunities

- Use array of size 26 instead of dict for letter counting
- Pre-compute character sets for O(1) lookup
- Use `in` with sets instead of lists for membership
- Consider `str.translate()` for character replacement

### What Interviewers Look For

- Understanding of string immutability
- Efficient string building (join vs +=)
- Clean handling of edge cases
- Knowledge of Python string methods

## Corner Cases

- **Empty string:** Return appropriate default (empty string, True, 0)
- **Single character:** Often valid palindrome, trivial case
- **All same characters:** "aaaa" - test your logic
- **Spaces and punctuation:** Clarify if they should be ignored
- **Case sensitivity:** "A" vs "a" - clarify handling
- **Unicode:** Non-ASCII characters if applicable
- **Very long strings:** Memory and performance considerations

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Reverse String | Easy | [LeetCode 344](https://leetcode.com/problems/reverse-string) | In-place reversal with two pointers |
| Valid Palindrome | Easy | [LeetCode 125](https://leetcode.com/problems/valid-palindrome) | Handle alphanumeric only |
| First Unique Character | Easy | [LeetCode 387](https://leetcode.com/problems/first-unique-character-in-a-string) | Character frequency counting |
| Ransom Note | Easy | [LeetCode 383](https://leetcode.com/problems/ransom-note) | Character counting comparison |
| Reverse Words in a String | Medium | [LeetCode 151](https://leetcode.com/problems/reverse-words-in-a-string) | Split, reverse, join |

### Recommended Practice Order

1. Start with Reverse String - understand two-pointer reversal
2. Move to Valid Palindrome - add character filtering
3. Try First Unique Character - practice frequency counting

## Related Topics

- [String Manipulation](./02-string-manipulation.md) - Advanced operations
- [Palindromes](./03-palindromes.md) - Specialized palindrome techniques
- [Arrays](../02-arrays/README.md) - Similar indexing and iteration patterns
- [Hashing](../04-hashing/README.md) - Hash maps for string problems
