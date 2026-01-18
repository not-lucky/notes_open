# Hash-Based Problems

## Overview

This topic covers advanced applications of hash maps and sets beyond the basic patterns. These problems combine hashing with other techniques like prefix sums, grouping, and clever key design to solve complex problems efficiently.

Hash-based problems are favorites in technical interviews because they test both data structure knowledge and creative problem-solving. Problems like "subarray sum equals K" and "group anagrams" appear frequently at top tech companies.

The key to these problems is often finding the right "signature" or key to group elements, or using prefix sums with hash maps to track cumulative state.

## Time and Space Complexity

| Problem Type | Time | Space |
|--------------|------|-------|
| Subarray sum | O(n) | O(n) |
| Group anagrams | O(n·k) | O(n·k) |
| Longest substring | O(n) | O(min(n,m)) |
| Isomorphic strings | O(n) | O(k) |
| Consecutive sequence | O(n) | O(n) |

**Analysis:**
- n = length of input, k = length of strings/subarrays
- m = alphabet size for character-based problems
- Space typically O(n) for storing prefix sums or groupings

## Key Concepts

### Prefix Sum with Hash Map

```python
def subarray_sum_equals_k(nums: list, k: int) -> int:
    """
    Count subarrays with sum equal to k.

    Key insight: If prefix_sum[j] - prefix_sum[i] = k,
    then subarray (i, j] sums to k.
    We count how many prefix sums equal (current_sum - k).
    """
    from collections import defaultdict

    count = 0
    prefix_sum = 0
    prefix_counts = defaultdict(int)
    prefix_counts[0] = 1  # Empty prefix has sum 0

    for num in nums:
        prefix_sum += num

        # How many previous prefixes give us sum k?
        count += prefix_counts[prefix_sum - k]

        # Record this prefix sum
        prefix_counts[prefix_sum] += 1

    return count


# Example: nums = [1, 2, 3], k = 3
# prefix_sum: 0 -> 1 -> 3 -> 6
# At prefix_sum=3: prefix_counts[3-3=0] = 1, found subarray [1,2]
# At prefix_sum=6: prefix_counts[6-3=3] = 1, found subarray [3]
# Answer: 2
```

### Grouping with Custom Keys

```python
def group_anagrams(strs: list) -> list:
    """
    Group strings that are anagrams of each other.

    Key insight: Anagrams have same character frequency.
    Use sorted string or frequency tuple as key.
    """
    from collections import defaultdict

    groups = defaultdict(list)

    for s in strs:
        # Method 1: Sorted string as key (O(k log k))
        key = tuple(sorted(s))

        # Method 2: Character count as key (O(k))
        # count = [0] * 26
        # for c in s:
        #     count[ord(c) - ord('a')] += 1
        # key = tuple(count)

        groups[key].append(s)

    return list(groups.values())


def group_shifted_strings(strings: list) -> list:
    """
    Group strings where shifting all chars equally produces another.
    e.g., "abc" and "bcd" are in same group.

    Key: Relative differences between consecutive characters.
    """
    from collections import defaultdict

    groups = defaultdict(list)

    for s in strings:
        if not s:
            groups[()].append(s)
            continue

        # Key = tuple of differences (mod 26)
        key = tuple((ord(s[i]) - ord(s[i-1])) % 26 for i in range(1, len(s)))
        groups[key].append(s)

    return list(groups.values())
```

### Longest Substring Without Repeating

```python
def length_of_longest_substring(s: str) -> int:
    """
    Find length of longest substring without repeating characters.

    Use hash map to track last position of each character.
    """
    last_seen = {}  # char -> last index
    max_length = 0
    start = 0

    for i, char in enumerate(s):
        if char in last_seen and last_seen[char] >= start:
            # Character repeated within current window
            start = last_seen[char] + 1

        last_seen[char] = i
        max_length = max(max_length, i - start + 1)

    return max_length


# Example: s = "abcabcbb"
# i=0: a, start=0, len=1
# i=1: b, start=0, len=2
# i=2: c, start=0, len=3
# i=3: a (seen at 0, >= start), start=1, len=3
# i=4: b (seen at 1, >= start), start=2, len=3
# ...
```

### Isomorphic and Pattern Matching

```python
def is_isomorphic(s: str, t: str) -> bool:
    """
    Check if s and t are isomorphic (same structure).

    Two strings are isomorphic if characters can be mapped 1:1.
    """
    if len(s) != len(t):
        return False

    s_to_t = {}
    t_to_s = {}

    for c1, c2 in zip(s, t):
        if c1 in s_to_t:
            if s_to_t[c1] != c2:
                return False
        else:
            s_to_t[c1] = c2

        if c2 in t_to_s:
            if t_to_s[c2] != c1:
                return False
        else:
            t_to_s[c2] = c1

    return True


def word_pattern(pattern: str, s: str) -> bool:
    """
    Check if string s follows the pattern.

    e.g., pattern = "abba", s = "dog cat cat dog" -> True
    """
    words = s.split()

    if len(pattern) != len(words):
        return False

    p_to_w = {}
    w_to_p = {}

    for p, w in zip(pattern, words):
        if p in p_to_w and p_to_w[p] != w:
            return False
        if w in w_to_p and w_to_p[w] != p:
            return False
        p_to_w[p] = w
        w_to_p[w] = p

    return True
```

