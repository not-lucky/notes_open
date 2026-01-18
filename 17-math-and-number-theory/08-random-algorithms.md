# Random Algorithms

## Overview

Random algorithms use randomness to make decisions during execution. They include randomized algorithms (where randomness improves performance or simplifies logic) and algorithms for generating random outputs (like shuffling or sampling). These techniques are fundamental in statistics, machine learning, system design, and interview problems.

Two classic problems in this category are reservoir sampling (selecting k random elements from a stream of unknown size) and Fisher-Yates shuffle (generating a uniformly random permutation). Both demonstrate how randomness can solve problems that seem impossible otherwise.

In interviews, random algorithms test understanding of probability, ability to prove correctness (why does each element have equal probability?), and practical considerations (seed management, thread safety). Problems often ask you to design data structures with random access or implement sampling with specific constraints.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Fisher-Yates Shuffle | O(n) | O(n) | O(n) | O(1) in-place |
| Reservoir Sampling (k=1) | O(n) | O(n) | O(n) | O(1) |
| Reservoir Sampling (k) | O(n) | O(n) | O(n) | O(k) |
| Random Selection | O(1) | O(1) | O(1) | O(n) storage |
| Random Number Generation | O(1) | O(1) | O(1) | O(1) |

**Analysis:**
- Fisher-Yates processes each element exactly once: O(n)
- Reservoir sampling scans the stream once: O(n), stores only k elements
- Random selection from array is O(1) if we have O(n) space for the array

## Key Concepts

### Fisher-Yates Shuffle
Generates a uniformly random permutation in O(n) time, O(1) space (in-place):
1. For i from n-1 down to 1:
2. Pick random j from 0 to i (inclusive)
3. Swap elements at positions i and j

Each permutation has probability 1/n!, making it perfectly uniform.

### Reservoir Sampling
Select k items uniformly at random from a stream of unknown size:
1. Fill reservoir with first k items
2. For ith item (i > k): with probability k/i, replace a random reservoir item

At any point, each seen item has equal probability of being in the reservoir.

### Probability Proof for Reservoir (k=1)
- 1st element: kept with prob 1/1 × (1-1/2) × (1-1/3) × ... = 1/n
- ith element: kept with prob 1/i × (1-1/(i+1)) × ... = 1/n

All elements have probability 1/n.

## Implementation

```python
import random

def fisher_yates_shuffle(arr: list) -> list:
    """
    Shuffle array in-place using Fisher-Yates algorithm.
    Each permutation has equal probability.

    Args:
        arr: List to shuffle

    Returns:
        The same list, shuffled in-place

    Example:
        >>> random.seed(42)
        >>> fisher_yates_shuffle([1, 2, 3, 4, 5])
        [4, 1, 5, 2, 3]  # Result varies
    """
    n = len(arr)

    for i in range(n - 1, 0, -1):
        # Pick random index from 0 to i (inclusive)
        j = random.randint(0, i)
        # Swap
        arr[i], arr[j] = arr[j], arr[i]

    return arr


def reservoir_sample_one(stream) -> any:
    """
    Reservoir sampling for k=1: select one element uniformly at random
    from a stream of unknown length.

    Each element has probability 1/n of being selected.

    Args:
        stream: Iterable of elements

    Returns:
        One randomly selected element

    Example:
        >>> random.seed(42)
        >>> reservoir_sample_one(range(100))
        81  # Result varies
    """
    result = None

    for i, item in enumerate(stream):
        # With probability 1/(i+1), replace result
        if random.randint(0, i) == 0:
            result = item

    return result


def reservoir_sample_k(stream, k: int) -> list:
    """
    Reservoir sampling: select k elements uniformly at random
    from a stream of unknown length.

    Args:
        stream: Iterable of elements
        k: Number of elements to sample

    Returns:
        List of k randomly selected elements

    Example:
        >>> random.seed(42)
        >>> reservoir_sample_k(range(100), 5)
        [33, 72, 20, 53, 10]  # Result varies
    """
    reservoir = []

    for i, item in enumerate(stream):
        if i < k:
            reservoir.append(item)
        else:
            # With probability k/(i+1), replace random element
            j = random.randint(0, i)
            if j < k:
                reservoir[j] = item

    return reservoir
```

