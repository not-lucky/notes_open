# DP with Bitmask

## Overview

Bitmask DP uses binary numbers to represent subsets of a small set of elements. Each bit in the mask corresponds to whether an element is included (1) or excluded (0). This technique is powerful for problems involving small sets (typically n ≤ 20) where we need to track which elements have been used.

The key insight is that a subset of n elements can be represented as an integer from 0 to 2^n - 1. Operations like checking membership, adding, or removing elements become simple bit operations, making the DP both elegant and efficient.

Bitmask DP is essential for competitive programming and appears in technical interviews for problems like the traveling salesman problem, assignment problems, and subset enumeration where the set is small but the combinatorics are complex.

## Time and Space Complexity

| Typical Structure | Time | Space | Notes |
|-------------------|------|-------|-------|
| All subsets | O(2^n × n) | O(2^n) | Process each subset |
| TSP-like | O(2^n × n²) | O(2^n × n) | Subset + last element |
| Subset assignment | O(2^n × n) | O(2^n) | Assign items to groups |

**Analysis:**
- 2^n subsets, each processed in O(n) or O(n²)
- n must be small (typically ≤ 20 for O(2^n))
- At n = 20: 2^20 ≈ 1 million states
- At n = 24: 2^24 ≈ 16 million (often too slow)

## Key Concepts

### Bit Manipulation Basics

```python
# Check if bit i is set (element i is in subset)
is_set = (mask >> i) & 1
is_set = mask & (1 << i)

# Set bit i (add element i)
new_mask = mask | (1 << i)

# Clear bit i (remove element i)
new_mask = mask & ~(1 << i)

# Toggle bit i
new_mask = mask ^ (1 << i)

# Count set bits (subset size)
count = bin(mask).count('1')
# Or: count = mask.bit_count()  # Python 3.10+

# Iterate over all subsets
for mask in range(1 << n):
    # mask represents a subset

# Iterate over set bits
temp = mask
while temp:
    lowest_bit = temp & (-temp)  # Isolate lowest set bit
    i = lowest_bit.bit_length() - 1  # Index of that bit
    temp &= (temp - 1)  # Clear lowest set bit
```

### Subset Iteration Patterns

```python
# Iterate over all subsets of a mask
subset = mask
while subset:
    # Process subset
    subset = (subset - 1) & mask

# Include empty subset
subset = mask
while True:
    # Process subset
    if subset == 0:
        break
    subset = (subset - 1) & mask
```

### State Definition

Common state patterns:
- `dp[mask]` = answer for subset represented by mask
- `dp[mask][i]` = answer for subset + some additional info (like last element)
- `dp[mask][j]` = answer for subset with j items assigned

## Implementation

### Traveling Salesman Problem (TSP)

```python
def tsp(dist: list[list[int]]) -> int:
    """
    Find minimum cost to visit all cities exactly once and return to start.

    dp[mask][i] = min cost to visit cities in mask, ending at city i

    Time: O(2^n × n²)
    Space: O(2^n × n)
    """
    n = len(dist)
    INF = float('inf')

    # dp[mask][i] = min cost to reach state where:
    # - visited cities = mask
    # - currently at city i
    dp = [[INF] * n for _ in range(1 << n)]
    dp[1][0] = 0  # Start at city 0

    for mask in range(1 << n):
        for last in range(n):
            if dp[mask][last] == INF:
                continue
            if not (mask & (1 << last)):
                continue

            # Try visiting each unvisited city
            for next_city in range(n):
                if mask & (1 << next_city):
                    continue  # Already visited

                new_mask = mask | (1 << next_city)
                new_cost = dp[mask][last] + dist[last][next_city]
                dp[new_mask][next_city] = min(dp[new_mask][next_city], new_cost)

    # Return to city 0
    full_mask = (1 << n) - 1
    return min(dp[full_mask][i] + dist[i][0] for i in range(n))
```

### Shortest Superstring (TSP Variant)

