# Expression Evaluation

## Overview

Expression evaluation is a classic application of stacks that demonstrates how to parse and compute mathematical expressions. This includes handling operator precedence, parentheses, and different notations: infix (normal: `2 + 3 * 4`), postfix (Reverse Polish Notation: `2 3 4 * +`), and prefix (Polish Notation: `+ 2 * 3 4`).

Stacks are essential here because operators must be applied in a specific order, and this order depends on precedence and parentheses. For example, in `2 + 3 * 4`, we can't immediately compute `2 + 3` because `*` has higher precedence. A stack lets us "save" the addition for later while we handle the multiplication.

In interviews, you'll encounter these problems as calculator implementations, parsing expressions, or converting between notations. Understanding the Shunting Yard algorithm for infix-to-postfix conversion and the simple evaluation of postfix notation covers most scenarios.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Evaluate Postfix | O(n) | O(n) |
| Evaluate Prefix | O(n) | O(n) |
| Infix to Postfix | O(n) | O(n) |
| Evaluate Infix | O(n) | O(n) |

**Analysis:**
- Each token is processed exactly once
- Stack space proportional to nesting depth or operator count
- All evaluations are single-pass after conversion
- Shunting Yard algorithm handles precedence in one pass

## Key Concepts

### Three Notations

```
# Same expression in three notations:

# INFIX (standard, humans use this)
# Operators between operands
2 + 3 * 4 = 14

# POSTFIX (Reverse Polish Notation - RPN)
# Operators after operands
2 3 4 * +
# Evaluate left to right: push 2, push 3, push 4
# See *, pop 4 and 3, push 3*4=12
# See +, pop 12 and 2, push 2+12=14

# PREFIX (Polish Notation)
# Operators before operands
+ 2 * 3 4
# Evaluate right to left (or recursively)
```

### Operator Precedence

Standard mathematical precedence:

```python
PRECEDENCE = {
    '+': 1,
    '-': 1,
    '*': 2,
    '/': 2,
    '^': 3,  # Exponentiation (right-associative)
}

# Higher number = higher precedence
# Same precedence = left-to-right (except ^ which is right-to-left)
```

### The Shunting Yard Algorithm

Convert infix to postfix in one pass:

```
Input: A + B * C + D
Output Queue: []
Operator Stack: []

Read A: Output to queue            Queue: [A]        Stack: []
Read +: Push to stack              Queue: [A]        Stack: [+]
Read B: Output to queue            Queue: [A, B]     Stack: [+]
Read *: * > +, push to stack       Queue: [A, B]     Stack: [+, *]
Read C: Output to queue            Queue: [A, B, C]  Stack: [+, *]
Read +: + <= *, pop * to queue     Queue: [A,B,C,*]  Stack: [+]
        + <= +, pop + to queue     Queue: [A,B,C,*,+] Stack: []
        Push + to stack            Queue: [A,B,C,*,+] Stack: [+]
Read D: Output to queue            Queue: [A,B,C,*,+,D] Stack: [+]
End:    Pop remaining to queue     Queue: [A,B,C,*,+,D,+]

Result: A B C * + D +
```

## Implementation

