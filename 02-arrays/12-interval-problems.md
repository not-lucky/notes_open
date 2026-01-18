# Interval Problems

## Overview

Interval problems deal with ranges represented as pairs [start, end]. Common operations include merging overlapping intervals, inserting new intervals, finding intersections, and scheduling. These problems appear frequently in interviews and often require sorting followed by a greedy approach.

The key insight for interval problems is that after sorting by start time, you can process intervals sequentially with simple rules: if the current interval overlaps with the previous one, merge them; otherwise, start a new group. This greedy approach works because sorting ensures you never need to look backward.

Interval problems model real-world scenarios like meeting room scheduling, time slot allocation, and range queries, making them practical and commonly tested.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Merge intervals | O(n log n) | O(n) |
| Insert interval | O(n) | O(n) |
| Interval intersection | O(m + n) | O(min(m, n)) |
| Meeting rooms (overlap check) | O(n log n) | O(1) |
| Meeting rooms II (min rooms) | O(n log n) | O(n) |

**Analysis:**
- Sorting dominates: O(n log n)
- Merging/processing is O(n) after sorting
- Space is O(n) for result or intermediate storage

## Key Concepts

### Interval Representation

```python
# Intervals are typically [start, end] pairs
interval = [1, 5]  # From time 1 to time 5

# List of intervals
intervals = [[1, 3], [2, 6], [8, 10]]

# Access
start, end = interval[0], interval[1]
```

### Overlap Detection

```python
def overlaps(a: list, b: list) -> bool:
    """
    Check if intervals a and b overlap.

    They overlap if a.start <= b.end AND b.start <= a.end
    """
    return a[0] <= b[1] and b[0] <= a[1]

def overlap_length(a: list, b: list) -> int:
    """Return length of overlap, or 0 if no overlap."""
    if not overlaps(a, b):
        return 0
    return min(a[1], b[1]) - max(a[0], b[0])
```

### Merging Two Intervals

```python
def merge_two(a: list, b: list) -> list:
    """Merge two overlapping intervals."""
    return [min(a[0], b[0]), max(a[1], b[1])]
```

### Sorting Strategy

```python
# Sort by start time (default for intervals)
intervals.sort(key=lambda x: x[0])

# Sort by end time (for certain greedy problems)
intervals.sort(key=lambda x: x[1])

# Sort by start, then by end (tiebreaker)
intervals.sort(key=lambda x: (x[0], x[1]))
```

## Implementation

```python
def merge_intervals(intervals: list) -> list:
    """
    Merge all overlapping intervals.

    Args:
        intervals: List of [start, end] pairs

    Returns:
        List of non-overlapping intervals

    Example:
        >>> merge_intervals([[1,3],[2,6],[8,10],[15,18]])
        [[1, 6], [8, 10], [15, 18]]
    """
    if not intervals:
        return []

    # Sort by start time
    intervals.sort(key=lambda x: x[0])

    merged = [intervals[0]]

    for current in intervals[1:]:
        last = merged[-1]

        if current[0] <= last[1]:  # Overlapping
            last[1] = max(last[1], current[1])  # Extend end
        else:  # Non-overlapping
            merged.append(current)

    return merged


def insert_interval(intervals: list, new_interval: list) -> list:
    """
    Insert new interval and merge if necessary.

    Intervals are already sorted and non-overlapping.
    """
    result = []
    i = 0
    n = len(intervals)

    # Add all intervals that end before new interval starts
    while i < n and intervals[i][1] < new_interval[0]:
        result.append(intervals[i])
        i += 1

    # Merge overlapping intervals with new interval
    while i < n and intervals[i][0] <= new_interval[1]:
        new_interval = [
            min(new_interval[0], intervals[i][0]),
            max(new_interval[1], intervals[i][1])
        ]
        i += 1

    result.append(new_interval)

    # Add remaining intervals
    while i < n:
        result.append(intervals[i])
        i += 1

    return result


def interval_intersection(A: list, B: list) -> list:
    """
    Find intersection of two lists of intervals.

    Both lists are sorted and non-overlapping within themselves.
    """
    result = []
    i, j = 0, 0

    while i < len(A) and j < len(B):
        # Find overlap
        start = max(A[i][0], B[j][0])
        end = min(A[i][1], B[j][1])

        if start <= end:
            result.append([start, end])

        # Move pointer for interval that ends first
        if A[i][1] < B[j][1]:
            i += 1
        else:
            j += 1

    return result
```

### Meeting Room Problems

```python
def can_attend_meetings(intervals: list) -> bool:
    """
    Can a person attend all meetings? (No overlaps)
    """
    if not intervals:
        return True

    intervals.sort(key=lambda x: x[0])

    for i in range(1, len(intervals)):
        if intervals[i][0] < intervals[i - 1][1]:
            return False  # Overlap found

    return True


def min_meeting_rooms(intervals: list) -> int:
    """
    Minimum meeting rooms required.

    Use min-heap to track end times of ongoing meetings.
    """
    import heapq

    if not intervals:
        return 0

    intervals.sort(key=lambda x: x[0])

    # Min-heap of end times
    rooms = []
    heapq.heappush(rooms, intervals[0][1])

    for start, end in intervals[1:]:
        if rooms[0] <= start:
            # Reuse room (meeting ended)
            heapq.heappop(rooms)

        heapq.heappush(rooms, end)

    return len(rooms)


def min_meeting_rooms_sweep_line(intervals: list) -> int:
    """
    Alternative approach using sweep line / event counting.
    """
    events = []

    for start, end in intervals:
        events.append((start, 1))   # Meeting starts
        events.append((end, -1))    # Meeting ends

    events.sort()

    max_rooms = current_rooms = 0

    for _, delta in events:
        current_rooms += delta
        max_rooms = max(max_rooms, current_rooms)

    return max_rooms
```

