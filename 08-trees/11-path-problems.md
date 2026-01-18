# Path Problems

## Overview

Path problems in trees involve finding, counting, or evaluating paths between nodes. Common variants include root-to-leaf paths, paths with specific sums, and paths between any two nodes. These problems combine traversal techniques with state tracking.

Path problems test the ability to track state during traversal, use backtracking correctly, and apply both top-down and bottom-up approaches. They're fundamental to understanding how information flows through tree structures.

In technical interviews, path problems are extremely popular. They range from simple (path sum) to complex (maximum path sum) and often require combining multiple concepts like DFS, backtracking, and dynamic programming.

## Time and Space Complexity

| Problem Type | Time | Space |
|--------------|------|-------|
| Root-to-leaf paths | O(n) | O(h) + O(n) for results |
| Path sum exists | O(n) | O(h) |
| All paths with sum | O(n²) | O(n²) for results |
| Any path with sum | O(n) | O(n) prefix map |

*n = number of nodes, h = height of tree*

**Analysis:**
- Single path check: O(n) time, O(h) space
- Collecting all paths: O(n·h) due to copying
- Using prefix sum map enables any-node-to-any-node paths

## Key Concepts

### Types of Paths

1. **Root-to-leaf paths**: Must start at root, end at leaf
2. **Root-to-any paths**: Start at root, end anywhere
3. **Any-to-any paths**: Path between any two nodes
4. **Downward paths**: Only go from parent to child

```
        10
       /  \
      5   -3
     / \    \
    3   2    11
   / \   \
  3  -2   1

Root-to-leaf: 10→5→3→3, 10→5→2→1, etc.
Any path: 5→3→3 (not starting at root)
```

### Path Sum Techniques

1. **Running sum**: Pass remaining sum down
2. **Prefix sum**: Track sums from root, find complement
3. **Backtracking**: Track current path, restore state

### The Prefix Sum Technique

For "path sum = k" between any nodes:
- Track cumulative sum from root to current
- Store prefix sums in hash map
- If (current_sum - k) exists in map, path exists

## Implementation

```python
from typing import Optional, List
from collections import defaultdict


class TreeNode:
    def __init__(self, val: int = 0, left: 'TreeNode' = None, right: 'TreeNode' = None):
        self.val = val
        self.left = left
        self.right = right


def has_path_sum(root: Optional[TreeNode], target_sum: int) -> bool:
    """
    Check if tree has root-to-leaf path with given sum.

    Args:
        root: Root of binary tree
        target_sum: Target sum to find

    Returns:
        True if such path exists

    Time: O(n)
    Space: O(h)
    """
    if not root:
        return False

    # Subtract current value from remaining sum
    remaining = target_sum - root.val

    # If leaf and remaining is 0, found valid path
    if not root.left and not root.right:
        return remaining == 0

    # Check either subtree
    return has_path_sum(root.left, remaining) or has_path_sum(root.right, remaining)


def path_sum_all_paths(root: Optional[TreeNode], target_sum: int) -> List[List[int]]:
    """
    Find all root-to-leaf paths that sum to target.

    Uses backtracking to track current path.

    Time: O(n²) in worst case (copying paths)
    Space: O(n) for result
    """
    result = []

    def dfs(node: Optional[TreeNode], remaining: int, path: List[int]) -> None:
        if not node:
            return

        path.append(node.val)
        remaining -= node.val

        # Check if valid leaf path
        if not node.left and not node.right and remaining == 0:
            result.append(path.copy())  # Copy current path
        else:
            dfs(node.left, remaining, path)
            dfs(node.right, remaining, path)

        path.pop()  # Backtrack

    dfs(root, target_sum, [])
    return result


def all_root_to_leaf_paths(root: Optional[TreeNode]) -> List[str]:
    """
    Return all root-to-leaf paths as strings.

    Time: O(n)
    Space: O(n) for result
    """
    result = []

    def dfs(node: Optional[TreeNode], path: List[str]) -> None:
        if not node:
            return

        path.append(str(node.val))

        if not node.left and not node.right:
            result.append("->".join(path))
        else:
            dfs(node.left, path)
            dfs(node.right, path)

        path.pop()

    dfs(root, [])
    return result


def sum_root_to_leaf_numbers(root: Optional[TreeNode]) -> int:
    """
    Sum all root-to-leaf numbers where each path represents a number.

    Example: path 1→2→3 represents number 123

    Time: O(n)
    Space: O(h)
    """
    def dfs(node: Optional[TreeNode], current_num: int) -> int:
        if not node:
            return 0

        current_num = current_num * 10 + node.val

        if not node.left and not node.right:
            return current_num

        return dfs(node.left, current_num) + dfs(node.right, current_num)

    return dfs(root, 0)


# Example usage
if __name__ == "__main__":
    #       5
    #      / \
    #     4   8
    #    /   / \
    #   11  13  4
    #  /  \      \
    # 7    2      1
    root = TreeNode(5)
    root.left = TreeNode(4)
    root.right = TreeNode(8)
    root.left.left = TreeNode(11)
    root.left.left.left = TreeNode(7)
    root.left.left.right = TreeNode(2)
    root.right.left = TreeNode(13)
    root.right.right = TreeNode(4)
    root.right.right.right = TreeNode(1)

    print(has_path_sum(root, 22))  # True (5→4→11→2)
    print(path_sum_all_paths(root, 22))  # [[5, 4, 11, 2]]
```

### Path Sum with Any Start/End Points

