# Access Modifiers (Public, Private, Protected)
Access modifiers determine the different levels of access and visibility of class members.

* Public
* Private
* Protected

![Modifiers](https://iq.opengenus.org/content/images/2020/04/java-opengenus.jpg)

## Public

Class members that are declared as **public** are declared from **anywhere** in the program

```cpp
class MyClass {
public:
    int value; // Public member
    void display() {
        cout << "Value: " << value << endl;
    }
};

int main() {
    MyClass obj;
    obj.value = 10; // Accessible
    obj.display();  // Accessible
    return 0;
}
```

## Private

Class members declared as **private** are **only** accessible **within the class**.

```cpp
class MyClass {
private:
    int value; // Private member
public:
    void setValue(int v) {
        value = v; // Accessed internally
    }
    int getValue() {
        return value; // Accessed internally
    }
};
```

## Protected

Class members declared as **protected** are accessible withing the **class** and its **derived class**.

```cpp
class Base {
protected:
    int value; // Protected member
};

class Derived : public Base {
public:
    void setValue(int v) {
        value = v; // Accessible in derived class
    }
    int getValue() {
        return value; // Accessible in derived class
    }
};

int main() {
    Derived obj;
    obj.setValue(20);
    cout << obj.getValue() << endl;
    return 0;
}
```


### Sources:
https://iq.opengenus.org/public-private-protected-in-java/


[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)