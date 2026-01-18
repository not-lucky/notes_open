# Stack Applications

## Overview

Stacks are one of the most versatile data structures, appearing in countless real-world applications and algorithmic patterns. From the browser's back button to compiler parsing, from undo/redo systems to depth-first traversals, understanding how stacks enable these features deepens your appreciation for this fundamental structure.

This topic connects the abstract stack operations to concrete systems you use every day. The call stack that powers function execution, the navigation history in your browser, the undo mechanism in every text editor—all are stack-based. Seeing these connections helps you recognize when a stack is the right tool for new problems.

In interviews, understanding applications helps you quickly identify stack-based solutions. When you hear "history," "backtrack," "nested structure," or "reverse order," your mind should immediately consider stacks. This pattern recognition is what separates experienced engineers from beginners.

## Time and Space Complexity

| Application | Push/Pop | Space |
|-------------|----------|-------|
| Browser History | O(1) | O(n) |
| Undo/Redo | O(1) | O(n) |
| Call Stack | O(1) | O(depth) |
| DFS | O(1) | O(V) |
| Backtracking | O(1) | O(depth) |

**Analysis:**
- All stack operations remain O(1)
- Space depends on history length or recursion depth
- Memory for undo can be reduced with delta encoding
- DFS space is bounded by graph size

## Key Concepts

### The Call Stack

Every function call creates a stack frame:

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

# Call factorial(4):
# Call Stack (grows down):
# ┌─────────────────────┐
# │ factorial(4)        │  ← First call
# │   n = 4             │
# │   waiting for f(3)  │
# ├─────────────────────┤
# │ factorial(3)        │
# │   n = 3             │
# │   waiting for f(2)  │
# ├─────────────────────┤
# │ factorial(2)        │
# │   n = 2             │
# │   waiting for f(1)  │
# ├─────────────────────┤
# │ factorial(1)        │  ← Base case, returns 1
# │   n = 1             │
# └─────────────────────┘
#
# Unwinding:
# f(1) returns 1
# f(2) returns 2 * 1 = 2
# f(3) returns 3 * 2 = 6
# f(4) returns 4 * 6 = 24
```

### Browser History

Back and forward navigation using two stacks:

```
Initial: history = [], forward = []
Visit A: history = [A], forward = []
Visit B: history = [A, B], forward = []
Visit C: history = [A, B, C], forward = []
Back:    history = [A, B], forward = [C], showing B
Back:    history = [A], forward = [C, B], showing A
Forward: history = [A, B], forward = [C], showing B
Visit D: history = [A, B, D], forward = [], D clears forward
```

### Undo/Redo

Similar to browser history for operations:

```python
# Operations are pushed to undo stack
# On undo: pop from undo, push to redo
# On redo: pop from redo, push to undo
# New operation clears redo stack
```

## Implementation

```python
class BrowserHistory:
    """
    Browser history with back and forward functionality.

    Demonstrates two-stack pattern for bidirectional history.

    Example:
        >>> browser = BrowserHistory("google.com")
        >>> browser.visit("facebook.com")
        >>> browser.visit("youtube.com")
        >>> browser.back(1)
        'facebook.com'
        >>> browser.forward(1)
        'youtube.com'
    """

    def __init__(self, homepage: str):
        """Start at homepage."""
        self.history = [homepage]  # Back stack (current at top)
        self.forward_stack = []    # Forward stack

    def visit(self, url: str) -> None:
        """
        Visit a new URL.

        Clears forward history (can't forward after new visit).
        """
        self.history.append(url)
        self.forward_stack.clear()

    def back(self, steps: int) -> str:
        """
        Go back up to 'steps' pages.

        Returns the page after moving back.
        """
        while steps > 0 and len(self.history) > 1:
            self.forward_stack.append(self.history.pop())
            steps -= 1
        return self.history[-1]

    def forward(self, steps: int) -> str:
        """
        Go forward up to 'steps' pages.

        Returns the page after moving forward.
        """
        while steps > 0 and self.forward_stack:
            self.history.append(self.forward_stack.pop())
            steps -= 1
        return self.history[-1]


class TextEditor:
    """
    Simple text editor with undo/redo.

    Uses command pattern with stack for history.

    Example:
        >>> editor = TextEditor()
        >>> editor.insert("Hello")
        >>> editor.insert(" World")
        >>> editor.get_text()
        'Hello World'
        >>> editor.undo()
        >>> editor.get_text()
        'Hello'
        >>> editor.redo()
        >>> editor.get_text()
        'Hello World'
    """

    def __init__(self):
        self.text = ""
        self.undo_stack = []  # Stack of (action, data)
        self.redo_stack = []

    def insert(self, s: str) -> None:
        """Insert text at end."""
        # Save for undo
        self.undo_stack.append(('insert', s))
        self.redo_stack.clear()
        self.text += s

    def delete(self, count: int) -> None:
        """Delete last 'count' characters."""
        actual = min(count, len(self.text))
        deleted = self.text[-actual:] if actual else ""
        self.undo_stack.append(('delete', deleted))
        self.redo_stack.clear()
        self.text = self.text[:-actual] if actual else self.text

    def undo(self) -> None:
        """Undo last operation."""
        if not self.undo_stack:
            return

        action, data = self.undo_stack.pop()

        if action == 'insert':
            # Undo insert by removing
            self.text = self.text[:-len(data)]
            self.redo_stack.append(('insert', data))
        elif action == 'delete':
            # Undo delete by adding back
            self.text += data
            self.redo_stack.append(('delete', data))

    def redo(self) -> None:
        """Redo last undone operation."""
        if not self.redo_stack:
            return

        action, data = self.redo_stack.pop()

        if action == 'insert':
            self.text += data
            self.undo_stack.append(('insert', data))
        elif action == 'delete':
            self.text = self.text[:-len(data)]
            self.undo_stack.append(('delete', data))

    def get_text(self) -> str:
        """Get current text."""
        return self.text


