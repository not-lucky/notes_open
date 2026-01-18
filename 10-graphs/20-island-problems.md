# Island Problems

## Overview

Island problems are a category of graph problems where a 2D grid represents land (1s) and water (0s). Connected land cells form "islands," and problems ask about counting, measuring, or modifying these islands.

These problems treat the grid as an implicit graph where each cell is a vertex and adjacent cells (typically 4-directional) are connected by edges. **DFS** and **BFS** are the primary solving techniques, with **Union-Find** as an alternative for certain variations.

Island problems are extremely popular in interviews because they test graph traversal, recursion, and the ability to model problems as graphs. Variations include counting islands, finding maximum area, calculating perimeter, and handling dynamic changes.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Count islands (DFS/BFS) | O(M × N) | O(M × N) |
| Max area of island | O(M × N) | O(M × N) |
| Island perimeter | O(M × N) | O(1) |

**Analysis:**
- Each cell visited at most once: O(M × N)
- DFS recursion depth can be O(M × N) in worst case
- Modifying grid in-place saves visited set space

## Key Concepts

### Grid as Graph

Each cell (r, c) is a vertex. Neighbors are typically 4-directional:

```python
directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]  # right, down, left, up

# 8-directional for some problems
directions_8 = [(-1,-1), (-1,0), (-1,1), (0,-1), (0,1), (1,-1), (1,0), (1,1)]
```

### In-Place Marking

Often we can modify the grid to mark visited cells:

```python
def dfs(r, c):
    if r < 0 or r >= rows or c < 0 or c >= cols:
        return
    if grid[r][c] != '1':
        return

    grid[r][c] = '0'  # Mark as visited (sink the island)

    for dr, dc in directions:
        dfs(r + dr, c + dc)
```

### Island Counting

To count islands:
1. Iterate through all cells
2. When finding land ('1'), increment count and sink entire island
3. Continue until all cells processed

### Area Calculation

To find island area:
1. DFS/BFS from a land cell
2. Count cells visited during traversal
3. Return the count

## Implementation

```python
from collections import deque
from typing import List, Set, Tuple

def num_islands(grid: List[List[str]]) -> int:
    """
    Number of Islands (LeetCode 200).
    Count the number of islands in a grid.

    Time: O(M × N)
    Space: O(M × N) for DFS stack
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    count = 0

    def dfs(r: int, c: int) -> None:
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return
        if grid[r][c] != '1':
            return

        grid[r][c] = '0'  # Sink the island

        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                dfs(r, c)
                count += 1

    return count


def max_area_of_island(grid: List[List[int]]) -> int:
    """
    Max Area of Island (LeetCode 695).
    Find the largest island by area.

    Time: O(M × N)
    Space: O(M × N)
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    max_area = 0

    def dfs(r: int, c: int) -> int:
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return 0
        if grid[r][c] != 1:
            return 0

        grid[r][c] = 0  # Mark visited
        area = 1

        area += dfs(r + 1, c)
        area += dfs(r - 1, c)
        area += dfs(r, c + 1)
        area += dfs(r, c - 1)

        return area

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1:
                max_area = max(max_area, dfs(r, c))

    return max_area


def island_perimeter(grid: List[List[int]]) -> int:
    """
    Island Perimeter (LeetCode 463).
    Calculate the perimeter of the island.

    Time: O(M × N)
    Space: O(1)
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    perimeter = 0

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1:
                # Each land cell contributes 4, minus shared edges
                perimeter += 4

                # Check right neighbor
                if c + 1 < cols and grid[r][c + 1] == 1:
                    perimeter -= 2  # Shared edge

                # Check bottom neighbor
                if r + 1 < rows and grid[r + 1][c] == 1:
                    perimeter -= 2  # Shared edge

    return perimeter


def surrounded_regions(board: List[List[str]]) -> None:
    """
    Surrounded Regions (LeetCode 130).
    Capture all 'O's not connected to border.
    Modifies board in-place.

    Time: O(M × N)
    Space: O(M × N)
    """
    if not board or not board[0]:
        return

    rows, cols = len(board), len(board[0])

    def dfs(r: int, c: int) -> None:
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return
        if board[r][c] != 'O':
            return

        board[r][c] = 'E'  # Mark as escape (connected to border)

        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    # Mark all 'O's connected to border
    for r in range(rows):
        dfs(r, 0)
        dfs(r, cols - 1)
    for c in range(cols):
        dfs(0, c)
        dfs(rows - 1, c)

    # Flip: 'O' -> 'X' (captured), 'E' -> 'O' (escaped)
    for r in range(rows):
        for c in range(cols):
            if board[r][c] == 'O':
                board[r][c] = 'X'
            elif board[r][c] == 'E':
                board[r][c] = 'O'


def num_distinct_islands(grid: List[List[int]]) -> int:
    """
    Number of Distinct Islands (LeetCode 694).
    Count islands with unique shapes.

    Time: O(M × N)
    Space: O(M × N)
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    unique_shapes: Set[Tuple] = set()

    def dfs(r: int, c: int, path: List[str], direction: str) -> None:
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return
        if grid[r][c] != 1:
            return

        grid[r][c] = 0
        path.append(direction)

        dfs(r + 1, c, path, 'D')  # Down
        dfs(r - 1, c, path, 'U')  # Up
        dfs(r, c + 1, path, 'R')  # Right
        dfs(r, c - 1, path, 'L')  # Left

        path.append('B')  # Backtrack marker

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1:
                path: List[str] = []
                dfs(r, c, path, 'S')  # Start
                unique_shapes.add(tuple(path))

    return len(unique_shapes)


def flood_fill(
    image: List[List[int]],
    sr: int,
    sc: int,
    color: int
) -> List[List[int]]:
    """
    Flood Fill (LeetCode 733).
    Fill connected region with new color.

    Time: O(M × N)
    Space: O(M × N)
    """
    if not image or image[sr][sc] == color:
        return image

    rows, cols = len(image), len(image[0])
    original_color = image[sr][sc]

    def dfs(r: int, c: int) -> None:
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return
        if image[r][c] != original_color:
            return

        image[r][c] = color
        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    dfs(sr, sc)
    return image


# Example usage
if __name__ == "__main__":
    # Number of islands
    grid = [
        ['1', '1', '0', '0', '0'],
        ['1', '1', '0', '0', '0'],
        ['0', '0', '1', '0', '0'],
        ['0', '0', '0', '1', '1']
    ]
    # Make a copy for each test
    print(f"Number of islands: {num_islands([row[:] for row in grid])}")

    # Max area
    grid_int = [
        [0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0],
        [0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 0, 0, 0],
        [0, 1, 1, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0],
        [0, 1, 0, 0, 1, 1, 0, 0, 1, 0, 1, 0, 0],
    ]
    print(f"Max area: {max_area_of_island([row[:] for row in grid_int])}")

    # Island perimeter
    grid_perim = [[0, 1, 0, 0], [1, 1, 1, 0], [0, 1, 0, 0], [1, 1, 0, 0]]
    print(f"Perimeter: {island_perimeter(grid_perim)}")
```

