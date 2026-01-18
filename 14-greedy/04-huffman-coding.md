# Huffman Coding

## Overview

Huffman Coding is a greedy algorithm for creating optimal prefix-free binary codes for data compression. Given a set of characters and their frequencies, it assigns shorter binary codes to more frequent characters and longer codes to less frequent ones, minimizing the total number of bits needed.

The algorithm uses a priority queue (min-heap) to repeatedly combine the two least frequent nodes into a tree. This greedy approach is proven optimal: no other prefix-free code can achieve better compression for the given frequency distribution.

Huffman Coding appears in interviews at companies like Google and Amazon, often as a test of priority queue usage and greedy algorithms. It's also fundamental to understanding data compression, appearing in formats like ZIP, JPEG, and MP3. The algorithm elegantly demonstrates how greedy choices with priority queues yield globally optimal solutions.

## Time and Space Complexity

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Build Huffman Tree | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Encode string | O(m) | O(m) | O(m) | O(m) |
| Decode string | O(m) | O(m) | O(m) | O(m) |

**Analysis:**
- Building the tree: n-1 heap operations, each O(log n) → O(n log n)
- Space: O(n) for the tree with 2n-1 nodes
- Encoding: O(m) where m is message length (lookup table)
- Decoding: O(m) traversing tree bit by bit

## Key Concepts

### Prefix-Free Codes

A prefix-free (or prefix) code ensures no codeword is a prefix of another. This allows unambiguous decoding without delimiters.

```
Valid prefix-free: {0, 10, 11}
  - "0" is not prefix of "10" or "11"
  - "10" is not prefix of "11"

Invalid: {0, 01, 11}
  - "0" is a prefix of "01"
  - Ambiguous: "001" could be "0"+"01" or "0"+"0"+"1"
```

### The Greedy Strategy

Huffman's key insight: always merge the two nodes with smallest frequencies.

```
Characters: a(5), b(9), c(12), d(13), e(16), f(45)

Step 1: Merge a(5) + b(9) → (14)
Step 2: Merge c(12) + d(13) → (25)
Step 3: Merge (14) + e(16) → (30)
Step 4: Merge (25) + (30) → (55)
Step 5: Merge (55) + f(45) → (100)

Result tree gives optimal codes.
```

### Why It's Optimal

**Theorem:** Huffman coding produces an optimal prefix-free code.

**Proof sketch:**
1. In any optimal tree, the two least frequent symbols are deepest siblings
2. Merging them and treating as single symbol doesn't change optimality
3. By induction, Huffman produces an optimal tree

The greedy choice (merge smallest) is always part of some optimal solution.

## Implementation

```python
import heapq
from collections import Counter
from typing import Optional


class HuffmanNode:
    """Node in a Huffman tree."""

    def __init__(
        self,
        char: Optional[str],
        freq: int,
        left: Optional['HuffmanNode'] = None,
        right: Optional['HuffmanNode'] = None
    ):
        self.char = char
        self.freq = freq
        self.left = left
        self.right = right

    def __lt__(self, other: 'HuffmanNode') -> bool:
        # For heap comparison
        return self.freq < other.freq

    def is_leaf(self) -> bool:
        return self.left is None and self.right is None


def build_huffman_tree(frequencies: dict[str, int]) -> Optional[HuffmanNode]:
    """
    Build Huffman tree from character frequencies.

    Args:
        frequencies: Dict mapping characters to their frequencies

    Returns:
        Root of Huffman tree

    Example:
        >>> freq = {'a': 5, 'b': 9, 'c': 12, 'd': 13, 'e': 16, 'f': 45}
        >>> root = build_huffman_tree(freq)
        >>> root.freq
        100
    """
    if not frequencies:
        return None

    # Create leaf nodes and build min-heap
    heap = [HuffmanNode(char, freq) for char, freq in frequencies.items()]
    heapq.heapify(heap)

    # Special case: single character
    if len(heap) == 1:
        return HuffmanNode(None, heap[0].freq, heap[0], None)

    # Greedy: repeatedly merge two smallest nodes
    while len(heap) > 1:
        # Pop two smallest
        left = heapq.heappop(heap)
        right = heapq.heappop(heap)

        # Create merged internal node
        merged = HuffmanNode(
            char=None,
            freq=left.freq + right.freq,
            left=left,
            right=right
        )

        # Push back to heap
        heapq.heappush(heap, merged)

    return heap[0]


def build_codes(root: Optional[HuffmanNode]) -> dict[str, str]:
    """
    Generate Huffman codes from tree.

    Args:
        root: Root of Huffman tree

    Returns:
        Dict mapping characters to their binary codes

    Example:
        >>> freq = {'a': 5, 'b': 9, 'c': 12, 'd': 13, 'e': 16, 'f': 45}
        >>> root = build_huffman_tree(freq)
        >>> codes = build_codes(root)
        >>> codes['f']  # Most frequent gets shortest code
        '0'
    """
    codes = {}

    def dfs(node: Optional[HuffmanNode], code: str) -> None:
        if node is None:
            return

        if node.is_leaf():
            # Handle single character edge case
            codes[node.char] = code if code else '0'
            return

        dfs(node.left, code + '0')
        dfs(node.right, code + '1')

    dfs(root, '')
    return codes


def huffman_encode(text: str) -> tuple[str, HuffmanNode]:
    """
    Encode text using Huffman coding.

    Args:
        text: Text to encode

    Returns:
        Tuple of (encoded binary string, Huffman tree root)

    Example:
        >>> encoded, tree = huffman_encode("aabbbcccc")
        >>> len(encoded) < len("aabbbcccc") * 8  # Compressed
        True
    """
    if not text:
        return '', None

    # Count frequencies
    frequencies = Counter(text)

    # Build tree and codes
    root = build_huffman_tree(frequencies)
    codes = build_codes(root)

    # Encode text
    encoded = ''.join(codes[char] for char in text)

    return encoded, root


def huffman_decode(encoded: str, root: HuffmanNode) -> str:
    """
    Decode Huffman-encoded binary string.

    Args:
        encoded: Binary string of 0s and 1s
        root: Root of Huffman tree used for encoding

    Returns:
        Decoded original text

    Example:
        >>> encoded, tree = huffman_encode("hello")
        >>> huffman_decode(encoded, tree)
        'hello'
    """
    if not encoded or not root:
        return ''

    # Handle single character case
    if root.is_leaf():
        return root.left.char * len(encoded)

    decoded = []
    current = root

    for bit in encoded:
        current = current.left if bit == '0' else current.right

        if current.is_leaf():
            decoded.append(current.char)
            current = root

    return ''.join(decoded)
```

