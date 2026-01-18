# [Topic Name]

<!--
TEMPLATE INSTRUCTIONS:
- Replace [Topic Name] with the actual topic (e.g., "Binary Search")
- Fill in each section following the guidelines below
- Remove these instruction comments in the final file
- Keep the structure consistent across all topics
-->

## Overview

<!--
Write 2-3 paragraphs explaining:
1. What this topic/algorithm/data structure is
2. When and why you would use it
3. Why it matters for technical interviews

Example:
Binary search is a divide-and-conquer algorithm that finds a target value
in a sorted array by repeatedly halving the search space...
-->

[Explain what this topic is and its significance]

[Describe when to use this approach and real-world applications]

[Note why this is important for interviews - frequency, company preferences, etc.]

## Time and Space Complexity

<!--
Create a table showing complexity for main operations.
Include Best, Average, Worst cases and Space complexity.
Add notes below the table explaining why these complexities occur.
-->

| Operation | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| [Operation 1] | O(?) | O(?) | O(?) | O(?) |
| [Operation 2] | O(?) | O(?) | O(?) | O(?) |

**Analysis:**
- [Explain why the time complexity is what it is]
- [Explain the space complexity - is it in-place? Does it use recursion?]

## Key Concepts

<!--
List 3-5 core concepts that are essential to understanding this topic.
Each concept should be a short paragraph or bullet points.
-->

### [Concept 1 Name]
[Explanation of the first key concept]

### [Concept 2 Name]
[Explanation of the second key concept]

### [Concept 3 Name]
[Explanation of the third key concept]

## Implementation

<!--
Provide clean, well-documented Python code.
Include:
- Type hints for parameters and return values
- Docstrings explaining what the function does
- Inline comments for non-obvious logic
- Handle edge cases
-->

```python
def function_name(param1: type, param2: type) -> return_type:
    """
    Brief description of what this function does.

    Args:
        param1: Description of first parameter
        param2: Description of second parameter

    Returns:
        Description of return value

    Example:
        >>> function_name(example_input)
        expected_output
    """
    # Handle edge cases first
    if not param1:
        return default_value

    # Main logic with inline comments
    result = []

    # [Explain what this loop/block does]
    for item in param1:
        # [Explain non-obvious operations]
        processed = some_operation(item)
        result.append(processed)

    return result
```

### Variations

<!--
If there are common variations, include them here.
For example: iterative vs recursive, optimized version, etc.
-->

```python
def function_name_variation(param1: type) -> return_type:
    """Alternative implementation with [different tradeoff]."""
    # Implementation
    pass
```

## Common Patterns

<!--
List 3-5 patterns showing how this topic appears in interview problems.
For each pattern, explain:
1. How to recognize when to use it
2. The general approach
3. Example problem types
-->

### Pattern 1: [Pattern Name]
**When to use:** [Recognition signals]

**Approach:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Example problems:** [Problem types that use this pattern]

### Pattern 2: [Pattern Name]
**When to use:** [Recognition signals]

**Approach:**
1. [Step 1]
2. [Step 2]

**Example problems:** [Problem types that use this pattern]

## Interview Tips

<!--
Provide practical advice for discussing this topic in interviews.
Include what to clarify, common mistakes, and optimization opportunities.
-->

### Questions to Ask the Interviewer
- [What to clarify about input constraints]
- [What to verify about expected output]
- [Edge cases to confirm handling for]

### Common Mistakes to Avoid
- [Mistake 1 and how to prevent it]
- [Mistake 2 and how to prevent it]

### Optimization Opportunities
- [How to improve time complexity]
- [How to improve space complexity]
- [Trade-offs to mention]

### What Interviewers Look For
- [Skill/behavior they want to see]
- [How to demonstrate understanding]

## Corner Cases

<!--
List edge cases that must be handled.
For each, explain what could go wrong and how to handle it.
-->

- **Empty input:** [How to handle and what to return]
- **Single element:** [Special considerations]
- **Duplicates:** [If applicable, how they affect the algorithm]
- **Negative numbers:** [If applicable]
- **Large input:** [Overflow considerations, performance]
- **[Topic-specific edge case]:** [Handling approach]

## Practice Problems

<!--
Curate 5-10 problems that practice this topic.
Order by difficulty: Easy -> Medium -> Hard
Include problem name, difficulty, and LeetCode link format.
-->

| Problem | Difficulty | Link | Notes |
|---------|------------|------|-------|
| [Problem Name 1] | Easy | [LeetCode #](https://leetcode.com/problems/slug) | [Brief hint or focus area] |
| [Problem Name 2] | Easy | [LeetCode #](https://leetcode.com/problems/slug) | [Brief hint or focus area] |
| [Problem Name 3] | Medium | [LeetCode #](https://leetcode.com/problems/slug) | [Brief hint or focus area] |
| [Problem Name 4] | Medium | [LeetCode #](https://leetcode.com/problems/slug) | [Brief hint or focus area] |
| [Problem Name 5] | Hard | [LeetCode #](https://leetcode.com/problems/slug) | [Brief hint or focus area] |

### Recommended Practice Order
1. Start with [Easy Problem] to understand basics
2. Move to [Medium Problem] to apply pattern
3. Challenge yourself with [Hard Problem]

## Related Topics

<!--
Link to related topics in this guide.
Use relative paths for internal links.
Briefly explain how topics are related.
-->

- [Related Topic 1](./path/to/topic.md) - [How it relates]
- [Related Topic 2](./path/to/topic.md) - [How it relates]
- [Related Topic 3](./path/to/topic.md) - [How it relates]
