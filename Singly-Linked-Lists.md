Generally “linked list” means a singly linked list. This list consists of a number of nodes in which each node has a next pointer to the following element. The link of the last node in the list is NULL, which indicates the end of the list.

## Declaration for a Linked List
Following is a type declaration for a linked list:
```java
/**
 * Class demonstrates the declaration for a linked list.
 * @author Ramesh Fadatare
 *
 */
public class ListNode{
	public ListNode next;
	public int data;

	// Creates an empty node.
	public ListNode(){
		next = null;
		data = Integer.MIN_VALUE;
	}

	// Creates a node storing the specified data.
	public ListNode (int data){
		next = null;
		this.data = data;
	}

	// Returns the node that follows this one.
	public ListNode getNext(){
		return next;
	}

	// Sets the node that follows this one.
	public void setNext (ListNode node){
		next = node;
	}

	// Returns the data stored in this node.
	public int getData(){
		return data;
	}

	// Sets the data stored in this node.
	public void setdata (int elem){
		data = elem;
	}
	
	// Sets the data stored in this node.
	public String toString (){
		return Integer.toString(data);
	}	
}
```
## Basic Operations on a List
1. Traversing the list
1. Inserting an item in the list
1. Deleting an item from the list

### Traversing the Linked List

Let us assume that the head points to the first node of the list. To traverse the list we do the following.
• Follow the pointers.
• Display the contents of the nodes (or count) as they are traversed.
• Stop when the next pointer points to NULL.
diagram here

**Find Length of a Linked List**

The _getCount()_ method takes a linked list as input and counts the number of nodes in the list.
```java
/* Returns count of nodes in linked list */
	public int getCount() {
		Node temp = head;
		int count = 0;
		while (temp != null) {
			count++;
			temp = temp.next;
		}
		return count;
	}
```
Time Complexity: O(n), for scanning the list of size n. Space Complexity: O(1), for creating a temporary variable.

## Singly Linked List Insertion
Insertion into a singly-linked list has three cases:
* Inserting a new node before the head (at the beginning)
* Inserting a new node after the tail (at the end of the list)
* Inserting a new node at the middle of the list (random location)

Note: To insert an element in the linked list at some position p, assume that after inserting the element the position of this new node is p.

### Inserting a Node in Singly Linked List at the Beginning
In this case, a new node is inserted before the current head node. Only one next pointer needs to be modified (new node’s next pointer) and it can be done in two steps:

- Update the next pointer of new node, to point to the current head.
Diagrma here
- Update head pointer to point to the new node.

### Inserting a Node in Singly Linked List at the Ending
In this case, we need to modify two next pointers (last nodes next pointer and new nodes next pointer).
- New nodes next pointer points to NULL.
- Last nodes next pointer points to the new node.

### Inserting a Node in Singly Linked List at the Middle
Let us assume that we are given a position where we want to insert the new node. In this case also, we need to modify two next pointers.
- If we want to add an element at position 3 then we stop at position 2. That means we traverse 2 nodes and insert the new node. For simplicity let us assume that the second node is called position node. The new node points to the next node of the position where we want to add this node.

diagram here

- Position node’s next pointer now points to the new node.
Note: We can implement the three variations of the insert operation separately.

Time Complexity: O(n), since, in the worst case, we may need to insert the node at the end of the list.

Space Complexity: O(1), for creating one temporary variable.

## Singly Linked List Deletion
Similar to insertion, here we also have three cases.
* Deleting the first node
* Deleting the last node
* Deleting an intermediate node
### Deleting the First Node in Singly Linked List
First node (current head node) is removed from the list. It can be done in two steps:
* Create a temporary node which will point to the same node as that of head.
* Now, move the head nodes pointer to the next node and dispose of the temporary node.
### Deleting the Last node in Singly Linked List
In this case, the last node is removed from the list. This operation is a bit trickier than removing the first node,  because the algorithm should find a node, which is previous to the tail. It can be done in three steps:
- Traverse the list and while traversing maintain the previous node address also. By the time we reach the end of the list, we will have two pointers, one pointing to the tail node and the other pointing to the node before the tail node.
- Update previous node’s next pointer with NULL.
- Dispose of the tail node.
### Deleting an Intermediate Node in Singly Linked List
In this case, the node to be removed is always located between two nodes. Head and tail links are not updated in this case. Such a removal can be done in two steps:

- Similar to the previous case, maintain the previous node while traversing the list. Once we find the node to be deleted, change the previous node’s next pointer to the next pointer of the node to be deleted.
- Dispose of the current node to be deleted

Time Complexity: O(n). In the worst case, we may need to delete the node at the end of the list.
Space Complexity: O(1). Since, we are creating only one temporary variable.

## Deleting Singly Linked List
This works by storing the current node in some temporary variable and freeing the current node. After freeing the current node, go to the next node with a temporary variable and repeat this process for all nodes.
Time Complexity: O(n), for scanning the complete list of size n. Space Complexity: O(1), for temporary variable.