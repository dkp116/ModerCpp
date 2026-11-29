# Adapter 

## what problem does it aim to solve

You want to make 2 interfaces compatabilt with each other, lets say a function uses an interface, but you want to use another interface in the function as well without having to make an overload for this 


## Example 

```cpp
// here we want to make the roundhole checker to see if it works with a round peg as well as a square peg 
class Roundhole{
private:
int _radius;
public:
Roundhole(int radius){
    _radius = radius;
}
int getRadius(){return radius;}
bool doesFit(RoundPeg roundPeg){
    if roundPeg.radius <= _radius ? return true; : return false;
}
}

class RoundPeg{
private:
int _radius;
public:
RoundPeg(int radius){
    _radius = radius;
}
int getRadius(){return radius;}
}

class SquarePeg{
private:
int _lenght;
public:
RoundPeg(int length){
    _length = length;
}
int getRadius(){return radius;}
}

class SquarePegAdapter : public RoundPeg{
private:
SquarePeg _squarePeg;
int _radius;
public:
SquarePegAdapter(SquarePeg squarePeg){
    _squarePeg = squarePeg;
    _radius = convertLengthToRadius(_squarePeg.getLength());
}
int converLengthToRadius(int length){
    //some logic here ;
    return radius = 0;
}
int getRadius(){ return radius;}
}


int main{
Roundhole hole(4);
RoundPeg roundPeg(2);
hole.doesFit(RoundPeg);
SqaurePeg(3);
SquarePegAdapter(SquarePeg);
hole.doesFit(SquarePegAdapter);
}
```

The above has drawbacks like the number of adapters would increase if you want more shapes and all the adapters have the same parent, so if roundpeg changes then you need to change all of the adapters. To overcome the 2nd issue, create an interface that gets what the application really needs like an IRadiusProvider and have the RoundHole take this in instead of RoundPeg. This allows RoundPeg to be free to change without impacting the other adapters.

To stop the adapters becoming a massive list of adapters and make more maintainable we make use of generic programming. //to do add example of extending this  and relation with other patterns