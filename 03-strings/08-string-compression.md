# String Compression

## Overview

String compression involves encoding a string to reduce its size by representing repeated characters or patterns more efficiently. The most common technique is Run-Length Encoding (RLE), which replaces consecutive identical characters with a single character followed by its count. This is fundamental for data compression and appears frequently in coding interviews.

Understanding compression algorithms helps with string manipulation, counting problems, and understanding trade-offs between space and readability. Interview problems often ask you to implement compression, decompression, or both, testing your ability to handle edge cases and produce correct output.

These problems are popular because they're easy to understand but require careful implementation. Edge cases like single characters, very long runs, and the requirement that compression should only be used if it saves space add complexity that separates good candidates from great ones.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| RLE Compress | O(n) | O(n) | O(n) | O(n) |
| RLE Decompress | O(n) | O(m) | O(m) | O(m) |
| In-place compress | O(n) | O(n) | O(n) | O(1) |
| Count-based compress | O(n) | O(n) | O(n) | O(n) |

*m = decompressed size, which can be much larger than compressed size

**Analysis:**
- Compression is O(n) as we scan each character once
- Decompression can be larger if text was highly compressible
- In-place compression is possible when output ≤ input length
- Worst case compression (all unique chars) may increase size

## Key Concepts

### Run-Length Encoding (RLE)

Replace repeated characters with count:

```python
def rle_encode(s: str) -> str:
    """
    Run-length encode a string.
    "aabbbcccc" → "a2b3c4"

    Args:
        s: Input string

    Returns:
        RLE encoded string
    """
    if not s:
        return ""

    result = []
    count = 1

    for i in range(1, len(s)):
        if s[i] == s[i - 1]:
            count += 1
        else:
            result.append(s[i - 1])
            if count > 1:
                result.append(str(count))
            count = 1

    # Don't forget the last run
    result.append(s[-1])
    if count > 1:
        result.append(str(count))

    return "".join(result)


def rle_decode(s: str) -> str:
    """
    Decode RLE encoded string.
    "a2b3c4" → "aabbbcccc"

    Args:
        s: RLE encoded string

    Returns:
        Decoded string
    """
    result = []
    i = 0

    while i < len(s):
        char = s[i]
        i += 1

        # Parse number (can be multi-digit)
        num_str = ""
        while i < len(s) and s[i].isdigit():
            num_str += s[i]
            i += 1

        count = int(num_str) if num_str else 1
        result.append(char * count)

    return "".join(result)
```

### LeetCode-Style Compression

Always include count, even for single characters:

```python
def compress_with_counts(s: str) -> str:
    """
    Compress with counts for all characters.
    "aabbbcccc" → "a2b3c4"
    "abc" → "a1b1c1"
    """
    if not s:
        return ""

    result = []
    count = 1

    for i in range(1, len(s)):
        if s[i] == s[i - 1]:
            count += 1
        else:
            result.append(s[i - 1])
            result.append(str(count))
            count = 1

    result.append(s[-1])
    result.append(str(count))

    return "".join(result)
```

### In-Place Compression

Compress directly in character array:

```python
def compress_in_place(chars: list) -> int:
    """
    Compress character array in place.
    LeetCode 443 - String Compression.

    Args:
        chars: List of characters to compress

    Returns:
        New length after compression

    Example:
        >>> chars = ['a','a','b','b','c','c','c']
        >>> length = compress_in_place(chars)
        >>> chars[:length]
        ['a', '2', 'b', '2', 'c', '3']
    """
    if not chars:
        return 0

    write = 0  # Position to write next compressed data
    read = 0   # Position to read from

    while read < len(chars):
        char = chars[read]
        count = 0

        # Count consecutive characters
        while read < len(chars) and chars[read] == char:
            read += 1
            count += 1

        # Write character
        chars[write] = char
        write += 1

        # Write count if > 1
        if count > 1:
            for digit in str(count):
                chars[write] = digit
                write += 1

    return write
```

### Compression with Conditions

Only compress if it saves space:

