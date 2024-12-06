# File I/O in OOP

File I/O allows programs to interact with files for reading or writing data. 

The <fstream> library provides the tools needed for file operations

## Key File Streams
* ifstream
* ofstream
* fstream

### Encapsulation FIle example
```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class FileHandler {
private:
    string filename;

public:
    // Constructor
    FileHandler(const string& fname) : filename(fname) {}

    // Method to write data to the file
    void writeToFile(const string& data) {
        ofstream outFile(filename, ios::app); // Append mode
        if (!outFile) {
            cerr << "Error: Could not open file for writing." << endl;
            return;
        }
        outFile << data << endl;
        outFile.close();
        cout << "Data written to " << filename << endl;
    }

    // Method to read data from the file
    void readFromFile() {
        ifstream inFile(filename);
        if (!inFile) {
            cerr << "Error: Could not open file for reading." << endl;
            return;
        }

        string line;
        cout << "Contents of " << filename << ":" << endl;
        while (getline(inFile, line)) {
            cout << line << endl;
        }
        inFile.close();
    }
};

int main() {
    FileHandler fileHandler("example.txt");

    // Writing data to file
    fileHandler.writeToFile("Hello, world!");
    fileHandler.writeToFile("This is an example of file I/O in OOP.");

    // Reading data from file
    fileHandler.readFromFile();

    return 0;
}
```

Output:
```
Data written to example.txt
Data written to example.txt
Contents of example.txt:
Hello, world!
This is an example of file I/O in OOP.
```
![fileIO](https://www.tutorialspoint.com/java/images/file_io.jpg)

### Sources:
https://www.tutorialspoint.com/java/java_files_io.htm

[Home](https://github.com/FatimaMarq14/2143-OOP/wiki)