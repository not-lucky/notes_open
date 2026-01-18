# String Manipulation

## Overview

String manipulation refers to the various operations performed to transform, modify, or rearrange strings. Since Python strings are immutable, all manipulations create new strings rather than modifying existing ones. Understanding efficient manipulation techniques is crucial for solving interview problems without hitting time limit exceeded errors.

Common manipulation operations include reversal, rotation, case conversion, character replacement, and various transformations. These operations form the building blocks for more complex string algorithms. Mastering them helps you quickly implement solutions during interviews.

In technical interviews, string manipulation problems test your understanding of string properties, your ability to work within immutability constraints, and your knowledge of time-space trade-offs. Many problems can be solved elegantly using Python's built-in methods, but interviewers may ask you to implement them from scratch.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Reverse | O(n) | O(n) | O(n) | O(n) |
| Rotate by k | O(n) | O(n) | O(n) | O(n) |
| Replace all | O(n) | O(n) | O(n) | O(n) |
| Transform (map) | O(n) | O(n) | O(n) | O(n) |
| Strip whitespace | O(n) | O(n) | O(n) | O(n) |

**Analysis:**
- All operations are O(n) because we must process each character
- Space is O(n) because we create a new string (immutability)
- In-place operations aren't truly possible with Python strings
- When asked for O(1) space, convert to list, modify, join back

## Key Concepts

### String Reversal Techniques

Multiple ways to reverse, each with trade-offs:

```python
s = "hello"

# Method 1: Slicing (most Pythonic, O(n) time and space)
reversed_s = s[::-1]  # "olleh"

# Method 2: reversed() + join (clear intent)
reversed_s = "".join(reversed(s))  # "olleh"

# Method 3: List conversion (when in-place logic needed)
chars = list(s)
left, right = 0, len(chars) - 1
while left < right:
    chars[left], chars[right] = chars[right], chars[left]
    left += 1
    right -= 1
reversed_s = "".join(chars)  # "olleh"

# Method 4: Recursion (not recommended - O(n) stack space)
def reverse_recursive(s: str) -> str:
    if len(s) <= 1:
        return s
    return reverse_recursive(s[1:]) + s[0]
```

### String Rotation

Rotation moves characters from one end to the other:

```python
def rotate_left(s: str, k: int) -> str:
    """
    Rotate string left by k positions.
    "hello" rotated left by 2 → "llohe"
    """
    if not s:
        return s
    k = k % len(s)  # Handle k > len(s)
    return s[k:] + s[:k]


def rotate_right(s: str, k: int) -> str:
    """
    Rotate string right by k positions.
    "hello" rotated right by 2 → "lohel"
    """
    if not s:
        return s
    k = k % len(s)
    return s[-k:] + s[:-k]


# Rotation property: A rotation of S is a substring of S+S
def is_rotation(s1: str, s2: str) -> bool:
    """Check if s2 is a rotation of s1."""
    if len(s1) != len(s2):
        return False
    return s2 in (s1 + s1)
```

### Character Transformation

Transforming characters based on rules:

```python
def transform_characters(s: str) -> str:
    """
    Apply transformation rules to each character.
    """
    result = []
    for char in s:
        if char.isalpha():
            # Toggle case
            result.append(char.swapcase())
        elif char.isdigit():
            # Replace digit with its complement to 9
            result.append(str(9 - int(char)))
        else:
            # Keep other characters
            result.append(char)
    return "".join(result)


# Using str.translate() for efficient character mapping
def translate_example(s: str) -> str:
    """Use translate for character-by-character mapping."""
    # Create translation table
    table = str.maketrans(
        "aeiou",      # Characters to replace
        "12345",      # Replacements
        " "           # Characters to delete
    )
    return s.translate(table)
    # "hello world" → "h2ll4w4rld"
```

### Word-Level Manipulation

Operating on words within strings:

```python
def reverse_words(s: str) -> str:
    """
    Reverse the order of words in a string.
    "hello world" → "world hello"
    """
    words = s.split()
    return " ".join(reversed(words))


def reverse_each_word(s: str) -> str:
    """
    Reverse each word individually.
    "hello world" → "olleh dlrow"
    """
    return " ".join(word[::-1] for word in s.split())


def capitalize_words(s: str) -> str:
    """Capitalize first letter of each word."""
    return " ".join(word.capitalize() for word in s.split())
```

