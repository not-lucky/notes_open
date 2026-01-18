# State Machine DP

## Overview

State Machine DP models problems as finite state machines, where at each step you're in one of several states and can transition between them according to rules. The DP tracks the optimal value (or count) for being in each state at each step.

This pattern is powerful for problems with complex rules about what actions can follow what. Instead of trying to handle all cases with if-else logic, you define states and transitions, making the solution cleaner and more systematic.

State Machine DP appears frequently in problems like stock trading with cooldowns, string matching with complex patterns, and game-like problems where your options depend on your current situation.

## Time and Space Complexity

| Typical Problem | States | Time | Space | Notes |
|-----------------|--------|------|-------|-------|
| Simple (2-3 states) | O(1) | O(n) | O(1) | Stock problems |
| Per-position states | O(n) | O(n²) | O(n) | Pattern matching |
| With memory | O(k) | O(n × k) | O(k) | k = memory size |

**Analysis:**
- Time = O(n × states × transitions per state)
- Space usually reducible to O(states) since we only need previous step
- State count is typically small (2-5)

## Key Concepts

### State Machine Model

A state machine consists of:
1. **States:** Possible situations you can be in
2. **Transitions:** How you move between states
3. **Values:** What you accumulate in each state
4. **Initial state:** Where you start
5. **Final states:** Where you want to end

### Drawing the State Machine

For stock trading with cooldown:
```
                 sell
       ┌─────────────────┐
       │                 ↓
    HOLDING            COOLDOWN
       ↑                 │
       │     buy         │ rest
       └───────────┐     ↓
                   NOT_HOLDING
                       ↺ rest
```

### DP Formulation

For each state, track the optimal value:
```python
# At each step i:
hold[i] = max(hold[i-1], cash[i-1] - price[i])  # Stay or buy
cash[i] = max(cash[i-1], hold[i-1] + price[i])  # Stay or sell
```

## Implementation

### Stock Trading State Machine

```python
def max_profit_state_machine(prices: list[int], fee: int = 0,
                              cooldown: int = 0) -> int:
    """
    General stock trading with optional fee and cooldown.

    States:
    - cash: Not holding, can buy
    - hold: Holding stock
    - cool: In cooldown (if cooldown > 0)

    Time: O(n)
    Space: O(1)
    """
    if not prices:
        return 0

    # State: max profit in each state
    cash = 0          # Not holding
    hold = float('-inf')  # Holding (starts invalid)
    cool = [0] * (cooldown + 1) if cooldown else [0]  # Cooldown states

    for price in prices:
        # New values for this day
        new_cash = cash
        new_hold = hold
        new_cool = cool[:]

        # Transition: hold -> cash (sell)
        if cooldown:
            new_cool[0] = hold + price - fee
        else:
            new_cash = max(cash, hold + price - fee)

        # Transition: cash -> hold (buy)
        new_hold = max(hold, cash - price)

        # Transition: cooldown progress
        if cooldown:
            for i in range(cooldown, 0, -1):
                new_cool[i] = cool[i - 1]
            new_cash = max(cash, cool[cooldown])

        cash, hold, cool = new_cash, new_hold, new_cool

    # Can end in cash or finished cooldown
    return max(cash, cool[-1] if cooldown else 0)


def max_profit_simple(prices: list[int]) -> int:
    """
    Unlimited transactions, simple 2-state machine.

    Time: O(n)
    Space: O(1)
    """
    cash = 0
    hold = float('-inf')

    for price in prices:
        new_cash = max(cash, hold + price)
        new_hold = max(hold, cash - price)
        cash, hold = new_cash, new_hold

    return cash
```

### Knight Dialer (Grid State Machine)

```python
def knight_dialer(n: int) -> int:
    """
    Count distinct phone numbers of length n that a knight can dial.

    State = current digit (0-9)
    Transitions = knight moves on phone pad

    Time: O(n)
    Space: O(1)
    """
    MOD = 10**9 + 7

    # Knight move transitions from each digit
    moves = {
        0: [4, 6],
        1: [6, 8],
        2: [7, 9],
        3: [4, 8],
        4: [0, 3, 9],
        5: [],  # No valid moves from 5
        6: [0, 1, 7],
        7: [2, 6],
        8: [1, 3],
        9: [2, 4]
    }

    # dp[d] = ways to be on digit d
    dp = [1] * 10

    for _ in range(n - 1):
        new_dp = [0] * 10
        for digit in range(10):
            for next_digit in moves[digit]:
                new_dp[next_digit] = (new_dp[next_digit] + dp[digit]) % MOD
        dp = new_dp

    return sum(dp) % MOD
```

