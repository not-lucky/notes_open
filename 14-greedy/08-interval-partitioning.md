# Interval Partitioning

## Overview

The Interval Partitioning problem (also known as Meeting Rooms II) asks: given a set of intervals (meetings, classes, events), find the minimum number of resources (rooms, CPUs, etc.) needed to accommodate all of them without overlap on any single resource.

Unlike Activity Selection which maximizes non-overlapping intervals on one resource, Interval Partitioning allocates multiple resources to cover all intervals. The greedy approach sorts by start time and assigns each interval to any available resource, creating a new one only when necessary.

This problem is an interview favorite at companies like Google, Meta, and Amazon. It tests understanding of interval problems, sorting strategies, and efficient data structure usage (heaps). Real-world applications include room scheduling, processor allocation, and bandwidth management.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Greedy + Min-Heap | O(n log n) | O(n) |
| Sweep Line | O(n log n) | O(n) |
| Brute Force | O(n²) | O(n) |

**Analysis:**
- Sorting takes O(n log n)
- Each interval: one heap push/pop = O(log n), total O(n log n)
- Space: heap can hold up to n intervals (worst case: all overlap)

## Key Concepts

### Maximum Overlap = Minimum Resources

The key insight: the minimum number of resources needed equals the maximum number of intervals overlapping at any point in time.

```
Intervals: [0,30], [5,10], [15,20]

Time 0:  |----30----|
Time 5:  |----30----| |--10--|     ← 2 overlapping
Time 15: |----30----|        |--20--|  ← 2 overlapping

Max overlap = 2, so need 2 resources.
```

### Greedy Strategy

Sort intervals by start time. For each interval:
1. Check if any resource is free (its current meeting ended)
2. If yes, reuse that resource
3. If no, allocate a new resource

Using a min-heap of end times makes checking efficiently:

```
Meeting 1: [0, 30] → Heap: [30]  (1 room)
Meeting 2: [5, 10] → 30 > 5, need new room → Heap: [10, 30]  (2 rooms)
Meeting 3: [15, 20] → 10 <= 15, reuse! → Heap: [20, 30]  (still 2 rooms)
```

### Why Sort by Start Time?

We process meetings in the order they begin. At each meeting's start, we need to know if any room is available. The min-heap of end times tells us the earliest a room becomes free.

```
If earliest_end <= current_start:
    A room is available (meeting ended before new one starts)
Else:
    All rooms are busy, need a new one
```

## Implementation

```python
import heapq


def min_meeting_rooms(intervals: list[list[int]]) -> int:
    """
    Find minimum meeting rooms needed (Meeting Rooms II).

    Greedy approach: sort by start time, use min-heap of end times.
    Allocate new room only when no existing room is available.

    Args:
        intervals: List of [start, end] intervals

    Returns:
        Minimum number of rooms needed

    Example:
        >>> min_meeting_rooms([[0,30],[5,10],[15,20]])
        2
        >>> min_meeting_rooms([[7,10],[2,4]])
        1
    """
    if not intervals:
        return 0

    # Sort by start time
    intervals.sort(key=lambda x: x[0])

    # Min-heap of end times (rooms in use)
    heap = []

    for start, end in intervals:
        # If earliest ending room is free, reuse it
        if heap and heap[0] <= start:
            heapq.heappop(heap)

        # Assign this meeting to a room (new or reused)
        heapq.heappush(heap, end)

    # Number of rooms = size of heap
    return len(heap)


def min_meeting_rooms_sweep(intervals: list[list[int]]) -> int:
    """
    Sweep line approach: count overlaps at each event point.

    Create events for starts (+1) and ends (-1).
    Maximum concurrent meetings = minimum rooms.

    Args:
        intervals: List of [start, end] intervals

    Returns:
        Minimum number of rooms needed

    Example:
        >>> min_meeting_rooms_sweep([[0,30],[5,10],[15,20]])
        2
    """
    if not intervals:
        return 0

    events = []
    for start, end in intervals:
        events.append((start, 1))   # Meeting starts
        events.append((end, -1))    # Meeting ends

    # Sort by time; if tie, process ends before starts
    # (if meeting ends at time t, room is available at time t)
    events.sort(key=lambda x: (x[0], x[1]))

    max_rooms = 0
    current_rooms = 0

    for time, delta in events:
        current_rooms += delta
        max_rooms = max(max_rooms, current_rooms)

    return max_rooms
```

