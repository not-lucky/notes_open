# Hash Function Basics

## Overview

A hash function is a function that takes an input (or "key") and returns a fixed-size value called a hash code or hash value. Hash functions are the foundation of hash tables, enabling O(1) average-case operations by converting keys into array indices.

Understanding hash functions is critical for interviews because they underlie Python dictionaries and sets. When an interviewer asks "how would you speed this up?", the answer often involves hashing. Knowing what makes a good hash function helps you understand why certain operations are fast and when performance might degrade.

A good hash function has three key properties: it's deterministic (same input always produces same output), it distributes values uniformly across the output range, and it's fast to compute. These properties ensure efficient hash table operations.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Compute hash | O(k) | O(k) | O(k) | O(1) |
| String hash | O(n) | O(n) | O(n) | O(1) |
| Integer hash | O(1) | O(1) | O(1) | O(1) |

**Analysis:**
- Hash computation is O(k) where k is the size of the key
- String hashing requires examining all characters: O(n) for length n
- Integer hashing is O(1) as it's typically just modular arithmetic
- Space is O(1) as we only produce a single hash value

## Key Concepts

### What Makes a Good Hash Function

A good hash function should:

```python
# 1. Deterministic - same input always gives same output
def simple_hash(key: str) -> int:
    """Same key always produces same hash."""
    return sum(ord(c) for c in key) % 1000

# Verify determinism
assert simple_hash("hello") == simple_hash("hello")  # Always true

# 2. Uniform distribution - spreads values evenly
# Bad: hash("a") = 97, hash("b") = 98  (clustered)
# Good: hash("a") = 342, hash("b") = 891  (spread out)

# 3. Fast to compute - O(1) or O(k) for key size k
# Avoid expensive operations like sorting or nested loops
```

### Hash Collisions

Collisions occur when different keys produce the same hash value:

```python
def demo_collision():
    """Demonstrate hash collision."""
    # These produce the same hash with our simple function
    hash1 = sum(ord(c) for c in "ab") % 10  # 97 + 98 = 195 % 10 = 5
    hash2 = sum(ord(c) for c in "ba") % 10  # 98 + 97 = 195 % 10 = 5

    print(f"'ab' -> {hash1}")  # 5
    print(f"'ba' -> {hash2}")  # 5 (collision!)

    # Collisions are inevitable due to pigeonhole principle:
    # If we have more possible keys than hash values,
    # at least two keys must share a hash value

# Python's built-in hash handles this better
print(hash("ab"))  # Different from hash("ba")
```

### Python's Built-in hash()

Python provides a built-in hash function with important properties:

```python
# Basic usage
print(hash("hello"))      # Consistent within a session
print(hash(42))           # Integers hash to themselves (mostly)
print(hash((1, 2, 3)))    # Tuples are hashable

# NOT hashable (mutable types)
# hash([1, 2, 3])         # TypeError: unhashable type: 'list'
# hash({1, 2, 3})         # TypeError: unhashable type: 'set'
# hash({"a": 1})          # TypeError: unhashable type: 'dict'

# Hash randomization (Python 3.3+)
# hash("hello") returns different values across Python sessions
# This prevents hash collision attacks but means:
# - Don't persist hash values
# - Don't rely on hash ordering

# Custom objects
class Point:
    def __init__(self, x: int, y: int):
        self.x = x
        self.y = y

    def __hash__(self):
        return hash((self.x, self.y))

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

p1 = Point(1, 2)
p2 = Point(1, 2)
print(hash(p1) == hash(p2))  # True (same coordinates)
```

### Modular Arithmetic in Hashing

Hash values are typically reduced to fit in an array:

```python
def hash_to_index(key: str, table_size: int) -> int:
    """Convert a key to a valid array index."""
    # Get Python's hash (can be negative)
    h = hash(key)

    # Use modulo to fit in table
    # abs() handles negative hash values
    return abs(h) % table_size

# Example
table_size = 10
print(hash_to_index("apple", table_size))   # 0-9
print(hash_to_index("banana", table_size))  # 0-9

# Why prime table sizes are often better:
# Prime numbers reduce collision patterns
# e.g., if keys follow a pattern, primes break it up
```