## Implementation

```python
def reverse_string_in_place(chars: list) -> None:
    """
    Reverse a character array in place.

    Args:
        chars: List of characters to reverse

    Note:
        Modifies the input list directly.
        This is how LeetCode 344 expects the solution.

    Example:
        >>> chars = ['h', 'e', 'l', 'l', 'o']
        >>> reverse_string_in_place(chars)
        >>> chars
        ['o', 'l', 'l', 'e', 'h']
    """
    left, right = 0, len(chars) - 1
    while left < right:
        chars[left], chars[right] = chars[right], chars[left]
        left += 1
        right -= 1


def reverse_words_in_string(s: str) -> str:
    """
    Reverse the order of words in a string.

    Args:
        s: Input string with words separated by spaces

    Returns:
        String with word order reversed

    Example:
        >>> reverse_words_in_string("the sky is blue")
        'blue is sky the'
    """
    # Handle edge cases
    if not s:
        return s

    # Split handles multiple spaces, strip handles leading/trailing
    words = s.split()

    # Reverse word order and join with single space
    return " ".join(words[::-1])


def rotate_string(s: str, k: int, direction: str = "left") -> str:
    """
    Rotate string by k positions.

    Args:
        s: Input string
        k: Number of positions to rotate
        direction: "left" or "right"

    Returns:
        Rotated string

    Example:
        >>> rotate_string("abcdef", 2, "left")
        'cdefab'
        >>> rotate_string("abcdef", 2, "right")
        'efabcd'
    """
    if not s:
        return s

    n = len(s)
    k = k % n  # Normalize k

    if k == 0:
        return s

    if direction == "left":
        return s[k:] + s[:k]
    else:  # right
        return s[-k:] + s[:-k]
```

### Advanced Manipulation

```python
def zigzag_conversion(s: str, num_rows: int) -> str:
    """
    Convert string to zigzag pattern and read row by row.

    For "PAYPALISHIRING" with 3 rows:
    P   A   H   N
    A P L S I I G
    Y   I   R

    Read as: "PAHNAPLSIIGYIR"
    """
    if num_rows == 1 or num_rows >= len(s):
        return s

    # Create rows
    rows = [[] for _ in range(num_rows)]

    current_row = 0
    going_down = False

    for char in s:
        rows[current_row].append(char)

        # Change direction at top or bottom
        if current_row == 0 or current_row == num_rows - 1:
            going_down = not going_down

        current_row += 1 if going_down else -1

    # Join all rows
    return "".join("".join(row) for row in rows)


def rearrange_string(s: str) -> str:
    """
    Rearrange string so no two adjacent characters are the same.
    Returns empty string if not possible.

    Uses max heap to always place most frequent character first.
    """
    from collections import Counter
    import heapq

    # Count frequencies
    freq = Counter(s)

    # Max heap (negate for max behavior)
    heap = [(-count, char) for char, count in freq.items()]
    heapq.heapify(heap)

    result = []
    prev_count, prev_char = 0, ''

    while heap:
        count, char = heapq.heappop(heap)
        result.append(char)

        # Push back previous character if it still has count
        if prev_count < 0:
            heapq.heappush(heap, (prev_count, prev_char))

        # Update previous (count is negative, so add 1 to decrease)
        prev_count, prev_char = count + 1, char

    result_str = "".join(result)

    # Verify no adjacent duplicates
    if len(result_str) != len(s):
        return ""

    return result_str
```

## Common Patterns

### Pattern 1: Reversal Algorithm for Rotation

**When to use:** Rotate array/string in O(1) space using list

**Approach:**
1. Reverse the entire array
2. Reverse first k elements
3. Reverse remaining elements

```python
def rotate_using_reversal(chars: list, k: int) -> None:
    """
    Rotate list right by k using reversal algorithm.
    O(n) time, O(1) space.
    """
    def reverse(left: int, right: int):
        while left < right:
            chars[left], chars[right] = chars[right], chars[left]
            left += 1
            right -= 1

    n = len(chars)
    k = k % n

    reverse(0, n - 1)      # Reverse all
    reverse(0, k - 1)      # Reverse first k
    reverse(k, n - 1)      # Reverse rest
```

