- What is a binary tree? Explain the concept of nodes; including parent and child nodes. Given a binary tree containing N nodes, what is the maximum height such a tree can have? Explain in detail the invariants of a binary search tree. 
max height is log N. This is because each node can contain 2 nodes. At the ith level , there can only be a maximum of 2^i nodes. when traversing down the tree, at each left or right turn, we are effectively narrowing the node look for by half. 

A binary tree is a form of tree graph where each parent node can only contain atmost 2 child node. One node is marked as the root node which has no parent node. the child nodes may have an order which is left to right. 

- How many children does a non-leaf node have in a binary tree? How many parents does a non-root node have in a binary tree? Explain what makes a tree balanced or unbalanced. Given the following BST, identify the parent nodes and their child nodes:  
    
    ![](https://static.au.edusercontent.com/files/CQ2B4wJiGIRJj599eG6bmKb0)
    
2 and 1. 
balanced means when the height of a the left subtree has a height that is equal to or less by 1 than the height of the right subtree

- Explain briefly how in-order/pre-order/post-order traversal works in a binary tree. Use an example each to help explain.
    in-order:
	    it processes the left subtree in order, then processes the root node, then processes the right tree 
- Describe the concept of Expression Tree? What are the properties of Expression Trees? Given the following expression tree, write the pre/post/in order traversal expression:  
    
    ![](https://static.au.edusercontent.com/files/1vZNUtn9FwOO1ZIvdFCqWhcw)
    

- What is the worst-case complexity of the insertion, deletion, and lookup operations on a BST? Elaborate for each case.
    
- Consider that BSTs can be used to implement the Dictionary ADT. In this case, state what is the worst-case complexity of the following Dictionary operations and explain your answer:  
    - `add`  
    - `search`  
    - `delete`
    

- Explain the concept of Binary Search Tree Operations. What is the best- and worst-case time complexity of searching for an element in a Binary Search Tree with N nodes? Explain your answers for the complexity. Given a Binary Search Tree with N nodes, what is the worst-case time complexity of deleting an element?
    
- Describe the TreeSort sorting algorithm. Explain what operations of a BST are used by this algorithm? Provide and analyse the best-case and worst-case complexity of TreeSort. Is there a way to improve the worst-case?