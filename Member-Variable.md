# Member Variable
A member variable is a variable that is declared inside the class. It is a representation of attributes or properties of the class and can store specififc data to the object of the class itcan be shared amoung all instances of the class.

### Variables
![variables](https://media.geeksforgeeks.org/wp-content/uploads/20220830172742/InitilizationofaVariable-660x330.png)

## Types of member variables

1. Instance variables
    - Represents the objects state
2. Class Variables (Static Variables)
    - Shares amoung all objects of the class


## Instance Code

```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string brand;  // Member variable (instance variable)
    int speed;     // Member variable (instance variable)

public:
    Car(string b, int s) : brand(b), speed(s) {} // Constructor to initialize member variables

    void display() const {
        cout << "Brand: " << brand << ", Speed: " << speed << " km/h" << endl;
    }
};

int main() {
    Car car1("Toyota", 120);
    Car car2("Honda", 140);

    car1.display(); // Displays car1's state
    car2.display(); // Displays car2's state

    return 0;
}
```

Output:
```
Brand: Toyota, Speed: 120 km/h
Brand: Honda, Speed: 140 km/h
```

## Static Code
```cpp
#include <iostream>
using namespace std;

class Counter {
private:
    static int count; // Static member variable (class variable)

public:
    Counter() {
        ++count;
    }

    static int getCount() { // Static member function to access static variable
        return count;
    }
};

// Definition and initialization of static member variable
int Counter::count = 0;

int main() {
    Counter c1, c2, c3;
    cout << "Total objects created: " << Counter::getCount() << endl;

    return 0;
}
```
Output
```
Total objects created: 3
```

### Sources:
https://www.geeksforgeeks.org/cpp-variables/

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)