```python
def smart_compress(s: str) -> str:
    """
    Compress only if result is shorter than original.

    Args:
        s: Input string

    Returns:
        Compressed string if shorter, else original
    """
    if not s:
        return s

    compressed = []
    count = 1

    for i in range(1, len(s)):
        if s[i] == s[i - 1]:
            count += 1
        else:
            compressed.append(s[i - 1])
            compressed.append(str(count))
            count = 1

    compressed.append(s[-1])
    compressed.append(str(count))

    result = "".join(compressed)
    return result if len(result) < len(s) else s
```

## Implementation

```python
def compress(chars: list) -> int:
    """
    Compress array of characters in place.
    LeetCode 443 solution.

    Args:
        chars: List of characters

    Returns:
        New length of compressed array

    Example:
        >>> chars = ['a','b','b','b','b','b','b','b','b','b','b','b','b']
        >>> length = compress(chars)
        >>> chars[:length]
        ['a', 'b', '1', '2']  # 'b' appears 12 times
    """
    write = 0
    i = 0

    while i < len(chars):
        char = chars[i]
        count = 0

        # Count occurrences
        while i < len(chars) and chars[i] == char:
            i += 1
            count += 1

        # Write character
        chars[write] = char
        write += 1

        # Write count digits if count > 1
        if count > 1:
            count_str = str(count)
            for digit in count_str:
                chars[write] = digit
                write += 1

    return write


def decompress_string(s: str) -> str:
    """
    Decompress encoded string.
    Format: char followed by optional count.

    Args:
        s: Compressed string like "a2b3c"

    Returns:
        Decompressed string like "aabbbc"
    """
    result = []
    i = 0

    while i < len(s):
        # Get character
        char = s[i]
        i += 1

        # Parse count
        count_str = ""
        while i < len(s) and s[i].isdigit():
            count_str += s[i]
            i += 1

        count = int(count_str) if count_str else 1
        result.append(char * count)

    return "".join(result)


def decode_string(s: str) -> str:
    """
    Decode string with nested brackets.
    LeetCode 394 - Decode String.

    Format: k[encoded_string]
    "3[a]2[bc]" → "aaabcbc"
    "3[a2[c]]" → "accaccacc"

    Args:
        s: Encoded string

    Returns:
        Decoded string
    """
    stack = []
    current_str = ""
    current_num = 0

    for char in s:
        if char.isdigit():
            current_num = current_num * 10 + int(char)
        elif char == '[':
            # Push current state and start fresh
            stack.append((current_str, current_num))
            current_str = ""
            current_num = 0
        elif char == ']':
            # Pop and multiply
            prev_str, num = stack.pop()
            current_str = prev_str + current_str * num
        else:
            current_str += char

    return current_str
```

### Advanced Compression

```python
def count_and_say(n: int) -> str:
    """
    Generate n-th term of count-and-say sequence.
    1 → "1"
    2 → "11" (one 1)
    3 → "21" (two 1s)
    4 → "1211" (one 2, one 1)
    5 → "111221" (one 1, one 2, two 1s)
    """
    if n == 1:
        return "1"

    prev = "1"

    for _ in range(n - 1):
        next_str = []
        i = 0

        while i < len(prev):
            char = prev[i]
            count = 0

            while i < len(prev) and prev[i] == char:
                count += 1
                i += 1

            next_str.append(str(count))
            next_str.append(char)

        prev = "".join(next_str)

    return prev


def encoded_length(s: str, k: int) -> int:
    """
    Minimum length to encode string with format char + count.
    Can delete up to k characters first.
    Uses DP approach.
    """
    n = len(s)

    # dp[i][j] = min length to encode s[:i] with j deletions
    # This is a simplified version; full solution is more complex
    def count_digits(count: int) -> int:
        if count == 1:
            return 0
        elif count < 10:
            return 1
        elif count < 100:
            return 2
        else:
            return 3

    # Simplified: just compute RLE length
    if not s:
        return 0

    result = []
    count = 1
    for i in range(1, len(s)):
        if s[i] == s[i - 1]:
            count += 1
        else:
            result.append(1 + count_digits(count))
            count = 1
    result.append(1 + count_digits(count))

    return sum(result)
```

