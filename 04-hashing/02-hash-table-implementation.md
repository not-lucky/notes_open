# Hash Table Implementation

## Overview

A hash table is a data structure that implements an associative array, mapping keys to values using a hash function. It provides O(1) average-case time complexity for insertions, lookups, and deletions, making it one of the most efficient data structures for key-value storage.

Building a hash table from scratch is a classic interview question that tests your understanding of hashing, collision resolution, and dynamic resizing. Understanding the internals helps you reason about when hash tables perform well and when they might degrade to O(n) performance.

Python's built-in `dict` is implemented as a hash table with open addressing. By implementing your own, you'll understand why dictionaries are so fast and what trade-offs are involved in their design.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Insert | O(1) | O(1) | O(n) | O(n) |
| Lookup | O(1) | O(1) | O(n) | O(1) |
| Delete | O(1) | O(1) | O(n) | O(1) |
| Resize | O(n) | O(n) | O(n) | O(n) |

**Analysis:**
- Average O(1) assumes good hash function with few collisions
- Worst O(n) occurs when all keys hash to same bucket (rare)
- Resize is O(n) but amortized O(1) per insert when doubling
- Space is O(n) for n key-value pairs plus bucket array overhead

## Key Concepts

### Buckets and Slots

A hash table consists of an array of "buckets," each storing key-value pairs:

```python
# Conceptual structure
class HashTable:
    def __init__(self, capacity: int = 8):
        # Array of buckets (each bucket can hold entries)
        self.buckets = [None] * capacity
        self.size = 0  # Number of key-value pairs

    def _hash(self, key) -> int:
        """Convert key to bucket index."""
        return hash(key) % len(self.buckets)

# Example: table with capacity 8
# buckets = [None, None, [(k1,v1)], None, [(k2,v2),(k3,v3)], None, None, None]
#                         bucket 2          bucket 4 (has collision)
```

### Load Factor

The load factor measures how full the hash table is:

```python
def load_factor(self) -> float:
    """
    load_factor = size / capacity

    - Too low (< 0.1): wasting memory
    - Good (0.5 - 0.75): balanced performance
    - Too high (> 0.75): many collisions, slow
    """
    return self.size / len(self.buckets)

# When load factor exceeds threshold, resize the table
LOAD_THRESHOLD = 0.75
```

### Dynamic Resizing

When the load factor exceeds a threshold, double the capacity:

```python
def _resize(self):
    """Double capacity and rehash all entries."""
    old_buckets = self.buckets
    new_capacity = len(self.buckets) * 2

    # Create new larger array
    self.buckets = [None] * new_capacity
    self.size = 0

    # Rehash all existing entries
    for bucket in old_buckets:
        if bucket:
            for key, value in bucket:
                self.put(key, value)
```

### Collision Resolution Preview

When two keys hash to the same bucket:

```python
# Method 1: Chaining - store multiple entries in each bucket
buckets[4] = [(key1, val1), (key2, val2)]  # List of pairs

# Method 2: Open Addressing - probe for next empty slot
# buckets[4] = (key1, val1)  # First key here
# buckets[5] = (key2, val2)  # Second key probed here

# We'll implement chaining here; see collision-handling.md for both
```

## Implementation

