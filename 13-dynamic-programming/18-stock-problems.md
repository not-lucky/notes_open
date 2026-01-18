# Stock Problems

## Overview

Stock buying and selling problems form a classic family of DP problems where you must decide when to buy and sell stocks to maximize profit. Starting from the simplest "one transaction" variant, they build up to multiple transactions, cooldown periods, and transaction fees, each adding complexity to the state machine.

The key insight for these problems is modeling them as state machines. At any day, you can be in one of several states (holding stock, not holding, in cooldown), and you need to track the maximum profit achievable in each state. Transitions between states happen based on actions (buy, sell, cooldown).

These problems are interview favorites because they progressively test DP understanding. The simple variants can be solved with greedy approaches, but the harder ones require careful state machine design.

## Time and Space Complexity

| Problem | Time | Space | Space Optimized |
|---------|------|-------|-----------------|
| Best Time I (one transaction) | O(n) | O(1) | O(1) |
| Best Time II (unlimited) | O(n) | O(1) | O(1) |
| Best Time III (2 transactions) | O(n) | O(1) | O(1) |
| Best Time IV (k transactions) | O(n × k) | O(k) | O(k) |
| With Cooldown | O(n) | O(1) | O(1) |
| With Transaction Fee | O(n) | O(1) | O(1) |

**Analysis:**
- All problems process each day once
- k-transaction variant has O(k) states
- Space is typically reducible to O(k) or O(1)

## Key Concepts

### State Machine Approach

Model stock trading as transitions between states:

```
                sell
    ┌─────── HOLDING ──────┐
    │           ↑          │
buy │           │ buy      │ sell
    │           │          ↓
    └─────→ NOT_HOLDING ←──┘
                rest
```

For problems with cooldown:
```
            sell           cooldown
HOLDING ──────────→ COOLDOWN ──────────→ NOT_HOLDING
    ↑                                         │
    └─────────────────────────────────────────┘
                        buy
```

### State Definition

```
hold[i] = max profit on day i if we ARE holding a stock
cash[i] = max profit on day i if we are NOT holding a stock

Transitions:
hold[i] = max(hold[i-1], cash[i-1] - prices[i])
          (keep holding) (buy today)

cash[i] = max(cash[i-1], hold[i-1] + prices[i])
          (stay cashed)  (sell today)
```

### Multiple Transactions Extension

For k transactions:
```
hold[j] = max profit holding stock, having done j-1 buys
cash[j] = max profit not holding, having done j sells

hold[j] = max(hold[j], cash[j-1] - price)
cash[j] = max(cash[j], hold[j] + price)
```

## Implementation

### Best Time to Buy and Sell Stock I (One Transaction)

```python
def max_profit_one(prices: list[int]) -> int:
    """
    One transaction allowed. Find max profit.

    Track minimum price seen so far and max profit possible.

    Time: O(n)
    Space: O(1)
    """
    if not prices:
        return 0

    min_price = float('inf')
    max_profit = 0

    for price in prices:
        min_price = min(min_price, price)
        max_profit = max(max_profit, price - min_price)

    return max_profit
```

### Best Time to Buy and Sell Stock II (Unlimited Transactions)

```python
def max_profit_unlimited(prices: list[int]) -> int:
    """
    Unlimited transactions. Can't hold multiple stocks at once.

    Greedy: collect every positive price difference.

    Time: O(n)
    Space: O(1)
    """
    profit = 0
    for i in range(1, len(prices)):
        if prices[i] > prices[i - 1]:
            profit += prices[i] - prices[i - 1]
    return profit


def max_profit_unlimited_dp(prices: list[int]) -> int:
    """
    DP version using state machine.

    Time: O(n)
    Space: O(1)
    """
    if not prices:
        return 0

    cash = 0  # Max profit not holding
    hold = -prices[0]  # Max profit holding (bought on day 0)

    for i in range(1, len(prices)):
        new_cash = max(cash, hold + prices[i])
        new_hold = max(hold, cash - prices[i])
        cash, hold = new_cash, new_hold

    return cash
```

### Best Time to Buy and Sell Stock III (Two Transactions)

```python
def max_profit_two_transactions(prices: list[int]) -> int:
    """
    At most 2 transactions allowed.

    Track 4 states:
    - hold1: holding after 1st buy
    - cash1: sold after 1st sell
    - hold2: holding after 2nd buy
    - cash2: sold after 2nd sell

    Time: O(n)
    Space: O(1)
    """
    if not prices:
        return 0

    hold1 = hold2 = float('-inf')
    cash1 = cash2 = 0

    for price in prices:
        # Order matters: process 2nd transaction first
        cash2 = max(cash2, hold2 + price)
        hold2 = max(hold2, cash1 - price)
        cash1 = max(cash1, hold1 + price)
        hold1 = max(hold1, -price)

    return cash2
```

### Best Time to Buy and Sell Stock IV (K Transactions)

```python
def max_profit_k_transactions(k: int, prices: list[int]) -> int:
    """
    At most k transactions allowed.

    Time: O(n × k)
    Space: O(k)
    """
    if not prices or k == 0:
        return 0

    n = len(prices)

    # If k >= n/2, we can make unlimited transactions
    if k >= n // 2:
        return sum(max(0, prices[i] - prices[i - 1]) for i in range(1, n))

    # hold[j] = max profit holding stock, having used j buys
    # cash[j] = max profit not holding, having completed j transactions
    hold = [float('-inf')] * (k + 1)
    cash = [0] * (k + 1)

    for price in prices:
        for j in range(k, 0, -1):
            cash[j] = max(cash[j], hold[j] + price)
            hold[j] = max(hold[j], cash[j - 1] - price)

    return cash[k]
```

