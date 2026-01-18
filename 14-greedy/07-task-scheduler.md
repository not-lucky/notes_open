# Task Scheduler

## Overview

The Task Scheduler problem asks: given a list of tasks and a cooldown period n, find the minimum time to complete all tasks. The same task must have at least n intervals between executions. During cooldown, the CPU can execute other tasks or sit idle.

This problem demonstrates greedy scheduling: always schedule the most frequent remaining task when possible. By prioritizing high-frequency tasks, we minimize idle time and total completion time. The elegant mathematical solution avoids simulation entirely.

Task Scheduler is a popular interview question at companies like Meta, Google, and Amazon. It tests understanding of greedy algorithms, priority queues, and mathematical optimization. The problem has real-world applications in CPU scheduling, job scheduling, and workflow optimization.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Math Formula | O(n) | O(1) |
| Greedy Simulation | O(n * m) | O(1) |
| Priority Queue | O(n log 26) = O(n) | O(1) |

**Analysis:**
- Math formula: Single pass to count frequencies, O(1) calculation
- Space is O(1) since at most 26 different task types
- Priority queue approach is O(n) since heap has at most 26 elements

## Key Concepts

### The Most Frequent Task

The minimum time is determined by the most frequent task. If task 'A' appears max_freq times with cooldown n, it creates a framework:

```
A _ _ A _ _ A _ _ A
  n=2    n=2    n=2

This creates (max_freq - 1) gaps of size (n + 1), plus the final A.
```

### Counting Tasks with Maximum Frequency

Multiple tasks may share the maximum frequency. They all need to fit in the final slot:

```
Tasks: A=3, B=3, C=1, n=2

A B _ A B _ A B
      ^       ^
    idle    C fits anywhere

Pattern: (max_freq - 1) * (n + 1) + count_max_freq
       = (3 - 1) * (2 + 1) + 2 = 8
```

### When No Idles Needed

If there are many different tasks, they fill all gaps without needing idles. In this case, minimum time equals total number of tasks.

```
Tasks: A=2, B=2, C=2, D=2, E=2, n=2

A B C D E A B C D E  (no idles needed)

Answer: max(formula_result, total_tasks)
```

## Implementation

```python
from collections import Counter


def least_interval(tasks: list[str], n: int) -> int:
    """
    Find minimum intervals to complete all tasks.

    Uses math formula based on maximum frequency task.

    Args:
        tasks: List of task labels (uppercase letters)
        n: Cooldown period between same tasks

    Returns:
        Minimum number of intervals

    Example:
        >>> least_interval(['A','A','A','B','B','B'], 2)
        8
        >>> least_interval(['A','A','A','B','B','B'], 0)
        6
    """
    if n == 0:
        return len(tasks)

    # Count frequency of each task
    freq = Counter(tasks)

    # Find maximum frequency
    max_freq = max(freq.values())

    # Count how many tasks have maximum frequency
    count_max = sum(1 for f in freq.values() if f == max_freq)

    # Formula: (max_freq - 1) * (n + 1) + count_max
    # This creates (max_freq - 1) full cycles of (n + 1) slots
    # Plus count_max tasks in the final partial cycle
    formula_result = (max_freq - 1) * (n + 1) + count_max

    # If we have many tasks, they fill gaps without idles
    return max(formula_result, len(tasks))


def least_interval_simulation(tasks: list[str], n: int) -> int:
    """
    Greedy simulation approach.

    At each step, pick the most frequent available task.
    Uses a max-heap to always select optimally.

    Args:
        tasks: List of task labels
        n: Cooldown period

    Returns:
        Minimum number of intervals
    """
    import heapq

    if n == 0:
        return len(tasks)

    # Count frequencies
    freq = Counter(tasks)

    # Max-heap (negate for min-heap behavior)
    heap = [-f for f in freq.values()]
    heapq.heapify(heap)

    time = 0

    while heap:
        cycle = []  # Tasks to re-add after cooldown

        # Try to fill n+1 slots in this cycle
        for _ in range(n + 1):
            if heap:
                count = -heapq.heappop(heap)
                if count > 1:
                    cycle.append(-(count - 1))

        # Add decremented tasks back
        for item in cycle:
            heapq.heappush(heap, item)

        # Time taken: full cycle if more tasks remain, else just what we processed
        if heap:
            time += n + 1
        else:
            time += (n + 1) - len(cycle)  # Only actual tasks processed

    return time
```

### Visualization Helper

