Implementing battle. 

only serve them when they faint i think
peek to get the m

While  one team is not empty  :
	1. While pokemons are fighting
		1. either
			1.  faster mon do damage 
			2.  second mon take damage
			3. if second mon alive, do damage to first mon
		2. or 
			1. both take damage
			2. subtract hp from both
		3. remove fainted pokemon from team
		4. level up and check evolution
	2. update the pokemons in the field.


3/21 todo
change set mode implementation to be using stack. change rules for the str and getitem
finish set mode. 

4/15 class test revision

10, 9, 8, 7,6,5,4,3,2,1
9,8,7,6,5,4,3,2,1,10
## A1.2 - Theoretical Test - Question Bank [Part I of IV]

# **Sorting**

1. Briefly describe Bubble sort giving details about.
    
    1. The main idea of Bubble Sort.
		we remember the position of i and i+1 in an array. we compare the values of the item stored in those two position and swap the items such that the first item is smaller than the second item. we then increment i by 1 and repeat the comparison and swapping until the end of the list. After iterating through the list, it is guaranteed that the last item is in the correct position, ie: the biggest value in the list is now at the end of the list. We must repeat n times the comparison and swapping at the start of the list again.
        
    2. What is the largest number of swaps performed by Bubble Sort per item in the list?
	    (n-1)xn . n-1 because we the last comparison and swapping occurs at position n-1 and n. position n would not be compared with anything since its the last item in the list. and this number of swaps occurs when the list is sorted in the reversed order, ie: it is descending. 
        
    3. What is the best case and worst case complexity?
	    both are O(n^2) because it must make comparison and swapping n-1 times in an iteration and it must iterate this process n times.  
        
    4. Explain why the best and worst case are as stated. No explanation no marks.
        
2. What is the result of applying one iteration (list traversal) of Bubble Sort if one wants to sort the list in increasing order and starts from the left?
    
    1. _Example: [5, 20, -5, 10, 3]_
        [5,-5,10,3,20]
    2. _Example: [-5, -20, -5, -10, 3]_
	    [-20,-5,-5,-10,3]
        
3. When does Bubble Sort stop? Describe at least one way to improve Bubble Sort.
    In an iteration, if we find out that no swaps occur, we know that the list is in its sorted form, hence we can stop. This improves its complexity, as if the first iteration is already in its sorted form, the algorithm is done in O(n) time.
4. What does it mean for a sorting algorithm to be incremental? Is BubbleSort incremental? Why and when?
    When we add a new item into the list, it should take little time to resort the list. It is if we add it to the start. because after one iteration, the newly added item is moved to its correct position. it will be constantly swapping with each step of the iteration until it meets an element that is bigger than it, then it would stop swapping. 
5. What does it mean for a sorting algorithm to be stable? Why? Is Bubble Sort stable?
    if two elements in the list are equal, when sorted, their relative order is also maintained. if the number x1 is in position 3 and x2 is in position 4, when sorted, x1 will appear first on the list before x2.  Yes, because of the comparison operator being > and not >=, this means that two equivalent elements will never swap. 
6. Briefly describe Selection sort giving details about.
    
    1. The main idea of Selection Sort.
        with each iteration, we must find the smallest number in the list, which requires looping through most of the list, and then placing that number at the first position. We now dont need to include the first element when checking for the smallest number in the list, we then repeat finding the smallest number of the remaining list and placing it at the second position, third position, and so on. 
    2. Explain what one iteration does.
        we remember position 0. we then have to find the smallest item on the list. To do this, we initialise the first element as the smallest num. we then compare the first element with the second element, if the second element is smaller than the first, we set the second as the current smallest. hence, we compare the current smallest with the n elements on the list, making sure to set the new smallest with every comparison. after doing this, we have obtained the smallest number and its position. now just swap the first element and the smallest element. 
    3. What is the best case and worst case complexity?
        it is both O(n2) as the algorithm has no way of knowing if the list is in its sorted form at the first iteration. It thus have to perform the algorithm completely with every single type of list. find the smallest is O(n) and this must be performed O(n) times for each new position.
    1. Explain why the best and worst case are as stated. No explanation no marks.
        
7. What is the result of applying one iteration of SelectionSort if one wants to sort the list in increasing order and starts from the left?
    
    1. _Example: [5, 20, -5, 10, 3]_
        [-5,20,5,10,3]
    2. _Example: [6, 5, 4, 3, 2, 1]_
        [1,5,4,3,2,6]
8. What does it mean for a sorting algorithm to be stable? Why? Is Selection Sort stable?
    no it is not. if two number of equal value are somewhere in the list, and there is a smaller number behind them, the first equal number, will be swapped with the smaller number. now the order is such that first equal number is place behind the second equal number. relative order is not maintained.
9. What does it mean for a sorting algorithm to be stable? Why? Is Selection Sort incremental?
    nah, if we append a new item at the end. it has to perform the entire algorithm again. if we know that the new item is supposed to be in the middle, it will swap with the middle item, and now the middle item is at the end of the list when it should be right beside the new item. 
    we would also need to iterate through first half of the middle before being able to add the new item. 