### Variations

```python
import random
from typing import Optional

class RandomizedSet:
    """
    Data structure supporting O(1) insert, remove, and getRandom.
    Classic interview design problem.
    """

    def __init__(self):
        self.val_to_index = {}  # value -> index in array
        self.array = []

    def insert(self, val: int) -> bool:
        """Insert value, return True if new."""
        if val in self.val_to_index:
            return False

        self.val_to_index[val] = len(self.array)
        self.array.append(val)
        return True

    def remove(self, val: int) -> bool:
        """Remove value, return True if existed."""
        if val not in self.val_to_index:
            return False

        # Swap with last element for O(1) removal
        idx = self.val_to_index[val]
        last = self.array[-1]

        self.array[idx] = last
        self.val_to_index[last] = idx

        self.array.pop()
        del self.val_to_index[val]

        return True

    def get_random(self) -> int:
        """Return random element with equal probability."""
        return random.choice(self.array)


class LinkedListRandomNode:
    """
    Return random node value from linked list (reservoir sampling).
    """

    def __init__(self, head):
        self.head = head

    def get_random(self) -> int:
        """Get random value using reservoir sampling."""
        result = self.head.val
        node = self.head.next
        i = 2

        while node:
            if random.randint(1, i) == 1:
                result = node.val
            node = node.next
            i += 1

        return result


def weighted_random_pick(items: list, weights: list) -> any:
    """
    Pick item with probability proportional to its weight.

    Example:
        >>> random.seed(42)
        >>> weighted_random_pick(['a', 'b', 'c'], [1, 2, 3])
        'c'  # 'c' has 50% chance, 'b' has 33%, 'a' has 17%
    """
    # Build cumulative weights
    cumulative = []
    total = 0
    for w in weights:
        total += w
        cumulative.append(total)

    # Binary search for random value
    target = random.random() * total
    left, right = 0, len(cumulative) - 1

    while left < right:
        mid = (left + right) // 2
        if cumulative[mid] < target:
            left = mid + 1
        else:
            right = mid

    return items[left]


def random_point_in_circle(radius: float, x_center: float = 0,
                           y_center: float = 0) -> tuple[float, float]:
    """
    Generate uniformly random point in a circle.
    Uses rejection sampling or polar coordinates with sqrt for radius.
    """
    # Method 1: Rejection sampling
    # while True:
    #     x = random.uniform(-radius, radius)
    #     y = random.uniform(-radius, radius)
    #     if x*x + y*y <= radius*radius:
    #         return (x_center + x, y_center + y)

    # Method 2: Polar coordinates (more efficient)
    r = radius * (random.random() ** 0.5)  # sqrt for uniform area
    theta = random.random() * 2 * 3.14159265359

    x = r * (theta).__cos__() if hasattr(theta, '__cos__') else r * __import__('math').cos(theta)
    y = r * __import__('math').sin(theta)

    return (x_center + x, y_center + y)


def monte_carlo_pi(samples: int = 100000) -> float:
    """
    Estimate pi using Monte Carlo method.
    Ratio of points in circle to total = pi/4
    """
    inside = 0

    for _ in range(samples):
        x = random.random()
        y = random.random()
        if x*x + y*y <= 1:
            inside += 1

    return 4 * inside / samples
```

## Common Patterns

### Pattern 1: Stream Sampling (Reservoir)
**When to use:** Selecting random elements from unknown/infinite stream

**Approach:**
1. For k=1: replace current with probability 1/i
2. For k>1: replace random reservoir element with probability k/i

**Example problems:** Random node in linked list, random from stream

