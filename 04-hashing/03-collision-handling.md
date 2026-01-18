# Collision Handling

## Overview

Collision handling is how hash tables deal with the situation when two different keys hash to the same index. Since there are more possible keys than slots in any practical hash table, collisions are inevitable (pigeonhole principle). The method of handling collisions directly impacts the hash table's performance.

Understanding collision resolution is essential for interviews because it explains why hash tables can degrade from O(1) to O(n) in worst cases. When discussing hash table trade-offs, you need to articulate the differences between chaining and open addressing, and when each approach is preferred.

The two main strategies are separate chaining (each bucket contains a list) and open addressing (probe for another slot). Python's dict uses open addressing with a sophisticated probing scheme, while Java's HashMap uses chaining with tree conversion for long chains.

## Time and Space Complexity

| Strategy | Insert (Avg) | Lookup (Avg) | Delete (Avg) | Space |
|----------|--------------|--------------|--------------|-------|
| Chaining | O(1) | O(1 + α) | O(1 + α) | O(n + m) |
| Open Addressing | O(1/(1-α)) | O(1/(1-α)) | O(1/(1-α))* | O(m) |

**Analysis:**
- α (alpha) = load factor = n/m where n = items, m = table size
- Chaining: O(1 + α) because we may search through chain of length α
- Open addressing: Performance degrades as α approaches 1
- Delete in open addressing is tricky (need tombstones)
- Space: Chaining needs extra pointer/list storage; open addressing is denser

## Key Concepts

### Separate Chaining

Each bucket contains a linked list (or dynamic array) of entries:

```python
class ChainedHashTable:
    """Hash table using separate chaining."""

    def __init__(self, capacity: int = 8):
        # Each bucket is a list that can hold multiple entries
        self.buckets = [[] for _ in range(capacity)]
        self.size = 0

    def _hash(self, key) -> int:
        return hash(key) % len(self.buckets)

    def put(self, key, value):
        index = self._hash(key)
        bucket = self.buckets[index]

        # Search chain for existing key
        for i, (k, v) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)  # Update
                return

        # Append to chain
        bucket.append((key, value))
        self.size += 1

    def get(self, key):
        index = self._hash(key)
        bucket = self.buckets[index]

        # Search chain
        for k, v in bucket:
            if k == key:
                return v
        return None

    def remove(self, key) -> bool:
        index = self._hash(key)
        bucket = self.buckets[index]

        for i, (k, v) in enumerate(bucket):
            if k == key:
                bucket.pop(i)
                self.size -= 1
                return True
        return False
```

**Advantages of Chaining:**
- Simple to implement
- Never truly "full" - can always add more
- Delete is straightforward
- Less sensitive to hash function quality

**Disadvantages:**
- Extra memory for pointers/lists
- Poor cache locality (follow pointers)
- Can degrade if chains get long

### Open Addressing

All entries stored directly in the bucket array; collisions resolved by probing:

```python
class OpenAddressedHashTable:
    """Hash table using open addressing (linear probing)."""

    EMPTY = None
    DELETED = object()  # Tombstone marker

    def __init__(self, capacity: int = 8):
        self.keys = [self.EMPTY] * capacity
        self.values = [self.EMPTY] * capacity
        self.size = 0

    def _hash(self, key) -> int:
        return hash(key) % len(self.keys)

    def _probe(self, key):
        """Generate probe sequence for a key."""
        index = self._hash(key)
        for i in range(len(self.keys)):
            yield (index + i) % len(self.keys)

    def put(self, key, value):
        if self.size >= len(self.keys) * 0.7:
            self._resize()

        for index in self._probe(key):
            if self.keys[index] is self.EMPTY or self.keys[index] is self.DELETED:
                # Found empty or deleted slot
                self.keys[index] = key
                self.values[index] = value
                self.size += 1
                return
            elif self.keys[index] == key:
                # Update existing
                self.values[index] = value
                return

    def get(self, key):
        for index in self._probe(key):
            if self.keys[index] is self.EMPTY:
                return None  # Key not found
            elif self.keys[index] == key:
                return self.values[index]
            # Skip DELETED slots and continue probing
        return None

    def remove(self, key) -> bool:
        for index in self._probe(key):
            if self.keys[index] is self.EMPTY:
                return False  # Key not found
            elif self.keys[index] == key:
                # Mark as deleted (tombstone)
                self.keys[index] = self.DELETED
                self.values[index] = self.EMPTY
                self.size -= 1
                return True
        return False

    def _resize(self):
        old_keys = self.keys
        old_values = self.values
        new_capacity = len(self.keys) * 2

        self.keys = [self.EMPTY] * new_capacity
        self.values = [self.EMPTY] * new_capacity
        self.size = 0

        for i, key in enumerate(old_keys):
            if key is not self.EMPTY and key is not self.DELETED:
                self.put(key, old_values[i])
```

