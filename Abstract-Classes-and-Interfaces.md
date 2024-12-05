# Abstract Classes and Interfaces
C++ interfaces are implemented using abstract classes.
## Abstract Class
* A class is made abstract when declaring at least one of its functions as a pure virtual function.
* It is a class that cannot be instantiated on its own. 

Abstract classes can have both **Abstract Methods** and **Concrete Methods**

```c++
// An abstract class
class Test {
    // Data members of class
public:
    virtual void AbstractMethod() = 0; // Pure virtual function
    void ConcreteMethod() {
        //code
    }
};
```
Used when you want to share code amoung related classes.
## Interface
- An interface defines a set of pure virtual methods that a class must implement
- contains **only** oure virtual methods

It is needed when a specific behavior across unrelated classes is needed to support multiple inheritance
![Interface](https://i.sstatic.net/7Dhpc.png)

Used when you want to enforce behavior across unrelated classes and when you need multiple inheritance.


### Sources:
- https://stackoverflow.com/questions/38619028/is-it-alright-to-put-data-members-in-an-interface


[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)
