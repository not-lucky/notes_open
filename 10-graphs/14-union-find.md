# Union-Find (Disjoint Set Union)

## Overview

Union-Find, also known as Disjoint Set Union (DSU), is a data structure that tracks elements partitioned into disjoint (non-overlapping) sets. It supports two primary operations: **find** (determine which set an element belongs to) and **union** (merge two sets).

With two key optimizations—**path compression** and **union by rank**—Union-Find achieves nearly constant time O(α(n)) per operation, where α is the inverse Ackermann function. In practice, this is effectively O(1).

Union-Find excels at problems involving connectivity, grouping, and dynamic graph operations. It's essential for Kruskal's MST algorithm, detecting cycles in undirected graphs, and tracking connected components.

## Time and Space Complexity

| Operation | Time (amortized) | Space |
|-----------|------------------|-------|
| Find | O(α(n)) ≈ O(1) | - |
| Union | O(α(n)) ≈ O(1) | - |
| Initialize | O(n) | O(n) |

**Analysis:**
- α(n) is the inverse Ackermann function, ≤ 5 for any practical n
- Path compression flattens the tree during find
- Union by rank keeps trees shallow

## Key Concepts

### Disjoint Sets

Each element belongs to exactly one set. Sets are identified by a representative (root):

```
Initial: {0} {1} {2} {3} {4}
After union(0, 1): {0, 1} {2} {3} {4}
After union(2, 3): {0, 1} {2, 3} {4}
After union(0, 2): {0, 1, 2, 3} {4}
```

### Tree Representation

Each set is represented as a tree with the root as representative:
- `parent[x]` points to x's parent
- If `parent[x] == x`, x is a root

```
After unions:
    0
   / \
  1   2
      |
      3

find(3) = 0 (root)
find(1) = 0 (root)
```

### Path Compression

During find, make every node point directly to the root:

```python
def find(x):
    if parent[x] != x:
        parent[x] = find(parent[x])  # Path compression
    return parent[x]
```

Before: 3 → 2 → 0
After find(3): 3 → 0, 2 → 0

### Union by Rank

Always attach the shorter tree under the taller one:

```python
def union(x, y):
    px, py = find(x), find(y)
    if rank[px] < rank[py]:
        parent[px] = py
    elif rank[px] > rank[py]:
        parent[py] = px
    else:
        parent[py] = px
        rank[px] += 1
```

This keeps trees shallow, ensuring efficient find operations.

## Implementation

```python
from typing import List, Optional

class UnionFind:
    """
    Union-Find with path compression and union by rank.

    Time: O(α(n)) ≈ O(1) per operation
    Space: O(n)
    """

    def __init__(self, n: int):
        """
        Initialize n elements in n separate sets.

        Args:
            n: Number of elements (0 to n-1)
        """
        self.parent = list(range(n))
        self.rank = [0] * n
        self.count = n  # Number of disjoint sets

    def find(self, x: int) -> int:
        """
        Find the root (representative) of set containing x.
        Uses path compression for efficiency.
        """
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        """
        Merge sets containing x and y.
        Uses union by rank to keep trees shallow.

        Returns:
            True if x and y were in different sets (union performed)
            False if x and y were already in same set
        """
        px, py = self.find(x), self.find(y)

        if px == py:
            return False  # Already in same set

        # Union by rank
        if self.rank[px] < self.rank[py]:
            px, py = py, px  # Make px the larger tree

        self.parent[py] = px

        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1

        self.count -= 1
        return True

    def connected(self, x: int, y: int) -> bool:
        """Check if x and y are in the same set."""
        return self.find(x) == self.find(y)

    def get_count(self) -> int:
        """Return the number of disjoint sets."""
        return self.count


class UnionFindWithSize:
    """
    Union-Find that also tracks set sizes.
    Uses union by size instead of rank.
    """

    def __init__(self, n: int):
        self.parent = list(range(n))
        self.size = [1] * n
        self.count = n

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        px, py = self.find(x), self.find(y)

        if px == py:
            return False

        # Union by size: attach smaller to larger
        if self.size[px] < self.size[py]:
            px, py = py, px

        self.parent[py] = px
        self.size[px] += self.size[py]
        self.count -= 1
        return True

    def get_size(self, x: int) -> int:
        """Return size of set containing x."""
        return self.size[self.find(x)]


def count_components(n: int, edges: List[List[int]]) -> int:
    """
    Count connected components using Union-Find.
    """
    uf = UnionFind(n)
    for u, v in edges:
        uf.union(u, v)
    return uf.get_count()


def find_redundant_connection(edges: List[List[int]]) -> List[int]:
    """
    Redundant Connection (LeetCode 684).
    Find the edge that creates a cycle.
    """
    n = len(edges)
    uf = UnionFind(n + 1)  # 1-indexed

    for u, v in edges:
        if not uf.union(u, v):
            return [u, v]  # This edge creates a cycle

    return []


def num_provinces(is_connected: List[List[int]]) -> int:
    """
    Number of Provinces (LeetCode 547).
    Count friend circles using adjacency matrix.
    """
    n = len(is_connected)
    uf = UnionFind(n)

    for i in range(n):
        for j in range(i + 1, n):
            if is_connected[i][j]:
                uf.union(i, j)

    return uf.get_count()


def earliest_friends(
    n: int,
    logs: List[List[int]]
) -> int:
    """
    The Earliest Moment When Everyone Become Friends (LeetCode 1101).
    Sort by timestamp and find when all connected.
    """
    logs.sort(key=lambda x: x[0])  # Sort by timestamp
    uf = UnionFind(n)

    for timestamp, x, y in logs:
        uf.union(x, y)
        if uf.get_count() == 1:
            return timestamp

    return -1  # Never all connected


# Example usage
if __name__ == "__main__":
    # Basic usage
    uf = UnionFind(5)
    print(f"Initial sets: {uf.get_count()}")  # 5

    uf.union(0, 1)
    uf.union(2, 3)
    print(f"After 2 unions: {uf.get_count()}")  # 3

    uf.union(1, 3)
    print(f"After connecting: {uf.get_count()}")  # 2

    print(f"0 and 3 connected: {uf.connected(0, 3)}")  # True
    print(f"0 and 4 connected: {uf.connected(0, 4)}")  # False

    # Find redundant connection
    edges = [[1, 2], [1, 3], [2, 3]]
    print(f"Redundant edge: {find_redundant_connection(edges)}")
```