```python
def visualize_schedule(tasks: list[str], n: int) -> str:
    """
    Generate actual schedule showing task execution order.

    Args:
        tasks: List of task labels
        n: Cooldown period

    Returns:
        String showing schedule with idles as '_'

    Example:
        >>> visualize_schedule(['A','A','A','B','B','B'], 2)
        'A B _ A B _ A B'
    """
    import heapq
    from collections import Counter

    if not tasks:
        return ""

    freq = Counter(tasks)

    # Max-heap: (negative count, task_label)
    heap = [(-count, task) for task, count in freq.items()]
    heapq.heapify(heap)

    schedule = []
    cooldown = {}  # task -> next available time

    time = 0
    while heap or any(t > time for t in cooldown.values()):
        # Find available task with highest remaining count
        available = []
        selected = None

        while heap:
            neg_count, task = heapq.heappop(heap)
            if cooldown.get(task, 0) <= time:
                selected = (neg_count, task)
                break
            available.append((neg_count, task))

        # Push back non-selected available tasks
        for item in available:
            heapq.heappush(heap, item)

        if selected:
            neg_count, task = selected
            schedule.append(task)
            if neg_count < -1:
                heapq.heappush(heap, (neg_count + 1, task))
            cooldown[task] = time + n + 1
        else:
            schedule.append('_')

        time += 1

    return ' '.join(schedule)


def explain_formula(tasks: list[str], n: int) -> None:
    """
    Step-by-step explanation of the math formula.
    """
    freq = Counter(tasks)
    max_freq = max(freq.values())
    count_max = sum(1 for f in freq.values() if f == max_freq)

    print(f"Tasks: {tasks}")
    print(f"Cooldown n: {n}")
    print(f"Frequencies: {dict(freq)}")
    print(f"Max frequency: {max_freq}")
    print(f"Tasks with max frequency: {count_max}")
    print()

    slots = (max_freq - 1) * (n + 1)
    formula = slots + count_max

    print(f"Formula: (max_freq - 1) * (n + 1) + count_max")
    print(f"       = ({max_freq} - 1) * ({n} + 1) + {count_max}")
    print(f"       = {max_freq - 1} * {n + 1} + {count_max}")
    print(f"       = {slots} + {count_max}")
    print(f"       = {formula}")
    print()

    total = len(tasks)
    answer = max(formula, total)
    print(f"Total tasks: {total}")
    print(f"Answer: max({formula}, {total}) = {answer}")
```

## Common Patterns

### Pattern 1: Frequency-Based Greedy
**When to use:** Scheduling/ordering based on occurrence counts

**Approach:**
1. Count frequencies of each element
2. Process most frequent first
3. Handle ties consistently

**Example problems:** Task Scheduler, Reorganize String, Sort Characters by Frequency

### Pattern 2: Cooldown Constraints
**When to use:** Same items can't be adjacent or need gap

**Approach:**
1. Track cooldown/last-used time for each item
2. Select available item with highest priority
3. Idle if no items available

**Example problems:** Task Scheduler, Rearrange String k Distance Apart

### Pattern 3: Cycle-Based Scheduling
**When to use:** Repeating patterns with constraints

**Approach:**
1. Identify the bottleneck (most frequent item)
2. Calculate cycles needed
3. Fill cycles optimally

**Example problems:** Task Scheduler, Course Schedule variants

## Interview Tips

### Questions to Ask the Interviewer
- Can n be zero? (Yes, means no cooldown needed)
- Are tasks always uppercase letters? (Usually A-Z constraint)
- Should I return just the count or actual schedule?
- Can the task list be empty?

### Common Mistakes to Avoid
- **Forgetting the max(formula, total) step**: Many tasks can fill idles
- **Off-by-one in cycle size**: Cycle is n+1, not n
- **Complex simulation when formula works**: Use math when possible
- **Not handling n=0 case**: Simple return len(tasks)

### Optimization Opportunities
- Formula approach is O(n) time, O(1) space
- Simulation useful if actual schedule needed
- Early exit if n=0

### What Interviewers Look For
- **Insight into the math**: Understanding the formula derivation
- **Clean implementation**: Either formula or simulation
- **Edge case handling**: n=0, single task type, many task types
- **Explaining trade-offs**: Formula vs simulation

## Corner Cases

- **Empty tasks:** Return 0
- **n = 0:** Return len(tasks) directly
- **Single task type:** Return len(tasks) + (len(tasks)-1) * n
- **All different tasks:** Return len(tasks) if count <= n+1
- **Many task types:** Likely no idles needed

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Task Scheduler | Medium | [LeetCode 621](https://leetcode.com/problems/task-scheduler) | Classic problem |
| Reorganize String | Medium | [LeetCode 767](https://leetcode.com/problems/reorganize-string) | Adjacent constraint |
| Rearrange String k Distance Apart | Hard | [LeetCode 358](https://leetcode.com/problems/rearrange-string-k-distance-apart) | Variable distance |
| Distant Barcodes | Medium | [LeetCode 1054](https://leetcode.com/problems/distant-barcodes) | No adjacent duplicates |
| Course Schedule III | Hard | [LeetCode 630](https://leetcode.com/problems/course-schedule-iii) | Greedy scheduling |
| Single-Threaded CPU | Medium | [LeetCode 1834](https://leetcode.com/problems/single-threaded-cpu) | CPU simulation |

### Recommended Practice Order
1. Start with Task Scheduler (621) for core concept
2. Practice Reorganize String (767) for adjacent constraint
3. Try Distant Barcodes (1054) for similar pattern
4. Challenge with Rearrange String k Distance (358)

## Related Topics

- [Greedy Introduction](./01-greedy-introduction.md) - Greedy fundamentals
- [Heaps](../09-heaps/README.md) - Priority queue for simulation
- [Huffman Coding](./04-huffman-coding.md) - Another frequency-based greedy
- [Hashing](../04-hashing/README.md) - For frequency counting
