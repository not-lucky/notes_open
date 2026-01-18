# Bloom Filter

## Overview

A Bloom Filter is a space-efficient probabilistic data structure designed to test whether an element is a member of a set. It can tell you with certainty that an element is NOT in the set, but can only tell you that an element is PROBABLY in the set (with configurable false positive rate).

Bloom filters use multiple hash functions to map elements to positions in a bit array. To check membership, we verify that all positions for an element are set. Because multiple elements can set the same bits, false positives are possible, but false negatives are not.

In system design and distributed systems interviews, bloom filters are essential. They're used in databases (avoiding disk lookups for non-existent keys), web caches, spell checkers, and network routers. Companies like Google, Facebook, and Amazon use them extensively for reducing expensive I/O operations.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Add | O(k) | O(k) | O(k) | O(1) |
| Query | O(k) | O(k) | O(k) | O(1) |
| Space | - | - | - | O(m) |

Where k = number of hash functions, m = size of bit array.

**Analysis:**
- All operations are O(k) where k is typically small (5-10)
- Space is fixed regardless of how many elements are added
- Optimal k = (m/n) * ln(2) where n = expected number of elements
- False positive rate ≈ (1 - e^(-kn/m))^k

## Key Concepts

### Bit Array

A bloom filter uses a bit array of m bits, all initialized to 0. Elements are added by setting bits; they're never removed (in basic bloom filters).

### Multiple Hash Functions

Using k independent hash functions:
- Add: Hash element k times, set all k bit positions to 1
- Query: Hash element k times, check if all k positions are 1

### False Positives vs False Negatives

- **False Positive:** Query returns "maybe present" but element was never added
- **False Negative:** Never possible - if all bits are set, element may have been added
- The no-false-negative property makes bloom filters useful for ruling out expensive operations

### Optimal Parameters

Given expected elements n and desired false positive rate p:
- Optimal m = -(n * ln(p)) / (ln(2)^2)
- Optimal k = (m/n) * ln(2) ≈ 0.693 * (m/n)

## Implementation

```python
import math
import mmh3  # MurmurHash3, install with: pip install mmh3


class BloomFilter:
    """
    Bloom filter for probabilistic set membership testing.

    Properties:
    - No false negatives (if query returns False, element definitely not in set)
    - Possible false positives (if query returns True, element may be in set)
    - Space-efficient compared to storing actual elements
    """

    def __init__(self, expected_elements: int, false_positive_rate: float = 0.01):
        """
        Initialize bloom filter with optimal parameters.

        Args:
            expected_elements: Expected number of elements to add
            false_positive_rate: Desired false positive probability (0 to 1)
        """
        # Calculate optimal size
        self.size = self._optimal_size(expected_elements, false_positive_rate)
        # Calculate optimal number of hash functions
        self.num_hashes = self._optimal_hashes(self.size, expected_elements)
        # Initialize bit array
        self.bit_array = [False] * self.size
        self.count = 0

    def _optimal_size(self, n: int, p: float) -> int:
        """Calculate optimal bit array size."""
        # m = -(n * ln(p)) / (ln(2)^2)
        m = -(n * math.log(p)) / (math.log(2) ** 2)
        return int(math.ceil(m))

    def _optimal_hashes(self, m: int, n: int) -> int:
        """Calculate optimal number of hash functions."""
        # k = (m/n) * ln(2)
        k = (m / n) * math.log(2)
        return max(1, int(round(k)))

    def _get_hash_values(self, item: str) -> list[int]:
        """
        Generate k hash values for an item.
        Uses double hashing: h_i(x) = h1(x) + i*h2(x)
        """
        h1 = mmh3.hash(item, 0)
        h2 = mmh3.hash(item, 1)

        return [(h1 + i * h2) % self.size for i in range(self.num_hashes)]

    def add(self, item: str) -> None:
        """
        Add an item to the bloom filter.

        Args:
            item: Item to add (must be string or convert to string)
        """
        for position in self._get_hash_values(str(item)):
            self.bit_array[position] = True
        self.count += 1

    def contains(self, item: str) -> bool:
        """
        Check if item might be in the set.

        Args:
            item: Item to check

        Returns:
            False = definitely not in set
            True = probably in set (with configured false positive rate)
        """
        return all(self.bit_array[pos] for pos in self._get_hash_values(str(item)))

    def __contains__(self, item: str) -> bool:
        """Support 'in' operator."""
        return self.contains(item)

    def false_positive_probability(self) -> float:
        """Estimate current false positive probability."""
        # p = (1 - e^(-kn/m))^k
        n = self.count
        k = self.num_hashes
        m = self.size
        return (1 - math.exp(-k * n / m)) ** k


class BloomFilterSimple:
    """
    Simple bloom filter using built-in hash.
    Less optimal but no external dependencies.
    """

    def __init__(self, size: int = 10000, num_hashes: int = 5):
        self.size = size
        self.num_hashes = num_hashes
        self.bit_array = [False] * size

    def _hashes(self, item: str) -> list[int]:
        """Generate hash values using different seeds."""
        return [hash(item + str(i)) % self.size for i in range(self.num_hashes)]

    def add(self, item: str) -> None:
        for pos in self._hashes(str(item)):
            self.bit_array[pos] = True

    def contains(self, item: str) -> bool:
        return all(self.bit_array[pos] for pos in self._hashes(str(item)))


class CountingBloomFilter:
    """
    Counting bloom filter that supports deletion.
    Uses counters instead of bits.
    """

    def __init__(self, expected_elements: int, false_positive_rate: float = 0.01):
        # Same calculations as regular bloom filter
        self.size = int(-expected_elements * math.log(false_positive_rate) / (math.log(2) ** 2))
        self.num_hashes = max(1, int((self.size / expected_elements) * math.log(2)))
        # Use counters instead of bits
        self.counters = [0] * self.size

    def _hashes(self, item: str) -> list[int]:
        """Generate hash values."""
        h1 = hash(item)
        h2 = hash(item + "salt")
        return [(h1 + i * h2) % self.size for i in range(self.num_hashes)]

    def add(self, item: str) -> None:
        """Add item by incrementing counters."""
        for pos in self._hashes(str(item)):
            self.counters[pos] += 1

    def remove(self, item: str) -> None:
        """Remove item by decrementing counters."""
        if not self.contains(item):
            return  # Item not present

        for pos in self._hashes(str(item)):
            self.counters[pos] = max(0, self.counters[pos] - 1)

    def contains(self, item: str) -> bool:
        """Check if item might be in set."""
        return all(self.counters[pos] > 0 for pos in self._hashes(str(item)))


class ScalableBloomFilter:
    """
    Bloom filter that grows by adding new filters as capacity is reached.
    Maintains target false positive rate.
    """

    def __init__(self, initial_capacity: int = 1000, false_positive_rate: float = 0.01):
        self.false_positive_rate = false_positive_rate
        self.initial_capacity = initial_capacity
        self.filters = []
        self.current_capacity = 0
        self._add_filter()

    def _add_filter(self) -> None:
        """Add a new bloom filter with scaled parameters."""
        # Each subsequent filter has tighter FP rate to maintain overall rate
        filter_fpr = self.false_positive_rate * (0.9 ** len(self.filters))
        capacity = self.initial_capacity * (2 ** len(self.filters))
        self.filters.append(BloomFilter(capacity, filter_fpr))
        self.current_capacity += capacity

    def add(self, item: str) -> None:
        """Add item, creating new filter if needed."""
        if self.filters[-1].count >= self.initial_capacity * (2 ** (len(self.filters) - 1)):
            self._add_filter()
        self.filters[-1].add(item)

    def contains(self, item: str) -> bool:
        """Check all filters for item."""
        return any(f.contains(item) for f in self.filters)
```

