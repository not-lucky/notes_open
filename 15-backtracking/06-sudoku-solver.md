# Sudoku Solver

## Overview

Sudoku is a logic-based number puzzle where you fill a 9×9 grid with digits 1-9 such that each row, column, and 3×3 subgrid contains all digits exactly once. A Sudoku solver uses backtracking to systematically try digits in empty cells, validating constraints and backtracking when a conflict is detected.

The Sudoku solver extends the N-Queens constraint satisfaction pattern to multiple overlapping constraint groups: 9 rows, 9 columns, and 9 boxes—each requiring all digits 1-9. This makes it an excellent example of multi-constraint backtracking with pruning.

Sudoku appears in interviews as a test of constraint handling, state management, and optimization skills. It's a great problem for discussing trade-offs between simplicity and efficiency, particularly around constraint propagation and advanced solving techniques.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Simple Backtracking | O(1) | Variable | O(9^m) | O(m) |
| With Constraint Sets | O(1) | Reduced | O(9^m) | O(81) |
| With Propagation | O(1) | Much Reduced | O(9^m) | O(81) |

Where m = number of empty cells (up to 81).

**Analysis:**
- Worst case tries 9 options for each of m empty cells: O(9^m)
- In practice, constraint checking prunes most branches
- Space is O(m) for recursion stack, O(81) = O(1) for constraint sets
- Well-designed puzzles typically have unique solution and reasonable solve time

## Key Concepts

### Three Constraint Groups

Every cell (r, c) belongs to exactly:
1. **Row r**: 9 cells in row r
2. **Column c**: 9 cells in column c
3. **Box**: The 3×3 subgrid containing (r, c)

Box index formula: `box = (r // 3) * 3 + (c // 3)`

```
Box indices for 9x9 grid:
0 0 0 | 1 1 1 | 2 2 2
0 0 0 | 1 1 1 | 2 2 2
0 0 0 | 1 1 1 | 2 2 2
------+-------+------
3 3 3 | 4 4 4 | 5 5 5
3 3 3 | 4 4 4 | 5 5 5
3 3 3 | 4 4 4 | 5 5 5
------+-------+------
6 6 6 | 7 7 7 | 8 8 8
6 6 6 | 7 7 7 | 8 8 8
6 6 6 | 7 7 7 | 8 8 8
```

### Constraint Propagation

Before backtracking, we can reduce possibilities:
1. **Naked singles**: Cell has only one possible value
2. **Hidden singles**: Value can only go in one cell within a group
3. **Elimination**: Remove placed values from peer possibilities

### State Representation

Track what's already placed:
- `rows[r]`: Set of digits in row r
- `cols[c]`: Set of digits in column c
- `boxes[b]`: Set of digits in box b

## Implementation

