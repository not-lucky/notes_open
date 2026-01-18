# Trie Applications

## Overview

Beyond basic word storage and autocomplete, tries have powerful applications in areas like bit manipulation, networking, and advanced string processing. This topic covers advanced trie applications that appear in harder interview problems.

The **Maximum XOR** problem uses a binary trie where each bit is a node, enabling O(32) or O(64) queries for finding the number that gives maximum XOR with a given value. **Longest prefix matching** is fundamental to IP routing - routers use tries to find the longest matching prefix for packet forwarding. These applications showcase the trie's versatility beyond traditional string operations.

These problems appear at top companies and in competitive programming. They require understanding tries at a deeper level and recognizing when a trie structure, even for non-string data, provides optimal solutions.

## Time and Space Complexity

| Application | Time | Space |
|-------------|------|-------|
| Maximum XOR (query) | O(log MAX_VALUE) | O(n × bits) |
| Longest Prefix Match | O(key_length) | O(n × key_length) |
| Count Distinct Substrings | O(n²) | O(n²) |
| Shortest Unique Prefix | O(total chars) | O(total chars) |

**Analysis:**
- Binary trie operations are O(32) for 32-bit integers
- Prefix matching is always O(length of query)
- Substring problems may require O(n²) for all substrings

## Key Concepts

### Binary Trie for Numbers

Instead of characters, each node represents a bit (0 or 1):

```python
class BinaryTrieNode:
    def __init__(self):
        self.children = [None, None]  # children[0] for bit 0, children[1] for bit 1
        self.count = 0  # How many numbers pass through this node
```

We insert numbers from most significant bit (MSB) to least significant bit (LSB) to enable XOR optimization.

### XOR Properties for Maximum

To maximize XOR with a query number:
- For each bit position, we want the opposite bit if possible
- If query bit is 1, we prefer 0 in trie (gives 1 in XOR result)
- If query bit is 0, we prefer 1 in trie (gives 1 in XOR result)
- Traverse trie greedily choosing opposite bits

### Longest Prefix in Routing

IP routing uses longest prefix matching:
- Multiple routes may match a destination IP
- The most specific (longest prefix) wins
- Trie enables O(address_length) lookup

## Implementation

### Maximum XOR of Two Numbers

```python
class BinaryTrie:
    """Binary trie for maximum XOR operations."""

    def __init__(self, max_bits: int = 31):
        """
        Initialize binary trie.

        Args:
            max_bits: Maximum number of bits to consider (31 for positive integers)
        """
        self.root = [None, None]  # Two children: 0 and 1
        self.max_bits = max_bits

    def insert(self, num: int) -> None:
        """
        Insert a number into the binary trie.

        Args:
            num: The number to insert

        Time: O(max_bits)
        """
        node = self.root

        # Insert from MSB to LSB
        for i in range(self.max_bits, -1, -1):
            bit = (num >> i) & 1

            if node[bit] is None:
                node[bit] = [None, None]

            node = node[bit]

    def find_max_xor(self, num: int) -> int:
        """
        Find number in trie that gives maximum XOR with num.

        Args:
            num: The query number

        Returns:
            Maximum XOR value achievable

        Time: O(max_bits)
        """
        node = self.root
        max_xor = 0

        for i in range(self.max_bits, -1, -1):
            bit = (num >> i) & 1
            opposite = 1 - bit

            # Prefer opposite bit for larger XOR
            if node[opposite] is not None:
                max_xor |= (1 << i)  # This bit contributes to XOR
                node = node[opposite]
            elif node[bit] is not None:
                node = node[bit]
            else:
                break  # No more numbers in trie

        return max_xor


def findMaximumXOR(nums: list[int]) -> int:
    """
    LeetCode 421: Find maximum XOR of any two numbers in array.

    Args:
        nums: List of non-negative integers

    Returns:
        Maximum XOR of any two numbers

    Time: O(n × 32)
    Space: O(n × 32)
    """
    if len(nums) < 2:
        return 0

    trie = BinaryTrie()

    # Insert first number
    trie.insert(nums[0])
    max_xor = 0

    # For each subsequent number, find max XOR then insert
    for num in nums[1:]:
        max_xor = max(max_xor, trie.find_max_xor(num))
        trie.insert(num)

    return max_xor
```

