# Matrix Traversal

## Overview

Matrix traversal involves visiting elements of a 2D array in specific patterns. Unlike simple row-by-row iteration, interview problems often require traversing matrices in spiral order, diagonal patterns, or other non-trivial sequences. Understanding these patterns is essential for 2D array manipulation.

Matrices appear frequently in interviews because they test your ability to manage multiple indices, handle boundaries, and think in two dimensions. Problems range from simple traversals to complex transformations like rotation and searching in sorted matrices.

The key to matrix problems is carefully tracking boundaries and understanding how row and column indices relate. Most solutions involve either simulation (following the pattern step by step) or transformation (mathematical relationships between positions).

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Full traversal | O(m × n) | O(1) iterator / O(m × n) result |
| Spiral order | O(m × n) | O(m × n) for result |
| Rotation | O(m × n) | O(1) in-place / O(m × n) new matrix |
| Search (sorted) | O(m + n) | O(1) |

**Analysis:**
- Must visit each cell: O(m × n) where m = rows, n = columns
- Space depends on whether we modify in-place or create new structure

## Key Concepts

### Matrix Basics

```python
def matrix_basics(matrix: list) -> dict:
    """
    Basic matrix operations and indexing.
    """
    if not matrix or not matrix[0]:
        return {"error": "Empty matrix"}

    rows = len(matrix)
    cols = len(matrix[0])

    # Access element at row r, column c
    r, c = 1, 2
    element = matrix[r][c]

    # Traverse row-by-row
    for row in matrix:
        for val in row:
            print(val, end=" ")

    # Traverse column-by-column
    for c in range(cols):
        for r in range(rows):
            print(matrix[r][c], end=" ")

    return {"rows": rows, "cols": cols}
```

### Direction Vectors

Common pattern for moving in a matrix:

```python
# 4 directions: right, down, left, up
DIRECTIONS = [(0, 1), (1, 0), (0, -1), (-1, 0)]

# 8 directions (including diagonals)
DIRECTIONS_8 = [
    (-1, -1), (-1, 0), (-1, 1),
    (0, -1),           (0, 1),
    (1, -1),  (1, 0),  (1, 1)
]

def get_neighbors(matrix: list, r: int, c: int) -> list:
    """Get valid 4-directional neighbors."""
    rows, cols = len(matrix), len(matrix[0])
    neighbors = []

    for dr, dc in DIRECTIONS:
        nr, nc = r + dr, c + dc
        if 0 <= nr < rows and 0 <= nc < cols:
            neighbors.append((nr, nc))

    return neighbors
```

### Boundary Tracking

For spiral and layer-based traversals:

```python
def boundary_pattern(matrix: list) -> None:
    """
    Track shrinking boundaries for layer-by-layer processing.
    """
    top, bottom = 0, len(matrix) - 1
    left, right = 0, len(matrix[0]) - 1

    while top <= bottom and left <= right:
        # Process current boundary layer
        # ... (depends on specific pattern)

        # Shrink boundaries
        top += 1
        bottom -= 1
        left += 1
        right -= 1
```

## Implementation

