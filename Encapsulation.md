# Encapsulation

Encapsulation is one of the fundamental principles of OOP. It is known as bundling of attributes and methods that operate in a single unit called a class.

## Key Features of Encapsulation
* Internal state of the object is hidden from the outside world.
* Access is controlled through public methods (getters and setters).
* By hiding sensitive attributes, it prevents unintended interference or misuse.

## How it works
* public: Accessible from outside the class.
* private: Accessible only within the class.
* protected: Accessible within the class and its derived classes.

## Example
```cpp
#include <iostream>
#include <string>
using namespace std;

class BankAccount {
private:
    string accountHolder;
    double balance;

public:
    // Constructor
    BankAccount(const string& name, double initialBalance) {
        accountHolder = name;
        balance = initialBalance > 0 ? initialBalance : 0; // Ensure non-negative balance
    }

    // Getter for accountHolder
    string getAccountHolder() {
        return accountHolder;
    }

    // Getter for balance
    double getBalance() {
        return balance;
    }

    // Setter for balance with validation
    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            cout << "Deposited: $" << amount << endl;
        } else {
            cout << "Deposit amount must be positive!" << endl;
        }
    }

    // Withdraw method with validation
    void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            cout << "Withdrawn: $" << amount << endl;
        } else {
            cout << "Invalid withdrawal amount!" << endl;
        }
    }
};

int main() {
    BankAccount account("Fatima", 1000);

    // Accessing data via methods
    cout << "Account Holder: " << account.getAccountHolder() << endl;
    cout << "Initial Balance: $" << account.getBalance() << endl;

    account.deposit(500);
    cout << "Balance after deposit: $" << account.getBalance() << endl;

    account.withdraw(200);
    cout << "Balance after withdrawal: $" << account.getBalance() << endl;

    account.withdraw(2000); // Invalid withdrawal
    return 0;
}
```
Output:
```
Account Holder: Fatima
Initial Balance: $1000
Deposited: $500
Balance after deposit: $1500
Withdrawn: $200
Balance after withdrawal: $1300
Invalid withdrawal amount!
```


![encapsulation](https://media.geeksforgeeks.org/wp-content/uploads/20221207132325/ecapsulation_in_cpp.png)

### Sources:
https://media.geeksforgeeks.org/wp-content/uploads/20221207132325/ecapsulation_in_cpp.png


[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)