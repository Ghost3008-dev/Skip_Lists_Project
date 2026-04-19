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