## Common Patterns

### Pattern 1: Two-Pointer Compression

**When to use:** In-place compression of sorted/grouped characters

**Approach:**
1. Read pointer scans through array
2. Write pointer tracks output position
3. Count consecutive duplicates
4. Write character and count at write pointer

```python
def two_pointer_compress(chars: list) -> int:
    write, read = 0, 0
    while read < len(chars):
        char = chars[read]
        count = 0
        while read < len(chars) and chars[read] == char:
            read += 1
            count += 1
        chars[write] = char
        write += 1
        if count > 1:
            for d in str(count):
                chars[write] = d
                write += 1
    return write
```

### Pattern 2: Stack-Based Decoding

**When to use:** Nested or bracketed encoding

**Approach:**
1. Use stack to save state at each opening bracket
2. Build current string incrementally
3. On closing bracket, pop and multiply

```python
def stack_decode(s: str) -> str:
    stack = []
    current = ""
    num = 0
    for char in s:
        if char.isdigit():
            num = num * 10 + int(char)
        elif char == '[':
            stack.append((current, num))
            current, num = "", 0
        elif char == ']':
            prev, mult = stack.pop()
            current = prev + current * mult
        else:
            current += char
    return current
```

### Pattern 3: Look-and-Say Generation

**When to use:** Generating sequences based on description

**Approach:**
1. Start with base case
2. For each term, describe the previous
3. Group consecutive characters and count

```python
def look_and_say(term: str) -> str:
    result = []
    i = 0
    while i < len(term):
        char = term[i]
        count = 0
        while i < len(term) and term[i] == char:
            count += 1
            i += 1
        result.extend([str(count), char])
    return "".join(result)
```

## Interview Tips

### Questions to Ask the Interviewer

- "Should I include count of 1, or omit it?"
- "Should compression be in-place or can I use extra space?"
- "What if compressed length is longer than original?"
- "Can counts be multi-digit (e.g., 'a' repeated 12 times)?"
- "What characters can appear in the input?"

### Common Mistakes to Avoid

- **Forgetting last group:** Process final run after loop ends
- **Off-by-one in count:** Start count at 1, not 0
- **Multi-digit counts:** "12" is two characters, not one
- **Modifying while reading:** Be careful with in-place operations
- **Empty string:** Handle as special case

### Optimization Opportunities

- Use StringBuilder pattern (list + join) for efficiency
- In-place when possible to save space
- Early termination if compression won't help
- Consider multi-digit counts carefully

### What Interviewers Look For

- Correct handling of consecutive groups
- Proper multi-digit count handling
- Clean two-pointer implementation
- Edge case awareness

## Corner Cases

- **Empty string:** Return empty
- **Single character:** May or may not include count
- **No repeats:** "abc" → "abc" or "a1b1c1"
- **All same character:** "aaaa" → "a4"
- **Multi-digit counts:** "a" * 100 → "a100"
- **Compression longer than original:** May need to return original

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| String Compression | Medium | [LeetCode 443](https://leetcode.com/problems/string-compression) | In-place compression |
| Decode String | Medium | [LeetCode 394](https://leetcode.com/problems/decode-string) | Stack-based decoding |
| Count and Say | Medium | [LeetCode 38](https://leetcode.com/problems/count-and-say) | Look-and-say sequence |
| Design Compressed String Iterator | Easy | [LeetCode 604](https://leetcode.com/problems/design-compressed-string-iterator) | Iterator pattern |
| String Compression II | Hard | [LeetCode 1531](https://leetcode.com/problems/string-compression-ii) | DP with deletions |

### Recommended Practice Order

1. Start with String Compression - basic in-place
2. Try Decode String - stack-based approach
3. Move to Count and Say - sequence generation
4. Challenge with String Compression II

## Related Topics

- [String Basics](./01-string-basics.md) - String operations
- [Two Pointers](../02-arrays/03-two-pointers.md) - In-place techniques
- [Stacks](../06-stacks/README.md) - Stack-based parsing
- [Dynamic Programming](../13-dynamic-programming/README.md) - Optimization problems
