# Polymorphism

Polymorphism is the ability to process objects differently based on their data type or class. Polymorphism is considered one of the important features of Object-Oriented Programming.

![polymorphism](https://media.geeksforgeeks.org/wp-content/uploads/20200703160531/Polymorphism-in-CPP.png)

## Types of Polymorphism
* Compile-time Polymorphism
* Runtime Polymorphism

1. Compile-Time Polymorphism
    - This type of polymorphism is achieved by function overloading or operator overloading.
    - Also known as Static Polymorphism, it occurs at compile time. 

```cpp
class Calculator {
public:
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
};

int main() {
    Calculator calc;
    cout << calc.add(5, 10) << endl;       // Calls int version
    cout << calc.add(5.5, 10.5) << endl;   // Calls double version
}
```

2. Runtime Polymorphism
    - This type of polymorphism is achieved by Function Overriding.
    - Late binding and dynamic polymorphism are other names for runtime polymorphism.
    - The function call is resolved at runtime

```cpp
class Animal {
public:
    virtual void sound() { cout << "Animal makes a sound" << endl; }
};

class Dog : public Animal {
public:
    void sound() override { cout << "Dog barks" << endl; }
};

int main() {
    Animal *a;
    Dog d;
    a = &d;
    a->sound(); // Calls Dog's sound
}
```


### Sources:
https://www.geeksforgeeks.org/cpp-polymorphism/

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)