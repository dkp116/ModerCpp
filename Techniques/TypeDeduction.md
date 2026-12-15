# Type Deduction

Auto&& follows the same deduction rules as a forwarding reference (T&&) in templates
## auto
 conceptually 
 ```cpp
template<typename T>
void foo(T&& value);

auto&& value = expression;

int x = 10;

auto&& a = x;   // int&
auto&& b = 10;  // int&&

 ```

 auto usually drops references 

 ```cpp

int x = 10;

int& ref = x;

auto a = ref;       //a is int
 ```

 this is because it follows 

 ```cpp
template<typename T>
void foo(T value);

// in main
int x = 10;
int& ref = x;

foo(ref);
 ```

if you want to preserve the & then you need to specify with 
```cpp
auto& a = ref;
```
This is same as 

```cpp
template<typename T>
void foo(T& void);

// main
int x = 10;
int& ref = x;

foo(ref);
```

for && we have some reference collapsing occuring 

```cpp
int x = 4
auto&& y = x;
// this is the same as 
template<typename T>
void foo(T&& varibable); 
```

example
```cpp
auto&& y = 4; // T would be int so int&& 
int x = 4;
auto&& z = x; // x is lvalue so would deduce to be int& so inside foo(T&& &int ) this would cause reference collapsing 
const int r = 4;
auto&& q = r; // lvalue but its const unclear about the const rule foo(T&& const int&) thus const int& 
```
When T&& is a forwarding reference, C++ has a special rule:
- If you pass an lvalue, T is deduced as an lvalue reference.
- If you pass an rvalue, T is deduced as a non-reference type.
    
const is also dropped from top level unless its auto&, this follows the same deductions as template deductions.

template<typename T&>


```cpp
const int x = 10;
auto y = x;

template <typename T>
void foo(T param);      //Here T is int as its passed as a copy to y and you may change this value during implementation
```
## decltype


### 
Template deduciton with Args.. and contracts how they enforce certain restrictions on a template 
