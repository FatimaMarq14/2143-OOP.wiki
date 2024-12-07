# Methods
Methods in C++ are functions defined within a class that operate on the objects of that class. They encapsulate behavior and define how an object interacts with other parts of the program.

## Key characteristics
- Defined Within a Class
    - Methods belong to a class and have access to its member variables.
- Invoked Using Objects
    - Methods are called using an object of the class.
- Access Specifiers
    - Methods can be public, private, or protected, controlling their accessibility.

## Types of methods
### Instance Methods
```cpp
class Car {
public:
    void start() {
        cout << "Car started." << endl;
    }
};

int main() {
    Car myCar;
    myCar.start(); // Invokes the instance method
    return 0;
}
```

### Static methods
```cpp
class Calculator {
public:
    static int add(int a, int b) {
        return a + b;
    }
};

int main() {
    cout << Calculator::add(5, 3) << endl; // Accessed using the class name
    return 0;
}
```
The static keyword is used for a static method

### Virtual Methods
```cpp
class Animal {
public:
    virtual void speak() {
        cout << "Animal speaks." << endl;
    }
};

class Dog : public Animal {
public:
    void speak() override {
        cout << "Dog barks." << endl;
    }
};

int main() {
    Animal* a = new Dog();
    a->speak(); // Calls Dog's implementation
    delete a;
    return 0;
}
```


### Sources:
https://cplusplus.com

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)