The abstract machine used in this presentation is far from complete but provides a base for explaining how an interpreter and store manager would interact. 

This machine has three parts.

1. An unlimited set of named registers, each of which holds a 64-bit word.
2. An unlimited stack of 64-bit words.
3. A large, contiguous array of 64-bit words called "the heap". The heap is where the machine stores instances of its only data type: vectors.

Words are either data values or pointer values and it is assumed that you can always tell the difference between the two. In this tutorial implementation we cheat by using a Python class (`Word`) to represent them. But in a practical implementation it might be by reserving a low-order bit.

Vectors are simply a sequence of words in the heap with the following format: _N_, _Word1_, _Word2_, ... _WordN_.

