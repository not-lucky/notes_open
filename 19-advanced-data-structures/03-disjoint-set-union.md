# Disjoint Set Union (Union-Find)

## Overview

Disjoint Set Union (DSU), also known as Union-Find, is a data structure that tracks a collection of disjoint (non-overlapping) sets. It supports two primary operations: finding which set an element belongs to (Find) and merging two sets (Union).

DSU is incredibly efficient with two optimizations: path compression and union by rank/size. These optimizations bring the amortized time complexity to nearly O(1) per operation, specifically O(α(n)) where α is the inverse Ackermann function, which is effectively constant for all practical purposes.

In interviews, DSU appears frequently in problems involving connectivity, cycle detection, and dynamic graph algorithms. It's essential for problems like detecting cycles in undirected graphs, Kruskal's minimum spanning tree, and determining connected components. Many FAANG companies test this data structure explicitly.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Find | O(1) | O(α(n)) | O(α(n)) | O(1) |
| Union | O(1) | O(α(n)) | O(α(n)) | O(1) |
| Build | O(n) | O(n) | O(n) | O(n) |

**Analysis:**
- α(n) is the inverse Ackermann function, which is ≤ 4 for any n ≤ 10^600
- In practice, consider O(α(n)) as O(1) for most problems
- Path compression flattens the tree during Find operations
- Union by rank ensures trees stay balanced
- Space is O(n) for parent and rank arrays

## Key Concepts

### Parent Array

Each element points to its parent. The root of a set points to itself. Finding the set is following parent pointers until reaching a root.

### Path Compression

During Find, make every node on the path point directly to the root. This flattens the tree, speeding up future operations.

```
Before:  1 -> 2 -> 3 -> 4 (root)
After:   1 -> 4
         2 -> 4
         3 -> 4
```

### Union by Rank/Size

When merging two sets, attach the smaller tree under the root of the larger tree. This prevents the tree from becoming a linked list.

- **Rank:** Approximates the depth of the tree
- **Size:** Uses actual count of elements

### Applications

- Connected components in graphs
- Cycle detection in undirected graphs
- Kruskal's MST algorithm
- Detecting redundant connections
- Percolation problems

## Implementation

```python
class DisjointSetUnion:
    """
    Disjoint Set Union with path compression and union by rank.

    Supports:
    - Find: O(α(n)) amortized
    - Union: O(α(n)) amortized
    - Connected check: O(α(n)) amortized
    """

    def __init__(self, n: int):
        """
        Initialize DSU with n elements (0 to n-1).

        Args:
            n: Number of elements
        """
        # Each element is its own parent initially
        self.parent = list(range(n))
        # Rank for union by rank optimization
        self.rank = [0] * n
        # Number of distinct sets
        self.num_sets = n

    def find(self, x: int) -> int:
        """
        Find the root/representative of the set containing x.
        Uses path compression for efficiency.

        Args:
            x: Element to find

        Returns:
            Root of the set containing x
        """
        if self.parent[x] != x:
            # Path compression: point directly to root
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        """
        Merge the sets containing x and y.
        Uses union by rank for efficiency.

        Args:
            x: First element
            y: Second element

        Returns:
            True if sets were different and merged, False if already same set
        """
        root_x = self.find(x)
        root_y = self.find(y)

        # Already in same set
        if root_x == root_y:
            return False

        # Union by rank: attach smaller tree under larger tree
        if self.rank[root_x] < self.rank[root_y]:
            root_x, root_y = root_y, root_x

        self.parent[root_y] = root_x

        if self.rank[root_x] == self.rank[root_y]:
            self.rank[root_x] += 1

        self.num_sets -= 1
        return True

    def connected(self, x: int, y: int) -> bool:
        """
        Check if x and y are in the same set.

        Args:
            x: First element
            y: Second element

        Returns:
            True if in same set, False otherwise
        """
        return self.find(x) == self.find(y)

    def get_num_sets(self) -> int:
        """Return the number of distinct sets."""
        return self.num_sets


class DSUWithSize:
    """
    DSU variant using union by size instead of rank.
    Also tracks size of each set.
    """

    def __init__(self, n: int):
        self.parent = list(range(n))
        self.size = [1] * n  # Size of each set
        self.num_sets = n

    def find(self, x: int) -> int:
        """Find with path compression."""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        """Union by size."""
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return False

        # Attach smaller set to larger set
        if self.size[root_x] < self.size[root_y]:
            root_x, root_y = root_y, root_x

        self.parent[root_y] = root_x
        self.size[root_x] += self.size[root_y]
        self.num_sets -= 1
        return True

    def get_size(self, x: int) -> int:
        """Get size of set containing x."""
        return self.size[self.find(x)]


class DSUWithRollback:
    """
    DSU with rollback capability (no path compression).
    Useful for offline queries that need to be processed in reverse.
    """

    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.history = []  # Stack of (x, old_parent, y, old_parent)

    def find(self, x: int) -> int:
        """Find WITHOUT path compression for rollback support."""
        while self.parent[x] != x:
            x = self.parent[x]
        return x

    def union(self, x: int, y: int) -> bool:
        """Union with history for rollback."""
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            self.history.append(None)  # Mark no change
            return False

        if self.rank[root_x] < self.rank[root_y]:
            root_x, root_y = root_y, root_x

        # Save state for rollback
        old_rank = self.rank[root_x]
        self.history.append((root_y, root_x, old_rank))

        self.parent[root_y] = root_x
        if self.rank[root_x] == self.rank[root_y]:
            self.rank[root_x] += 1

        return True

    def rollback(self) -> None:
        """Undo the last union operation."""
        if not self.history:
            return

        record = self.history.pop()
        if record is None:
            return  # Was a no-op union

        root_y, root_x, old_rank = record
        self.parent[root_y] = root_y
        self.rank[root_x] = old_rank
```

