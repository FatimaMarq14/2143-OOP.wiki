# Static (Methods and Variables)
In C++, static methods and static variables belong to the class rather than an instance of the class. They are shared across all objects of the class.

## Static Variables
A static variable is a class member that retains its value across all instances of the class. It is initialized only once and shared among all objects.

### Key Characteristics:

* Shared memory space for all instances.
* Initialized outside the class definition.

```cpp
#include <iostream>
using namespace std;

class Counter {
public:
    static int count; // Declaration of static variable

    Counter() { count++; }
    static void displayCount() { // Accessing static variable
        cout << "Count: " << count << endl;
    }
};

int Counter::count = 0; // Initialization of static variable

int main() {
    Counter obj1, obj2;
    Counter::displayCount(); // Access via class name
    return 0;
}
```

Output:
```
Count: 2
```

## Static Methods
A static method is a function that can be called without creating an instance of the class. It can only access static members of the class.

### Key Characteristics:

* No access to non-static members or this pointer.
* Can be called using the class name.

```cpp
class Math {
public:
    static int add(int a, int b) {
        return a + b;
    }
};

int main() {
    cout << "Sum: " << Math::add(5, 10) << endl; // Access via class name
    return 0;
}
```
Output
```
Sum: 15
```

![Statick MandV](https://i.sstatic.net/PEEyM.png)

### Sources:
https://stackoverflow.com/questions/62617296/alternatives-to-invoking-instance-method-on-static-variable-method


[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)