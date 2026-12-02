# Functor 

## What is a functor 
An object (class) that defines the () operator letting you call it like a function?

```cpp
class addValueTo50{
    private:
    int _fifty = 50;
    public:
    addValueTo50();
    int operator()(int number) {
        return _fifty + number;
    }
}

int main{
    addValueTo50 example;
    int answer = example(4);    //the class is being used like a function as the () operator is being overloaded
    std::cout << answer << std::endl; 
    }
```

Useful in custom searches like std::sort or std::find_if as the comparision its helpful to use a functor

Function pointer is callable like a function but its not overloaded so its not a functor // expand on this please 

A lambda is a functor, the compiler creates an anonymous class with an overloaded () . 

an example of what an anonyumous class looks like **conceptually**
```cpp
class {
public:
    bool operator()(int age) const {
        return age >= 18;
    }
};
```

The compiler treats each lambda expression as having its own unique closure type.

//there is some more to write about this
