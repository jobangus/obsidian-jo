#cs/dsa 
**Problem 1**. Describe a simple modification that can be made to any comparison-based sorting algorithm to make it stable. How much space and time overhead does this modification incur?

1. create a new array that holds the original positions in the original array.
2. when checking for conditions to swap, if two elements are the same, check what was their original positions, if first elements position is bigger than second element's position, swap them, no otherwise.
3. this would incur a space complexity of O(n)

**Problem 2**. A subroutine used by Mergesort is the merge routine, which takes two sorted lists and produces from them a single sorted list consisting of the elements from both original lists. In this problem, we want to design and analyse some algorithms for merging many lists, specifically k ≥ 2 lists. 
(a) Design an algorithm for merging k sorted lists of total size n that runs in O(nk) time 
1. Start with the first list and merge with the next list. 
2. The newly merged list will be merged with the next list and so on. 
3. There are k lists and we perform the merge k-1 times 
4. During the merge, the two list will have at most n elements combined, which is during the last iteration, and it check every the two elements in each list n times since n elements have to be checked and added to the new merged list. 

(b) Design a better algorithm for merging k sorted lists of total size n that runs in O(n log(k)) 
1. 
(c) Is it possible to write a comparison-based algorithm thatmerges k sorted lists that is faster than O(n log(k))?

Problem 3. Consider an application of radix sort to sorting a sequence of nonempty strings of lowercase letters a to z . Each character of the strings is interpreted as a digit, hence we can understand this as radix sort operating in base-26. Radix sort is traditionally applied to a sequence of equal length elements, but we can modify it to work on variable length strings by simply padding the shorter strings with empty characters at the end. 

Radix sort - What I remember is that it sorts by the position of the numbers either from the start or end. so lets say:
101
102
203
304

(a) What is the time complexity of this algorithm? In what situation is this algorithm very inefficient? 
O(k(n+b)) -> O(w/logb (n + b)) -> O(wn) where w is the number of bits needed to represent an integer. In this case, a character a-z. so it becomes very inefficient when the largest string has w that grows alot. It is particularly bad when you consider a situation where there is one extremely long string and most other strings are relatively equal length. 

(b) Describe how the algorithm can be improved to overcome the problem mentioned in (a). The improved algorithm should have worst-case time complexity O(N ), where N is the sum of all of the string lengths, i.e. it should be optimal.

First sort the strings by their length using counting sort. This can be achieved in O(n+k) time where k is the longest string. Now we can start doing radix sort. We should keep track of a list of valid strings and the number of digits we are trying to sort at a time. s(1-n) is the valid indices we can sort and initially we would have a pointer that would move and check whether the current string has a permitted length to be sorted. We would want to only sort the ones with only one digit, then two, and so on, because the strings with length 1 only have to be sorted with each other, length 2 strings would obviously be bigger than length 1 string so we want to prevent them from swapping. At first iteration the string length permitted to be sorted is one.  s(1-n) would have a start pointer denoting which the start of string that still needs to be considered to be sorted and an end pointer that tells us we are out of the permitted string length and cannot consider strings past that to be sorted. So the radix sort will only consider all strings of length 1, and then 2, and then 3 and so on at each iteration. it would do this iteration of at most k times. and the sum of all strings processed in k iteration is exactly n strings. 

Problem 4. Write an in-place algorithm that takes a sequence of n integers and removes all duplicate elements from it. The relative order of the remaining elements is not important. Your algorithm should run in O(n log(n)) time and use O(1) auxiliary space (i.e. it must be in-place).

First sort it using merge sort. Now if there are duplicates, the duplicates are all lined up with each other. loop through all n integers, we set our current number as the first element. then for the next elements, if the elem is the same as our current number, we delete that number from the list. When we encounter a new number, all duplicates of the previous number should have been removed and we can now set the current number to look for as the new number. Continue until the end. 
