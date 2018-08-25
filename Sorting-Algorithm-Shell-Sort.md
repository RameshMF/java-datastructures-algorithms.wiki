Shell sort (also called diminishing increment sort) was invented by Donald Shell. This sorting algorithm is a generalization of insertion sort. Insertion sort works efficiently on input that is already almost sorted. Shell sort is also known as n-gap insertion sort. Instead of comparing only the adjacent pair, shell sort makes several passes and uses various gaps between adjacent elements (ending with the gap of 1 or classical insertion sort).

## Simple Implementation of ShellSort
```java
 /* function to sort arr using shellSort */
    int sort(int arr[])
    {
        int n = arr.length;
 
        // Start with a big gap, then reduce the gap
        for (int gap = n/2; gap > 0; gap /= 2)
        {
            // Do a gapped insertion sort for this gap size.
            // The first gap elements a[0..gap-1] are already
            // in gapped order keep adding one more element
            // until the entire array is gap sorted
            for (int i = gap; i < n; i += 1)
            {
                // add a[i] to the elements that have been gap
                // sorted save a[i] in temp and make a hole at
                // position i
                int temp = arr[i];
 
                // shift earlier gap-sorted elements up until
                // the correct location for a[i] is found
                int j;
                for (j = i; j >= gap && arr[j - gap] > temp; j -= gap)
                    arr[j] = arr[j - gap];
 
                // put temp (the original a[i]) in its correct
                // location
                arr[j] = temp;
            }
        }
        return 0;
    }
```
## Generic Implementation of ShellSort
We learn how to create a generic implementation of ShellSort Sort algorithm so that we can sorting Integer, String, Double etc. This program sorts according to the natural ordering of its elements. Wrapper classes and String internally implement the Comparable interface.

This program demonstrates sorting Integer and String array using ShellSort Sort Algorithm.
```java
/**
 * Generic implementation of Generic Shell Sort
 * @author Ramesh Fadatare
 *
 */
public class GenericShellSort {
	/**
	 * This method implements Generic Shell Sort.
	 * 
	 * @param array
	 *            The array to be sorted
	 */
	public <T extends Comparable<T>> T[] sort(T[] array) {
		int N = array.length;
		int h = 1;

		while (h < N / 3) {
			h = 3 * h + 1;
		}

		while (h >= 1) {
			for (int i = h; i < N; i++) {
				for (int j = i; j >= h && less(array[j], array[j - h]); j -= h) {
					swap(array, j, j - h);
				}
			}

			h /= 3;
		}

		return array;
	}

	static <T> boolean swap(T[] array, int idx, int idy) {
		T swap = array[idx];
		array[idx] = array[idy];
		array[idy] = swap;
		return true;
	}

	/**
	 * This method checks if first element is less then the other element
	 * 
	 * @param v
	 *            first element
	 * @param w
	 *            second element
	 * @return true if the first element is less then the second element
	 */
	static <T extends Comparable<T>> boolean less(T v, T w) {
		return v.compareTo(w) < 0;
	}

	public static void main(String[] args) {
		// For integer input
		Integer[] array = { 3, 4, 1, 32, 0, 1, 5, 12, 2, 5, 7, 8, 9, 2, 44, 111, 5 };

		GenericShellSort quickSort = new GenericShellSort();
		System.out.println("Before sorting the array elements : " + Arrays.toString(array));
		quickSort.sort(array);
		System.out.println("After sorting the array elements : " + Arrays.toString(array));

		String[] stringArray = { "c", "a", "e", "b", "d" };
		System.out.println("Before sorting the array elements : " + Arrays.toString(stringArray));
		quickSort.sort(stringArray);
		System.out.println("After sorting the array elements : " + Arrays.toString(stringArray));

	}
}
```
Output:

```
--------Sorting integer array using shell sort algorithm--------

Before sorting the array elements : [3, 4, 1, 32, 0, 1, 5, 12, 2, 5, 7, 8, 9, 2, 44, 111, 5]
After sorting the array elements : [0, 1, 1, 2, 2, 3, 4, 5, 5, 5, 7, 8, 9, 12, 32, 44, 111]

--------Sorting String array using shell sort algorithm--------

Before sorting the array elements : [c, a, e, b, d]
After sorting the array elements : [a, b, c, d, e]
```
## Performance
1. Worst case complexity depends on gap sequence. Best known: O(nlog2n)
1. Best case complexity: O(n)
1. Average case complexity depends on gap sequence
1. Worst case space complexity: O(n)