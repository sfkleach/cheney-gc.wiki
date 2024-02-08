The abstract machine used in this presentation is far from complete but provides a base for explaining how an interpreter and store manager would interact. 

This machine has three parts.

1. An unlimited set of named registers, each of which holds a 64-bit word.
2. An unlimited stack of 64-bit words.
3. A large, contiguous array of 64-bit words called "the heap". The heap is where the machine stores instances of its only data type: vectors.

The 64-bits words are modelled very indirectly in our Python implementation. Instead of using actual 64-bit values, we instead use Python objects: Data, Pointer and Key. 

- Data objects in this program are simple integers. In a more elaborate system they would represent any non-pointer data such as the characters of a string.
- Pointers represent 64-bit pointers.
- Key objects in this program represent the run-time type of an object. In a practical system they might be either pointers or data. In our system they don't really play much of a role, so we don't care.