def dfs_iterative(graph: dict, start: str) -> list:
    """
    Depth-first search using explicit stack.

    Equivalent to recursive DFS but avoids call stack limits.

    Args:
        graph: Adjacency list representation
        start: Starting node

    Returns:
        List of nodes in DFS order

    Example:
        >>> graph = {'A': ['B', 'C'], 'B': ['D'], 'C': ['D'], 'D': []}
        >>> dfs_iterative(graph, 'A')
        ['A', 'C', 'D', 'B']
    """
    visited = set()
    result = []
    stack = [start]

    while stack:
        node = stack.pop()

        if node in visited:
            continue

        visited.add(node)
        result.append(node)

        # Add neighbors (reverse for left-to-right order)
        for neighbor in reversed(graph.get(node, [])):
            if neighbor not in visited:
                stack.append(neighbor)

    return result


def dfs_with_path(graph: dict, start: str, target: str) -> list:
    """
    DFS that returns path to target.

    Stack stores (node, path_so_far) tuples.

    Args:
        graph: Adjacency list
        start: Starting node
        target: Target node

    Returns:
        Path from start to target, or empty if no path
    """
    stack = [(start, [start])]
    visited = set()

    while stack:
        node, path = stack.pop()

        if node == target:
            return path

        if node in visited:
            continue
        visited.add(node)

        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                stack.append((neighbor, path + [neighbor]))

    return []


def solve_maze(maze: list, start: tuple, end: tuple) -> list:
    """
    Solve maze using DFS with backtracking.

    Args:
        maze: 2D grid (0 = path, 1 = wall)
        start: (row, col) start position
        end: (row, col) end position

    Returns:
        Path from start to end, or empty if no path

    Example:
        >>> maze = [
        ...     [0, 1, 0, 0],
        ...     [0, 0, 0, 1],
        ...     [1, 1, 0, 0],
        ...     [0, 0, 0, 0]
        ... ]
        >>> solve_maze(maze, (0, 0), (3, 3))
        [(0, 0), (1, 0), (1, 1), (1, 2), (2, 2), (3, 2), (3, 3)]
    """
    rows, cols = len(maze), len(maze[0])
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    stack = [(start, [start])]
    visited = {start}

    while stack:
        (r, c), path = stack.pop()

        if (r, c) == end:
            return path

        for dr, dc in directions:
            nr, nc = r + dr, c + dc

            if (0 <= nr < rows and 0 <= nc < cols and
                maze[nr][nc] == 0 and (nr, nc) not in visited):
                visited.add((nr, nc))
                stack.append(((nr, nc), path + [(nr, nc)]))

    return []


class FileSystem:
    """
    Simple file system navigation.

    Uses stack to track directory path.

    Example:
        >>> fs = FileSystem()
        >>> fs.cd("/home/user/documents")
        >>> fs.pwd()
        '/home/user/documents'
        >>> fs.cd("..")
        >>> fs.pwd()
        '/home/user'
    """

    def __init__(self):
        self.path_stack = []  # Stack of directory names

    def cd(self, path: str) -> None:
        """Change directory."""
        if path.startswith('/'):
            # Absolute path
            self.path_stack = []
            parts = path.split('/')
        else:
            # Relative path
            parts = path.split('/')

        for part in parts:
            if part == '' or part == '.':
                continue
            elif part == '..':
                if self.path_stack:
                    self.path_stack.pop()
            else:
                self.path_stack.append(part)

    def pwd(self) -> str:
        """Print working directory."""
        return '/' + '/'.join(self.path_stack)

    def simplify_path(self, path: str) -> str:
        """
        Simplify Unix-style path.

        Handles ., .., and multiple slashes.

        Example:
            >>> fs = FileSystem()
            >>> fs.simplify_path("/a/./b/../../c/")
            '/c'
        """
        stack = []
        parts = path.split('/')

        for part in parts:
            if part == '..':
                if stack:
                    stack.pop()
            elif part and part != '.':
                stack.append(part)

        return '/' + '/'.join(stack)


