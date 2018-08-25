In this article, we will learn how to implement Stack using fixed size Array. 

## Implementation of Stack using Fixed Size Array
In the array, we add elements from left to right and use a variable to keep track of the index of the top element. The array storing the stack elements may become full. A push operation will then throw a full stack exception. Similarly, if we try deleting an element from an empty stack it will throw a stack empty exception.

The input to below program
* Stack size : 5
* Push elements to stack: 5, 8, 2, 9
* Output:
```
*********************Stack Array Implementation*********************
Print stack elements before pop(): [5, 8, 2, 9]
Size of stack : 4
Pop element from Stack : 9
Print stack elements after opo() : [5, 8, 2]
```

```java
/**
 * Implementation of Stack using Fixed Size Array
 * @author Ramesh Fadatare
 *
 */
public class FixedSizeArrayStack {
	// Length of the array used to implement the stack.
	protected int capacity;

	// Default array capacity.
	public static final int CAPACITY = 16; // power of 2

	// Array used to implement the stack.
	protected int[] stackRep;

	// Index of the top element of the stack in the array.
	protected int top = -1;

	// Initializes the stack to use an array of default length.
	public FixedSizeArrayStack() {
		this(CAPACITY); // default capacity
	}

	// Initializes the stack to use an array of given length.
	public FixedSizeArrayStack(int cap) {
		capacity = cap;
		stackRep = new int[capacity]; 
	}

	// Returns the number of elements in the stack. 
	// This method runs in O(1) time.
	public int size() {
		return (top + 1);
	}

	// Checks whether the stack is empty. This method runs in O(1) time.
	public boolean isEmpty() {
		return (top < 0);
	}

	// Inserts an element at the top of the stack. 
	// This method runs in O(1) time.
	public void push(int data) throws Exception {
		if (size() == capacity)
			throw new Exception("Stack is full.");
		stackRep[++top] = data;
	}

	// Inspects the element at the top of the stack. 
	// This method runs in O(1) time.
	public int top() throws Exception {
		if (isEmpty())
			throw new Exception("Stack is empty.");
		return stackRep[top];
	}

	// Removes the top element from the stack. 
	// This method runs in O(1) time.
	public int pop() throws Exception {
		int data;
		if (isEmpty())
			throw new Exception("Stack is empty.");
		data = stackRep[top];
		stackRep[top--] = Integer.MIN_VALUE; // dereference S[top] for garbage
												// collection.
		return data;
	}

	public String toString() {
		String s;
		s = "[";
		if (size() > 0)
			s += stackRep[0];
		if (size() > 1)
			for (int i = 1; i <= size() - 1; i++) {
				s += ", " + stackRep[i];
			}
		return s + "]";
	}
	
	public static void main(String args[]) throws Exception {
		FixedSizeArrayStack myStack = new FixedSizeArrayStack(5); // Declare a stack of
		// Populate the stack
		myStack.push(5);
		myStack.push(8);
		myStack.push(2);
		myStack.push(9);

		System.out.println("*********************Stack Array Implementation*********************");
		System.out.println("Print stack elements before pop(): " + myStack.toString());
		System.out.println("Size of stack : " + myStack.size()); 
		System.out.println("Pop element from Stack : " + myStack.pop()); 
		System.out.println("Print stack elements after opo() : " + myStack.toString());
	}
}
```
Output:
```
*********************Stack Array Implementation*********************
Print stack elements before pop(): [5, 8, 2, 9]
Size of stack : 4
Pop element from Stack : 9
Print stack elements after opo() : [5, 8, 2]
```
Let's trying to pop out an empty stack is called underflow (throw as Exception).
```
Exception in thread "main" java.lang.Exception: Stack is empty.
	at com.javaguides.javads.stacks.FixedSizeArrayStack.pop(FixedSizeArrayStack.java:64)
	at com.javaguides.javads.stacks.FixedSizeArrayStack.main(FixedSizeArrayStack.java:94)
```

Trying to push an element in a full stack is called overflow (throw as Exception).
Output:
```
        Exception in thread "main" java.lang.Exception: Stack is full.
	at com.javaguides.javads.stacks.FixedSizeArrayStack.push(FixedSizeArrayStack.java:47)
	at com.javaguides.javads.stacks.FixedSizeArrayStack.main(FixedSizeArrayStack.java:88)
```
## Performance & Limitations
### Performance
Let n be the number of elements in the stack. The complexities of stack operations with this representation can be given as:
* Space Complexity (for n push operations) O(n)
* Time Complexity of push() O(1)
* Time Complexity of pop() O(1)
* Time Complexity of size() O(1)
* Time Complexity of isEmpty() O(1)
* Time Complexity of isFullStack() O(1)
* Time Complexity of deleteStack() O(1)
### Limitations
The maximum size of the stack must first be defined and it cannot be changed. Trying to push a new element into a full stack causes an implementation-specific exception.