```python
class HashTable:
    """
    Hash table implementation using separate chaining.

    Provides O(1) average-case operations for insert, lookup, and delete.
    Automatically resizes when load factor exceeds threshold.
    """

    def __init__(self, initial_capacity: int = 8):
        """
        Initialize hash table with given capacity.

        Args:
            initial_capacity: Initial number of buckets (default 8)
        """
        self.buckets = [[] for _ in range(initial_capacity)]
        self.size = 0
        self.LOAD_THRESHOLD = 0.75

    def _hash(self, key) -> int:
        """Compute bucket index for a key."""
        return hash(key) % len(self.buckets)

    def _resize(self):
        """Double capacity and rehash all entries."""
        old_buckets = self.buckets
        new_capacity = len(self.buckets) * 2

        # Create new bucket array
        self.buckets = [[] for _ in range(new_capacity)]
        self.size = 0

        # Rehash all existing entries
        for bucket in old_buckets:
            for key, value in bucket:
                self.put(key, value)

    def put(self, key, value) -> None:
        """
        Insert or update a key-value pair.

        Args:
            key: The key (must be hashable)
            value: The value to store

        Time: O(1) average, O(n) worst case
        """
        # Check if resize needed
        if self.size / len(self.buckets) >= self.LOAD_THRESHOLD:
            self._resize()

        index = self._hash(key)
        bucket = self.buckets[index]

        # Check if key exists and update
        for i, (k, v) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)  # Update existing
                return

        # Key not found, append new entry
        bucket.append((key, value))
        self.size += 1

    def get(self, key, default=None):
        """
        Retrieve value for a key.

        Args:
            key: The key to look up
            default: Value to return if key not found

        Returns:
            Value associated with key, or default if not found

        Time: O(1) average, O(n) worst case
        """
        index = self._hash(key)
        bucket = self.buckets[index]

        for k, v in bucket:
            if k == key:
                return v

        return default

    def remove(self, key) -> bool:
        """
        Remove a key-value pair.

        Args:
            key: The key to remove

        Returns:
            True if key was found and removed, False otherwise

        Time: O(1) average, O(n) worst case
        """
        index = self._hash(key)
        bucket = self.buckets[index]

        for i, (k, v) in enumerate(bucket):
            if k == key:
                bucket.pop(i)
                self.size -= 1
                return True

        return False

    def contains(self, key) -> bool:
        """Check if key exists in the table."""
        return self.get(key, KeyError) is not KeyError

    def keys(self):
        """Return all keys in the table."""
        for bucket in self.buckets:
            for key, _ in bucket:
                yield key

    def values(self):
        """Return all values in the table."""
        for bucket in self.buckets:
            for _, value in bucket:
                yield value

    def items(self):
        """Return all key-value pairs."""
        for bucket in self.buckets:
            for pair in bucket:
                yield pair

    def __len__(self) -> int:
        """Return number of entries."""
        return self.size

    def __contains__(self, key) -> bool:
        """Support 'in' operator."""
        return self.contains(key)

    def __getitem__(self, key):
        """Support bracket notation for get."""
        value = self.get(key, KeyError)
        if value is KeyError:
            raise KeyError(key)
        return value

    def __setitem__(self, key, value):
        """Support bracket notation for set."""
        self.put(key, value)

    def __delitem__(self, key):
        """Support del table[key] syntax."""
        if not self.remove(key):
            raise KeyError(key)

    def __repr__(self) -> str:
        """String representation."""
        items = [f"{k!r}: {v!r}" for k, v in self.items()]
        return "{" + ", ".join(items) + "}"
```

### Usage Example

```python
# Create and use hash table
table = HashTable()

# Insert entries
table["name"] = "Alice"
table["age"] = 30
table.put("city", "NYC")

# Lookup
print(table["name"])       # "Alice"
print(table.get("age"))    # 30
print(table.get("x", -1))  # -1 (default)

# Check existence
print("name" in table)     # True
print("xyz" in table)      # False

# Remove
del table["age"]
print(table.remove("city"))  # True

# Iterate
for key, value in table.items():
    print(f"{key}: {value}")

# Size
print(len(table))  # 1
```

### Minimal Implementation (Interview Version)

```python
class SimpleHashTable:
    """
    Minimal hash table for interviews.
    Shows core concepts without all the extras.
    """

    def __init__(self, size: int = 1000):
        self.size = size
        self.buckets = [[] for _ in range(size)]

    def _hash(self, key: int) -> int:
        return key % self.size

    def put(self, key: int, value: int) -> None:
        idx = self._hash(key)
        for i, (k, v) in enumerate(self.buckets[idx]):
            if k == key:
                self.buckets[idx][i] = (key, value)
                return
        self.buckets[idx].append((key, value))

    def get(self, key: int) -> int:
        idx = self._hash(key)
        for k, v in self.buckets[idx]:
            if k == key:
                return v
        return -1

    def remove(self, key: int) -> None:
        idx = self._hash(key)
        for i, (k, v) in enumerate(self.buckets[idx]):
            if k == key:
                self.buckets[idx].pop(i)
                return
```

## Common Patterns

### Pattern 1: LeetCode Design Problems

**When to use:** Design HashMap, Design HashSet problems

**Approach:**
1. Choose appropriate initial capacity (prime often good)
2. Implement separate chaining (simpler to code)
3. Handle put, get, remove operations
4. Consider edge cases (update vs insert)

