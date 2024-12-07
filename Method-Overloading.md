# Method Overloading
Method overloading is allowing multiple methods with the same name but different parameters.

## Key characteristics
- same method name
- different parameter lists
    - number of parameters
    - type of parameters
    - order of parameters

```cpp
class Printer {
public:
    void print(int number) {
        cout << "Number: " << number << endl;
    }

    void print(string text) {
        cout << "Text: " << text << endl;
    }
};

int main() {
    Printer p;
    p.print(42);       // Calls the first method
    p.print("Hello");  // Calls the second method
    return 0;
}
```
## Advantages
- Improves code readablility
- Increases flexibility
- Code reusability


### Sources:

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)