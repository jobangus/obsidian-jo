1. Briefly describe Dictionary ADT giving details about
    
    1. Main property of a Dictionary ADT
        no order
        elements are uniquely identified by their key due to hash function
        implemented via hash table 
        the hash table implemented via array data structure for constant time access to a position. 
    1. Key operations of the Dictionary ADT
        search
        add
        delete
        update
    1. Name a few applications where dictionaries are of use.
        database
2. Briefly describe a _Hash Function_ by elaborating on the below points
    
    1. What is its purpose?
        it maps data or arbitrary size to a fixed size of value. in the context ofa  hash table, it maps a unique key to an array position in the table. 
    2. Properties of a Hash Function
        it is fast as it wont have too many arithmetic operations 
        minimal collisions
        depends on the type of the key
        returns a value within array range
	    good hash functions approximate random functions so that on average the collission chance is 1/tablesize
    1. How to define a Hash Function
        
    4. Give an example of a Hash Function.
        
3. Give an example of a good/bad hash function targeting string-typed keys. Explain what it is good/bad.
    
4. What is a collision? How can it be resolved? Name 2 collision handling techniques studied in the unit. Provide one line describing them.
    more collisions, the further u stray from the promise of O(1) retrieval/addiion
    example of bad hash function. 
    Linear probe, separate chaining
1. Briefly describe _Separate Chaining_ giving details about
    
    1. What is _Separate Chaining_
        each position in the dictionary contains an array to store items. 
    2. Why is it used?
        to resolve collisions in the dictionary. when two keys are hashed to the same position, they are both stored in a list at that position .
    3. How is it implemented?
        each position in the dictionary contains a linked list 
    4. What data structures can be used to implement separate chaining?
        linked list. array. 
6. Describe how each of the below operations work for a Hash Table which uses separate chaining to handle collisions and give examples. What is the best-case and worst-case complexity of one of the below operations? Explain the reason for the best and worst case. No explanation no marks.
    
    - `search`
        O(1) 
        
    - `add`
        O(n)
	    O(1)
    - `delete`
	    O(1)
	    O(n)