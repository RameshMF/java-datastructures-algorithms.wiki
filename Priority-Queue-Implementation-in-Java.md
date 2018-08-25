A priority queue is an abstract data type, it is like a regular queue or stack data structure, but where additionally each element has a priority associated with it. In a priority queue, an element with high priority is served before an element with low priority. If two elements have the same priority, they are served according to their order in the queue.

This program demonstrates the implementation of a priority queue using a simple array. In this example, I give numbers that are bigger, a higher priority. Queues, in theory, have no fixed size but when using an array implementation it does.

```java
/**
 * This class implements a PriorityQueue using simple Array
 * 
 * A priority queue adds elements into positions based on their priority.
 * So the most important elements are placed at the front/on the top.
 * In this example I give numbers that are bigger, a higher priority.
 * Queues in theory have no fixed size but when using an array
 * implementation it does.
 * 
 * @author Ramesh Fadatare
 *
 */
class PriorityQueue{
	/** The max size of the queue */
	private int maxSize;
	/** The array for the queue */
	private int[] queueArray;
	/** How many items are in the queue */
	private int nItems;

	/**
	 * Constructor
	 * 
	 * @param size Size of the queue
	 */
	public PriorityQueue(int size){
		maxSize = size;
		queueArray = new int[size];
		nItems = 0;
	}

	/**
	 * Inserts an element in it's appropriate place
	 * 
	 * @param value Value to be inserted
	 */
	public void insert(int value){
		if(nItems == 0){
			queueArray[0] = value;
		}
		else{
			int j = nItems;
			while(j > 0 && queueArray[j-1] > value){
				queueArray[j] = queueArray[j-1]; //Shifts every element up to make room for insertion
				j--;
			}
			queueArray[j] = value; //Once the correct position is found the value is inserted
		}
		nItems++;
	}

	/**
	 * Remove the element from the front of the queue
	 * 
	 * @return The element removed
	 */
	public int remove(){
		return queueArray[--nItems];
	}

	/**
	 * Checks what's at the front of the queue
	 * 
	 * @return element at the front of the queue
	 */
	public int peek(){
		return queueArray[nItems-1];
	}

	/**
	 * Returns true if the queue is empty
	 * 
	 * @return true if the queue is empty
	 */
	public boolean isEmpty(){
		return(nItems == 0);
	}

	/**
	 * Returns true if the queue is full
	 * 
	 * @return true if the queue is full
	 */
	public boolean isFull(){
		return(nItems == maxSize);
	}

	/**
	 * Returns the number of elements in the queue
	 * 
	 * @return number of elements in the queue
	 */
	public int getSize(){
		return nItems;
	}
}

/**
 * This class implements the PriorityQueue class above.
 * 
 * @author Unknown
 *
 */
public class PriorityQueues{
	/**
	 * Main method
	 * 
	 * @param args Command Line Arguments
	 */
	public static void main(String args[]){
		PriorityQueue myQueue = new PriorityQueue(4);
		myQueue.insert(10);
		myQueue.insert(2);
		myQueue.insert(5);
		myQueue.insert(30);
		//[2, 3, 5, 10] Here higher numbers have higher priority, so they are on the top

		for(int i = 3; i>=0; i--)
			System.out.print(myQueue.remove() + " "); //will print the queue in reverse order [10, 5, 3, 2]

		//As you can see, a Priority Queue can be used as a sorting algotithm
	}
}
```
Output:
```
30 10 5 2 
```
One more example using Comparable interface.

```java
public class PriorityQueueImpl {
 
    @SuppressWarnings("rawtypes")
    private Comparable[] pQueue;
    private int index;
     
    public PriorityQueueImpl(int capacity){
        pQueue = new Comparable[capacity];
    }
     
    public void insert(Comparable item ){
        if(index == pQueue.length){
            System.out.println("The priority queue is full!! can not insert.");
            return;
        }
        pQueue[index] = item;
        index++;
        System.out.println("Adding element: "+item);
    }
     
    @SuppressWarnings("unchecked")
    public Comparable remove(){
        if(index == 0){
            System.out.println("The priority queue is empty!! can not remove.");
            return null;
        }
        int maxIndex = 0;
        // find the index of the item with the highest priority 
        for (int i=1; i<index; i++) { 
            if (pQueue[i].compareTo (pQueue[maxIndex]) > 0) { 
                maxIndex = i; 
            } 
        } 
        Comparable result = pQueue[maxIndex]; 
        System.out.println("removing: "+result);
        // move the last item into the empty slot 
        index--; 
        pQueue[maxIndex] = pQueue[index]; 
        return result;
    }
     
    public static void main(String a[]){
        PriorityQueueImpl pqi = new PriorityQueueImpl(5);
        pqi.insert(34);
        pqi.insert(23);
        pqi.insert(5);
        pqi.insert(87);
        pqi.insert(32);
        pqi.remove();
        pqi.remove();
        pqi.remove();
        pqi.remove();
        pqi.remove();
    }
}
```
Output:
```
Adding element: 34
Adding element: 23
Adding element: 5
Adding element: 87
Adding element: 32
removing: 87
removing: 34
removing: 32
removing: 23
removing: 5
```