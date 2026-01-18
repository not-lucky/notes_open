# Frequency Counting

## Overview

Frequency counting is a fundamental technique that tracks how many times each element appears in a collection. Using hash maps, we can count frequencies in O(n) time with O(k) space where k is the number of unique elements.

This pattern is one of the most common in coding interviews because it transforms many O(n²) brute force approaches into O(n) solutions. Problems involving anagrams, character matching, majority elements, and "top K" questions all rely on efficient frequency counting.

Python's `collections.Counter` is purpose-built for this pattern, providing a cleaner interface than manual dictionary manipulation. Understanding both the manual approach and Counter's features is essential for interviews.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Build frequency map | O(n) | O(k) |
| Lookup count | O(1) | O(1) |
| Most common k | O(n + k log n) | O(k) |
| Compare frequencies | O(k) | O(1) |

**Analysis:**
- Building frequency map requires one pass through n elements
- Space is O(k) where k is unique elements (often O(1) for fixed alphabet)
- Counter.most_common() uses heap for O(n + k log n)
- For character frequencies with fixed alphabet (26 letters), space is O(1)

## Key Concepts

### Manual Frequency Counting

```python
def count_frequencies_manual(items: list) -> dict:
    """Count frequencies using basic dict."""
    freq = {}
    for item in items:
        # Method 1: Check and update
        if item in freq:
            freq[item] += 1
        else:
            freq[item] = 1

        # Method 2: get() with default (cleaner)
        freq[item] = freq.get(item, 0) + 1

    return freq


def count_with_defaultdict(items: list) -> dict:
    """Count frequencies using defaultdict."""
    from collections import defaultdict
    freq = defaultdict(int)  # Default value is 0
    for item in items:
        freq[item] += 1
    return dict(freq)
```

### Using Counter

```python
from collections import Counter

# Basic usage
c = Counter("aabbbcccc")
# Counter({'c': 4, 'b': 3, 'a': 2})

# From list
c = Counter([1, 2, 2, 3, 3, 3])
# Counter({3: 3, 2: 2, 1: 1})

# Access count (returns 0 for missing, not KeyError)
print(c['a'])  # 2
print(c['z'])  # 0 (not KeyError!)

# Most common elements
c.most_common(2)  # [('c', 4), ('b', 3)]
c.most_common()   # All, sorted by frequency

# Least common (reverse)
c.most_common()[::-1]  # [('a', 2), ('b', 3), ('c', 4)]
c.most_common()[:-3:-1]  # Bottom 2

# Update counts
c.update("aaaa")  # Add more a's
# Counter({'a': 6, 'c': 4, 'b': 3})

# Subtract counts
c.subtract("aa")  # Remove 2 a's
# Counter({'c': 4, 'b': 3, 'a': 4})

# Total count
sum(c.values())  # 11

# Unique elements
list(c)  # ['c', 'b', 'a']

# Convert to dict
dict(c)  # {'c': 4, 'b': 3, 'a': 4}
```

### Counter Arithmetic

```python
from collections import Counter

c1 = Counter("aab")  # {'a': 2, 'b': 1}
c2 = Counter("bcc")  # {'b': 1, 'c': 2}

# Addition - combine counts
c1 + c2  # Counter({'a': 2, 'c': 2, 'b': 2})

# Subtraction - only keeps positive counts
c1 - c2  # Counter({'a': 2})

# Intersection - min of each
c1 & c2  # Counter({'b': 1})

# Union - max of each
c1 | c2  # Counter({'a': 2, 'c': 2, 'b': 1})

# Positive counts only
+Counter({'a': 2, 'b': -1})  # Counter({'a': 2})

# Negative counts only
-Counter({'a': 2, 'b': -1})  # Counter({'b': 1})
```

### Character Frequency with Fixed Alphabet

```python
def char_frequency_array(s: str) -> list:
    """
    Count lowercase letter frequencies using array.
    More efficient than dict for fixed alphabet.
    """
    freq = [0] * 26
    for c in s:
        if 'a' <= c <= 'z':
            freq[ord(c) - ord('a')] += 1
    return freq


def compare_frequency_arrays(s1: str, s2: str) -> bool:
    """Check if two strings have same character frequencies."""
    return char_frequency_array(s1) == char_frequency_array(s2)


def char_to_index(c: str) -> int:
    """Convert character to 0-25 index."""
    return ord(c.lower()) - ord('a')


def index_to_char(i: int) -> str:
    """Convert 0-25 index to lowercase character."""
    return chr(i + ord('a'))
```

## Implementation

