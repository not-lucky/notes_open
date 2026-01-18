# Greedy Introduction

## Overview

Greedy algorithms are a problem-solving paradigm that builds up a solution piece by piece, always choosing the next piece that offers the most immediate benefit. Unlike dynamic programming, which explores all possible solutions, greedy algorithms make irrevocable decisions at each step, committing to what seems best locally.

The key insight is that for certain problems, making the locally optimal choice at each step leads to a globally optimal solution. This isn't always true—many problems require considering all possibilities—but when the greedy approach works, it typically provides elegant, efficient solutions.

Greedy algorithms are extremely popular in technical interviews because they test your ability to recognize problem structure, prove correctness, and implement efficient solutions. Companies like Google, Amazon, and Meta frequently ask greedy problems, especially those involving intervals, scheduling, and resource allocation.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Typical Greedy | O(n log n) | O(n log n) | O(n log n) | O(1) |
| With Sorting | O(n log n) | O(n log n) | O(n log n) | O(1)-O(n) |
| Priority Queue | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Simple Scan | O(n) | O(n) | O(n) | O(1) |

**Analysis:**
- Most greedy algorithms are dominated by an initial sorting step: O(n log n)
- The greedy selection itself is typically O(n) single pass
- Space is usually O(1) extra, unless we need a priority queue

## Key Concepts

### Greedy Choice Property

The greedy choice property states that a globally optimal solution can be arrived at by making locally optimal choices. This is the critical property that must hold for a greedy algorithm to work.

```python
# Example: Activity Selection
# Greedy choice: Always pick the activity that ends earliest
# Why it works: Leaves maximum room for remaining activities

def greedy_choice_example(activities: list[tuple[int, int]]) -> int:
    """Demonstrate greedy choice property."""
    # Sort by end time (greedy criterion)
    activities.sort(key=lambda x: x[1])

    count = 0
    last_end = float('-inf')

    for start, end in activities:
        # Greedy choice: take if it doesn't overlap
        if start >= last_end:
            count += 1
            last_end = end

    return count
```

### Optimal Substructure

A problem has optimal substructure if an optimal solution contains optimal solutions to its subproblems. After making a greedy choice, the remaining problem must also have an optimal solution that can be found greedily.

### Exchange Argument

The exchange argument is the most common technique for proving greedy algorithms are correct. The idea: take any optimal solution and show you can "exchange" elements to match the greedy solution without making it worse.

```
Proof Structure:
1. Assume an optimal solution OPT that differs from greedy solution G
2. Find the first point where they differ
3. Show that swapping OPT's choice for G's choice doesn't worsen the solution
4. Repeat until OPT = G, proving G is also optimal
```

### Greedy Stays Ahead

Another proof technique where you show that at every step, the greedy solution is at least as good as any other partial solution. If greedy is never behind, it must end up optimal.

## Implementation

```python
def greedy_template(items: list, key_func, feasibility_check) -> list:
    """
    General greedy algorithm template.

    Args:
        items: List of items to select from
        key_func: Function to determine greedy ordering
        feasibility_check: Function to check if item can be added

    Returns:
        List of selected items forming the greedy solution

    Example:
        >>> items = [(1, 4), (3, 5), (0, 6), (5, 7)]
        >>> greedy_template(items, lambda x: x[1], lambda x, s: x[0] >= s)
        [(1, 4), (5, 7)]
    """
    # Step 1: Sort by greedy criterion
    sorted_items = sorted(items, key=key_func)

    # Step 2: Initialize solution
    solution = []
    state = 0  # Track current state (problem-specific)

    # Step 3: Greedy selection
    for item in sorted_items:
        # Check if item can be added to current solution
        if feasibility_check(item, state):
            solution.append(item)
            # Update state based on selection
            state = item[1]  # Problem-specific update

    return solution


def activity_selection(activities: list[tuple[int, int]]) -> list[tuple[int, int]]:
    """
    Select maximum number of non-overlapping activities.

    Classic greedy problem demonstrating the paradigm.

    Args:
        activities: List of (start, end) tuples

    Returns:
        Maximum set of non-overlapping activities

    Example:
        >>> activity_selection([(1, 4), (3, 5), (0, 6), (5, 7), (8, 9), (5, 9)])
        [(1, 4), (5, 7), (8, 9)]
    """
    if not activities:
        return []

    # Greedy criterion: sort by end time
    sorted_activities = sorted(activities, key=lambda x: x[1])

    selected = [sorted_activities[0]]

    for activity in sorted_activities[1:]:
        # Feasibility: doesn't overlap with last selected
        if activity[0] >= selected[-1][1]:
            selected.append(activity)

    return selected
```

