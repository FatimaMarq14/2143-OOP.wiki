# Composition

A composition is where an object is made up of other objects, It represents a **has-a** relationship, meaning that a class contains objects of other classes as its attributrs that **encapsulates** their behavior.

### Key characteristics:
* A class contains instances of other classes as part of its attributes
* It is used for code reusability
* Encapsulation

```cpp
#include <iostream>
using namespace std;

// Engine class
class Engine {
public:
    void start() {
        cout << "Engine started!" << endl;
    }

    void stop() {
        cout << "Engine stopped!" << endl;
    }
};

// Car class using Engine
class Car {
private:
    Engine engine; // Composition: Car "has-a" Engine

public:
    void startCar() {
        engine.start(); // Delegating behavior to Engine
        cout << "Car is running!" << endl;
    }

    void stopCar() {
        engine.stop(); // Delegating behavior to Engine
        cout << "Car has stopped!" << endl;
    }
};

int main() {
    Car myCar;
    myCar.startCar();
    myCar.stopCar();

    return 0;
}
```




![compositions](https://user-images.githubusercontent.com/41892175/49714479-f2daa500-fc87-11e8-8a32-4e372ef36295.png)

### Sources:
https://github.com/saif86/Composition---CPP-Class


[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)