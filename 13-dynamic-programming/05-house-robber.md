# House Robber

## Overview

The House Robber problem is a classic dynamic programming problem that represents a fundamental pattern: choosing the optimal subset of elements with constraints. In the basic version, you must find the maximum sum of non-adjacent elements in an array. This pattern extends to many real-world optimization problems.

The key insight is that at each house, you have a binary choice: rob it (and skip the previous one) or skip it (and keep the best solution up to the previous house). This "take or skip" decision pattern appears in countless DP problems and is essential for interviews.

House Robber problems are extremely popular in FAANG interviews because they test DP understanding with minimal complexity. The problem is simple enough to solve in 15 minutes but has interesting variants (circular, tree) that test deeper understanding.

## Time and Space Complexity

| Variant | Time | Space | Space Optimized |
|---------|------|-------|-----------------|
| House Robber I (Linear) | O(n) | O(n) | O(1) |
| House Robber II (Circular) | O(n) | O(n) | O(1) |
| House Robber III (Tree) | O(n) | O(n) | O(h) height |

**Analysis:**
- Linear version visits each house once with O(1) work per house
- Circular version runs linear DP twice on subarrays
- Tree version does post-order traversal, O(n) nodes, O(1) work each

## Key Concepts

### The "Take or Skip" Pattern

At each position, you decide:
- **Take:** Add current value, must have skipped previous
- **Skip:** Keep best answer from previous (can take or skip previous)

```
dp[i] = max(
    dp[i-1],           # Skip current house
    dp[i-2] + nums[i]  # Rob current house
)
```

### State Definition Variants

Different ways to define the state:

1. **dp[i] = max profit from houses 0..i**
   - Most intuitive
   - Recurrence: dp[i] = max(dp[i-1], dp[i-2] + nums[i])

2. **dp[i] = max profit starting from house i to end**
   - Useful for some variants
   - Recurrence: dp[i] = max(dp[i+1], dp[i+2] + nums[i])

### Handling Circular Constraint

When first and last houses are adjacent (circular):
- Can't take both first AND last house
- Solution: Run twice - once excluding first, once excluding last
- Answer: max of both runs

## Implementation

### House Robber I (Linear Array)

```python
def rob(nums: list[int]) -> int:
    """
    Find maximum money from non-adjacent houses in linear array.

    State: dp[i] = max money robbing from houses 0 to i
    Recurrence: dp[i] = max(dp[i-1], dp[i-2] + nums[i])

    Time: O(n)
    Space: O(1)
    """
    if not nums:
        return 0
    if len(nums) == 1:
        return nums[0]

    # prev2 = dp[i-2], prev1 = dp[i-1]
    prev2 = 0
    prev1 = nums[0]

    for i in range(1, len(nums)):
        # curr = max(skip current, take current)
        curr = max(prev1, prev2 + nums[i])
        prev2, prev1 = prev1, curr

    return prev1


def rob_with_array(nums: list[int]) -> int:
    """
    Same logic with explicit DP array (clearer but more space).

    Time: O(n)
    Space: O(n)
    """
    if not nums:
        return 0
    if len(nums) == 1:
        return nums[0]

    n = len(nums)
    dp = [0] * n
    dp[0] = nums[0]
    dp[1] = max(nums[0], nums[1])

    for i in range(2, n):
        dp[i] = max(dp[i - 1], dp[i - 2] + nums[i])

    return dp[n - 1]
```

### House Robber II (Circular Array)

```python
def rob_circular(nums: list[int]) -> int:
    """
    Houses are in a circle - first and last are adjacent.

    Key insight: Can't rob both first AND last house.
    Solution: Max of (rob 0..n-2) and (rob 1..n-1)

    Time: O(n)
    Space: O(1)
    """
    if not nums:
        return 0
    if len(nums) == 1:
        return nums[0]
    if len(nums) == 2:
        return max(nums)

    def rob_range(start: int, end: int) -> int:
        """Rob houses from start to end (inclusive)."""
        prev2, prev1 = 0, 0
        for i in range(start, end + 1):
            curr = max(prev1, prev2 + nums[i])
            prev2, prev1 = prev1, curr
        return prev1

    # Case 1: Exclude last house (can take first)
    # Case 2: Exclude first house (can take last)
    return max(rob_range(0, len(nums) - 2),
               rob_range(1, len(nums) - 1))
```

