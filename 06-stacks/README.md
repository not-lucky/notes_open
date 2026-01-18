# Stacks

Welcome to the Stacks section! Stacks are a fundamental data structure that follow the Last-In-First-Out (LIFO) principle. They are essential for solving problems involving nested structures, expression evaluation, backtracking, and many other algorithmic patterns.

## What You'll Learn

- **Stack fundamentals** - LIFO principle, push/pop operations, array vs linked list implementations
- **Core operations** - Building a stack class from scratch
- **Parentheses matching** - Valid parentheses, bracket matching, nested structures
- **Monotonic stacks** - Next greater/smaller element patterns
- **Expression evaluation** - Infix, postfix, prefix notations
- **Advanced techniques** - Min stack, sorting with stacks, real-world applications

## Prerequisites

- [Fundamentals](../01-fundamentals/README.md) - Understanding of Big-O notation and recursion
- [Arrays](../02-arrays/README.md) - Basic array operations
- [Linked Lists](../05-linked-lists/README.md) - Optional, for linked list-based implementation

## Topics

| # | Topic | Description | Key Concepts |
|---|-------|-------------|--------------|
| 01 | [Stack Basics](./01-stack-basics.md) | LIFO principle, push/pop, peek operations | LIFO, array vs linked list, when to use |
| 02 | [Stack Implementation](./02-stack-implementation.md) | Building a stack class from scratch | Class design, dynamic arrays, error handling |
| 03 | [Balanced Parentheses](./03-balanced-parentheses.md) | Valid parentheses, bracket matching | Matching pairs, nesting depth, order validation |
| 04 | [Monotonic Stack](./04-monotonic-stack.md) | Next greater/smaller element patterns | Increasing/decreasing stack, temperature problems |
| 05 | [Expression Evaluation](./05-expression-evaluation.md) | Infix, postfix, prefix expressions | Operator precedence, Shunting Yard, RPN |
| 06 | [Stack Sorting](./06-stack-sorting.md) | Sort stack using recursion | Recursive sorting, auxiliary stack |
| 07 | [Min Stack](./07-min-stack.md) | O(1) minimum retrieval | Space trade-offs, auxiliary stack, tuple approach |
| 08 | [Stack Applications](./08-stack-applications.md) | Undo, browser history, DFS | Real-world uses, call stack, backtracking |

## Learning Path

```
┌─────────────────────────┐
│     Stack Basics        │  ← Start here: understand LIFO principle
└───────────┬─────────────┘
            ↓
┌─────────────────────────────┐
│   Stack Implementation      │  ← Build one to truly understand
└───────────┬─────────────────┘
            ↓
      ┌─────┴─────┐
      ↓           ↓
┌───────────────┐ ┌─────────────────┐
│  Balanced     │ │   Monotonic     │  ← Two fundamental patterns
│ Parentheses   │ │     Stack       │
└───────┬───────┘ └────────┬────────┘
        └──────┬───────────┘
               ↓
┌─────────────────────────┐
│  Expression Evaluation  │  ← Classic interview topic
└───────────┬─────────────┘
            ↓
      ┌─────┴─────┐
      ↓           ↓
┌───────────┐ ┌─────────────┐
│  Stack    │ │  Min Stack  │  ← Design problems
│  Sorting  │ │             │
└─────┬─────┘ └──────┬──────┘
      └──────┬───────┘
             ↓
┌─────────────────────────┐
│   Stack Applications    │  ← Real-world context
└─────────────────────────┘
```

## Why Stacks Matter

Stacks are crucial for interviews because:

1. **Foundation for Recursion** - Call stack is a stack; understand one to master the other
2. **Pattern Recognition** - "Process in reverse order" or "match nested items" often means stack
3. **Ubiquitous** - Used in undo systems, parsing, DFS, backtracking
4. **Design Problems** - Min Stack, LRU Cache variations appear frequently

## Quick Reference

| Operation | Time | Space |
|-----------|------|-------|
| Push | O(1)* | O(1) |
| Pop | O(1) | O(1) |
| Peek/Top | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Size | O(1) | O(1) |

*Amortized O(1) for dynamic array implementation

## Common Patterns

1. **"Match opening/closing brackets"** → Stack for tracking opens
2. **"Find next greater element"** → Monotonic stack
3. **"Evaluate expression"** → Operator stack + operand stack
4. **"Undo/redo operations"** → Two stacks
5. **"DFS without recursion"** → Explicit stack

## Next Steps

After completing this section, you're ready to move on to:
- [Queues](../07-queues/README.md) - FIFO counterpart to stacks
- [Trees](../08-trees/README.md) - Tree traversals use stacks (iterative DFS)
- [Graphs](../10-graphs/README.md) - DFS uses stacks
- [Backtracking](../15-backtracking/README.md) - Call stack and explicit stacks
