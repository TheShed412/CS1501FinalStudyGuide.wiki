# Priority Queue
## ADT: Operations in a PQ Utilizing a Heap
1. Insert

2. Get highest priority: O(1), it is the root of the tree
   * getMin or getMax

3. Remove Highest Priority: O(lgn) avg, O(n) worst, we must rearrange the tree 
   * removeMax or removeMin
   * We must preserve the heap during insertion and removal. So, we swap the root with the right most array element (which is the last leaf in the tree) and swap the highest priority child to the root.

4. Insert: O(lgn) avg, O(n) worst, we must rearrange the tree

## Heap Property
* A heap is a Binary Search tree such that:
   * root is of higher priority than rightChild and leftChild
   * There is no relation of priority between rightChild and leftChild

