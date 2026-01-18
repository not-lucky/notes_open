# fn-1.7 Create 06-stacks category (8 topics)

## Description
Create the 06-stacks category with 8 topics:

**Folder:** `06-stacks/`

**Topics:**
1. `01-stack-basics.md` - LIFO, push/pop, array vs linked list
2. `02-stack-implementation.md` - Building a stack class
3. `03-balanced-parentheses.md` - Valid parentheses, brackets
4. `04-monotonic-stack.md` - Next greater/smaller element patterns
5. `05-expression-evaluation.md` - Infix, postfix, prefix
6. `06-stack-sorting.md` - Sort stack using recursion
7. `07-min-stack.md` - O(1) minimum retrieval
8. `08-stack-applications.md` - Undo, browser history, DFS
## Acceptance
- [ ] Monotonic stack patterns clearly explained with diagrams
- [ ] Expression evaluation covers operator precedence
- [ ] Links to recursion and tree traversals
## Done summary
- Created 06-stacks directory with README.md and 8 comprehensive topic files
- Each topic follows the 7-section template with Python implementations
- Covered: stack basics, implementation, balanced parentheses, monotonic stack, expression evaluation, stack sorting, min stack, and stack applications

Why:
- Stacks are fundamental for understanding recursion, parsing, and DFS traversals
- Monotonic stack patterns are high-frequency interview topics

Verification:
- All 9 markdown files created (README + 8 topics)
- Internal cross-links verified between topics
- Python code examples included with proper documentation
## Evidence
- Commits: d97fcc6a25ef9697141f3af608920b72284bcf2d
- Tests: find . -name '*.md' | wc -l
- PRs: