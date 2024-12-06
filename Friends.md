# Friends
**Friend** is a keyword that allows a function or a class to access private and protected data members of another class.

This breaks encapsulation of OOP in certain cases.

### Syntax needed:
```cpp
class ClassName {
    friend returnType FunctionName(parameters);
};
```

## Code example
```cpp
#include <iostream>
using namespace std;

class Box {
private:
    double width;

public:
    Box(double w) : width(w) {}

    // Declare a friend function
    friend void printWidth(const Box& b);
};

// Definition of friend function
void printWidth(const Box& b) {
    cout << "Width of the box: " << b.width << endl;
}

int main() {
    Box box(10.5);
    printWidth(box); // Friend function can access private member
    return 0;
}
```
Output
```
Width of the box: 10.5
```


![friends](https://media.geeksforgeeks.org/wp-content/uploads/20220802105339/FriendFunctioninC-660x328.png)

### Advantages
1. Provide controlled access to private/protected members
2. Flexibility in use
3. Overloading and tight coupling

### Sources:
https://www.geeksforgeeks.org/friend-class-function-cpp/

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)