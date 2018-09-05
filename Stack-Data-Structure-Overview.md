## What is a Stack?
A stack is an ordered list in which insertion and deletion are done at one end, called top. The last element inserted is the first one to be deleted. Hence, it is called the Last in First out (LIFO) or First in Last out (FILO) list.

## Stack Real-World Examples
A pile of plates in a cafeteria is a good example of a stack. The plates are added to the stack as they are cleaned and they are placed on the top. When a plate, is required it is taken from the top of the stack. The first plate placed on the stack is the last one to be used.

### Stack Concepts
1. When an element is inserted in a stack, the concept is called a push.
2. When an element is removed from the stack, the concept is called pop. 
3. Trying to pop out an empty stack is called underflow (treat as Exception).
4. Trying to push an element in a full stack is called overflow (treat as Exception).

## Stack Operations
The following operations make a stack an Abstract Data Type. For simplicity, assume the data is an integer type.
### Main stack operations
* void push(int data): Inserts data onto stack.
* int pop(): Removes and returns the last inserted element from the stack.
### Auxiliary stack operations
* int Top(): Returns the last inserted element without removing it.
* int Size(): Returns the number of elements stored in the stack.
* int IsEmptyStack(): Indicates whether any elements are stored in the stack or not.
* int IsFullStack(): Indicates whether the stack is full or not.

## Applications of Stack
Following are some of the applications in which stacks play an important role.
### Direct applications
* Balancing of symbols
* Infix-to-postfix conversion
* Evaluation of postfix expression
* Implementing function calls (including recursion)
* Finding of spans (finding spans in stock markets, refer to Problems section)
* Page-visited history in a Web browser [Back Buttons]
* Undo sequence in a text editor
* Matching Tags in HTML and XML
### Indirect applications
* Auxiliary data structure for other algorithms (Example: Tree traversal algorithms) 
* Component of other data structures (Example: Simulating queues, Queues)

## Implementation
There are many ways of implementing Stack; below are the commonly used methods.
1. Simple array based implementation
1. Dynamic array based implementation
1. Linked lists implementation


Refer javatpoint
https://www.javatpoint.com/data-structure-stack