1. Briefly describe the concept of recursion in Computer Science by
    
    - Providing a definition of recursion in your own words;
        -solves a large problem by breaking it down into multiple sub problems thats are of the same kind as the original and simpler to solve
        -each subproblem is solved usign the same algorithm until the subproblem are so simple that they can be solved without further reductions 
    
    - Providing an example and explaining how it works;
        factorial 
    - Explaining what is the base case and recursive case of the example given.
        basecase: n==0: return 1
        recursive step: return N * factorial n-1*
        
1. Contrast the operation of recursion and iteration in Computer Science. Analyze the advantages and disadvantages of using recursion over iteration in Computer Science. Provide an example and explain the reasoning behind your answers.
    Operation:
    they must have atleast one base case
    they make atleast one recursive call whose result is combined to form the final result
    the recursive calls converge to the base case, if it doesnt it will go on forever. no stopping point 
    
1. Can a recursive function be reimplemented by means of iteration? If yes, how? Give an example.
	U need to push the parameters that would have normally been passed to the recursive fucntion into a stack.
	push the converging argument into a stack, which simulates a recursive call, 
	when popping, its simulating the on the way back aspect. 
1. Can an iterative function be reimplemented by means of recursion? If yes, how? Give an example.
	    each iteration is replaced by recursive calls
	    the base case is the negated condition of the loop 
	    it often needs an auxillary function
1. Briefly describe the concept of _tail_ recursion by
    
    - Providing an example and explaining how it works;
        using an accumulator in the method, it accumulates the the result of each recursive call 
        at the end, when n= 0, we return the accumulator
    - Describing how tail recursion works and how it differs from regular recursion.
        
6. Define the concepts of recursion and iteration and explain how they differ in terms of their properties:
    
    - Provide at least one advantage and disadvantage of using recursion compared to iteration,
        pro:
        its more natural solution for implementing algorithms which are defined recursively. fibonacci.
        easier to be proven correct due to its mathematical foundation
	    less lines of code. easier to understand if you are mathematically-inclined
    - Provide examples to support your points.
		uses more memory in the runtime overhead. than iteration .
		
		every recursive call pushes another stack frame of variables onto the runtime stack
		runtime is slower in the case of tail recursion, though it depends on the quality of the compiler. 