### With Room Assignments

```python
def min_rooms_with_assignments(
    intervals: list[list[int]]
) -> tuple[int, list[int]]:
    """
    Return both minimum rooms and which room each meeting uses.

    Args:
        intervals: List of [start, end] intervals

    Returns:
        Tuple of (min rooms, list of room assignments for each meeting)

    Example:
        >>> min_rooms_with_assignments([[0,30],[5,10],[15,20]])
        (2, [0, 1, 1])  # Meeting 0 in room 0, meetings 1,2 in room 1
    """
    if not intervals:
        return 0, []

    n = len(intervals)

    # Store original indices
    indexed = [(start, end, i) for i, (start, end) in enumerate(intervals)]
    indexed.sort(key=lambda x: x[0])

    # Min-heap of (end_time, room_id)
    heap = []
    room_assignment = [0] * n
    next_room_id = 0

    for start, end, original_idx in indexed:
        if heap and heap[0][0] <= start:
            # Reuse room
            _, room_id = heapq.heappop(heap)
            room_assignment[original_idx] = room_id
            heapq.heappush(heap, (end, room_id))
        else:
            # New room
            room_assignment[original_idx] = next_room_id
            heapq.heappush(heap, (end, next_room_id))
            next_room_id += 1

    return next_room_id, room_assignment


def meeting_rooms_schedule(
    intervals: list[list[int]]
) -> dict[int, list[list[int]]]:
    """
    Return complete schedule: which meetings in each room.

    Args:
        intervals: List of [start, end] intervals

    Returns:
        Dict mapping room_id to list of meetings in that room

    Example:
        >>> meeting_rooms_schedule([[0,30],[5,10],[15,20]])
        {0: [[0, 30]], 1: [[5, 10], [15, 20]]}
    """
    if not intervals:
        return {}

    num_rooms, assignments = min_rooms_with_assignments(intervals)

    schedule = {i: [] for i in range(num_rooms)}
    for i, interval in enumerate(intervals):
        schedule[assignments[i]].append(interval)

    # Sort each room's schedule
    for room in schedule:
        schedule[room].sort()

    return schedule
```

### Related Variations

```python
def can_attend_all_meetings(intervals: list[list[int]]) -> bool:
    """
    Meeting Rooms I: Can one person attend all meetings?

    Check if any intervals overlap.

    Args:
        intervals: List of [start, end] intervals

    Returns:
        True if no overlaps (all can be attended)

    Example:
        >>> can_attend_all_meetings([[0,30],[5,10],[15,20]])
        False
        >>> can_attend_all_meetings([[7,10],[2,4]])
        True
    """
    if len(intervals) <= 1:
        return True

    intervals.sort(key=lambda x: x[0])

    for i in range(1, len(intervals)):
        if intervals[i][0] < intervals[i-1][1]:
            return False

    return True


def max_events_attended(events: list[list[int]]) -> int:
    """
    Maximum events that can be attended (one event per day).

    Greedy: for each day, attend the event ending soonest.

    Args:
        events: List of [start_day, end_day] intervals

    Returns:
        Maximum number of events that can be attended

    Example:
        >>> max_events_attended([[1,2],[2,3],[3,4]])
        3
    """
    if not events:
        return 0

    events.sort()
    heap = []  # End days of available events
    attended = 0
    i = 0
    n = len(events)
    day = events[0][0]

    while i < n or heap:
        # Add all events starting today
        while i < n and events[i][0] <= day:
            heapq.heappush(heap, events[i][1])
            i += 1

        # Remove expired events
        while heap and heap[0] < day:
            heapq.heappop(heap)

        # Attend event ending soonest
        if heap:
            heapq.heappop(heap)
            attended += 1

        day += 1

        # Jump to next event start if no events available
        if not heap and i < n:
            day = events[i][0]

    return attended
```

