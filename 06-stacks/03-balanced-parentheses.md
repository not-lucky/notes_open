# Balanced Parentheses

## Overview

The balanced parentheses problem is one of the most classic applications of stacks. Given a string containing various types of brackets—parentheses `()`, square brackets `[]`, and curly braces `{}`—determine if they are properly balanced and nested. Each opening bracket must have a corresponding closing bracket of the same type, and they must be properly nested.

This problem elegantly demonstrates the LIFO nature of stacks: when you encounter a closing bracket, you need to match it with the most recent unmatched opening bracket, which is exactly what a stack provides. The problem extends to validating HTML/XML tags, mathematical expressions, and code syntax.

In interviews, this is often a warm-up problem but can be extended with additional constraints like minimum removals to make valid, longest valid substring, or generating all valid combinations. Understanding this foundation helps with more complex parsing problems.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Basic validation | O(n) | O(n) |
| Longest valid substring | O(n) | O(n) |
| Minimum removals | O(n) | O(n) |
| Generate valid combos | O(4^n / sqrt(n)) | O(n) |

**Analysis:**
- Single pass through the string with stack operations
- Stack space in worst case (all opening brackets) is O(n)
- Each character is pushed and popped at most once
- Generation problems involve Catalan numbers

## Key Concepts

### Matching Pairs

The core insight is that brackets must match in LIFO order:

```python
# Valid: Each opener has a matching closer in correct order
"()"      # Simple pair
"(())"    # Nested
"()[]{}"  # Sequential different types
"({[]})"  # Mixed nested

# Invalid: Mismatched or unclosed
"(]"      # Wrong type
"([)]"    # Wrong nesting order - ] should close [ first
"(("      # Unclosed
")("      # Closer before opener
```

### The Stack Solution

```python
def is_valid(s: str) -> bool:
    """
    Stack approach:
    1. Push each opener onto stack
    2. For each closer, check if it matches stack top
    3. If match, pop; otherwise invalid
    4. Valid if stack is empty at end
    """
    stack = []
    pairs = {')': '(', '}': '{', ']': '['}

    for char in s:
        if char in '({[':
            stack.append(char)
        elif char in ')}]':
            if not stack or stack[-1] != pairs[char]:
                return False
            stack.pop()

    return len(stack) == 0
```

### Nesting Depth

Track the maximum nesting level:

```python
def max_depth(s: str) -> int:
    """Find maximum nesting depth of parentheses."""
    depth = 0
    max_depth = 0

    for char in s:
        if char == '(':
            depth += 1
            max_depth = max(max_depth, depth)
        elif char == ')':
            depth -= 1

    return max_depth

# Example: "((1+(2*3))+((8)/4))+1"
# Depths:  12   3   2  23   2 1  0
# Max depth = 3
```

## Implementation