## Implementation

```python
def polynomial_hash(s: str, base: int = 31, mod: int = 10**9 + 7) -> int:
    """
    Compute polynomial rolling hash for a string.

    Uses formula: hash = s[0]*base^(n-1) + s[1]*base^(n-2) + ... + s[n-1]*base^0

    Args:
        s: Input string to hash
        base: Base for polynomial (31 is common for lowercase letters)
        mod: Modulus to prevent integer overflow

    Returns:
        Hash value as integer

    Example:
        >>> polynomial_hash("abc")
        30817  # (97*31^2 + 98*31 + 99) % (10^9 + 7)
    """
    if not s:
        return 0

    hash_value = 0
    for char in s:
        # Multiply current hash by base and add new character
        hash_value = (hash_value * base + ord(char)) % mod

    return hash_value


def djb2_hash(s: str) -> int:
    """
    DJB2 hash function by Dan Bernstein.

    Simple and effective hash function for strings.
    Uses magic number 5381 and multiplier 33.

    Args:
        s: Input string to hash

    Returns:
        32-bit hash value

    Example:
        >>> djb2_hash("hello")
        261238937
    """
    hash_value = 5381
    for char in s:
        # hash * 33 + c  (33 = 32 + 1 = 2^5 + 1)
        hash_value = ((hash_value << 5) + hash_value) + ord(char)
        hash_value &= 0xFFFFFFFF  # Keep it 32-bit

    return hash_value


def fnv1a_hash(s: str) -> int:
    """
    FNV-1a hash function.

    Fast and has good distribution properties.
    Used in many real-world applications.

    Args:
        s: Input string to hash

    Returns:
        32-bit hash value
    """
    # FNV-1a parameters for 32-bit
    FNV_PRIME = 0x01000193
    FNV_OFFSET = 0x811c9dc5

    hash_value = FNV_OFFSET
    for char in s:
        hash_value ^= ord(char)
        hash_value = (hash_value * FNV_PRIME) & 0xFFFFFFFF

    return hash_value
```

### Integer Hashing

```python
def hash_integer(key: int, table_size: int) -> int:
    """
    Hash an integer to a table index.

    For simple cases, modulo is sufficient.
    For better distribution, multiply by a prime first.
    """
    # Simple modulo
    # return key % table_size

    # Better distribution using multiplication
    # Golden ratio constant: (sqrt(5) - 1) / 2 ≈ 0.618
    GOLDEN_RATIO = 0x9e3779b9  # 2^32 * 0.618...

    # Multiply and take high bits
    return ((key * GOLDEN_RATIO) & 0xFFFFFFFF) % table_size


def hash_pair(a: int, b: int) -> int:
    """
    Hash a pair of integers.

    Useful for 2D coordinates, edges in graphs, etc.
    """
    # Cantor pairing function
    return (a + b) * (a + b + 1) // 2 + b

    # Alternative: combine with XOR and shifting
    # return a ^ (b + 0x9e3779b9 + (a << 6) + (a >> 2))
```

## Common Patterns

### Pattern 1: Custom Object Hashing

**When to use:** When you need objects as dictionary keys or set elements

**Approach:**
1. Implement `__hash__` method
2. Implement `__eq__` method (required when overriding `__hash__`)
3. Hash immutable attributes only

```python
class Edge:
    """Hashable edge for graph algorithms."""

    def __init__(self, u: int, v: int, weight: int = 1):
        self.u = u
        self.v = v
        self.weight = weight

    def __hash__(self):
        # Hash the immutable identity (not weight)
        return hash((self.u, self.v))

    def __eq__(self, other):
        return self.u == other.u and self.v == other.v

# Now can use in sets and as dict keys
edges = {Edge(1, 2), Edge(2, 3), Edge(1, 2)}  # Only 2 edges (deduped)
```

### Pattern 2: Rolling Hash

**When to use:** Substring matching, finding repeated patterns

**Approach:**
1. Compute initial window hash
2. Slide window by removing old char and adding new
3. Compare hashes for potential matches

