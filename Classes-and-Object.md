# Classes and Object

## Classes
The key characteristics of a class include:
* Encapsulation
* Abstraction

A class is defined using the **class** keyword

```cpp
class Car {
public:
    string brand;  // Attribute
    int speed;     // Attribute

    void displayInfo() { // Method
        cout << "Brand: " << brand << ", Speed: " << speed << " mph" << endl;
    }
};
```

## Object

An object is a instance of a class. 

```cpp
int main() {
    Car car1; // Create an object of the Car class
    car1.brand = "Toyota";
    car1.speed = 120;
    car1.displayInfo(); // Output: Brand: Toyota, Speed: 120 mph

    Car car2; // Another object of the Car class
    car2.brand = "Honda";
    car2.speed = 100;
    car2.displayInfo(); // Output: Brand: Honda, Speed: 100 mph

    return 0;
}
```

![Class-Object](https://d8it4huxumps7.cloudfront.net/bites/wp-content/banners/2024/6/665d12984675a_class__object_in_c.jpg)

### Sources:

https://unstop.com/blog/cpp-class-and-object



[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)