```python
def solve_sudoku(board: list[list[str]]) -> None:
    """
    Solve Sudoku puzzle in-place.

    Args:
        board: 9x9 grid with digits '1'-'9' and '.' for empty

    Example:
        >>> board = [
        ...     ['5','3','.','.','7','.','.','.','.'],
        ...     ['6','.','.','1','9','5','.','.','.'],
        ...     # ... remaining rows
        ... ]
        >>> solve_sudoku(board)
        >>> # board is now filled with solution
    """
    # Initialize constraint sets
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]

    # Track empty cells
    empty = []

    # Populate constraints from initial board
    for r in range(9):
        for c in range(9):
            if board[r][c] != '.':
                num = int(board[r][c])
                rows[r].add(num)
                cols[c].add(num)
                boxes[(r // 3) * 3 + c // 3].add(num)
            else:
                empty.append((r, c))

    def backtrack(idx: int) -> bool:
        if idx == len(empty):
            return True  # All cells filled

        r, c = empty[idx]
        box_idx = (r // 3) * 3 + c // 3

        for num in range(1, 10):
            # Check constraints
            if num in rows[r] or num in cols[c] or num in boxes[box_idx]:
                continue

            # Place number
            board[r][c] = str(num)
            rows[r].add(num)
            cols[c].add(num)
            boxes[box_idx].add(num)

            # Recurse
            if backtrack(idx + 1):
                return True

            # Backtrack
            board[r][c] = '.'
            rows[r].remove(num)
            cols[c].remove(num)
            boxes[box_idx].remove(num)

        return False

    backtrack(0)


def is_valid_sudoku(board: list[list[str]]) -> bool:
    """
    Check if a Sudoku board configuration is valid.

    Args:
        board: 9x9 grid with digits '1'-'9' and '.' for empty

    Returns:
        True if current configuration is valid (may be incomplete)

    Example:
        >>> is_valid_sudoku([['5','3','.',...],...])
        True
    """
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]

    for r in range(9):
        for c in range(9):
            if board[r][c] == '.':
                continue

            num = int(board[r][c])
            box_idx = (r // 3) * 3 + c // 3

            if num in rows[r] or num in cols[c] or num in boxes[box_idx]:
                return False

            rows[r].add(num)
            cols[c].add(num)
            boxes[box_idx].add(num)

    return True
```

### Variations

```python
def solve_sudoku_optimized(board: list[list[str]]) -> bool:
    """
    Solve with Most Constrained Variable (MCV) heuristic.

    Always fill the cell with fewest possibilities first.
    """
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]

    # Initialize constraints
    for r in range(9):
        for c in range(9):
            if board[r][c] != '.':
                num = int(board[r][c])
                rows[r].add(num)
                cols[c].add(num)
                boxes[(r // 3) * 3 + c // 3].add(num)

    def get_candidates(r: int, c: int) -> set[int]:
        """Get valid candidates for cell (r, c)."""
        if board[r][c] != '.':
            return set()
        box_idx = (r // 3) * 3 + c // 3
        used = rows[r] | cols[c] | boxes[box_idx]
        return set(range(1, 10)) - used

    def find_mrv_cell():
        """Find cell with Minimum Remaining Values."""
        min_options = 10
        best_cell = None

        for r in range(9):
            for c in range(9):
                if board[r][c] == '.':
                    candidates = get_candidates(r, c)
                    if len(candidates) < min_options:
                        min_options = len(candidates)
                        best_cell = (r, c, candidates)

        return best_cell

    def backtrack() -> bool:
        result = find_mrv_cell()
        if result is None:
            return True  # Solved

        r, c, candidates = result
        if not candidates:
            return False  # No valid options

        box_idx = (r // 3) * 3 + c // 3

        for num in candidates:
            board[r][c] = str(num)
            rows[r].add(num)
            cols[c].add(num)
            boxes[box_idx].add(num)

            if backtrack():
                return True

            board[r][c] = '.'
            rows[r].remove(num)
            cols[c].remove(num)
            boxes[box_idx].remove(num)

        return False

    return backtrack()


def solve_sudoku_bitmask(board: list[list[str]]) -> None:
    """
    Solve using bitmasks for O(1) constraint checking.

    Each bitmask has bit i set if digit i is used.
    """
    rows = [0] * 9
    cols = [0] * 9
    boxes = [0] * 9
    empty = []

    for r in range(9):
        for c in range(9):
            if board[r][c] != '.':
                num = int(board[r][c])
                bit = 1 << num
                rows[r] |= bit
                cols[c] |= bit
                boxes[(r // 3) * 3 + c // 3] |= bit
            else:
                empty.append((r, c))

    def backtrack(idx: int) -> bool:
        if idx == len(empty):
            return True

        r, c = empty[idx]
        box_idx = (r // 3) * 3 + c // 3

        # Combine all constraints
        used = rows[r] | cols[c] | boxes[box_idx]

        for num in range(1, 10):
            bit = 1 << num
            if used & bit:
                continue

            board[r][c] = str(num)
            rows[r] |= bit
            cols[c] |= bit
            boxes[box_idx] |= bit

            if backtrack(idx + 1):
                return True

            board[r][c] = '.'
            rows[r] ^= bit
            cols[c] ^= bit
            boxes[box_idx] ^= bit

        return False

    backtrack(0)
```

