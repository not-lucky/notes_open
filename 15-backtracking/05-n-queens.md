# N-Queens

## Overview

The N-Queens problem asks to place N chess queens on an N×N chessboard so that no two queens threaten each other. Since queens can attack horizontally, vertically, and diagonally, no two queens can share the same row, column, or diagonal. For N=8 (standard chessboard), there are 92 distinct solutions.

This is the canonical example of a constraint satisfaction problem solved by backtracking. At each step, we try to place a queen in the next row, checking if it conflicts with previously placed queens. If we can't place a queen, we backtrack to the previous row and try a different column.

N-Queens is an interview classic that tests your ability to implement backtracking, manage state efficiently, and optimize constraint checking. It's frequently asked at top tech companies and often leads to discussions about pruning strategies and complexity analysis.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Find All Solutions | O(n!) | O(n!) | O(n!) | O(n) |
| Find One Solution | O(n!) | Variable | O(n!) | O(n) |
| With Constraint Optimization | O(n!) | Reduced constant | O(n!) | O(n) |

**Analysis:**
- At row 0, we have n choices; at row 1, at most n-1 (due to column constraint)
- Upper bound is n!, though diagonal constraints reduce actual branches significantly
- Space is O(n) for tracking queen positions and O(n) for recursion depth
- Constraint checking can be O(1) with proper data structures

## Key Concepts

### Queen Attack Rules

A queen at position (r, c) can attack:
- **Same row**: All cells (r, *)
- **Same column**: All cells (*, c)
- **Same diagonal**: Two diagonals through (r, c)

### Diagonal Identification

Two cells are on the same diagonal if:
- **Primary diagonal (↘)**: row - col is same
- **Anti-diagonal (↙)**: row + col is same

```
For a 4x4 board:
Primary diagonals (row - col):
-3 -2 -1  0
-2 -1  0  1
-1  0  1  2
 0  1  2  3

Anti-diagonals (row + col):
 0  1  2  3
 1  2  3  4
 2  3  4  5
 3  4  5  6
```

### State Representation

Track which columns and diagonals are attacked:
- `cols`: Set of attacked columns
- `diag1`: Set of attacked primary diagonals (row - col)
- `diag2`: Set of attacked anti-diagonals (row + col)

## Implementation

```python
def solve_n_queens(n: int) -> list[list[str]]:
    """
    Find all distinct N-Queens solutions.

    Args:
        n: Board size (n x n)

    Returns:
        List of solutions, each as list of strings representing the board
        'Q' for queen, '.' for empty

    Example:
        >>> solve_n_queens(4)
        [['.Q..', '...Q', 'Q...', '..Q.'],
         ['..Q.', 'Q...', '...Q', '.Q..']]
    """
    result = []
    # Track attacked columns and diagonals
    cols = set()
    diag1 = set()  # row - col
    diag2 = set()  # row + col

    # Track queen positions
    queens = []  # queens[i] = column of queen in row i

    def backtrack(row: int):
        if row == n:
            # All queens placed, record solution
            board = []
            for q_col in queens:
                board.append('.' * q_col + 'Q' + '.' * (n - q_col - 1))
            result.append(board)
            return

        for col in range(n):
            # Check if position is under attack
            if col in cols:
                continue
            if (row - col) in diag1:
                continue
            if (row + col) in diag2:
                continue

            # Place queen
            queens.append(col)
            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)

            # Recurse to next row
            backtrack(row + 1)

            # Remove queen (backtrack)
            queens.pop()
            cols.remove(col)
            diag1.remove(row - col)
            diag2.remove(row + col)

    backtrack(0)
    return result


def total_n_queens(n: int) -> int:
    """
    Count the number of distinct N-Queens solutions.

    More efficient than generating all solutions when only count needed.

    Args:
        n: Board size

    Returns:
        Number of distinct solutions

    Example:
        >>> total_n_queens(8)
        92
    """
    count = 0
    cols = set()
    diag1 = set()
    diag2 = set()

    def backtrack(row: int):
        nonlocal count

        if row == n:
            count += 1
            return

        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue

            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)

            backtrack(row + 1)

            cols.remove(col)
            diag1.remove(row - col)
            diag2.remove(row + col)

    backtrack(0)
    return count
```

### Variations

