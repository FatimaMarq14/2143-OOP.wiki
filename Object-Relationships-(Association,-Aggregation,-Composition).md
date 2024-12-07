# Object Relationships (Association, Aggregation, Composition)

Define how objects interact and depend on each other in OOP.

## Key Characteristics:

- Association
    - A general relationship where objects are connected.
- Aggregation
    - A "whole-part" relationship where parts can exist independently.
- Composition
    - A stronger "whole-part" relationship where parts are dependent on the whole.

## Code Example:

```cpp
Copy code
class Engine {
    // Engine details
};

class Car {
    Engine engine; // Composition
};
```

## Advantages:

* Encourages modularity.
* Clearly defines responsibilities.

![relationships oop](https://i.sstatic.net/bfBSY.png)

### Sources:
https://softwareengineering.stackexchange.com/questions/235313/uml-class-diagram-notations-differences-between-association-aggregation-and-co

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)