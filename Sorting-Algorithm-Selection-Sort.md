## Selection Sort Overview
Selection sort is an in-place sorting algorithm. Selection sort works well for small files. It is used for sorting the files with very large values and small keys. This is because selection is made based on keys and swaps are made only when equired.
### Advantages
* Easy to implement
* In-place sort (requires no additional storage space)
### Disadvantages
* Doesn’t scale well: O(n2)
### Algorithm
1. Find the minimum value in the list
2. Swap it with the value in the current position
3. Repeat this process for all the elements until the entire array is sorted

This algorithm is called selection sort since it repeatedly selects the smallest element.
## Implementation

```java
import java.util.Arrays;

/**
 * Class demonstrate the Selection sort algorithm
 * @author Ramesh Fadatare 
 *
 */
public class SelectionSort {

	void selectionSort(int arr[]) {
		int size = arr.length;

		// One by one move boundary of unsorted subarray
		for (int i = 0; i < size - 1; i++) {
			// Find the minimum element in unsorted array
			int minIndex = i;
			for (int j = i + 1; j < size; j++)
				if (arr[j] < arr[minIndex])
					minIndex = j;

			// Swap the found minimum element with the first
			// element
			int temp = arr[minIndex];
			arr[minIndex] = arr[i];
			arr[i] = temp;
		}
	}

	// Driver code to test above
	public static void main(String args[]) {
		SelectionSort selectionSortb = new SelectionSort();
		int arr[] = { 20,10,5,6,2,3,4};
		
		System.out.println("Before Sorting an array : " + Arrays.toString(arr));
		selectionSortb.selectionSort(arr);
		System.out.println("After Sorting an array : " + Arrays.toString(arr));
	}
}
```
Output:
```
Before Sorting an array : [20, 10, 5, 6, 2, 3, 4]
After Sorting an array : [2, 3, 4, 5, 6, 10, 20]
```
## Performance
1. Worst case complexity : O(n2)
1. Best case complexity : O(n2)
1. Average case complexity : O(n2)
1. Worst case space complexity: O(1) auxiliary