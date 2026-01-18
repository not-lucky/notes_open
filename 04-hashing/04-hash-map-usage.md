# Hash Map Usage

## Overview

Python's `dict` is a highly optimized hash map implementation that serves as one of the most important data structures for coding interviews. Dictionaries provide O(1) average-case lookup, insertion, and deletion, making them indispensable for counting, grouping, caching, and many other patterns.

Mastering dict operations is essential for interviews because hash maps are involved in a large percentage of LeetCode problems. Knowing the right methods and idioms can mean the difference between a clean O(n) solution and a clunky O(n²) one. Python's dict has evolved significantly - Python 3.7+ guarantees insertion order, enabling new patterns.

In interviews, demonstrate familiarity with dict comprehensions, defaultdict, Counter, and common patterns like "check then act" vs using `.get()`. These show Python fluency and awareness of efficient approaches.

## Time and Space Complexity

| Operation | Average | Worst | Space |
|-----------|---------|-------|-------|
| `d[key]` (get) | O(1) | O(n) | O(1) |
| `d[key] = val` (set) | O(1) | O(n) | O(1) |
| `key in d` | O(1) | O(n) | O(1) |
| `del d[key]` | O(1) | O(n) | O(1) |
| `len(d)` | O(1) | O(1) | O(1) |
| `d.keys()/values()/items()` | O(1) | O(1) | O(n) to iterate |
| `d.copy()` | O(n) | O(n) | O(n) |

**Analysis:**
- Worst case O(n) is rare; requires hash collisions
- Python's dict is highly optimized with open addressing
- Iteration is O(n) where n is number of entries
- Since Python 3.7, dicts maintain insertion order

## Key Concepts

### Basic Operations

```python
# Creation
d = {}                         # Empty dict
d = {"a": 1, "b": 2}          # Literal
d = dict(a=1, b=2)            # Constructor
d = dict([("a", 1), ("b", 2)]) # From pairs
d = {x: x**2 for x in range(5)} # Comprehension

# Access
value = d["a"]                 # O(1), raises KeyError if missing
value = d.get("a")            # O(1), returns None if missing
value = d.get("z", 0)         # O(1), returns default if missing

# Modification
d["c"] = 3                    # Insert or update
d.update({"d": 4, "e": 5})    # Merge another dict
d |= {"f": 6}                 # Merge (Python 3.9+)
merged = d | {"g": 7}         # New merged dict (Python 3.9+)

# Deletion
del d["a"]                    # Remove key, raises KeyError if missing
value = d.pop("b")            # Remove and return value
value = d.pop("z", None)      # Remove with default if missing
key, value = d.popitem()      # Remove and return last inserted (LIFO)
d.clear()                     # Remove all entries

# Membership
"a" in d                      # O(1) key check
"a" not in d                  # O(1) negation
```

### Iteration Patterns

```python
d = {"a": 1, "b": 2, "c": 3}

# Iterate keys (most common)
for key in d:
    print(key)  # a, b, c

# Iterate values
for value in d.values():
    print(value)  # 1, 2, 3

# Iterate key-value pairs (very common in interviews)
for key, value in d.items():
    print(f"{key}: {value}")

# Get all keys/values as lists
keys = list(d.keys())     # ["a", "b", "c"]
values = list(d.values()) # [1, 2, 3]
items = list(d.items())   # [("a", 1), ("b", 2), ("c", 3)]

# Enumerate with index
for i, (key, value) in enumerate(d.items()):
    print(f"{i}: {key}={value}")
```

### setdefault and defaultdict

Handle missing keys elegantly:

```python
# Pattern: Build dict of lists
# BAD - verbose
d = {}
for item in items:
    key = get_key(item)
    if key not in d:
        d[key] = []
    d[key].append(item)

# GOOD - setdefault
d = {}
for item in items:
    d.setdefault(get_key(item), []).append(item)

# BEST - defaultdict
from collections import defaultdict
d = defaultdict(list)
for item in items:
    d[get_key(item)].append(item)

# Common defaultdict types
counter = defaultdict(int)      # Default 0
groups = defaultdict(list)      # Default []
nested = defaultdict(dict)      # Default {}
sets = defaultdict(set)         # Default set()
```

### Dict Comprehensions

Powerful for transformations:

