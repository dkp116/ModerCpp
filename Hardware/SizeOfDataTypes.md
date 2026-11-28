


## Data Types

- Integer(al) types include: signed and unsigned interger types 
  - “signed char”, “short int”, “int”, “long int”, and “long
long int            ENumerations are not this type but unscoped enums can be promoted to intergral types

- floating type : double , float , long double 

- arithmetic type: all intergral and floating types

There are many more types like compound types and pointer types, but ommitt from these notes.


To be **certain of the size of an object use std::sizeof()** to find the size of a class or variable

Depending on the type of processor (32 bit or 64 bit) data types can very, this is the amount of memory it can store in its  General Purpose register, however other componenets of the CPU can vary in its size.

Can think of it as  a 64 bit data type would need 2 registers in a 32 bit system and multiple operations to do what a 64 bit system would do.

If C enforced the size of certain data types then it would cause some ineffiencies depending on the type of hardware being used, This gives compilers flexibility to produce efficient code for their target hardware.

Cpp enforces a minimum of each data type and depending on the processor it is implement according to the minimum, 

| Data Type | Minimum Bits | Minimum Bytes* |
|---|---:|---:|
| char (signed or unsigned) | 8 | 1 |
| short int (signed or unsigned) | 16 | 2 |
| int (signed or unsigned) | 16 | 2 |
| long int (signed or unsigned) | 32 | 4 |
| long long int (signed or unsigned) | 64 | 8 |

Floating types are guaranteed to follow a comparitive system:
 float <=  double <= long double

 Compound types 
 Empty class or struct is 1 byte 


Pointer types are processor dependant. Generally 32 bits or 64 bits.