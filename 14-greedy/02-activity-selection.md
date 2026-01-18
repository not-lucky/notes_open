# Activity Selection

## Overview

The Activity Selection Problem is the quintessential greedy algorithm problem. Given a set of activities with start and end times, select the maximum number of non-overlapping activities. This problem demonstrates why greedy works: by always choosing the activity that ends earliest, we leave maximum room for subsequent activities.

This problem has direct real-world applications: scheduling meetings in conference rooms, allocating resources, TV programming, and job scheduling on a single machine. Understanding this problem is foundational because many interval scheduling problems reduce to or extend this pattern.

Activity Selection appears frequently in interviews at companies like Google, Amazon, and Microsoft. It's often a warm-up question that tests your understanding of greedy algorithms and your ability to prove correctness. Variants include weighted activity selection (requires DP) and interval partitioning (Meeting Rooms II).

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Sorting | O(n log n) | O(n log n) | O(n log n) | O(1)-O(n) |
| Selection | O(n) | O(n) | O(n) | O(1) |
| Overall | O(n log n) | O(n log n) | O(n log n) | O(1) |

**Analysis:**
- Sorting dominates the time complexity at O(n log n)
- Selection is a single pass through the sorted activities: O(n)
- If activities are already sorted by end time, it's just O(n)
- Space is O(1) extra if we sort in place and only count (not store) selections

## Key Concepts

### Why Sort by End Time?

The greedy criterion is crucial: sort by end time, not start time or duration.

```
Counter-example for sorting by start time:
Activity A: [0, 100]
Activity B: [1, 2]
Activity C: [3, 4]

Sorting by start time picks A first → only 1 activity
Sorting by end time picks B, C → 2 activities
```

Sorting by end time ensures we always leave the maximum possible time for future activities.

### The Greedy Choice Property

**Claim:** The activity that ends earliest is always part of some optimal solution.

**Proof:** Let S be an optimal solution. Let first(S) be the first activity in S (by start time). Let g be the greedy choice (earliest end time). If g = first(S), done. Otherwise, create S' by replacing first(S) with g. Since g ends no later than first(S), S' is still valid and has the same size. Thus S' is also optimal. ∎

### Exchange Argument Visualization

```
Optimal solution O:  |--A--|     |--B--|  |--C--|
                     ^
Greedy choice g:   |-g-|
                        ^
Since g ends earlier, we can swap:

Modified solution:  |-g-|       |--B--|  |--C--|
                    Still valid! Same count!
```

## Implementation

```python
def activity_selection(activities: list[tuple[int, int]]) -> list[tuple[int, int]]:
    """
    Select maximum number of non-overlapping activities.

    Args:
        activities: List of (start_time, end_time) tuples

    Returns:
        List of selected non-overlapping activities

    Example:
        >>> activity_selection([(1, 4), (3, 5), (0, 6), (5, 7), (8, 9), (5, 9)])
        [(1, 4), (5, 7), (8, 9)]
    """
    if not activities:
        return []

    # Sort by end time (greedy criterion)
    sorted_activities = sorted(activities, key=lambda x: x[1])

    # Always take the first activity (earliest end time)
    selected = [sorted_activities[0]]

    for start, end in sorted_activities[1:]:
        # Take activity if it doesn't overlap with last selected
        if start >= selected[-1][1]:
            selected.append((start, end))

    return selected


def max_activities_count(activities: list[tuple[int, int]]) -> int:
    """
    Return count of maximum non-overlapping activities.

    More memory-efficient when we only need the count.

    Args:
        activities: List of (start_time, end_time) tuples

    Returns:
        Maximum number of non-overlapping activities

    Example:
        >>> max_activities_count([(1, 4), (3, 5), (0, 6), (5, 7), (8, 9)])
        3
    """
    if not activities:
        return 0

    # Sort by end time
    activities.sort(key=lambda x: x[1])

    count = 1
    last_end = activities[0][1]

    for start, end in activities[1:]:
        if start >= last_end:
            count += 1
            last_end = end

    return count
```

### Variations

