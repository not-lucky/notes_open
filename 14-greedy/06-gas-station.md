# Gas Station

## Overview

The Gas Station problem asks: given circular gas stations with gas amounts and costs to reach the next station, find a starting station from which you can complete the entire circuit. If no such station exists, return -1. If one exists, it's guaranteed to be unique.

This problem elegantly demonstrates greedy thinking. The naive O(n²) approach tries each starting point. The greedy O(n) solution uses a key insight: if you can't reach station j from station i, then no station between i and j can be a valid start either.

Gas Station is a popular interview question at companies like Google, Amazon, and Meta. It tests your ability to recognize and prove greedy optimizations, handle circular arrays, and write clean code. The problem also appears in real-world route planning and logistics optimization.

## Time and Space Complexity

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(n²) | O(1) |
| Greedy | O(n) | O(1) |
| Two Pass | O(n) | O(1) |

**Analysis:**
- Greedy: Single pass through the array
- Space: Only need a few tracking variables
- The key is avoiding re-checking failed starting points

## Key Concepts

### Net Gain at Each Station

At each station i, calculate: `net[i] = gas[i] - cost[i]`

```
gas  = [1, 2, 3, 4, 5]
cost = [3, 4, 5, 1, 2]
net  = [-2, -2, -2, 3, 3]  (sum = 0, so a solution exists)
```

If total sum of net gains is negative, no solution exists (not enough total gas).

### The Greedy Insight

**Key observation:** If starting from station i, we run out of gas at station j, then no station between i and j (exclusive) can be a valid starting point.

**Why?** If we had positive tank when arriving at station k (where i < k < j), then starting from i with tank=0 means starting from k would have less gas, so we'd fail even sooner.

```
Start at i=0, fail at j=3:
Tank: 0 → +1 (after station 0) → -1 (can't reach 1)

Don't need to try i=1 or i=2 as starting points.
Try i=3 as next candidate.
```

### Total Gas Check

**Theorem:** If sum(gas) >= sum(cost), a valid starting station exists.

**Proof:** The problem states the answer is unique if it exists. We can prove existence by showing that starting from the right station accumulates enough gas. The greedy algorithm finds this station.

## Implementation

```python
def can_complete_circuit(gas: list[int], cost: list[int]) -> int:
    """
    Find starting gas station for complete circuit.

    Greedy approach: track cumulative tank and total balance.
    If total balance is non-negative, solution exists.
    Start from the station after the first failure point.

    Args:
        gas: Gas available at each station
        cost: Cost to travel to next station

    Returns:
        Starting station index, or -1 if impossible

    Example:
        >>> can_complete_circuit([1,2,3,4,5], [3,4,5,1,2])
        3
        >>> can_complete_circuit([2,3,4], [3,4,3])
        -1
    """
    n = len(gas)
    total_tank = 0   # Total surplus/deficit
    current_tank = 0 # Current journey tank
    start = 0        # Candidate starting station

    for i in range(n):
        net = gas[i] - cost[i]
        total_tank += net
        current_tank += net

        # Can't reach next station from current start
        if current_tank < 0:
            # Start fresh from next station
            start = i + 1
            current_tank = 0

    # If total gas >= total cost, solution exists at 'start'
    return start if total_tank >= 0 else -1


def can_complete_circuit_detailed(
    gas: list[int],
    cost: list[int]
) -> tuple[int, list[int]]:
    """
    Find starting station and show tank levels throughout journey.

    Args:
        gas: Gas available at each station
        cost: Cost to travel to next station

    Returns:
        Tuple of (starting station, tank levels at each station)

    Example:
        >>> can_complete_circuit_detailed([1,2,3,4,5], [3,4,5,1,2])
        (3, [4, 6, 3, 0, 3, 0])
    """
    start = can_complete_circuit(gas, cost)
    if start == -1:
        return -1, []

    n = len(gas)
    tank_levels = []
    tank = 0

    # Simulate journey from start
    for i in range(n + 1):  # +1 to return to start
        station = (start + i) % n
        if i > 0:  # Don't record initial 0
            tank_levels.append(tank)
        if i < n:
            tank += gas[station] - cost[station]

    tank_levels.append(tank)  # Final tank after returning
    return start, tank_levels
```

### Alternative Approaches

```python
def can_complete_circuit_two_pointer(gas: list[int], cost: list[int]) -> int:
    """
    Two-pointer approach: extend from both ends.

    Start from index 0, try to extend forward.
    If stuck, extend backward from the end.

    Args:
        gas: Gas available at each station
        cost: Cost to travel to next station

    Returns:
        Starting station index, or -1 if impossible
    """
    n = len(gas)
    tank = 0
    start = 0
    end = 0
    count = 0

    while count < n:
        tank += gas[end] - cost[end]
        end = (end + 1) % n
        count += 1

        while tank < 0 and count < n:
            start = (start - 1 + n) % n
            tank += gas[start] - cost[start]
            count += 1

    return start if tank >= 0 else -1


def can_complete_circuit_brute(gas: list[int], cost: list[int]) -> int:
    """
    Brute force O(n²) approach for comparison.

    Try each station as starting point.
    Useful for understanding but too slow for interviews.

    Args:
        gas: Gas available at each station
        cost: Cost to travel to next station

    Returns:
        Starting station index, or -1 if impossible
    """
    n = len(gas)

    for start in range(n):
        tank = 0
        success = True

        for i in range(n):
            station = (start + i) % n
            tank += gas[station] - cost[station]

            if tank < 0:
                success = False
                break

        if success:
            return start

    return -1
```