```python
def spiral_order(matrix: list) -> list:
    """
    Return elements in spiral order (clockwise from top-left).

    Args:
        matrix: 2D list

    Returns:
        List of elements in spiral order

    Example:
        >>> spiral_order([[1,2,3],[4,5,6],[7,8,9]])
        [1, 2, 3, 6, 9, 8, 7, 4, 5]
    """
    if not matrix or not matrix[0]:
        return []

    result = []
    top, bottom = 0, len(matrix) - 1
    left, right = 0, len(matrix[0]) - 1

    while top <= bottom and left <= right:
        # Traverse right
        for col in range(left, right + 1):
            result.append(matrix[top][col])
        top += 1

        # Traverse down
        for row in range(top, bottom + 1):
            result.append(matrix[row][right])
        right -= 1

        # Traverse left (if rows remain)
        if top <= bottom:
            for col in range(right, left - 1, -1):
                result.append(matrix[bottom][col])
            bottom -= 1

        # Traverse up (if columns remain)
        if left <= right:
            for row in range(bottom, top - 1, -1):
                result.append(matrix[row][left])
            left += 1

    return result


def generate_spiral_matrix(n: int) -> list:
    """
    Generate n x n matrix filled with 1 to n² in spiral order.

    Args:
        n: Size of matrix

    Returns:
        n x n matrix with spiral pattern
    """
    matrix = [[0] * n for _ in range(n)]
    top, bottom = 0, n - 1
    left, right = 0, n - 1
    num = 1

    while top <= bottom and left <= right:
        for col in range(left, right + 1):
            matrix[top][col] = num
            num += 1
        top += 1

        for row in range(top, bottom + 1):
            matrix[row][right] = num
            num += 1
        right -= 1

        if top <= bottom:
            for col in range(right, left - 1, -1):
                matrix[bottom][col] = num
                num += 1
            bottom -= 1

        if left <= right:
            for row in range(bottom, top - 1, -1):
                matrix[row][left] = num
                num += 1
            left += 1

    return matrix
```

### Diagonal Traversal

```python
def diagonal_traverse(matrix: list) -> list:
    """
    Traverse matrix diagonally (alternating direction).

    Example for 3x3:
    [1, 2, 4]      Traversal: 1, 2, 3, 4, 5, 6, 7, 8, 9
    [3, 5, 7]      (up-right, down-left, up-right, ...)
    [6, 8, 9]
    """
    if not matrix or not matrix[0]:
        return []

    rows, cols = len(matrix), len(matrix[0])
    result = []
    r, c = 0, 0
    going_up = True

    for _ in range(rows * cols):
        result.append(matrix[r][c])

        if going_up:
            if c == cols - 1:  # Hit right edge, go down
                r += 1
                going_up = False
            elif r == 0:  # Hit top edge, go right
                c += 1
                going_up = False
            else:  # Continue up-right
                r -= 1
                c += 1
        else:
            if r == rows - 1:  # Hit bottom edge, go right
                c += 1
                going_up = True
            elif c == 0:  # Hit left edge, go down
                r += 1
                going_up = True
            else:  # Continue down-left
                r += 1
                c -= 1

    return result


def get_diagonals(matrix: list) -> list:
    """
    Get all diagonals (top-left to bottom-right).

    Returns list of diagonals, each diagonal is a list.
    """
    if not matrix or not matrix[0]:
        return []

    rows, cols = len(matrix), len(matrix[0])
    diagonals = {}

    for r in range(rows):
        for c in range(cols):
            key = r - c  # Elements on same diagonal have same r-c
            if key not in diagonals:
                diagonals[key] = []
            diagonals[key].append(matrix[r][c])

    return list(diagonals.values())
```

### Matrix Rotation

```python
def rotate_90_clockwise(matrix: list) -> None:
    """
    Rotate matrix 90 degrees clockwise in-place.

    Strategy: Transpose then reverse each row.
    """
    n = len(matrix)

    # Transpose
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]

    # Reverse each row
    for row in matrix:
        row.reverse()


def rotate_90_counter_clockwise(matrix: list) -> None:
    """
    Rotate matrix 90 degrees counter-clockwise in-place.

    Strategy: Transpose then reverse each column.
    """
    n = len(matrix)

    # Transpose
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]

    # Reverse each column
    matrix.reverse()
```

### Search in Sorted Matrix

```python
def search_matrix(matrix: list, target: int) -> bool:
    """
    Search in row-wise and column-wise sorted matrix.

    Start from top-right corner:
    - If target < current, move left
    - If target > current, move down

    Time: O(m + n)
    """
    if not matrix or not matrix[0]:
        return False

    rows, cols = len(matrix), len(matrix[0])
    r, c = 0, cols - 1

    while r < rows and c >= 0:
        if matrix[r][c] == target:
            return True
        elif matrix[r][c] > target:
            c -= 1
        else:
            r += 1

    return False
```

## Common Patterns

### Pattern 1: Layer-by-Layer Processing

**When to use:** Spiral traversal, rotating outer rings

