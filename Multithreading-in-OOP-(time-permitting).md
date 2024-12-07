# Multithreading in OOP (time permitting)
Multithreading allows concurrent execution of multiple threads within a program. In OOP, threads can operate on shared objects and methods, promoting efficiency in multi-core systems.

## Key Characteristics:

- Threads share the same memory space.
- Supports parallel execution for faster performance.
- Requires synchronization mechanisms to avoid conflicts.

## Example
```cpp
#include <iostream>
#include <thread>
using namespace std;

void printNumbers() {
    for (int i = 1; i <= 5; i++) {
        cout << i << " ";
    }
}

void printAlphabets() {
    for (char c = 'A'; c <= 'E'; c++) {
        cout << c << " ";
    }
}

int main() {
    thread t1(printNumbers);
    thread t2(printAlphabets);

    t1.join(); // Wait for t1 to finish
    t2.join(); // Wait for t2 to finish

    return 0;
}
```

## Advantages:

- Improves program performance.
- Enhances responsiveness of applications.
-vEfficient CPU utilization.


[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)