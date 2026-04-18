# Table of Contents

- [General Principles of Compiler Operation](#general-principles-of-compiler-operation)
- [Compiler Architectural Model](#compiler-architectural-model)
- [Working with paxsy](#working-with-paxsy)
- [Paxsy Lang / Program Structure](#paxsy-lang--program-structure)
- [Paxsy Lang / Data Types](#paxsy-lang--data-types)
- [Paxsy Lang / Containers](#paxsy-lang--containers)
- [Paxsy Lang / Conditional Constructs](#paxsy-lang--conditional-constructs)
- [Paxsy Lang / Functions, Labels, and Loops](#paxsy-lang--functions-labels-and-loops)
- [Paxsy Lang / Preprocessor](#paxsy-lang--preprocessor)
- [Paxsy Lang / Coding Standard, Pl26v1](#paxsy-lang--coding-standard-pl26v1)
- [Compiler Error Codes](#compiler-error-codes)

---

# General Principles of Compiler Operation

A *compiler* is a specialized program that translates source code into processor instructions (commands).

# Compiler Architectural Model

A modern compiler is traditionally structured as a pipeline of seven main phases, each performing a strictly defined task. Let's examine them in detail.

- *Preprocessor*: Performs preliminary processing of the source text before compilation begins.
- *Lexical Analysis (Lexer)*: Breaks the input character stream into meaningful units — tokens.
- *Syntax Analysis (Parser)*: Checks the grammatical correctness of the program and builds an Abstract Syntax Tree (AST).
- *Semantic Analysis*: Checks the logical (meaning) correctness of the program based on its syntactic structure.
- *Intermediate Representation (IR) Generation*: Transforms the AST into a low-level but machine-independent representation.
- *Code Optimization*: Improves program characteristics (speed, size) without changing its semantics.
- *Machine Code Generation*: Translates the optimized IR into instructions for the target processor.

## Conclusion

A classic compiler is a multi-stage pipeline where each phase handles a specific aspect of translation. Omitting stages (as in Paxsy) simplifies implementation but imposes limitations on optimization and portability. Understanding this architecture is critically important for developing static analysis tools, programming languages, and optimizing compilers.

# Working with paxsy

Some compiler options you can use:

| Project Compilation Flag | |
|---|---|
| `--compile` or `-c` | |
| Ignore warnings during compilation<br>Use only with (`--compile` or `-c`) | `--ignore` or `-i` |
| Output all actions of each component to the console<br>Use only with (`--compile` or `-c`) | `--write` or `-w` |
| Create a log file with all actions of each component<br>Use only with (`--compile` or `-c`) | `--log` or `-l` |

To link one or more object files into a single executable file, enter the command:

```bash
$ paxsy -c output_file file1.o file2.o
```

# Paxsy Lang / Program Structure

## Statements

A program consists of a set of statements. Each statement performs a specific action. Each statement ends with a semicolon `;`.

```cpp
io::printfL("Hello, World!");
```

## Preprocessor Directives

In the example above, a string is printed to the console. To use console output, you must include the `inout` library at the beginning of the source file using the `using` directive.

```cpp
#using "inout"      // Include the inout library
```

The `using` and `include` directives are preprocessor directives. Each preprocessor directive is placed on a single line. Unlike regular statements which end with a semicolon, the end of a preprocessor directive is indicated by a newline. Furthermore, a directive must start with a hash sign `#`. The `inclib` (likely a typo for `using` or `include`) directive specifies which libraries to include at that point in the code, while the `include` directive specifies the inclusion of external files.

For a more detailed study of the preprocessor, refer to the chapter *Paxsy Lang / Preprocessor*.

## Entry Point

Every program starts its execution at the entry point — a label specified in the `go` preprocessor directive:

```cpp
#go .start

start:
    // Code
```

Functions and labels in the Paxsy language are considered the same thing, so we can use a function instead of a label:

```cpp
#go start()
func start(none) : Void {
    // Code
}
```

At the end of any program, we must terminate it correctly for each operating system. There is a method for this defined in the `simac` library:

```cpp
exit(0);
```

This function terminates program execution, returning control to the environment from which the program was launched.

The number `0` after the `exit` function indicates that the program executed successfully, without errors.

## Comments

Source code can contain comments. Comments help understand the program's purpose and what its various parts do. During compilation, comments are ignored and have no impact on the application's operation or its size.

There are two types of comments: *single-line* and *multi-line*.
A multi-line comment is enclosed between the symbols `/* comment text */`. It can span multiple lines:

```cpp
#using "inout"
#go start()
/*
 * Definition of the start function
 * Prints the message "Hello, World!" to the screen
 */
 func start(none) : Void {
    io::printL("Hello, World!");
    exit(0);
}
```

A single-line comment is placed on one line after a double slash `// comment text`:

```cpp
#using "inout"                      // Include the inout library
#go start()                         // Initialize the start entry point

func start(none) : Void {           // Define the start function
    io::printL("Hello, World!");    // Print a string to the screen
    exit(0);                        // Terminate the program
}                                   // End of function
```

## Compilation

Creating an executable file from source code consists of two global stages:
- The preprocessor processes all preprocessor directives.
- The compiler processes each source code file and creates an object file from it, which contains machine code. For example, code might be spread across multiple source files, and a separate object file is created for each.

# Paxsy Lang / Data Types

Typing in paxsy-lang is a fundamental concept that determines how the program works with data types. The language uses static, nominative, and predominantly strong typing.

- `Int` — Integer type.

Stores whole numbers.

```cpp
var apples : Int = 10;
```

- `Real` — Floating-point number.

Uses the *IEEE 754* format. Stores *approximate* values.

```cpp
var pi : Real = 3.14159;
var speed : Real = 120.5;
```

- `Char` — Character.

Stores a single character from the ASCII character set.

```cpp
var letter : Char = 'A';
var newline : Char = '\n';
```

- `Void` — Absence of type.

Indicates that a value does not convert to a specific data type.

```cpp
var value : Void = 4; // Note: Assigning a value to Void might be illogical

func Function() : Void {
    // return 0; // Usually, Void functions shouldn't return a value
}
```

- `Bool` — Boolean values.

Stores logical values `true` or `false`.

\* _Note: Included via the standard `bool` library_

```cpp
#using "bool"

var isReady : Bool = true;
var isEmpty : Bool = false;
var x : Int = isReady;  // x = 1 (implicit conversion)
```

- `Str` — String.

Stores a string, a sequence of characters.

\* _Note: Included via the standard `string` library_

```cpp
#using "string"

var msg : Str = "Hello, World!";
```

- `Nil` — Empty type.

Cannot store any data; the type occupies no memory.

\* _Note: Included via the standard `type` library_

```cpp
#using "type"

func write(var msg : Str) : Nil {
    io::print("Hello, World!");
}

func pow(var num) : Nil {
    return num * num;   // ERROR: Cannot use return with Nil type
}
```

## Modifiers

*Modifiers* are keywords that alter the behavior or characteristics of data types, variables, methods, and classes. They provide control over scope, lifetime, and other aspects.

Understanding modifiers is critical for writing correct, safe, and efficient code. They are the foundation of principles like encapsulation, polymorphism, and resource management.

### const

The value cannot be changed after initialization.

```cpp
var MAX_SIZE : const Int = 100;
// MAX_SIZE = 200; // ERROR
```

### fixed

Indicates that the value of a variable or function *must be computable at compile time*. Allows their use where the compiler requires a constant (array size, templates).

```cpp
func square(var x : Int) : fixed Int => return x * x;
var SIZE : fixed Int = square(5);   // 25 Computed at compile time

var matrix[SIZE] : Int;           // Array of 25 elements
// int arr[SIZE]; // Array of 25 elements
```

### static

A variable retains its value between function calls. Created once.

```cpp
func counter() {
    static int count = 0;   // Initialized once!
    count++;
    // std::cout << count << " "; // Assuming standard output
    io::print(count, " ");
}

counter();                  // 1
counter();                  // 2
counter();                  // 3
```

At file scope (global variable): makes a variable or function visible *only within the current compilation module*. Removes external linkage.

```cpp
// File.px
static int localHelper = 5; // Not visible in other files
```

Inside a class, a variable becomes common to all objects of the class (a single instance).

```cpp
class MyClass {
    var sharedCounter : public static Int = 0;
    
    func printCounter() : public static Void =>
        io::print(sharedCounter);
    
    obj a : MyClass;
    a::sharedCounter = 5;
    io::print(a::sharedCounter);
    MyClass::printCounter();
}
```

### extern

Declares a variable or function but *does not define* it.

```cpp
// File.hp
var globalCounter : extern Int; // Declaration
// File.px
var globalCounter : Int = 10;   // Definition
```

## Access Modifiers

Access modifiers determine which members of a class are accessible to other classes and functions.

Paxsy lang has three main access modifiers that regulate the visibility of classes, structures, and methods. They ensure encapsulation and code safety by defining where elements can be accessed from.

### Public
Elements with the `public` modifier are accessible from anywhere in the program, regardless of package or class.
This is the maximum access level, suitable for public methods.

### Protected
`Protected` allows access within the same package and in subclasses (even from other packages).
Useful for inheritance when a base class provides methods to descendants.

### Private
`Private` restricts access solely to within the declaring class.
Used to hide internal implementation and protect data.

## Memory

We can specify the size of memory allocated for a data type. To do this, specify the number of bytes to allocate in angle brackets to the right of the type:

```cpp
var num : Int<1>; // Can store values from 0 to 255 (if unsigned) or -128 to 127 (if signed)
```

By default, memory for a type is allocated according to the table:

| Type | Size (bytes) |
|---|---|
| Int | 2 |
| Real| 4 |
| Char| 1 |
| Void| 1 |
| Bool| 1 |
| Str | 1 (likely a pointer or handle) |
| Nil | 0 |

The size specifier can be a variable:

```cpp
var size : Int<1> = 10;
var num : Real<size>; // Declares a Real requiring 'size' bytes? This might be implementation-defined.
```

## References

A *reference* is an alternative name for an already existing variable. It is not a separate object in memory, but merely another way to access the same memory location.

A reference must be initialized upon declaration and cannot be changed later to refer to something else, nor can it be null.

```cpp
func start(none) {
    var original : Int = 93;
    var ref : &Int = original;  // ref is a reference to original
    
    ref = 100;                  // original = 100
    
    var ref2 : &Int;            // ERROR: Reference must be initialized
}
```

References can refer to temporary objects (rvalues) and prevent modification of the value.

```cpp
var ref1 : const &Int = 10; // OK, const reference binds to temporary
var x : Int = 5;
var ref2 : const &Int = x;
// ref2 = 20;       // ERROR: Cannot modify through const reference
```

Intended for implementing move semantics (rvalue references).

```cpp
var rref : &&Int = 10;   // OK for rvalue reference
rref = 20;               // Can modify
```

Passing parameters by reference in functions avoids copying and allows modifying the original objects.

```cpp
func swap(var a : &Int, var b : &Int) {
    // Assuming tuple assignment syntax: {a, b} = {b, a};
    var temp = a;
    a = b;
    b = temp;
}

func start() {
    var x : Int = 5;
    var y : Int = 10;
    swap(x, y);
    
    exit(0);
    return;
}
```

Returning by reference avoids copying on return, but care must be taken with the lifetime of the object.

```cpp
func getElement
    ( var arr[] : &Int // Array reference? Or reference to Int?
    , var index : Int // Assuming Size is Int
) : &Int {
    return arr[index];
};

func start() {
    var nums[] = {1, 2, 3};
    getElement(nums, 1) = 42;
    
    exit(0);
    return;
}
```

## Pointers

A *pointer* is a variable that stores the *memory address* of another variable (or object).

To indicate that a variable is a pointer, we can specify the `@` symbol before the type.

```cpp
var value : Int = 42;       // Ordinary variable
var ptr : @Int = &value;    // ptr — pointer to Int, stores the address of value
```

A pointer can point to nothing (like a "null reference"). Use `null` for this.

```cpp
var ptr : @Int = null;
if (ptr != null) =>
    @ptr = 5;   // Safe check before dereferencing
// @ptr = 5;    // ERROR: Dereferencing null - undefined behavior
```

Pointers can be incremented/decremented. The change is by the *size of the type* in bytes.

```cpp
var arr[3] : Int<1> = { 10, 20, 30 };
var ptr : @Int = arr;   // ptr points to arr[0] = 10

ptr++;                  // Advance pointer by 1 byte (size of Int<1>), now points to 20
ptr += 2;               // Advance pointer by 2 bytes (2 * size of Int<1>), now points to 30 + ??? potentially out of bounds
```

In most contexts, the name of an array is implicitly converted to a pointer to its first element.

```cpp
var arr[5] : Int = { 1, 2, 3, 4, 5 };
var ptr : @Int = arr;       // Equivalent to int* p = &arr[0];

var i : Int<1> = 0;
while (i < 5) {
    io::printL( @(arr + i) ); // Works via pointer arithmetic (dereference after addition)
    i++;
}
```

You can create pointers that point to other pointers.

```cpp
var value : Int<1> = 42;
var ptr : @Int = &value;
var ptr_to_ptr : @@Int = &ptr; // Pointer to pointer to Int, value = 42
```

Passing by pointer:

```cpp
func increment(var ptr : @Int) {
    (@ptr)++;       // Modify the value of the variable "outside"
}

func start() {
    var a : Int = 5;
    increment(&a);  // Pass the address
}
```

A function receives a pointer to the first element.

```cpp
func printArray(var arr : const @Int, var size : Int) {
    var i : Int = 0;
    while (i < size) {
        io::printL(arr[i]); // arr[i] is equivalent to *(arr + i)
        i++;
    }
}
```

There are several variants, it's important to distinguish them:

```cpp
var a : Int = 10;
var b : Int = 20;
var ptr1 : const @Int = &a; // Pointer to const Int. Cannot change the value via pointer, can change address.
// @ptr1 = 30;  // ERROR
ptr1 = &b;      // OK

var ptr2 : @Int = &a; // Mutable pointer to mutable Int. Can change both address and value.
@ptr2 = 30;                 // OK
ptr2 = &b;                 // OK

var ptr3 : const @Int = &a; // Actually, this is a mutable pointer to const Int. Let's clarify:
// const @Int -> pointer to const Int (can change pointer, cannot change value via pointer)
// @const Int -> const pointer to Int (cannot change pointer, can change value via pointer)
// const @const Int -> const pointer to const Int (cannot change either)

// Standard interpretation often uses placement relative to * or @.
// Based on the text, it seems `const @Int` means the pointer itself is const? Let's reinterpret based on common C++ analogy and the provided examples:

// var ptr1 : const @Int = &a;  // Equivalent to int* const? Or const int*?
// The text says: "Адрес менять нельзя, значение — можно." -> "Address cannot be changed, value can." -> This is a const pointer to non-const. So `const @Int` likely means the pointer (address) is const.
// var ptr2 : @const Int? Not shown.

// Let's define based on likely interpretation (using @ as the pointer modifier):

var a : Int = 10;
var b : Int = 20;

// 1. Pointer to const data (cannot change data via pointer, can change pointer)
var ptr_to_const : @const Int = &a;
// *ptr_to_const = 30; // ERROR
ptr_to_const = &b;      // OK

// 2. Const pointer to mutable data (cannot change pointer, can change data)
var const_ptr : const @Int = &a;
*const_ptr = 30;        // OK
// const_ptr = &b;      // ERROR

// 3. Const pointer to const data (cannot change either)
var const_ptr_to_const : const @const Int = &a;
// *const_ptr_to_const = 30; // ERROR
// const_ptr_to_const = &b;   // ERROR

// The examples in the original text seem confused. This interpretation aligns with standard practice.
```

# Paxsy Lang / Containers

Any data is stored in containers. Each container type has different methods of data storage.

## Variables

A *variable* is a memory area that can be allocated either on the stack or on the heap. Variables allow storing and manipulating data during program execution.

### Working with Variables

To declare a variable, one of the keywords is used:

- `var` — variable is placed on the stack;
- `let` — variable is placed on the heap.

The keyword is followed by the variable name:

```cpp
var number1;
let number2;
```

After declaration, the variable is called by its name:

```cpp
var number;     // init var
number;         // call var (accessing its value, likely a no-op here)
```

To assign a value to a variable, use the equals sign (`=`) followed by the desired value:

```cpp
var number = 0;
number = 10;
```

Variables can be used in any mathematical operations:

```cpp
number = 10 * 5;
```

For convenience, shorthand operations allow assigning the result of a computation involving the variable itself:

```cpp
number += 5;    // number = number + 5;
```

When declaring a variable, its data type can be explicitly specified. In this case, the variable will only store values in the given format:

```cpp
var number : Char = 100;    // 'd' (ASCII code 100)
number += 2;                // 'f' (ASCII code 102)
```

## Arrays and Lists

*Arrays* are an ordered set of variables stored sequentially in memory (on the stack). All elements of an array have the same type and are accessed by index.

*Singly Linked List* is a data structure where elements are distributed in dynamic memory (on the heap). Each element contains a value and a pointer to the next (right) element of the list.

*Doubly Linked List* extends the singly linked list: each element additionally contains a pointer to the previous (left) element, allowing traversal in both directions.

### Working with Arrays / Lists

To declare an array/list, use square brackets after the variable name.

Use the keyword `let` for a list (heap-allocated).
Use the keyword `var` for an array (stack-allocated).

Square brackets `[]` must be specified after the structure name:

```cpp
var numbers1[] : unsigned Int<2>?; // Syntax unclear: perhaps `var numbers1[10] : Int<2>;`
let numbers2[] : unsigned Int<2>?; // The original "unsigned 10Int<2>" seems malformed.
```

In the square brackets, an arbitrary integer number / variable can be specified to indicate the number of elements:

```cpp
var numbers[10]; // Array of 10 Ints (default size?)
```

If the size is not specified in brackets, it is determined by the number of elements in the curly braces during initialization.

When accessing an array/list without square brackets, a pointer to the first element is returned (in most contexts).

Element values can be specified in curly braces:

```cpp
var numbers[8] = { 1, 2, 3, 4, 5, 6, 7 }; // Last element (index 7) is uninitialized? Size 8, only 7 values provided.
```

\* _Note: The number of initializing values must not exceed the declared size._

## Structures and Classes

*Structures* serve to group related data. All fields of a structure are stored inside curly braces.

*Classes*, in addition to storing data, support encapsulation, inheritance, and methods. When defining class fields, access modifiers must be specified — otherwise, `public` is applied by default.

### Working with Structures / Classes

Keywords used for declaration:
- `struct` — denotes a structure container
- `class` — denotes a class container

To create a structure/class, specify the keyword `struct` or `class`.

```cpp
struct MyStruct;
class  MyClass(); // Parentheses might be optional or for base classes
```

All container arguments (fields/methods) are stored inside curly braces. For a class, it's important to specify access modifiers for arguments; otherwise, `public` is used by default.

```cpp
struct MyStruct {
    var arg1 : Int;
    var arg2 : Int;
};

class MyClass() { // Possibly base class list
    var arg1 : Int;             // public (default)
    var arg2 : public   Int;    // public (explicit)
    var arg3 : private  Int;    // private
    var arg4 : protected Int;   // protected
    
    func setter(var _arg2) : private Void { // Private method
        arg2 = _arg2;
    }
};
```

Modifiers determine where class fields and methods can be accessed from:
- `public` — allows working with the argument from any point in the code.
- `private` — allows working with the argument only within the class itself.
- `protected` — allows working with the argument only within the class or from derived classes.

To access an argument from a structure/class, specify their name, followed by `->` for a structure, or `::` for a class, and then the argument name:

```cpp
MyStruct->arg1 = 5; // Assuming 'obj' instance named MyStruct? Or type name used as instance? Unclear.

MyClass::arg1 = 5; // Accessing static member? Or via object? Syntax ambiguous.
MyClass::setter(5);     // arg2 = 5
```

Structures and classes can have all their parameters set at once using curly braces (likely aggregate initialization):

```cpp
MyClass obj = { 5, 7, 10, "Hello" }; // Assuming appropriate fields exist
```

Classes can inherit fields and methods from other classes. To specify the parent class, its name is indicated in parentheses after the child class name.

```cpp
class MainClass() {
    var arg : protected Void; // Field of type Void? Unusual.
};

class Children(MainClass); // Children inherits from MainClass

// Children::arg = 5; // Accessing inherited protected member? Scope depends on context.
```

## Objects

An *object* is an instance of a class/structure.

To declare an object, use the keyword `obj`.

After declaration, you can work with the elements of the class/structure on which the object was based:

```cpp
obj children1 : Human;
children1::age = 7;
children1::name = "Adam";

obj children2 : Human;
children2 = {12, "Tom"}; // Aggregate initialization
```

# Paxsy Lang / Conditional Constructs

Conditional constructs allow executing different blocks of code depending on the truth value of certain conditions.

## The if / else Construct

The `if … else` construct checks the truth value of a given condition and executes the corresponding block of code based on the result.

```cpp
if (<condition>) {
    <statements>
} else if (<condition>) {
    <statements>
} else {
    <statements>
}
```

- `if` — starts checking the first condition.
- `else` — executes code if none of the previous conditions were true.
- `elif` — a macro defined in the `basetools` library; the macro is `else if`.

```cpp
var n : Int = zero; // Assuming 'zero' is defined
// ...
if (num > 10) {
    num = 10;
} elif (num < 0) {
    num = 0;
}
```

If only one statement needs to be executed in a block, the symbol `=>` can be used instead of curly braces `{}`.

```cpp
var n : Int = zero;
// ...
if (num > 10) => num = 10;
else if (num < 0) => num = 0;
else => io::printL("A number from 1 to 10");
```

## Logical Operators

Conditions can include logical operators:
- `and` — logical AND;

| A | B | A and B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | **1** | 0 |
| **1** | 0 | 0 |
| **1** | **1** | **1** |

- `or` — logical OR;

| A | B | A or B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | **1** | **1** |
| **1** | 0 | **1** |
| **1** | **1** | **1** |

```cpp
if (num > 0 and num <= 10) =>
    io::printL("A number from 1 to 10");
```

## match-case

The `match-case` construct is included via the external "match" library.

`match-case` allows comparing an expression against a set of possible values and executing the corresponding block of code. It is convenient when you need to check many discrete options.

```cpp
match(num) {
    case(1) {
        <statements>
    }
    case(2) {
        <statements>
    }
    // ...
    def {
        <statements>
    }
}
```

`case(<value>)` — a block executed if the expression equals the specified value.
`def` — a block executed if none of the `case` blocks matched.

```cpp
var num : Int = 3;

match(num) {
    case(1) => io::printL("Monday");
    case(2) => io::printL("Tuesday");
    case(3) => io::printL("Wednesday");
    case(4) => io::printL("Thursday");
    case(5) => io::printL("Friday");
    case(6) => io::printL("Saturday");
    case(7) => io::printL("Sunday");
    def => io::printL("Incorrect day of the week");
}
```

# Paxsy Lang / Functions, Labels, and Loops

The structuring of executable code is based on functions, labels, and loops — three interrelated mechanisms that implement flow control through jumps and repetitions.

## Loops

*Loops* allow executing a set of statements multiple times as long as a certain condition holds true.

\* _Note: Loops are only available in the `cyclic` library_

### while

The `while` loop has the following definition:

```cpp
while (<condition>) {
    <statements>
}
```

The loop checks the condition at the beginning. If it's true, it executes the statements inside.

```cpp
#using "_zero" // Likely defines 'zero'
#using "inout"
#using "cyclic"
#go start()

func start(none) : Void {
    var i : Int<1> = zero;
    
    while (i < 10) {
        io::printL(i);
        i++;
    }
}
```

### do..while

In the `do..while` loop, the loop code is executed first, and then the condition is checked in the `while` statement. As long as this condition is true (non-zero), the loop repeats.

```cpp
do {
    <statements>
} while(<condition>);
```

Example:

```cpp
#using "inout"
#using "cyclic"
#go start()

func start(none) : Void {
    var i : Int<1> = 6;
    do {
        io::printL(i);
        i--;
    } while (i > 0);
}
```

The `do` loop guarantees at least one execution of the statements, even if the condition in the `while` statement is false before the first execution.

### Loop Control Statements

The `break` statement forcibly terminates the loop and exits it:

```cpp
while(1) {
    io::printL(i, " * ", i, " = ",  i * i);
    i++;
    if (i > 5) => break;
}
```

The `continue` statement jumps to the next iteration:

```cpp
#using "_zero"
#using "inout"
#using "cyclic"
#go start()

func start(none) : Void {
    var result : Int = zero;
    
    var i : Int = zero;
    while (i < 10) {
        if (i % 2 == 0) => {
            i++; // Important: increment before continue to avoid infinite loop
            continue;
        }
        result += i;
        i++;
    }
    io::printL("result = ", result);  // 25 (1+3+5+7+9)
    exit(0);
}
```

## Functions

A *function* is an independent, named block of code with parameters and a return value, designed for multiple calls.

```cpp
func <function_name>(<parameters>) : <return_type> {
    <function_body>
}
```

Example usage:

```cpp
var i : Int = 0;

.label:
if (i < 10) {
    io::printL("Hello, World!");
    i++;
    jump .label;
}
```

The example above shows a simple loop created using labels.

We can repeat the same action by replacing the label-based condition with a loop, but in fact, a loop is also based on labels:

```cpp
var i : Int = 0;

while (i < 10) {
    io::printL("Hello, World!");
    i++;
}
```

Labels are the foundation of any looping code and serve as the basis for functions and loops.

A function starts with the keyword `func`, followed by the *function name* for calling it.

After the function name, parameters are listed in parentheses. A function may have no parameters, in which case empty parentheses are specified.

At the end, the function's return type is specified. If the function does not return any value, the type may be omitted (defaulting to `Void`?).

```cpp
func hello() { // Implicitly returns Void
    io::printL("Hello, World!");
}
```

### Calling a Function

To execute a function, it must be called. A function call is made in the form:

```cpp
<function_name>(<arguments>);
```

After the function name, parentheses are specified, listing the arguments — values for the function's parameters.

```cpp
#using "inout"
#go start()

func add(var num1 : Int<1>, var num2 : Int<1>) : Int<1> {
    return num1 + num2;
}

func start(none) : Void {
    io::printL( add(1, 2) ); // Corrected: removed 'i', likely a typo
    exit(0);
}
```

### Function Prototype

The compiler must know about a function before it is called. Therefore, a function call must occur after its definition, as in the case above. If, for example, we call first and define later, we will get an error at compile time, as in the following case:

```cpp
#using "inout"
#go start()

func start(none) : Void {
    io::printL( add(1, 2) ); // ERROR: add not declared yet
    exit(0);
}

func add(var num1 : Int<1>, var num2 : Int<1>) : Int<1> {
    return num1 + num2;
}
```

A function description is also called a prototype. The formal definition of a prototype looks like this:

```cpp
func <function_name>(<parameters>) : <return_type>;
```

This is essentially the function header. That is, for the `add` function, the prototype would look like this:

```cpp
func add(var num1 : Int<1>, var num2 : Int<1>) : Int; // Return type Int (size unspecified)
```

Applying the function prototype:

```cpp
#using "inout"
#go start()

func add(var num1 : Int<1>, var num2 : Int<1>) : Int; // Prototype

func start(none) : Void {
    io::printL( add(1, 2) ); // OK, now the compiler knows about add
    exit(0);
}

func add(var num1 : Int<1>, var num2 : Int<1>) : Int<1> { // Definition
    return num1 + num2;
}
```

## Labels

A *label* is an identifier that marks a specific place in the code.

A label is declared using a dot `.` and placed on a separate line before a statement. Label definition syntax:

```cpp
.<label_name>:
<statements>
```

### The jump Statement

The `jump` statement performs an unconditional transfer of control to the specified label (or pointer). This allows managing the program's execution flow by redirecting it to the desired point in the code.

Below is an example of a simple loop created using labels:

```cpp
var i : Int = 0;

.label:
if (i < 10) {
    io::printL("Hello, World!");
    i++;
    jump .label;
}
```

In this example:
- `.label` — the label marking the return point;
- `jump .label` — the statement that returns execution to the `.label` label as long as the condition `i < 10` is true.

We can repeat the same action by replacing the label-based condition with a loop, but in fact, a loop is also implemented using labels internally:

```cpp
var i : Int = 0;

while (i < 10) {
    io::printL("Hello, World!");
    i++;
}
```

Besides jumping by label name, the `jump` statement can use a pointer (memory address) to return to a certain point in the code:

```cpp
jump @ptr;
```

Here, `@ptr` is a pointer containing the address where program execution should continue.

### Entry Point

Functions fundamentally work with labels, and we can refer to any function as if it were a label.

In the `go` preprocessor directive, we set the label to which the jump is made as the first action of the program:

```cpp
#go .label

.label:
// code
```

# Paxsy Lang / Preprocessor

The preprocessor is a stage of source code processing that occurs *before compilation*. It works with the program's text, performing substitutions, file inclusions, and conditional compilation according to its *directives*.

## Basic Principles:
- Directives start with the `#` (hash) symbol.
- A directive must occupy a single line (except for exceptions with `\` for line continuation).
- The preprocessor does not know the language syntax — it works with plain text.

## Main Preprocessor Directives

### File Inclusion \#include

Replaces the directive line with the contents of the specified file. This is the foundation of modularity.

```cpp
#using "inout"      // includes the file inout.hp from the library path (/usr/lib/paxsy/lncl/inout.hp typically)
#include "file.hp"  // includes the file file.hp from the relative path ./file.hp
```

The `using` directive differs from `include` in that the former includes a file relative to the library directory (which varies by OS), while `include` includes it relative to the current file's path.

### Defining Macros \#define

The directive allows defining a macro — a piece of text with a given name. When the preprocessor encounters the macro name in the code, it replaces it with the corresponding text.

```cpp
#define <macro> <text>
```

Example:

```cpp
#define PI 3.14159

var num : Real = PI; // Becomes: var num : Real = 3.14159;
```

We can define arguments for a macro, written in parentheses after the *macro name*:

```cpp
#define MAX(num1, num2) \
    if ((num1) > (num2)) => (num1); \
    else => (num2); \
```

### Undefining a Macro \#undef

Removes a previously defined macro.

```cpp
#undef PI
// Now PI is not defined
```

### Conditional Compilation (\#ifdef, \#ifndef, \#if, \#elif, \#else, \#endif)

Allows compiling code based on conditions. *Extremely important* for:
- Header include guards:

```cpp
// my_header.h
#ifndef MY_HEADER_H
#define MY_HEADER_H
// Header content...
#endif // MY_HEADER_H
```

- Debug code:

```cpp
#ifdef DEBUG
    io::printL("Value X: ", x);
#endif
```

- Cross-platform code:

```cpp
#if defined(__WIN__)
    // Code for Windows
#elif defined(__LINUX__)
    // Code for Linux
#endif
```

### Entry Point \#go

The program starts processing code from the `#go` directive. At program startup, it performs a jump to the specified label.

`#go` is the program's *entry point*. If the directive is not set in the code, the program will not start execution.

```cpp
#go start_function() // Jumps to the function start_function
```

### Generating Compilation Errors \#error

Forcibly stops compilation with an error message.

```cpp
#if !defined(__unix__)
    #error "This program only supports Unix-like systems"
#endif
```

### Changing Line Number and Filename \#line

Changes the information the compiler passes to error messages. Rarely used, mainly by code generators.

```cpp
#line 100 "my_file.px"
// The next line will be considered line 100 of file "my_file.px"
```

### Predefined Macros

The preprocessor itself defines useful macros:

```cpp
__unix__                // Unix-like OS is defined (includes __BSD__, __LINUX__, __GNU__)
__linux__               // Linux OS is defined
__bsd__                 // BSD OS is defined - Berkeley Software Distribution
__win__                 // Windows OS is defined
__dos__                 // DOS OS is defined (msDOS, pcDOS, ...)
__apple__               // Apple OS is defined (macOS, iOS, iPadOS, TVOS, VisionOS, ...)
__gnu__                 // GNU OS is defined (Gnu Not Unix)

__file__                // Contains the current filename
__time__                // Contains compilation time
__date__                // Contains compilation date

__bits__                // Processor bitness (e.g., 32, 64)
__cpu__                 // Processor series (8086, 80386, ...)

__arch_x86__            // Intel x86 processor architecture
__arch_x86_64__         // Intel x86-64 processor architecture
__arch_amd64__          // AMD64 processor architecture
__arch_arm__            // ARM processor architecture
```

# Paxsy Lang / Coding Standard, Pl26v1

## General Principles

Code should be understandable to a developer who did not participate in its writing.
- The formatting style must be consistent throughout the entire project.
- Preference is given to English vocabulary for identifiers and comments.
- Syntactic constructs must follow the Paxsy lang language specification.

## Choosing and Writing Identifiers

### Case and Notation

Identifiers for constants and macro definitions are recommended to be written in uppercase letters:

```cpp
#define PI (3.14)

var NUMBER : const Int = 5;
var compile_data[] : Int = (Int)__COMPILE_DATA__; // Casting __COMPILE_DATA__? Unclear.
```

### Naming Styles

Three variants for writing multi-word identifiers are allowed. The chosen style is fixed in the project and applied uniformly.

1. All letters in the identifier are lowercase; the underscore `_` is used to separate words.

```cpp
#using "arg" // Unclear library
var cnt_node : Int;         // Node count

/* Delete node with number i from the node list */
func delete_node(var node : @VLS, var i : Int);
```

2. In identifiers, each constituent word starts with a capital letter; the rest are lowercase (PascalCase).

```cpp
#using "arg"
var CntNode : Int;          // Node count

/* Delete node with number i from the node list */
func DeleteNode(var Node : @VLS, var I : Int);
```

3. Similar to *2*, except the first letter of the identifier is lowercase (camelCase).

```cpp
#using "arg"
var cntNode : Int;          // Node count

/* Delete node with number i from the node list */
func deleteNode(var node : @VLS, var i : Int);
```

## Comments

### Language and Content
- Comments are written in English or a language understandable to the entire team.
- The content should explain the essence of the operation, not be a literal translation of the code.
- Avoid redundancy: a comment should not state the obvious.

### Comment Types

There are 2 types of comments: single-line and multi-line. The first type is used to explain a single line, the second for describing code blocks or preconditions:

```cpp
/*
 * Loop prints the string "Hello, World!" 5 times.
 * Uses a system call signal with parameters:
 *   - output descriptor (1)
 *   - string length (13)
 */
 var i : Int = zero;
 while (i < 5) {
    signal(1, 1, "Hello, World!", 13); // Print string to screen
    i++;
 }
```

### Function and Prototype Specification

For every user-defined function, a specification should be provided as a comment containing the following information:
1. The function's purpose;
2. Description of the semantics of value parameters (passed by value), if not obvious;
3. Description of the semantics of variable parameters (passed by reference), if not obvious.
4. Description of the semantics of the return value, if not obvious.

Examples:

5. Semantics of parameters and return value are obvious:

```cpp
/*
 * Returns 1 if the year is a leap year
 */
 func is_leap_year(var year : Int) : Int
```

6. Semantics of parameters are obvious, semantics of the return value are not obvious:

```cpp
/*
 * Returns the day of the week for the date `d/m/y`
 * year `y` must be in the range `1984...4902`
 * result: SUN = 0, MON = 1, TUE = 2, ..., SAT = 6
 */
func day_of_week(var d : Int, var m : Int, var y : Int) : Int
```

7. Semantics of parameters and return value are not obvious:

```cpp
#define MAXN (10)

/*
 * Solves a system of linear algebraic equations
 * using the Gaussian elimination method.
 * Input data:
 * a   -- coefficient matrix of the system;
 * b   -- column of constant terms of the system;
 * eps -- calculation precision.
 * Output data:
 * x            -- solution vector;
 * has_solution -- flag set to 1 if a solution exists,
 *                 and to 0 in all other cases;
 * num_of_roots -- number of roots in the system solution, can be:
 *                 0      -- if no solution exists,
 *                 MAXN   -- if a unique solution exists,
 *                 MAXINT -- if an infinite number of solutions exist;
 * det          -- determinant of matrix a;
 * afor_reverse -- lower triangular matrix obtained from a during
 *                 the forward elimination phase of the Gaussian algorithm;
 * bfor_reverse -- column of constant terms obtained from b during
 *                 the forward elimination phase of the Gaussian algorithm.
 */
func gauss
    ( var a[MAXN * 2] : Real<1> // Size might be MAXN*2? Confusing
    , var b[MAXN] : Real<1>
    , var eps : Real<1>
    , var x[MAXN] : Real<1>
    , var has_solution : @Int<1>
    , var num_of_roots : @Int<1>
    , var det : @Real<2>
    , var afor_reverse[MAXN] : @Real<1> // Passing arrays by pointer?
    , var bfor_reverse[MAXN * 2] : @Real<2>
) : Real<2> // Returns something? Maybe determinant or status?
```

\* _Note:
If a function implements a computational method (e.g., finding area using the trapezoidal rule, finding function minimum using Newton's method, etc.), it is recommended to place a comment in the function body with a brief description of the method, or a reference to the source describing the method._

### Program File Specification

A program file should begin with a specification in the form of a comment containing the following information:
- File identification (name);
- Author's surname and copyright or legal name of the organization;
- File creation date;
- Programming language version and notes on compiling the program file in other language versions (if required);
- Purpose of the program file;

Example:

```cpp
/* ***************************
 * Author: Artem I.D.
 * Date:      20/11/2025
 * Lang:      Paxsy lang, Pl26v1
 * Purpose:   [Describe the purpose here]
 * ***************************/
```

## Code Readability Conventions

### Indentation (The "Staircase")

Indentation should reflect the structural nesting of language constructs. An indent of at least 2 and no more than 8 spaces is recommended. The chosen indentation must be adhered to throughout the entire program text. Rules for writing constructs (K&R style):

1. if - else

```cpp
if (<condition>) {
    <statements>
} else if (<condition>) {
    <statements>
} else {
    <statements>
}

if (<condition>) => <statement>
else if (<condition>) => <statement>
else => <statement>
```

2. Function Definition

```cpp
func <function_name>(<parameter_list>) : <type> {
    <statements>
}
```

### Recommendations

Program line length should not exceed the screen width (80 characters). Statements longer than 80 characters should be broken into logical parts, which are always significantly shorter than the original line, and placed with an indent to the right. The same applies to function headers with long argument lists and long string constants. For example:

```cpp
#using "math"
#using "locale"
#using "inout"

locale::globalset("ru_RU.UTF-8", "UTF-8"); // Setting locale

func function
    ( var param1 : Real
    , var param2 : Real
    , var param3 : Real
    , var param4 : Real
) : Real {
    var result : Real;

    result
        = param1
        + mth::sqrt(param2)
        - param3
        + mth::pow(param3, param4)
        * mth::cos(param4);
    io::print
        ( "Attention! This is a long output with 5 parameters: "
        , "1st parameter = "
        , param1
        , '\n'

        , "2nd parameter = "
        , param2
        , '\n'

        , "3rd parameter = "
        , param3
        , '\n'

        , "4th parameter = "
        , param4
        , '\n'
        , "result: "
        , result
        , '\n'
    );
}
```

It is recommended to put one space `" "` after a comma `","` when listing identifiers. For example:

```cpp
var a : Real<8> = (Real)2; // Casting literal 2 to Real
var b : Real<8> = (Real)2;

io::print
    ( "Sum: "
    , a + b
    , ". "
    , "Difference: ", a - b
);
```

# Compiler Error Codes

Error codes consist of 4 hexadecimal digits: **XXYY**, where:

- **XX** - error category
- **YY** - error identifier within the category

Category **7A**: Syntax Errors

Category **E0**: Lexer Errors

Category **A4**: Semantic Errors

Category **4C**: Preprocessor Errors

Category **FF**: Compilation Errors (General)

Category **6B**: Memory Errors

Category **23**: Runtime Errors

Category **82**: I/O Errors

Category **89**: Input Flags Errors

---

### **Code: 7A00**

*Description:*

General syntax error

**Causes and possible consequences:**
- An undefined syntax error, used as a general code

**Resolution:**
- Check the syntax of the construct according to the paxsy-lang specification

---

### **Code: 7A01**

*Description:*

Unexpected token

**Causes and possible consequences:**
- A token was encountered that does not match the current grammatical context

**Resolution:**
- Check the correct placement of operators
- Ensure keywords are correct
- Check for matching opening and closing symbols

---

### **Code: 7A02**

*Description:*

Unexpected end of file

**Causes and possible consequences:**
- The file ended in the middle of a construct

**Resolution:**
- Check for closing brackets, quotes
- Ensure all expressions are complete

---

### **Code: 7A03**

*Description:*

Invalid character

**Causes and possible consequences:**
- A character not allowed in the current context was encountered

**Resolution:**
- Remove or escape the invalid character

---

### **Code: 7A04**

*Description:*

Missing semicolon

**Causes and possible consequences:**
- A terminating semicolon is missing, causing ambiguity in statement boundaries

**Resolution:**
- Add `;` at the end of the statement

---

### **Code: 7A05**

*Description:*

Invalid expression

**Causes and possible consequences:**
- The construct does not match the language grammar

**Resolution:**
- Rewrite the expression according to the syntax

---

### **Code: 7A06**

*Description:*

Unclosed quote

**Causes and possible consequences:**
- Missing closing quote for a string literal

**Resolution:**
- Add a closing quote

---

### **Code: 7A07**

*Description:*

Mismatched parentheses/brackets

**Causes and possible consequences:**
- The number of opening and closing parentheses/brackets does not match

**Resolution:**
- Check the balance of parentheses/brackets

---

### **Code: E001**

*Description:*

Invalid number

**Causes and possible consequences:**
- Incorrect format of a numeric literal
- Exceeds the allowed range
- Invalid characters in the number

**Resolution:**
- Check the number format (integer/real)
- Ensure only allowed characters are used
- Check the number's size/range

---

### **Code: E002**

*Description:*

Invalid escape sequence

**Causes and possible consequences:**
- An incorrect or unknown escape sequence in a string

**Resolution:**
- Correct the escape sequence according to the specification

---

### **Code: E003**

*Description:*

Unclosed string

**Causes and possible consequences:**
- A string literal continues to the end of the line/file without a closing quote

**Resolution:**
- Close the string with a quote

---

### **Code: E004**

*Description:*

Unknown character

**Causes and possible consequences:**
- The character does not match any token category of the language

**Resolution:**
- Remove or replace the character, or add its support to the lexer

---

### **Code: A400**

*Description:*

Type mismatch

**Causes and possible consequences:**
- An operation is applied to operands of incompatible types

**Resolution:**
- Cast types to compatible ones or change the operation

---

### **Code: A401**

*Description:*

Invalid cast

**Causes and possible consequences:**
- Attempt to cast between different (incompatible) types

**Resolution:**
- Use explicit casting or change the types

---

### **Code: A402**

*Description:*

Undefined variable

**Causes and possible consequences:**
- Using a variable without prior declaration

**Resolution:**
- Declare the variable before use

---

### **Code: A403**

*Description:*

Invalid operation

**Causes and possible consequences:**
- Operation not supported for the given type

**Resolution:**
- Use operations supported by the type

---

### **Code: A404**

*Description:*

Redeclaration

**Causes and possible consequences:**
- A variable/function is declared more than once in the same scope

**Resolution:**
- Remove the duplicate declaration or rename

---

### **Code: A405**

*Description:*

Undeclared symbol

**Causes and possible consequences:**
- Reference to a non-existent symbol

**Resolution:**
- Declare the symbol or correct the name

---

### **Code: A406**

*Description:*

Uninitialized variable

**Causes and possible consequences:**
- Using a variable without prior initialization

**Resolution:**
- Initialize the variable before use

---

### **Code: A407**

*Description:*

Assignment to const

**Causes and possible consequences:**
- Attempt to change the value of a constant variable

**Resolution:**
- Use a non-const variable or remove the assignment

---

### **Code: A408**

*Description:*

Type error

**Causes and possible consequences:**
- General error related to the type system

**Resolution:**
- Check the types of expressions and convert if necessary

---

### **Code: A409**

*Description:*

Unused variable

**Causes and possible consequences:**
- A declared variable is never used

**Resolution:**
- Remove the declaration or use the variable

---

### **Code: A40A**

*Description:*

Function does not end with a return statement

**Causes and possible consequences:**
- In the body of a function with a return type, a return command is missing

**Resolution:**
- Add a `return` statement to the function

---

### **Code: 4C00**

*Description:*

Unknown preprocessor directive

**Causes and possible consequences:**
- The preprocessor encountered a directive it does not recognize

**Resolution:**
- Check the spelling and ensure the used directive is supported

---

### **Code: 4C01**

*Description:*

Preprocessor directive too long

**Causes and possible consequences:**
- The length of the directive exceeds the allowed limit

**Resolution:**
- Shorten the directive or break it into multiple lines

---

### **Code: 4C02**

*Description:*

Macro definition error

**Causes and possible consequences:**
- Failed to define a macro (e.g., due to incorrect syntax or overflow)

**Resolution:**
- Check the correctness of the macro definition

---

### **Code: 4C03**

*Description:*

Incorrect preprocessor directive

**Causes and possible consequences:**
- The directive contains a syntax error or invalid arguments

**Resolution:**
- Ensure correct usage of the directive according to the documentation

---

### **Code: 4C04**

*Description:*

Undefined macro

**Causes and possible consequences:**
- A macro or identifier was used that was not defined

**Resolution:**
- Define it before use or check conditional compilation logic

---

### **Code: 4C05**

*Description:*

Recursion in macro

**Causes and possible consequences:**
- Direct or indirect recursion detected during macro expansion

**Resolution:**
- Modify the macro definition to avoid self-reference

---

### **Code: 4C06**

*Description:*

Duplicate preprocessor directive

**Causes and possible consequences:**
- A duplicate directive was encountered

**Resolution:**
- Use protective mechanisms (#ifndef) for definitions

---

### **Code: FF00**

*Description:*

Error creating compilation file

**Causes and possible consequences:**
- The compiler cannot create the output file

**Resolution:**
- Check write permissions for the output directory and available disk space

---

### **Code: 6B00**

*Description:*

Memory allocation error

**Causes and possible consequences:**
- Insufficient memory or heap corruption. Unable to allocate memory, potential crash

**Resolution:**
- Free unused memory
- Check for memory leaks
- Increase available memory

---

### **Code: 6B01**

*Description:*

Memory overflow (buffer overflow)

**Causes and possible consequences:**
- Exceeded allocated buffer or stack. Memory corruption, undefined behavior

**Resolution:**
- Check array bounds
- Use dynamic allocation appropriately

---

### **Code: 6B02**

*Description:*

Invalid deallocation

**Causes and possible consequences:**
- Attempt to free already freed memory
- Freeing memory not allocated via standard mechanisms (like malloc)

**Resolution:**
- Ensure paired allocation/deallocation
- Use memory debugging tools

---

### **Code: 2300**

*Description:*

Division by zero

**Causes and possible consequences:**
- The denominator in a division operation is zero

**Resolution:**
- Check the denominator's value before division

---

### **Code: 2301**

*Description:*

Out of bounds access

**Causes and possible consequences:**
- Array index is outside the valid range

**Resolution:**
- Check array bounds before index access

---

### **Code: 2302**

*Description:*

Overflow

**Causes and possible consequences:**
- The result of an arithmetic operation exceeds the maximum value for the type

**Resolution:**
- Use types with larger capacity
- Check boundaries before operations

---

### **Code: 8200**

*Description:*

File not found

**Causes and possible consequences:**
- The specified file does not exist or is inaccessible. Unable to open file for reading/writing

**Resolution:**
- Check the file path and its existence

---

### **Code: 8201**

*Description:*

File already open / Attempt to reopen file

**Causes and possible consequences:**
- Attempt to reopen an already opened file without closing it in between

**Resolution:**
- Ensure the file is correctly closed before reopening

---

### **Code: 8202**

*Description:*

File access denied

**Causes and possible consequences:**
- Insufficient permissions to read or write the file

**Resolution:**
- Check file and directory permissions

---

### **Code: 8203**

*Description:*

File read error

**Causes and possible consequences:**
- An error occurred while reading data from the file

**Resolution:**
- Check file integrity and media availability

---

### **Code: 8204**

*Description:*

File write error

**Causes and possible consequences:**
- Failed to write data to the file

**Resolution:**
- Free up disk space or check write permissions

---

### **Code: 8900**

*Description:*

Multiple conflicting modification flags

**Causes and possible consequences:**
- Several modification flags were specified that conflict with each other

**Resolution:**
- Specify only one modification flag

---

### **Code: 8901**

*Description:*

Invalid flag

**Causes and possible consequences:**
- A flag was specified that is not supported by the compiler

**Resolution:**
- Check the list of supported flags and use only those

---

### **Code: 8902**

*Description:*

No source file specified

**Causes and possible consequences:**
- The compiler was not provided with a source file to compile

**Resolution:**
- Specify the path to the source file in the command line arguments