### Non-Overlapping Intervals

```python
def erase_overlap_intervals(intervals: list) -> int:
    """
    Minimum intervals to remove to make rest non-overlapping.

    Greedy: sort by end time, always keep interval that ends earliest.
    """
    if not intervals:
        return 0

    # Sort by end time
    intervals.sort(key=lambda x: x[1])

    removals = 0
    last_end = intervals[0][1]

    for i in range(1, len(intervals)):
        if intervals[i][0] < last_end:
            # Overlap - remove current (keep earlier ending)
            removals += 1
        else:
            last_end = intervals[i][1]

    return removals


def max_non_overlapping(intervals: list) -> int:
    """
    Maximum number of non-overlapping intervals.

    Same as above: count kept intervals instead of removals.
    """
    if not intervals:
        return 0

    intervals.sort(key=lambda x: x[1])

    count = 1
    last_end = intervals[0][1]

    for i in range(1, len(intervals)):
        if intervals[i][0] >= last_end:
            count += 1
            last_end = intervals[i][1]

    return count
```

## Common Patterns

### Pattern 1: Sort and Merge

**When to use:** Combine overlapping intervals

**Approach:**
1. Sort by start time
2. Iterate, merging into last interval if overlap
3. Add new interval if no overlap

**Example problems:** Merge Intervals, Insert Interval

### Pattern 2: Sort by End Time

**When to use:** Maximize non-overlapping selection

**Approach:**
1. Sort by end time (greedy choice)
2. Keep intervals that start after last kept interval ends
3. Count or collect selected intervals

**Example problems:** Non-overlapping Intervals, Activity Selection

### Pattern 3: Sweep Line / Event Processing

**When to use:** Track concurrent intervals, find max overlap

**Approach:**
1. Create events: (time, +1) for start, (time, -1) for end
2. Sort events by time
3. Process events, tracking running count

**Example problems:** Meeting Rooms II, Maximum Population

```python
def max_concurrent_events(intervals: list) -> int:
    """Find maximum number of concurrent events."""
    events = []
    for start, end in intervals:
        events.append((start, 1))
        events.append((end, -1))

    events.sort()

    max_concurrent = current = 0
    for _, delta in events:
        current += delta
        max_concurrent = max(max_concurrent, current)

    return max_concurrent
```

## Interview Tips

### Questions to Ask the Interviewer

- "Are intervals inclusive or exclusive at endpoints?" ([1,5] includes both 1 and 5?)
- "Are intervals already sorted?" (May save sorting step)
- "Can intervals have the same start time?"
- "Are there negative times?" (Usually doesn't matter, but clarify)

### Common Mistakes to Avoid

- **Forgetting to sort:** Most solutions require sorted intervals
- **Wrong sort key:** Start time for merging, end time for selection
- **Off-by-one at boundaries:** [1,5] and [5,10] - do they overlap?
- **Not handling empty input:** Check for empty list

### Optimization Opportunities

- **In-place merge:** Modify input array if allowed
- **Binary search insert:** For maintaining sorted intervals
- **Segment trees:** For dynamic interval problems

### What Interviewers Look For

- Recognizing interval pattern quickly
- Choosing correct sorting criterion
- Clean merge logic with proper boundary handling
- Understanding sweep line for concurrent events

## Corner Cases

- **Empty list:** Return appropriate default
- **Single interval:** Usually trivial
- **All overlapping:** Merge into one
- **No overlapping:** Return original list
- **Same start times:** Handle tiebreakers correctly
- **Zero-length intervals:** [5, 5] - point interval

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Merge Intervals | Medium | [LeetCode 56](https://leetcode.com/problems/merge-intervals) | Classic merge |
| Insert Interval | Medium | [LeetCode 57](https://leetcode.com/problems/insert-interval) | Insert and merge |
| Non-overlapping Intervals | Medium | [LeetCode 435](https://leetcode.com/problems/non-overlapping-intervals) | Sort by end |
| Meeting Rooms | Easy | [LeetCode 252](https://leetcode.com/problems/meeting-rooms) | Check overlaps |
| Meeting Rooms II | Medium | [LeetCode 253](https://leetcode.com/problems/meeting-rooms-ii) | Min heap or sweep |
| Interval List Intersections | Medium | [LeetCode 986](https://leetcode.com/problems/interval-list-intersections) | Two pointers |
| Minimum Number of Arrows | Medium | [LeetCode 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons) | Sort by end |

### Recommended Practice Order

1. Start with Merge Intervals - foundation of interval problems
2. Move to Insert Interval - builds on merge
3. Practice Non-overlapping Intervals - greedy selection
4. Challenge with Meeting Rooms II - heap or sweep line
5. Master Interval List Intersections - two pointers on intervals

## Related Topics

- [Sorting](../11-sorting/README.md) - Foundation for interval processing
- [Heaps](../09-heaps/README.md) - For Meeting Rooms II
- [Greedy](../14-greedy/README.md) - Activity selection pattern
- [Arrays](./README.md) - Intervals are stored in arrays