### Proving the Greedy Works

```python
def visualize_gas_station(gas: list[int], cost: list[int]) -> None:
    """
    Visualize why greedy starting point selection works.

    Shows cumulative sum from each potential start point.
    """
    n = len(gas)
    net = [g - c for g, c in zip(gas, cost)]

    print(f"Gas:  {gas}")
    print(f"Cost: {cost}")
    print(f"Net:  {net}")
    print(f"Total: {sum(net)}")
    print()

    if sum(net) < 0:
        print("No solution (total gas < total cost)")
        return

    # Find greedy solution
    start = can_complete_circuit(gas, cost)
    print(f"Greedy finds start: {start}")
    print()

    # Show why other starts fail
    for s in range(n):
        tank = 0
        tanks = []
        failed_at = -1

        for i in range(n):
            station = (s + i) % n
            tank += net[station]
            tanks.append(tank)
            if tank < 0 and failed_at == -1:
                failed_at = i

        status = "✓ SUCCESS" if min(tanks) >= 0 else f"✗ Fail at step {failed_at}"
        print(f"Start {s}: {tanks} {status}")
```

## Common Patterns

### Pattern 1: Circular Array Traversal
**When to use:** Problems involving circular paths or routes

**Approach:**
1. Use modulo for index wrapping: `next = (i + 1) % n`
2. Track when you've completed a full cycle
3. Consider both directions if needed

**Example problems:** Gas Station, Circular Array Loop

### Pattern 2: Cumulative Sum with Reset
**When to use:** Finding optimal starting point in sequence

**Approach:**
1. Track running sum
2. When sum goes negative, reset and start fresh
3. Separately verify total is sufficient

**Example problems:** Gas Station, Maximum Subarray (Kadane's)

### Pattern 3: Deficit Tracking
**When to use:** Resource allocation over time

**Approach:**
1. Track maximum deficit encountered
2. Need enough initial resource to cover max deficit
3. Find position where deficit is minimized

**Example problems:** Gas Station, Minimum Initial Energy

## Interview Tips

### Questions to Ask the Interviewer
- Is the answer guaranteed to exist? (Usually told it's unique if exists)
- Can gas or cost be negative? (Usually non-negative)
- What about empty arrays? (Clarify edge case handling)
- Is it 0-indexed or 1-indexed? (Convention question)

### Common Mistakes to Avoid
- **Forgetting circular nature**: Use modulo for wrapping
- **Resetting total_tank**: Only reset current_tank, not total
- **Off-by-one in start assignment**: Start from i+1, not i
- **Not checking total feasibility**: Need total_tank >= 0

### Optimization Opportunities
- Early exit not possible (need to check all stations for total)
- Space is already O(1)
- Could parallelize net calculation but not worth it

### What Interviewers Look For
- **Greedy recognition**: Not trying brute force O(n²)
- **Proof intuition**: Can explain why skipping failed starts works
- **Clean code**: Minimal variables, clear logic
- **Edge case awareness**: Empty input, single station

## Corner Cases

- **Empty arrays:** Return -1 or 0 depending on interpretation
- **Single station:** Check if gas[0] >= cost[0]
- **All zeros:** Always succeeds (start anywhere)
- **All same values:** gas[i] = cost[i] means any start works
- **Large values:** No overflow concern with typical constraints

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Gas Station | Medium | [LeetCode 134](https://leetcode.com/problems/gas-station) | Classic problem |
| Circular Array Loop | Medium | [LeetCode 457](https://leetcode.com/problems/circular-array-loop) | Circular traversal |
| Maximum Subarray | Medium | [LeetCode 53](https://leetcode.com/problems/maximum-subarray) | Similar reset pattern |
| Minimum Initial Energy | Medium | [LeetCode 1665](https://leetcode.com/problems/minimum-initial-energy-to-finish-tasks) | Resource tracking |
| Car Fleet II | Hard | [LeetCode 1776](https://leetcode.com/problems/car-fleet-ii) | Vehicle simulation |
| Minimum Fuel Cost | Medium | [LeetCode 2477](https://leetcode.com/problems/minimum-fuel-cost-to-report-to-the-capital) | Fuel optimization |

### Recommended Practice Order
1. Start with Gas Station (134) for the core concept
2. Practice Maximum Subarray (53) for similar reset pattern
3. Try Circular Array Loop (457) for circular handling
4. Challenge yourself with Minimum Initial Energy (1665)

## Related Topics

- [Jump Game](./05-jump-game.md) - Similar reachability concept
- [Greedy Introduction](./01-greedy-introduction.md) - Greedy fundamentals
- [Kadane's Algorithm](../02-arrays/06-kadanes-algorithm.md) - Similar cumulative pattern
- [Prefix Sum](../02-arrays/05-prefix-sum.md) - Related technique
