# Skip List Implementation in C++

## Overview
This project implements a Skip List data structure in C++ with support for insertion, deletion, searching, and display operations.

A skip list is a probabilistic data structure that provides fast operations comparable to balanced trees while maintaining a simpler design.

## Features
- Insert elements into the skip list  
- Search for an element  
- Delete an element  
- Display all levels of the skip list  
- Track size of the list  
- Dynamic level generation using randomization  

## Working Principle
Each node contains multiple forward pointers corresponding to different levels. Higher levels allow skipping over elements to speed up operations.

Maximum level is computed as: MAX_LEVEL = ceil(log2(n))

## Data Structures

### Node
Stores the value and an array of forward pointers to nodes at different levels.

### SkipList
Maintains the current level, a header node, and the size of the list.

## Operations

### Insert  
Adds an element to the skip list using randomly generated levels.

### Search  
Traverses from the highest level down to locate an element.  
Average Time Complexity: O(log n)

### Delete  
Removes an element and updates pointers across all relevant levels.

### Display  
Prints elements level by level.

## Time Complexity

| Operation | Average Case | Worst Case |
|----------|-------------|------------|
| Insert   | O(log n)    | O(n)       |
| Search   | O(log n)    | O(n)       |
| Delete   | O(log n)    | O(n)       |

## How to Run

### Compile
g++ skiplist.cpp -o skiplist

### Execute
./skiplist

## Sample Menu

1. Insert Element  
2. Search Element  
3. Delete Element  
4. Display List  
5. Exit  

## Example Output

LEVEL 1: 10 -> 20 -> 30 -> NULL  
LEVEL 2: 10 -> 30 -> NULL  
LEVEL 3: 30 -> NULL  

## Limitations

- Uses rand() for randomness (not ideal)  
- Manual memory management (risk of memory leaks)  
- Header node points to itself instead of NULL  
- No duplicate handling beyond ignoring insertion  
- Supports only integer data  

## Improvements

- Use modern random generators (<random>)  
- Convert to template-based implementation  
- Add iterator support  
- Use smart pointers for safer memory handling  
- Improve display formatting  

## Use Cases

- Ordered data storage  
- Database indexing  
- Fast lookup systems  
- Alternative to balanced trees  
