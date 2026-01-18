# Hash Set Usage

## Overview

A hash set is a collection that stores unique elements with O(1) average-case lookup, insertion, and deletion. Python's `set` is implemented as a hash table without values, making it perfect for membership testing, deduplication, and mathematical set operations.

Sets are essential for interviews because they often transform O(n²) brute force solutions into O(n) solutions. When you see problems involving duplicates, membership checking, or finding intersections/differences, think sets first.

Python sets support mathematical operations like union, intersection, and difference with clean syntax. Understanding these operations and when to use them is crucial for writing elegant solutions to many interview problems.

## Time and Space Complexity

| Operation | Average | Worst | Space |
|-----------|---------|-------|-------|
| `add(x)` | O(1) | O(n) | O(1) |
| `x in s` | O(1) | O(n) | O(1) |
| `remove(x)` | O(1) | O(n) | O(1) |
| `discard(x)` | O(1) | O(n) | O(1) |
| `len(s)` | O(1) | O(1) | O(1) |
| `s \| t` (union) | O(len(s)+len(t)) | O(n²) | O(len(s)+len(t)) |
| `s & t` (intersection) | O(min(len(s),len(t))) | O(n²) | O(min) |
| `s - t` (difference) | O(len(s)) | O(n²) | O(len(s)) |

**Analysis:**
- Average O(1) assumes good hash distribution
- Worst case O(n) is rare; requires hash collisions
- Set operations depend on sizes of both sets
- Space is O(n) for n elements

## Key Concepts

### Basic Operations

```python
# Creation
s = set()                    # Empty set (NOT {} which is empty dict)
s = {1, 2, 3}               # Set literal
s = set([1, 2, 2, 3])       # From iterable (deduplicates)
s = set("hello")            # {'h', 'e', 'l', 'o'} - unique chars
s = {x for x in range(5)}   # Set comprehension

# Adding elements
s.add(4)                    # Add single element
s.update([5, 6, 7])         # Add multiple elements
s |= {8, 9}                 # Union update

# Removing elements
s.remove(4)                 # Remove, raises KeyError if missing
s.discard(4)                # Remove, no error if missing
elem = s.pop()              # Remove and return arbitrary element
s.clear()                   # Remove all elements

# Membership
3 in s                      # O(1) membership test
3 not in s                  # O(1) negation

# Size
len(s)                      # Number of elements
bool(s)                     # False if empty
```

### Set Operations (Mathematical)

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

# Union - all elements from both sets
union = a | b           # {1, 2, 3, 4, 5, 6}
union = a.union(b)      # Same result

# Intersection - elements in both sets
inter = a & b           # {3, 4}
inter = a.intersection(b)

# Difference - elements in a but not in b
diff = a - b            # {1, 2}
diff = a.difference(b)

# Symmetric difference - elements in either but not both
sym_diff = a ^ b        # {1, 2, 5, 6}
sym_diff = a.symmetric_difference(b)

# In-place versions (modify the set)
a |= b                  # a = a | b
a &= b                  # a = a & b
a -= b                  # a = a - b
a ^= b                  # a = a ^ b

# Subset and superset
{1, 2} <= {1, 2, 3}    # True - subset
{1, 2} < {1, 2, 3}     # True - proper subset
{1, 2, 3} >= {1, 2}    # True - superset
{1, 2, 3}.issuperset({1, 2})  # True

# Disjoint - no common elements
{1, 2}.isdisjoint({3, 4})  # True
```

### Frozenset (Immutable Set)

```python
# Frozenset is immutable - can be used as dict key or set element
fs = frozenset([1, 2, 3])

# Use cases
# 1. As dictionary key
graph = {
    frozenset({1, 2}): "edge1",
    frozenset({2, 3}): "edge2"
}

# 2. As set element (set of sets)
power_set = {frozenset(), frozenset({1}), frozenset({2}), frozenset({1, 2})}

# 3. Thread-safe sharing
shared_config = frozenset(["read", "write"])