### Union-Find for Islands

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.count = 0

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py:
            return False
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        self.count -= 1
        return True

    def add(self, x):
        if self.parent[x] == x:
            self.count += 1


def num_islands_union_find(grid: List[List[str]]) -> int:
    """Number of islands using Union-Find."""
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    uf = UnionFind(rows * cols)

    def index(r, c):
        return r * cols + c

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                uf.add(index(r, c))

                # Union with right and bottom neighbors
                if c + 1 < cols and grid[r][c + 1] == '1':
                    uf.add(index(r, c + 1))
                    uf.union(index(r, c), index(r, c + 1))

                if r + 1 < rows and grid[r + 1][c] == '1':
                    uf.add(index(r + 1, c))
                    uf.union(index(r, c), index(r + 1, c))

    return uf.count
```

## Common Patterns

### Pattern 1: Flood Fill / DFS Marking
**When to use:** Process connected regions, count/measure islands.

**Approach:**
1. Find unvisited land cell
2. DFS/BFS to mark all connected land
3. Count, measure, or modify as needed

**Example problems:** Number of Islands, Max Area, Flood Fill

### Pattern 2: Border-Connected Check
**When to use:** Identify regions connected to grid boundary.

**Approach:**
1. Start DFS/BFS from all border cells
2. Mark all connected cells as "safe"
3. Process remaining cells differently

**Example problems:** Surrounded Regions, Pacific Atlantic Water Flow

### Pattern 3: Island Shape Signature
**When to use:** Compare island shapes for uniqueness.

**Approach:**
1. Record traversal path as signature
2. Include direction and backtrack markers
3. Use set to track unique signatures

**Example problems:** Number of Distinct Islands

## Interview Tips

### Questions to Ask the Interviewer
- "Is 4-directional or 8-directional connectivity?"
- "Can I modify the grid in place?"
- "Are there multiple islands or guaranteed to be one?"
- "What if grid is empty or all water?"

### Common Mistakes to Avoid
- Forgetting to check bounds before accessing grid
- Not marking cells as visited (infinite loop)
- Using wrong connectivity (4 vs 8 directions)
- Not handling edge cases (empty grid, all water)

### Optimization Opportunities
- Modify grid in place to avoid visited set
- Iterative BFS to avoid stack overflow
- Early termination when answer found

### What Interviewers Look For
- Clean DFS/BFS implementation
- Correct boundary checking
- Understanding of connected components
- Efficient space usage (in-place when possible)

## Corner Cases

- **Empty grid:** Return 0 or appropriate default
- **All water:** No islands, return 0
- **All land:** One island covering entire grid
- **Single cell:** One island of area 1
- **L-shaped island:** Ensure DFS reaches all parts
- **Diagonal only:** Not connected in 4-directional

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Number of Islands | Medium | [LeetCode 200](https://leetcode.com/problems/number-of-islands) | Classic counting |
| Max Area of Island | Medium | [LeetCode 695](https://leetcode.com/problems/max-area-of-island) | Area calculation |
| Island Perimeter | Easy | [LeetCode 463](https://leetcode.com/problems/island-perimeter) | Perimeter counting |
| Surrounded Regions | Medium | [LeetCode 130](https://leetcode.com/problems/surrounded-regions) | Border connection |
| Number of Distinct Islands | Medium | [LeetCode 694](https://leetcode.com/problems/number-of-distinct-islands) | Shape comparison |
| Making A Large Island | Hard | [LeetCode 827](https://leetcode.com/problems/making-a-large-island) | Island merging |

### Recommended Practice Order
1. Start with "Number of Islands" for basic technique
2. Practice "Max Area of Island" for area counting
3. Challenge yourself with "Surrounded Regions" for boundary logic

## Related Topics

- [DFS](./04-dfs.md) - Primary traversal for islands
- [BFS](./03-bfs.md) - Alternative traversal
- [Connected Components](./05-connected-components.md) - Islands are components
- [Union-Find](./14-union-find.md) - Alternative approach
