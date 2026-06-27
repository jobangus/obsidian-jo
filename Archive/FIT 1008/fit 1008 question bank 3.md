## **Queue ADT (arrays based), List ADT (arrays based)**

1. Briefly describe Queue ADT giving details about
    
    1. Main property of a Queue ADT;
        operations work in FIFO, we are only accessing the first element in the array. 
        we cant access any other positions in the array. 
    1. Key operations of the Queue ADT;
        serve, append, queue, 
    3. Name a few applications where Queues are of use.
        for scheduling processes. like a printer. the first item in the queue should be the first item to be printed. 
2. ==Distinguish between a _linear queue_ and a _circular queue_, providing at least 2 points of difference? Which one is better? Why?==
    circular queue allows the self.rear to wrap around the queue whereas linear queue does not. this allows circular queue to append an item to the front if the end of the array has been reached. 
    circular queue allows the user to reuse the queue as items served can be appended due to rear moving to position at the front. 
	it removes the posibility of garbage values forming when we resize the queue. 
	
1. What is the best-case and worst-case complexity of the below operations for a _Circular Queue ADT_, if implemented with an _array_? Explain the reason for the best and worst case. No explanation no marks.
    
    - `append()`
        O(1), we know the position of the last position through self.rear. thus we access that position an assign an item to that position.
    - `serve()`
        O(1), we know the position of the first element through self.front, we can access that position and return the item in that position. 
    - `is_full()`
        O(1) we keep track of the number of item in the queue with by incrementing self.length by 1 every time we append. it is only full if the self.length == to the size of the array. 
4. Briefly describe _List ADT_ giving details about
    
    1. Main property of a List ADT_;_
        allows access to any position in the list. 
        unsorted. 
    1. Key operations of the List ADT_;_
        insert an item to a particular position
        find the index of an item
        delete an item based on the given index
        create a list, get/set an item to that given position
        append an item
    1. Name a few applications where Lists are of use.
        we could use a list to create a calendar. the positions correspond to a date. we could store activities that we are doing in that day. we may search for what we had planned on a particular date through index. or we may find out which day was a particular activity was supposed to happen. we could remove a scheduled activity, or free up a day by removing any activity that was already planned on that day. if we want to move up our scheduled activities in order to fit in a more important activity, we can insert that activity onto a particular date.
        we could create a to-do list. 
1. What is the best-case and worst-case complexity of the below operations for a _List ADT_, if implemented with an _array_? Explain the reason for the best and worst case. No explanation no marks.
    
6. - `insert()`
        O(1) if the index given is the last position on the array.
        O(n) if the element inserted at position 0, causing all other elements to shift to the right.
    - `index()`
        O(comp=), element is the first index
        O(n*comp=) element is the last index.
    - `delete_at_index()`
		O(1), index is the last position, after deleting, we do not to shift any of the elements
		O(n), index to delete is the first position, after deleting, we must shift all remaining elements to the left. 