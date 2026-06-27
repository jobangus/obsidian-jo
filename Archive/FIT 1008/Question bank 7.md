1. Briefly describe _Linear Probing_ in a Hash Table giving details about
    
    1. What is _Linear Probing?_
        it is a form of open addressing
        each array position only contains a single item 
    1. Why and when is it used?
	    to resolve collisions and conflicts. when two keys are hashed into the same position. 
    1. What is the basic idea behind linear probing and how is it implemented?
        it linearly searches the next empty space to add the new key or update a position if that position contains the same key. 
    4. How does it handle a collision?
        When 
    5. How does it handle a conflict?
        
2. Describe how one of the below operations work for a Hash Table which uses _Linear Probing_ to handle collisions and give examples. What is the best-case and worst-case complexity of the below operations. Explain the reason for the best and worst case. No explanation no marks.
    
    1. `search`
        O(1) when the hashed position contains the key we are looking for
        O(n) where n is the size of the table, 
    1. `add`
        
    3. `delete`
        
3. Contrast the use of Linear Probing and Separate Chaining in Hash tables. Provide at least 1 advantage and disadvantage for each.
    disadvantage:
    causes primary clustering where there are large blocks of occupied sapces in the table
    makes probing longer.
    Advantage:
    linear takes up less space since it only uses the array
    is less complex and simpler to implement
    
    
	
1. Distinguish between a _collision_ and a _conflict_ in hashing. How are they handled in a hash table implemented with the below collision handling techniques. Provide an example for each.
    
    1. Linear Probing
        
    2. Separate Chaining
        
5. Define the concept of a load factor in a hash table and explain how it is calculated. How does the load factor affects the performance of below collision handling techniques. Give an example of how adjusting the load factor can improve the performance for each.
    
    1. Linear Probing.
        if load factor is > 0.5. We can expect some amount of clustering. 
    2. Separate Chaining
        
6. Describe the problem of clustering in a hash table that uses the below collision handling techniques. Does it pertain to both Linear Probing and Separate Chaining collision resolution mechanisms? Explain how it can impact the performance of a hash table.
only linear probing cuz lin