### Paint House (Multi-State DP)

```python
def min_cost_paint_houses(costs: list[list[int]]) -> int:
    """
    Paint n houses with 3 colors. No adjacent same color.

    States: current house painted with color 0, 1, or 2
    Transition: can go to any different color

    Time: O(n)
    Space: O(1)
    """
    if not costs:
        return 0

    # dp[c] = min cost if last house painted color c
    dp = costs[0][:]

    for i in range(1, len(costs)):
        new_dp = [0, 0, 0]
        new_dp[0] = costs[i][0] + min(dp[1], dp[2])
        new_dp[1] = costs[i][1] + min(dp[0], dp[2])
        new_dp[2] = costs[i][2] + min(dp[0], dp[1])
        dp = new_dp

    return min(dp)


def min_cost_paint_k_colors(costs: list[list[int]]) -> int:
    """
    Paint n houses with k colors. No adjacent same color.

    Optimization: Track min and second-min to avoid O(k²)

    Time: O(n × k)
    Space: O(k)
    """
    if not costs:
        return 0

    k = len(costs[0])
    dp = costs[0][:]

    for i in range(1, len(costs)):
        # Find min and second min from previous
        min1_val = min(dp)
        min1_idx = dp.index(min1_val)

        # Find second min
        min2_val = float('inf')
        for j in range(k):
            if j != min1_idx:
                min2_val = min(min2_val, dp[j])

        new_dp = [0] * k
        for c in range(k):
            if c == min1_idx:
                new_dp[c] = costs[i][c] + min2_val
            else:
                new_dp[c] = costs[i][c] + min1_val

        dp = new_dp

    return min(dp)
```

### Domino and Tromino Tiling

```python
def num_tilings(n: int) -> int:
    """
    Tile 2×n board with dominoes (2×1) and trominoes (L-shape).

    States based on how the last column looks:
    - full: both cells filled
    - top: only top filled
    - bottom: only bottom filled

    Time: O(n)
    Space: O(1)
    """
    MOD = 10**9 + 7

    if n == 1:
        return 1
    if n == 2:
        return 2

    # States: full, top, bottom
    full = 1  # ... fully filled
    top = 0   # ... top sticking out
    bottom = 0  # ... bottom sticking out

    for _ in range(n):
        new_full = (full + top + bottom) % MOD
        new_top = (full + bottom) % MOD
        new_bottom = (full + top) % MOD

        # Also can place horizontal domino from prev full
        prev_full = full
        new_full = (new_full + prev_full) % MOD

        full, top, bottom = new_full - prev_full, new_top, new_bottom

    return full


def num_tilings_correct(n: int) -> int:
    """
    Correct implementation with proper transitions.

    f[i] = ways to completely fill up to column i
    p[i] = ways to fill with one cell protruding

    f[i] = f[i-1] + f[i-2] + 2*p[i-1]
    p[i] = f[i-2] + p[i-1]
    """
    MOD = 10**9 + 7

    if n <= 2:
        return n

    # f = full, p = partial (one protruding)
    f_prev2, f_prev1 = 1, 2
    p_prev1 = 1

    for i in range(3, n + 1):
        f_curr = (f_prev1 + f_prev2 + 2 * p_prev1) % MOD
        p_curr = (f_prev2 + p_prev1) % MOD

        f_prev2, f_prev1 = f_prev1, f_curr
        p_prev1 = p_curr

    return f_prev1
```

### Maximum Height by Stacking Cuboids

```python
def max_height(cuboids: list[list[int]]) -> int:
    """
    Stack cuboids to maximize height. Can rotate.
    Cuboid A on B requires A's dimensions <= B's dimensions.

    State: which cuboid is on top
    Sort by dimensions, then LIS-like DP

    Time: O(n²)
    Space: O(n)
    """
    # Sort dimensions of each cuboid
    for c in cuboids:
        c.sort()

    # Sort cuboids by dimensions
    cuboids.sort()

    n = len(cuboids)
    # dp[i] = max height with cuboid i on top
    dp = [c[2] for c in cuboids]  # Height is largest dimension

    def can_stack(bottom: list[int], top: list[int]) -> bool:
        """Can top be placed on bottom?"""
        return all(t <= b for t, b in zip(top, bottom))

    for i in range(n):
        for j in range(i):
            if can_stack(cuboids[i], cuboids[j]):
                dp[i] = max(dp[i], dp[j] + cuboids[i][2])

    return max(dp)
```

### Decode Ways (String State Machine)

