# Dynamic Arrays

## Overview

A dynamic array is an array that can automatically resize itself when it runs out of capacity. Unlike static arrays with fixed size, dynamic arrays grow (and sometimes shrink) to accommodate new elements. Python's `list` is a dynamic array implementation, as are `ArrayList` in Java and `vector` in C++.

The key insight is that while a single append operation might occasionally be expensive (when resizing is needed), the average cost over many operations remains O(1). This is called **amortized analysis**, and it's a crucial concept for interviews when discussing dynamic arrays.

Understanding dynamic arrays matters for interviews because it demonstrates knowledge of how high-level abstractions work under the hood. When an interviewer asks about the complexity of `list.append()`, they want to hear "amortized O(1)" along with an explanation of why.

## Time and Space Complexity

| Operation | Best | Average | Worst | Amortized | Space |
|-----------|------|---------|-------|-----------|-------|
| Append | O(1) | O(1) | O(n) | O(1) | O(1) |
| Pop (end) | O(1) | O(1) | O(1) | O(1) | O(1) |
| Insert at index | O(1) | O(n) | O(n) | O(n) | O(1) |
| Delete at index | O(1) | O(n) | O(n) | O(n) | O(1) |
| Access | O(1) | O(1) | O(1) | O(1) | O(1) |
| Search | O(1) | O(n) | O(n) | O(n) | O(1) |

**Analysis:**
- Worst case O(n) for append occurs when the array is full and must be resized
- Amortized O(1) for append because expensive resizes are rare
- Insert/delete in middle requires shifting elements, hence O(n)

## Key Concepts

### Growth Factor and Resizing

When a dynamic array fills up, it allocates a new, larger array and copies all elements:

```python
# Python lists use approximately 1.125x growth factor for small arrays
# and ~1.5x for larger ones (implementation-specific)

# Conceptual demonstration:
def resize_demo():
    import sys
    arr = []
    prev_size = 0

    for i in range(100):
        arr.append(i)
        curr_size = sys.getsizeof(arr)
        if curr_size != prev_size:
            print(f"Length: {len(arr)}, Size in bytes: {curr_size}")
            prev_size = curr_size
```

Common growth factors:
- **2x (doubling):** Simple, good amortized performance
- **1.5x:** Uses less memory, still O(1) amortized
- **Golden ratio (~1.618):** Optimal for some use cases

### Amortized Analysis

The idea: spread the cost of expensive operations over many cheap ones.

```python
# Consider appending n elements to an empty array with 2x growth:
# - Start with capacity 1
# - Resize at: 1, 2, 4, 8, 16, ... elements
# - Copy costs: 1 + 2 + 4 + 8 + ... + n/2 = n - 1 copies
# - Total operations: n appends + (n - 1) copies ≈ 2n
# - Average per operation: 2n / n = O(1)

def amortized_demo(n: int) -> tuple:
    """Track operations for n appends."""
    appends = 0
    copies = 0
    capacity = 1
    length = 0

    for _ in range(n):
        if length == capacity:
            # Resize: double capacity, copy all elements
            copies += length
            capacity *= 2
        appends += 1
        length += 1

    return appends, copies, appends + copies
    # For n=1000: (1000, 1023, 2023) ≈ 2 operations per append
```

### Capacity vs Length

Dynamic arrays maintain two values:

```python
class DynamicArray:
    """Conceptual dynamic array implementation."""

    def __init__(self):
        self._capacity = 1      # Total slots allocated
        self._length = 0        # Slots actually used
        self._data = [None] * self._capacity

    def __len__(self):
        return self._length     # What the user sees

    def _resize(self, new_capacity: int):
        """Create new array and copy elements."""
        new_data = [None] * new_capacity
        for i in range(self._length):
            new_data[i] = self._data[i]
        self._data = new_data
        self._capacity = new_capacity
```

### Memory Overhead

Dynamic arrays trade memory for flexibility:

```python
import sys

# Empty list still has overhead
empty = []
print(sys.getsizeof(empty))  # 56 bytes (on 64-bit Python 3.x)

# Size grows in chunks, not per element
arr = []
for i in range(10):
    arr.append(i)
    print(f"len={len(arr)}, size={sys.getsizeof(arr)}")
    # Size increases in chunks, not linearly
```

## Implementation

```python
class DynamicArray:
    """
    A simple dynamic array implementation demonstrating core concepts.

    This mimics how Python's list works internally.
    """

    def __init__(self, capacity: int = 1):
        """
        Initialize with given starting capacity.

        Args:
            capacity: Initial capacity (default 1)
        """
        self._capacity = max(1, capacity)
        self._length = 0
        self._data = [None] * self._capacity

    def __len__(self) -> int:
        """Return number of elements."""
        return self._length

    def __getitem__(self, index: int):
        """Get element at index - O(1)."""
        if index < 0:
            index = self._length + index
        if not 0 <= index < self._length:
            raise IndexError("Index out of bounds")
        return self._data[index]

    def __setitem__(self, index: int, value):
        """Set element at index - O(1)."""
        if index < 0:
            index = self._length + index
        if not 0 <= index < self._length:
            raise IndexError("Index out of bounds")
        self._data[index] = value

    def append(self, value) -> None:
        """
        Add element to end - Amortized O(1).

        If array is full, resize first (O(n) for that operation).
        """
        if self._length == self._capacity:
            self._resize(2 * self._capacity)  # Double capacity

        self._data[self._length] = value
        self._length += 1

    def pop(self):
        """
        Remove and return last element - O(1).

        Optionally shrink if too much unused capacity.
        """
        if self._length == 0:
            raise IndexError("Pop from empty array")

        self._length -= 1
        value = self._data[self._length]
        self._data[self._length] = None  # Help garbage collection

        # Optional: shrink if using less than 25% capacity
        if self._length < self._capacity // 4 and self._capacity > 1:
            self._resize(self._capacity // 2)

        return value

    def insert(self, index: int, value) -> None:
        """
        Insert element at index - O(n).

        Must shift all elements after index.
        """
        if index < 0:
            index = max(0, self._length + index)
        if index > self._length:
            index = self._length

        if self._length == self._capacity:
            self._resize(2 * self._capacity)

        # Shift elements right
        for i in range(self._length, index, -1):
            self._data[i] = self._data[i - 1]

        self._data[index] = value
        self._length += 1

    def _resize(self, new_capacity: int) -> None:
        """
        Resize internal array - O(n).

        Creates new array and copies all elements.
        """
        new_data = [None] * new_capacity
        for i in range(self._length):
            new_data[i] = self._data[i]
        self._data = new_data
        self._capacity = new_capacity

    def __str__(self) -> str:
        """String representation."""
        elements = [str(self._data[i]) for i in range(self._length)]
        return f"[{', '.join(elements)}]"


# Example usage
def demo():
    arr = DynamicArray()
    for i in range(10):
        arr.append(i)
        print(f"Appended {i}, capacity now: {arr._capacity}")
    # Output shows capacity doubling: 1, 2, 4, 8, 16
```

