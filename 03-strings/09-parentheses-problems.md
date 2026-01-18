# Parentheses Problems

## Overview

Parentheses problems involve validating, generating, or manipulating strings containing bracket characters like `()`, `[]`, and `{}`. These problems are quintessential interview questions because they elegantly demonstrate stack-based algorithms and have clear, unambiguous solutions.

The core insight is that parentheses must be balanced—every opening bracket needs a corresponding closing bracket of the same type, and they must be properly nested. Stacks naturally model this: push on open, pop on close, and check if the stack is empty at the end.

These problems appear constantly in technical interviews at all levels. They test understanding of stack operations, recursion (for generation), and the ability to handle multiple bracket types. Mastering parentheses problems provides a foundation for parsing and other stack-based algorithms.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Validate parentheses | O(n) | O(n) | O(n) | O(n) |
| Generate all valid combinations | O(4^n/√n) | O(4^n/√n) | O(4^n/√n) | O(n) |
| Minimum removals | O(n) | O(n) | O(n) | O(n) |
| Longest valid substring | O(n) | O(n) | O(n) | O(n) |

**Analysis:**
- Validation is O(n) with O(n) stack space in worst case
- Generation produces Catalan number of strings: C_n = (2n)! / ((n+1)! × n!)
- This is approximately 4^n / (n^(3/2) × √π)
- Most problems are solvable in single pass with stack

## Key Concepts

### Stack-Based Validation

The fundamental approach for checking balanced parentheses:

```python
def is_valid(s: str) -> bool:
    """
    Check if parentheses string is valid.
    Valid means: properly opened and closed, correctly nested.

    Args:
        s: String containing parentheses

    Returns:
        True if valid

    Example:
        >>> is_valid("()")
        True
        >>> is_valid("()[]{}")
        True
        >>> is_valid("(]")
        False
    """
    stack = []
    pairs = {')': '(', ']': '[', '}': '{'}

    for char in s:
        if char in '([{':
            stack.append(char)
        elif char in ')]}':
            if not stack or stack[-1] != pairs[char]:
                return False
            stack.pop()

    return len(stack) == 0
```

### Counter-Based Validation (Single Type)

For single bracket type, use a counter instead of stack:

```python
def is_valid_simple(s: str) -> bool:
    """
    Validate string with only () parentheses.
    Uses counter instead of stack for O(1) space.
    """
    count = 0

    for char in s:
        if char == '(':
            count += 1
        elif char == ')':
            count -= 1
            if count < 0:  # More close than open so far
                return False

    return count == 0
```

### Backtracking for Generation

Generate all valid combinations:

```python
def generate_parentheses(n: int) -> list:
    """
    Generate all valid combinations of n pairs of parentheses.

    Args:
        n: Number of pairs

    Returns:
        List of valid strings

    Example:
        >>> generate_parentheses(2)
        ['(())', '()()']
    """
    result = []

    def backtrack(current: str, open_count: int, close_count: int):
        # Base case: used all parentheses
        if len(current) == 2 * n:
            result.append(current)
            return

        # Can add open if we haven't used all
        if open_count < n:
            backtrack(current + '(', open_count + 1, close_count)

        # Can add close if it wouldn't exceed open count
        if close_count < open_count:
            backtrack(current + ')', open_count, close_count + 1)

    backtrack("", 0, 0)
    return result
```

### Minimum Operations

Find minimum changes to make valid:

```python
def min_add_to_make_valid(s: str) -> int:
    """
    Minimum parentheses to add to make string valid.

    Args:
        s: String of '(' and ')'

    Returns:
        Minimum additions needed

    Example:
        >>> min_add_to_make_valid("())")
        1  # Add '(' at beginning
        >>> min_add_to_make_valid("(((")
        3  # Add ')))'
    """
    open_needed = 0  # Unmatched '('
    close_needed = 0  # Unmatched ')' (need '(' before them)

    for char in s:
        if char == '(':
            open_needed += 1
        elif char == ')':
            if open_needed > 0:
                open_needed -= 1  # Matches with existing '('
            else:
                close_needed += 1  # Need a '(' for this ')'

    return open_needed + close_needed
```

## Implementation