```python
def sample_from_iterator(iterator, k):
    """Generic reservoir sampling from any iterator."""
    return reservoir_sample_k(iterator, k)
```

### Pattern 2: Shuffle for Random Order
**When to use:** Generating random permutations, dealing cards

**Approach:**
1. Use Fisher-Yates for O(n) in-place shuffle
2. Or use `random.shuffle()` which implements the same

**Example problems:** Shuffle array, random dealing

```python
class ShuffleArray:
    def __init__(self, nums):
        self.original = nums[:]
        self.array = nums

    def reset(self):
        self.array = self.original[:]
        return self.array

    def shuffle(self):
        fisher_yates_shuffle(self.array)
        return self.array
```

### Pattern 3: O(1) Random from Collection
**When to use:** Design structure with O(1) insert, remove, getRandom

**Approach:**
1. Use array for O(1) random access
2. Use hashmap for O(1) lookup
3. Swap-with-last trick for O(1) removal

**Example problems:** Insert Delete GetRandom O(1)

### Pattern 4: Weighted Random Selection
**When to use:** Selecting with non-uniform probabilities

**Approach:**
1. Build prefix sum of weights
2. Generate random number in [0, total_weight)
3. Binary search to find corresponding item

**Example problems:** Random pick with weight, lottery

## Interview Tips

### Questions to Ask the Interviewer
- Is the stream finite or infinite?
- Should each element have equal probability?
- Is there a constraint on space (why reservoir sampling matters)?
- Should I use a specific random function or can I use library?

### Common Mistakes to Avoid
- Wrong range in random.randint: use [0, i] not [0, i-1] for Fisher-Yates
- Modifying stream/array while iterating incorrectly
- Not handling edge cases (empty array, k > n for reservoir)
- Using random.random() * n instead of randint for discrete selection

### Optimization Opportunities
- For weighted selection with many queries: precompute prefix sums
- For multiple shuffles: keep copy of original (reset operation)
- For very large k in reservoir: consider approximate algorithms

### What Interviewers Look For
- Understanding of why algorithms produce uniform distribution
- Ability to explain probability (why each element has 1/n chance)
- Correct implementation of random range
- Handling edge cases properly

## Corner Cases

- **Empty input:** Return None or raise error for sampling
- **k > n:** Return all n elements for reservoir sampling
- **k = 0:** Return empty list
- **Single element:** Always selected, shuffle does nothing
- **All same elements:** Still uniform, just looks deterministic
- **Very large stream:** Reservoir sampling maintains O(k) space

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Shuffle an Array | Medium | [LeetCode 384](https://leetcode.com/problems/shuffle-an-array) | Fisher-Yates implementation |
| Linked List Random Node | Medium | [LeetCode 382](https://leetcode.com/problems/linked-list-random-node) | Reservoir sampling k=1 |
| Random Pick with Weight | Medium | [LeetCode 528](https://leetcode.com/problems/random-pick-with-weight) | Weighted selection |
| Insert Delete GetRandom O(1) | Medium | [LeetCode 380](https://leetcode.com/problems/insert-delete-getrandom-o1) | Classic design problem |
| Random Pick Index | Medium | [LeetCode 398](https://leetcode.com/problems/random-pick-index) | Reservoir for duplicates |
| Generate Random Point in a Circle | Medium | [LeetCode 478](https://leetcode.com/problems/generate-random-point-in-a-circle) | Geometric randomness |

### Recommended Practice Order
1. Start with Shuffle an Array to implement Fisher-Yates
2. Move to Linked List Random Node for reservoir sampling
3. Challenge yourself with Insert Delete GetRandom for design

## Related Topics

- [Hashing](../04-hashing/README.md) - Hash maps for O(1) operations
- [Arrays](../02-arrays/README.md) - Array manipulation
- [Linked Lists](../05-linked-lists/README.md) - Stream processing
- [Searching](../12-searching/README.md) - Binary search for weighted selection
