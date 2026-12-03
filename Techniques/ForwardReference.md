# Forward referencing 

When a template is used and you specify a type using typename, this is called forward referencing  //need to refine this definition 

```cpp
template <typename T>
    void func(T a){         // this is forward referencing as we are declaring what to do with the type in advance of using it 
        //some implementation
    }
```
lvalue is passed to a forwarding reference, the compiler deduces T as an lvalue reference and rvalue is deduced as the base type, this can cause errors depending a class constructor

```cpp
template<class T, class A1, class A2>
shared_ptr<T> factory(A1&& a1, A2&& a2) {
return shared_ptr<T>(new T(std::forward<A1>(a1), std::forward<A2>(a2)));
}
struct A {
A(int&, const double&);     //the const here allows the constuctor to bind to lvalue and rvalues as const enforces that the variable does not get changed.
};
void g() {
shared_ptr<A> sp1 = factory<A>(2, 1.414); // error: 2 will not bind to int&
int i = 2;
shared_ptr<A> sp2 = factory<A>(i, 1.414); // OK
}
```

## Perfect Forwarding

We use perfect forwarding to preserve the data type throughout a template. 
In the example below if forward is not used then function(T&&) is a universal reference so could be either lvalue or rvalue, so would not be able to decide which function to call, but with forward it casts to rvlaue if it is rvalue.



```cpp
template <typename T> 
    void function(T&& a ){          //T&& is seen as a universal reference
    anotherFunction(std::forward<T>(a));
}

void anotherFunction(int& a){
    cout << "lvalue ref" << endl;
}

void anotherFunction(int&& a){

    cout << "rvalue ref" << endl;

}


int main(){
    int x = 10;
    function(x);    //lvalue would be called
    function(10;)   //rvalue ref 
}
```