### Best Time with Cooldown

```python
def max_profit_cooldown(prices: list[int]) -> int:
    """
    After selling, must wait one day before buying.

    States:
    - hold: holding stock
    - cash: not holding, can buy
    - cooldown: just sold, must wait

    Time: O(n)
    Space: O(1)
    """
    if not prices:
        return 0

    hold = float('-inf')  # Holding stock
    cash = 0              # Not holding, can buy
    cooldown = 0          # Just sold, must wait

    for price in prices:
        new_hold = max(hold, cash - price)        # Keep or buy
        new_cash = max(cash, cooldown)            # Keep or come out of cooldown
        new_cooldown = hold + price               # Sell today

        hold, cash, cooldown = new_hold, new_cash, new_cooldown

    return max(cash, cooldown)
```

### Best Time with Transaction Fee

```python
def max_profit_with_fee(prices: list[int], fee: int) -> int:
    """
    Each transaction has a fee (paid on sell).

    Time: O(n)
    Space: O(1)
    """
    if not prices:
        return 0

    cash = 0
    hold = -prices[0]

    for i in range(1, len(prices)):
        new_cash = max(cash, hold + prices[i] - fee)
        new_hold = max(hold, cash - prices[i])
        cash, hold = new_cash, new_hold

    return cash
```

### Unified Stock Solution

```python
def max_profit_general(prices: list[int], k: int = float('inf'),
                       cooldown: int = 0, fee: int = 0) -> int:
    """
    General solution handling all variants.

    k: max transactions (inf = unlimited)
    cooldown: days to wait after selling
    fee: transaction fee per trade

    Time: O(n × min(k, n))
    Space: O(min(k, n))
    """
    if not prices:
        return 0

    n = len(prices)

    # If unlimited transactions
    if k >= n // 2:
        k = n // 2

    # hold[j][c] = max profit holding, j transactions done, c cooldown days left
    # Simplify for common cases

    # For k transactions with possible cooldown
    hold = [[float('-inf')] * (cooldown + 1) for _ in range(k + 1)]
    cash = [[0] * (cooldown + 1) for _ in range(k + 1)]

    for price in prices:
        for j in range(k, 0, -1):
            # Update cash (can come from hold + sell or stay in cash)
            for c in range(cooldown, -1, -1):
                if c < cooldown:
                    cash[j][c] = max(cash[j][c], cash[j][c + 1])
                new_cash = max(cash[j][c], hold[j][c] + price - fee)
                cash[j][c] = new_cash

            # Update hold (can come from cash + buy or stay in hold)
            for c in range(cooldown + 1):
                if c == 0:
                    hold[j][c] = max(hold[j][c], cash[j - 1][cooldown] - price)
                else:
                    hold[j][c] = hold[j][c - 1]

    return max(cash[j][0] for j in range(k + 1))
```

## Common Patterns

### Pattern 1: Track Min Price (One Transaction)

**When to use:** Single buy/sell

**Approach:**
1. Track minimum price seen so far
2. At each day, check profit if selling
3. Return max profit

**Example problems:** Best Time I

### Pattern 2: State Machine (Multiple States)

**When to use:** Multiple transactions, cooldowns, fees

**Approach:**
1. Define states (hold, cash, cooldown)
2. Write transition equations
3. Process each day, update states

**Example problems:** Best Time II-IV, Cooldown, Fee

### Pattern 3: K-Transaction with Arrays

**When to use:** Limited number of transactions

**Approach:**
1. hold[j], cash[j] for j transactions
2. Update in reverse order (j = k to 1)
3. Handle k >= n/2 as unlimited

**Example problems:** Best Time III, IV

## Interview Tips

### Questions to Ask the Interviewer
- Is there a limit on transactions?
- Is there a cooldown period?
- Are there transaction fees?
- Can we buy and sell on the same day?

### Common Mistakes to Avoid
- **Wrong update order:** For k transactions, update j in reverse
- **Forgetting to handle k >= n/2:** Optimization for unlimited case
- **Wrong initial values:** hold starts at -inf or -price[0]
- **Cooldown state transitions:** Be careful about which state can transition where

### Optimization Opportunities
- Space: Always reducible to O(k) or O(1)
- For k >= n/2: Convert to unlimited (greedy)
- State machine approach generalizes to all variants

### What Interviewers Look For
- Recognizing which variant is being asked
- Clean state machine formulation
- Correct handling of edge cases
- Ability to extend to harder variants

## Corner Cases

- **Empty prices:** Return 0
- **Single day:** Return 0 (can't complete transaction)
- **Decreasing prices:** Return 0 (no profitable trade)
- **k = 0:** Return 0
- **k larger than needed:** Treat as unlimited

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Best Time I | Easy | [LeetCode 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock) | One transaction |
| Best Time II | Medium | [LeetCode 122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii) | Unlimited |
| Best Time III | Hard | [LeetCode 123](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii) | Two transactions |
| Best Time IV | Hard | [LeetCode 188](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv) | K transactions |
| With Cooldown | Medium | [LeetCode 309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown) | Cooldown period |
| With Transaction Fee | Medium | [LeetCode 714](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee) | Fee per trade |

### Recommended Practice Order
1. Best Time I - understand basics
2. Best Time II - greedy or DP
3. With Transaction Fee - add constraint
4. With Cooldown - state machine
5. Best Time III, IV - k transactions

## Related Topics

- [State Machine DP](./22-state-machine-dp.md) - General state machine patterns
- [House Robber](./05-house-robber.md) - Similar "take or skip" logic
- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