### Pattern 2: Two-Pass Transformation

**When to use:** When transformation depends on global property

**Approach:**
1. First pass: collect information
2. Second pass: apply transformation

```python
def normalize_spaces(s: str) -> str:
    """
    Replace multiple spaces with single space.
    """
    result = []
    prev_space = True  # Treat start as having space (skip leading)

    for char in s:
        if char == ' ':
            if not prev_space:
                result.append(char)
            prev_space = True
        else:
            result.append(char)
            prev_space = False

    # Remove trailing space if any
    if result and result[-1] == ' ':
        result.pop()

    return "".join(result)
```

### Pattern 3: In-Place Word Reversal

**When to use:** Reverse words with O(1) extra space

**Approach:**
1. Reverse entire string
2. Reverse each word individually
3. Clean up spaces

```python
def reverse_words_in_place(chars: list) -> None:
    """
    Reverse words in character array in place.
    ['t','h','e',' ','s','k','y'] → ['s','k','y',' ','t','h','e']
    """
    def reverse(left: int, right: int):
        while left < right:
            chars[left], chars[right] = chars[right], chars[left]
            left += 1
            right -= 1

    n = len(chars)

    # Step 1: Reverse entire array
    reverse(0, n - 1)

    # Step 2: Reverse each word
    start = 0
    for end in range(n + 1):
        if end == n or chars[end] == ' ':
            reverse(start, end - 1)
            start = end + 1
```

## Interview Tips

### Questions to Ask the Interviewer

- "Should I handle leading/trailing spaces?"
- "How should I handle multiple consecutive spaces?"
- "Is there a constraint on extra space usage?"
- "Should the solution be in-place?"
- "What characters are considered word delimiters?"

### Common Mistakes to Avoid

- **Modifying string directly:** Remember strings are immutable
- **Inefficient concatenation:** Use list + join, not +=
- **Off-by-one in rotation:** Use modulo to handle k > len(s)
- **Forgetting edge cases:** Empty string, single character
- **Not handling spaces properly:** Leading, trailing, multiple

### Optimization Opportunities

- Use slicing for simple reversal/rotation (Pythonic)
- Use `str.translate()` for character-by-character mapping
- Pre-compile regex for complex patterns
- Consider generator expressions for memory efficiency

### What Interviewers Look For

- Understanding of string immutability
- Efficient manipulation without string concatenation in loops
- Clean handling of edge cases (empty, spaces)
- Knowledge of in-place techniques when applicable

## Corner Cases

- **Empty string:** Return empty string
- **Single character:** Return as-is for most operations
- **All spaces:** Handle based on problem requirements
- **Leading/trailing spaces:** Clarify if they should be stripped
- **Multiple consecutive spaces:** Often need special handling
- **Rotation by string length:** Should return original string
- **Rotation by 0:** Return original string

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Reverse String | Easy | [LeetCode 344](https://leetcode.com/problems/reverse-string) | In-place two pointers |
| Reverse String II | Easy | [LeetCode 541](https://leetcode.com/problems/reverse-string-ii) | Reverse every 2k characters |
| Reverse Words in a String | Medium | [LeetCode 151](https://leetcode.com/problems/reverse-words-in-a-string) | Word order reversal |
| Reverse Words in a String III | Easy | [LeetCode 557](https://leetcode.com/problems/reverse-words-in-a-string-iii) | Reverse each word |
| Rotate String | Easy | [LeetCode 796](https://leetcode.com/problems/rotate-string) | Check if rotation exists |
| ZigZag Conversion | Medium | [LeetCode 6](https://leetcode.com/problems/zigzag-conversion) | Pattern simulation |

### Recommended Practice Order

1. Start with Reverse String - master two-pointer reversal
2. Try Reverse Words III - apply to words
3. Move to Reverse Words - handle spaces properly
4. Challenge with ZigZag Conversion

## Related Topics

- [String Basics](./01-string-basics.md) - Foundation for manipulation
- [Palindromes](./03-palindromes.md) - Uses reversal concepts
- [Array Rotation](../02-arrays/09-array-rotation.md) - Same techniques apply
- [Two Pointers](../02-arrays/03-two-pointers.md) - Core technique for reversal
