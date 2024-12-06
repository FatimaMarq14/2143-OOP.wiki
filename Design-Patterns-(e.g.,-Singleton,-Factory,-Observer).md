# Design Patterns (e.g., Singleton, Factory, Observer)

Design patterns provide an approach code reusability and flexability.

## Singleton Patters

The Singleton pattern ensures that a class has only one instance and provides a global access point to it.

```cpp
#include <iostream>
using namespace std;

class Singleton {
private:
    static Singleton* instance; // Static instance of the class
    Singleton() {}              // Private constructor

public:
    // Delete copy constructor and assignment operator
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;

    // Static method to get the single instance
    static Singleton* getInstance() {
        if (!instance) {
            instance = new Singleton();
        }
        return instance;
    }

    void showMessage() {
        cout << "Singleton instance accessed!" << endl;
    }
};

// Initialize the static instance
Singleton* Singleton::instance = nullptr;

int main() {
    Singleton* s1 = Singleton::getInstance();
    Singleton* s2 = Singleton::getInstance();

    s1->showMessage();

    // Confirm both pointers refer to the same instance
    cout << "s1 and s2 are " << ((s1 == s2) ? "the same" : "different") << " instance." << endl;

    return 0;
}
```
Output:
```
Singleton instance accessed!
s1 and s2 are the same instance.
```

## Factory Pattern

The Factory pattern provides an interface for creating objects without specifying the class that the objects are created in.

```cpp
#include <iostream>
#include <memory> // For smart pointers
using namespace std;

class Shape {
public:
    virtual void draw() = 0; // Pure virtual function
    virtual ~Shape() {}
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing a Circle!" << endl;
    }
};

class Rectangle : public Shape {
public:
    void draw() override {
        cout << "Drawing a Rectangle!" << endl;
    }
};

class ShapeFactory {
public:
    static unique_ptr<Shape> createShape(const string& type) {
        if (type == "Circle") {
            return make_unique<Circle>();
        } else if (type == "Rectangle") {
            return make_unique<Rectangle>();
        } else {
            return nullptr;
        }
    }
};

int main() {
    auto shape1 = ShapeFactory::createShape("Circle");
    auto shape2 = ShapeFactory::createShape("Rectangle");

    if (shape1) shape1->draw();
    if (shape2) shape2->draw();

    return 0;
}
```

Output:
```cpp
Drawing a Circle!
Drawing a Rectangle!
```

## Observer Pattern

The observer pattern defines a dependency between objects. When one object changes its state, all the dependents will be updated automatically.

```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

class Observer {
public:
    virtual void update(const string& message) = 0;
    virtual ~Observer() {}
};

class Subject {
private:
    vector<Observer*> observers;

public:
    void attach(Observer* observer) {
        observers.push_back(observer);
    }

    void detach(Observer* observer) {
        observers.erase(remove(observers.begin(), observers.end(), observer), observers.end());
    }

    void notify(const string& message) {
        for (Observer* observer : observers) {
            observer->update(message);
        }
    }
};

class ConcreteObserver : public Observer {
private:
    string name;

public:
    ConcreteObserver(const string& name) : name(name) {}

    void update(const string& message) override {
        cout << "Observer " << name << " received message: " << message << endl;
    }
};

int main() {
    Subject subject;

    ConcreteObserver observer1("A");
    ConcreteObserver observer2("B");

    subject.attach(&observer1);
    subject.attach(&observer2);

    subject.notify("Event 1 occurred!");
    subject.detach(&observer1);
    subject.notify("Event 2 occurred!");

    return 0;
}
```

Output:
```
Observer A received message: Event 1 occurred!
Observer B received message: Event 1 occurred!
Observer B received message: Event 2 occurred!
```

### Sources:
chatgpt.com
[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)