### Variations

```python
class CuckooFilter:
    """
    Cuckoo filter - alternative to bloom filter that supports deletion.
    Uses cuckoo hashing with fingerprints.
    """
    # More complex implementation, but supports:
    # - Deletion without counting
    # - Better space efficiency
    # - Similar false positive rate
    pass
```

## Common Patterns

### Pattern 1: Cache Miss Reduction
**When to use:** Avoid expensive lookups for items that don't exist.

**Approach:**
1. Add all existing keys to bloom filter
2. On lookup, first check bloom filter
3. If "not present", skip the expensive lookup
4. If "maybe present", proceed with actual lookup

**Example problems:** Database key lookups, distributed caches

### Pattern 2: Duplicate Detection
**When to use:** Detect likely duplicates in streaming data.

**Approach:**
1. Check if item is in bloom filter
2. If not, add it and process
3. If yes (maybe duplicate), skip or handle specially

**Example problems:** Web crawlers, log deduplication

### Pattern 3: Spell Checking
**When to use:** Quick check if word is in dictionary.

**Approach:**
1. Add all dictionary words to bloom filter
2. For each word to check, query bloom filter
3. "Not in filter" = definitely misspelled
4. "In filter" = probably correct (verify if needed)

**Example problems:** Spell checkers, autocomplete filtering

### Pattern 4: Network Security
**When to use:** Block known malicious items efficiently.

**Approach:**
1. Add known malicious URLs/IPs to bloom filter
2. Check incoming requests against filter
3. Block definite matches, allow probable misses
4. Accept some false positives (extra blocking) for efficiency

**Example problems:** Firewall rules, malware detection

## Interview Tips

### Questions to Ask the Interviewer
- What's the expected number of elements?
- What false positive rate is acceptable?
- Do we need to support deletion?
- Is space or speed the primary concern?

### Common Mistakes to Avoid
- Using too few hash functions (high false positive rate)
- Using too many hash functions (slow operations)
- Forgetting that false positives are possible
- Trying to delete from a basic bloom filter

### Optimization Opportunities
- Use counting bloom filter if deletion is needed
- Use cuckoo filter for better space efficiency with deletion
- Use scalable bloom filter if size is unknown
- Consider quotient filter for cache-friendly operations

### What Interviewers Look For
- Understanding of probabilistic guarantees
- Knowledge of when bloom filters are appropriate
- Ability to calculate optimal parameters
- Understanding of false positive rate implications

## Corner Cases

- **Empty filter:** All queries return False
- **Filter at capacity:** False positive rate increases
- **Single element:** Works correctly
- **Same element added twice:** No change (idempotent)
- **Hash collisions:** Handled by design, increases FP rate slightly

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Design Add and Search Words | Medium | [LeetCode 211](https://leetcode.com/problems/design-add-and-search-words-data-structure) | Can use bloom filter optimization |
| Longest Duplicate Substring | Hard | [LeetCode 1044](https://leetcode.com/problems/longest-duplicate-substring) | Bloom filter for rolling hash |
| Logger Rate Limiter | Easy | [LeetCode 359](https://leetcode.com/problems/logger-rate-limiter) | Can use bloom filter |

### Recommended Practice Order
1. Implement basic bloom filter from scratch
2. Calculate optimal parameters for given constraints
3. Discuss in system design interview contexts

## Related Topics

- [Hashing](../04-hashing/README.md) - Hash function fundamentals
- [Skip List](./06-skip-list.md) - Another probabilistic structure
- [Interview Patterns](../20-interview-patterns/README.md) - Caching patterns
- [Bit Manipulation](../16-bit-manipulation/README.md) - Bit array operations
