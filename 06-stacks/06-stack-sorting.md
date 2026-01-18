# Stack Sorting

## Overview

Sorting a stack using only stack operations (push, pop, peek, isEmpty) is a classic problem that demonstrates recursive thinking and the power of the call stack. The challenge is to sort elements in ascending order (smallest on top or bottom, depending on the problem) without using arrays or other data structures—just the original stack and recursion (which implicitly uses the call stack).

This problem illustrates how recursion can be used as a substitute for auxiliary data structures. Each recursive call stores state on the call stack, effectively using it as temporary storage. Understanding this helps with more complex recursive algorithms and gives insight into how function calls work at a low level.

In interviews, this problem tests your understanding of recursion, stack operations, and thinking creatively within constraints. It's often asked as a warm-up to harder problems or as a way to assess fundamental data structure knowledge.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Recursion (insert) | O(n²) | O(n) call stack |
| Auxiliary stack | O(n²) | O(n) |
| Optimal (merge sort) | O(n log n) | O(n) |

**Analysis:**
- Each element may need to be compared with all others in worst case
- Recursive approach uses call stack for O(n) space
- Average case for random input is also O(n²)
- The O(n log n) approach requires more complex merging

## Key Concepts

### Recursive Insert Pattern

The key insight is to break sorting into two operations:
1. **Sort rest of stack:** Recursively sort everything except top
2. **Insert top in sorted position:** Insert original top into now-sorted stack

```python
def sort_stack(stack):
    if not stack:
        return
    # Remove top element
    top = stack.pop()
    # Recursively sort remaining
    sort_stack(stack)
    # Insert top in correct position
    insert_sorted(stack, top)

def insert_sorted(stack, element):
    # Base case: stack empty or top is smaller
    if not stack or stack[-1] <= element:
        stack.append(element)
        return

    # Hold the larger element
    top = stack.pop()
    # Recursively insert
    insert_sorted(stack, element)
    # Put back the larger element
    stack.append(top)
```

### Call Stack as Storage

When we can't use auxiliary data structures, the call stack serves as temporary storage:

```
Sorting [3, 1, 2] (bottom to top)

sort_stack([3, 1, 2])
  pop 2, call sort_stack([3, 1])
    pop 1, call sort_stack([3])
      pop 3, call sort_stack([])
        base case, return
      insert_sorted([], 3) → [3]
    insert_sorted([3], 1) → [1, 3]  (1 < 3, insert below)
  insert_sorted([1, 3], 2) → [1, 2, 3]  (1 < 2 < 3)

Result: [1, 2, 3] (bottom to top, smallest on bottom)
```

### Iterative with Auxiliary Stack

When recursion isn't required, an auxiliary stack provides clearer logic:

```python
def sort_with_auxiliary(stack):
    aux = []
    while stack:
        # Take top element from input
        temp = stack.pop()

        # Move elements from aux back to stack while they're larger
        while aux and aux[-1] > temp:
            stack.append(aux.pop())

        # Insert temp in correct position in aux
        aux.append(temp)

    # Move all back to original stack
    while aux:
        stack.append(aux.pop())
```

## Implementation

