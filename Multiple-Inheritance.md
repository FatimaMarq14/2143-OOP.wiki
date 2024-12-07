# Multiple Inheritance
Multiple inheritance allowsa a class to inherit from more than one base class. This also allows a derived class to inherit properties and methods from multiple sources.

## Example:
```cpp
class Base1 {
public:
    void showBase1() {
        cout << "Base1 method" << endl;
    }
};

class Base2 {
public:
    void showBase2() {
        cout << "Base2 method" << endl;
    }
};

class Derived : public Base1, public Base2 {
};

int main() {
    Derived obj;
    obj.showBase1(); // Access method from Base1
    obj.showBase2(); // Access method from Base2
    return 0;
}
```
## Key characteristics
- Allows access to members
    - a derived class gets all public and protected members from class
- Ambiguity
    - If the same method exists in both base classes, the derived class must resolve ambiguity using scope resolution (ClassName::method).

Diamond Problem:

Occurs when two base classes inherit from a common parent, and a derived class inherits from both. Use virtual inheritance to solve it.

![diamond](https://media.geeksforgeeks.org/wp-content/uploads/20240603173048/diamond-problem-in-cpp.webp)

## Advantages
 - encourages code reuse across multiple classes
 - allows the combination of features from multipl sources

### Sources:
https://www.geeksforgeeks.org/diamond-problem-in-cpp/

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)