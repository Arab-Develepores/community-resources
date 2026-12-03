# C++: Core Concepts with Examples

C++ is a compiled, general-purpose language often used in systems software, games, performance-sensitive applications, and many other areas.

The examples below use standard C++ and modern practices where practical.

## 1. Your first program

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, world!\n";
    return 0;
}
```

- `#include <iostream>` makes standard input and output tools available.
- `main()` is where a normal C++ program starts.
- `std::cout` prints output.
- `return 0` indicates successful completion.

## 2. Variables and types

```cpp
int age = 19;
double price = 12.5;
char grade = 'A';
bool isReady = true;
```

For text, use `std::string`:

```cpp
#include <string>

std::string username = "Sam";
```

C++ is statically typed: each variable has a type, and the compiler checks many type-related errors before the program runs.

## 3. Input and output

```cpp
#include <iostream>

int main() {
    int age{};

    std::cout << "Enter your age: ";
    std::cin >> age;

    std::cout << "Next year: " << age + 1 << '\n';
}
```

`std::cin` reads input. This example reads one integer. Reading a full line of text is commonly done with `std::getline`.

## 4. Operators

```cpp
int a = 10;
int b = 3;

std::cout << a + b << '\n';  // 13
std::cout << a - b << '\n';  // 7
std::cout << a * b << '\n';  // 30
std::cout << a / b << '\n';  // 3: integer division
std::cout << a % b << '\n';  // 1: remainder
```

When both operands are integers, `/` performs integer division. Convert an operand to a floating-point type when you need a decimal result.

## 5. Conditions

```cpp
int score = 76;

if (score >= 90) {
    std::cout << "Excellent\n";
} else if (score >= 60) {
    std::cout << "Passed\n";
} else {
    std::cout << "Try again\n";
}
```

Use braces to make blocks clear, even when a block contains one statement.

## 6. Loops

```cpp
for (int i = 0; i < 5; ++i) {
    std::cout << i << '\n';
}
```

A `while` loop repeats while its condition is true:

```cpp
int count = 0;

while (count < 3) {
    std::cout << count << '\n';
    ++count;
}
```

`break` exits a loop. `continue` skips to the next iteration.

## 7. Functions

Functions help split a program into reusable pieces:

```cpp
int add(int first, int second) {
    return first + second;
}
```

Call it:

```cpp
int result = add(4, 6);
```

The function's return type is `int`, so it returns an integer value.

## 8. Arrays and vectors

An array has a fixed size:

```cpp
int scores[3] = {80, 90, 75};
```

A `std::vector` can grow or shrink:

```cpp
#include <vector>

std::vector<int> scores = {80, 90, 75};
scores.push_back(88);

std::cout << scores.at(0) << '\n';
```

`at()` checks bounds and can throw an exception for an invalid index. `operator[]` does not perform the same bounds check.

## 9. References and pointers

A reference is another name for an existing object:

```cpp
void increase(int& value) {
    ++value;
}
```

A pointer stores an address:

```cpp
int number = 10;
int* pointer = &number;

std::cout << *pointer << '\n';
```

- `&number` takes the address of `number`.
- `*pointer` accesses the object pointed to.
- A pointer can be null; do not dereference a null or invalid pointer.

Understand object lifetime before using pointers extensively. Modern C++ often uses standard-library containers and smart pointers to manage resources safely.

## 10. Classes and objects

A class groups data and functions:

```cpp
#include <iostream>
#include <string>

class Player {
public:
    std::string name;

    void greet() const {
        std::cout << "Hello, " << name << '\n';
    }
};

int main() {
    Player player;
    player.name = "Sam";
    player.greet();
}
```

`player` is an object created from the `Player` class. The `public` section makes its members accessible from outside the class.

As you progress, learn constructors, access control, encapsulation, inheritance, and polymorphism.

## 11. Compile a program

With a compiler such as g++:

```bash
g++ main.cpp -std=c++17 -Wall -Wextra -o app
```

This asks the compiler to use C++17 and enables useful warnings.

Run on Windows:

```bash
app.exe
```

Run on Linux or macOS:

```bash
./app
```

You need a C++ compiler installed separately from the editor. An editor such as VS Code does not automatically include every compiler.

## 12. Common beginner mistakes

- Forgetting a semicolon.
- Using `=` instead of `==` in a comparison.
- Reading an array or vector outside its valid range.
- Assuming integer division produces decimals.
- Returning a reference or pointer to a local variable that no longer exists.
- Ignoring compiler warnings.
- Confusing a class with an object.

## Practice projects

1. Calculator with separate functions.
2. Number guessing game.
3. Student grade manager using a vector.
4. Inventory manager using structs or classes.
5. Text-based bank menu with input validation.

## References

- LearnCpp: https://www.learncpp.com/
- C++ reference: https://en.cppreference.com/w/cpp
- Compiler Explorer: https://godbolt.org/

---

*Arab Developers — Learn. Build. Connect.*