**Approach:**
1. Track four boundaries: top, bottom, left, right
2. Process current layer
3. Shrink boundaries

**Example problems:** Spiral Matrix, Rotate Image

### Pattern 2: Direction Cycling

**When to use:** Changing direction when hitting boundary

**Approach:**
1. Define direction vectors
2. Move in current direction
3. Change direction when boundary hit

**Example problems:** Diagonal Traverse, Spiral Matrix

```python
def direction_cycle_template(matrix, start_r, start_c):
    """Template for direction-based traversal."""
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]
    dir_idx = 0
    r, c = start_r, start_c

    while condition():
        # Process current cell
        process(matrix[r][c])

        # Try to move in current direction
        nr, nc = r + directions[dir_idx][0], c + directions[dir_idx][1]

        if is_valid(nr, nc):
            r, c = nr, nc
        else:
            # Change direction
            dir_idx = (dir_idx + 1) % 4
            r, c = r + directions[dir_idx][0], c + directions[dir_idx][1]
```

### Pattern 3: Transpose and Transform

**When to use:** Rotation, reflection, rearrangement

**Approach:**
1. Transpose matrix (swap rows and columns)
2. Apply additional transformation (reverse rows/columns)

**Example problems:** Rotate Image, Flip Image

## Interview Tips

### Questions to Ask the Interviewer

- "Is the matrix square (n×n) or rectangular (m×n)?"
- "Should I modify in-place or return new matrix?"
- "What if matrix is empty or has one element?"
- "For search, is it sorted by rows, columns, or both?"

### Common Mistakes to Avoid

- **Row/column confusion:** rows = len(matrix), cols = len(matrix[0])
- **Boundary off-by-one:** Careful with < vs <=
- **Forgetting single row/column:** Spiral with 1 row or 1 column
- **Infinite loops:** Ensure boundaries properly update

### Optimization Opportunities

- **In-place rotation:** Transpose + reverse avoids O(n²) extra space
- **Staircase search:** O(m+n) for sorted matrices
- **Cache locality:** Row-major traversal is faster in practice

### What Interviewers Look For

- Clear boundary management
- Handling edge cases (single row, single column)
- Clean code with meaningful variable names
- Understanding of in-place vs extra space trade-offs

## Corner Cases

- **Empty matrix:** Check `not matrix or not matrix[0]`
- **Single element:** Still valid, handle gracefully
- **Single row:** Only left-to-right traversal
- **Single column:** Only top-to-bottom traversal
- **Non-square matrix:** Boundaries differ for rows vs columns

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Spiral Matrix | Medium | [LeetCode 54](https://leetcode.com/problems/spiral-matrix) | Classic spiral |
| Spiral Matrix II | Medium | [LeetCode 59](https://leetcode.com/problems/spiral-matrix-ii) | Generate spiral |
| Rotate Image | Medium | [LeetCode 48](https://leetcode.com/problems/rotate-image) | In-place rotation |
| Diagonal Traverse | Medium | [LeetCode 498](https://leetcode.com/problems/diagonal-traverse) | Alternating diagonals |
| Search a 2D Matrix II | Medium | [LeetCode 240](https://leetcode.com/problems/search-a-2d-matrix-ii) | Staircase search |
| Set Matrix Zeroes | Medium | [LeetCode 73](https://leetcode.com/problems/set-matrix-zeroes) | In-place modification |
| Game of Life | Medium | [LeetCode 289](https://leetcode.com/problems/game-of-life) | Cell neighbor counting |

### Recommended Practice Order

1. Start with Spiral Matrix - fundamental pattern
2. Move to Rotate Image - transpose + reverse technique
3. Practice Diagonal Traverse - direction management
4. Challenge with Search a 2D Matrix II - efficient search
5. Master Set Matrix Zeroes - in-place modification

## Related Topics

- [Array Basics](./01-array-basics.md) - Foundation for matrix operations
- [Graphs](../10-graphs/README.md) - BFS/DFS on grids
- [Dynamic Programming](../13-dynamic-programming/README.md) - 2D DP on matrices
