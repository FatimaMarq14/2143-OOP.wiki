# Memory Management (Garbage Collection, Pointers)
Memory management makes sure the use of memory is efficient. It involves allocating and deallocating memory dynamically for pbjects and variables.

## Key concepts

- Garbage collection
    - Automatically frees unused memory by identifying and removing objects that are no longer accessible
- Pointers
    - A pointer is a variable that stores the memory in an address of another variable

## Memory allocation

1. Static Allocation
    - memory is allocated at compile time
2. Dynamic allocation
    - memory is allocated at runtime using *new* and *delete*

### Garbage Collection
```cpp
#include <iostream>
using namespace std;

int main() {
    int* ptr = new int(10); // Dynamically allocate memory for an integer
    cout << "Value: " << *ptr << endl;

    delete ptr; // Free the allocated memory
    ptr = nullptr; // Avoid dangling pointer

    return 0;
}
```
### Pointers
```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 42;
    int* ptr = &x;

    cout << "Address of x: " << ptr << endl;
    cout << "Value of x: " << *ptr << endl;

    return 0;
}
```
![pointer](https://preview.redd.it/8kyurcds9yh21.jpg?auto=webp&s=28258e85596e8479977a01b33eaf42081f1adaa6)


### Sources:
https://www.reddit.com/r/ProgrammerHumor/comments/at58sy/point_me_towards_the_exit_please/

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)