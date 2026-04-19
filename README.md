Skip List Implementation in C++
Overview

This project implements a Skip List data structure in C++ with support for dynamic operations such as insertion, deletion, searching, and display.

A skip list is a probabilistic data structure that allows fast search, insertion, and deletion operations—comparable to balanced trees—with a simpler implementation.

Features
Insert elements into the skip list
Search for an element
Delete an element
Display all levels of the skip list
Track current size of the list
Dynamic level generation using randomization
How It Works
Each node maintains multiple forward pointers corresponding to different levels.
Higher levels act as “express lanes” to skip over elements.
Levels are assigned randomly using a probability of 0.5.

Maximum level is calculated as:

MAX_LEVEL=⌈log
2
	​

(n)⌉

where n is the maximum number of elements.

Data Structures Used
Node
struct Node {
    int data;
    Node** next;
};
SkipList
struct SkipList {
    int level;
    Node* header;
    int size;
};
Operations
1. Insert
Inserts an element at appropriate levels.
Uses random level generation.
2. Search
Traverses from top level to bottom.
Time complexity: O(log n) (average)
3. Delete
Removes element and updates pointers across levels.
Adjusts levels if necessary.
4. Display
Prints elements level by level.
Time Complexity
Operation	Average Case	Worst Case
Insert	O(log n)	O(n)
Search	O(log n)	O(n)
Delete	O(log n)	O(n)
How to Run
Compile
g++ skiplist.cpp -o skiplist
Execute
./skiplist
Sample Menu
1. Insert Element
2. Search Element
3. Delete Element
4. Display List
5. Exit
Example Output
LEVEL 1: 10->20->30->NULL
LEVEL 2: 10->30->NULL
LEVEL 3: 30->NULL
Limitations / Issues (Important)

Don’t ignore this part—this is where most people lose credibility:

Uses rand() → not ideal for real-world randomness
Memory is manually managed → risk of leaks if extended carelessly
Header node points to itself instead of NULL (works, but non-standard)
No duplicate handling beyond ignoring insert
No template/generic support (only int)
Possible Improvements
Replace rand() with a better RNG (<random>)
Convert to a template-based generic implementation
Add iterator support
Improve memory safety using smart pointers
Optimize display (currently prints all levels blindly)
Use Cases
Ordered data storage
Database indexing
Fast lookup systems
Alternative to balanced BSTs