### Usage Example

```python
nums = [3, 10, 5, 25, 2, 8]
print(findMaximumXOR(nums))  # 28 (5 XOR 25 = 28)

# Binary representations:
# 3  = 00011
# 5  = 00101
# 25 = 11001
# 5 XOR 25 = 11100 = 28
```

### Longest Prefix Matching (IP Routing)

```python
class IPRoutingTrie:
    """Trie for IP address longest prefix matching."""

    def __init__(self):
        self.root = {}

    def add_route(self, prefix: str, prefix_length: int, next_hop: str) -> None:
        """
        Add a routing table entry.

        Args:
            prefix: IP address prefix (e.g., "192.168.1.0")
            prefix_length: Number of bits in prefix (e.g., 24 for /24)
            next_hop: Where to route matching packets
        """
        # Convert IP to binary string
        binary = self._ip_to_binary(prefix)[:prefix_length]

        node = self.root
        for bit in binary:
            if bit not in node:
                node[bit] = {}
            node = node[bit]

        node['next_hop'] = next_hop

    def lookup(self, ip_address: str) -> str:
        """
        Find the next hop for an IP address using longest prefix match.

        Args:
            ip_address: The destination IP

        Returns:
            Next hop for the longest matching prefix, or None
        """
        binary = self._ip_to_binary(ip_address)

        node = self.root
        best_match = None

        for bit in binary:
            # Check if current node has a route
            if 'next_hop' in node:
                best_match = node['next_hop']

            if bit not in node:
                break

            node = node[bit]

        # Check final node
        if 'next_hop' in node:
            best_match = node['next_hop']

        return best_match

    def _ip_to_binary(self, ip: str) -> str:
        """Convert IP address to 32-bit binary string."""
        octets = ip.split('.')
        binary = ''
        for octet in octets:
            binary += format(int(octet), '08b')
        return binary


# Example usage
router = IPRoutingTrie()

# Add routes (more specific = longer prefix)
router.add_route("0.0.0.0", 0, "default_gateway")      # Default route
router.add_route("192.168.0.0", 16, "router_A")        # /16
router.add_route("192.168.1.0", 24, "router_B")        # /24
router.add_route("192.168.1.128", 25, "router_C")      # /25

# Lookups
print(router.lookup("192.168.1.150"))  # router_C (matches /25)
print(router.lookup("192.168.1.50"))   # router_B (matches /24)
print(router.lookup("192.168.2.1"))    # router_A (matches /16)
print(router.lookup("10.0.0.1"))       # default_gateway
```

### Count Distinct Substrings

```python
def countDistinctSubstrings(s: str) -> int:
    """
    Count the number of distinct substrings in a string.

    Uses trie to store all substrings, counting nodes.

    Args:
        s: Input string

    Returns:
        Number of distinct non-empty substrings

    Time: O(n²)
    Space: O(n²)
    """
    root = {}
    count = 0

    # Insert all substrings starting at each position
    for i in range(len(s)):
        node = root

        for j in range(i, len(s)):
            char = s[j]

            if char not in node:
                node[char] = {}
                count += 1  # New node = new distinct substring

            node = node[char]

    return count


# Example
s = "abab"
print(countDistinctSubstrings(s))  # 7: "a", "ab", "aba", "abab", "b", "ba", "bab"
```

### Shortest Unique Prefix