```python
def evaluate_postfix(expression: str) -> int:
    """
    Evaluate a postfix (RPN) expression.

    Tokens separated by spaces. Supports +, -, *, / operators.
    Division is integer division.

    Args:
        expression: Postfix expression with space-separated tokens

    Returns:
        Result of evaluation

    Example:
        >>> evaluate_postfix("2 3 4 * +")
        14
        >>> evaluate_postfix("5 1 2 + 4 * + 3 -")
        14
    """
    stack = []
    tokens = expression.split()

    for token in tokens:
        if token.lstrip('-').isdigit():
            # Operand: push to stack
            stack.append(int(token))
        else:
            # Operator: pop operands, compute, push result
            b = stack.pop()  # Second operand
            a = stack.pop()  # First operand

            if token == '+':
                stack.append(a + b)
            elif token == '-':
                stack.append(a - b)
            elif token == '*':
                stack.append(a * b)
            elif token == '/':
                # Integer division truncating toward zero
                stack.append(int(a / b))

    return stack[0]


def evaluate_prefix(expression: str) -> int:
    """
    Evaluate a prefix (Polish) expression.

    Scan right to left, same algorithm as postfix.

    Args:
        expression: Prefix expression with space-separated tokens

    Returns:
        Result of evaluation

    Example:
        >>> evaluate_prefix("+ 2 * 3 4")
        14
    """
    stack = []
    tokens = expression.split()

    # Process right to left
    for token in reversed(tokens):
        if token.lstrip('-').isdigit():
            stack.append(int(token))
        else:
            a = stack.pop()  # First operand (order matters!)
            b = stack.pop()  # Second operand

            if token == '+':
                stack.append(a + b)
            elif token == '-':
                stack.append(a - b)
            elif token == '*':
                stack.append(a * b)
            elif token == '/':
                stack.append(int(a / b))

    return stack[0]


def infix_to_postfix(expression: str) -> str:
    """
    Convert infix expression to postfix using Shunting Yard algorithm.

    Args:
        expression: Infix expression with space-separated tokens

    Returns:
        Postfix expression

    Example:
        >>> infix_to_postfix("2 + 3 * 4")
        "2 3 4 * +"
        >>> infix_to_postfix("( 2 + 3 ) * 4")
        "2 3 + 4 *"
    """
    precedence = {'+': 1, '-': 1, '*': 2, '/': 2, '^': 3}
    right_associative = {'^'}

    output = []
    operator_stack = []
    tokens = expression.split()

    for token in tokens:
        if token.lstrip('-').isdigit():
            # Operand: output immediately
            output.append(token)
        elif token == '(':
            # Left paren: push to stack
            operator_stack.append(token)
        elif token == ')':
            # Right paren: pop until left paren
            while operator_stack and operator_stack[-1] != '(':
                output.append(operator_stack.pop())
            operator_stack.pop()  # Remove the '('
        elif token in precedence:
            # Operator: pop higher or equal precedence operators
            while (operator_stack and
                   operator_stack[-1] != '(' and
                   operator_stack[-1] in precedence and
                   (precedence[operator_stack[-1]] > precedence[token] or
                    (precedence[operator_stack[-1]] == precedence[token] and
                     token not in right_associative))):
                output.append(operator_stack.pop())
            operator_stack.append(token)

    # Pop remaining operators
    while operator_stack:
        output.append(operator_stack.pop())

    return ' '.join(output)


def evaluate_infix(expression: str) -> int:
    """
    Evaluate infix expression directly using two stacks.

    Args:
        expression: Infix expression with space-separated tokens

    Returns:
        Result of evaluation

    Example:
        >>> evaluate_infix("2 + 3 * 4")
        14
        >>> evaluate_infix("( 2 + 3 ) * 4")
        20
    """
    precedence = {'+': 1, '-': 1, '*': 2, '/': 2}

    def apply_operator(operators, operands):
        """Apply top operator to top two operands."""
        op = operators.pop()
        b = operands.pop()
        a = operands.pop()

        if op == '+':
            operands.append(a + b)
        elif op == '-':
            operands.append(a - b)
        elif op == '*':
            operands.append(a * b)
        elif op == '/':
            operands.append(int(a / b))

    operators = []
    operands = []
    tokens = expression.split()

    for token in tokens:
        if token.lstrip('-').isdigit():
            operands.append(int(token))
        elif token == '(':
            operators.append(token)
        elif token == ')':
            while operators[-1] != '(':
                apply_operator(operators, operands)
            operators.pop()  # Remove '('
        elif token in precedence:
            while (operators and
                   operators[-1] != '(' and
                   operators[-1] in precedence and
                   precedence[operators[-1]] >= precedence[token]):
                apply_operator(operators, operands)
            operators.append(token)

    while operators:
        apply_operator(operators, operands)

    return operands[0]


def basic_calculator(s: str) -> int:
    """
    Evaluate expression with +, -, and parentheses.

    LeetCode 224 style - no spaces, no *, only + - ( ).

    Args:
        s: Expression string like "1+(2-3)"

    Returns:
        Result

    Example:
        >>> basic_calculator("1 + 1")
        2
        >>> basic_calculator(" 2-1 + 2 ")
        3
        >>> basic_calculator("(1+(4+5+2)-3)+(6+8)")
        23
    """
    stack = []
    num = 0
    result = 0
    sign = 1  # 1 for positive, -1 for negative

    for char in s:
        if char.isdigit():
            # Build multi-digit number
            num = num * 10 + int(char)
        elif char == '+':
            result += sign * num
            num = 0
            sign = 1
        elif char == '-':
            result += sign * num
            num = 0
            sign = -1
        elif char == '(':
            # Save current result and sign, start fresh
            stack.append(result)
            stack.append(sign)
            result = 0
            sign = 1
        elif char == ')':
            # Complete current expression
            result += sign * num
            num = 0
            # Apply saved sign and add to saved result
            result *= stack.pop()  # Sign before parenthesis
            result += stack.pop()  # Result before parenthesis
        # Ignore spaces

    result += sign * num
    return result


def calculate_with_multiply_divide(s: str) -> int:
    """
    Evaluate expression with +, -, *, / (no parentheses).

    LeetCode 227 style.

    Args:
        s: Expression like "3+2*2"

    Returns:
        Result (14 / 3 = 4, truncate toward zero)

    Example:
        >>> calculate_with_multiply_divide("3+2*2")
        7
        >>> calculate_with_multiply_divide(" 3/2 ")
        1
    """
    stack = []
    num = 0
    prev_op = '+'

    for i, char in enumerate(s + '+'):  # Sentinel to flush last number
        if char.isdigit():
            num = num * 10 + int(char)
        elif char in '+-*/' or i == len(s):
            if prev_op == '+':
                stack.append(num)
            elif prev_op == '-':
                stack.append(-num)
            elif prev_op == '*':
                stack.append(stack.pop() * num)
            elif prev_op == '/':
                # Truncate toward zero
                stack.append(int(stack.pop() / num))

            prev_op = char
            num = 0

    return sum(stack)
```