## Implementation

```python
from collections import defaultdict, Counter

def longest_consecutive_sequence(nums: list) -> int:
    """
    Find length of longest consecutive sequence.

    Key insight: Only start counting from sequence start
    (where num-1 doesn't exist).

    Time: O(n) - each number visited at most twice
    Space: O(n) for set
    """
    num_set = set(nums)
    max_length = 0

    for num in num_set:
        # Only start from sequence beginning
        if num - 1 not in num_set:
            current = num
            length = 1

            while current + 1 in num_set:
                current += 1
                length += 1

            max_length = max(max_length, length)

    return max_length


def contiguous_array(nums: list) -> int:
    """
    Find max length subarray with equal 0s and 1s.

    Key insight: Replace 0 with -1, then find longest subarray
    with sum 0. Use prefix sum technique.
    """
    prefix_sum = 0
    max_length = 0
    first_occurrence = {0: -1}  # sum -> first index

    for i, num in enumerate(nums):
        # Treat 0 as -1
        prefix_sum += 1 if num == 1 else -1

        if prefix_sum in first_occurrence:
            max_length = max(max_length, i - first_occurrence[prefix_sum])
        else:
            first_occurrence[prefix_sum] = i

    return max_length


def subarrays_with_k_distinct(nums: list, k: int) -> int:
    """
    Count subarrays with exactly K distinct integers.

    Key insight: exactly(k) = atMost(k) - atMost(k-1)
    """
    def at_most_k(nums, k):
        count = defaultdict(int)
        result = 0
        left = 0

        for right, num in enumerate(nums):
            count[num] += 1

            while len(count) > k:
                count[nums[left]] -= 1
                if count[nums[left]] == 0:
                    del count[nums[left]]
                left += 1

            result += right - left + 1

        return result

    return at_most_k(nums, k) - at_most_k(nums, k - 1)


def find_duplicate(nums: list) -> int:
    """
    Find duplicate in array of n+1 integers from 1 to n.

    Multiple solutions:
    1. Set - O(n) time, O(n) space
    2. Sort - O(n log n) time, O(1) space
    3. Floyd's cycle - O(n) time, O(1) space
    """
    # Method 1: Hash set
    seen = set()
    for num in nums:
        if num in seen:
            return num
        seen.add(num)

    # Method 2: Floyd's cycle detection (optimal)
    # slow = fast = nums[0]
    # while True:
    #     slow = nums[slow]
    #     fast = nums[nums[fast]]
    #     if slow == fast:
    #         break
    # slow = nums[0]
    # while slow != fast:
    #     slow = nums[slow]
    #     fast = nums[fast]
    # return slow


def brick_wall(wall: list) -> int:
    """
    Find vertical line crossing minimum bricks.

    Key insight: Count edge positions, find most common edge.
    """
    edge_count = defaultdict(int)

    for row in wall:
        position = 0
        for brick in row[:-1]:  # Exclude right edge
            position += brick
            edge_count[position] += 1

    return len(wall) - max(edge_count.values(), default=0)


def longest_harmonious_subsequence(nums: list) -> int:
    """
    Find longest subsequence where max - min = 1.

    Key insight: Count frequencies, check adjacent values.
    """
    count = Counter(nums)
    max_length = 0

    for num in count:
        if num + 1 in count:
            max_length = max(max_length, count[num] + count[num + 1])

    return max_length
```

### Complex Hash Key Problems

```python
def find_repeated_dna_sequences(s: str) -> list:
    """
    Find all 10-letter sequences that occur more than once.
    """
    if len(s) <= 10:
        return []

    seen = set()
    repeated = set()

    for i in range(len(s) - 9):
        seq = s[i:i+10]
        if seq in seen:
            repeated.add(seq)
        seen.add(seq)

    return list(repeated)


def num_matching_subseq(s: str, words: list) -> int:
    """
    Count words that are subsequences of s.

    Key insight: Group words by first character,
    process efficiently using iterators.
    """
    from collections import defaultdict

    waiting = defaultdict(list)

    for word in words:
        waiting[word[0]].append(iter(word[1:]))

    count = 0

    for char in s:
        # Get all words waiting for this character
        current = waiting[char]
        waiting[char] = []

        for it in current:
            nxt = next(it, None)
            if nxt is None:
                count += 1
            else:
                waiting[nxt].append(it)

    return count


def fraction_to_decimal(numerator: int, denominator: int) -> str:
    """
    Convert fraction to decimal string with recurring part.

    e.g., 1/3 = "0.(3)", 2/7 = "0.(285714)"
    """
    if numerator == 0:
        return "0"

    result = []

    # Handle sign
    if (numerator < 0) != (denominator < 0):
        result.append("-")

    numerator, denominator = abs(numerator), abs(denominator)

    # Integer part
    result.append(str(numerator // denominator))
    remainder = numerator % denominator

    if remainder == 0:
        return "".join(result)

    result.append(".")

    # Decimal part - track remainder positions
    remainder_position = {}

    while remainder != 0:
        if remainder in remainder_position:
            # Found cycle
            pos = remainder_position[remainder]
            result.insert(pos, "(")
            result.append(")")
            break

        remainder_position[remainder] = len(result)
        remainder *= 10
        result.append(str(remainder // denominator))
        remainder %= denominator

    return "".join(result)
```

