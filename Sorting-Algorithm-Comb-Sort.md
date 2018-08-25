Comb Sort is mainly an improvement over Bubble Sort. Bubble sort always compares adjacent values. So all inversions are removed one by one. Comb Sort improves on Bubble Sort by using a gap of size more than 1. The gap starts with a large value and shrinks by a factor of 1.3 in every iteration until it reaches the value 1. Thus Comb Sort removes more than one inversion counts with one swap and performs better than Bubble Sort.

The shrink factor has been empirically found to be 1.3 (by testing Combsort on over 200,000 random lists) [Source: Wiki]

Although it works better than Bubble Sort on average, the worst case remains O(n2).

## Implementation
```java
import java.util.Arrays;

/**
*
* Comb Sort algorithm implementation
*
* Best-case performance O(n * log(n))
* Worst-case performance O(n ^ 2)
* Worst-case space complexity O(1)
*
* Comb sort improves on bubble sort.
* @author Ramesh Fadatare
*
*/

public class GenericCombSort {
	// To find gap between elements
	private int nextGap(int gap) {
		// Shrink gap by Shrink factor
		gap = (gap * 10) / 13;
		return (gap < 1) ? 1 : gap;
	}

	/**
	 * Function to sort arr[] using Comb
	 * 
	 * @param arr
	 *            - an array should be sorted
	 * @return sorted array
	 */
	public <T extends Comparable<T>> T[] sort(T arr[]) {
		int size = arr.length;

		// initialize gap
		int gap = size;

		// Initialize swapped as true to make sure that loop runs
		boolean swapped = true;

		// Keep running while gap is more than 1 and last iteration caused a
		// swap
		while (gap != 1 || swapped) {
			// Find next gap
			gap = nextGap(gap);

			// Initialize swapped as false so that we can check if swap happened
			// or not
			swapped = false;

			// Compare all elements with current gap
			for (int i = 0; i < size - gap; i++) {
				if (arr[i + gap].compareTo(arr[i]) < 0) {
					// Swap arr[i] and arr[i+gap]
					swapped = swap(arr, i, i + gap);
				}
			}
		}
		return arr;
	}

	static <T> boolean swap(T[] array, int idx, int idy) {
		T swap = array[idx];
		array[idx] = array[idy];
		array[idy] = swap;
		return true;
	}

	// Driver method
	public static void main(String args[]) {
		GenericCombSort genericCombSort = new GenericCombSort();
		Integer arr[] = { 8, 4, 1, 56, 3, -44, -1, 0, 36, 34, 8, 12, -66, -78, 23, -6, 28, 0 };

		System.out.println("Before Sorting an array : " + Arrays.toString(arr));
		genericCombSort.sort(arr);
		System.out.println("After Sorting an array : " + Arrays.toString(arr));

		String[] stringArray = { "c", "a", "e", "b", "d" };
		System.out.println("Before sorting the array elements : " + Arrays.toString(stringArray));
		genericCombSort.sort(stringArray);
		System.out.println("After sorting the array elements : " + Arrays.toString(stringArray));
	}
}
```
Output:
```
Before Sorting an array : [8, 4, 1, 56, 3, -44, -1, 0, 36, 34, 8, 12, -66, -78, 23, -6, 28, 0]
After Sorting an array : [-78, -66, -44, -6, -1, 0, 0, 1, 3, 4, 8, 8, 12, 23, 28, 34, 36, 56]
Before sorting the array elements : [c, a, e, b, d]
After sorting the array elements : [a, b, c, d, e]
```
## Performance
**Time Complexity:** Worst case complexity of this algorithm is O(n2) and the Best Case complexity is O(n).

**Auxiliary Space:** O(1).