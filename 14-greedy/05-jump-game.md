# Jump Game

## Overview

The Jump Game problems are classic greedy algorithm challenges. In Jump Game I, you determine if you can reach the last index from the first. In Jump Game II, you find the minimum number of jumps needed. Both demonstrate how greedy thinking—tracking the farthest reachable position—leads to elegant O(n) solutions.

These problems illustrate the power of greedy algorithms for reachability and optimization. The key insight is that we don't need to try every possible path; instead, tracking the maximum reach at each step captures all necessary information about what's possible.

Jump Game problems are interview favorites at companies like Google, Meta, and Amazon. They test your ability to recognize greedy patterns, avoid over-complicating with DP, and write clean, efficient code. The progression from I to II also tests your ability to extend solutions.

## Time and Space Complexity

| Problem | Approach | Time | Space |
|---------|----------|------|-------|
| Jump Game I | Greedy | O(n) | O(1) |
| Jump Game II | Greedy | O(n) | O(1) |
| Jump Game I | DP | O(n²) | O(n) |
| Jump Game II | BFS | O(n²) | O(n) |

**Analysis:**
- Greedy solutions are optimal: single pass, constant space
- DP/BFS solutions exist but are slower and unnecessary
- The greedy insight: track farthest reachable position

## Key Concepts

### Maximum Reach Tracking

The core insight: at each position, update the farthest index we can reach.

```
nums = [2, 3, 1, 1, 4]

Position 0: can reach up to 0 + 2 = 2
Position 1: can reach up to 1 + 3 = 4 (new max!)
Position 2: can reach up to 2 + 1 = 3 (doesn't improve)
...

If max_reach >= last_index at any point, answer is True.
```

### Greedy Choice for Jump Game I

**Greedy property:** If we can reach position i, we can reach all positions j < i.

Therefore, we just need to track the farthest we can reach. If at any position our reach is less than our current position, we're stuck.

### BFS Analogy for Jump Game II

Think of Jump Game II as BFS on a graph where:
- Each position is a node
- Edges connect position i to positions [i+1, i+nums[i]]
- Find shortest path from 0 to n-1

Greedy works because BFS explores level by level, and our "level" is all positions reachable with the same number of jumps.

## Implementation

```python
def can_jump(nums: list[int]) -> bool:
    """
    Jump Game I: Can you reach the last index?

    Track the farthest reachable position. If current position
    exceeds max reach, we're stuck.

    Args:
        nums: Array where nums[i] is max jump length at position i

    Returns:
        True if last index is reachable

    Example:
        >>> can_jump([2, 3, 1, 1, 4])
        True
        >>> can_jump([3, 2, 1, 0, 4])
        False
    """
    max_reach = 0

    for i, jump in enumerate(nums):
        # Can't reach current position
        if i > max_reach:
            return False

        # Update farthest reachable
        max_reach = max(max_reach, i + jump)

        # Early exit: can already reach end
        if max_reach >= len(nums) - 1:
            return True

    return True


def jump(nums: list[int]) -> int:
    """
    Jump Game II: Minimum jumps to reach last index.

    Use greedy BFS: track current level boundary and next level boundary.
    Each time we pass the current boundary, we've made a jump.

    Args:
        nums: Array where nums[i] is max jump length at position i

    Returns:
        Minimum number of jumps to reach last index

    Example:
        >>> jump([2, 3, 1, 1, 4])
        2
        >>> jump([2, 3, 0, 1, 4])
        2
    """
    n = len(nums)
    if n <= 1:
        return 0

    jumps = 0
    current_end = 0  # End of current jump range
    farthest = 0     # Farthest reachable from current range

    # Don't need to process the last element
    for i in range(n - 1):
        # Update farthest we can reach from this position
        farthest = max(farthest, i + nums[i])

        # Reached end of current jump range, must jump
        if i == current_end:
            jumps += 1
            current_end = farthest

            # Optimization: can already reach the end
            if current_end >= n - 1:
                break

    return jumps
```

### Alternative Implementations

```python
def can_jump_backward(nums: list[int]) -> bool:
    """
    Jump Game I: Backward greedy approach.

    Work backwards: find if we can reach position 0.
    Track the leftmost "good" position that can reach the end.

    Args:
        nums: Array where nums[i] is max jump length at position i

    Returns:
        True if last index is reachable

    Example:
        >>> can_jump_backward([2, 3, 1, 1, 4])
        True
    """
    good_position = len(nums) - 1

    for i in range(len(nums) - 2, -1, -1):
        if i + nums[i] >= good_position:
            good_position = i

    return good_position == 0


def jump_with_path(nums: list[int]) -> tuple[int, list[int]]:
    """
    Jump Game II with actual path reconstruction.

    Track not just jump count but where we jumped from.

    Args:
        nums: Array where nums[i] is max jump length at position i

    Returns:
        Tuple of (minimum jumps, list of positions jumped to)

    Example:
        >>> jump_with_path([2, 3, 1, 1, 4])
        (2, [0, 1, 4])
    """
    n = len(nums)
    if n <= 1:
        return 0, [0] if n == 1 else []

    # Track which position gives farthest reach in each range
    path = [0]
    current_end = 0
    farthest = 0
    next_jump_from = 0

    for i in range(n - 1):
        if i + nums[i] > farthest:
            farthest = i + nums[i]
            next_jump_from = i

        if i == current_end:
            path.append(next_jump_from)
            current_end = farthest

            if current_end >= n - 1:
                break

    # Add final position
    if path[-1] != n - 1:
        path.append(n - 1)

    return len(path) - 1, path
```

