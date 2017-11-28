# FAQ

1. What do we do if we have questions?
   - Email me! Or [open an **issue**](https://github.com/prof-erik/cisc4080/issues) if you see a problem or need clarification about some of the code! I'll try to also update this FAQ with the answers or links to the issue discussion.

1. How do I use a the `TreeNode` class in `huffman_code_tree()`?
   - Look in the [lecture](http://www.dsm.fordham.edu/~eschomburg/algorithms/lectures/lecture14.pdf) (and/or the textbook!) to see how to build a *full binary tree* that is used to build a Huffman code. In the pseudocode presented, you form a parent node for the two lowest frequency nodes in the min-priority queue. The `TreeNode` class defined in [`huffman.h`](huffman.h) is this node, with some additional attributes and methods for convenience and/or for use in building a binary tree. You'll need to start out creating tree nodes with the alphabet, which should form the "leaves" of the tree, then create new internal nodes as you build the tree.