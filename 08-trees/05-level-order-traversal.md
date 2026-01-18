# Level Order Traversal

## Overview

Level order traversal (also called breadth-first traversal) visits nodes level by level, from left to right. Unlike depth-first traversals (inorder, preorder, postorder), level order uses a queue to process nodes in the order they appear at each depth level.

This traversal is fundamental for solving problems that require processing nodes by their distance from the root, finding shortest paths in unweighted trees, or when you need to work with entire levels at once.

In technical interviews, level order traversal is extremely common. It appears in problems involving level-by-level processing, finding minimum depth, zigzag traversal, right-side view, and connecting nodes at the same level.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Level Order Traversal | O(n) | O(w) |

*n = number of nodes, w = maximum width of tree*

**Analysis:**
- Time is O(n) since each node is visited exactly once
- Space is O(w) where w is the maximum number of nodes at any level
- For a complete binary tree, w can be n/2 at the last level
- Worst case space is O(n) for a very wide tree

## Key Concepts

### The Level Order Pattern

```
       1          Level 0: [1]
      / \
     2   3        Level 1: [2, 3]
    / \   \
   4   5   6      Level 2: [4, 5, 6]

Level Order: 1 → 2 → 3 → 4 → 5 → 6
```

### Queue-Based BFS

The algorithm uses a queue (FIFO):
1. Enqueue the root
2. While queue is not empty:
   - Dequeue a node and process it
   - Enqueue its children (left, then right)
3. Nodes are naturally processed level by level

### Level Separation

To process level by level with separation:
1. Record queue size at start of each level
2. Process exactly that many nodes
3. All children enqueued form the next level

## Implementation

```python
from typing import Optional, List
from collections import deque


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def level_order(root: Optional[TreeNode]) -> List[List[int]]:
    """
    Level order traversal returning values grouped by level.

    Args:
        root: Root of the binary tree

    Returns:
        List of lists, each containing values at that level

    Time: O(n)
    Space: O(w) where w is max width

    Example:
        >>> level_order(root)
        [[1], [2, 3], [4, 5, 6]]
    """
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        current_level = []

        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(current_level)

    return result


def level_order_flat(root: Optional[TreeNode]) -> List[int]:
    """
    Level order traversal returning flat list (no level separation).

    Time: O(n)
    Space: O(w)
    """
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        node = queue.popleft()
        result.append(node.val)

        if node.left:
            queue.append(node.left)
        if node.right:
            queue.append(node.right)

    return result


def level_order_recursive(root: Optional[TreeNode]) -> List[List[int]]:
    """
    Level order using DFS with level tracking (less common).

    This is a recursive approach that mimics level order by
    tracking the current level and appending to appropriate list.

    Time: O(n)
    Space: O(h) for recursion + O(n) for result
    """
    result = []

    def dfs(node: Optional[TreeNode], level: int) -> None:
        if not node:
            return

        # Extend result if this is a new level
        if level >= len(result):
            result.append([])

        result[level].append(node.val)
        dfs(node.left, level + 1)
        dfs(node.right, level + 1)

    dfs(root, 0)
    return result


# Example usage
if __name__ == "__main__":
    #       1
    #      / \
    #     2   3
    #    / \   \
    #   4   5   6
    root = TreeNode(1)
    root.left = TreeNode(2)
    root.right = TreeNode(3)
    root.left.left = TreeNode(4)
    root.left.right = TreeNode(5)
    root.right.right = TreeNode(6)

    print(level_order(root))      # [[1], [2, 3], [4, 5, 6]]
    print(level_order_flat(root)) # [1, 2, 3, 4, 5, 6]
```

### Level Order Variations

```python
def zigzag_level_order(root: Optional[TreeNode]) -> List[List[int]]:
    """
    Zigzag (serpentine) level order traversal.
    Alternates between left-to-right and right-to-left.

    Time: O(n)
    Space: O(w)
    """
    if not root:
        return []

    result = []
    queue = deque([root])
    left_to_right = True

    while queue:
        level_size = len(queue)
        current_level = deque()

        for _ in range(level_size):
            node = queue.popleft()

            if left_to_right:
                current_level.append(node.val)
            else:
                current_level.appendleft(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(list(current_level))
        left_to_right = not left_to_right

    return result


def right_side_view(root: Optional[TreeNode]) -> List[int]:
    """
    Right side view: rightmost node at each level.

    Time: O(n)
    Space: O(w)
    """
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)

        for i in range(level_size):
            node = queue.popleft()

            # Last node in level is visible from right
            if i == level_size - 1:
                result.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

    return result


def average_of_levels(root: Optional[TreeNode]) -> List[float]:
    """
    Calculate average value at each level.

    Time: O(n)
    Space: O(w)
    """
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        level_sum = 0

        for _ in range(level_size):
            node = queue.popleft()
            level_sum += node.val

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(level_sum / level_size)

    return result
```