### Probing Strategies

Different ways to find the next slot when collision occurs:

```python
class ProbingStrategies:
    """Demonstration of different probing strategies."""

    def __init__(self, capacity: int):
        self.capacity = capacity

    def linear_probe(self, key, attempt: int) -> int:
        """
        Linear probing: check next slot sequentially.
        probe(h, i) = (h + i) % m

        Problem: Primary clustering - long runs of occupied slots
        """
        h = hash(key) % self.capacity
        return (h + attempt) % self.capacity

    def quadratic_probe(self, key, attempt: int) -> int:
        """
        Quadratic probing: jump by increasing squares.
        probe(h, i) = (h + c1*i + c2*i^2) % m

        Reduces primary clustering but can have secondary clustering.
        May not visit all slots (table size should be prime).
        """
        h = hash(key) % self.capacity
        c1, c2 = 1, 1  # Common choice
        return (h + c1 * attempt + c2 * attempt * attempt) % self.capacity

    def double_hash_probe(self, key, attempt: int) -> int:
        """
        Double hashing: use second hash function for step size.
        probe(h, i) = (h1(key) + i * h2(key)) % m

        Best distribution, avoids clustering.
        h2 must never return 0 and should be coprime with m.
        """
        h1 = hash(key) % self.capacity
        # Second hash function
        h2 = 7 - (hash(key) % 7)  # Never zero, 7 is prime
        return (h1 + attempt * h2) % self.capacity
```

### Tombstones and Lazy Deletion

Open addressing requires special handling for deletion:

```python
def explain_tombstones():
    """
    Why we need tombstones in open addressing:

    Insert A at index 5
    Insert B at index 5 -> collision -> probes to index 6
    Delete A at index 5

    Without tombstone:
    - Index 5 becomes EMPTY
    - Search for B starts at index 5, sees EMPTY, returns "not found"
    - But B is at index 6!

    With tombstone:
    - Index 5 becomes DELETED (tombstone)
    - Search for B starts at index 5, sees DELETED, continues probing
    - Finds B at index 6
    """
    EMPTY = None
    DELETED = "TOMBSTONE"

    table = ["A", "B", EMPTY, EMPTY]  # A at 0, B probed to 1

    # Delete A - mark with tombstone
    table[0] = DELETED  # ["TOMBSTONE", "B", None, None]

    # Now searching for B still works
    # Start at hash(B) % 4 = 0, see DELETED, continue
    # Check index 1, find B!
```

## Implementation