```python
from collections import Counter, defaultdict

def anagram_check(s1: str, s2: str) -> bool:
    """
    Check if two strings are anagrams.

    Args:
        s1: First string
        s2: Second string

    Returns:
        True if anagrams, False otherwise

    Example:
        >>> anagram_check("listen", "silent")
        True
    """
    # Method 1: Counter comparison (cleanest)
    return Counter(s1) == Counter(s2)

    # Method 2: Sorted comparison
    # return sorted(s1) == sorted(s2)

    # Method 3: Manual counting
    # if len(s1) != len(s2):
    #     return False
    # freq = {}
    # for c in s1:
    #     freq[c] = freq.get(c, 0) + 1
    # for c in s2:
    #     freq[c] = freq.get(c, 0) - 1
    #     if freq[c] < 0:
    #         return False
    # return True


def find_majority_element(nums: list) -> int:
    """
    Find element appearing more than n/2 times.

    Args:
        nums: List of integers

    Returns:
        Majority element (guaranteed to exist)

    Example:
        >>> find_majority_element([3, 2, 3])
        3
    """
    # Method 1: Counter
    count = Counter(nums)
    return count.most_common(1)[0][0]

    # Method 2: Boyer-Moore (O(1) space)
    # candidate = None
    # count = 0
    # for num in nums:
    #     if count == 0:
    #         candidate = num
    #     count += 1 if num == candidate else -1
    # return candidate


def top_k_frequent(nums: list, k: int) -> list:
    """
    Find k most frequent elements.

    Args:
        nums: List of integers
        k: Number of top elements to return

    Returns:
        List of k most frequent elements

    Example:
        >>> top_k_frequent([1,1,1,2,2,3], 2)
        [1, 2]
    """
    # Method 1: Counter.most_common (O(n + k log n))
    count = Counter(nums)
    return [num for num, _ in count.most_common(k)]

    # Method 2: Bucket sort (O(n))
    # count = Counter(nums)
    # buckets = [[] for _ in range(len(nums) + 1)]
    # for num, freq in count.items():
    #     buckets[freq].append(num)
    # result = []
    # for i in range(len(buckets) - 1, -1, -1):
    #     for num in buckets[i]:
    #         result.append(num)
    #         if len(result) == k:
    #             return result


def first_unique_char(s: str) -> int:
    """
    Find index of first non-repeating character.

    Args:
        s: Input string

    Returns:
        Index of first unique character, or -1 if none

    Example:
        >>> first_unique_char("leetcode")
        0  # 'l' is first unique
    """
    count = Counter(s)
    for i, c in enumerate(s):
        if count[c] == 1:
            return i
    return -1


def can_construct_ransom(ransom: str, magazine: str) -> bool:
    """
    Check if ransom note can be constructed from magazine letters.

    Args:
        ransom: Target string to construct
        magazine: Source of available letters

    Returns:
        True if constructible, False otherwise

    Example:
        >>> can_construct_ransom("aa", "aab")
        True
    """
    magazine_count = Counter(magazine)
    ransom_count = Counter(ransom)

    # Check if magazine has enough of each letter
    for char, count in ransom_count.items():
        if magazine_count[char] < count:
            return False
    return True

    # Alternative: use subtraction
    # return not (ransom_count - magazine_count)
```

### Advanced Frequency Patterns

```python
from collections import Counter, defaultdict

def find_anagram_indices(s: str, p: str) -> list:
    """
    Find all start indices where anagram of p begins in s.

    Uses sliding window with frequency comparison.
    """
    if len(p) > len(s):
        return []

    result = []
    p_count = Counter(p)
    window_count = Counter(s[:len(p)])

    if window_count == p_count:
        result.append(0)

    for i in range(len(p), len(s)):
        # Add new character
        window_count[s[i]] += 1

        # Remove old character
        left = s[i - len(p)]
        window_count[left] -= 1
        if window_count[left] == 0:
            del window_count[left]

        # Check for anagram
        if window_count == p_count:
            result.append(i - len(p) + 1)

    return result


def minimum_window_substring(s: str, t: str) -> str:
    """
    Find minimum window in s containing all characters of t.

    Classic sliding window with frequency tracking.
    """
    if not t or not s:
        return ""

    t_count = Counter(t)
    required = len(t_count)

    left = 0
    formed = 0
    window_count = defaultdict(int)

    min_len = float('inf')
    min_window = (0, 0)

    for right, char in enumerate(s):
        window_count[char] += 1

        if char in t_count and window_count[char] == t_count[char]:
            formed += 1

        # Contract window while valid
        while formed == required:
            if right - left + 1 < min_len:
                min_len = right - left + 1
                min_window = (left, right)

            left_char = s[left]
            window_count[left_char] -= 1
            if left_char in t_count and window_count[left_char] < t_count[left_char]:
                formed -= 1
            left += 1

    return "" if min_len == float('inf') else s[min_window[0]:min_window[1]+1]


def group_anagrams(strs: list) -> list:
    """
    Group strings by anagram signature.

    Uses frequency tuple as key.
    """
    groups = defaultdict(list)

    for s in strs:
        # Method 1: Sorted string as key
        # key = tuple(sorted(s))

        # Method 2: Frequency tuple as key (faster for long strings)
        count = [0] * 26
        for c in s:
            count[ord(c) - ord('a')] += 1
        key = tuple(count)

        groups[key].append(s)

    return list(groups.values())
```

