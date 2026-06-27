1. What is an _abstract data type_ and how does it differ from data type? Give examples for abstract data type and also data type in Python.
    it has a set of values and a set of operations and the values have meaning to them. it does not explain how the operations are implented, whereas data type do explain how they are implemented. 
    adt: Set ADT
    data type: int
1. In your own words, what is the key idea behind abstract data types? Why are they used?
    users do not need to know how it is implemented in order for them to use it. This simplifies the work of a user as the user can just easily use the ADT through its operations without knowing how the operations were implemented. As long as they understand how each operation is suppose to work in theory. 
    
1. Is there a difference between capacity and length for an ADT implemented with an array?
    length might be referring to the amount of elements currently in the ADT, capacity determines the maximum amount of elements that the ADT can hold.
    
1. Briefly describe Stack ADT giving details about
    
    1. Main property of a Stack ADT
        each operation follows LIFO, where the user can only access the last element that was added
	    cannot access to other elements that were not the last one to be added. 
    1. Key operations of the Stack ADT
        Stack, push, pop, peek?
    3. Name a few applications where stacks are of use.
        When implementing a card based game, where the player draws cards from the top. 
        
1. What is the best-case and worst-case complexity of operations `push()` and `pop()` for a Stack ADT, if implemented with an array? No explanation no marks.
    O(1)
6. Briefly describe Set ADT, giving details about
    
    1. How one can implement the Set ADT
        an array to hold the elements of the set, items are added to the end of the array, though this order is irrelevant.
		an integer indicating the number of elements in the array.
        
    1. The main properties of the Set ADT
	    store items 
        order of the elements in a set is not important
	    every element in a set is unique
		sets can be merged, compared, subtracted
		
    1. The key operations on the Set ADT
        Union, intersection, add, remove ,difference, member, set
7. Briefly describe a bit-vector, giving details about
    
    1. How a bit-vector can represent a set of elements
	    a bit-vector is an integer represented in binary. if a particular bit in the bit-vector has a value of 1, we know that the bit's value is in the set. 
    1. What kind of elements can be represented this way
        integers.
    3. Explain how bitvector-based sets operate
        using bitwise operations 
    4. Give an example
        UNION is just bitwise OR on two sets.
8. What are the main advantages and disadvantages of an _array-based_ implementation of the Set ADT compared to a _bitvector-based_ implementation? State the advantages and disadvantages as separate sections for each.
    array based: allows different data-types, reporting set size is cheap
    every other operation is slow. 
    allows arbitrary sets with arbitrary values 
    bitvector: operations are cheap. 
    items are limited by the number of bits 
    slow access to size. 
    only allows integers
    
1. What is the best-case and worst-case complexity of the below operations for a Set ADT, if implemented with an _array_? Explain the reason for the best and worst case. No explanation no marks.
    
    - `add()`
        O(n*comp=), we must iterate through the entire set to see if the item already exists. if the item is present in the set, we must raise an error. If we iterated through and no error is raised, we can then add the item at the end of the array. 
    - `remove()`
        O(1), if the first item on the array is the item that we are going to removed, we may stop the operation
        O(n*comp=) if the last item on the array is the item that we are removing, then we must iterate through the entire array until the end, and only then will the = comparison be true, which would trigger the removal of the item. 
        
    - `__len__()`
        O(1), whenever we add, we increment self.length, whenever we remove, we decrement self.length. to get the length of the set, we just return self.length
    - `union()`
        O(n.m.comp=). we first create a set with length of n+m. then we add all element of n into the new set. then we check if n elements is in m, if it is, we add it to the end of the array of the new set which is O(1).
    - `intersection()`
        O(n.m.comp=)
	        
1. What is the best-case and worst-case complexity of the below operations for the Set ADT, if implemented with a _bit-vector_? Explain the reason for the best and worst case. No explanation no marks.
    
    - `add()`
        O(1), we shift the bit-vector to the right by the item's value -1. then we do bitwise AND operator. the shifted bit-vector will have our target item at position 0. this can be check with bitwise operator AND with 1. so if the value at position 0 is 1, it will return 1. 
    - `remove()`
        O(1), we get the corresponding bit by left shifting 1 by the target value -1. we then perform a XOR bitwise operator on the bit-vector. the target value is now at the position of the item to be checked. if that item is present, ie: that bit is 1, XOR would make the bit change to 0, thereby removing it. if the bit is 0, it will remain 0 after the XOR. 
    - `__len__()`
	        O(|elems|), ie the the largest elem on the set. we must check every bit has a value of one of not. 
    - `union()`
        O(1), perform bitwise OR operator between two bit-vector sets. for each bit, as long as one of the bit in either set is 1, it will return 1 for that particular bit, thereby keeping it will keep any bit as 1 as long as it is present in either of the two sets bit. 
    - `intersection()`
    - O(1), perform bitwise AND operator between two bit-vector sets. for each bit, both bits of the two the sets must be 1, which will result in 1 of that particular bit. if one of the bits is 0, it signifies that one of the sets dont have that item in the bit-vector, the resulting AND operator is 0, which means it removes that item that was only present in one of the sets. 