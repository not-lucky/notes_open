# fn-1.9 Create 08-trees category (20 topics)

## Description
Create the 08-trees category with 20 topics:

**Folder:** `08-trees/`

**Topics:**
1. `01-tree-basics.md` - Terminology, binary trees, N-ary trees
2. `02-tree-traversal-inorder.md` - Inorder traversal (recursive + iterative)
3. `03-tree-traversal-preorder.md` - Preorder traversal
4. `04-tree-traversal-postorder.md` - Postorder traversal
5. `05-level-order-traversal.md` - BFS on trees
6. `06-binary-search-tree.md` - BST property, search, insert, delete
7. `07-bst-validation.md` - Validate BST, inorder approach
8. `08-tree-construction.md` - Build tree from traversals
9. `09-lowest-common-ancestor.md` - LCA in binary tree and BST
10. `10-tree-depth-height.md` - Max depth, min depth, diameter
11. `11-path-problems.md` - Root-to-leaf paths, path sum
12. `12-subtree-problems.md` - Same tree, subtree of another
13. `13-balanced-trees-intro.md` - Balance factor, why balancing matters
14. `14-avl-tree.md` - Rotations, self-balancing
15. `15-red-black-tree.md` - Properties, rotations (conceptual)
16. `16-tree-serialization.md` - Serialize and deserialize
17. `17-tree-views.md` - Left, right, top, bottom views
18. `18-morris-traversal.md` - O(1) space traversal
19. `19-tree-construction-problems.md` - Maximum binary tree, etc.
20. `20-binary-tree-to-linked-list.md` - Flatten tree
## Acceptance
- [ ] TreeNode class defined
- [ ] All traversals have both recursive and iterative versions
- [ ] AVL rotations explained with diagrams
- [ ] 20 complete topic files
## Done summary
- Created 08-trees category with 20 detailed topic files plus README
- Topics include: tree basics, all traversals, BST, tree construction, LCA, depth/height, path problems, subtrees, balanced trees, AVL, Red-Black, serialization, views, Morris traversal, and flattening
- Each topic has Python implementations with both recursive and iterative approaches

Why:
- This category is a fundamental prerequisite for heaps, graphs, and tries
- Trees appear in 20-30% of coding interviews

Verification:
- 21 markdown files created (20 topics + README)
- All topics follow the 7-section template structure
## Evidence
- Commits: 4396d5ebd273b9847e9e88b8d3a8c50a7da21ec6
- Tests: find 08-trees/ -name '*.md' | wc -l
- PRs: