Radix Sort is a non-comparative integer sorting algorithm that sorts data with integer keys by grouping keys by the individual digits which share the same significant position and value. A positional notation is required, but because integers can represent strings of characters (e.g., names or dates) and specially formatted floating point numbers, radix sort is not limited to integers. Radix sort dates back as far as 1887 to the work of Herman Hollerith on tabulating machines.

## Algorithm:
1) Take the least significant digit of each element.
2) Sort the list of elements based on that digit, but keep the order of elements with the same digit (this is the definition of a stable sort).
3) Repeat the sort with each more significant digit.

The speed of Radix sort depends on the inner basic operations. If the operations are not efficient enough, Radix sort can be slower than other algorithms such as Quick sort and Merge sort.

## Implementation of Radix Sort
```java
import java.util.Arrays;

/**
 * Radix sort is a non-comparative integer sorting algorithm that sorts data
 * with integer keys by grouping keys by the individual digits which share the
 * same significant position and value. A positional notation is required, but
 * because integers can represent strings of characters (e.g., names or dates)
 * and specially formatted floating point numbers, radix sort is not limited to
 * integers.
 * <p>
 * Family: Bucket.<br>
 * Space: 10 Buckets with at most n integers per bucket.<br>
 * Stable: True.<br>
 * <p>
 * Average case = O(n*k)<br>
 * Worst case = O(n*k)<br>
 * Best case = O(n*k)<br>
 * <p>
 * NOTE: n is the number of digits and k is the average bucket size
 * <p>
 * 
 * @author Ramesh Fadatare
 */

public class RadixSort {
	private static int getMax(int arr[], int n) {
		int mx = arr[0];
		for (int i = 1; i < n; i++)
			if (arr[i] > mx)
				mx = arr[i];
		return mx;
	}

	private static void countSort(int arr[], int n, int exp) {
		int output[] = new int[n];
		int i;
		int count[] = new int[10];
		Arrays.fill(count, 0);

		for (i = 0; i < n; i++)
			count[(arr[i] / exp) % 10]++;

		for (i = 1; i < 10; i++)
			count[i] += count[i - 1];

		for (i = n - 1; i >= 0; i--) {
			output[count[(arr[i] / exp) % 10] - 1] = arr[i];
			count[(arr[i] / exp) % 10]--;
		}

		for (i = 0; i < n; i++)
			arr[i] = output[i];
	}

	private static void radixsort(int arr[], int n) {

		int m = getMax(arr, n);

		for (int exp = 1; m / exp > 0; exp *= 10)
			countSort(arr, n, exp);
	}

	public static void main(String[] args) {
		int array[] = { 170, 45, 75, 90, 802, 24, 2, 66 };
		int n = array.length;
		System.out.println("Before sorting the array elements : " + Arrays.toString(array));
		radixsort(array, n);
		System.out.println("After sorting the array elements : " + Arrays.toString(array));
	}
}
```
Output:
```
Before sorting the array elements : [170, 45, 75, 90, 802, 24, 2, 66]
After sorting the array elements : [2, 24, 45, 66, 75, 90, 170, 802]
```
**Time Complexity:** O(nd) ≈ O(n), if d is small.