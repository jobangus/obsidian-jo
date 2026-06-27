## **Sorted List ADT (array based), List ADT (linked nodes based)**

1. Briefly describe Sorted List ADT giving details about
    
    - Main property of a Sorted List ADT;
	    elements in the list are in a sorted order
	    
    - Key operations of the Sorted List ADT;
        add
        remove
        delete at index
        create a sorted list
        
    - When (in practice) can sorted lists be preferred to normal (unsorted) lists? When is it better to use unsorted lists?
        no, when order of the list is not important. 
        
1. What is the best-case and worst-case complexity of the below operations for a _Sorted_ _List ADT_, if implemented with an _array_? Assume that item search is done with either _linear search_ (or _binary search_). Explain the reason for the best and worst case. No explanation no marks.
    
    - `index()`
        O(comp=), item is at the middle of the list
        O(comp=*logn) item is at the first or last of the list. each iteration, we are checking half of the list. 
    - `add()`
        If item is last, we get O(log len(self)) + O(1) which gives O(log len(self)) – 
        If item is in the middle, we get O(1) + O(len(self)), which gives O(len(self)) – 
        If item is first, we get O(log len(self)) + O(len(self)), which gives O(len(self)) –
         So the best case is when the item is last, and the worst when is first
1. For a sorted list of elements, what is the difference between linear search and binary search applied to the list? Give the best-case and worst-case complexity of both.
    
4. State three advantages and disadvantages of _Linked Nodes_ data structures?
    advantage:
    dynamic size
    inserting, delete at index, remove,  is probably faster cuz no shuffling
    takes less space if it has less than half then capacity of an otherwise array-based list. (relatively empty)
    disadvantage:
    no constant index access time
    takes more relative space if it has more than half the elements of the total capacity of an otherwise array-based list. (relatively full)
1. What is the best-case and worst-case complexity of the below operations for a _List ADT_, if implemented with an _linked nodes_? Explain the reason for the best and worst case. No explanation no marks.
    
    - `insert()`
	    O(1) if we want to insert a node as the head of the linked list.
        O(n) 
    - `index()`
        O(comp=) if first item
        O(n*comp=) if last item 
    - `delete_at_index()`
        depends on get node, O(1)
    - `__get_node_at_index()`
    - O(1) if the node is the head. and index is 0
    - O(n) if the node is the last element in the linked list 
    - 