Welcome to the BinarySearchTree wiki!

## Deletion

### Cases

* Node to be deleted is a leaf node
return null from the nodeToBeDeleted

* Node to be deleted has only 1 child
return the left/right child of the nodeToBeDeleted 

* Node to be deleted has both the children
replace the data at nodeToBeDeleted with its inorder successor. point In order successor’s parent to inorder successor’s right subtree.

 

## Morris Traversal ( Threaded BST) : Without recursion : Takes no extra space O(1)

At each node decide whether to **_move towards_** left child or right child.

If moving towards right child, first print the value of node and then move.

How to decide which direction to move?

Find the leftmost node in left subtree.

See if the right of this node is pointing to the current node itself. If yes, break this right link and **_move towards the right_** child of the current node.

If no, create a pointer from this node to current node and then **_move to the left child_** of the current node
