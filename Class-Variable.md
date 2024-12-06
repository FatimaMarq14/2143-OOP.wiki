# Class Variable

A class variable is a variable that is shared by **all instances** of a class. 

Class variables are associated with the class itself rather than any specific object.

## Characteristics 
* All objects of the class share the same memory location
* Changing the class variable in one object affects all other objects
* Declared with the **static** keyword
* Can be accessed using the class name (Name::variable) or through an object

```cpp
#include <iostream>
using namespace std;

class Counter {
public:
    static int count; // Declaration of class variable

    Counter() {
        count++; // Increment the count whenever an object is created
    }
};

// Definition and initialization of class variable
int Counter::count = 0;

int main() {
    cout << "Initial count: " << Counter::count << endl;

    Counter obj1; // Object 1 created
    Counter obj2; // Object 2 created

    cout << "Count after creating two objects: " << Counter::count << endl;

    Counter obj3; // Object 3 created

    cout << "Count after creating another object: " << Counter::count << endl;

    return 0;
}
```

![Class variable](https://www.w3resource.com/w3r_images/java-class-image.png)

### Sources:

https://www.w3resource.com/java-tutorial/java-class-methods-instance-variables.php

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)