### Calculate Compression Ratio

```python
def compression_analysis(text: str) -> dict:
    """
    Analyze Huffman compression for given text.

    Args:
        text: Text to analyze

    Returns:
        Dict with compression statistics
    """
    if not text:
        return {'original_bits': 0, 'compressed_bits': 0, 'ratio': 0}

    # Original: 8 bits per character (ASCII)
    original_bits = len(text) * 8

    # Compressed
    encoded, root = huffman_encode(text)
    compressed_bits = len(encoded)

    # Build codes for display
    codes = build_codes(root)

    return {
        'original_bits': original_bits,
        'compressed_bits': compressed_bits,
        'ratio': original_bits / compressed_bits if compressed_bits > 0 else 0,
        'savings_percent': (1 - compressed_bits / original_bits) * 100,
        'codes': codes
    }
```

## Common Patterns

### Pattern 1: Minimum Cost to Merge
**When to use:** Combine elements with cost, minimize total cost

**Approach:**
1. Use min-heap for smallest elements
2. Repeatedly merge two smallest
3. Add merge cost to total

**Example problems:** Merge Stones, Connect Sticks, Minimum Cost to Connect Ropes

### Pattern 2: Optimal Binary Search Tree
**When to use:** Build tree with minimum weighted path length

**Approach:**
1. Consider all possible root choices
2. Use DP for optimal substructure
3. Huffman is special case with frequency-only costs

**Example problems:** Optimal BST construction

### Pattern 3: Priority Queue Greedy
**When to use:** Need to repeatedly select minimum/maximum

**Approach:**
1. Initialize heap with all elements
2. Extract, process, possibly insert new elements
3. Continue until heap empty or condition met

**Example problems:** Huffman, Dijkstra's, Task Scheduling

## Interview Tips

### Questions to Ask the Interviewer
- Should I return the tree structure or just the codes?
- Are character frequencies given or should I count from string?
- How should I handle empty input or single character?

### Common Mistakes to Avoid
- **Forgetting single character case**: Tree needs special handling
- **Using max-heap instead of min-heap**: Huffman uses minimum frequencies
- **Not handling ties consistently**: May affect tree shape but not optimality
- **Modifying original frequencies**: Use copies if needed

### Optimization Opportunities
- Pre-build lookup table for encoding: O(1) per character
- Use array of nodes instead of objects for cache efficiency
- Canonical Huffman codes for simpler decoding

### What Interviewers Look For
- **Priority queue proficiency**: Correct heap usage
- **Tree construction**: Building and traversing correctly
- **Understanding why it's optimal**: Can explain greedy choice
- **Edge case handling**: Empty, single char, all same frequency

## Corner Cases

- **Empty input:** Return empty encoding, null tree
- **Single character:** Need valid tree structure, typically "0" as code
- **All same frequency:** Valid tree, balanced depth
- **Very large text:** Consider streaming/iterative approaches
- **Non-ASCII characters:** Handle Unicode properly

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Minimum Cost to Connect Sticks | Medium | [LeetCode 1167](https://leetcode.com/problems/minimum-cost-to-connect-sticks) | Same as Huffman |
| Reorganize String | Medium | [LeetCode 767](https://leetcode.com/problems/reorganize-string) | Greedy with heap |
| Top K Frequent Elements | Medium | [LeetCode 347](https://leetcode.com/problems/top-k-frequent-elements) | Heap + frequency |
| Sort Characters By Frequency | Medium | [LeetCode 451](https://leetcode.com/problems/sort-characters-by-frequency) | Frequency-based sorting |
| Merge K Sorted Lists | Hard | [LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists) | Priority queue pattern |
| IPO | Hard | [LeetCode 502](https://leetcode.com/problems/ipo) | Two-heap greedy |

### Recommended Practice Order
1. Start with Minimum Cost to Connect Sticks - exact Huffman analogue
2. Practice Top K Frequent Elements for heap + frequency
3. Move to Reorganize String for greedy + heap pattern
4. Challenge yourself with IPO for advanced two-heap technique

## Related Topics

- [Heaps](../09-heaps/README.md) - Priority queue fundamentals
- [Greedy Introduction](./01-greedy-introduction.md) - Greedy algorithm basics
- [Trees](../08-trees/README.md) - Tree traversal for building codes
- [Tries](../18-tries/README.md) - Alternative prefix-based data structure