```python
class RobinHoodHashTable:
    """
    Robin Hood hashing - a variant of open addressing.

    Key insight: When inserting, if current key has traveled
    further than the occupant, swap them. This equalizes
    probe distances and improves worst-case performance.
    """

    EMPTY = None

    def __init__(self, capacity: int = 8):
        self.keys = [self.EMPTY] * capacity
        self.values = [self.EMPTY] * capacity
        self.size = 0

    def _hash(self, key) -> int:
        return hash(key) % len(self.keys)

    def _probe_distance(self, index: int, key) -> int:
        """How far key is from its ideal position."""
        ideal = self._hash(key)
        return (index - ideal + len(self.keys)) % len(self.keys)

    def put(self, key, value):
        if self.size >= len(self.keys) * 0.7:
            self._resize()

        index = self._hash(key)
        distance = 0

        while True:
            if self.keys[index] is self.EMPTY:
                self.keys[index] = key
                self.values[index] = value
                self.size += 1
                return

            if self.keys[index] == key:
                self.values[index] = value
                return

            # Robin Hood: if we've traveled further, swap
            existing_distance = self._probe_distance(index, self.keys[index])
            if distance > existing_distance:
                # Steal from the rich (shorter distance)
                key, self.keys[index] = self.keys[index], key
                value, self.values[index] = self.values[index], value
                distance = existing_distance

            index = (index + 1) % len(self.keys)
            distance += 1

    def get(self, key):
        index = self._hash(key)
        distance = 0

        while True:
            if self.keys[index] is self.EMPTY:
                return None

            if self.keys[index] == key:
                return self.values[index]

            # Optimization: if current occupant traveled less than us,
            # our key would have displaced it - so key doesn't exist
            if distance > self._probe_distance(index, self.keys[index]):
                return None

            index = (index + 1) % len(self.keys)
            distance += 1

    def _resize(self):
        old_keys = self.keys
        old_values = self.values
        new_capacity = len(self.keys) * 2

        self.keys = [self.EMPTY] * new_capacity
        self.values = [self.EMPTY] * new_capacity
        self.size = 0

        for i, key in enumerate(old_keys):
            if key is not self.EMPTY:
                self.put(key, old_values[i])
```

### Comparison Implementation

```python
def compare_collision_strategies():
    """Compare chaining vs open addressing behavior."""

    # Scenario: Insert keys that all hash to same bucket
    class BadHash:
        """Object with intentionally bad hash."""
        def __init__(self, value):
            self.value = value

        def __hash__(self):
            return 0  # All hash to same bucket!

        def __eq__(self, other):
            return self.value == other.value

    # Chaining: All go into bucket 0's chain
    chained = ChainedHashTable(8)
    for i in range(10):
        chained.put(BadHash(i), i)
    # Bucket 0 now has chain of length 10
    # Lookup is O(10) = O(n) for this degenerate case

    # Open addressing: Linear probing fills consecutive slots
    # Slots 0, 1, 2, 3, ... all occupied
    # Also O(n) lookup but with different memory pattern

    print("Both degrade to O(n) with bad hash function")
    print("Good hash function is critical for performance!")
```

## Common Patterns

### Pattern 1: Choosing Between Chaining and Open Addressing

**When to use chaining:**
- Unknown or variable number of keys
- High load factor expected (> 0.7)
- Deletion is common
- Simpler implementation preferred

**When to use open addressing:**
- Memory efficiency is critical
- Load factor kept low (< 0.7)
- Cache performance matters
- Insertions dominate deletions

```python
def choose_strategy(expected_ops: dict) -> str:
    """
    Recommend collision strategy based on workload.

    Args:
        expected_ops: dict with 'inserts', 'lookups', 'deletes'
    """
    delete_heavy = expected_ops.get('deletes', 0) > expected_ops.get('inserts', 0) * 0.3
    memory_constrained = expected_ops.get('memory_tight', False)
    cache_sensitive = expected_ops.get('cache_matters', False)

    if delete_heavy:
        return "chaining"  # Tombstones complicate open addressing
    if memory_constrained or cache_sensitive:
        return "open_addressing"
    return "chaining"  # Default to simpler option
```

### Pattern 2: Handling Clustering

**When to use:** Improving open addressing performance

**Approach:**
1. Use double hashing instead of linear probing
2. Keep load factor below 0.7
3. Consider Robin Hood hashing for consistent performance