```python
def is_valid_parentheses(s: str) -> bool:
    """
    Check if string has valid balanced parentheses.

    Handles (), [], {} brackets. Other characters are ignored.

    Args:
        s: Input string

    Returns:
        True if balanced, False otherwise

    Example:
        >>> is_valid_parentheses("()[]{}")
        True
        >>> is_valid_parentheses("([)]")
        False
        >>> is_valid_parentheses("{[]}")
        True
    """
    stack = []
    matching = {')': '(', ']': '[', '}': '{'}

    for char in s:
        if char in '([{':
            # Opening bracket: push to stack
            stack.append(char)
        elif char in ')]}':
            # Closing bracket: must match most recent opener
            if not stack:
                return False  # No opener to match
            if stack[-1] != matching[char]:
                return False  # Wrong type
            stack.pop()  # Matched, remove the opener
        # Ignore other characters

    # Stack should be empty if all openers were matched
    return len(stack) == 0


def min_remove_to_make_valid(s: str) -> str:
    """
    Remove minimum parentheses to make string valid.

    Returns a valid string by removing the minimum number of
    invalid parentheses.

    Args:
        s: String with letters and parentheses

    Returns:
        Valid string with minimum removals

    Example:
        >>> min_remove_to_make_valid("lee(t(c)o)de)")
        "lee(t(c)o)de"
        >>> min_remove_to_make_valid("))((")
        ""
    """
    # Track indices of invalid parentheses
    stack = []  # Stack of indices of unmatched '('
    to_remove = set()

    for i, char in enumerate(s):
        if char == '(':
            stack.append(i)
        elif char == ')':
            if stack:
                stack.pop()  # Matched
            else:
                to_remove.add(i)  # Unmatched ')'

    # Any remaining in stack are unmatched '('
    to_remove.update(stack)

    # Build result without removed indices
    return ''.join(char for i, char in enumerate(s) if i not in to_remove)


def longest_valid_parentheses(s: str) -> int:
    """
    Find length of longest valid parentheses substring.

    Args:
        s: String containing only '(' and ')'

    Returns:
        Length of longest valid substring

    Example:
        >>> longest_valid_parentheses("(()")
        2
        >>> longest_valid_parentheses(")()())")
        4
    """
    stack = [-1]  # Base index for calculating lengths
    max_len = 0

    for i, char in enumerate(s):
        if char == '(':
            stack.append(i)
        else:  # ')'
            stack.pop()
            if not stack:
                # No matching '(', use current index as new base
                stack.append(i)
            else:
                # Valid substring from stack top + 1 to current
                max_len = max(max_len, i - stack[-1])

    return max_len


def generate_parentheses(n: int) -> list:
    """
    Generate all valid combinations of n pairs of parentheses.

    Uses backtracking with stack-like counting.

    Args:
        n: Number of pairs

    Returns:
        List of all valid combinations

    Example:
        >>> generate_parentheses(2)
        ['(())', '()()']
        >>> generate_parentheses(3)
        ['((()))', '(()())', '(())()', '()(())', '()()()']
    """
    result = []

    def backtrack(current: str, open_count: int, close_count: int):
        # Base case: used all parentheses
        if len(current) == 2 * n:
            result.append(current)
            return

        # Can add '(' if we haven't used all n
        if open_count < n:
            backtrack(current + '(', open_count + 1, close_count)

        # Can add ')' if it wouldn't exceed opens
        if close_count < open_count:
            backtrack(current + ')', open_count, close_count + 1)

    backtrack('', 0, 0)
    return result


def check_valid_string(s: str) -> bool:
    """
    Check if string with '*' wildcard is valid.

    '*' can be '(', ')', or empty string.

    Args:
        s: String with '(', ')', and '*'

    Returns:
        True if can be made valid

    Example:
        >>> check_valid_string("(*)")
        True
        >>> check_valid_string("(*))")
        True
    """
    # Track range of possible open counts
    min_open = 0  # Minimum possible unmatched '('
    max_open = 0  # Maximum possible unmatched '('

    for char in s:
        if char == '(':
            min_open += 1
            max_open += 1
        elif char == ')':
            min_open -= 1
            max_open -= 1
        else:  # '*'
            min_open -= 1  # Treat as ')'
            max_open += 1  # Treat as '('

        # Too many ')' even with all '*' as '('
        if max_open < 0:
            return False

        # min_open can't go below 0 (we can use '*' as empty)
        min_open = max(min_open, 0)

    # Valid if we can have exactly 0 unmatched '('
    return min_open == 0
```

### Score of Parentheses

```python
def score_of_parentheses(s: str) -> int:
    """
    Calculate score of balanced parentheses.

    Rules:
    - "()" has score 1
    - "AB" has score A + B
    - "(A)" has score 2 * A

    Args:
        s: Valid balanced parentheses string

    Returns:
        Score

    Example:
        >>> score_of_parentheses("()")
        1
        >>> score_of_parentheses("(())")
        2
        >>> score_of_parentheses("(()(()))")
        6
    """
    stack = [0]  # Current score at each nesting level

    for char in s:
        if char == '(':
            stack.append(0)  # Start new nesting level
        else:  # ')'
            inner = stack.pop()
            # If inner is 0, it's "()" worth 1
            # Otherwise it's "(A)" worth 2 * A
            value = max(1, 2 * inner)
            stack[-1] += value

    return stack[0]
```

