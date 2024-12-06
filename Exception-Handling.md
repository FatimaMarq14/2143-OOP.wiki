# Exception Handling
Exception handling is used to handle runtime erros or exceptions. It helps ensure the program can recover without crashing. 

## Key Concepts
* Try Block
* Catch Block
* Throw statement

### Try
```cpp
try {
    // Code that may cause an exception
}
```

### Catch
```cpp
catch (ExceptionType e) {
    // Code to handle the exception
}
```

### Throw
```cpp
throw exception_value;
```

### Example
```cpp
#include <iostream>
using namespace std;

int main() {
    int num1, num2;
    cout << "Enter two numbers: ";
    cin >> num1 >> num2;

    try {
        if (num2 == 0) {
            throw "Division by zero error!";
        }
        cout << "Result: " << num1 / num2 << endl;
    } catch (const char* msg) {
        cout << "Exception caught: " << msg << endl;
    }

    return 0;
}
```
Output: Input is 10 2
```
Result: 5
```

Output: Input is 10 0
```
Exception caught: Division by zero error!
```

![exceptionhandling](https://www.embedded.com/wp-content/uploads/sites/2/media-1298431-cw0819-ehs-c-t.jpg)

### Sources:
https://www.embedded.com/c-exception-handling/

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)