```python
def avoid_clustering():
    """Strategies to reduce clustering in open addressing."""

    # 1. Double hashing (best distribution)
    def double_hash(key, attempt, capacity):
        h1 = hash(key) % capacity
        h2 = 7 - (hash(key) % 7)
        return (h1 + attempt * h2) % capacity

    # 2. Keep load factor low
    LOAD_THRESHOLD = 0.5  # Instead of 0.75

    # 3. Use prime table sizes
    PRIME_SIZES = [7, 17, 37, 79, 163, 331, 673, 1361]

    # 4. Resize aggressively
    def should_resize(size, capacity):
        return size >= capacity * 0.5
```

### Pattern 3: Hybrid Approaches

**When to use:** Production systems needing guaranteed performance

**Approach:**
1. Start with chaining
2. Convert long chains to trees (like Java 8+ HashMap)
3. Balance simplicity and performance

```python
def hybrid_approach_concept():
    """
    Java 8 HashMap approach:
    - Use chaining with linked lists by default
    - When chain length exceeds threshold (8), convert to tree
    - When chain shrinks below threshold (6), convert back to list

    Benefits:
    - O(1) average case (chaining)
    - O(log n) worst case (tree)
    - Protects against hash collision attacks
    """
    TREEIFY_THRESHOLD = 8
    UNTREEIFY_THRESHOLD = 6

    class HybridBucket:
        def __init__(self):
            self.entries = []  # Start as list
            self.is_tree = False

        def add(self, key, value):
            self.entries.append((key, value))
            if len(self.entries) >= TREEIFY_THRESHOLD and not self.is_tree:
                self._treeify()

        def _treeify(self):
            # Convert to balanced BST
            self.is_tree = True
            # ... tree conversion logic
```

## Interview Tips

### Questions to Ask the Interviewer

- "Should I optimize for memory or speed?"
- "Will there be many deletions?"
- "Can I assume a good hash function?"
- "What's the expected load factor?"

### Common Mistakes to Avoid

- **Forgetting tombstones:** Deletion in open addressing breaks probing
- **Ignoring load factor:** Performance degrades significantly above 0.7
- **Poor probing:** Linear probing clusters; prefer double hashing
- **Not resizing:** Table gets slow as it fills

### Optimization Opportunities

- Use prime table sizes for better distribution
- Implement Robin Hood hashing for consistent probe distances
- Convert long chains to trees (Java 8 approach)
- Pre-size table if number of entries known

### What Interviewers Look For

- Understanding of both major strategies
- Knowledge of trade-offs
- Awareness of degradation scenarios
- Ability to implement either approach

## Corner Cases

- **All keys hash to same bucket:** Degrades to O(n) - discuss mitigation
- **Table full (open addressing):** Must resize before this happens
- **Deleted slots exhausted:** Periodic compaction may be needed
- **Negative hash values:** Use abs() or bitwise AND with mask
- **Rehashing during iteration:** Can cause issues; consider snapshot

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Design HashSet | Easy | [LeetCode 705](https://leetcode.com/problems/design-hashset) | Practice collision handling |
| Design HashMap | Easy | [LeetCode 706](https://leetcode.com/problems/design-hashmap) | Practice with key-value pairs |
| First Missing Positive | Hard | [LeetCode 41](https://leetcode.com/problems/first-missing-positive) | In-place hashing concept |
| Minimum Area Rectangle | Medium | [LeetCode 939](https://leetcode.com/problems/minimum-area-rectangle) | Hash set for coordinate pairs |

### Recommended Practice Order

1. Start with Design HashSet - focus on collision handling
2. Move to Design HashMap - same with values
3. Try First Missing Positive - understand in-place hashing

## Related Topics

- [Hash Function Basics](./01-hash-function-basics.md) - Foundation for collision handling
- [Hash Table Implementation](./02-hash-table-implementation.md) - Complete implementations
- [Hash Map Usage](./04-hash-map-usage.md) - Python dict (uses open addressing)
