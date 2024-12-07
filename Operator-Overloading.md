# Operator Overloading
Operator Overloading redefines operators to work with user-defined types like class and structures.
The concept of defining operators to work with objects and structure variables is known as operator overlaoding.



Example:
```cpp
// C++ program to overload the binary operator +
// This program adds two complex numbers

#include <iostream>
using namespace std;

class Complex {
    private:
        float real;
        float img;

    public:
         // constructor to initialize real and img to 0
         Complex() : real(0), img(0) {}
         Complex(float real, float img) : real(real), img(img){}

       // overload the + operator
         friend Complex operator + (const Complex& obj1, const Complex& obj2) {
             Complex temp;
              temp.real = obj1.real + obj2.real;
              temp.img = obj1.img + obj2.img;
              return temp;
    }

    void display() {
        if (img < 0)
            cout << "Output Complex number: " << real << img << "i";
      else
           cout << "Output Complex number: " << real << "+" << img << "i";
    }
};

int main() {
    Complex c1(1.0f, 2.0f);
    Complex c2(1.0f, 3.0f);

    // calls the overloaded + operator
    Complex result = c1 + c2;
    result.display();

    return 0;
}
```

Output
```
Output Complex number: 2+5i
```

A friend function is used to overload this function.


## Advantages:

- Simplifies syntax.
- Makes user-defined types behave like built-in types.

### Sources:
https://www.programiz.com/cpp-programming/operator-overloading

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)