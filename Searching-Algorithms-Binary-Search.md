In this article, we will learn in details about Binary Search algorithm.
First, we will discuss some basics like what is searching and why do we need searching and types of searching etc.

## What is Searching?
In computer science, searching is the process of finding an item with specified properties from a collection of items. The items may be stored as records in a database, simple data elements in arrays, text in files, nodes in trees, vertices and edges in graphs, or they may be elements of other search spaces.

## Why do we need Searching?
Searching is one of the core computer science algorithms. We know that today’s computers store a lot of information. To retrieve this information proficiently we need very efficient searching algorithms.

There are certain ways of organizing the data that improves the searching process. That means, if we keep the data in proper order, it is easy to search the required element. Sorting is one of the techniques for making the elements ordered. In this article, we will see different searching algorithms.

## Binary Search with Example
Binary search is a fast search algorithm with run-time complexity of Ο(log n). This search algorithm works on the principle of divide and conquer. For this algorithm to work properly, the data collection should be in the sorted form.

Let us consider the problem of searching for a word in a dictionary. Typically, we directly go to some approximate page [say, middle page] and start searching from that point. If the name that we are searching for is the same then the search is complete. If the page is before the selected pages then apply the same process for the first half; otherwise, apply the same process to the second half. Binary search also works in the same way. The algorithm applying such a strategy is referred to as a binary search algorithm.

**Remember – the key aspect here is that the array is already sorted.**

If the search ends with the remaining half being empty, the key is not in the array.
## How Binary Search Works?

## Binary Search Implementation using Java

### Iterative Implementation
```java
public class BinarySearch {

	public int binarySearchIteratively(int[] sortedArray, int key) {
		int low = 0;
	    int high = sortedArray.length - 1;
		int index = Integer.MAX_VALUE;

		while (low <= high) {

			int mid = (low + high) / 2;

			if (sortedArray[mid] < key) {
				low = mid + 1;
			} else if (sortedArray[mid] > key) {
				high = mid - 1;
			} else if (sortedArray[mid] == key) {
				index = mid;
				break;
			}
		}
		return index;
	}

	
	public static void main(String[] args) {
		int[] sortedArray = { 0, 1, 2, 3, 4, 5, 5, 6, 7, 8, 9, 9 };
	    int key = 6;
	    
	    BinarySearch binSearch = new BinarySearch();
        int index = binSearch.binarySearchIteratively(sortedArray, key);
        System.out.println("Search element found " + key+ " in location index : " + index);
	}
}
```
Output:
```
Search element  6 found in location index : 7
```
The _binarySearchIteratively_ method takes a _sortedArray_, _key_ & the _low & high_ indexes of the _sortedArray_ as arguments. When the method runs for the first time the low, the first index of the _sortedArray_, is 0, while the _high_, the _last_ index of the _sortedArray_, is equal to its length – 1.

The middle is the middle index of the _sortedArray_. Now the algorithm runs a while loop comparing the key with the array value of the middle index of the _sortedArray_.

### Recursive Implementation
Now, let’s have a look at a simple, recursive implementation as well:
```java
public class BinarySearch {

	public int binarySearchRecursively(int[] sortedArray, int key, int low, int high) {

		int middle = (low + high) / 2;
		if (high < low) {
			return -1;
		}

		if (key == sortedArray[middle]) {
			return middle;
		} else if (key < sortedArray[middle]) {
			return binarySearchRecursively(sortedArray, key, low, middle - 1);
		} else {
			return binarySearchRecursively(sortedArray, key, middle + 1, high);
		}
	}

	
	public static void main(String[] args) {
		int[] sortedArray = { 0, 1, 2, 3, 4, 5, 5, 6, 7, 8, 9, 9 };
	    int key = 6;
	    
	    BinarySearch binSearch = new BinarySearch();
        
        int index = binSearch.binarySearchRecursively(sortedArray, key, 0, sortedArray.length -1);
        System.out.println("Search element found in location index : " + index);
        
	}
}
```
Output:
```
Search element found in location index : 7
```

The _binarySearchRecursively_ method accepts a _sortedArray_, _key_, the _low_ and _high_ indexes of the _sortedArray_.
### Using Arrays.binarySearch()
```java
public class BinarySearch {

	public int runBinarySearchUsingJavaArrays(int[] sortedArray, Integer key) {
		int index = Arrays.binarySearch(sortedArray, key);
		return index;
	}

	public static void main(String[] args) {
		int[] sortedArray = { 0, 1, 2, 3, 4, 5, 5, 6, 7, 8, 9, 9 };
	    int key = 6;
	    
	    BinarySearch binSearch = new BinarySearch();
        int index1 = binSearch.runBinarySearchUsingJavaArrays(sortedArray, key);
        System.out.println("Search element found in location index : " + index1);
	}
}
```
Output:
```
Search element found in location index : 7
```
### Using Collections.binarySearch()
```java
public class BinarySearch {

	public int runBinarySearchUsingJavaCollections(List<Integer> sortedList, Integer key) {
		int index = Collections.binarySearch(sortedList, key);
		return index;
	}
	
	public static void main(String[] args) {
		Integer[] sortedArray = { 0, 1, 2, 3, 4, 5, 5, 6, 7, 8, 9, 9 };
	    int key = 6;
	    
	    BinarySearch binarySearch = new BinarySearch();
        int index1 = binarySearch.runBinarySearchUsingJavaCollections(Arrays.asList(sortedArray), key);
        System.out.println("Search element found in location index : " + index1);
	}
}
```
Output:
```
Search element found in location index : 7
```
**Time Complexity:**
The time complexity of Binary Search can be written as
```
T(n) = T(n/2) + c 
```

**Auxiliary Space:** O(1) in case of iterative implementation. In case of recursive implementation, O(Logn) recursion call stack space.

**Algorithmic Paradigm:** Decrease and Conquer.
