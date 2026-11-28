//can make the definition better and all of this better 

# Pointers
 A pointer is an object that refers to an object or a function.#

 # How big is a pointer 
 No easy answer to this it varies on the system, 32 bit system = 4 bytes and 64 bit system = 8 bytes.
 But function pointers can vary in size, 

 Lets say we have a pointer  to a vector, and the vector grows in size, where does this pointer actually point too?


sizeof(std::nullptr_t) shall be equal to sizeof(void*)

Pointer interconvertiable 

They are same object 
One is an union object and another is a non static data memeber of the union object
One is a class object and the other is the first non static member of that object 
C is pointer intervtable to A and A is pointer interconvertable to B, So C -> B.

To convert 2 poitner interconvertbale objects used std::reinterpret_cast<>.