---
tags:
  - cs/dsa/linked-lists
  - cs/dsa/swapping
source: https://leetcode.com/problems/lru-cache/
date: 2026-01-08T15:06:00
updated:
aliases:
contexts: Career
status: Done
---

### Premise
Design a data structure such that we can put key-value elements into it,update them, and get a specified element through key. Each get and put operations creates a history of least frequently used elements. (could very well be MRU as well). When the array gets full, you need to remove the LRU. 

### Solution
key design needed is removing and element and adding an element to the front. The design uses a head and tail nodes for our linked list for easy access to the front and back nodes. Front -> MRU, back -> LRU. 

add_to_front() : place new node at the front of head. Reconnect nodes between head and its previous next node. 
remove(): remove the node and connect the nodes between it. 

### Key points
- Swapping might get confusing
- Understand that helper functions are important for the design. 
- a head and tail node could be important for any back and front operations in arrays 
