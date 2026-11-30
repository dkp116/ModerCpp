# Virtual Inheritance Cost 

Overhead of using virutal  inhertiance 

Problem: Lets say we have a parent with 2 children then they both share a child ( incest grandchild) and they all have a virutal function, if virutual inheritance doesnt happen then the grandchild would have 2 animal instances inherited, messy ! This can lead to ambiguity 

We use virtual inheritance to get around this so the incest grandchild only has 1 animal instance.

Compilers commonly use additional hidden information, such as virtual base offsets or related layout metadata, to find it. // expand on this please

# Dynamic Dispatch 

Dynamic dispatch is about deciding which function implementation to execute at runtime rather than compile time (using virtual functions).

Most mainstream C++ implementations use something called:
- Vtable: Virtual function table.
- Vptr: Virtual table pointer.      // expand on this and how it works 
- 