## Common Patterns

### Pattern 1: Basic Validation

**When to use:** Check if brackets are balanced

**Approach:**
1. Push openers onto stack
2. Match closers with stack top
3. Return true if stack empty at end

```python
def is_balanced(s: str) -> bool:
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

### Pattern 2: Track Indices

**When to use:** Need to know positions of invalid brackets

**Approach:**
1. Store indices instead of characters
2. Use set/list to collect unmatched positions
3. Build result excluding those positions

```python
def remove_invalid_indices(s: str) -> str:
    stack = []  # Indices of unmatched '('
    invalid = set()

    for i, c in enumerate(s):
        if c == '(':
            stack.append(i)
        elif c == ')':
            if stack:
                stack.pop()
            else:
                invalid.add(i)

    invalid.update(stack)
    return ''.join(c for i, c in enumerate(s) if i not in invalid)
```

### Pattern 3: Use Stack Base Index

**When to use:** Calculate lengths of valid substrings

**Approach:**
1. Initialize stack with -1 as base
2. Push indices of '('
3. On ')', pop and calculate length from new top

```python
def valid_substring_lengths(s: str) -> list:
    """Return lengths of all maximal valid substrings."""
    stack = [-1]
    lengths = []

    for i, c in enumerate(s):
        if c == '(':
            stack.append(i)
        else:
            stack.pop()
            if not stack:
                stack.append(i)
            else:
                lengths.append(i - stack[-1])

    return lengths
```

## Interview Tips

### Questions to Ask the Interviewer

- "What bracket types should I handle - just () or also [] and {}?"
- "What should I return for empty string?"
- "Are there other characters in the string to ignore?"
- "Should I return True/False or the corrected string?"

### Common Mistakes to Avoid

- **Empty stack check:** Always check `if stack:` before `stack[-1]`
- **Order matters:** `([)]` is invalid even though counts match
- **Empty string:** Usually valid (no brackets to mismatch)
- **Returning early:** Check stack is empty at the end

### Optimization Opportunities

- Counter suffices if only `()` (no nesting requirements)
- Can use O(1) space for count-based validation
- For very long strings, early termination on definite failure

### What Interviewers Look For

- Recognition of stack pattern
- Proper handling of all cases
- Clean, readable code
- Ability to extend solution to related problems

## Corner Cases

- **Empty string:** Valid (no mismatches)
- **Single bracket:** Invalid
- **Only openers:** `"((("` - Invalid
- **Only closers:** `")))"` - Invalid
- **Correct count, wrong order:** `")("` - Invalid
- **Mixed types wrong order:** `"([)]"` - Invalid
- **Very deep nesting:** `"(((...)))"` - Valid, test stack capacity

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Valid Parentheses | Easy | [LeetCode 20](https://leetcode.com/problems/valid-parentheses) | Classic problem |
| Minimum Remove to Make Valid | Medium | [LeetCode 1249](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses) | Track indices |
| Longest Valid Parentheses | Hard | [LeetCode 32](https://leetcode.com/problems/longest-valid-parentheses) | Stack with base index |
| Generate Parentheses | Medium | [LeetCode 22](https://leetcode.com/problems/generate-parentheses) | Backtracking |
| Valid Parenthesis String | Medium | [LeetCode 678](https://leetcode.com/problems/valid-parenthesis-string) | Wildcard handling |
| Score of Parentheses | Medium | [LeetCode 856](https://leetcode.com/problems/score-of-parentheses) | Stack with scoring |

### Recommended Practice Order

1. Start with Valid Parentheses - understand the stack pattern
2. Move to Minimum Remove - index tracking extension
3. Try Generate Parentheses - backtracking application
4. Challenge with Longest Valid - harder DP/stack hybrid

## Related Topics

- [Stack Basics](./01-stack-basics.md) - Fundamental stack operations
- [Expression Evaluation](./05-expression-evaluation.md) - More complex parsing
- [Backtracking](../15-backtracking/README.md) - For generation problems
- [Dynamic Programming](../13-dynamic-programming/README.md) - Alternative solutions for some problems
