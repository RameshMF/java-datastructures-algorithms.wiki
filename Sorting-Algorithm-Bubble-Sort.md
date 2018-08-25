_Sorting_ is an algorithm that arranges the elements of a list in a certain order [either ascending or descending].

## Bubble Sort Overview
Bubble sort is the simplest sorting algorithm. It works by iterating the input array from the first element to the last, comparing each pair of elements and swapping them if needed. Bubble sort continues its iterations until no more swaps are needed. The algorithm gets its name from the way smaller elements “bubble” to the top of the list. Generally, insertion sort has better performance than bubble sort. Some researchers suggest that we should not teach bubble sort because of its
simplicity and high time complexity.

The only significant advantage that bubble sort has over other implementations is that it can detect whether the input list is already sorted or not.

## Bubble Sort Implementation
Let's write bubble sorting logic in three different ways such as iterative, recursively and optimized.

### Iterative solution
```java
// Simple logic using for loops
private void bubbleSort(int arr[]) {
	int n = arr.length;
	for (int i = 0; i < n - 1; i++)
		for (int j = 0; j < n - i - 1; j++)
			if (arr[j] > arr[j + 1]) {
				// swap temp and arr[i]
				int temp = arr[j];
				arr[j] = arr[j + 1];
				arr[j + 1] = temp;
			}
}
```
### Recursive Solution
```java
// recursive bubble sort
private void bubbleSort(int arr[], int n) {
	// Base case
	if (n == 1)
		return;

	// One pass of bubble sort. After
	// this pass, the largest element
	// is moved (or bubbled) to end.
	for (int i = 0; i < n - 1; i++) {
		if (arr[i] > arr[i + 1]) {
			// swap arr[i], arr[i+1]
			int temp = arr[i];
			arr[i] = arr[i + 1];
			arr[i + 1] = temp;
		}
	}

	// Largest element is fixed,
	// recur for remaining array
	bubbleSort(arr, n - 1);
}
```
### Optimized Solution
The above logic for bubble sort algorithm takes _O(n2)_ (even in best case). We can improve it by using one extra flag. No more swaps indicate the completion of sorting. If the list is already sorted, we can use this flag to skip the remaining passes.
```java
// optimized
private void optimizedBubbleSort(int[] arr) {
	int i = 0, n = arr.length;

	boolean swapNeeded = true;
	while (i < n - 1 && swapNeeded) {
		swapNeeded = false;
		for (int j = 1; j < n - i; j++) {
			if (arr[j - 1] > arr[j]) {

				int temp = arr[j - 1];
				arr[j - 1] = arr[j];
				arr[j] = temp;
				swapNeeded = true;
			}
		}
		if (!swapNeeded)
			break;
		i++;
	}
}
```
This modified version improves the best case of bubble sort to O(n).

### Complete Program
```java
import java.util.Arrays;

/**
 * Class demonstrate the Bubble sorting algorithm
 * @author Ramesh Fadatare 
 *
 */
public class BubbleSort {

	// recursive bubble sort
	private void bubbleSort(int arr[], int n) {
		// Base case
		if (n == 1)
			return;

		// One pass of bubble sort. After
		// this pass, the largest element
		// is moved (or bubbled) to end.
		for (int i = 0; i < n - 1; i++) {
			if (arr[i] > arr[i + 1]) {
				// swap arr[i], arr[i+1]
				int temp = arr[i];
				arr[i] = arr[i + 1];
				arr[i + 1] = temp;
			}
		}

		// Largest element is fixed,
		// recur for remaining array
		bubbleSort(arr, n - 1);
	}

	// Simple logic using for loops
	private void bubbleSort(int arr[]) {
		int n = arr.length;
		for (int i = 0; i < n - 1; i++)
			for (int j = 0; j < n - i - 1; j++)
				if (arr[j] > arr[j + 1]) {
					// swap temp and arr[i]
					int temp = arr[j];
					arr[j] = arr[j + 1];
					arr[j + 1] = temp;
				}
	}

	// optimized
	private void optimizedBubbleSort(int[] arr) {
		int i = 0, n = arr.length;

		boolean swapNeeded = true;
		while (i < n - 1 && swapNeeded) {
			swapNeeded = false;
			for (int j = 1; j < n - i; j++) {
				if (arr[j - 1] > arr[j]) {

					int temp = arr[j - 1];
					arr[j - 1] = arr[j];
					arr[j] = temp;
					swapNeeded = true;
				}
			}
			if (!swapNeeded)
				break;
			i++;
		}
	}

	public static void main(String[] args) {

		final int[] arr = { 1, 4, 5, 6, 7, 8, 2, 3 };
		final BubbleSort bubbleSort = new BubbleSort();
		System.out.println("Before sorting the array elements : " + Arrays.toString(arr));
		bubbleSort.bubbleSort(arr);

		System.out.println("After sorting the array elements : " + Arrays.toString(arr));

		bubbleSort.optimizedBubbleSort(arr);
		System.out.println("After sorting the array elements order : " + Arrays.toString(arr));

		bubbleSort.bubbleSort(arr, arr.length);
		System.out.println("After sorting the array elements order : " + Arrays.toString(arr));
	}
}
```
Output:
```
Before sorting the array elements : [1, 4, 5, 6, 7, 8, 2, 3]
After sorting the array elements : [1, 2, 3, 4, 5, 6, 7, 8]
After sorting the array elements order : [1, 2, 3, 4, 5, 6, 7, 8]
After sorting the array elements order : [1, 2, 3, 4, 5, 6, 7, 8]
```
### Performance
1. Worst case complexity : O(n2)
1. Best case complexity (Improved version) : O(n)
1. Average case complexity (Basic version) : O(n2)
1. Worst case space complexity : O(1) auxiliary