## Common Patterns

### Pattern 1: Evaluate Postfix Expression

**When to use:** Given RPN expression or after converting from infix

**Approach:**
1. Scan left to right
2. Push numbers to stack
3. For operators: pop two, compute, push result
4. Final stack element is answer

```python
def eval_rpn(tokens):
    stack = []
    for t in tokens:
        if t in '+-*/':
            b, a = stack.pop(), stack.pop()
            if t == '+': stack.append(a + b)
            elif t == '-': stack.append(a - b)
            elif t == '*': stack.append(a * b)
            else: stack.append(int(a / b))
        else:
            stack.append(int(t))
    return stack[0]
```

### Pattern 2: Two-Stack Evaluation

**When to use:** Evaluate infix directly with operator precedence

**Approach:**
1. One stack for operands, one for operators
2. When seeing operator, pop higher/equal precedence first
3. Parentheses create scope boundaries

```python
def two_stack_eval(expr):
    nums, ops = [], []
    # Apply top operator
    def apply():
        b, a = nums.pop(), nums.pop()
        nums.append(compute(a, ops.pop(), b))
    # Process tokens with precedence
```

### Pattern 3: Sign Stack for Parentheses

**When to use:** Basic calculator with nested parentheses

**Approach:**
1. Track current sign (+ or -)
2. On `(`: push current result and sign
3. On `)`: apply saved sign to result, add to saved result

```python
def basic_calc(s):
    stack = []
    result, num, sign = 0, 0, 1
    for c in s:
        if c == '(':
            stack.append(result)
            stack.append(sign)
            result, sign = 0, 1
        elif c == ')':
            result += sign * num
            result *= stack.pop()  # sign
            result += stack.pop()  # prev result
            num = 0
```

## Interview Tips

### Questions to Ask the Interviewer

- "What operators should I support?" (+, -, *, /, ^, %)
- "How should I handle division?" (integer, floating point, truncation)
- "Are parentheses always balanced?"
- "Can numbers be negative in input?"
- "Are there spaces between tokens?"

### Common Mistakes to Avoid

- **Operator order:** In postfix, first pop is second operand
- **Division truncation:** Python's `//` truncates toward negative infinity; use `int(a/b)` for toward zero
- **Multi-digit numbers:** Build number digit by digit
- **Unary minus:** Handle `-3` at start or after `(`

### Optimization Opportunities

- Early termination for invalid expressions
- Use array of ints instead of string operations
- Compile expression to bytecode for repeated evaluation

### What Interviewers Look For

- Understanding of operator precedence
- Correct stack usage pattern
- Clean handling of edge cases
- Ability to extend to more operators

## Corner Cases

- **Empty expression:** Handle gracefully
- **Single number:** Return that number
- **Leading/trailing spaces:** Strip or handle in parsing
- **Unary operators:** `-3 + 2` needs special handling
- **Division by zero:** Check or assume valid input
- **Integer overflow:** May need big integers or long
- **Whitespace:** May or may not be present

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Evaluate Reverse Polish Notation | Medium | [LeetCode 150](https://leetcode.com/problems/evaluate-reverse-polish-notation) | Basic postfix eval |
| Basic Calculator | Hard | [LeetCode 224](https://leetcode.com/problems/basic-calculator) | +, -, parentheses |
| Basic Calculator II | Medium | [LeetCode 227](https://leetcode.com/problems/basic-calculator-ii) | +, -, *, /, no parens |
| Basic Calculator III | Hard | [LeetCode 772](https://leetcode.com/problems/basic-calculator-iii) | All operators + parens |
| Expression Add Operators | Hard | [LeetCode 282](https://leetcode.com/problems/expression-add-operators) | Insert operators |
| Different Ways to Add Parentheses | Medium | [LeetCode 241](https://leetcode.com/problems/different-ways-to-add-parentheses) | All groupings |

### Recommended Practice Order

1. Start with Evaluate Reverse Polish Notation - simplest form
2. Move to Basic Calculator II - add precedence
3. Try Basic Calculator - add parentheses handling
4. Challenge with Basic Calculator III - combine everything

## Related Topics

- [Stack Basics](./01-stack-basics.md) - Fundamental stack operations
- [Balanced Parentheses](./03-balanced-parentheses.md) - Parentheses matching
- [Recursion](../01-fundamentals/04-recursion-basics.md) - Recursive parsing alternative
- [Trees](../08-trees/README.md) - Expression trees for evaluation
