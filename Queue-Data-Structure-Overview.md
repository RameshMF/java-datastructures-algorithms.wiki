## What is a Queue?
A queue is an ordered list in which insertions are done at one end (rear) and deletions are done at other end (front). The first element to be inserted is the first one to be deleted. Hence, it is called First in First out (FIFO) or Last in Last out (LILO) list.

A queue is a data structure used for storing data (similar to Linked Lists and Stacks). In queue, the order in which data arrives is important. In general, a queue is a line of people or things waiting to be served in sequential order starting at the beginning of the line or sequence.

## Queue Concepts
* When an element is inserted in a queue, the concept is called _EnQueue_.
* When an element is removed from the queue, the concept is called _DeQueue_.
* _DeQueueing_ an empty queue is called underflow (treat as Exception).
* EnQueuing an element in a full queue is called overflow (treat as Exception).

## Queue Operations
Queue operations may involve initializing or defining the queue, utilizing it, and then completely erasing it from the memory. Here we shall try to understand the basic operations associated with queues −
* enqueue() − add (store) an item to the queue.
* dequeue() − remove (access) an item from the queue.

Few more functions are required to make the above-mentioned queue operation efficient. These are −

* peek() − Gets the element at the front of the queue without removing it.
* isfull() − Checks if the queue is full.
* isempty() − Checks if the queue is empty.

In queue, we always dequeue (or access) data, pointed by a front pointer and while enqueuing (or storing) data in the queue we take help of rear pointer.

### Enqueue Operation
Queues maintain two data pointers, front and rear. Therefore, its operations are comparatively difficult to implement than that of stacks.

The following steps should be taken to enqueue (insert) data into a queue −

Step 1 − Check if the queue is full.

Step 2 − If the queue is full, produce overflow error and exit.

Step 3 − If the queue is not full, increment rear pointer to point the next empty space.

Step 4 − Add data element to the queue location, where the rear is pointing.

Step 5 − return success.

### Dequeue Operation
Accessing data from the queue is a process of two tasks − access the data where front is pointing and remove the data after access. The following steps are taken to perform dequeue operation −

Step 1 − Check if the queue is empty.

Step 2 − If the queue is empty, produce underflow error and exit.

Step 3 − If the queue is not empty, access the data where front is pointing.

Step 4 − Increment front pointer to point to the next available data element.

Step 5 − Return success.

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

