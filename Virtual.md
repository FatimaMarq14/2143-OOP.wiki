# Virtual
Virtual is used to enable runtime polymorphism, allowing derived classes to override methods of base classes. It ensures that the correct method is called for an object, regardless of the reference type used.

## Key Characteristics:
* Declared using the keyword virtual in the base class.
* Enables function overriding in derived classes.
* Requires a base class pointer or reference to invoke the overridden method in derived classes.
* Implemented using a vtable (virtual table) and vptr (virtual pointer).

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    virtual void show() { // Virtual function
        cout << "Base class method" << endl;
    }
};

class Derived : public Base {
public:
    void show() override { // Override base method
        cout << "Derived class method" << endl;
    }
};

int main() {
    Base *basePtr;      // Base class pointer
    Derived derivedObj;

    basePtr = &derivedObj; // Point to derived object
    basePtr->show();       // Calls Derived's show() due to virtual keyword

    return 0;
}
```

Output
```
Derived class method
```

## Use Cases:
* Overriding Behavior: Tailoring base class functionality in derived classes.
* Frameworks: Using virtual methods for plugins and customization.
* Dynamic Systems: Allowing decisions at runtime instead of compile-time.

![image](https://image.slidesharecdn.com/purevirtualfunctionandabstractclass-200831082135/85/Pure-virtual-function-and-abstract-class-6-320.jpg)

### Sources:
https://www.slideshare.net/slideshow/pure-virtual-function-and-abstract-class/238335962

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)