## Common Patterns

### Pattern 1: Two-Pass Frequency

**When to use:** Finding first/last unique, checking properties

**Approach:**
1. First pass: count all frequencies
2. Second pass: use frequencies to answer query

```python
def find_all_unique_chars(s: str) -> list:
    """Find all characters that appear exactly once."""
    count = Counter(s)
    return [c for c in s if count[c] == 1]
```

### Pattern 2: Sliding Window Frequency

**When to use:** Anagram detection, substring problems

**Approach:**
1. Build window frequency map
2. Slide window, updating frequencies
3. Compare window to target at each position

```python
def check_inclusion(s1: str, s2: str) -> bool:
    """Check if any permutation of s1 is in s2."""
    if len(s1) > len(s2):
        return False

    s1_count = Counter(s1)
    window = Counter(s2[:len(s1)])

    if window == s1_count:
        return True

    for i in range(len(s1), len(s2)):
        window[s2[i]] += 1
        left = s2[i - len(s1)]
        window[left] -= 1
        if window[left] == 0:
            del window[left]
        if window == s1_count:
            return True

    return False
```

### Pattern 3: Frequency-Based Grouping

**When to use:** Grouping by frequency, bucket sort

**Approach:**
1. Count frequencies
2. Create buckets indexed by frequency
3. Collect from buckets as needed

```python
def sort_by_frequency(nums: list) -> list:
    """Sort elements by frequency (descending), then value (ascending)."""
    count = Counter(nums)
    # Sort by (-frequency, value) to get desired order
    return sorted(nums, key=lambda x: (-count[x], x))
```

## Interview Tips

### Questions to Ask the Interviewer

- "Is the input limited to lowercase letters?" (affects space complexity)
- "Can I use Counter or should I implement manually?"
- "Are there constraints on element values?"
- "Should I handle empty input?"

### Common Mistakes to Avoid

- **Forgetting Counter returns 0 for missing:** Unlike dict, Counter doesn't raise KeyError
- **Not removing zero counts:** When subtracting, explicitly delete zeros
- **O(n) most_common call in loop:** Pre-compute if calling repeatedly
- **Modifying Counter while iterating:** Copy first

### Optimization Opportunities

- Use array instead of dict for fixed alphabet (26 letters)
- Use Counter arithmetic instead of manual loops
- Bucket sort for top-k when k is large
- Early termination when answer is found

### What Interviewers Look For

- Clean use of Counter API
- Understanding when to use frequency counting
- Efficient solutions (O(n) instead of O(n²))
- Proper handling of edge cases

## Corner Cases

- **Empty input:** Return appropriate default (empty, 0, -1)
- **All same elements:** Single element with count n
- **All unique:** All counts are 1
- **Single element:** Trivial case
- **Case sensitivity:** Clarify if 'A' and 'a' are same
- **Unicode:** Works with Counter, may need special handling

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Valid Anagram | Easy | [LeetCode 242](https://leetcode.com/problems/valid-anagram) | Basic Counter comparison |
| First Unique Character | Easy | [LeetCode 387](https://leetcode.com/problems/first-unique-character-in-a-string) | Two-pass pattern |
| Majority Element | Easy | [LeetCode 169](https://leetcode.com/problems/majority-element) | Counter.most_common |
| Top K Frequent Elements | Medium | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements) | Bucket sort or heap |
| Find All Anagrams | Medium | [LeetCode 438](https://leetcode.com/problems/find-all-anagrams-in-a-string) | Sliding window frequency |

### Recommended Practice Order

1. Start with Valid Anagram - basic Counter usage
2. Move to First Unique Character - two-pass pattern
3. Try Top K Frequent Elements - frequency + sorting/heap

## Related Topics

- [Hash Map Usage](./04-hash-map-usage.md) - Dict fundamentals
- [Two Sum Patterns](./07-two-sum-patterns.md) - Related hash map patterns
- [Sliding Window](../02-arrays/04-sliding-window.md) - Window-based frequency
- [Strings](../03-strings/README.md) - Many string problems use frequency
