# Graph Cloning

## Overview

Graph cloning creates a **deep copy** of a graph where every node and edge is duplicated. The cloned graph must be completely independent of the original—modifying one shouldn't affect the other.

The main challenge is handling cycles and shared references. A naive approach might create duplicate nodes or infinite loops. The solution uses a **HashMap** to track which nodes have already been cloned, mapping original nodes to their copies.

Graph cloning is a common interview problem that tests understanding of graph traversal, reference handling, and data structure design. Both DFS and BFS approaches work, with DFS being more concise and BFS being more intuitive.

## Time and Space Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Clone with DFS | O(V + E) | O(V) |
| Clone with BFS | O(V + E) | O(V) |

**Analysis:**
- Visit each node once: O(V)
- Process each edge once: O(E)
- HashMap stores V node mappings: O(V)
- New graph uses O(V + E) space (not counted as extra)

## Key Concepts

### Deep vs Shallow Copy

**Shallow copy:** New references to same underlying objects
**Deep copy:** Completely new objects with copied values

```python
# Shallow copy - problematic for graphs
clone = original  # Same object

# Deep copy - what we need
clone = Node(original.val)
clone.neighbors = [deep_copy(n) for n in original.neighbors]
```

### HashMap for Visited Tracking

The HashMap serves dual purposes:
1. **Visited tracking:** Prevents infinite loops in cycles
2. **Node mapping:** Maps original → clone for neighbor connections

```python
# When we see a node:
if node in visited:
    return visited[node]  # Return existing clone

clone = Node(node.val)
visited[node] = clone  # Map before processing neighbors
# Now process neighbors...
```

### Cycle Handling

Cycles require special care:
1. Create clone node **before** cloning neighbors
2. Store in HashMap immediately
3. Then recursively clone neighbors
4. When cycle returns to visited node, HashMap provides the clone

```
Original: A ←→ B ←→ C ←→ A (cycle)

Cloning A:
1. Create A', store in map
2. Clone neighbors: B
3. Clone B': clone neighbors: A, C
4. A already in map → use A'
5. Clone C': neighbors: B already in map
```

## Implementation

```python
from typing import Optional, Dict, List
from collections import deque

class Node:
    """Graph node with value and neighbors list."""

    def __init__(self, val: int = 0, neighbors: Optional[List['Node']] = None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []


def clone_graph_dfs(node: Optional[Node]) -> Optional[Node]:
    """
    Clone an undirected graph using DFS.

    Args:
        node: Starting node of the graph

    Returns:
        Starting node of the cloned graph, or None if input is None

    Time: O(V + E)
    Space: O(V)
    """
    if not node:
        return None

    visited: Dict[Node, Node] = {}

    def dfs(original: Node) -> Node:
        # If already cloned, return the clone
        if original in visited:
            return visited[original]

        # Create clone and store immediately (before processing neighbors)
        clone = Node(original.val)
        visited[original] = clone

        # Clone all neighbors
        for neighbor in original.neighbors:
            clone.neighbors.append(dfs(neighbor))

        return clone

    return dfs(node)


def clone_graph_bfs(node: Optional[Node]) -> Optional[Node]:
    """
    Clone an undirected graph using BFS.

    Time: O(V + E)
    Space: O(V)
    """
    if not node:
        return None

    # Create clone of starting node
    visited: Dict[Node, Node] = {node: Node(node.val)}
    queue = deque([node])

    while queue:
        original = queue.popleft()
        clone = visited[original]

        for neighbor in original.neighbors:
            if neighbor not in visited:
                # Create clone of neighbor
                visited[neighbor] = Node(neighbor.val)
                queue.append(neighbor)

            # Add cloned neighbor to current clone's neighbors
            clone.neighbors.append(visited[neighbor])

    return visited[node]


def clone_graph_iterative_dfs(node: Optional[Node]) -> Optional[Node]:
    """
    Clone graph using iterative DFS with explicit stack.
    """
    if not node:
        return None

    visited: Dict[Node, Node] = {node: Node(node.val)}
    stack = [node]

    while stack:
        original = stack.pop()
        clone = visited[original]

        for neighbor in original.neighbors:
            if neighbor not in visited:
                visited[neighbor] = Node(neighbor.val)
                stack.append(neighbor)

            clone.neighbors.append(visited[neighbor])

    return visited[node]


# Helper functions for testing
def build_graph(adjacency_list: List[List[int]]) -> Optional[Node]:
    """Build graph from adjacency list (1-indexed)."""
    if not adjacency_list:
        return None

    nodes = {i: Node(i) for i in range(1, len(adjacency_list) + 1)}

    for i, neighbors in enumerate(adjacency_list, 1):
        nodes[i].neighbors = [nodes[n] for n in neighbors]

    return nodes[1]


def graph_to_adjacency_list(node: Optional[Node]) -> List[List[int]]:
    """Convert graph back to adjacency list for verification."""
    if not node:
        return []

    visited = {}
    queue = deque([node])

    while queue:
        current = queue.popleft()
        if current.val in visited:
            continue
        visited[current.val] = [n.val for n in current.neighbors]
        for neighbor in current.neighbors:
            if neighbor.val not in visited:
                queue.append(neighbor)

    # Build sorted result
    return [visited.get(i, []) for i in range(1, len(visited) + 1)]


def verify_deep_copy(original: Node, clone: Node) -> bool:
    """Verify that clone is a true deep copy."""
    orig_nodes = {}
    clone_nodes = {}

    def collect_nodes(node: Node, node_map: dict, visited: set):
        if id(node) in visited:
            return
        visited.add(id(node))
        node_map[node.val] = node
        for neighbor in node.neighbors:
            collect_nodes(neighbor, node_map, visited)

    collect_nodes(original, orig_nodes, set())
    collect_nodes(clone, clone_nodes, set())

    # Check same values but different objects
    for val in orig_nodes:
        if val not in clone_nodes:
            return False
        if orig_nodes[val] is clone_nodes[val]:
            return False  # Should be different objects
        if orig_nodes[val].val != clone_nodes[val].val:
            return False

    return True


# Example usage
if __name__ == "__main__":
    # Build graph: 1--2
    #              |  |
    #              4--3
    adj_list = [[2, 4], [1, 3], [2, 4], [1, 3]]
    original = build_graph(adj_list)

    # Clone using DFS
    cloned_dfs = clone_graph_dfs(original)
    print(f"Original: {graph_to_adjacency_list(original)}")
    print(f"Cloned (DFS): {graph_to_adjacency_list(cloned_dfs)}")
    print(f"Is deep copy: {verify_deep_copy(original, cloned_dfs)}")

    # Clone using BFS
    cloned_bfs = clone_graph_bfs(original)
    print(f"Cloned (BFS): {graph_to_adjacency_list(cloned_bfs)}")
```

