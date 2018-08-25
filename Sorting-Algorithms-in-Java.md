## What is the Sorting?
Sorting is an algorithm that arranges the elements of a list in a certain order [either ascending or descending].

The most common uses of sorted sequences are:
* making lookup or search efficiently.
* making merging of sequences efficient.
* enable processing of data in a defined order.

## Classification of Sorting Algorithms
Sorting algorithms are generally categorized based on the following parameters.
### By Number of Comparisons
In this method, sorting algorithms are classified based on the number of comparisons. For comparison based sorting algorithms, best case behavior is O(nlogn) and worst case behavior is O(n2). Comparison-based sorting algorithms evaluate the elements of the list by key comparison operation and need at least O(nlogn) comparisons for most inputs.

### By Number of Swaps
In this method, sorting algorithms are categorized by the number of swaps (also called inversions).
### By Memory Usage
Some sorting algorithms are “in place” and they need O(1) or O(logn) memory to create auxiliary locations for sorting the data temporarily.

### By Recursion
Sorting algorithms are either recursive [quick sort] or non-recursive [selection sort, and insertion sort], and there are some algorithms which use both (merge sort).

### By Stability
Sorting algorithm is stable if for all indices i and j such that the key A[i] equals key A[j], if record R[i] precedes record R[j] in the original file, record R[i] precedes record R[j] in the sorted list. Few sorting algorithms maintain the relative order of elements with equal keys (equivalent elements retain their relative positions even after sorting).

### By Adaptability
With a few sorting algorithms, the complexity changes based on pre-sortedness [quick sort]: presortedness of the input affects the running time. Algorithms that take this into account are known to be adaptive.

### Other Classifications
Another method of classifying sorting algorithms is:
* Internal Sort
* External Sort

## Common sorting algorithms
* Bubble/Shell sort : Exchange two adjacent elements if they are out of order. Repeat until array is sorted.
* Insertion sort : Scan successive elements for an out-of-order item, then insert the item in the proper place.
* Selection sort : Find the smallest element in the array, and put it in the proper place. Swap it with the value in the first position. Repeat until array is sorted.
* Quick sort : Partition the array into two segments. In the first segment, all elements are less than or equal to the pivot value. In the second segment, all elements are greater than or equal to the pivot value. Finally, sort the two segments recursively.
* Merge sort : Divide the list of elements in two parts, sort the two parts individually and then merge it.