### Variations

```python
def find_iterative(parent: list, x: int) -> int:
    """Iterative find with path compression (stack-safe)."""
    # Find root
    root = x
    while parent[root] != root:
        root = parent[root]

    # Path compression
    while parent[x] != root:
        next_x = parent[x]
        parent[x] = root
        x = next_x

    return root
```

## Common Patterns

### Pattern 1: Connected Components
**When to use:** Need to group elements and query connectivity dynamically.

**Approach:**
1. Create DSU with all elements
2. For each edge/connection, union the two endpoints
3. Query connected(x, y) or count num_sets

**Example problems:** Number of Connected Components, Number of Provinces

### Pattern 2: Cycle Detection in Undirected Graph
**When to use:** Detect if adding an edge creates a cycle.

**Approach:**
1. For each edge (u, v), check if already connected
2. If connected, adding this edge creates a cycle
3. If not, union u and v

**Example problems:** Redundant Connection, Graph Valid Tree

### Pattern 3: Kruskal's MST
**When to use:** Find minimum spanning tree of weighted graph.

**Approach:**
1. Sort edges by weight
2. Process edges in order, union if not already connected
3. Skip edges that would create cycles
4. Stop when n-1 edges added

**Example problems:** Min Cost to Connect All Points, Connecting Cities With Minimum Cost

### Pattern 4: Dynamic Connectivity
**When to use:** Answer connectivity queries as edges are added.

**Approach:**
1. Process operations in order
2. Union for add operations
3. Query for connectivity checks

**Example problems:** Earliest Moment When Everyone Become Friends

## Interview Tips

### Questions to Ask the Interviewer
- Are the elements numbered 0 to n-1 or 1 to n?
- Do we need to track the size of each set?
- Are there any edge deletions (requires different approach)?
- Do we need to enumerate all elements in a set?

### Common Mistakes to Avoid
- Forgetting path compression in find
- Not using union by rank/size, leading to O(n) operations
- Off-by-one errors with 0 vs 1 indexing
- Checking parent[x] == x without calling find first

### Optimization Opportunities
- Use iterative find to avoid stack overflow for very large inputs
- Track component sizes if needed for the problem
- Combine with other structures (like storing edges per component)
- Use weighted union-find for additional data per set

### What Interviewers Look For
- Knowledge of both optimizations (path compression + union by rank)
- Understanding why complexity is effectively O(1)
- Clean implementation without bugs
- Ability to apply to graph connectivity problems

## Corner Cases

- **Single element:** find(x) returns x, already its own set
- **Self-union:** union(x, x) should return False
- **Multiple unions:** Repeated union(x, y) after first returns False
- **Large n:** Iterative find avoids recursion depth issues
- **Disconnected graph:** num_sets tracks component count

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Number of Provinces | Medium | [LeetCode 547](https://leetcode.com/problems/number-of-provinces) | Basic connected components |
| Redundant Connection | Medium | [LeetCode 684](https://leetcode.com/problems/redundant-connection) | Cycle detection |
| Graph Valid Tree | Medium | [LeetCode 261](https://leetcode.com/problems/graph-valid-tree) | n-1 edges + connected |
| Accounts Merge | Medium | [LeetCode 721](https://leetcode.com/problems/accounts-merge) | Union-find with strings |
| Satisfiability of Equality Equations | Medium | [LeetCode 990](https://leetcode.com/problems/satisfiability-of-equality-equations) | Clever application |
| Smallest String With Swaps | Medium | [LeetCode 1202](https://leetcode.com/problems/smallest-string-with-swaps) | DSU + sorting |
| Min Cost to Connect All Points | Medium | [LeetCode 1584](https://leetcode.com/problems/min-cost-to-connect-all-points) | Kruskal's MST |

### Recommended Practice Order
1. Start with Number of Provinces for basic understanding
2. Move to Redundant Connection for cycle detection
3. Challenge yourself with Accounts Merge for complex application

## Related Topics

- [Graphs](../10-graphs/README.md) - DSU is fundamental for graph algorithms
- [Trees](../08-trees/README.md) - DSU uses a forest structure
- [Segment Tree](./01-segment-tree.md) - Another tree-based structure
- [Interview Patterns](../20-interview-patterns/README.md) - Graph connectivity patterns
