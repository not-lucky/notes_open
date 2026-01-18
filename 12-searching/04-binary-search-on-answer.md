# Binary Search on Answer

## Overview

Binary search on answer is a powerful technique that transforms optimization problems ("find the minimum/maximum value satisfying a condition") into decision problems ("is this value feasible?"). Instead of searching through an array, you search through the space of possible answers, using binary search to find the optimal one.

The key insight is that many optimization problems have a monotonic feasibility function: if value X is achievable, then either all values ≥ X or all values ≤ X are also achievable. This monotonicity enables binary search. You define a range of possible answers, binary search through it, and check feasibility at each midpoint.

This technique appears frequently in technical interviews, especially at senior levels, because it requires recognizing a non-obvious application of binary search. Problems that seem to require complex algorithms often have elegant O(n log(answer_range)) solutions using this approach. Examples include minimizing maximum load, maximizing minimum distance, and finding the smallest capacity needed.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Binary Search on Answer | O(log(range) × check_time) | O(check_space) |

**Analysis:**
- **Range:** The difference between max and min possible answer (e.g., 10^9)
- **log(range):** About 30 iterations for range of 10^9
- **check_time:** Time to verify if a candidate answer is feasible (usually O(n))
- **Total:** Typically O(n log(max_answer)), very efficient

## Key Concepts

### Monotonic Feasibility
The core requirement is that feasibility is monotonic in the answer space:
- **Minimizing:** If answer X works, all larger answers work too. Find minimum feasible.
- **Maximizing:** If answer X works, all smaller answers work too. Find maximum feasible.

This monotonicity means there's a clear boundary between feasible and infeasible values.

### The Three Components
Every binary search on answer problem has:
1. **Answer range:** Lower and upper bounds on the answer (lo, hi)
2. **Feasibility check:** A function `is_feasible(candidate) → bool`
3. **Search direction:** Minimizing or maximizing the feasible answer

### Template: Minimizing the Maximum
"What's the smallest X such that we can satisfy the constraint?"
- Search from lo to hi
- If is_feasible(mid), the answer could be mid or smaller → hi = mid
- Otherwise, need larger → lo = mid + 1
- Answer is lo (first feasible value)

### Template: Maximizing the Minimum
"What's the largest X such that we can satisfy the constraint?"
- Search from lo to hi
- If is_feasible(mid), the answer could be mid or larger → lo = mid
- Otherwise, need smaller → hi = mid - 1
- Careful with mid calculation to avoid infinite loop

## Implementation

```python
from typing import List, Callable

def binary_search_min_answer(lo: int, hi: int,
                              is_feasible: Callable[[int], bool]) -> int:
    """
    Find the minimum value in [lo, hi] that satisfies is_feasible.

    Assumes is_feasible is monotonic: if is_feasible(x) is True,
    then is_feasible(y) is True for all y > x.

    Args:
        lo: Lower bound of answer range
        hi: Upper bound of answer range
        is_feasible: Function that returns True if answer is achievable

    Returns:
        Minimum feasible answer

    Example:
        >>> # Find min x where x >= 5
        >>> binary_search_min_answer(0, 10, lambda x: x >= 5)
        5
    """
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if is_feasible(mid):
            hi = mid  # mid works, try smaller
        else:
            lo = mid + 1  # need larger

    return lo


def binary_search_max_answer(lo: int, hi: int,
                              is_feasible: Callable[[int], bool]) -> int:
    """
    Find the maximum value in [lo, hi] that satisfies is_feasible.

    Assumes is_feasible is monotonic: if is_feasible(x) is True,
    then is_feasible(y) is True for all y < x.

    Args:
        lo: Lower bound of answer range
        hi: Upper bound of answer range
        is_feasible: Function that returns True if answer is achievable

    Returns:
        Maximum feasible answer
    """
    while lo < hi:
        mid = lo + (hi - lo + 1) // 2  # Round up to avoid infinite loop
        if is_feasible(mid):
            lo = mid  # mid works, try larger
        else:
            hi = mid - 1  # need smaller

    return lo


# Example: Koko Eating Bananas (LeetCode 875)
def min_eating_speed(piles: List[int], h: int) -> int:
    """
    Find minimum eating speed to finish all bananas in h hours.

    Example:
        >>> min_eating_speed([3, 6, 7, 11], 8)
        4
    """
    def can_finish(speed: int) -> bool:
        """Check if Koko can eat all bananas at this speed in h hours."""
        hours_needed = 0
        for pile in piles:
            hours_needed += (pile + speed - 1) // speed  # Ceiling division
        return hours_needed <= h

    # Answer range: 1 to max(piles)
    lo, hi = 1, max(piles)

    while lo < hi:
        mid = lo + (hi - lo) // 2
        if can_finish(mid):
            hi = mid
        else:
            lo = mid + 1

    return lo


# Example: Split Array Largest Sum (LeetCode 410)
def split_array(nums: List[int], k: int) -> int:
    """
    Split array into k subarrays to minimize the largest sum.

    Example:
        >>> split_array([7, 2, 5, 10, 8], 2)
        18
    """
    def can_split(max_sum: int) -> bool:
        """Check if we can split into k parts with each part sum <= max_sum."""
        parts = 1
        current_sum = 0

        for num in nums:
            if current_sum + num > max_sum:
                parts += 1
                current_sum = num
                if parts > k:
                    return False
            else:
                current_sum += num

        return True

    # Answer range: max element to sum of all
    lo, hi = max(nums), sum(nums)

    while lo < hi:
        mid = lo + (hi - lo) // 2
        if can_split(mid):
            hi = mid
        else:
            lo = mid + 1

    return lo
```