## Common Patterns

### Pattern 1: Constraint Set Tracking
**When to use:** Multiple overlapping constraint groups

**Approach:**
1. Maintain sets for each constraint group
2. Check all relevant sets before placing
3. Update/revert all sets during backtracking

**Example problems:** Sudoku Solver, N-Queens, Graph Coloring

### Pattern 2: Cell-by-Cell Backtracking
**When to use:** Fill each empty position one at a time

**Approach:**
1. Find next empty cell
2. Try each valid value
3. Recurse, backtrack on failure

**Example problems:** Sudoku Solver, Crossword Puzzle

### Pattern 3: Minimum Remaining Values (MRV)
**When to use:** Want to prune more aggressively

**Approach:**
1. Instead of first empty cell, pick most constrained
2. Fewer options = less branching = faster
3. May detect unsolvability earlier

**Example problems:** Sudoku Solver, CSP problems

### Pattern 4: Constraint Propagation
**When to use:** Want to reduce backtracking

**Approach:**
1. After each placement, propagate effects
2. Find forced values (naked/hidden singles)
3. Only backtrack when no forced moves remain

**Example problems:** Advanced Sudoku solving, SAT solvers

## Interview Tips

### Questions to Ask the Interviewer
- Is there guaranteed to be exactly one solution?
- Should I modify the board in-place?
- Is there a time constraint? (Affects optimization level)
- What input representation should I expect?

### Common Mistakes to Avoid
- **Wrong box index formula**: Remember `(r // 3) * 3 + c // 3`
- **Not initializing constraints from given cells**: Must populate sets first
- **Forgetting to backtrack all constraints**: Update all three sets
- **Off-by-one with digits**: Sudoku uses 1-9, not 0-8

### Optimization Opportunities
- Use bitmasks for O(1) constraint checking
- Apply MRV heuristic to pick most constrained cell
- Precompute candidates for all cells
- Use constraint propagation before backtracking

### What Interviewers Look For
- **Constraint modeling**: Correctly identify row/col/box constraints
- **Efficient checking**: O(1) lookups instead of O(n) scans
- **Clean backtracking**: Proper state save/restore
- **Optimization awareness**: Discuss MRV, propagation even if not implemented

## Corner Cases

- **Already solved:** Should return immediately
- **Invalid initial state:** Handle gracefully (return False or throw)
- **Multiple solutions:** Standard Sudoku has exactly one
- **No solution:** Return False or indicate failure
- **All empty:** Valid input, should solve

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Valid Sudoku | Medium | [LeetCode 36](https://leetcode.com/problems/valid-sudoku) | Just validation |
| Sudoku Solver | Hard | [LeetCode 37](https://leetcode.com/problems/sudoku-solver) | Full solver |
| N-Queens | Hard | [LeetCode 51](https://leetcode.com/problems/n-queens) | Similar constraint pattern |
| Word Search II | Hard | [LeetCode 212](https://leetcode.com/problems/word-search-ii) | Grid with Trie |
| Crossword Puzzle | Hard | Various | Similar grid filling |

### Recommended Practice Order
1. Start with Valid Sudoku to understand constraints
2. Move to Sudoku Solver for full backtracking
3. Apply optimizations (MRV, bitmask) for interview depth

## Related Topics

- [Backtracking Introduction](./01-backtracking-intro.md) - Core concepts
- [N-Queens](./05-n-queens.md) - Simpler constraint satisfaction
- [Word Search](./07-word-search.md) - Grid backtracking
- [Bit Manipulation](../16-bit-manipulation/README.md) - Bitmask optimization
