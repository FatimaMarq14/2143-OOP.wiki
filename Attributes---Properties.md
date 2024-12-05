# Attributes / Properties

## Attributes

Attributes refer to data members (varables) of a class.

They define the characteristics or properties of an object in terms of the data that it contains.

* Attributes store information about an object
* They are declared as member variables of the class
* They are controlled by access modifiers

##Properties

Properties provide controlled access to the attributes of an object. 

They define custom getter and setter methods for access and modification.

* They provide a safe way to provide access to private variables
* They are able to retrieve or update values

```cpp
class Person {
private:
    string name; // Attribute
    int age;     // Attribute

public:
    // Getter for 'name'
    string getName() {
        return name;
    }

    // Setter for 'name'
    void setName(string newName) {
        name = newName;
    }

    // Getter for 'age'
    int getAge() {
        return age;
    }

    // Setter for 'age'
    void setAge(int newAge) {
        if (newAge >= 0) { // Adding validation
            age = newAge;
        } else {
            cout << "Age cannot be negative!" << endl;
        }
    }
};
```

![attributes](https://www.masaischool.com/blog/content/images/2023/03/Class-and-objects.png)

### Sources:
https://www.masaischool.com/blog/introduction-to-object-oriented-programming/

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)