1. Briefly describe Insertion sort giving details about.
    
    1. The main idea of Insertion Sort.
        we split the list into two parts which is the sorted and unsorted parts. we first place the first element into the sorted parts, and now perform a comparison of the second element. if the second element is bigger than the last element of the sorted list, we shuffle the last element to the right, and continue checking if the second element is bigger than the next last element and shuffle if needed. once we reach an element that is bigger than the second element, we add it next to it. 
		extend the sorted list, by taking any element from unsorted and inserting it while maintaining the order. 
		sorted list is initially one element
    1. Explain what one iteration does.
	    store the first unsorted element, shift all sorted elements bigger than the stored element to the right by one position. place the newly free space the stored element. 
    1. What is the best case and worst case complexity?
    
        O(n) if the list has already been sorted.
		O(n2) when it is reversed, each newly selected item has to be inserted at position 0 and hence the inner loop must shuffle all the sorted elements to the right. 
        
    1. Explain why the best and worst case are as stated. No explanation no marks.
        
11. What is the result of applying one iteration of Insertion Sort if one wants to sort the list in increasing order and starts from the left?
    
    1. _Example: [5, 20, -5, 10, 3]_
        [5,-20,-5,10,3]
    2. _Example: [-7,-1,-4,4,5,6]_
        [-1,-7,-4,4,5,6]
12. What does it mean for a sorting algorithm to be stable? Why? Is Insertion Sort incremental? Why and when?
    when it is appended to the end of the list and we maintain that the mark is set at the second last element(after adding). we then just have to shift the sorted elements however much to the right and insert the new element into the newly freed space. 
13. What does it mean for a sorting algorithm to be stable? Why? Is InsertionSort stable?
    

# **Algorithms and Complexity**

1. What is expected of an algorithm in general? Following the definitions given in class, can it happen that two algorithms solving the same problem produce non-equivalent outputs? Why?
    To perform a finite set of steps that creates a certain output. 
    well specified but subjective, 
    and it is correct that is it stops at any problem instances and it has a defined input-output relationship. 
    no because the both algorithms are defined by the problems input-output relationship, hence the output must be equivalent.
1. With respect to the definitions given in class, can it happen that an algorithm does not stop for some of the problem instances? Why?
    no because an algorithm has a finite set of instructions
    
1. What is normally meant to be an input size if the algorithm’s input is an integer, collection of elements or a graph/tree? What do we count when calculating the time complexity of an algorithm?
	the complexity of the the algorithm is measured as a function of input size. 
    integer: length of binary representation
    collection: number of elements
	tree: number of nodes
1. Should algorithmic time complexity be measured with respect to something specific? If yes, what? What does it mean mathematically that �(�)=�(�(�))f(n)=O(g(n)), in your own words?
    
5. Which function grows faster: �(�)f(n) or �(�)g(n)? Why?
    
6. 1. Example: �(�)=�f(n)=n​ and �(�)=log⁡�g(n)=logn
        
    2. Example: �(�)=�⋅log⁡�f(n)=n⋅logn and �(�)=�2g(n)=n2
        
    3. Example: �(�)=2�f(n)=2n and �(�)=�2g(n)=n2
        
7. Is it true that �(�)=�(�(�))f(n)=O(g(n))? Why?
    
8. 1. Example: �(�)=16�⋅log⁡�+1000�2f(n)=16n⋅logn+1000n2 and �(�)=�⋅log⁡�g(n)=n⋅logn
        
    2. Example: �(�)=20⋅2�+3�f(n)=20⋅2n+3n and �(�)=2�+5g(n)=2n+5
        
9. Assume that given a collection of �n elements, our function iterates �n times and does a constant number of other elementary operations. What is its complexity? Why?
    
10. Assume that given a collection of �n elements, our function iterates 50 times and does a constant number of other elementary operations. What is its complexity? Why?
    
11. Assume that given a collection of �n elements, our function iterates �2n2 times and does a constant number of other elementary operations. What is its complexity? Why?
    
12. Assume that given a number �n, our function iterates �n times. What is its complexity with respect to the input size assuming all the other operations are constant-time? Why?
    
13. Assume that given a number �n, our function iterates �2n2 times. What is its complexity with respect to the input size assuming all the other operations are constant-time? Why?
    
14. How is the constant-time complexity denoted?
    
15. If �1(�)=�(…)f1​(n)=O(…) and �2(�)=�(…)f2​(n)=O(…) then what should be �1(�)+�2(�)f1​(n)+f2​(n)?
    
16. 1. Example: �1(�)=�(�2)f1​(n)=O(n2) and �2(�)=�(�⋅log⁡�)f2​(n)=O(n⋅logn)
        
17. If �1(�)=�(…)f1​(n)=O(…) and �2(�)=�(…)f2​(n)=O(…) then what should be �1(�)⋅�2(�)f1​(n)⋅f2​(n) ?
    
18. 1. Example: �1(�)=�(�2)f1​(n)=O(n2) and �2(�)=�(�⋅log⁡�)f2​(n)=O(n⋅logn)
        
19. What is the difference between worst-case and best-case complexity? Explain in your own words.
    
20. What is the worst-case complexity of a given function? With respect to what should it be analysed?

Insertion Sort is often preferred in the cases where _partially ordered_ data is considered. This is because little needs to be done for the items already sitting in their correct positions: The algorithm avoids making many comparison and swapping/shuffling operations. On the other hand, when memory access is slow and there is a lot of shuffling to perform, which is the case for _poorly sorted_ data, one may want to opt for Selection Sort. _Can you figure out why?_