### House Robber III (Binary Tree)

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def rob_tree(root: TreeNode) -> int:
    """
    Houses are arranged in a binary tree. Can't rob direct parent-child.

    For each node, compute two values:
    - rob[node]: max if we rob this node
    - skip[node]: max if we skip this node

    Recurrence:
    - rob[node] = node.val + skip[left] + skip[right]
    - skip[node] = max(rob[left], skip[left]) + max(rob[right], skip[right])

    Time: O(n) - visit each node once
    Space: O(h) - recursion stack depth
    """
    def dfs(node: TreeNode) -> tuple[int, int]:
        """Returns (max if rob this node, max if skip this node)."""
        if not node:
            return (0, 0)

        left_rob, left_skip = dfs(node.left)
        right_rob, right_skip = dfs(node.right)

        # If we rob this node, we must skip children
        rob = node.val + left_skip + right_skip

        # If we skip this node, we can choose to rob or skip each child
        skip = max(left_rob, left_skip) + max(right_rob, right_skip)

        return (rob, skip)

    rob_root, skip_root = dfs(root)
    return max(rob_root, skip_root)
```

### Delete and Earn (Transform to House Robber)

```python
def delete_and_earn(nums: list[int]) -> int:
    """
    Delete a number and earn its points.
    When you delete n, all occurrences of n-1 and n+1 are also deleted.

    Key insight: Transform to House Robber!
    - If we take value v, we get all points from v but can't take v-1 or v+1
    - This is exactly House Robber on an array of point sums

    Time: O(n + max(nums))
    Space: O(max(nums))
    """
    if not nums:
        return 0

    max_num = max(nums)

    # points[v] = total points from taking all occurrences of v
    points = [0] * (max_num + 1)
    for num in nums:
        points[num] += num

    # Now it's House Robber on points array
    prev2, prev1 = 0, 0
    for i in range(max_num + 1):
        curr = max(prev1, prev2 + points[i])
        prev2, prev1 = prev1, curr

    return prev1
```

## Common Patterns

### Pattern 1: Linear Non-Adjacent Selection

**When to use:** Select elements from array, can't select adjacent

**Approach:**
1. dp[i] = best solution for elements 0..i
2. At each position: take (add to dp[i-2]) or skip (keep dp[i-1])
3. Optimize space to O(1) with two variables

**Example problems:** House Robber I, Delete and Earn, Maximum Alternating Sum

### Pattern 2: Circular Non-Adjacent Selection

**When to use:** Array is circular (first and last are adjacent)

**Approach:**
1. Can't take both first AND last
2. Run linear DP twice: excluding first, excluding last
3. Return max of both

**Example problems:** House Robber II, Pizza With 3n Slices

### Pattern 3: Tree Non-Adjacent Selection

**When to use:** Elements form a tree structure

**Approach:**
1. DFS returning (take_this_node, skip_this_node)
2. Take node: add value, must skip children
3. Skip node: can take or skip each child independently

**Example problems:** House Robber III, Maximum Sum BST in Binary Tree

## Interview Tips

### Questions to Ask the Interviewer
- Can the array be empty or have one element?
- Can values be negative? Zero?
- For circular: Is it guaranteed to have at least 3 houses?

### Common Mistakes to Avoid
- **Circular case forgetting single element:** When n=1, can't split into two ranges
- **Wrong initialization:** prev2=0, prev1=nums[0] for most formulations
- **Tree case not returning tuple:** Need to track both rob and skip states
- **Off-by-one in circular ranges:** rob(0, n-2) and rob(1, n-1)

### Optimization Opportunities
- Space from O(n) to O(1) is always possible for linear cases
- For Delete and Earn, range can be limited to unique values only
- Tree version is already optimal at O(n) time, O(h) space

### What Interviewers Look For
- Correct recurrence relation
- Clean space optimization
- Handling of all edge cases
- Extension understanding (circular, tree)

## Corner Cases

- **Empty array:** Return 0
- **Single element:** Return that element
- **Two elements:** Return max of the two
- **All zeros:** Return 0
- **All same values (circular):** Still need to skip one
- **Tree with one node:** Return node's value
- **Negative values:** Logic still works, but check problem constraints

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| House Robber | Medium | [LeetCode 198](https://leetcode.com/problems/house-robber) | Classic linear |
| House Robber II | Medium | [LeetCode 213](https://leetcode.com/problems/house-robber-ii) | Circular array |
| House Robber III | Medium | [LeetCode 337](https://leetcode.com/problems/house-robber-iii) | Tree structure |
| Delete and Earn | Medium | [LeetCode 740](https://leetcode.com/problems/delete-and-earn) | Transform to HR |
| Pizza With 3n Slices | Hard | [LeetCode 1388](https://leetcode.com/problems/pizza-with-3n-slices) | Circular + k selections |

### Recommended Practice Order
1. House Robber I - master the basic pattern
2. Delete and Earn - practice transformation
3. House Robber II - learn circular handling
4. House Robber III - extend to trees

## Related Topics

- [Fibonacci Variants](./04-fibonacci-variants.md) - Similar recurrence pattern
- [DP Introduction](./01-dp-introduction.md) - DP fundamentals
- [DP on Trees](./21-dp-on-trees.md) - More tree DP patterns
