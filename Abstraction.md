# Abstraction
Abstraction involves hiding the implementation details of a function; exposing only the essential features to the user.

It is used to reduce and hide complexity.

```
Consider a real-life example of a man driving a car. The man only knows that pressing the accelerator will increase the speed
of a car or applying brakes will stop the car, but he does not know how on pressing the accelerator the speed is actually
increasing, he does not know about the inner mechanism of the car or the implementation of the accelerator, brakes, etc. in
the car. This is what abstraction is. 
```

- Abstraction can be extended by multiple classes


![Abstraction Example](https://media.geeksforgeeks.org/wp-content/uploads/20230520123321/Abstraction-in-Java-768.webp)

Here is a code example:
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

### Sources:
- https://www.geeksforgeeks.org/abstraction-in-java-2/

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)