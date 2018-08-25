Insertion sort is a simple and efficient comparison sort. In this algorithm, each iteration removes an element from the input data and inserts it into the correct position in the list being sorted. The choice of the element being removed from the input is random and this process is repeated until all input elements have gone through.
### Advantages
Simple implementation
* Efficient for small data
* Adaptive: If the input list is presorted [may not be completely] then insertions sort takes O(n + d), where d is the number of inversions
* Practically more efficient than selection and bubble sorts, even though all of them have O(n2) worst case complexity
* Stable: Maintains relative order of input data if the keys are same
* In-place: It requires only a constant amount O(1) of additional memory space
* Online: Insertion sort can sort the list as it receives it
### Algorithm
Every repetition of insertion sort removes an element from the input data and inserts it into the correct position in the already-sorted list until no input elements remain. Sorting is typically done in-place. The resulting array after k iterations has the property where the first k + 1 entries are sorted.

## Implementation
```java
import java.util.Arrays;

/**
 * Class demonstrate the Insertion sort algorithm
 * @author Ramesh Fadatare 
 *
 */

public class InsertionSort {
	/* Function to sort array using insertion sort */
	private void insertionSort(int arr[]) {
		int n = arr.length;
		for (int i = 1; i < n; ++i) {
			int key = arr[i];
			int j = i - 1;

			/*
			 * Move elements of arr[0..i-1], that are greater than key, to one
			 * position ahead of their current position
			 */
			while (j >= 0 && arr[j] > key) {
				arr[j + 1] = arr[j];
				j = j - 1;
			}
			arr[j + 1] = key;
		}
	}

	public static void main(String args[]) {
		InsertionSort insertionSort = new InsertionSort();
		int arr[] = { 20, 10, 5, 6, 2, 3, 4 };

		System.out.println("Before Sorting an array : " + Arrays.toString(arr));
		insertionSort.insertionSort(arr);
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
If every element is greater than or equal to every element to its left, the running time of insertion sort is Θ(n). This situation occurs if the array starts out already sorted, and so an already-sorted array is the best case for insertion sort.

1. Worst case complexity: Θ(n2)
1. Best case complexity: Θ(n)
1. Average case complexity: Θ(n2)
1. Worst case space complexity: O(n2) total, O(1) auxiliary