### Minimum Depth

```python
def min_depth(root: Optional[TreeNode]) -> int:
    """
    Find minimum depth (distance to nearest leaf).
    BFS finds it in O(nodes at min depth) time.

    Time: O(n) worst, but often better
    Space: O(w)
    """
    if not root:
        return 0

    queue = deque([(root, 1)])

    while queue:
        node, depth = queue.popleft()

        # First leaf found is at minimum depth (BFS property)
        if not node.left and not node.right:
            return depth

        if node.left:
            queue.append((node.left, depth + 1))
        if node.right:
            queue.append((node.right, depth + 1))

    return 0
```

## Common Patterns

### Pattern 1: Level-by-Level Processing
**When to use:** Need to process or return nodes grouped by level

**Approach:**
1. Track level size at start of each iteration
2. Process exactly that many nodes
3. All enqueued nodes form next level

**Example problems:** Level order, level averages, largest value in each level

### Pattern 2: Rightmost/Leftmost at Each Level
**When to use:** Need specific position at each level

**Approach:**
1. Track position within level (first, last, etc.)
2. Record node at desired position
3. Can also use DFS with level tracking

**Example problems:** Right side view, left side view, tree boundary

### Pattern 3: Level-Based Distance
**When to use:** Find distance from root or between nodes

**Approach:**
1. Track depth/distance with each node
2. First occurrence gives minimum distance
3. BFS naturally gives shortest path

**Example problems:** Min depth, cousins in binary tree, level of node

### Pattern 4: Zigzag/Alternating Order
**When to use:** Need alternating direction per level

**Approach:**
1. Track direction flag
2. Use deque to append left or right
3. Toggle direction after each level

**Example problems:** Zigzag level order, spiral matrix (related)

## Interview Tips

### Questions to Ask the Interviewer
- Should I return values grouped by level or flat?
- Is the tree very wide (affects space complexity)?
- Do I need to track level numbers explicitly?

### Common Mistakes to Avoid
- Using list.pop(0) instead of deque.popleft() (O(n) vs O(1))
- Not handling empty tree
- Forgetting to check if children exist before enqueuing
- Off-by-one in level counting (0-indexed vs 1-indexed)

### Optimization Opportunities
- Early termination for minimum depth (BFS finds first leaf)
- Use deque for O(1) popleft operations
- Consider DFS if only one node per level needed

### What Interviewers Look For
- Proper use of queue for BFS
- Clean level separation logic
- Understanding of BFS vs DFS trade-offs
- Edge case handling

## Corner Cases

- **Empty tree:** Return empty list
- **Single node:** One level with one element
- **Skewed tree:** Many levels, one node each
- **Complete binary tree:** Last level may be partially filled
- **Wide tree:** Large queue at bottom levels

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Binary Tree Level Order Traversal | Medium | [LeetCode 102](https://leetcode.com/problems/binary-tree-level-order-traversal) | Basic BFS template |
| Binary Tree Zigzag Level Order | Medium | [LeetCode 103](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal) | Alternating direction |
| Binary Tree Right Side View | Medium | [LeetCode 199](https://leetcode.com/problems/binary-tree-right-side-view) | Rightmost per level |
| Minimum Depth of Binary Tree | Easy | [LeetCode 111](https://leetcode.com/problems/minimum-depth-of-binary-tree) | BFS for shortest |
| Average of Levels in Binary Tree | Easy | [LeetCode 637](https://leetcode.com/problems/average-of-levels-in-binary-tree) | Level aggregation |

### Recommended Practice Order
1. Start with "Level Order Traversal" for basic BFS template
2. Move to "Right Side View" for position tracking
3. Practice "Zigzag" for alternating logic

## Related Topics

- [Tree Basics](./01-tree-basics.md) - Tree fundamentals
- [Queue Basics](../07-queues/01-queue-basics.md) - Queue for BFS
- [BFS with Queues](../07-queues/08-bfs-with-queues.md) - General BFS patterns
- [Tree Views](./17-tree-views.md) - Left/right/top/bottom views
- [Graphs](../10-graphs/README.md) - BFS on general graphs
