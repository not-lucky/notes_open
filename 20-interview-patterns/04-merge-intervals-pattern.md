# Merge Intervals Pattern

## Overview

The merge intervals pattern deals with problems involving overlapping ranges or intervals. The key insight is that by sorting intervals by start time, overlapping intervals become adjacent, making them easy to merge or process in a single pass.

An interval is typically represented as [start, end]. Two intervals overlap if one starts before the other ends. The pattern sorts intervals, then iterates through them, either merging overlapping ones or performing operations based on overlap relationships.

Interval problems are popular in interviews because they appear in scheduling, calendar, and resource allocation contexts. They test your understanding of sorting, edge cases, and the ability to reason about ranges mathematically.

## Time and Space Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Merge intervals | O(n log n) | O(n) | Sorting dominates |
| Insert interval | O(n) | O(n) | Linear scan |
| Interval intersection | O(n + m) | O(min(n,m)) | Two pointer approach |

**Analysis:**
- Sorting takes O(n log n), which dominates the overall time
- Space is O(n) for the result array (or O(log n) for in-place sort)
- Processing after sorting is O(n) single pass

## Key Concepts

### Overlap Detection
Two intervals [a, b] and [c, d] overlap if a <= d and c <= b. Equivalently, they don't overlap if b < c or d < a. Sorting by start time simplifies this to checking if current.start <= previous.end.

### Merging Overlapping Intervals
When two intervals overlap, merge them by taking min(start1, start2) and max(end1, end2). After sorting, we only need to track the current merged interval and extend it.

### Interval Relationships
- **Overlap:** Intervals share at least one point
- **Contained:** One interval fully inside another
- **Adjacent:** One ends exactly where another starts
- **Disjoint:** No overlap at all

## Implementation

```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    """
    Merge all overlapping intervals.

    Args:
        intervals: List of [start, end] intervals

    Returns:
        List of merged non-overlapping intervals

    Example:
        >>> merge_intervals([[1,3],[2,6],[8,10],[15,18]])
        [[1, 6], [8, 10], [15, 18]]
    """
    if not intervals:
        return []

    # Sort by start time
    intervals.sort(key=lambda x: x[0])

    result = [intervals[0]]

    for current in intervals[1:]:
        last = result[-1]

        if current[0] <= last[1]:
            # Overlapping - merge by extending end
            last[1] = max(last[1], current[1])
        else:
            # Non-overlapping - add new interval
            result.append(current)

    return result


def insert_interval(intervals: list[list[int]], new: list[int]) -> list[list[int]]:
    """
    Insert interval into sorted non-overlapping list, merging if needed.

    Args:
        intervals: Sorted list of non-overlapping intervals
        new: New interval to insert

    Returns:
        Updated merged intervals

    Example:
        >>> insert_interval([[1,3],[6,9]], [2,5])
        [[1, 5], [6, 9]]
    """
    result = []
    i = 0
    n = len(intervals)

    # Add all intervals that end before new interval starts
    while i < n and intervals[i][1] < new[0]:
        result.append(intervals[i])
        i += 1

    # Merge all overlapping intervals with new interval
    while i < n and intervals[i][0] <= new[1]:
        new[0] = min(new[0], intervals[i][0])
        new[1] = max(new[1], intervals[i][1])
        i += 1

    result.append(new)

    # Add all remaining intervals
    while i < n:
        result.append(intervals[i])
        i += 1

    return result
```

### Variations

```python
def interval_intersection(first: list[list[int]],
                          second: list[list[int]]) -> list[list[int]]:
    """Find intersection of two lists of intervals."""
    result = []
    i = j = 0

    while i < len(first) and j < len(second):
        # Find overlap
        start = max(first[i][0], second[j][0])
        end = min(first[i][1], second[j][1])

        if start <= end:
            result.append([start, end])

        # Move pointer of interval that ends first
        if first[i][1] < second[j][1]:
            i += 1
        else:
            j += 1

    return result


def can_attend_meetings(intervals: list[list[int]]) -> bool:
    """Check if person can attend all meetings (no overlap)."""
    intervals.sort(key=lambda x: x[0])

    for i in range(1, len(intervals)):
        if intervals[i][0] < intervals[i-1][1]:
            return False

    return True


def min_meeting_rooms(intervals: list[list[int]]) -> int:
    """Find minimum number of conference rooms needed."""
    if not intervals:
        return 0

    # Separate start and end times
    starts = sorted(i[0] for i in intervals)
    ends = sorted(i[1] for i in intervals)

    rooms = 0
    end_ptr = 0

    for start in starts:
        if start < ends[end_ptr]:
            rooms += 1
        else:
            end_ptr += 1

    return rooms


def employee_free_time(schedules: list[list[list[int]]]) -> list[list[int]]:
    """Find common free time across all employees."""
    # Flatten and sort all intervals
    all_intervals = []
    for schedule in schedules:
        all_intervals.extend(schedule)
    all_intervals.sort(key=lambda x: x[0])

    # Merge overlapping work times
    merged = [all_intervals[0]]
    for interval in all_intervals[1:]:
        if interval[0] <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], interval[1])
        else:
            merged.append(interval)

    # Gaps between merged intervals are free time
    free = []
    for i in range(1, len(merged)):
        free.append([merged[i-1][1], merged[i][0]])

    return free
```