```python
def shortestUniquePrefixes(words: list[str]) -> list[str]:
    """
    Find shortest prefix for each word that distinguishes it from others.

    Args:
        words: List of words (assumed unique)

    Returns:
        List of shortest unique prefixes

    Time: O(total characters)
    """
    # Build trie with prefix counts
    root = {}

    for word in words:
        node = root
        for char in word:
            if char not in node:
                node[char] = {'count': 0}
            node[char]['count'] += 1
            node = node[char]

    # Find shortest unique prefix for each word
    result = []

    for word in words:
        node = root
        prefix = []

        for char in word:
            prefix.append(char)
            node = node[char]

            # If only one word has this prefix, we're done
            if node['count'] == 1:
                break

        result.append(''.join(prefix))

    return result


# Example
words = ["zebra", "dog", "duck", "dove"]
print(shortestUniquePrefixes(words))  # ["z", "dog", "du", "dov"]
```

## Common Patterns

### Pattern 1: Binary Trie for XOR

**When to use:** Maximum/minimum XOR, XOR subarray problems

**Approach:**
1. Build binary trie with numbers
2. For each query, traverse choosing opposite bits
3. Greedy bit selection from MSB to LSB

**Example problems:** Maximum XOR of Two Numbers, Maximum XOR With Element From Array

### Pattern 2: Longest Prefix Match

**When to use:** Routing, dictionary matching, compression

**Approach:**
1. Insert all prefixes with their values
2. Traverse query, tracking best match so far
3. Return most specific (deepest) match found

**Example problems:** IP routing, Longest Common Prefix

### Pattern 3: Substring Enumeration

**When to use:** Count distinct substrings, find repeated patterns

**Approach:**
1. Insert all suffixes into trie
2. Count nodes for distinct substrings
3. Use suffix array/tree for larger inputs

**Example problems:** Count Distinct Substrings, Repeated DNA Sequences

## Interview Tips

### Questions to Ask the Interviewer

- Are we dealing with 32-bit or 64-bit numbers?
- Can numbers be negative? (affects bit handling)
- Is the dataset static or dynamic?
- What's the expected query frequency?

### Common Mistakes to Avoid

- Wrong bit order (should be MSB to LSB for XOR maximization)
- Off-by-one in bit indexing
- Not handling zero or negative numbers properly
- Forgetting to check node existence before accessing

### Optimization Opportunities

- **Array children:** Use [None, None] for binary trie (faster than dict)
- **Path compression:** Merge long chains of single children
- **Lazy deletion:** For dynamic sets with frequent updates
- **Bit parallelism:** Process multiple bits per level

### What Interviewers Look For

- Recognition that XOR problems can use binary trie
- Understanding of bit manipulation fundamentals
- Ability to adapt trie structure for non-string data
- Clean handling of edge cases (empty input, single element)

## Corner Cases

- **Single number:** Maximum XOR with itself is 0
- **All same numbers:** Maximum XOR is 0
- **Powers of 2:** Test MSB handling
- **Zero in array:** Valid number, should be handled
- **Empty array:** Return 0 or handle specially
- **Large numbers:** Ensure max_bits is sufficient

## Practice Problems

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| Maximum XOR of Two Numbers | Medium | [LeetCode 421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) | Binary trie classic |
| Maximum XOR With Element From Array | Hard | [LeetCode 1707](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/) | XOR with constraints |
| Count Pairs With XOR in Range | Hard | [LeetCode 1803](https://leetcode.com/problems/count-pairs-with-xor-in-a-range/) | Counting with trie |
| Concatenated Words | Hard | [LeetCode 472](https://leetcode.com/problems/concatenated-words/) | Word composition |
| Palindrome Pairs | Hard | [LeetCode 336](https://leetcode.com/problems/palindrome-pairs/) | Trie with reverse |

### Recommended Practice Order

1. Start with Maximum XOR of Two Numbers (421) for binary trie basics
2. Move to Maximum XOR With Element From Array (1707) for sorted queries
3. Challenge yourself with Count Pairs With XOR in Range (1803)

## Related Topics

- [Trie Basics](./01-trie-basics.md) - Foundation concepts
- [Bit Manipulation](../16-bit-manipulation/README.md) - XOR properties and operations
- [Graphs](../10-graphs/README.md) - Network routing applications
- [Dynamic Programming](../13-dynamic-programming/README.md) - Sometimes combined with trie