```python
def path_sum_any(root: Optional[TreeNode], target_sum: int) -> int:
    """
    Count paths that sum to target (can start/end anywhere).

    Uses prefix sum technique with hash map.

    Time: O(n)
    Space: O(n)
    """
    def dfs(node: Optional[TreeNode], current_sum: int, prefix_sums: dict) -> int:
        if not node:
            return 0

        current_sum += node.val
        # How many paths ending here sum to target?
        count = prefix_sums.get(current_sum - target_sum, 0)

        # Add current sum to prefix sums
        prefix_sums[current_sum] = prefix_sums.get(current_sum, 0) + 1

        # Recurse
        count += dfs(node.left, current_sum, prefix_sums)
        count += dfs(node.right, current_sum, prefix_sums)

        # Backtrack: remove current sum from prefix sums
        prefix_sums[current_sum] -= 1

        return count

    return dfs(root, 0, {0: 1})  # {0: 1} for paths starting at root


def max_path_sum(root: Optional[TreeNode]) -> int:
    """
    Find maximum path sum (path can start/end at any node).

    This is one of the hardest tree problems.

    Time: O(n)
    Space: O(h)
    """
    max_sum = [float('-inf')]

    def max_gain(node: Optional[TreeNode]) -> int:
        if not node:
            return 0

        # Max gain from left/right (0 if negative)
        left_gain = max(max_gain(node.left), 0)
        right_gain = max(max_gain(node.right), 0)

        # Path through current node
        path_sum = node.val + left_gain + right_gain
        max_sum[0] = max(max_sum[0], path_sum)

        # Return max gain going through this node (can only extend one way)
        return node.val + max(left_gain, right_gain)

    max_gain(root)
    return max_sum[0]
```

### Longest Path Problems

```python
def longest_univalue_path(root: Optional[TreeNode]) -> int:
    """
    Find longest path where all nodes have same value.

    Time: O(n)
    Space: O(h)
    """
    longest = [0]

    def dfs(node: Optional[TreeNode]) -> int:
        if not node:
            return 0

        left = dfs(node.left)
        right = dfs(node.right)

        # Extend path if same value
        left_path = left + 1 if node.left and node.left.val == node.val else 0
        right_path = right + 1 if node.right and node.right.val == node.val else 0

        longest[0] = max(longest[0], left_path + right_path)

        return max(left_path, right_path)

    dfs(root)
    return longest[0]
```

## Common Patterns

### Pattern 1: Root-to-Leaf with Running Sum
**When to use:** Check if valid path exists

**Approach:**
1. Subtract current value from target
2. At leaf, check if remaining is 0
3. No backtracking needed for simple check

**Example problems:** Path sum, path exists

### Pattern 2: Backtracking Path Collection
**When to use:** Need to collect all valid paths

**Approach:**
1. Add node to current path
2. If valid, copy path to results
3. Recurse to children
4. Remove node from path (backtrack)

**Example problems:** All paths with sum, root-to-leaf paths

### Pattern 3: Prefix Sum Map
**When to use:** Paths can start/end anywhere

**Approach:**
1. Track cumulative sum from root
2. Store prefix sums in hash map
3. Check if (current_sum - target) exists
4. Backtrack by decrementing count

**Example problems:** Path sum III, subarray sum equals k

### Pattern 4: Global Max with Local Return
**When to use:** Maximum path sum

**Approach:**
1. Track global maximum
2. At each node, calculate path through node
3. Return best single-direction path for parent
4. Update global max with through-path

**Example problems:** Max path sum, diameter

## Interview Tips

### Questions to Ask the Interviewer
- Must path start at root / end at leaf?
- Can path go up and down, or only downward?
- Can node values be negative?

### Common Mistakes to Avoid
- Forgetting to backtrack when collecting paths
- Not copying path before adding to results
- Confusing "any path" with "root-to-leaf path"
- Not handling negative values in max path sum

### Optimization Opportunities
- Use prefix sum for O(n) "any path" problems
- Early termination when possible
- Avoid unnecessary path copying

### What Interviewers Look For
- Understanding of different path types
- Correct use of backtracking
- Clean recursive solution
- Handling negative numbers

## Corner Cases

- **Empty tree:** Return false/0/empty list
- **Single node:** Check if it equals target
- **All negative values:** Still valid paths
- **Path must include root:** Different from any path
- **Zero target sum:** Valid with positive and negative values

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Path Sum | Easy | [LeetCode 112](https://leetcode.com/problems/path-sum) | Basic check |
| Path Sum II | Medium | [LeetCode 113](https://leetcode.com/problems/path-sum-ii) | Collect all paths |
| Path Sum III | Medium | [LeetCode 437](https://leetcode.com/problems/path-sum-iii) | Prefix sum technique |
| Binary Tree Paths | Easy | [LeetCode 257](https://leetcode.com/problems/binary-tree-paths) | All root-to-leaf |
| Binary Tree Maximum Path Sum | Hard | [LeetCode 124](https://leetcode.com/problems/binary-tree-maximum-path-sum) | Classic hard problem |

### Recommended Practice Order
1. Start with "Path Sum" for basic concept
2. Move to "Path Sum II" for backtracking
3. Practice "Path Sum III" for prefix sum
4. Challenge with "Maximum Path Sum"

## Related Topics

- [Tree Traversal: Preorder](./03-tree-traversal-preorder.md) - Top-down traversal
- [Tree Depth and Height](./10-tree-depth-height.md) - Related calculations
- [Lowest Common Ancestor](./09-lowest-common-ancestor.md) - Path between nodes
- [Backtracking](../15-backtracking/README.md) - General backtracking