### Jump Game Variations

```python
def min_jumps_to_reach_value(nums: list[int], target: int) -> int:
    """
    Jump Game variant: minimum jumps to reach a specific value.

    Similar to Jump Game II but target is a value, not position.

    Args:
        nums: Array of jump lengths
        target: Value to find and reach

    Returns:
        Minimum jumps to reach any occurrence of target, or -1
    """
    n = len(nums)
    target_positions = {i for i, x in enumerate(nums) if x == target}

    if 0 in target_positions:
        return 0

    jumps = 0
    current_end = 0
    farthest = 0

    for i in range(n):
        if i > farthest:
            return -1  # Can't reach here

        farthest = max(farthest, i + nums[i])

        if i == current_end:
            jumps += 1
            current_end = farthest

            # Check if any target is reachable
            for pos in target_positions:
                if pos <= current_end:
                    return jumps

    return -1
```

## Common Patterns

### Pattern 1: Reachability Check
**When to use:** Can we reach a destination from source?

**Approach:**
1. Track maximum reachable position
2. At each step, check if current position is reachable
3. Update maximum reach

**Example problems:** Jump Game I, Frog Jump, Stone Game

### Pattern 2: Minimum Steps to Reach
**When to use:** Find minimum steps/jumps to reach destination

**Approach:**
1. Track current level boundary (BFS-style)
2. Track farthest reachable from current level
3. Increment count when crossing boundary

**Example problems:** Jump Game II, Minimum Taps to Water Garden

### Pattern 3: Maximum Reachable Position
**When to use:** How far can we get with limited resources?

**Approach:**
1. Track farthest reachable position
2. May need to track resources consumed
3. Return final maximum reach

**Example problems:** Gas Station, Furthest Building You Can Reach

## Interview Tips

### Questions to Ask the Interviewer
- Can nums contain zeros? (Yes, that's the challenge)
- Is reaching the last index guaranteed possible? (For Jump II, usually yes)
- Can I modify the input array?
- What about empty array or single element?

### Common Mistakes to Avoid
- **Trying DP first**: Greedy is cleaner and faster for these problems
- **Off-by-one errors**: Carefully handle array bounds
- **Missing early termination**: Can often return early once end is reachable
- **Confusing Jump I and II**: I is reachability, II is minimum jumps

### Optimization Opportunities
- Early exit when farthest >= n-1
- For Jump I, backward greedy can be cleaner
- Avoid unnecessary iterations past the goal

### What Interviewers Look For
- **Recognizing greedy pattern**: Not trying DP or BFS first
- **Clean implementation**: Tracking only necessary state
- **Correctness**: Handling zero jumps, edge cases
- **Extending to Jump II**: Building on Jump I solution

## Corner Cases

- **Empty array:** Return True for I, 0 for II
- **Single element:** Already at end, return True/0
- **First element is 0:** Can't move, return False for I
- **All zeros except first:** Depends on first element's reach
- **Very large jumps:** Should handle without overflow

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Jump Game | Medium | [LeetCode 55](https://leetcode.com/problems/jump-game) | Classic greedy reachability |
| Jump Game II | Medium | [LeetCode 45](https://leetcode.com/problems/jump-game-ii) | Minimum jumps |
| Jump Game III | Medium | [LeetCode 1306](https://leetcode.com/problems/jump-game-iii) | BFS/DFS variant |
| Jump Game IV | Hard | [LeetCode 1345](https://leetcode.com/problems/jump-game-iv) | BFS with value jumps |
| Jump Game V | Hard | [LeetCode 1340](https://leetcode.com/problems/jump-game-v) | DP on sorted heights |
| Frog Jump | Hard | [LeetCode 403](https://leetcode.com/problems/frog-jump) | Variable jump sizes |

### Recommended Practice Order
1. Start with Jump Game (55) for basic reachability
2. Move to Jump Game II (45) for minimum jumps
3. Try Jump Game III (1306) for BFS variant
4. Challenge yourself with Frog Jump (403) for variable jumps

## Related Topics

- [Greedy Introduction](./01-greedy-introduction.md) - Greedy algorithm fundamentals
- [Gas Station](./06-gas-station.md) - Similar circular reachability
- [BFS/DFS](../10-graphs/README.md) - Alternative approach for variants
- [Dynamic Programming](../13-dynamic-programming/README.md) - When greedy doesn't work
