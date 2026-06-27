1. Define the concept of recursion in computer science and explain how it is used in sorting algorithms. Give details about
    
    1. The basic idea behind recursive sorting algorithms
        we split the array in half. with each split, are continously spliting it in half until theres one element in the array
        then, we can merge the two splitted sections into one array. that array will then be used to merge the previously splitted part
        it will than go back upwards 
        splits the original problem into smaller subproblems .solve each subproblems independently
        combines theiir solution into one final solution
    1. How they divide the original problem?
        split the array into half and recursively call for each half of the array.
    3. How they combine the results.
        when it has reached the base case, when the array size is 1, merge the two arrays into one by 
    4. Give an example of a recursive sorting algorithm and explain how it works.
        mergesort, 
2. Briefly describe QuickSort algorithm giving details about
    
    1. How does it sort a given array?
        A pivot must be chosen. it ideally should be the median element of the array. the array will be split into two arrays, one less than the pivot and one more than the pivot. 
    2. What is the best and worst case the time complexity of QuickSort and explain why? No explanation no marks.
        O(n2) when the pivot chosen is always the min/max 
        O(nlogn) when the pivot chosen is always the median
    1. Does the choice of the pivot matter in a QuickSort algorithm why/why not?
        
3. Briefly describe MergeSort algorithm giving details about
    
    1. How it sorts a given array?
        it recursively splits the array in half until u are left with the base case of an array having 1 element. now it can be combined with two arrays of 
    2. What is the best and worst case the time complexity of MergeSort and explain why? No explanation no marks.
        O(nlogn * comp=) the algorithm must always split a given array into the most minimal size. 
        
    1. In which scenario would MergeSort be a good choice of sorting algorithm and explain why.
        When the size of the array to be sorted is very large. the depth of the recursive calls is log n. 
4. Describe the stable and unstable versions of QuickSort and MergeSort. What are the differences between them? Compare the stability of QuickSort and MergeSort and discuss which one would be a better choice in a scenario where stability is important.
unstable quicksort swapping is very chaotic, so it is likely that one element with same element as another will come out of order.
stable mergesort as long as we prioritise appending the left side of the array then the right side. 
not incremental, it has no early exit conditions, so it will continually split the array into halves. 