```python
def solve_n_queens_bitmask(n: int) -> int:
    """
    Count solutions using bitmask for O(1) constraint checking.

    Each bitmask represents which columns/diagonals are attacked.

    Args:
        n: Board size

    Returns:
        Number of solutions
    """
    count = 0
    all_ones = (1 << n) - 1  # n bits set to 1

    def backtrack(cols: int, diag1: int, diag2: int):
        nonlocal count

        if cols == all_ones:
            # All columns have queens
            count += 1
            return

        # Available positions: not attacked
        available = all_ones & ~(cols | diag1 | diag2)

        while available:
            # Get rightmost available position
            pos = available & -available
            available &= available - 1

            # Place queen and recurse
            backtrack(
                cols | pos,
                (diag1 | pos) << 1,  # Shift diagonal attack left
                (diag2 | pos) >> 1   # Shift anti-diagonal right
            )

    backtrack(0, 0, 0)
    return count


def n_queens_one_solution(n: int) -> list[str] | None:
    """
    Find any one valid N-Queens solution.

    Stops at first solution found, more efficient than finding all.

    Args:
        n: Board size

    Returns:
        One solution or None if no solution exists
    """
    cols = set()
    diag1 = set()
    diag2 = set()
    queens = []

    def backtrack(row: int) -> bool:
        if row == n:
            return True

        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue

            queens.append(col)
            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)

            if backtrack(row + 1):
                return True  # Found solution, stop

            queens.pop()
            cols.remove(col)
            diag1.remove(row - col)
            diag2.remove(row + col)

        return False

    if backtrack(0):
        return ['.' * c + 'Q' + '.' * (n - c - 1) for c in queens]
    return None
```

## Common Patterns

### Pattern 1: Row-by-Row Placement
**When to use:** Standard N-Queens and similar grid placement

**Approach:**
1. Process one row at a time (each row has exactly one queen)
2. Try each column in current row
3. Check constraints, place if valid, recurse
4. Backtrack if no valid column found

**Example problems:** N-Queens, N-Queens II

### Pattern 2: Constraint Sets
**When to use:** Multiple orthogonal constraints to track

**Approach:**
1. Maintain a set for each constraint dimension
2. Check membership before placing
3. Add to sets on placement, remove on backtrack

**Example problems:** N-Queens, Sudoku Solver

### Pattern 3: Bitmask Optimization
**When to use:** Need O(1) constraint operations

**Approach:**
1. Use bitmask to represent attacked positions
2. Use bit operations for checking and updating
3. Shift diagonals as you move to next row

**Example problems:** N-Queens II, Constrained placement problems

### Pattern 4: Early Termination
**When to use:** Only need one solution

**Approach:**
1. Return True/False instead of continuing
2. Check return value after recursion
3. Propagate success upward to stop search

**Example problems:** Any "find one solution" variant

## Interview Tips

### Questions to Ask the Interviewer
- Return all solutions or just count?
- What if n is very large? (Discuss complexity limitations)
- Any specific output format requirement?
- Should I optimize for time or clarity?

### Common Mistakes to Avoid
- **Checking only row/column**: Forgetting diagonal constraints
- **Wrong diagonal formula**: Mixing up row-col vs row+col
- **Not backtracking properly**: Forgetting to remove from all sets
- **Off-by-one in board construction**: Building wrong board string

### Optimization Opportunities
- Use bitmask for O(1) constraint checking
- Exploit symmetry: mirror solutions instead of full search
- For large n, use more sophisticated algorithms (CSP solvers)
- Early termination if only one solution needed

### What Interviewers Look For
- **Constraint understanding**: Correctly identify diagonal attack patterns
- **Clean state management**: Properly add/remove from constraint sets
- **Efficient checking**: O(1) checks instead of O(n)
- **Code organization**: Separate constraint logic from backtracking

## Corner Cases

- **n = 1:** Return [["Q"]] (trivial solution)
- **n = 2 or 3:** No solution exists
- **n = 4:** First interesting case with 2 solutions
- **Large n:** Solutions exist for all n ≥ 4
- **Output format:** Ensure board strings are correct length

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| N-Queens | Hard | [LeetCode 51](https://leetcode.com/problems/n-queens) | Generate all solutions |
| N-Queens II | Hard | [LeetCode 52](https://leetcode.com/problems/n-queens-ii) | Just count |
| Valid Sudoku | Medium | [LeetCode 36](https://leetcode.com/problems/valid-sudoku) | Similar constraint checking |
| Word Search | Medium | [LeetCode 79](https://leetcode.com/problems/word-search) | Grid backtracking |
| Robot Room Cleaner | Hard | [LeetCode 489](https://leetcode.com/problems/robot-room-cleaner) | Grid navigation |

### Recommended Practice Order
1. Start with N-Queens to understand the classic problem
2. Solve N-Queens II for counting optimization
3. Apply patterns to Sudoku Solver for more complex constraints

## Related Topics

- [Backtracking Introduction](./01-backtracking-intro.md) - Core concepts
- [Sudoku Solver](./06-sudoku-solver.md) - More complex constraint satisfaction
- [Word Search](./07-word-search.md) - Grid-based backtracking
- [Bit Manipulation](../16-bit-manipulation/README.md) - Bitmask optimization