### Variations

```python
# Example: Capacity to Ship Packages (LeetCode 1011)
def ship_within_days(weights: List[int], days: int) -> int:
    """Find minimum ship capacity to ship all packages in given days."""
    def can_ship(capacity: int) -> bool:
        days_needed = 1
        current_load = 0

        for weight in weights:
            if current_load + weight > capacity:
                days_needed += 1
                current_load = weight
            else:
                current_load += weight

        return days_needed <= days

    lo, hi = max(weights), sum(weights)

    while lo < hi:
        mid = lo + (hi - lo) // 2
        if can_ship(mid):
            hi = mid
        else:
            lo = mid + 1

    return lo


# Example: Magnetic Force Between Two Balls (LeetCode 1552)
def max_distance(positions: List[int], m: int) -> int:
    """Place m balls to maximize minimum distance between any two."""
    positions.sort()

    def can_place(min_dist: int) -> bool:
        count = 1
        last_pos = positions[0]

        for pos in positions[1:]:
            if pos - last_pos >= min_dist:
                count += 1
                last_pos = pos
                if count >= m:
                    return True

        return False

    # Answer range: 1 to max gap
    lo, hi = 1, positions[-1] - positions[0]

    while lo < hi:
        mid = lo + (hi - lo + 1) // 2  # Round up for max search
        if can_place(mid):
            lo = mid
        else:
            hi = mid - 1

    return lo
```

## Common Patterns

### Pattern 1: Minimize Maximum (Load Balancing)
**When to use:** Distribute items to minimize the maximum load on any bucket

**Approach:**
1. Lo = max(single item), Hi = sum(all items)
2. Check: can we distribute with max bucket ≤ mid?
3. Binary search for minimum feasible maximum

**Example problems:** Split Array Largest Sum, Capacity to Ship, Allocate Books

### Pattern 2: Maximize Minimum (Spacing Problems)
**When to use:** Place items to maximize the minimum gap between them

**Approach:**
1. Lo = 1, Hi = max possible gap
2. Check: can we place all items with gaps ≥ mid?
3. Binary search for maximum feasible minimum

**Example problems:** Magnetic Force, Aggressive Cows, Router Placement

### Pattern 3: Find Threshold
**When to use:** Find minimum value satisfying a constraint (time, speed, capacity)

**Approach:**
1. Define answer range based on constraints
2. Check feasibility at midpoint
3. Binary search to find threshold

**Example problems:** Koko Eating Bananas, Minimum Speed to Arrive on Time

## Interview Tips

### Questions to Ask the Interviewer
- What are the constraints on the answer range?
- Are there precision requirements (for floating point)?
- Can any single item exceed the threshold (infeasible case)?
- Should I return -1 if no solution exists?

### Common Mistakes to Avoid
- **Wrong answer range:** Ensure lo and hi cover all possible answers
- **Infinite loop in max search:** Use `mid = lo + (hi - lo + 1) // 2` when doing lo = mid
- **Off-by-one in feasibility:** Be precise about <= vs <
- **Not handling impossible cases:** Check if max(single_item) can fit

### Optimization Opportunities
- Narrow the initial range with quick bounds analysis
- Early termination if you find exact match (lo == hi after update)
- Combine with greedy for faster feasibility checks

### What Interviewers Look For
- Recognizing when binary search on answer applies
- Correctly setting up the answer range
- Writing a clean, correct feasibility function
- Handling the minimize vs maximize distinction

## Corner Cases

- **Single element:** Answer is often that element itself
- **All elements equal:** Answer might be trivial
- **K equals array length:** Each element in its own bucket
- **K equals 1:** Answer is sum of all elements
- **Floating point answers:** Use epsilon for convergence
- **Large ranges (10^9):** Still O(30) iterations due to log

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Koko Eating Bananas | Medium | [LeetCode 875](https://leetcode.com/problems/koko-eating-bananas) | Classic min threshold |
| Capacity to Ship Packages | Medium | [LeetCode 1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days) | Minimize maximum |
| Split Array Largest Sum | Hard | [LeetCode 410](https://leetcode.com/problems/split-array-largest-sum) | Minimize maximum |
| Magnetic Force | Medium | [LeetCode 1552](https://leetcode.com/problems/magnetic-force-between-two-balls) | Maximize minimum |
| Minimum Time to Complete Trips | Medium | [LeetCode 2187](https://leetcode.com/problems/minimum-time-to-complete-trips) | Find minimum time |
| Minimize Max Distance to Gas Station | Hard | [LeetCode 774](https://leetcode.com/problems/minimize-max-distance-to-gas-station) | Floating point answer |
| Find the Smallest Divisor | Medium | [LeetCode 1283](https://leetcode.com/problems/find-the-smallest-divisor-given-a-threshold) | Minimize with ceiling |

### Recommended Practice Order
1. Start with Koko Eating Bananas (clean template application)
2. Do Capacity to Ship Packages (similar structure)
3. Practice Split Array Largest Sum (classic hard)
4. Try Magnetic Force for maximize pattern

## Related Topics

- [Binary Search](./02-binary-search.md) - Foundation algorithm
- [Binary Search Variants](./03-binary-search-variants.md) - Related search techniques
- [Greedy Algorithms](../14-greedy/README.md) - Often used in feasibility checks
- [Dynamic Programming](../13-dynamic-programming/README.md) - Alternative for some problems