### Cloning Directed Graphs

```python
def clone_directed_graph(
    node: Optional[Node],
    all_nodes: Optional[List[Node]] = None
) -> Dict[Node, Node]:
    """
    Clone a directed graph.
    May need to handle nodes not reachable from start.

    Args:
        node: A starting node (may not reach all nodes)
        all_nodes: Optional list of all nodes if graph is disconnected

    Returns:
        Dictionary mapping original nodes to clones
    """
    visited: Dict[Node, Node] = {}

    def clone_node(original: Node) -> Node:
        if original in visited:
            return visited[original]

        clone = Node(original.val)
        visited[original] = clone

        for neighbor in original.neighbors:
            clone.neighbors.append(clone_node(neighbor))

        return clone

    if all_nodes:
        # Clone all nodes (handles disconnected graphs)
        for n in all_nodes:
            if n not in visited:
                clone_node(n)
    elif node:
        clone_node(node)

    return visited
```

## Common Patterns

### Pattern 1: Clone with HashMap
**When to use:** Standard graph cloning.

**Approach:**
1. Use HashMap: original node → cloned node
2. Create clone before processing neighbors
3. For each neighbor: clone if not visited, then add to neighbors

**Example problems:** Clone Graph, Copy List with Random Pointer

### Pattern 2: Clone with Node Modification
**When to use:** When you can temporarily modify original nodes.

**Approach:**
1. Interleave clones: A → A' → B → B' → ...
2. Set clone pointers using original's pointers
3. Separate into two lists

**Example problems:** Copy List with Random Pointer (alternate solution)

### Pattern 3: Serialize and Deserialize
**When to use:** When deep copy through serialization is acceptable.

**Approach:**
1. Serialize graph to string/JSON
2. Deserialize to create new graph
3. Natural deep copy, but slower

**Example problems:** Serialize and Deserialize Binary Tree (similar concept)

## Interview Tips

### Questions to Ask the Interviewer
- "Is the graph directed or undirected?"
- "Can the graph have cycles?"
- "Is the graph connected or could there be multiple components?"
- "What node representation should I use?"

### Common Mistakes to Avoid
- Not storing clone before processing neighbors (causes infinite loop)
- Creating duplicate clones (not using HashMap)
- Shallow copying neighbor lists
- Not handling None/empty graph

### Optimization Opportunities
- Iterative solutions avoid stack overflow for deep graphs
- Can clone while traversing if only need to visit each node
- For special graphs (like trees), simpler approaches work

### What Interviewers Look For
- Correct handling of cycles with HashMap
- Understanding of deep copy concept
- Clean separation of visited tracking and cloning
- Proper null handling

## Corner Cases

- **Null/empty graph:** Return None
- **Single node:** Clone with empty neighbors
- **Self-loop:** Node is its own neighbor
- **Disconnected graph:** May need list of all nodes
- **Complete graph:** Every node connected to every other
- **Large graph:** Consider iterative to avoid stack overflow

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Clone Graph | Medium | [LeetCode 133](https://leetcode.com/problems/clone-graph) | Classic problem |
| Copy List with Random Pointer | Medium | [LeetCode 138](https://leetcode.com/problems/copy-list-with-random-pointer) | Similar HashMap technique |
| Clone Binary Tree with Random Pointer | Medium | [LeetCode 1485](https://leetcode.com/problems/clone-binary-tree-with-random-pointer) | Tree variation |
| Clone N-ary Tree | Medium | [LeetCode 1490](https://leetcode.com/problems/clone-n-ary-tree) | Simpler (no cycles) |
| Deep Copy Linked List | Easy | Various | Practice deep copy concept |

### Recommended Practice Order
1. Start with "Clone Graph" for core technique
2. Practice "Copy List with Random Pointer" for variation
3. Try "Clone Binary Tree with Random Pointer" for tree application

## Related Topics

- [DFS](./04-dfs.md) - Primary traversal for cloning
- [BFS](./03-bfs.md) - Alternative traversal approach
- [Hashing](../04-hashing/README.md) - HashMap for node mapping
- [Graph Basics](./01-graph-basics.md) - Graph representation