```python
# Basic comprehension
squares = {x: x**2 for x in range(5)}
# {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

# With condition
evens = {x: x**2 for x in range(10) if x % 2 == 0}
# {0: 0, 2: 4, 4: 16, 6: 36, 8: 64}

# Transform keys and values
word_lengths = {word: len(word) for word in ["hello", "world"]}
# {"hello": 5, "world": 5}

# Invert dict (swap keys and values)
original = {"a": 1, "b": 2}
inverted = {v: k for k, v in original.items()}
# {1: "a", 2: "b"}

# Conditional value
d = {k: (v if v > 0 else 0) for k, v in data.items()}

# From two lists
keys = ["a", "b", "c"]
values = [1, 2, 3]
d = dict(zip(keys, values))  # {"a": 1, "b": 2, "c": 3}
```

## Implementation

```python
def demonstrate_dict_patterns():
    """Common dict patterns for interviews."""

    # Pattern 1: Two-pass counting
    def find_first_unique(s: str) -> int:
        """Find first non-repeating character index."""
        # First pass: count frequencies
        freq = {}
        for c in s:
            freq[c] = freq.get(c, 0) + 1

        # Second pass: find first with count 1
        for i, c in enumerate(s):
            if freq[c] == 1:
                return i
        return -1

    # Pattern 2: Index tracking
    def two_sum(nums: list, target: int) -> list:
        """Classic two-sum with hash map."""
        seen = {}  # value -> index
        for i, num in enumerate(nums):
            complement = target - num
            if complement in seen:
                return [seen[complement], i]
            seen[num] = i
        return []

    # Pattern 3: Grouping
    def group_anagrams(strs: list) -> list:
        """Group strings by their sorted characters."""
        from collections import defaultdict
        groups = defaultdict(list)
        for s in strs:
            key = tuple(sorted(s))  # Tuple as dict key
            groups[key].append(s)
        return list(groups.values())

    # Pattern 4: Running state
    def longest_substring_without_repeat(s: str) -> int:
        """Sliding window with character index tracking."""
        last_seen = {}  # char -> last index
        max_len = 0
        start = 0

        for i, c in enumerate(s):
            if c in last_seen and last_seen[c] >= start:
                start = last_seen[c] + 1
            last_seen[c] = i
            max_len = max(max_len, i - start + 1)

        return max_len


def advanced_dict_operations():
    """More advanced dict operations."""

    # Merge dicts (multiple ways)
    d1 = {"a": 1, "b": 2}
    d2 = {"b": 3, "c": 4}

    # Method 1: Update (modifies d1)
    d1.update(d2)  # d1 = {"a": 1, "b": 3, "c": 4}

    # Method 2: Unpacking (creates new dict)
    d1 = {"a": 1, "b": 2}
    merged = {**d1, **d2}  # {"a": 1, "b": 3, "c": 4}

    # Method 3: Union operator (Python 3.9+)
    merged = d1 | d2  # Same result

    # Method 4: Union update (Python 3.9+)
    d1 |= d2  # Updates d1 in place

    # Safe access with walrus operator (Python 3.8+)
    if (val := d.get("key")) is not None:
        print(f"Found: {val}")

    # Dict views are dynamic
    d = {"a": 1}
    keys = d.keys()
    d["b"] = 2
    print(list(keys))  # ["a", "b"] - includes b!

    # Sorting by value
    d = {"b": 2, "a": 1, "c": 3}
    sorted_by_val = dict(sorted(d.items(), key=lambda x: x[1]))
    # {"a": 1, "b": 2, "c": 3}

    # Top N by value
    top_2 = dict(sorted(d.items(), key=lambda x: -x[1])[:2])
    # {"c": 3, "b": 2}
```

### Common Interview Patterns

```python
from collections import defaultdict, Counter

def count_pattern():
    """Frequency counting pattern."""
    items = [1, 2, 2, 3, 3, 3]

    # Manual counting
    count = {}
    for item in items:
        count[item] = count.get(item, 0) + 1

    # Using defaultdict
    count = defaultdict(int)
    for item in items:
        count[item] += 1

    # Using Counter (best)
    count = Counter(items)  # {3: 3, 2: 2, 1: 1}


def lookup_pattern():
    """O(1) lookup pattern."""
    # Convert list to set for O(1) lookup
    allowed = {"a", "b", "c"}  # O(1) membership test

    # Index lookup
    items = ["a", "b", "c"]
    index_map = {v: i for i, v in enumerate(items)}
    # {"a": 0, "b": 1, "c": 2}


def cache_pattern():
    """Memoization pattern."""
    def fib(n: int, memo: dict = None) -> int:
        if memo is None:
            memo = {}
        if n in memo:
            return memo[n]
        if n <= 1:
            return n
        memo[n] = fib(n-1, memo) + fib(n-2, memo)
        return memo[n]

    # Or use functools.lru_cache
    from functools import lru_cache

    @lru_cache(maxsize=None)
    def fib_cached(n: int) -> int:
        if n <= 1:
            return n
        return fib_cached(n-1) + fib_cached(n-2)
```