```python
def shortest_superstring(words: list[str]) -> str:
    """
    Find shortest string containing all words as substrings.
    This is essentially TSP where "distance" is overlap.

    Time: O(2^n × n²)
    Space: O(2^n × n)
    """
    n = len(words)

    # Precompute overlap[i][j] = how much words[j] overlaps at end of words[i]
    def get_overlap(a: str, b: str) -> int:
        max_overlap = min(len(a), len(b))
        for k in range(max_overlap, 0, -1):
            if a[-k:] == b[:k]:
                return k
        return 0

    overlap = [[0] * n for _ in range(n)]
    for i in range(n):
        for j in range(n):
            if i != j:
                overlap[i][j] = get_overlap(words[i], words[j])

    # dp[mask][i] = (min extra chars, parent mask, parent last)
    INF = float('inf')
    dp = [[INF] * n for _ in range(1 << n)]
    parent = [[(-1, -1)] * n for _ in range(1 << n)]

    for i in range(n):
        dp[1 << i][i] = len(words[i])

    for mask in range(1, 1 << n):
        for last in range(n):
            if dp[mask][last] == INF:
                continue
            if not (mask & (1 << last)):
                continue

            for next_word in range(n):
                if mask & (1 << next_word):
                    continue

                new_mask = mask | (1 << next_word)
                new_cost = dp[mask][last] + len(words[next_word]) - overlap[last][next_word]

                if new_cost < dp[new_mask][next_word]:
                    dp[new_mask][next_word] = new_cost
                    parent[new_mask][next_word] = (mask, last)

    # Find best ending
    full_mask = (1 << n) - 1
    best_last = min(range(n), key=lambda i: dp[full_mask][i])

    # Reconstruct path
    path = []
    mask, last = full_mask, best_last
    while mask:
        path.append(last)
        mask, last = parent[mask][last]
    path.reverse()

    # Build result
    result = [words[path[0]]]
    for i in range(1, len(path)):
        prev, curr = path[i - 1], path[i]
        result.append(words[curr][overlap[prev][curr]:])

    return ''.join(result)
```

### Minimum XOR Sum of Two Arrays

```python
def min_xor_sum(nums1: list[int], nums2: list[int]) -> int:
    """
    Rearrange nums2 to minimize sum of nums1[i] XOR nums2[i].
    This is an assignment problem.

    dp[mask] = min XOR sum when positions in mask of nums2 are used

    Time: O(2^n × n)
    Space: O(2^n)
    """
    n = len(nums1)
    INF = float('inf')

    # dp[mask] = min XOR sum for first popcount(mask) elements of nums1
    dp = [INF] * (1 << n)
    dp[0] = 0

    for mask in range(1 << n):
        if dp[mask] == INF:
            continue

        # How many nums1 elements have we assigned?
        i = bin(mask).count('1')

        if i >= n:
            continue

        # Try assigning each unused nums2[j] to nums1[i]
        for j in range(n):
            if mask & (1 << j):
                continue

            new_mask = mask | (1 << j)
            dp[new_mask] = min(dp[new_mask], dp[mask] + (nums1[i] ^ nums2[j]))

    return dp[(1 << n) - 1]
```

### Maximum Students Taking Exam (Row Bitmask)

```python
def max_students(seats: list[list[str]]) -> int:
    """
    Place students in seats (no cheating: can't sit adjacent or diagonal).
    Seats[i][j] = '.' (valid) or '#' (broken).

    Use bitmask for each row's seating arrangement.

    Time: O(m × 4^n) where m = rows, n = cols
    Space: O(2^n)
    """
    m, n = len(seats), len(seats[0])

    # Convert each row to valid seat mask
    valid_mask = []
    for row in seats:
        mask = 0
        for j, c in enumerate(row):
            if c == '.':
                mask |= (1 << j)
        valid_mask.append(mask)

    def count_bits(x):
        return bin(x).count('1')

    def no_adjacent(mask):
        """Check no two adjacent bits are set."""
        return (mask & (mask >> 1)) == 0

    # Generate all valid seating patterns for each row
    def valid_patterns(row_mask):
        patterns = []
        for mask in range(1 << n):
            if (mask & row_mask) == mask and no_adjacent(mask):
                patterns.append(mask)
        return patterns

    # dp[mask] = max students with prev row having pattern 'mask'
    dp = {0: 0}

    for i in range(m):
        new_dp = {}
        patterns = valid_patterns(valid_mask[i])

        for curr in patterns:
            curr_count = count_bits(curr)

            for prev, prev_count in dp.items():
                # Check no diagonal cheating
                if (curr & (prev >> 1)) or (curr & (prev << 1)):
                    continue

                total = prev_count + curr_count
                if curr not in new_dp or new_dp[curr] < total:
                    new_dp[curr] = total

        dp = new_dp if new_dp else {0: 0}

    return max(dp.values())
```

