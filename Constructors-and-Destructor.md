# Constructors and Destructors

Constructors and destructors are used for initializing and cleaning respecitively.

## Constructors

A constructor is a special function called when an object of a class is created. It initializes the object.

### Key Characteristics include:
* Same name as class
* no return type
* overloadable
* automatically called

### Types of Constructors

* Default Constructor
* Parameterized Constructor
* Copy Constructor

```cpp
#include <iostream>
using namespace std;

class Car {
private:
    string brand;
    int speed;

public:
    // Default constructor
    Car() {
        brand = "Unknown";
        speed = 0;
        cout << "Default constructor called!" << endl;
    }

    // Parameterized constructor
    Car(string b, int s) {
        brand = b;
        speed = s;
        cout << "Parameterized constructor called!" << endl;
    }

    // Display method
    void display() {
        cout << "Brand: " << brand << ", Speed: " << speed << " mph" << endl;
    }
};

int main() {
    Car car1; // Calls default constructor
    car1.display();

    Car car2("Toyota", 120); // Calls parameterized constructor
    car2.display();

    return 0;
}
```

## Destructors

A destructor is automatically called when an object goes out of scope or is deleted. It cleans up resources.

### Key Charactersitics include:

* Same name as class
* Prefixed with ~
* No arguments

The purpose of a destructor is to release memory allocated dynamically

```cpp
#include <iostream>
using namespace std;

class Car {
public:
    Car() {
        cout << "Constructor called: Car created!" << endl;
    }

    ~Car() {
        cout << "Destructor called: Car destroyed!" << endl;
    }
};

int main() {
    {
        Car car1; // Constructor called here
    } // Destructor called automatically when car1 goes out of scope

    cout << "End of program!" << endl;

    return 0;
}
```

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)