```python
def is_valid_parentheses(s: str) -> bool:
    """
    Check if string has valid parentheses.
    LeetCode 20 - Valid Parentheses.

    Args:
        s: String with ()[]{}

    Returns:
        True if valid
    """
    stack = []
    mapping = {')': '(', ']': '[', '}': '{'}

    for char in s:
        if char in mapping.values():  # Opening bracket
            stack.append(char)
        elif char in mapping:  # Closing bracket
            if not stack or stack.pop() != mapping[char]:
                return False
        # Ignore other characters

    return len(stack) == 0


def generate_all_parentheses(n: int) -> list:
    """
    Generate all combinations of n pairs.
    LeetCode 22 - Generate Parentheses.
    """
    result = []

    def generate(current: list, open_count: int, close_count: int):
        if len(current) == 2 * n:
            result.append("".join(current))
            return

        if open_count < n:
            current.append('(')
            generate(current, open_count + 1, close_count)
            current.pop()

        if close_count < open_count:
            current.append(')')
            generate(current, open_count, close_count + 1)
            current.pop()

    generate([], 0, 0)
    return result


def longest_valid_parentheses(s: str) -> int:
    """
    Find length of longest valid parentheses substring.
    LeetCode 32 - Longest Valid Parentheses.

    Args:
        s: String of '(' and ')'

    Returns:
        Length of longest valid substring

    Example:
        >>> longest_valid_parentheses("(()")
        2
        >>> longest_valid_parentheses(")()())")
        4
    """
    # Stack stores indices
    stack = [-1]  # Base index
    max_length = 0

    for i, char in enumerate(s):
        if char == '(':
            stack.append(i)
        else:  # ')'
            stack.pop()
            if not stack:
                # No matching '(', push current as new base
                stack.append(i)
            else:
                # Valid match, calculate length
                max_length = max(max_length, i - stack[-1])

    return max_length


def min_remove_to_make_valid(s: str) -> str:
    """
    Remove minimum parentheses to make string valid.
    LeetCode 1249.

    Args:
        s: String with letters and parentheses

    Returns:
        Valid string with minimum removals
    """
    # First pass: mark invalid ')' for removal
    chars = list(s)
    open_count = 0

    for i, char in enumerate(chars):
        if char == '(':
            open_count += 1
        elif char == ')':
            if open_count > 0:
                open_count -= 1
            else:
                chars[i] = ''  # Mark for removal

    # Second pass: remove excess '(' from right
    open_count = 0
    for i in range(len(chars) - 1, -1, -1):
        if chars[i] == ')':
            open_count += 1
        elif chars[i] == '(':
            if open_count > 0:
                open_count -= 1
            else:
                chars[i] = ''

    return ''.join(chars)
```

### Score and Nesting

```python
def score_of_parentheses(s: str) -> int:
    """
    Calculate score of balanced parentheses.
    () = 1
    AB = A + B
    (A) = 2 * A

    Example:
        >>> score_of_parentheses("(()(()))")
        6  # 2 * (1 + 2*1) = 2 * 3 = 6
    """
    stack = [0]  # Score at current depth

    for char in s:
        if char == '(':
            stack.append(0)
        else:  # ')'
            inner = stack.pop()
            # () = 1, (A) = 2*A
            score = max(2 * inner, 1)
            stack[-1] += score

    return stack[0]


def max_nesting_depth(s: str) -> int:
    """
    Find maximum depth of nested parentheses.

    Example:
        >>> max_nesting_depth("(1+(2*3)+((8)/4))+1")
        3
    """
    depth = 0
    max_depth = 0

    for char in s:
        if char == '(':
            depth += 1
            max_depth = max(max_depth, depth)
        elif char == ')':
            depth -= 1

    return max_depth
```

## Common Patterns

### Pattern 1: Stack for Validation

**When to use:** Check if brackets are balanced

**Approach:**
1. Push opening brackets onto stack
2. For closing, pop and check match
3. Return True if stack empty at end

```python
def validate(s: str) -> bool:
    stack = []
    pairs = {')': '(', ']': '[', '}': '{'}
    for c in s:
        if c in '([{':
            stack.append(c)
        elif c in ')]}':
            if not stack or stack[-1] != pairs[c]:
                return False
            stack.pop()
    return not stack
```

