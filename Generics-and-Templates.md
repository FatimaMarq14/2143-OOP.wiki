# Generics and Templates
**Generics** are a way to write reusable code that can work with different data types.

They are implemented using **templates** which help create functions, classes, and data structures.

# Templates

The types of templates you are able to use include:
* Function Templates
  - This allows you to create a function that works with different data types
* Class Templates
  - This allows you to create a class that can operate with any data types

## Function templates

### Syntax:
```cpp
template <typename T>
return_type function_name(T parameter);
```

### Example:
```cpp
#include <iostream>
using namespace std;

template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << "Integers: " << add(10, 20) << endl;
    cout << "Doubles: " << add(5.5, 3.3) << endl;
    return 0;
}
```
Output:
```
Integers: 30
Doubles: 8.8
```

## Class Templates

### Syntax:
```cpp
template <typename T>
class ClassName {
    // Class implementation
};
```

### Example
```cpp
#include <iostream>
using namespace std;

template <typename T>
class Box {
private:
    T value;

public:
    Box(T val) : value(val) {}

    void display() const {
        cout << "Value: " << value << endl;
    }
};

int main() {
    Box<int> intBox(10);
    intBox.display();

    Box<double> doubleBox(5.5);
    doubleBox.display();

    return 0;
}
```

Output:

```
Value: 10
Value: 5.5
```

## Advantages
1. Code reusability
2. Clean and organized
3. Improves performance and runtime

### Sources:
https://www.geeksforgeeks.org/templates-cpp/


[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)