# Frozenset supports all set operations except modifications
fs | {4, 5}        # Returns new frozenset
fs & {1, 2}        # Returns new frozenset
# fs.add(4)        # AttributeError - can't modify
```

### Set Comprehensions

```python
# Basic comprehension
squares = {x**2 for x in range(5)}  # {0, 1, 4, 9, 16}

# With condition
even_squares = {x**2 for x in range(10) if x % 2 == 0}
# {0, 4, 16, 36, 64}

# From string
vowels_in = {c for c in "hello world" if c in "aeiou"}
# {'e', 'o'}

# Nested comprehension
pairs = {(i, j) for i in range(3) for j in range(3) if i != j}
# {(0, 1), (0, 2), (1, 0), (1, 2), (2, 0), (2, 1)}
```

## Implementation

```python
def demonstrate_set_patterns():
    """Common set patterns for interviews."""

    # Pattern 1: Deduplication
    def remove_duplicates(nums: list) -> list:
        """Remove duplicates while preserving order."""
        seen = set()
        result = []
        for num in nums:
            if num not in seen:
                seen.add(num)
                result.append(num)
        return result

    # Pattern 2: Find duplicates
    def find_duplicates(nums: list) -> list:
        """Find all elements that appear more than once."""
        seen = set()
        duplicates = set()
        for num in nums:
            if num in seen:
                duplicates.add(num)
            seen.add(num)
        return list(duplicates)

    # Pattern 3: Intersection of multiple lists
    def common_elements(lists: list) -> list:
        """Find elements common to all lists."""
        if not lists:
            return []
        result = set(lists[0])
        for lst in lists[1:]:
            result &= set(lst)
        return list(result)

    # Pattern 4: Check for cycle
    def has_cycle_floyd(head) -> bool:
        """Detect cycle using Floyd's algorithm (not sets)."""
        slow = fast = head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow == fast:
                return True
        return False

    def has_cycle_set(head) -> bool:
        """Detect cycle using set (simpler but O(n) space)."""
        seen = set()
        while head:
            if id(head) in seen:
                return True
            seen.add(id(head))
            head = head.next
        return False


def set_vs_list_comparison():
    """When to use set vs list for membership."""

    # List - O(n) membership test
    allowed_list = [1, 2, 3, 4, 5]
    5 in allowed_list  # O(n) - scans list

    # Set - O(1) membership test
    allowed_set = {1, 2, 3, 4, 5}
    5 in allowed_set  # O(1) - hash lookup

    # Rule of thumb:
    # - Multiple membership tests: convert to set
    # - Single check: list is fine
    # - Need order/indices: use list
    # - Need uniqueness: use set

    # Example: Check if any word is in banned list
    def count_unbanned(words: list, banned: list) -> int:
        # Convert banned to set for O(1) lookup
        banned_set = set(banned)
        return sum(1 for w in words if w not in banned_set)


def interview_set_techniques():
    """Advanced set techniques for interviews."""

    # Finding missing element
    def find_missing(nums: list) -> int:
        """Find missing number in 1..n."""
        n = len(nums)
        expected = set(range(1, n + 2))  # n+1 numbers
        return (expected - set(nums)).pop()

    # Two-set difference
    def find_difference(nums1: list, nums2: list) -> list:
        """Find elements unique to each list."""
        set1, set2 = set(nums1), set(nums2)
        return [list(set1 - set2), list(set2 - set1)]

    # Longest consecutive sequence
    def longest_consecutive(nums: list) -> int:
        """Find length of longest consecutive sequence."""
        if not nums:
            return 0

        num_set = set(nums)
        max_length = 0

        for num in num_set:
            # Only start counting from sequence beginning
            if num - 1 not in num_set:
                current = num
                length = 1
                while current + 1 in num_set:
                    current += 1
                    length += 1
                max_length = max(max_length, length)

        return max_length
