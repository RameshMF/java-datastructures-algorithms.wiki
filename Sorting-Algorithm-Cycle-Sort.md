Cycle sort is an in-place, unstable sorting algorithm, a comparison sort that is theoretically optimal in terms of the total number of writes to the original array, unlike any other in-place sorting algorithm. It is based on the idea that the permutation to be sorted can be factored into cycles, which can individually be rotated to give a sorted result.

Example of cycle sort sorting a list of random numbers.

Read how Cycle sort algorithm works on [https://en.wikipedia.org/wiki/Cycle_sort](https://en.wikipedia.org/wiki/Cycle_sort)

Implementation
```java
import java.util.Arrays;

public class GenericCycleSort {
	public <T extends Comparable<T>> T[] sort(T[] arr) {
		int n = arr.length;

		// traverse array elements
		for (int j = 0; j <= n - 2; j++) {
			// initialize item as starting point
			T item = arr[j];

			// Find position where we put the item.
			int pos = j;
			for (int i = j + 1; i < n; i++)
				if (arr[i].compareTo(item) < 0)
					pos++;

			// If item is already in correct position
			if (pos == j)
				continue;

			// ignore all duplicate elements
			while (item.compareTo(arr[pos]) == 0)
				pos += 1;

			// put the item to it's right position
			if (pos != j) {
				item = replace(arr, pos, item);
			}

			// Rotate rest of the cycle
			while (pos != j) {
				pos = j;

				// Find position where we put the element
				for (int i = j + 1; i < n; i++)
					if (arr[i].compareTo(item) < 0) {
						pos += 1;
					}

				// ignore all duplicate elements
				while (item.compareTo(arr[pos]) == 0)
					pos += 1;

				// put the item to it's right position
				if (item != arr[pos]) {
					item = replace(arr, pos, item);
				}
			}
		}

		return arr;
	}

	private <T extends Comparable<T>> T replace(T[] arr, int pos, T item) {
		T temp = item;
		item = arr[pos];
		arr[pos] = temp;
		return item;
	}

	public static void main(String[] args) {
		Integer arr[] = { 4, 23, 6, 78, 1, 26, 11, 23, 0, -6, 3, 54, 231, 9, 12 };
		GenericCycleSort cycleSort = new GenericCycleSort();
		
		System.out.println("Before Sorting an array : " + Arrays.toString(arr));
		cycleSort.sort(arr);
		System.out.println("After Sorting an array : " + Arrays.toString(arr));
		
		String[] stringArray = { "c", "a", "e", "b", "d" };
		System.out.println("Before sorting the array elements : " + Arrays.toString(stringArray));
		cycleSort.sort(stringArray);
		System.out.println("After sorting the array elements : " + Arrays.toString(stringArray));
	}
}
```
Output:
```
Before Sorting an array : [4, 23, 6, 78, 1, 26, 11, 23, 0, -6, 3, 54, 231, 9, 12]
After Sorting an array : [-6, 0, 1, 3, 4, 6, 9, 11, 12, 23, 23, 26, 54, 78, 231]
Before sorting the array elements : [c, a, e, b, d]
After sorting the array elements : [a, b, c, d, e]
```
## Performance
1. Time Complexity : O(n2)
1. Worst Case : O(n2)
1. Average Case: O(n2)
1. Best Case : O(n2)

This sorting algorithm is best suited for situations where memory write or swap operations are costly.