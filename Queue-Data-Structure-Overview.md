## What is a Queue?
A queue is an ordered list in which insertions are done at one end (rear) and deletions are done at other end (front). The first element to be inserted is the first one to be deleted. Hence, it is called First in First out (FIFO) or Last in Last out (LILO) list.

A queue is a data structure used for storing data (similar to Linked Lists and Stacks). In queue, the order in which data arrives is important. In general, a queue is a line of people or things waiting to be served in sequential order starting at the beginning of the line or sequence.

Similar to Stacks, special names are given to the two changes that can be made to a queue. When an element is inserted in a queue, the concept is called _EnQueue_, and when an element is removed from the queue, the concept is called _DeQueue_. _DeQueueing_ an empty queue is called underflow and EnQueuing an element in a full queue is called overflow. Generally, we treat them as exceptions. As an example, consider the snapshot of the queue.

## Queue Operations
The following operations make a queue an ADT. Insertions and deletions in the queue must follow the FIFO scheme. For simplicity, we assume the elements are integers.

### Main Queue Operations
* enQueue(int data): Inserts an element at the end of the queue
* int deQueue(): Removes and returns the element at the front of the queue
Auxiliary Queue Operations
* int Front(): Returns the element at the front without removing it
* int QueueSize(): Returns the number of elements stored in the queue
* int IsEmptyQueue(): Indicates whether no elements are stored in the queue or not

## Exceptions
Similar to other Queue Operations, executing _DeQueue_ on an empty queue throws an “Empty Queue Exception” and executing _EnQueue_ on a full queue throws a “Full Queue Exception”.

## Applications of Queue
Following are the some of the applications that use queues.
### Direct Applications
* Operating systems schedule jobs (with equal priority) in the order of arrival (e.g., a print queue).
* Simulation of real-world queues such as lines at a ticket counter, or any other first come the first-served scenario requires a queue.
* Multiprogramming.
* Asynchronous data transfer (file IO, pipes, sockets).
* Waiting times of customers at call center.
* Determining the number of cashiers to have at a supermarket.
## Indirect Applications
* Auxiliary data structure for algorithms
* Component of other data structures

## Implementation
There are many ways (similar to Stacks) of implementing queue operations and some of the commonly used methods are listed below.
1. Simple circular array based implementation
1. Dynamic circular array based implementation
1. Linked list implementation