## Common Patterns

### Pattern 1: Prefix Sum + Hash Map

**When to use:** Subarray problems involving sum, count, or target

**Approach:**
1. Track cumulative sum/state
2. Store state -> first occurrence (or count) in hash map
3. Check if complementary state exists

```python
def subarray_sum_divisible_by_k(nums: list, k: int) -> int:
    """Count subarrays with sum divisible by k."""
    count = 0
    prefix_mod = 0
    mod_count = defaultdict(int)
    mod_count[0] = 1

    for num in nums:
        prefix_mod = (prefix_mod + num % k + k) % k
        count += mod_count[prefix_mod]
        mod_count[prefix_mod] += 1

    return count
```

### Pattern 2: Index/Position Tracking

**When to use:** Finding distances, spans, or ranges

**Approach:**
1. Store first/last occurrence of each value
2. Calculate distances or ranges as needed

```python
def max_distance_to_closest(seats: list) -> int:
    """Find maximum distance to closest person."""
    people = [i for i, seat in enumerate(seats) if seat == 1]

    max_dist = max(people[0], len(seats) - 1 - people[-1])

    for i in range(len(people) - 1):
        max_dist = max(max_dist, (people[i+1] - people[i]) // 2)

    return max_dist
```

### Pattern 3: Encode State as Key

**When to use:** Grouping by complex properties

**Approach:**
1. Design key that captures relevant properties
2. Use tuple, string, or frozenset as key
3. Group elements with same key

```python
def find_duplicate_subtrees(root) -> list:
    """Find all duplicate subtrees (return roots)."""
    from collections import defaultdict

    subtree_count = defaultdict(int)
    result = []

    def serialize(node):
        if not node:
            return "#"

        key = f"{node.val},{serialize(node.left)},{serialize(node.right)}"

        subtree_count[key] += 1
        if subtree_count[key] == 2:
            result.append(node)

        return key

    serialize(root)
    return result
```

## Interview Tips

### Questions to Ask the Interviewer

- "Are there constraints on element values?" (affects key choice)
- "Should I return all solutions or just count?"
- "Can elements be negative?" (affects prefix sum)
- "Are there duplicate elements in input?"

### Common Mistakes to Avoid

- **Forgetting to initialize prefix sum map:** Need {0: -1} or {0: 1}
- **Wrong key design:** Key must uniquely identify grouping
- **Modifying collection while iterating:** Copy first if needed
- **Not handling negative mods:** (x % k + k) % k

### Optimization Opportunities

- Use tuple instead of string for keys (faster hashing)
- Early termination when answer found
- Use Counter for automatic frequency counting
- Consider if sorting helps (O(n log n) may be acceptable)

### What Interviewers Look For

- Recognition of which hash pattern applies
- Clean, correct implementation
- Understanding of time/space complexity
- Handling of edge cases

## Corner Cases

- **Empty input:** Handle explicitly
- **Single element:** Check if valid result
- **All same elements:** May affect grouping
- **Negative numbers:** Prefix sums and mods need care
- **Target sum of zero:** Check prefix sum logic
- **No valid answer:** Return appropriate default

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Subarray Sum Equals K | Medium | [LeetCode 560](https://leetcode.com/problems/subarray-sum-equals-k) | Prefix sum + hash |
| Group Anagrams | Medium | [LeetCode 49](https://leetcode.com/problems/group-anagrams) | Grouping by key |
| Longest Consecutive | Medium | [LeetCode 128](https://leetcode.com/problems/longest-consecutive-sequence) | Set membership |
| Contiguous Array | Medium | [LeetCode 525](https://leetcode.com/problems/contiguous-array) | 0/1 prefix trick |
| Brick Wall | Medium | [LeetCode 554](https://leetcode.com/problems/brick-wall) | Edge counting |

### Recommended Practice Order

1. Start with Subarray Sum Equals K - master prefix sum pattern
2. Move to Group Anagrams - practice key design
3. Try Longest Consecutive Sequence - creative set usage
4. Challenge yourself with Contiguous Array - combine techniques

## Related Topics

- [Frequency Counting](./06-frequency-counting.md) - Foundation for grouping
- [Two Sum Patterns](./07-two-sum-patterns.md) - Complement lookup
- [Prefix Sum](../02-arrays/05-prefix-sum.md) - Array prefix techniques
- [Sliding Window](../02-arrays/04-sliding-window.md) - Window-based hash problems
