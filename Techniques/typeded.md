# Template deduciton 

So auto for references and stand alone follow the same rules as template typededuciton 

```cpp
int a = 3
auto b = a; //int

const int a = 3;
const int& d = a;
auto&  b = d;        
auto&& c = a;         



```
```cpp
template<typename T>
void func(T arg);           


template<typename T>
void func(T& arg);          


template<typename T>
void func(T&& arg);

```

