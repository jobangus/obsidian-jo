1. Define the concept of an _iterator_ and explain how it works. Then, describe a scenario where and how iterators are helpful. Finally, explain what needs to be done to make an iterator class in Python.
    allows a user of a container ADT to travserse the container in a unified way. and without knowing the implementation of the ADT. 
    they are faster and more space efficient. 
    python:
    when the iter() function is inside the ADT that needs to be iterated. it would return an iterator object. 
    
1. Define the concept of an _iterable_ in Python and explain how it works. Then, provide examples of intrinsic Python iterable classes and describe how they are used. Finally, explain the difference between an iterable and an iterator in Python, and provide an example to illustrate the difference.
    
3. What are the key points one has to keep in mind when making a class _iterable_ (classes and methods to use)?
    for the iterable class, the iter method must be overridden and returns an associated iterator obkect. 
    the iterator object: iter method must return the next method. 
    next mehtod should return the next element and raise stopiteration once the whole iterable has been iterated
    init method does the beginning of iteration initialisaion, which creates a pointer to the first element in the iterable.
1. In Python, what do you need to do in order to augment your collection of elements with an iterator?
    
5. If implemented properly in Python, how should your iterator inform Python that there are no more elements in the collection to iterate through?
    
6. What is a generator in Python, and how is it different from an iterator?
    
7. How can you use the `**yield**` keyword to create a generator function in Python?
    
8. What are the advantages of using generators over lists or other iterable objects in Python?
    
9. How can you use the `**for**` loop to iterate over an iterator or generator in Python?
    
10. Consider the following Python generator function called `**mystery**` . What does this function do? Analyze the time complexity of its single run in terms of the input size `**n**`. How does the use of the `**yield**` keyword and the conditional statement affect the output of the function? Provide some examples of input values and their corresponding output values. Finally, explain some potential use cases for this generator function.
    

1. What is the complexity of a given operation on a given Linked ADT? _Examples: push/pop operation on a linked stack, append/serve operation on a linked queue, etc._
    
2. Give a summary of what Abstract Data Types are, and explain what their main advantages and disadvantages are. Exemplify your explanation.
    
3. Given a simple arithmetic expression provided to you by your instructor, show how a stack-based calculator computes its result. Show all the states of the stack until it computes the final result. The expression should be given in the postfix notation stored as a list.  
    _Example expression: [1, 2, +, 3, 4, +, -]._
    
4. Summarise the main advantages and disadvantages of linked ADTs vs their array-based counterparts.
    
5. What is the difference between a stack and a queue? Can you provide an example of a scenario where a stack would be more appropriate than a queue and vice versa?
    
6. How can you use a stack to check if a string of parentheses is balanced? Can you provide an example of a balanced and an unbalanced string?
    
7. What is the time complexity of the `push()`, `pop()`, `peek()`, and `__len__()` operations in a linked stack? How do they compare to the time complexity of the same operations in an array-based stack?
    
8. What does the function below do? And also, what is its complexity (best and worst case)? With respect to what should it be analysed?