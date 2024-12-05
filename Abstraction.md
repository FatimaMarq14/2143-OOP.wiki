# Abstraction
Abstraction involves hiding the implementation details of a function; exposing only the essential features to the user.

It is used to reduce and hide complexity.

```cpp
class Shape {
public:
    virtual void draw() = 0; // Pure virtual function
};
class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing Circle" << endl;
    }
};

```
- Abstraction can be extended by multiple classes
- 


![Abstraction Example](https://media.geeksforgeeks.org/wp-content/uploads/20230520123321/Abstraction-in-Java-768.webp)

### Sources:
https://www.geeksforgeeks.org/abstraction-in-java-2/

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)