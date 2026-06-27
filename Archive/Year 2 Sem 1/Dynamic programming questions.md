#cs/dsa/dp

Problem 4. Consider a sequence a1 ,a2 ,...,an of length n. A subsequence of a sequence a is any sequence that can be obtained by deleting any of the elements of a. Devise a dynamic programming algorithm that finds the length of a longest increasing subsequence of a. That is, a longest possible subsequence that consists of elements in strictly increasing order. Your algorithm should run in O(n 2 ) time. For example, given the sequence {0, 8, 4, 12,2, 10,6, 14, 1,9, 5, 13, 3,11, 7,15}, the longest increasing subsequence is {0, 2, 6, 9, 11, 15} of length 6 (shown in bold in the original sequence).


dp(seq[1..n]):
	memo[1...n] = inf
	memo[1] = 0
	for i in 2 to n:
		if seq[i] > memo[i-1][-1] (last character of the string)
			subseqlen = len(memo[i-1]) - 1
			ans = seq[i]
			for j in i to lastAdded in reverse:
				if seq[j] > memo(i-1)(subseqlen):
					ans = seq[j] + ans
					subseqlen -= 1
				else:
					break
				memo[i] = memo(i-1)(0:subseqlen) + ans 
				lastadded = i
		else:
			if seq[i] > memo(i-1)(-2):
				memo[i] = memo[i-1)(0:-2) + seq[i]
				
			 