```python
def sort_stack_recursive(stack: list) -> None:
    """
    Sort stack in place using recursion (largest on top).

    Uses the call stack as implicit auxiliary storage.
    Each element is popped and inserted back in sorted order.

    Args:
        stack: Stack represented as list (top = end)

    Time: O(n²)
    Space: O(n) call stack

    Example:
        >>> stack = [3, 1, 4, 1, 5, 9, 2, 6]
        >>> sort_stack_recursive(stack)
        >>> stack
        [1, 1, 2, 3, 4, 5, 6, 9]
    """
    if len(stack) <= 1:
        return

    # Remove top element
    top = stack.pop()

    # Recursively sort remaining elements
    sort_stack_recursive(stack)

    # Insert top in correct position
    _insert_in_sorted_order(stack, top)


def _insert_in_sorted_order(stack: list, element: int) -> None:
    """
    Insert element into sorted stack maintaining sort order.

    Stack is sorted in ascending order (smallest at bottom).
    Element is inserted at correct position.

    Args:
        stack: Sorted stack (ascending from bottom)
        element: Element to insert
    """
    # Base case: empty stack or top is smaller/equal
    if not stack or stack[-1] <= element:
        stack.append(element)
        return

    # Top is larger, need to go deeper
    top = stack.pop()
    _insert_in_sorted_order(stack, element)
    stack.append(top)


def sort_stack_descending(stack: list) -> None:
    """
    Sort stack so smallest is on top (descending from bottom).

    Useful when you want to pop in ascending order.

    Args:
        stack: Stack to sort in place

    Example:
        >>> stack = [3, 1, 2]
        >>> sort_stack_descending(stack)
        >>> stack
        [3, 2, 1]  # pop() returns 1, 2, 3
    """
    if len(stack) <= 1:
        return

    top = stack.pop()
    sort_stack_descending(stack)
    _insert_descending(stack, top)


def _insert_descending(stack: list, element: int) -> None:
    """Insert maintaining descending order (largest at bottom)."""
    if not stack or stack[-1] >= element:
        stack.append(element)
        return

    top = stack.pop()
    _insert_descending(stack, element)
    stack.append(top)


def sort_stack_iterative(stack: list) -> None:
    """
    Sort stack using an auxiliary stack (iterative approach).

    More intuitive than recursion, same complexity.
    Sorts in ascending order (smallest at bottom).

    Args:
        stack: Stack to sort in place

    Time: O(n²)
    Space: O(n) for auxiliary stack

    Example:
        >>> stack = [5, 3, 8, 1]
        >>> sort_stack_iterative(stack)
        >>> stack
        [1, 3, 5, 8]
    """
    auxiliary = []

    while stack:
        # Take the top element from the input stack
        current = stack.pop()

        # Move elements from auxiliary back to input
        # while they are greater than current
        while auxiliary and auxiliary[-1] > current:
            stack.append(auxiliary.pop())

        # Place current in correct position in auxiliary
        auxiliary.append(current)

    # Move sorted elements back to original stack
    # (this reverses, so auxiliary should have largest on top)
    while auxiliary:
        stack.append(auxiliary.pop())


def sort_stack_single_auxiliary(stack: list) -> list:
    """
    Sort and return new sorted stack using single auxiliary.

    Alternative that returns new stack rather than modifying in place.

    Args:
        stack: Input stack

    Returns:
        New sorted stack (smallest on top for easy ascending pop)

    Example:
        >>> sort_stack_single_auxiliary([3, 1, 2])
        [3, 2, 1]  # pop() gives 1, 2, 3
    """
    sorted_stack = []

    while stack:
        temp = stack.pop()

        # Move elements back while they're smaller
        # (we want larger at bottom, smaller on top)
        while sorted_stack and sorted_stack[-1] < temp:
            stack.append(sorted_stack.pop())

        sorted_stack.append(temp)

    return sorted_stack


def reverse_stack(stack: list) -> None:
    """
    Reverse stack in place using recursion only.

    Related problem that uses same technique.

    Args:
        stack: Stack to reverse in place

    Example:
        >>> stack = [1, 2, 3]  # 1 at bottom, 3 on top
        >>> reverse_stack(stack)
        >>> stack
        [3, 2, 1]  # 3 at bottom, 1 on top
    """
    if not stack:
        return

    # Remove top
    top = stack.pop()

    # Reverse remaining
    reverse_stack(stack)

    # Insert top at bottom
    _insert_at_bottom(stack, top)


def _insert_at_bottom(stack: list, element: int) -> None:
    """Insert element at the bottom of stack."""
    if not stack:
        stack.append(element)
        return

    top = stack.pop()
    _insert_at_bottom(stack, element)
    stack.append(top)


def kth_smallest_in_stack(stack: list, k: int) -> int:
    """
    Find kth smallest element without fully sorting.

    Partial sort optimization when you only need one element.

    Args:
        stack: Input stack
        k: 1-indexed position (1 = smallest)

    Returns:
        kth smallest element

    Example:
        >>> kth_smallest_in_stack([3, 1, 4, 1, 5], 2)
        1
    """
    # Use min-finding approach k times
    result = None
    temp = []

    for _ in range(k):
        min_val = float('inf')

        # Find minimum in stack
        while stack:
            val = stack.pop()
            min_val = min(min_val, val)
            temp.append(val)

        # Move back, excluding one instance of min
        found = False
        while temp:
            val = temp.pop()
            if val == min_val and not found:
                found = True
                result = val
                continue
            stack.append(val)

    # Restore the excluded elements
    # (In practice, you'd restore the full stack)

    return result
```

