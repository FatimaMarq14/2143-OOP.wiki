# Instance Variable
An instance variable is a variable that is associated with a specific object of a class.
They are unique to each object and hold data that defines the object's state.

## Key Characteristics
* Unique to each object
* Defined inside a class
* Scope
* Lifecycle


## Code Example:
```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string brand;   // Instance variable
    int speed;      // Instance variable

public:
    Car(string b, int s) { // Constructor to initialize instance variables
        brand = b;
        speed = s;
    }

    void display() const {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }
};

int main() {
    Car car1("Toyota", 120);
    Car car2("Honda", 140);

    car1.display(); // Unique data for car1
    car2.display(); // Unique data for car2

    return 0;
}
```
Output:
```
Brand: Toyota, Speed: 120 km/h
Brand: Honda, Speed: 140 km/h
```

## Advantages
1. Encapsulation
2. Felxibility
3. Object-Specific State

![Image](https://images.javatpoint.com/core/images/instance-variable-in-java.png)

### Sources:
https://medium.com/@brandon93.w/10-common-interview-questions-java-a51f82eaeffe

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)