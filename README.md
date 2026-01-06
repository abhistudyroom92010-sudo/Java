# Java
# Chapter-1: Basics

- Java is an object-oriented programming language.
- Java is portable across operating systems — “Write once, run anywhere.”
- When you compile your `.java` file (e.g., `First.java`) using the `javac` command, it is converted into a `.class` file.
- The `.class` file contains Java bytecode.
- Using the `java` command, you run the `.class` file, and the JVM converts the bytecode into machine-understandable instructions (0s and 1s).

## Compilation & Execution Summary
1. `javac First.java` compiles the Java source file and creates a `.class` file containing bytecode.
2. The `.class` file is run by the JVM, which converts bytecode into machine-specific instructions.
3. You execute the program using `java First` (without `.class`), enabling Java’s “write once, run anywhere” capability.

---

# Chapter-2: Variables

- Variables are used to store data in Java.
- Every variable has a data type (int, double, boolean, String, etc.).
- Java is strongly typed, so you must declare the type before using a variable.
- **Syntax:**  
  `dataType variableName = value;`
- **Examples:**  
  `int age = 20;`  
  `String name = "John";`
- **Primitive types:** int, float, double, char, boolean, byte, short, long.
- **Non-primitive types:** String, Arrays, Classes, Objects.
- Variables must have unique names inside the same scope.
- You can change the value of a variable, but the data type cannot change.

# Java Primitive Types — Size, Range, and Notes
### Notes

- **byte** → very small integers
- **short** → small integers
- **int** → standard integer type
- **long** → large integers
- **float** → decimal numbers (less precise)
- **double** → decimal numbers (more precise, default)
- **char** → single Unicode character
- **boolean** → true/false

| Type      | Size (bits) | Minimum Value                                   | Maximum Value                                   | Notes                                   |
|-----------|-------------|--------------------------------------------------|--------------------------------------------------|------------------------------------------|
| byte      | 8           | -128                                             | 127                                              | Smallest integer type                    |
| short     | 16          | -32,768                                          | 32,767                                           | Larger than byte                         |
| int       | 32          | -2,147,483,648                                   | 2,147,483,647                                    | Most commonly used integer type          |
| long      | 64          | -9,223,372,036,854,775,808                       | 9,223,372,036,854,775,807                        | Add `L` at the end (e.g., `10L`)         |
| float     | 32          | ~1.4E‑45                                         | ~3.4E+38                                         | Single‑precision decimal, add `f`        |
| double    | 64          | ~4.9E‑324                                        | ~1.7E+308                                        | Double‑precision decimal, default type   |
| char      | 16          | 0                                                | 65,535                                           | Stores a single Unicode character        |
| boolean   | JVM‑dependent | false                                          | true                                             | Only two values                          |

#### Java Primitive Types — Examples

```
// byte (8-bit)
byte age = 25;

// short (16-bit)
short temperature = -300;

// int (32-bit)
int salary = 50000;

// long (64-bit)
long population = 7800000000L;   // Note the 'L'

// float (32-bit decimal)
float price = 19.99f;            // Note the 'f'

// double (64-bit decimal)
double weight = 72.456;

// char (16-bit Unicode character)
char grade = 'A';
char symbol = '#';
char unicodeChar = '\u0905';     // Example: Hindi letter अ

// boolean (true/false)
boolean isJavaFun = true;
boolean isRaining = false;
```

# Non-Primitive Types

Non-primitive types (also called reference types) store a reference to the memory location, not the actual value.  
They are more complex than primitive types and can contain multiple values or behaviors.

---

## 1. String

A `String` represents text (a sequence of characters).

### Key Points
- Written inside double quotes `" "`
- Strings are objects with built-in methods
- Immutable (cannot be changed once created)

### Example
```java
String name = "John Doe";
System.out.println(name.length());      // 8
System.out.println(name.toUpperCase()); // JOHN DOE



