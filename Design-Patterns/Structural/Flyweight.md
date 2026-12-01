# Flyweight 

## What problem is it trying to solve 

When you need alot of instances of the same object, this can take up alot of memory but you can split these classes into intrinic and extrinsic properties.
Intrinsic are the ones unique to the class that other objects can not change, extrinstic are properties that are shared.

A good example of when to use this is populating a forest full of trees, the x and y position of each tree is intrinic, but they type of tree can be shared.

```cpp

#include <iostream>
#include <map>
using namespace std;

// Flyweight class
class TreeType {
    string name, colour;

public:
    TreeType(string n, string c) {
        name = n;
        colour = c;
    }

    void draw(int x, int y) {
        cout << name << " tree (" << colour
             << ") at position " << x << ", " << y << endl;
    }
};

// Flyweight Factory
class TreeFactory {
    static map<string, TreeType*> types;

public:
    static TreeType* getTreeType(string name, string colour) {
        string key = name + colour;

        if (types.find(key) == types.end()) {
            types[key] = new TreeType(name, colour);
        }

        return types[key];
    }
};

map<string, TreeType*> TreeFactory::types;

// Main class
int main() {
    TreeType* oak = TreeFactory::getTreeType("Oak", "Green");
    TreeType* pine = TreeFactory::getTreeType("Pine", "Dark Green");

    oak->draw(10, 20);
    oak->draw(30, 40);
    pine->draw(50, 60);
    oak->draw(70, 80);

    return 0;
}


```