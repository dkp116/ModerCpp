# Virtual Inheritance Cost 

Overhead of using virutal  inhertiance 

Problem: Lets say we have a parent with 2 children then they both share a child ( incest grandchild) and they all have a virutal function, if virutual inheritance doesnt happen then the grandchild would have 2 animal instances inherited, messy ! This can lead to ambiguity - this is called the **diamond inheritance problem**.

We use virtual inheritance to get around this so the incest grandchild only has 1 animal instance.

Compilers commonly use additional hidden information, such as virtual base offsets or related layout metadata, to find it. // expand on this please

Contrary to what you thibnk using virtual inheritance over inheritance over incest grandchild makes the grandchild larger, as the extra implementation cost can be larger than the data used.

When you use virtual inheritance you add the the vtable and VTT, this can be the same for virtual functions as well but this is dependant on the compiler.

vptr	Pointer stored in an object
vtable	Table containing virtual dispatch and/or virtual base information
VTT	Table of vtable pointers used during construction



# Dynamic Dispatch 

Dynamic dispatch is about deciding which function implementation to execute at runtime rather than compile time (using virtual functions).

ptr is a Base*.

```cpp
struct Base {
    virtual void foo() {
        std::cout << "Base";
    }
};

struct Derived : Base {
    void foo() override {
        std::cout << "Derived";
    }
};

Base* ptr = new Derived();
ptr->foo();
```

1.The actual object is a Derived.
2.The vptr points to the relevant vtable.
3.The vtable provides the address of Derived::foo().
4.The function is called through that address.

These are the steps of dyanmic dispatch, compilers often find it hard to use inlining here as the compiler does not know which function its actually calling until runtime.