## Common Patterns

### Pattern 1: Merge Overlapping
**When to use:** Combine all overlapping intervals into minimal set

**Approach:**
1. Sort by start time
2. Initialize result with first interval
3. For each interval: if overlaps with last, merge; else add new

**Example problems:** Merge Intervals, Insert Interval

### Pattern 2: Count Overlaps at Point
**When to use:** Find maximum concurrent events, minimum resources needed

**Approach:**
1. Create sorted list of events: (time, +1 for start, -1 for end)
2. Sweep through, tracking running count
3. Track maximum count seen

**Example problems:** Meeting Rooms II, Car Pooling

### Pattern 3: Interval Intersection
**When to use:** Find overlapping portions of two interval lists

**Approach:**
1. Two pointers, one for each list
2. Find overlap: [max(starts), min(ends)]
3. If valid overlap, add to result
4. Advance pointer of interval ending first

**Example problems:** Interval List Intersections, Employee Free Time

### Pattern 4: Gap Finding
**When to use:** Find gaps between intervals

**Approach:**
1. Merge all intervals
2. Iterate through merged list
3. Gap between interval[i].end and interval[i+1].start

**Example problems:** Employee Free Time, Missing Ranges

## Interview Tips

### Questions to Ask the Interviewer
- Are intervals sorted? If not, can I sort them?
- Are intervals inclusive or exclusive on endpoints?
- Can intervals have zero length [a, a]?
- What to return for empty input?
- Are all values positive? Any constraints on range?

### Common Mistakes to Avoid
- Forgetting to sort intervals first
- Off-by-one on overlap detection (< vs <=)
- Not handling contained intervals (one fully inside another)
- Modifying input array when shouldn't

### Optimization Opportunities
- If already sorted, skip sorting step
- For insert into sorted list, binary search for position
- Use min-heap for room scheduling instead of sorting

### What Interviewers Look For
- Recognition that interval + overlap = sort + merge pattern
- Clean handling of merge logic
- Correct overlap condition
- Edge case handling (empty, single interval)

## Corner Cases

- **Empty input:** Return empty list
- **Single interval:** Return as-is
- **No overlaps:** All intervals distinct after sorting
- **All overlap:** Everything merges into one interval
- **Contained intervals:** [1, 10] and [3, 5] - larger contains smaller
- **Adjacent intervals:** [1, 2] and [2, 3] - may or may not merge depending on problem
- **Negative numbers:** Algorithm works the same

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Merge Intervals | Medium | [LeetCode 56](https://leetcode.com/problems/merge-intervals) | Classic merge |
| Insert Interval | Medium | [LeetCode 57](https://leetcode.com/problems/insert-interval) | Insert + merge |
| Meeting Rooms | Easy | [LeetCode 252](https://leetcode.com/problems/meeting-rooms) | Check for any overlap |
| Meeting Rooms II | Medium | [LeetCode 253](https://leetcode.com/problems/meeting-rooms-ii) | Count concurrent |
| Interval List Intersections | Medium | [LeetCode 986](https://leetcode.com/problems/interval-list-intersections) | Two list intersection |
| Non-overlapping Intervals | Medium | [LeetCode 435](https://leetcode.com/problems/non-overlapping-intervals) | Min removal for no overlap |
| Employee Free Time | Hard | [LeetCode 759](https://leetcode.com/problems/employee-free-time) | Find gaps |

### Recommended Practice Order
1. Start with Merge Intervals - foundational
2. Practice Insert Interval for variant
3. Master Meeting Rooms II for counting pattern
4. Challenge with Employee Free Time

## Related Topics

- [Sorting](../11-sorting/README.md) - Prerequisite for interval processing
- [Two Pointers Pattern](./01-two-pointers-pattern.md) - Used in intersection
- [Heaps](../09-heaps/README.md) - Alternative for room scheduling
- [Greedy](../14-greedy/README.md) - Often combined with intervals
