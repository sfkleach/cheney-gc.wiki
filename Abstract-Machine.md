The abstract machine used in this presentation is far from complete but provides a base for explaining how an interpreter and store manager would interact.

# Components of the Abstract Machine

This machine has three parts.

1. An unlimited set of named registers, each of which holds a 64-bit word.
2. An unlimited stack of 64-bit words.
3. A large, contiguous array of 64-bit words called "the heap". The heap is where the machine stores instances of its only data type: vectors.

Words are either data values or pointer values and it is assumed that you can always tell the difference between the two. In this tutorial implementation we cheat by using a Python class (`Word`) to represent them. But in a practical implementation it might be by reserving a low-order bit.

Vectors are simply a sequence of words in the heap with the following format: _N_, _Word1_, _Word2_, ... _WordN_. Pointers are always, with no exception, pointers to the start of a vector. In our tutorial implementation, which is in Python, we cheat because Python does not have true pointers; hence we use pair of objects - a reference to a heap-object and an offset within that heap.

# Instructions

The instruction set is represented by direct method calls on the machine. Each instruction is named in SCREAMING_SNAKE_CASE. 

 - `machine.LOAD_DATA(target_register: str, value: int)` - loads integer data into a named target register. Equivalent to `target = <value>`.
 - `machine.PUSH(source_register: str)` - pushes a register onto the stack. Equivalent to `push(source)`.
 - `machine.PUSH_DATA(value: int)` - pushes integer data onto the stack. Equivalent to `push(<value>)`.
 - `machine.POP(target_register: str)` - pops the top of stack into a named target register. Equivalent to `target = pop()`.1
 - `machine.STACK_LENGTH(target_register: str)` - puts the current stack length into the named target register, Equivalent to `target = stacklength()`
 - `machine.STACK_DELTA(register: str)` - calcul,ates the difference between the stack length and the value saved in the named register and puts the result back into the named register i.e. the register is both source and target. 
 - `machine.NEW_VECTOR(target_register: str, length_register: str)` - creates a new vector and puts a pointer to that vector into the target register. The size of the new vector N is supplied in the length_register, which must be data. The initial values of the vector are taken from the top N items of the stack.
 - `machine.NEW_VECTOR_DELTA(target_register: str, length_register:str)` - same as NEW_VECTOR but the length_register contains the previous stack length and the new size N is calculated by `N = stacklength() - length`.
 - `machine.LENGTH(target_register: str, vector_register:str)` - the vector_register must point to a vector. The length of the vector is calculated and put in the target register. Equivalent to `target = length(vector)`.
 - `machine.EXPLODE(vector_register: str)` - puts all the elements of the vector referenced by the named register onto the stack.
 - `machine.FIELD(target_register: str, vector_register: str, n: int)` - puts the n-th field of the vector referenced by vector_register into the target_register. Equivalent to `target = vector[<n>]`
 - `machine.SET_FIELD(target_register: str, n: int, value_register: str)` - puts the value in the named value_register into the n-th field of the named target_register. Equivalent to `target[<n>] = value`.
 - `machine.CLONE(target_register: str, source_register:str)` - clones the vector referenced by the name source register and puts it in the named target register,. Equivalent to `target = clone(source)`