```python
def num_decodings(s: str) -> int:
    """
    Count ways to decode string of digits (1-26 map to A-Z).

    States:
    - dp[i] = ways to decode s[:i]

    Transitions based on whether we take 1 or 2 digits.

    Time: O(n)
    Space: O(1)
    """
    if not s or s[0] == '0':
        return 0

    n = len(s)

    # dp[i-2], dp[i-1], dp[i]
    prev2, prev1 = 1, 1

    for i in range(1, n):
        curr = 0

        # Single digit (1-9)
        if s[i] != '0':
            curr += prev1

        # Two digits (10-26)
        two_digit = int(s[i-1:i+1])
        if 10 <= two_digit <= 26:
            curr += prev2

        prev2, prev1 = prev1, curr

    return prev1


def num_decodings_with_star(s: str) -> int:
    """
    Decode ways with * (wildcard matching 1-9).

    More complex state transitions.

    Time: O(n)
    Space: O(1)
    """
    MOD = 10**9 + 7

    if not s:
        return 0

    def single_decode(c: str) -> int:
        """Ways to decode single character."""
        if c == '*':
            return 9  # 1-9
        elif c == '0':
            return 0
        else:
            return 1

    def double_decode(c1: str, c2: str) -> int:
        """Ways to decode two characters as one number (10-26)."""
        if c1 == '*' and c2 == '*':
            return 15  # 11-19, 21-26
        elif c1 == '*':
            if c2 <= '6':
                return 2  # 1X or 2X
            else:
                return 1  # only 1X
        elif c2 == '*':
            if c1 == '1':
                return 9  # 11-19
            elif c1 == '2':
                return 6  # 21-26
            else:
                return 0
        else:
            val = int(c1 + c2)
            return 1 if 10 <= val <= 26 else 0

    prev2 = 1
    prev1 = single_decode(s[0])

    for i in range(1, len(s)):
        curr = (prev1 * single_decode(s[i]) +
                prev2 * double_decode(s[i-1], s[i])) % MOD

        prev2, prev1 = prev1, curr

    return prev1
```

## Common Patterns

### Pattern 1: Explicit State Enumeration

**When to use:** Small, fixed number of states

**Approach:**
1. Define each state explicitly
2. Write transition equations for each
3. Process input, updating all states

**Example problems:** Stock problems, Paint House, Knight Dialer

### Pattern 2: Grid/Position as State

**When to use:** Position determines available actions

**Approach:**
1. State = current position + maybe direction/mode
2. Transitions = valid moves from position
3. Count or optimize over all paths

**Example problems:** Knight Dialer, Dungeon Game

### Pattern 3: Pattern Matching States

**When to use:** Matching with complex rules (like regex)

**Approach:**
1. States represent progress in pattern
2. Transitions based on character matches
3. Often resembles NFA simulation

**Example problems:** Regular Expression, Wildcard Matching

## Interview Tips

### Questions to Ask the Interviewer
- What are all the possible states/situations?
- What transitions are allowed?
- What are we optimizing (min, max, count)?

### Common Mistakes to Avoid
- **Missing a state:** Draw the state machine to verify completeness
- **Wrong transition:** Double-check each edge
- **Not handling initialization:** Set initial state values carefully
- **Forgetting impossible states:** Initialize to inf or -inf as needed

### Optimization Opportunities
- Space: Usually reducible to O(states) since we only need previous step
- Time: Sometimes can precompute transitions
- For small state count, use explicit variables instead of array

### What Interviewers Look For
- Ability to model problem as state machine
- Clean, systematic approach
- Correct handling of all transitions
- Understanding of complexity

## Corner Cases

- **Empty input:** Handle before state machine
- **Single element:** May skip transitions entirely
- **Impossible to reach goal:** Check if final state is reachable
- **Negative values:** May affect min/max logic

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Best Time to Buy and Sell Stock with Cooldown | Medium | [LeetCode 309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown) | 3 states |
| Knight Dialer | Medium | [LeetCode 935](https://leetcode.com/problems/knight-dialer) | 10 states |
| Paint House II | Hard | [LeetCode 265](https://leetcode.com/problems/paint-house-ii) | K colors |
| Domino and Tromino Tiling | Medium | [LeetCode 790](https://leetcode.com/problems/domino-and-tromino-tiling) | Column states |
| Decode Ways II | Hard | [LeetCode 639](https://leetcode.com/problems/decode-ways-ii) | With wildcards |

### Recommended Practice Order
1. Paint House - simple 3-state
2. Knight Dialer - grid-based states
3. Best Time with Cooldown - stock states
4. Decode Ways II - string states

## Related Topics

- [Stock Problems](./18-stock-problems.md) - Major application area
- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
- [DP on Strings](./19-dp-on-strings.md) - Pattern matching states
