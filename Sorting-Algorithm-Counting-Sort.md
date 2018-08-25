Counting sort is an algorithm for sorting a collection of objects according to keys that are small integers; that is, it is an integer sorting algorithm. It operates by counting the number of objects that have each distinct key value, and using arithmetic on those counts to determine the positions of each key value in the output sequence.

Counting sort is not a comparison sort algorithm and gives O(n) complexity for sorting. To achieve O(n) complexity, counting sort assumes that each of the elements is an integer in the range 1 to K, for some integer K. When K = O(n), the counting sort runs in O(n) time.

## Implementation
Let's write a program to sort characters using Counting Sort algorithm.
```java
import java.util.Arrays;

public class CountingSortChar {
	void sort(char arr[]) {
		int n = arr.length;

		// The output character array that will have sorted arr
		char output[] = new char[n];

		// characters and initialize count array as 0
		int count[] = new int[256];
		for (int i = 0; i < 256; ++i)
			count[i] = 0;

		// store count of each character
		for (int i = 0; i < n; ++i)
			++count[arr[i]];

		// Change count[i] so that count[i] now contains actual
		// position of this character in output array
		for (int i = 1; i <= 255; ++i)
			count[i] += count[i - 1];

		// Build the output character array
		for (int i = 0; i < n; ++i) {
			output[count[arr[i]] - 1] = arr[i];
			--count[arr[i]];
		}

		// Copy the output array to arr, so that arr now
		// contains sorted characters
		for (int i = 0; i < n; ++i)
			arr[i] = output[i];
	}

	// Driver method
	public static void main(String args[]) {
		CountingSortChar ob = new CountingSortChar();
		char arr[] = { 'j', 'a', 'v', 'a', 'g', 'u', 'i', 'd', 'e'};

		ob.sort(arr);

		System.out.print("Sorted character array is : " + Arrays.toString(arr));
		
	}
}
```
Output:
```
Sorted character array is : [a, a, d, e, g, i, j, u, v]
```
Let's write same program with different logic.
```java
import java.util.Arrays;

/**
 * Counting sort is an algorithm for sorting a collection of objects according
 * to keys that are small integers; that is, it is an integer sorting algorithm.
 * It operates by counting the number of objects that have each distinct key
 * value, and using arithmetic on those counts to determine the positions of
 * each key value in the output sequence. 
 * <p>
 * Family: Counting.<br>
 * Space: An Array of length r.<br> 
 * Stable: True.<br>
 * <p>
 * Average case = O(n+r)<br>
 * Worst case = O(n+r)<br>
 * Best case = O(n+r)<br>
 * <p> 
 * NOTE: r is the range of numbers (0 to r) to be sorted.
 * <p>
 * @see <a href="https://en.wikipedia.org/wiki/Counting_sort">Counting Sort (Wikipedia)</a>
 * <br>
 */

public class CountingSort {
	private CountingSort() {
	}

	public static Integer[] countingSort(Integer[] unsorted) {
		int maxValue = findMax(unsorted);
		int[] counts = new int[maxValue + 1];
		updateCounts(unsorted, counts);
		populateCounts(unsorted, counts);
		return unsorted;
	}

	private static int findMax(Integer[] unsorted) {
		int max = Integer.MIN_VALUE;
		for (int i : unsorted) {
			if (i > max)
				max = i;
		}
		return max;
	}

	private static void updateCounts(Integer[] unsorted, int[] counts) {
		for (int e : unsorted)
			counts[e]++;
	}

	private static void populateCounts(Integer[] unsorted, int[] counts) {
		int index = 0;
		for (int i = 0; i < counts.length; i++) {
			int e = counts[i];
			while (e > 0) {
				unsorted[index++] = i;
				e--;
			}
		}
	}

	@SuppressWarnings("static-access")
	public static void main(String[] args) {
		Integer arr[] = { 20, 10, 5, 6, 2, 3, 4 };

		CountingSort countingSort = new CountingSort();
		System.out.println("Before Sorting an array : " + Arrays.toString(arr));
		countingSort.countingSort(arr);
		System.out.println("After Sorting an array : " + Arrays.toString(arr));
	}
}
```
Output:
```
Before Sorting an array : [20, 10, 5, 6, 2, 3, 4]
After Sorting an array : [2, 3, 4, 5, 6, 10, 20]
```
## Points to know about Counting sort
1. Counting sort is efficient if the range of input data is not significantly greater than the number of objects to be sorted. Consider the situation where the input sequence is between range 1 to 10K and the data is 10, 5, 10K, 5K.
2. It is not a comparison based sorting. It running time complexity is O(n) with space proportional to the range of data.
3. It is often used as a sub-routine to another sorting algorithm like radix sort.
4. Counting sort uses a partial hashing to count the occurrence of the data object in O(1).
5. Counting sort can be extended to work for negative inputs also.

**Time Complexity:** O(n+k) where n is the number of elements in the input array and k is the range of input.

**Auxiliary Space:** O(n+k)

## Limitation of Counting Sort
* It is effective when range is not greater than number of object.
* It is not comparison based complexity.
* It is also used as sub-algorithm for different algorithm.
* It uses partial hashing technique to count the occurrence.
* It is also used for negative inputs.