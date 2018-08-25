Tree sort uses a binary search tree. It involves scanning each element of the input and placing it into its proper position in a binary search tree. 

This has two phases:
* First phase is creating a binary search tree using the given array elements.
* Second phase is traversing the given binary search tree in order, thus resulting in a sorted array.

## Implemnetation
```java
package com.javaguides.javaalgorithm.sorting;

/**
 * Java program for implementation of TreeSort
 * 
 * @author Ramesh Fadatare
 *
 */
public class TreeSort {
	class Node {
		int key;
		Node left, right;

		public Node(int item) {
			key = item;
			left = right = null;
		}
	}

	Node root;

	TreeSort() 
    { 
        root = null; 
    }

	void insert(int key) {
		root = insertRec(root, key);
	}

	/*
	 * A recursive function to insert a new key in BST
	 */
	Node insertRec(Node root, int key) {

		/*
		 * If the tree is empty, return a new node
		 */
		if (root == null) {
			root = new Node(key);
			return root;
		}

		if (key < root.key)
			root.left = insertRec(root.left, key);
		else if (key > root.key)
			root.right = insertRec(root.right, key);

		return root;
	}

	void inorderRec(Node root) {
		if (root != null) {
			inorderRec(root.left);
			System.out.print(root.key + " ");
			inorderRec(root.right);
		}
	}

	void treeins(int arr[]) {
		for (int i = 0; i < arr.length; i++) {
			insert(arr[i]);
		}

	}

	public static void main(String[] args) {
		TreeSort tree = new TreeSort();
		int arr[] = { 60,70,30,40,50 };
		tree.treeins(arr);
		tree.inorderRec(tree.root);
	}
}
```
Output:
```
30 40 50 60 70
```
## Performance
**Average Case TiComplexity:y :** O(n log n) Adding one item to a Binary Search tree on average takes O(log n) time. Therefore, adding n items will take O(n log n) time

**Worst Case Time Complexity :** O(n2). The worst case time complexity of Tree Sort can be improved by using a self-balancing binary search tree like Red Black Tree, AVL Tree. Using self-balancing binary tree Tree Sort will take O(n log n) time to sort the array in worst case.

**Auxiliary Space :** O(n)