### Number of Ways to Wear Different Hats

```python
def number_ways(hats: list[list[int]]) -> int:
    """
    n people, 40 hats. Each person has preferred hats.
    Count ways to assign distinct hats.

    Key insight: DP over people (small) not hats (large).
    dp[mask] = ways to satisfy people in mask

    Time: O(40 × 2^n)
    Space: O(2^n)
    """
    MOD = 10**9 + 7
    n = len(hats)

    # hat_to_people[h] = list of people who like hat h
    hat_to_people = [[] for _ in range(41)]
    for person, person_hats in enumerate(hats):
        for h in person_hats:
            hat_to_people[h].append(person)

    # dp[mask] = ways to satisfy people in mask
    dp = [0] * (1 << n)
    dp[0] = 1

    for hat in range(1, 41):
        # Process in reverse to avoid reusing same hat
        for mask in range((1 << n) - 1, -1, -1):
            for person in hat_to_people[hat]:
                if not (mask & (1 << person)):
                    # Give hat to this person
                    new_mask = mask | (1 << person)
                    dp[new_mask] = (dp[new_mask] + dp[mask]) % MOD

    return dp[(1 << n) - 1]
```

## Common Patterns

### Pattern 1: Subset DP

**When to use:** Compute answer for all subsets

**Approach:**
1. dp[mask] = answer for subset represented by mask
2. Iterate mask from 0 to 2^n - 1
3. For each mask, consider adding elements

**Example problems:** Min XOR Sum, Partition to K Equal Subsets

### Pattern 2: TSP / Path DP

**When to use:** Visit all nodes with some optimization

**Approach:**
1. dp[mask][last] = answer for visiting mask, ending at last
2. For each state, try extending to unvisited nodes
3. Often return to start at the end

**Example problems:** TSP, Shortest Superstring

### Pattern 3: Row-by-Row Bitmask

**When to use:** Grid DP with row constraints

**Approach:**
1. dp[row_mask] = answer for current row having pattern mask
2. Validate against previous row mask
3. Process row by row

**Example problems:** Max Students, Cherry Pickup

## Interview Tips

### Questions to Ask the Interviewer
- What's the maximum n? (Determines if bitmask DP is feasible)
- Can elements be reused or is each used once?
- Is order important (permutation vs combination)?

### Common Mistakes to Avoid
- **n too large:** 2^25 is too slow, ensure n ≤ 20ish
- **Wrong bit operations:** Double-check AND, OR, XOR, NOT
- **Off-by-one in bit indexing:** Bit 0 is rightmost
- **Not handling empty subset:** mask = 0 is valid

### Optimization Opportunities
- Use `__builtin_popcount` or `bit_count()` for population count
- Precompute valid subsets to reduce inner loop
- Use 32-bit integers when n ≤ 32

### What Interviewers Look For
- Recognition that bitmask DP applies
- Clean bit manipulation code
- Understanding of time/space complexity
- Handling edge cases (empty set, full set)

## Corner Cases

- **n = 0:** Empty set, usually return 0 or 1
- **n = 1:** Single element, trivial
- **Full mask (all 1s):** 2^n - 1
- **Empty mask (all 0s):** 0
- **Single bit set:** 1 << i

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Shortest Path Visiting All Nodes | Hard | [LeetCode 847](https://leetcode.com/problems/shortest-path-visiting-all-nodes) | TSP variant |
| Find the Shortest Superstring | Hard | [LeetCode 943](https://leetcode.com/problems/find-the-shortest-superstring) | TSP on strings |
| Minimum XOR Sum | Hard | [LeetCode 1879](https://leetcode.com/problems/minimum-xor-sum-of-two-arrays) | Assignment |
| Maximum Students Taking Exam | Hard | [LeetCode 1349](https://leetcode.com/problems/maximum-students-taking-exam) | Row bitmask |
| Number of Ways to Wear Hats | Hard | [LeetCode 1434](https://leetcode.com/problems/number-of-ways-to-wear-different-hats-to-each-other) | Count ways |

### Recommended Practice Order
1. Minimum XOR Sum - basic bitmask assignment
2. Shortest Path Visiting All Nodes - TSP variant
3. Maximum Students - row bitmask
4. Find Shortest Superstring - complex TSP

## Related Topics

- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
- [Partition Problems](./17-partition-problems.md) - Some use bitmask
- [Backtracking](../15-backtracking/README.md) - Alternative for subset problems
