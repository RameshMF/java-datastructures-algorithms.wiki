In this article, we will discuss Stack implementation using Linked List in Java. Instead of using an array, we can also use a linked list to implement a stack. Linked list allocates the memory dynamically. However, time complexity in both the scenario is the same for all the operations i.e. push, pop and peek.

In linked list implementation of a stack, the nodes are maintained non-contiguously in the memory. Each node contains a pointer to its immediate successor node in the stack. Stack is said to be overflown if the space left in the memory heap is not enough to create a node. the Instead of using array, we can also use linked list to implement stack. Linked list allocates the memory dynamically. However, time complexity in both the scenario is same for all the operations i.e. push, pop and peek.

Push operation is implemented by inserting an element at the beginning of the list. Pop operation is implemented by deleting the node from the beginning (the header/top node).

## Implementation of a Stack using Linked List

Let's first create LinkedList Node class.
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
Let's write an program to demonstrate Stack implementation using LinkedList in Java.
```java
import java.util.EmptyStackException;

import com.javaguides.javads.lists.ListNode;

/**
 * An implementation of a Stack using a Linked List
 * @author Ramesh Fadatare
 *
 */
public class LinkedStack {
	private int length; // indicates the size of the linked list
	private ListNode top;

	// Constructor: Creates an empty stack.
	public LinkedStack() {
		length = 0;
		top = null;
	}

	// Adds the specified data to the top of this stack.
	public void push(int data) {
		ListNode temp = new ListNode(data);
		temp.setNext(top);
		top = temp;
		length++;
	}

	// Removes the data at the top of this stack and returns a
	// reference to it. Throws an EmptyStackException if the stack
	// is empty.
	public int pop() throws EmptyStackException {
		if (isEmpty())
			throw new EmptyStackException();
		int result = top.getData();
		top = top.getNext();
		length--;
		return result;
	}

	// Returns a reference to the data at the top of this stack.
	// The data is not removed from the stack. Throws an
	// EmptyStackException if the stack is empty.
	public int peek() throws EmptyStackException {
		if (isEmpty())
			throw new EmptyStackException();

		return top.getData();
	}

	// Returns true if this stack is empty and false otherwise.
	public boolean isEmpty() {
		return (length == 0);
	}

	// Returns the number of elements in the stack.
	public int size() {
		return length;
	}

	// Returns a string representation of this stack.
	public String toString() {
		String result = "";
		ListNode current = top;
		while (current != null) {
			result = result + current.toString() + "\n";
			current = current.getNext();
		}

		return result;
	}

	public static void main(String[] args) {

		LinkedStack stack = new LinkedStack();
		stack.push(1);
		stack.push(2);
		stack.push(3);
		stack.push(4);
		stack.push(5);

		stack.toString();

		System.out.println("Size of stack is: " + stack.size());

		stack.pop();
		stack.pop();

		System.out.println("Top element of stack is: " + stack.peek());

	}
}
```
Output:
```
Size of stack is: 5
Top element of stack is: 3
```
## Performance
Let n be the number of elements in the stack. The complexities for operations with this representation can be given as:
* Space Complexity (for n push operations) O(n)
* Time Complexity of create Stack: DynArrayStack() O(1)
* Time Complexity of push() O(1) (Average)
* Time Complexity of pop() O(1)
* Time Complexity of top() O(1)
* Time Complexity of isEmpty() O(1)
* Time Complexity of deleteStack() O(n)

## Comparing Array Implementation & Linked List Implementation
### Array Implementation
* Operations take constant time.
* Expensive doubling operation every once in a while.
* Any sequence of n operations (starting from empty stack) - “amortized” bound takes time proportional to n.
### Linked List Implementation
* Grows and shrinks gracefully.
* Every operation takes constant time O(1).
* Every operation uses extra space and time to deal with references.