```python
def activity_selection_with_indices(
    activities: list[tuple[int, int]]
) -> tuple[int, list[int]]:
    """
    Return both count and original indices of selected activities.

    Useful when activities have associated data we need to track.

    Args:
        activities: List of (start_time, end_time) tuples

    Returns:
        Tuple of (count, list of original indices)

    Example:
        >>> activity_selection_with_indices([(1, 4), (3, 5), (0, 6), (5, 7)])
        (2, [0, 3])
    """
    if not activities:
        return 0, []

    # Pair activities with their original indices
    indexed = [(start, end, i) for i, (start, end) in enumerate(activities)]

    # Sort by end time
    indexed.sort(key=lambda x: x[1])

    selected_indices = [indexed[0][2]]
    last_end = indexed[0][1]

    for start, end, idx in indexed[1:]:
        if start >= last_end:
            selected_indices.append(idx)
            last_end = end

    return len(selected_indices), selected_indices


def min_activities_to_remove(activities: list[tuple[int, int]]) -> int:
    """
    Minimum number of intervals to remove for non-overlapping result.

    This is LeetCode 435: Non-overlapping Intervals.
    Answer = total - max_non_overlapping.

    Args:
        activities: List of (start_time, end_time) tuples

    Returns:
        Minimum removals needed

    Example:
        >>> min_activities_to_remove([(1, 2), (2, 3), (3, 4), (1, 3)])
        1
    """
    if not activities:
        return 0

    # Max non-overlapping via greedy
    activities.sort(key=lambda x: x[1])

    count = 1
    last_end = activities[0][1]

    for start, end in activities[1:]:
        if start >= last_end:
            count += 1
            last_end = end

    # Remove = total - kept
    return len(activities) - count
```

## Common Patterns

### Pattern 1: Maximum Non-Overlapping Selection
**When to use:** Select maximum number of intervals that don't overlap

**Approach:**
1. Sort intervals by end time
2. Greedily select each interval that doesn't conflict with the last selected
3. Count or collect selected intervals

**Example problems:** Activity Selection, Non-overlapping Intervals, Maximum Number of Events

### Pattern 2: Minimum Removals for Non-Overlap
**When to use:** Find minimum intervals to remove so remaining don't overlap

**Approach:**
1. Find maximum non-overlapping count using greedy
2. Answer = total intervals - max non-overlapping

**Example problems:** Non-overlapping Intervals, Erase Overlap Intervals

### Pattern 3: Interval Covering
**When to use:** Find minimum number of points/arrows to "cover" all intervals

**Approach:**
1. Sort by end time
2. Place a point at first interval's end
3. Skip intervals covered, place point at next uncovered interval's end

**Example problems:** Minimum Arrows to Burst Balloons, Find Right Interval

## Interview Tips

### Questions to Ask the Interviewer
- Are the activities sorted? (Saves O(n log n) if yes)
- Can activities have the same start/end time?
- Is the end time exclusive or inclusive? (affects >= vs > comparison)
- Should I return the activities or just the count?

### Common Mistakes to Avoid
- **Sorting by start time or duration**: Always sort by end time
- **Using > instead of >=**: Activities that touch (end == start) are usually non-overlapping
- **Modifying input**: May need to preserve original order for indices
- **Forgetting to include first activity**: Initialize count to 1, not 0

### Optimization Opportunities
- If input is already sorted, skip the sort for O(n)
- If only count needed, don't store the actual selections
- For follow-up questions, store indices with activities

### What Interviewers Look For
- **Greedy intuition**: Why end time, not start time?
- **Proof sketch**: Even informal explanation of correctness
- **Clean code**: Sorting + single pass is elegant
- **Edge cases**: Empty input, all overlapping, none overlapping

## Corner Cases

- **Empty input:** Return 0 or empty list
- **Single activity:** Return 1 or that activity
- **All overlapping:** Return 1 (the one that ends earliest)
- **None overlapping:** Return all activities
- **Same end times:** Consistent tie-breaking (typically first one encountered)
- **Zero-length activities:** `(5, 5)` - depends on problem definition

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Non-overlapping Intervals | Medium | [LeetCode 435](https://leetcode.com/problems/non-overlapping-intervals) | Classic, return min removals |
| Minimum Arrows to Burst Balloons | Medium | [LeetCode 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons) | Interval covering variant |
| Merge Intervals | Medium | [LeetCode 56](https://leetcode.com/problems/merge-intervals) | Related interval problem |
| Insert Interval | Medium | [LeetCode 57](https://leetcode.com/problems/insert-interval) | Interval manipulation |
| Meeting Rooms | Easy | [LeetCode 252](https://leetcode.com/problems/meeting-rooms) | Check if any overlap |
| Meeting Rooms II | Medium | [LeetCode 253](https://leetcode.com/problems/meeting-rooms-ii) | Min rooms needed (different pattern) |

### Recommended Practice Order
1. Start with Meeting Rooms (252) to understand overlap detection
2. Move to Non-overlapping Intervals (435) for activity selection
3. Try Minimum Arrows (452) for interval covering
4. Challenge yourself with Meeting Rooms II (253) - different greedy approach

## Related Topics

- [Interval Partitioning](./08-interval-partitioning.md) - Minimum resources for all activities
- [Greedy Introduction](./01-greedy-introduction.md) - Greedy fundamentals
- [Sorting](../11-sorting/README.md) - Often first step in interval problems
- [Dynamic Programming](../13-dynamic-programming/README.md) - For weighted activity selection