def decode_string(s: str) -> str:
    """
    Decode encoded string with nested patterns.

    Pattern: k[encoded_string] where k is a number.
    Nested patterns allowed.

    Args:
        s: Encoded string like "3[a2[c]]"

    Returns:
        Decoded string

    Example:
        >>> decode_string("3[a2[c]]")
        'accaccacc'
        >>> decode_string("2[abc]3[cd]ef")
        'abcabccdcdcdef'
    """
    stack = []
    current_string = ""
    current_num = 0

    for char in s:
        if char.isdigit():
            current_num = current_num * 10 + int(char)
        elif char == '[':
            # Save current state and start new
            stack.append((current_string, current_num))
            current_string = ""
            current_num = 0
        elif char == ']':
            # Pop and apply repetition
            prev_string, num = stack.pop()
            current_string = prev_string + current_string * num
        else:
            current_string += char

    return current_string


def next_greater_circular(nums: list) -> list:
    """
    Find next greater element in circular array.

    Example of using stack with circular iteration.

    Args:
        nums: Circular array

    Returns:
        Next greater element for each position (-1 if none)

    Example:
        >>> next_greater_circular([1, 2, 1])
        [2, -1, 2]
    """
    n = len(nums)
    result = [-1] * n
    stack = []

    # Iterate twice to handle circular
    for i in range(2 * n):
        idx = i % n

        while stack and nums[stack[-1]] < nums[idx]:
            result[stack.pop()] = nums[idx]

        if i < n:
            stack.append(i)

    return result
```

## Common Patterns

### Pattern 1: Two-Stack History

**When to use:** Back/forward navigation, undo/redo

**Approach:**
1. Main stack for "back" history
2. Second stack for "forward" history
3. Operations move items between stacks

```python
# Back: pop from main, push to forward
# Forward: pop from forward, push to main
# New action: push to main, clear forward
```

### Pattern 2: Iterative DFS

**When to use:** Graph/tree traversal without recursion

**Approach:**
1. Push start node to stack
2. Pop node, process, push unvisited neighbors
3. Repeat until stack empty

```python
def dfs(graph, start):
    stack = [start]
    visited = set()
    while stack:
        node = stack.pop()
        if node not in visited:
            visited.add(node)
            for neighbor in graph[node]:
                stack.append(neighbor)
```

### Pattern 3: State Stack for Nesting

**When to use:** Parsing nested structures, decoding strings

**Approach:**
1. Push current state when entering nested level
2. Process at current level
3. Pop and combine when exiting nested level

```python
def process_nested(s):
    stack = []
    current = initial_state()
    for char in s:
        if enters_nesting(char):
            stack.append(current)
            current = initial_state()
        elif exits_nesting(char):
            parent = stack.pop()
            current = combine(parent, current)
```

## Interview Tips

### Questions to Ask the Interviewer

- "How should I handle the edge case of going back with no history?"
- "Is there a limit on undo/redo depth?"
- "Should the path simplification handle Windows paths too?"
- "Can the graph have cycles?"

### Common Mistakes to Avoid

- **Not clearing forward stack:** On new action, clear forward history
- **Infinite loops in DFS:** Always track visited nodes
- **Off-by-one in back/forward:** Check stack size before popping
- **Forgetting to handle empty stack:** Guard all pop operations

### Optimization Opportunities

- Limit history size to save memory
- Use delta encoding for undo (store changes, not full states)
- Iterative DFS avoids stack overflow for deep graphs
- Lazy evaluation for decoded strings

### What Interviewers Look For

- Recognition of stack pattern in applications
- Clean implementation of two-stack pattern
- Understanding of DFS vs BFS differences
- Handling of edge cases in real applications

## Corner Cases

- **Empty history:** Back with nothing to go back to
- **No forward history:** Forward after new action
- **Single element:** Full cycle of operations
- **Cyclic graph:** Must track visited in DFS
- **Deep nesting:** Test stack depth limits

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Design Browser History | Medium | [LeetCode 1472](https://leetcode.com/problems/design-browser-history) | Two-stack pattern |
| Simplify Path | Medium | [LeetCode 71](https://leetcode.com/problems/simplify-path) | File system |
| Decode String | Medium | [LeetCode 394](https://leetcode.com/problems/decode-string) | Nested parsing |
| Next Greater Element II | Medium | [LeetCode 503](https://leetcode.com/problems/next-greater-element-ii) | Circular array |
| Flood Fill | Easy | [LeetCode 733](https://leetcode.com/problems/flood-fill) | DFS application |
| Number of Islands | Medium | [LeetCode 200](https://leetcode.com/problems/number-of-islands) | Classic DFS |

### Recommended Practice Order

1. Start with Design Browser History - intuitive real-world problem
2. Move to Simplify Path - file system navigation
3. Try Decode String - nested state management
4. Challenge with DFS problems - graph applications

## Related Topics

- [Stack Basics](./01-stack-basics.md) - Fundamental operations
- [Graphs](../10-graphs/README.md) - DFS on graphs
- [Trees](../08-trees/README.md) - Tree traversals with stacks
- [Backtracking](../15-backtracking/README.md) - Systematic exploration
- [Recursion](../01-fundamentals/04-recursion-basics.md) - Call stack understanding