### Python List Internals

```python
def python_list_demo():
    """Explore Python list behavior."""
    import sys

    # Lists over-allocate to reduce resizing
    arr = []
    capacities = []

    for i in range(50):
        old_size = sys.getsizeof(arr)
        arr.append(i)
        new_size = sys.getsizeof(arr)
        if new_size != old_size:
            capacities.append((len(arr), new_size))

    # Python uses a growth pattern roughly like:
    # 0, 4, 8, 16, 24, 32, 40, 52, 64, ...
    return capacities
```

## Common Patterns

### Pattern 1: Preallocate When Size is Known

**When to use:** You know the final size beforehand

**Approach:**
1. Create array with exact size needed
2. Fill using index assignment instead of append
3. Avoids all resizing overhead

```python
def create_squares(n: int) -> list:
    """Create array of squares - preallocated approach."""
    # Preallocate - no resizing needed
    result = [0] * n
    for i in range(n):
        result[i] = i * i
    return result

# vs append approach (works but slower due to resizing)
def create_squares_append(n: int) -> list:
    result = []
    for i in range(n):
        result.append(i * i)
    return result
```

### Pattern 2: List Comprehension

**When to use:** Building array from transformation or filter

**Approach:**
1. Use list comprehension for concise, fast creation
2. Python optimizes this internally

```python
# List comprehension - internally optimized
squares = [i * i for i in range(1000)]

# Equivalent but slower:
squares = []
for i in range(1000):
    squares.append(i * i)
```

### Pattern 3: Avoid Repeated Concatenation

**When to use:** Building up a large array incrementally

**Approach:**
1. Use append() instead of `+` for single elements
2. Use extend() for adding multiple elements

```python
# Bad: O(n²) due to creating new list each time
def build_bad(n: int) -> list:
    result = []
    for i in range(n):
        result = result + [i]  # Creates new list each time!
    return result

# Good: O(n) amortized
def build_good(n: int) -> list:
    result = []
    for i in range(n):
        result.append(i)
    return result
```

## Interview Tips

### Questions to Ask the Interviewer

- "Should I optimize for time or space?" (Preallocating uses more memory upfront)
- "Is the final size known?" (Determines whether to preallocate)
- "Can I use Python's built-in list?" (Usually yes, but know how it works)

### Common Mistakes to Avoid

- **Using `+` in a loop:** Creates new list each time, O(n²) total
- **Forgetting amortized analysis:** Worst case for append is O(n), but amortized O(1)
- **Not understanding capacity vs length:** They're different concepts
- **Over-optimizing:** Python's list is already highly optimized

### Optimization Opportunities

- **Preallocate when possible:** `[0] * n` is faster than n appends
- **Use list comprehension:** More optimized than explicit loops
- **Consider deque for both ends:** `collections.deque` has O(1) for both ends

### What Interviewers Look For

- Understanding of amortized analysis
- Knowledge of why append is O(1) amortized
- Awareness of memory vs time trade-offs
- Ability to explain growth factor impact

## Corner Cases

- **Empty array:** Valid starting state
- **Single element:** First append may trigger first allocation
- **Exactly at capacity:** Next append triggers resize
- **Large arrays:** Memory overhead becomes significant
- **Many small arrays:** Per-array overhead adds up

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Design Dynamic Array | Medium | [NeetCode](https://neetcode.io/problems/dynamicArray) | Implement from scratch |
| Min Stack | Medium | [LeetCode 155](https://leetcode.com/problems/min-stack) | Dynamic array with extra tracking |
| Implement Queue using Stacks | Easy | [LeetCode 232](https://leetcode.com/problems/implement-queue-using-stacks) | Understand stack operations |
| Implement Stack using Queues | Easy | [LeetCode 225](https://leetcode.com/problems/implement-stack-using-queues) | Understand queue operations |
| Design Circular Queue | Medium | [LeetCode 622](https://leetcode.com/problems/design-circular-queue) | Fixed-size array with wrap-around |

### Recommended Practice Order

1. Start with the NeetCode Dynamic Array design problem
2. Move to Min Stack to combine dynamic array with tracking
3. Practice circular queue to understand fixed-size arrays

## Related Topics

- [Array Basics](./01-array-basics.md) - Fundamental array operations
- [Stacks](../06-stacks/README.md) - Built on dynamic arrays
- [Queues](../07-queues/README.md) - Circular arrays for efficiency
