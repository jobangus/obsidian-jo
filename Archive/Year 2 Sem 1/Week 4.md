#cs/dsa/sort


**Problem 2**. Devise an algorithm that, given a box with n different locks and n corresponding keys, matches the keys and locks in average-case time complexity O(n logn). Each lock matches only one key, and each key matches only one lock. You can try a key in a lock to determine whether the key is larger than, smaller than or fits the lock. However, you cannot compare two keys or two locks directly.
1. Choose a random lock L and try matching the all N keys with it, putting the keys < L to the left and keys> L to the right. One key K matches. 
2. Do the same with K for all N-1 locks which results in two partitions.
3. we now have both two partitions of locks and keys such that left side < K and L and right side is> K and L
4. recursively do the first two steps with each partition
5. we will and up with the smallest sub problem which we can match the keys. 
6. Depth of recursive call is O(log n) and we match at each call at O(n) time
8. There is a 50% chance that the lock is between the 1/4 and 3/4th quartile based on its size. if it lies on the 1/4 quartile, On one iteration of N keys, we divide the keys into n/4 and 3n/4, and we will fine one key that does fit the lock. this key is the pivot. 
9. there is a 3/4 chance that the next key is in the 3n/4 list. If so, there is a 50% chance of the lock failling in the good range, hence it is 3/8 



Problem 3. Devise an algorithm that given a sequence of n unique integers and some integer 1 ≤ k ≤ n, finds the k closest numbers to the median of the sequence. Your algorithm should run in O(n) time. You may assume that Quickselect runs in Θ(n) time (achievable by using median of medians to find good pivots).

function closetomedian (A[1...n], k):
	set median = quickselect(A,n/2-1)
	
	
	