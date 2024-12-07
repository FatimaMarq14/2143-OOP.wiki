# Operator Overloading
Operator Overloading redefines operators to work with user-defined types

Example:
```cpp
class Complex {
public:
    int real, imag;
    Complex operator+(const Complex &c) {
        return {real + c.real, imag + c.imag};
    }
};
```

## Advantages:

- Simplifies syntax.
- Makes user-defined types behave like built-in types.

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)