### Pattern 2: Backtracking for Generation

**When to use:** Generate all valid combinations

**Approach:**
1. Track open and close counts
2. Add open if count < n
3. Add close if close < open

```python
def generate(n: int) -> list:
    result = []
    def backtrack(s, open_cnt, close_cnt):
        if len(s) == 2 * n:
            result.append(s)
            return
        if open_cnt < n:
            backtrack(s + '(', open_cnt + 1, close_cnt)
        if close_cnt < open_cnt:
            backtrack(s + ')', open_cnt, close_cnt + 1)
    backtrack("", 0, 0)
    return result
```

### Pattern 3: Two-Pass for Removal

**When to use:** Remove invalid brackets

**Approach:**
1. First pass: remove unmatched ')'
2. Second pass: remove unmatched '(' (from right)

```python
def remove_invalid(s: str) -> str:
    # Pass 1: handle invalid ')'
    result = []
    open_count = 0
    for c in s:
        if c == '(':
            open_count += 1
            result.append(c)
        elif c == ')':
            if open_count > 0:
                open_count -= 1
                result.append(c)
        else:
            result.append(c)

    # Pass 2: handle extra '(' (reverse)
    final = []
    close_count = 0
    for c in reversed(result):
        if c == ')':
            close_count += 1
            final.append(c)
        elif c == '(':
            if close_count > 0:
                close_count -= 1
                final.append(c)
        else:
            final.append(c)

    return ''.join(reversed(final))
```

## Interview Tips

### Questions to Ask the Interviewer

- "Are we dealing with just () or multiple bracket types?"
- "Should I ignore non-bracket characters?"
- "For generation, what's the maximum n?"
- "For removal, can I remove any characters or just brackets?"
- "Is there a preference between recursive and iterative solutions?"

### Common Mistakes to Avoid

- **Forgetting empty stack check:** Pop on empty stack causes error
- **Wrong pairing logic:** Ensure pairs match correctly
- **Not checking final stack state:** Stack must be empty for valid
- **Off-by-one in generation:** Use correct termination condition
- **Not handling other characters:** Mixed strings need character filtering

### Optimization Opportunities

- Use counter instead of stack for single bracket type
- Use list instead of string concatenation in generation
- Track indices for O(1) removal marking
- Early termination when clearly invalid

### What Interviewers Look For

- Clean stack usage
- Correct backtracking with pruning
- Proper edge case handling
- Understanding of time complexity

## Corner Cases

- **Empty string:** Usually valid (no brackets to balance)
- **Single bracket:** Invalid ("(" or ")")
- **Only opening:** "(((" - invalid
- **Only closing:** ")))" - invalid
- **Nested correctly:** "(())" - valid
- **Interleaved incorrectly:** "([)]" - invalid
- **No brackets:** "abc" - valid (no brackets to check)

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Valid Parentheses | Easy | [LeetCode 20](https://leetcode.com/problems/valid-parentheses) | Basic stack validation |
| Generate Parentheses | Medium | [LeetCode 22](https://leetcode.com/problems/generate-parentheses) | Backtracking generation |
| Longest Valid Parentheses | Hard | [LeetCode 32](https://leetcode.com/problems/longest-valid-parentheses) | Stack with indices |
| Minimum Add to Make Valid | Medium | [LeetCode 921](https://leetcode.com/problems/minimum-add-to-make-parentheses-valid) | Count unmatched |
| Remove Invalid Parentheses | Hard | [LeetCode 301](https://leetcode.com/problems/remove-invalid-parentheses) | BFS/backtracking |
| Score of Parentheses | Medium | [LeetCode 856](https://leetcode.com/problems/score-of-parentheses) | Nested scoring |

### Recommended Practice Order

1. Start with Valid Parentheses - master stack technique
2. Try Generate Parentheses - practice backtracking
3. Move to Minimum Add to Make Valid - counting approach
4. Challenge with Longest Valid Parentheses

## Related Topics

- [Stacks](../06-stacks/README.md) - Stack data structure
- [Backtracking](../15-backtracking/README.md) - Generation techniques
- [String Basics](./01-string-basics.md) - String operations
- [Dynamic Programming](../13-dynamic-programming/README.md) - DP solutions for longest valid