```python
class MyHashMap:
    """LeetCode 706: Design HashMap."""

    def __init__(self):
        self.size = 1000
        self.buckets = [[] for _ in range(self.size)]

    def put(self, key: int, value: int) -> None:
        idx = key % self.size
        for i, (k, v) in enumerate(self.buckets[idx]):
            if k == key:
                self.buckets[idx][i] = (key, value)
                return
        self.buckets[idx].append((key, value))

    def get(self, key: int) -> int:
        idx = key % self.size
        for k, v in self.buckets[idx]:
            if k == key:
                return v
        return -1

    def remove(self, key: int) -> None:
        idx = key % self.size
        for i, (k, v) in enumerate(self.buckets[idx]):
            if k == key:
                self.buckets[idx].pop(i)
                return
```

### Pattern 2: Hash Set Implementation

**When to use:** Design HashSet problems, membership tracking

**Approach:**
1. Similar to HashMap but only store keys
2. Use list of keys in each bucket
3. Check membership before adding

```python
class MyHashSet:
    """LeetCode 705: Design HashSet."""

    def __init__(self):
        self.size = 1000
        self.buckets = [[] for _ in range(self.size)]

    def add(self, key: int) -> None:
        idx = key % self.size
        if key not in self.buckets[idx]:
            self.buckets[idx].append(key)

    def remove(self, key: int) -> None:
        idx = key % self.size
        if key in self.buckets[idx]:
            self.buckets[idx].remove(key)

    def contains(self, key: int) -> bool:
        idx = key % self.size
        return key in self.buckets[idx]
```

### Pattern 3: Resizing Hash Table

**When to use:** When supporting arbitrary number of insertions

**Approach:**
1. Track load factor after each insert
2. Double capacity when threshold exceeded
3. Rehash all entries to new buckets

```python
def demonstrate_resize():
    table = HashTable(initial_capacity=4)

    # Insert entries
    for i in range(10):
        table[f"key{i}"] = i
        print(f"Size: {len(table)}, Capacity: {len(table.buckets)}, "
              f"Load: {len(table)/len(table.buckets):.2f}")

    # Output shows capacity doubling:
    # Size: 1, Capacity: 4, Load: 0.25
    # Size: 2, Capacity: 4, Load: 0.50
    # Size: 3, Capacity: 4, Load: 0.75
    # Size: 4, Capacity: 8, Load: 0.50  <- Resized!
    # ...
```

## Interview Tips

### Questions to Ask the Interviewer

- "What are the expected key and value types?"
- "Do we need to support generic types or just integers?"
- "Should I implement resizing or use fixed capacity?"
- "Is there a constraint on memory usage?"

### Common Mistakes to Avoid

- **Forgetting to update existing keys:** Check if key exists before appending
- **Not handling collisions:** Multiple keys can hash to same bucket
- **Resize issues:** Forgetting to rehash all entries with new capacity
- **Off-by-one in modulo:** Ensure index is always in range

### Optimization Opportunities

- Use prime table sizes for better distribution
- Implement shrinking when load factor drops
- Use power-of-2 sizes with bitmask (faster than modulo)
- Consider linked list vs array for buckets

### What Interviewers Look For

- Understanding of hash table fundamentals
- Clean implementation of put, get, remove
- Proper collision handling
- Discussion of resizing strategy

## Corner Cases

- **Empty table:** Get should return default/None
- **Key update:** Put with existing key should update value
- **Remove non-existent:** Should handle gracefully
- **All keys same hash:** Table degrades to O(n) - discuss this
- **Resize during iteration:** Avoid modifying while iterating
- **None as key:** Some implementations allow, some don't

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Design HashSet | Easy | [LeetCode 705](https://leetcode.com/problems/design-hashset) | Basic set implementation |
| Design HashMap | Easy | [LeetCode 706](https://leetcode.com/problems/design-hashmap) | Basic map implementation |
| LRU Cache | Medium | [LeetCode 146](https://leetcode.com/problems/lru-cache) | Hash table + linked list |
| Insert Delete GetRandom O(1) | Medium | [LeetCode 380](https://leetcode.com/problems/insert-delete-getrandom-o1) | Hash table + array |

### Recommended Practice Order

1. Start with Design HashSet - simplest version
2. Move to Design HashMap - add key-value pairs
3. Try LRU Cache - combine with doubly linked list

## Related Topics

- [Hash Function Basics](./01-hash-function-basics.md) - Understanding hash functions
- [Collision Handling](./03-collision-handling.md) - Different collision strategies
- [Hash Map Usage](./04-hash-map-usage.md) - Python dict patterns