```

## Common Patterns

### Pattern 1: O(1) Membership Check

**When to use:** Checking if element exists in collection multiple times

**Approach:**
1. Convert list/array to set once: O(n)
2. Check membership as many times as needed: O(1) each

```python
def contains_nearby_duplicate(nums: list, k: int) -> bool:
    """Check if duplicate exists within k indices."""
    # Use set as sliding window
    window = set()
    for i, num in enumerate(nums):
        if num in window:
            return True
        window.add(num)
        if len(window) > k:
            window.remove(nums[i - k])
    return False
```

### Pattern 2: Set for Deduplication

**When to use:** Removing duplicates, finding unique elements

**Approach:**
1. Add elements to set (automatically deduplicates)
2. Convert back to list if needed

```python
def intersection(nums1: list, nums2: list) -> list:
    """Find intersection of two arrays (unique elements)."""
    return list(set(nums1) & set(nums2))

def unique_morse_representations(words: list) -> int:
    """Count unique Morse code representations."""
    morse = [".-","-...","-.-.","-..",".","..-.","--.","....",
             "..",".---","-.-",".-..","--","-.","---",".--.",
             "--.-",".-.","...","-","..-","...-",".--","-..-",
             "-.--","--.."]

    transformations = set()
    for word in words:
        code = "".join(morse[ord(c) - ord('a')] for c in word)
        transformations.add(code)

    return len(transformations)
```

### Pattern 3: Set Operations for Array Problems

**When to use:** Finding common elements, differences, or combinations

**Approach:**
1. Convert arrays to sets
2. Use set operators (|, &, -, ^)
3. Convert result back if needed

```python
def find_common_characters(words: list) -> list:
    """Find characters common to all strings."""
    if not words:
        return []

    # Start with characters from first word
    common = set(words[0])

    # Intersect with each subsequent word
    for word in words[1:]:
        common &= set(word)

    return list(common)
```

## Interview Tips

### Questions to Ask the Interviewer

- "Should the result contain unique elements?"
- "Does order matter in the output?"
- "Can I use extra space for a set?"
- "Are the elements hashable?"

### Common Mistakes to Avoid

- **Creating empty set with {}:** Use `set()` not `{}`
- **Modifying set while iterating:** Copy first with `set(s)`
- **Expecting order:** Sets are unordered (use list if order matters)
- **Unhashable elements:** Lists/dicts can't be in sets; use frozenset/tuple

### Optimization Opportunities

- Convert list to set when doing multiple lookups
- Use set intersection instead of nested loops
- Use set difference for "not in" operations
- Pre-compute sets when comparing multiple times

### What Interviewers Look For

- Recognizing when set operations simplify the problem
- Using set for O(1) lookup instead of O(n) list search
- Clean code using set operators
- Understanding time/space trade-offs

## Corner Cases

- **Empty set:** Handle with `if not s:` check
- **Single element:** Set works normally
- **All duplicates:** Set reduces to single element
- **Unhashable types:** Lists can't be set elements; use tuples
- **None as element:** Valid in Python sets
- **Order sensitivity:** Sets are unordered; use list if order matters

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Contains Duplicate | Easy | [LeetCode 217](https://leetcode.com/problems/contains-duplicate) | Basic set membership |
| Intersection of Two Arrays | Easy | [LeetCode 349](https://leetcode.com/problems/intersection-of-two-arrays) | Set intersection |
| Happy Number | Easy | [LeetCode 202](https://leetcode.com/problems/happy-number) | Cycle detection with set |
| Longest Consecutive Sequence | Medium | [LeetCode 128](https://leetcode.com/problems/longest-consecutive-sequence) | O(n) with set |
| Set Mismatch | Easy | [LeetCode 645](https://leetcode.com/problems/set-mismatch) | Set difference |

### Recommended Practice Order

1. Start with Contains Duplicate - basic set usage
2. Move to Intersection of Two Arrays - set operations
3. Try Longest Consecutive Sequence - advanced set technique

## Related Topics

- [Hash Map Usage](./04-hash-map-usage.md) - Related dict operations
- [Hash Function Basics](./01-hash-function-basics.md) - How sets work internally
- [Two Sum Patterns](./07-two-sum-patterns.md) - Complement lookups
- [Arrays](../02-arrays/README.md) - When to use list vs set