## Common Patterns

### Pattern 1: Check-Then-Act with get()

**When to use:** Avoid KeyError, provide defaults

**Approach:**
1. Use `.get(key, default)` instead of `key in d` then `d[key]`
2. Single lookup instead of two

```python
# BAD - Two lookups
if key in d:
    value = d[key]
else:
    value = default

# GOOD - One lookup
value = d.get(key, default)

# For mutable defaults, be careful:
# BAD - Same list shared
d.get(key, []).append(item)  # Doesn't add to dict!

# GOOD - Use setdefault
d.setdefault(key, []).append(item)
```

### Pattern 2: Counting Elements

**When to use:** Frequency maps, histograms

**Approach:**
1. Use Counter for simple counting
2. Use defaultdict(int) for manual increment
3. Use dict.get(k, 0) + 1 for basic dicts

```python
from collections import Counter

# Count characters
s = "aabbbcccc"
freq = Counter(s)  # {'c': 4, 'b': 3, 'a': 2}

# Most common
top_2 = freq.most_common(2)  # [('c', 4), ('b', 3)]

# Count words
words = ["apple", "banana", "apple"]
word_count = Counter(words)

# Combine counters
c1 = Counter("aab")
c2 = Counter("bcc")
combined = c1 + c2  # Counter({'b': 2, 'a': 2, 'c': 2})
```

### Pattern 3: Grouping by Key

**When to use:** Categorizing items, grouping anagrams

**Approach:**
1. Use defaultdict(list) for collecting groups
2. Compute key for each item
3. Append item to appropriate group

```python
from collections import defaultdict

def group_by_length(words: list) -> dict:
    """Group words by their length."""
    groups = defaultdict(list)
    for word in words:
        groups[len(word)].append(word)
    return dict(groups)

# Example
words = ["a", "bb", "c", "ddd", "ee"]
result = group_by_length(words)
# {1: ["a", "c"], 2: ["bb", "ee"], 3: ["ddd"]}
```

## Interview Tips

### Questions to Ask the Interviewer

- "Can I use Python's built-in dict?" (usually yes)
- "Are there constraints on key types?"
- "Should I preserve insertion order?" (matters for output)
- "Can there be duplicate keys in input?"

### Common Mistakes to Avoid

- **Modifying dict while iterating:** Use list(d.items()) to copy first
- **Mutable default with get():** `d.get(k, [])` doesn't modify dict
- **Forgetting KeyError:** Use `.get()` or check membership first
- **Assuming ordering:** Order guaranteed only in Python 3.7+

### Optimization Opportunities

- Use `in` instead of `.get()` when only checking existence
- Use Counter for frequency counting
- Pre-size with dict comprehension if size known
- Use tuple keys instead of string concatenation for composite keys

### What Interviewers Look For

- Fluency with dict methods
- Choosing right pattern (Counter vs defaultdict vs plain dict)
- Clean, Pythonic code
- Awareness of time complexity

## Corner Cases

- **Empty dict:** Handle with `if not d:` check
- **Missing key:** Use `.get()` or handle KeyError
- **None as key:** Valid in Python
- **Unhashable keys:** Lists/dicts/sets can't be keys; use tuples
- **Integer vs string keys:** `d[1]` and `d["1"]` are different
- **Case sensitivity:** `"Key"` and `"key"` are different

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Two Sum | Easy | [LeetCode 1](https://leetcode.com/problems/two-sum) | Hash map for complement |
| Valid Anagram | Easy | [LeetCode 242](https://leetcode.com/problems/valid-anagram) | Character counting |
| Group Anagrams | Medium | [LeetCode 49](https://leetcode.com/problems/group-anagrams) | Grouping pattern |
| Longest Consecutive Sequence | Medium | [LeetCode 128](https://leetcode.com/problems/longest-consecutive-sequence) | Set for O(n) lookup |
| LRU Cache | Medium | [LeetCode 146](https://leetcode.com/problems/lru-cache) | OrderedDict or dict + list |

### Recommended Practice Order

1. Start with Two Sum - basic hash map pattern
2. Move to Valid Anagram - counting pattern
3. Try Group Anagrams - grouping pattern

## Related Topics

- [Hash Function Basics](./01-hash-function-basics.md) - How Python dicts work internally
- [Hash Set Usage](./05-hash-set-usage.md) - Set operations
- [Frequency Counting](./06-frequency-counting.md) - Counter patterns
- [Two Sum Patterns](./07-two-sum-patterns.md) - Hash map for pair finding