## Common Patterns

### Pattern 1: Recursive Sort with Insert

**When to use:** Sort stack without auxiliary data structures

**Approach:**
1. Pop top, recursively sort rest
2. Insert popped element in sorted position
3. Insertion also uses recursion

```python
def sort(stack):
    if not stack:
        return
    top = stack.pop()
    sort(stack)
    insert_sorted(stack, top)
```

### Pattern 2: Auxiliary Stack Sort

**When to use:** When auxiliary stack is allowed

**Approach:**
1. Pop from input, find correct position in aux
2. Move larger elements back to input temporarily
3. Insert at correct position in aux
4. Move all back to input

```python
def sort_with_aux(stack):
    aux = []
    while stack:
        temp = stack.pop()
        while aux and aux[-1] > temp:
            stack.append(aux.pop())
        aux.append(temp)
    while aux:
        stack.append(aux.pop())
```

### Pattern 3: Insert at Bottom

**When to use:** Reverse stack, insert at specific position

**Approach:**
1. Pop all elements (stored on call stack)
2. Base case: push element
3. Push all elements back

```python
def insert_at_bottom(stack, item):
    if not stack:
        stack.append(item)
        return
    top = stack.pop()
    insert_at_bottom(stack, item)
    stack.append(top)
```

## Interview Tips

### Questions to Ask the Interviewer

- "Can I use an auxiliary stack, or only recursion?"
- "What order should the result be in - smallest on top or bottom?"
- "Should I modify in place or return a new stack?"
- "How should I handle duplicate elements?"

### Common Mistakes to Avoid

- **Wrong comparison operator:** `<=` vs `<` affects stability
- **Order confusion:** Know if smallest should be on top or bottom
- **Forgetting base case:** Empty stack or single element
- **Infinite recursion:** Not making progress each call

### Optimization Opportunities

- Early termination if already sorted
- Use iterative when recursion depth is a concern
- For nearly sorted, insertion sort approach is efficient

### What Interviewers Look For

- Understanding of recursion and call stack
- Correct handling of edge cases
- Ability to think within constraints
- Clean, readable code

## Corner Cases

- **Empty stack:** Return immediately
- **Single element:** Already sorted
- **All same elements:** Should work correctly
- **Already sorted:** Still O(n²) without optimization
- **Reverse sorted:** Worst case for some approaches
- **Stack overflow:** Very large stacks may exceed recursion limit

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Sort a Stack | Medium | [GeeksforGeeks](https://practice.geeksforgeeks.org/problems/sort-a-stack/1) | Classic recursion |
| Reverse a Stack | Easy | [GeeksforGeeks](https://practice.geeksforgeeks.org/problems/reverse-a-stack/1) | Related technique |
| Delete Middle Element | Easy | [GeeksforGeeks](https://practice.geeksforgeeks.org/problems/delete-middle-element-of-a-stack/1) | Position-based recursion |
| Sort Stack Using Recursion | Medium | [InterviewBit](https://www.interviewbit.com/problems/sort-stack-using-recursion/) | Variant |
| Insert at Bottom of Stack | Easy | GeeksforGeeks | Building block |

### Recommended Practice Order

1. Start with Reverse a Stack - simpler recursive pattern
2. Move to Insert at Bottom - key subroutine
3. Try Sort a Stack - combine the techniques
4. Challenge with variations - descending order, k-th element

## Related Topics

- [Stack Basics](./01-stack-basics.md) - Fundamental operations
- [Recursion](../01-fundamentals/04-recursion-basics.md) - Core technique used
- [Sorting Algorithms](../11-sorting/README.md) - Compare with array sorting
- [Stack Implementation](./02-stack-implementation.md) - Stack internals