```python
def rolling_hash_search(text: str, pattern: str) -> list:
    """Find all occurrences of pattern in text using rolling hash."""
    if len(pattern) > len(text):
        return []

    base, mod = 31, 10**9 + 7
    n, m = len(text), len(pattern)

    # Compute base^(m-1) for removing leftmost character
    base_power = pow(base, m - 1, mod)

    # Compute pattern hash
    pattern_hash = 0
    for c in pattern:
        pattern_hash = (pattern_hash * base + ord(c)) % mod

    # Compute initial window hash
    window_hash = 0
    for i in range(m):
        window_hash = (window_hash * base + ord(text[i])) % mod

    results = []
    for i in range(n - m + 1):
        if window_hash == pattern_hash:
            # Verify match (hash collision possible)
            if text[i:i+m] == pattern:
                results.append(i)

        # Roll the window (if not at end)
        if i + m < n:
            # Remove leftmost, add rightmost
            window_hash = (window_hash - ord(text[i]) * base_power) % mod
            window_hash = (window_hash * base + ord(text[i + m])) % mod

    return results
```

### Pattern 3: Tuple Keys for Compound Data

**When to use:** When key consists of multiple values

**Approach:**
1. Create tuple from components
2. Use tuple as dictionary key
3. Python handles hashing automatically

```python
def group_by_coordinates():
    """Example: grouping points by their quadrant."""
    points = [(1, 2), (-1, 3), (4, -1), (-2, -3), (3, 1)]

    quadrants = {}
    for x, y in points:
        # Quadrant key based on signs
        key = (x >= 0, y >= 0)  # (True, True) = Q1, etc.
        if key not in quadrants:
            quadrants[key] = []
        quadrants[key].append((x, y))

    return quadrants
```

## Interview Tips

### Questions to Ask the Interviewer

- "What types of keys will we be hashing?" (strings, integers, objects)
- "Do we need to handle custom objects as keys?"
- "Is hash collision a concern for this problem's scale?"
- "Should the hash be consistent across runs?" (usually no)

### Common Mistakes to Avoid

- **Hashing mutable objects:** Lists and dicts aren't hashable in Python
- **Forgetting __eq__:** Must implement when overriding __hash__
- **Persisting hash values:** Python randomizes hashes across sessions
- **Poor hash distribution:** Using simple sums leads to collisions

### Optimization Opportunities

- Use polynomial hash with prime base for strings
- Cache hash values for immutable objects
- Choose prime table sizes for better distribution
- Consider hash(frozenset(...)) for set-like keys

### What Interviewers Look For

- Understanding of why hash functions need uniform distribution
- Knowledge of collision inevitability (pigeonhole principle)
- Awareness of Python's hashable vs unhashable types
- Ability to implement custom __hash__ correctly

## Corner Cases

- **Empty string:** Should return consistent value (often 0)
- **Single character:** Must still hash correctly
- **Very long strings:** Consider time complexity
- **Negative integers:** Python handles these, but custom functions may not
- **Hash collisions:** Always verify matches, never assume hash equality means key equality
- **Mutable objects:** Cannot be hashed; use immutable equivalents

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Design HashSet | Easy | [LeetCode 705](https://leetcode.com/problems/design-hashset) | Implement hash function |
| Design HashMap | Easy | [LeetCode 706](https://leetcode.com/problems/design-hashmap) | Handle collisions |
| Repeated DNA Sequences | Medium | [LeetCode 187](https://leetcode.com/problems/repeated-dna-sequences) | Rolling hash application |
| Longest Duplicate Substring | Hard | [LeetCode 1044](https://leetcode.com/problems/longest-duplicate-substring) | Binary search + rolling hash |

### Recommended Practice Order

1. Start with Design HashSet - implement basic hashing
2. Move to Design HashMap - add key-value storage
3. Try Repeated DNA Sequences - apply rolling hash

## Related Topics

- [Hash Table Implementation](./02-hash-table-implementation.md) - Building complete hash tables
- [Collision Handling](./03-collision-handling.md) - Resolving hash collisions
- [String Hashing](../03-strings/06-string-hashing.md) - String-specific hashing techniques