## Common Patterns

### Pattern 1: Min-Heap for Earliest End
**When to use:** Need to find available resource (room, server, etc.)

**Approach:**
1. Sort by start time
2. Use min-heap of end times
3. Pop if earliest end <= current start (resource available)
4. Push new end time

**Example problems:** Meeting Rooms II, Merge Intervals with Resources

### Pattern 2: Sweep Line for Maximum Overlap
**When to use:** Find maximum concurrent events at any point

**Approach:**
1. Create start (+1) and end (-1) events
2. Sort by time (tie-break: ends before starts)
3. Sweep through, track running sum
4. Maximum sum = answer

**Example problems:** Meeting Rooms II, My Calendar III

### Pattern 3: Interval Graph Coloring
**When to use:** Assign labels (colors) to intervals, no same-label overlap

**Approach:**
1. Create interval graph (edges = overlaps)
2. Chromatic number = max clique size
3. Greedy coloring often optimal for interval graphs

**Example problems:** Course Schedule variations, Resource Allocation

## Interview Tips

### Questions to Ask the Interviewer
- Are intervals sorted? (Usually not, need to sort)
- Are start/end inclusive or exclusive? (Affects overlap check)
- Should I return count only or actual assignments?
- Can intervals have zero length?

### Common Mistakes to Avoid
- **Sorting by end time instead of start**: Activity selection sorts by end, interval partitioning by start
- **Off-by-one in overlap check**: `end <= start` vs `end < start`
- **Forgetting to pop from heap**: Must remove freed room before pushing new
- **Using wrong data structure**: Need min-heap, not max-heap

### Optimization Opportunities
- If only need count, sweep line might be simpler
- If need assignments, heap approach is cleaner
- Can use two arrays instead of events list for sweep line

### What Interviewers Look For
- **Correct approach**: Recognizing this differs from activity selection
- **Heap proficiency**: Proper min-heap usage
- **Edge cases**: Empty input, no overlaps, all overlap
- **Extension ability**: Can you add room assignments?

## Corner Cases

- **Empty intervals:** Return 0
- **Single interval:** Return 1
- **No overlaps:** Return 1 (sequential meetings)
- **All overlap:** Return n (all meetings at same time)
- **Same start/end times:** Depends on inclusive/exclusive definition
- **Zero-length intervals:** `[5, 5]` - clarify handling

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Meeting Rooms | Easy | [LeetCode 252](https://leetcode.com/problems/meeting-rooms) | Check if all can attend |
| Meeting Rooms II | Medium | [LeetCode 253](https://leetcode.com/problems/meeting-rooms-ii) | Min rooms needed |
| Car Pooling | Medium | [LeetCode 1094](https://leetcode.com/problems/car-pooling) | Capacity constraint |
| My Calendar I | Medium | [LeetCode 729](https://leetcode.com/problems/my-calendar-i) | Online interval insertion |
| My Calendar III | Hard | [LeetCode 732](https://leetcode.com/problems/my-calendar-iii) | Max overlaps at any time |
| Maximum Number of Events | Medium | [LeetCode 1353](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended) | One event per day |

### Recommended Practice Order
1. Start with Meeting Rooms (252) for overlap detection
2. Master Meeting Rooms II (253) for core interval partitioning
3. Try Car Pooling (1094) for capacity constraints
4. Challenge with Maximum Number of Events (1353)

## Related Topics

- [Activity Selection](./02-activity-selection.md) - Max intervals on one resource
- [Greedy Introduction](./01-greedy-introduction.md) - Greedy fundamentals
- [Heaps](../09-heaps/README.md) - Priority queue usage
- [Sorting](../11-sorting/README.md) - Preprocessing step