### Proof of Activity Selection

```
Claim: Greedy gives an optimal solution.

Proof by Exchange Argument:
1. Let G = greedy solution, O = some optimal solution
2. Let i be first position where O differs from G
3. G[i] ends earlier than O[i] (by greedy criterion)
4. Create O' by replacing O[i] with G[i]
5. O' is still valid (G[i] ends earlier, so no new conflicts)
6. O' has same size as O, so O' is also optimal
7. Repeat until O' = G, proving G is optimal ∎
```

## Common Patterns

### Pattern 1: Sort and Select
**When to use:** Items have a natural ordering that determines priority

**Approach:**
1. Sort items by greedy criterion (end time, value/weight, deadline)
2. Iterate through sorted items
3. Select each item if it satisfies feasibility constraint

**Example problems:** Activity Selection, Fractional Knapsack, Job Sequencing

### Pattern 2: Priority Queue Greedy
**When to use:** Need to repeatedly select minimum/maximum element

**Approach:**
1. Initialize priority queue with initial elements
2. Extract best element, process it
3. Add new elements to queue as needed
4. Repeat until done

**Example problems:** Huffman Coding, Dijkstra's Algorithm, Meeting Rooms II

### Pattern 3: Greedy Counting/Tracking
**When to use:** Need to track cumulative resources or reach

**Approach:**
1. Track current resources/position
2. At each step, update based on available options
3. Check if goal is reachable

**Example problems:** Jump Game, Gas Station, Candy Distribution

### Pattern 4: Two-Phase Greedy
**When to use:** Problem has two aspects to optimize

**Approach:**
1. Greedy pass in one direction
2. Greedy pass in other direction
3. Combine results

**Example problems:** Candy, Trapping Rain Water

## Interview Tips

### Questions to Ask the Interviewer
- Can I assume the input is sorted? (If not, clarify if sorting is allowed)
- Are there duplicate values? Do they need special handling?
- What should I return: the count, the actual selection, or both?

### Common Mistakes to Avoid
- **Assuming greedy works without proof**: Always verify the greedy choice property
- **Wrong greedy criterion**: Sorting by wrong attribute (e.g., duration vs end time)
- **Not handling ties**: Define consistent tie-breaking rules
- **Edge cases**: Empty input, single element, all elements conflict

### Optimization Opportunities
- If data is already sorted, skip the O(n log n) sort
- Use in-place operations when possible
- For interval problems, merge preprocessing step if beneficial

### What Interviewers Look For
- **Pattern recognition**: Quickly identifying this as a greedy problem
- **Proof intuition**: Explaining why greedy works (even informal)
- **Clean implementation**: Readable code with clear greedy criterion
- **Edge case handling**: Considering empty input, single element cases

## Corner Cases

- **Empty input:** Return empty result or 0
- **Single element:** Usually return that element or 1
- **All elements conflict:** Greedy should still pick the optimal one(s)
- **Already optimal input:** Should be handled naturally
- **Ties in greedy criterion:** Ensure consistent behavior

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Assign Cookies | Easy | [LeetCode 455](https://leetcode.com/problems/assign-cookies) | Sort both arrays, match greedily |
| Lemonade Change | Easy | [LeetCode 860](https://leetcode.com/problems/lemonade-change) | Greedy change making |
| Maximum Units on Truck | Easy | [LeetCode 1710](https://leetcode.com/problems/maximum-units-on-a-truck) | Fractional knapsack variant |
| Non-overlapping Intervals | Medium | [LeetCode 435](https://leetcode.com/problems/non-overlapping-intervals) | Activity selection variant |
| Queue Reconstruction | Medium | [LeetCode 406](https://leetcode.com/problems/queue-reconstruction-by-height) | Sort and insert greedy |
| Minimum Arrows | Medium | [LeetCode 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons) | Interval covering |

### Recommended Practice Order
1. Start with Assign Cookies to understand greedy matching
2. Move to Non-overlapping Intervals for classic interval greedy
3. Challenge yourself with Queue Reconstruction for complex greedy

## Related Topics

- [Activity Selection](./02-activity-selection.md) - Classic greedy problem
- [Fractional Knapsack](./03-fractional-knapsack.md) - Greedy vs DP comparison
- [Dynamic Programming](../13-dynamic-programming/01-dp-introduction.md) - When greedy doesn't work
- [Sorting](../11-sorting/README.md) - Often prerequisite for greedy