### Weighted Union-Find

```python
class WeightedUnionFind:
    """
    Union-Find with weighted edges.
    Useful for problems like Evaluate Division.
    """

    def __init__(self, n: int):
        self.parent = list(range(n))
        self.weight = [1.0] * n  # weight[x] = value of x / value of parent[x]

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            root = self.find(self.parent[x])
            self.weight[x] *= self.weight[self.parent[x]]
            self.parent[x] = root
        return self.parent[x]

    def union(self, x: int, y: int, val: float) -> None:
        """
        Union with weight: x / y = val
        """
        px, py = self.find(x), self.find(y)
        if px != py:
            # x/px = weight[x], y/py = weight[y]
            # x/y = val, so px/py = (y/x) * (x/px) * (py/y) = val * weight[x] / weight[y]
            self.parent[px] = py
            self.weight[px] = val * self.weight[y] / self.weight[x]

    def query(self, x: int, y: int) -> float:
        """Return x / y if in same set, else -1."""
        px, py = self.find(x), self.find(y)
        if px != py:
            return -1.0
        return self.weight[x] / self.weight[y]
```

## Common Patterns

### Pattern 1: Connected Components
**When to use:** Counting or tracking connected groups.

**Approach:**
1. Initialize Union-Find with n elements
2. Union elements that are connected
3. Count = initial n - number of unions performed

**Example problems:** Number of Provinces, Connected Components

### Pattern 2: Cycle Detection
**When to use:** Detecting if adding edge creates cycle.

**Approach:**
1. For each edge (u, v):
2. If find(u) == find(v), cycle exists
3. Otherwise, union(u, v)

**Example problems:** Redundant Connection, Graph Valid Tree

### Pattern 3: Dynamic Connectivity
**When to use:** Processing queries about connectivity over time.

**Approach:**
1. Process events in order
2. Use union for connections
3. Use find/connected for queries

**Example problems:** Earliest Moment Friends, Satisfiability of Equations

## Interview Tips

### Questions to Ask the Interviewer
- "Do I need to track set sizes?"
- "Will there be queries about specific sets?"
- "Is the connectivity dynamic (changing over time)?"
- "Should I handle weighted relationships?"

### Common Mistakes to Avoid
- Forgetting path compression (performance)
- Not implementing union by rank/size
- Off-by-one with 1-indexed vertices
- Returning wrong value for already-connected union

### Optimization Opportunities
- Use `count` to track number of components
- Use `size` array instead of `rank` if sizes needed
- Early termination when all connected

### What Interviewers Look For
- Correct implementation of find with path compression
- Union by rank or size
- Understanding of nearly O(1) amortized complexity
- Knowing when Union-Find is the right tool

## Corner Cases

- **Single element:** One set, find(x) = x
- **All connected:** One set after n-1 unions
- **No edges:** n separate sets
- **Self-loops:** union(x, x) returns False
- **Duplicate unions:** Second union returns False
- **1-indexed vertices:** Adjust initialization size

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Number of Provinces | Medium | [LeetCode 547](https://leetcode.com/problems/number-of-provinces) | Count components |
| Redundant Connection | Medium | [LeetCode 684](https://leetcode.com/problems/redundant-connection) | Cycle detection |
| Accounts Merge | Medium | [LeetCode 721](https://leetcode.com/problems/accounts-merge) | Group by common email |
| Satisfiability of Equality Equations | Medium | [LeetCode 990](https://leetcode.com/problems/satisfiability-of-equality-equations) | Equality constraints |
| Evaluate Division | Medium | [LeetCode 399](https://leetcode.com/problems/evaluate-division) | Weighted Union-Find |

### Recommended Practice Order
1. Start with "Number of Provinces" for basic usage
2. Practice "Redundant Connection" for cycle detection
3. Challenge yourself with "Evaluate Division" for weighted version

## Related Topics

- [Kruskal's Algorithm](./13-kruskals-algorithm.md) - Uses Union-Find for MST
- [Cycle Detection (Undirected)](./06-cycle-detection-undirected.md) - Union-Find approach
- [Connected Components](./05-connected-components.md) - Alternative to DFS/BFS
- [Graph Basics](./01-graph-basics.md) - Understanding connectivity
