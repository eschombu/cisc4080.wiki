# FAQ

1. What do we do if we have questions?
   - Email me! Or [open an **issue**](https://github.com/prof-erik/cisc4080/issues) if you see a problem or need clarification about some of the code! I'll try to also update this FAQ with the answers or links to the issue discussion.

1. How do I use a the `TreeNode` class in `huffman_code_tree()`?
   - Look in the [lecture](http://www.dsm.fordham.edu/~eschomburg/algorithms/lectures/lecture14.pdf) (and/or the textbook!) to see how to build a *full binary tree* that is used to build a Huffman code. In the pseudocode presented, you form a parent node for the two lowest frequency nodes in the min-priority queue. The `TreeNode` class defined in [`huffman.h`](../huffman.h) is this node, with some additional attributes and methods for convenience and/or for use in building a binary tree. You'll need to start out creating tree nodes with the alphabet, which should form the "leaves" of the tree, then create new internal nodes as you build the tree.

1. Any tips for testing code as I write it?
   - Learning how to test and debug code is one of the most important skills a developer must "develop". It is important to test independent pieces of code separately, as well as testing that they work together. As you write portions of code, if you have any question about how it will work, or even if you know but it is complicated, you should try to come up with simple test cases to diagnose whether the code works and is robust. For example, test whether you are correctly calculating symbol frequencies in the data you are trying to compress, or test whether a correct Huffman tree is built when you manually create a symbol frequency list (using `huffman::print_tree()` and `huffman::print_code()` in [`huffman.h`](../huffman.h), for example).