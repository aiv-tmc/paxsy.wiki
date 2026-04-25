# Contents

- [Program Structure](#program-structure)
  - [Statements](#statements)
  - [Preprocessor Directives](#preprocessor-directives)
  - [Entry Point](#entry-point)
  - [Comments](#comments)
  - [Compilation](#compilation)
- [Data Types](#data-types)
  - [Modifiers](#modifiers)
  - [Memory](#memory)
  - [References](#references)
  - [Pointers](#pointers)
  - [Data Type Conversion](#data-type-conversion)
  - [Type Definition](#type-definition)
- [Containers](#containers)
  - [Variables](#variables)
  - [Arrays](#arrays)
  - [Structures](#structures)
  - [Objects](#objects)
- [Conditional Constructs](#conditional-constructs)
  - [Conditional Expressions](#conditional-expressions)
  - [The if / else Construct](#the-if--else-construct)
  - [Ternary Operator](#ternary-operator)
  - [match-case](#match-case)
- [Functions, Labels, and Loops](#functions-labels-and-loops)
  - [Loops](#loops)
  - [Functions](#functions)
  - [Labels](#labels)
- [Dynamic Memory](#dynamic-memory)
  - [Program Memory Organization and Segment Structure](#program-memory-organization-and-segment-structure)
  - [Memory Allocation and Free](#memory-allocation-and-free)
  - [Dynamic Memory Management](#dynamic-memory-management)
- [Working with the Processor](#working-with-the-processor)
  - [Processor Signals](#processor-signals)
  - [Processor Registers](#processor-registers)
- [Preprocessor](#preprocessor)
  - [Basic Principles:](#basic-principles)
  - [Main Preprocessor Directives](#main-preprocessor-directives)
- [Coding Standard, Pl26v1](#coding-standard-pl26v1)
  - [General Principles](#general-principles)
  - [Choosing and Writing Identifiers](#choosing-and-writing-identifiers)
  - [Comments](#comments)
  - [Code Readability Conventions](#code-readability-conventions)

# Program Structure

## Statements

A program consists of a set of statements. Each statement performs a specific action. Each statement ends with a semicolon `;`.

```cpp
io.println("Hello, World!");
```

## Preprocessor Directives

In the example above, a string is printed to the console. To use console output, you must include the `inout` library at the beginning of the source file using the `using` directive.

```cpp
#using "inout"      // Include the inout library
```

The `using` and `import` directives are preprocessor directives. Each preprocessor directive is placed on a single line. Unlike regular statements which end with a semicolon, the end of a preprocessor directive is indicated by a newline. Furthermore, a directive must start with a hash sign `#`. The `using` directive specifies which libraries to include at that point in the code, while the `import` directive specifies the inclusion of external files.

For a more detailed study of the preprocessor, refer to the chapter [Preprocessor](#preprocessor).

## Entry Point

Every program starts its execution at the entry point — a label specified in the `entry` preprocessor directive:

```cpp
#entry start

start:
    /* code ... */
```

To exit the program correctly, use the "signal(0x60) 0x80" instruction.

```cpp
signal(0x60) 0x80;
```

For a more detailed study of the signals, refer to the chapter [Working with the Processor](#working-with-the-processor).

This statement terminates the execution of the program by returning control to the environment from which the program was started.

## Comments

Source code can contain comments. Comments help understand the program's purpose and what its various parts do. During compilation, comments are ignored and have no impact on the application's operation or its size.

There are two types of comments: *single-line* and *multi-line*.
A multi-line comment is enclosed between the symbols `/* comment text */`. It can span multiple lines:

```cpp
#using "inout"
#entry @start
/*
 * Definition of the start function
 * Prints the message "Hello, World!" to the screen
 */
def start(Null): Null {
    io.println("Hello, World!");
    signal(0x60) 0x80;
    return Null;
}
```

A single-line comment is placed on one line after a double slash `// comment text`:

```cpp
#using "inout"                      // Include the inout library
#entry @start                       // Initialize the start entry point

def start(Void): Void {             // Define the start function
    io.println("Hello, World!");    // Print a string to the screen
    signal(0x60) 0x80;              // Terminate the program
    return Null;                    // Any function must end with the 'return' area
}                                   // End of function
```

## Compilation

Creating an executable file from source code consists of two global stages:
- The preprocessor processes all preprocessor directives.
- The compiler processes each source code file and creates an object file from it, which contains machine code. For example, code might be spread across multiple source files, and a separate object file is created for each.

# Data Types

Typing in paxsy-lang is a fundamental concept that determines how the program works with data types. The language uses static, nominative, and predominantly strong typing.

- `Int` — Integer type.

Stores whole numbers.

```cpp
def apples: Int = 10;
```

- `Real` — Floating-point number.

Uses the *IEEE 754* format. Stores *approximate* values.

```cpp
def pi: Real = 3.14;
def speed: Real = 120.5;
```

- `Char` — Character.

Stores a single character from the ASCII character set.

```cpp
def letter: Char = 'A';
def newline: Char = '\n';
```

- `Auto` - automatically adjusts to the data type of the incoming value

Stores any type of data

```cpp
def var: Auto = 5;  // var: Int
var = 'C';      // var: Char
```

- `Void` — Absence of type.

Indicates that a value does not convert to a specific data type.

```cpp
def value: Void = 4; // Note: Assigning a value to Void might be illogical

def function(Null): Null {
    return /*0*/;   // Usually, Null functions shouldn't return a value
}
```

- `Bool` — Boolean values.

Stores logical values `true` or `false`.

```cpp
def isReady: Bool = true;
def isEmpty: Bool = false;
defx: Int = isReady;       // x = 1 (implicit conversion)
```

- `Str` — String.

Stores a string, a sequence of characters.

```cpp
def msg: Str = "Hello, World!";
```

- `Null` — Empty type.

Cannot store any data; the type occupies no memory.

```cpp
def write(def msg: Str=none): Null {
    io.print("Hello, World!");
    return Null;
}

def pow(def num: Int=none): Null ->
    return num * num;   // Error: Cannot use return with Null type
```

## Modifiers

*Modifiers* are keywords that alter the behavior or characteristics of data types, variables, methods, and classes. They provide control over scope, lifetime, and other aspects.

Understanding modifiers is critical for writing correct, safe, and efficient code. They are the foundation of principles like encapsulation, polymorphism, and resource management.

### unsigned & signed

Control the interpretation of an integer value. unsigned specifies unsigned representation (positive values only), while signed specifies signed representation (the default for `Int` and `Real`). Modifiers apply only to numeric types.

```cpp
pro distance: unsigned Int;
pro delta: signed Int;
```

### volatile

Informs the compiler that the variable's value can be changed outside the current thread of execution (by hardware, from an interrupt handler, or another thread). All reads and writes are performed strictly according to the code, without optimizations or register caching.

```cpp
pro status_register: volatile Int;
```

### const

The value cannot be changed after initialization.

```cpp
def MAX_SIZE: const Int = 100;
// MAX_SIZE = 200;      // Error
```

Value cannot be changed, and after translating in assembler, the constant is placed in the.rodata sector.

### fixed

Replaces references to the constant with its actual value directly in the code during compilation.

```cpp
def const MAX_SIZE: Int = 100;
// MAX_SIZE = 200           // Error

def num: Int = MAX_SIZE;    // num: Int = 100;
```

### close
TODO:   There's nothing here yet :(

### open
TODO:   There's nothing here yet :(

### extern

Declares a variable or function but *does not define* it.

```cpp
// File.hp
pro extern globalCounter: Int;  // Declaration
// File.px
def globalCounter: Int = 10;    // Definition
```

### static

A variable retains its value between function calls. Created once.

```cpp
def counter(Null): Null {
    def static count: Int = 0;  // Initialized once!
    count++;
    io.println("%", count);      // Assuming standard output
    return Null;
}

counter();                      // 1
counter();                      // 2
counter();                      // 3
```

### regis

Requests the placement of a variable in the processor's register file. The address of such a variable cannot be obtained. Ignored for structures and arrays.
c

```
def regis counter: Int = 0;
```

### inline

Encourages the compiler to inline the function body at the call site, eliminating the call overhead. Valid only for functions. Actual inlining is left to the optimizer's discretion.

```cpp
def inline max(def a: Int, def b: Int): Int ->
    return a > b ? a : b;
```

## Memory

We can specify the size of memory allocated for a data type. To do this, specify the number of bytes to allocate in angle brackets to the right of the type:

```cpp
def num: Int<1>;    // Can store values from 0 to 255 (if unsigned) or -128 to 127 (if signed)
```

By default, memory for a type is allocated according to the table:

| Type | Size (bytes) |
|---|---|
| Int  | 2 |
| Real | 4 |
| Char | 1 |
| Auto | 2 |
| Void | 1 |
| Bool | 1 |
| Str  | 1 |
| Null | 0 |

The size specifier can be a variable:

```cpp
def size: Int<1> = 10;
def num: Real<size>;    // Declares a Real requiring 'size' bytes? This might be implementation-defined.
```

## References

A *reference* is an alternative name for an already existing variable. It is not a separate object in memory, but merely another way to access the same memory location.

A reference must be initialized upon declaration and cannot be changed later to refer to something else, nor can it be zero.

```cpp
def start(Null): Null {
    original: Int = 93;
    ref: &Int = original;   // ref is a reference to original
    
    ref = 100;              // original = 100
    
    ref2: &Int;             // Error: Reference must be initialized

    signal(0x60) 0x80;
    return Null;
}
```

References can refer to temporary objects (rvalues) and prevent modification of the value.

```cpp
def const ref1: &Int = 10;      // Ok, const reference binds to temporary
x: Int = 5;
def const ref2: &Int = x;
// ref2 = 20;               // Error: Cannot modify through const reference
```

Intended for implementing move semantics (rvalue references).

```cpp
def rref: &&Int = 10;          // Ok for rvalue reference
rref = 20;                  // Can modify
```

Passing parameters by reference in functions avoids copying and allows modifying the original objects.

```cpp
def swap(def a: &Int, def b: &Int): Null {
    // Assuming tuple assignment syntax: {a, b} = {b, a};
    def temp: Int = a;
    a = b;
    b = temp;
    return Null
}

def start(Null): Null {
    x: Int = 5;
    y: Int = 10;
    swap(&x, &y);
    
    signal(0x60) 0x80;
    return Null;
}
```

Returning by reference avoids copying on return, but care must be taken with the lifetime of the object.

```cpp
def getElement
    ( def arr[]: &Int       // Array reference? Or reference to Int?
    , def index: Int        // Assuming Size is Int
): &Int ->
    return &arr[index];

def start(Null): Null {
    def nums[] = {1, 2, 3};
    getElement(@nums, 1) = 42;
    
    signal(0x60) 0x80;
    return Null;
}
```

## Pointers

A *pointer* is a variable that stores the *memory address* of another variable (or object).

To indicate that a variable is a pointer, we can specify the `@` symbol before the type.

```cpp
def value: Int = 42;        // Ordinary variable
def ptr: @Int = @value;     // ptr — pointer to Int, stores the address of value
```

A pointer can point to nothing (like a "zero reference"). Use `zero` for this.

```cpp
def ptr: @Int = zero;
if (ptr != zero) ->
    @ptr = 5;               // Safe check before dereferencing
```

Pointers can be incremented/decremented. The change is by the *size of the type* in bytes.

```cpp
def arr[3]: Int<1> = { 10, 20, 30 };
def ptr: @Int = arr;    // ptr points to arr[0] = 10

ptr++;                  // Advance pointer by 1 byte (size of Int<1>), now points to 20
ptr += 2;               // Advance pointer by 2 bytes (2 * size of Int<1>), now points to 30 + ??? potentially out of bounds
```

In most contexts, the name of an array is implicitly converted to a pointer to its first element.

```cpp
def arr[5]: Int = { 1, 2, 3, 4, 5 };
def ptr: @Int = arr;            // Equivalent to @p: Int = @arr[0];

def i: Int<1> = 0;
do (i < 5) {
    io.println("%", @(arr+i));  // Works via pointer arithmetic (dereference after addition)
    i++;
}
del @i;
```

You can create pointers that point to other pointers.

```cpp
def value: Int<1> = 42;
def ptr: @Int = @value;
def ptr_to_ptr: @@Int = @ptr;   // Pointer to pointer to Int, value = 42
```

Passing by pointer:

```cpp
def increment(def ptr: @Int): Null {
    (@ptr)++;                   // Modify the value of the variable "outside"
    return Null;
}

def start(Null): Null {
    def a: Int = 5;
    increment(@a);              // Pass the address

    signal(0x60) 0x80;
    return Null;
}
```

A function receives a pointer to the first element.

```cpp
def printArray(def arr: const @Int, def size: Int): Null {
    def i: Int = 0;
    do (i < size) {
        io.println("%", arr[i]);    // arr[i] is equivalent to @(arr + i)
        i++;
    }
    return Null;
}
```

There are several variants, it's important to distinguish them:

```cpp
def a: Int = 10;
def b: Int = 20;
def ptr1: const @Int = @a;// Pointer to const Int. Cannot change the value via pointer, can change address.
// @ptr1 = 30;          // Error, We can't change the ptr1 value
ptr1 = b;               // Ok, a = b
ptr1 = @b;              // Ok, a = @b

def ptr2: @Int = @a;    // Mutable pointer to mutable Int. Can change both address and value.
ptr2 = @b;              // Ok, a = @b
@ptr2 = 30;             // Ok, @ptr2 = 30;
```

```cpp
def 1_ptr1: @Int;                   // Variable stores a memory address
def 1_ptr2: const @Int;             // Variable stores a constant memory address (compiler forbids changes)
def const 1_ptr3: @Int = @num;      // Address value is substituted at compile time
def const 1_ptr4: const @Int = @num;// Constant address value that cannot be changed is substituted at compile time

def @2_ptr1: Int = num;             // On access, redirects the value to n
def @2_ptr2: const Int = num;       // On access, redirects the value to n and indicates that variable n cannot be changed through it (compiler forbids changes)
def const @2_ptr3: Int = num;       // Access at compile time is replaced with direct access to n
def const @2_ptr4: const Int = num; // Access at compile time is replaced with direct access to n, but compiler forbids changing the variable

def @3_ptr1: @Int = @num;           // On access, redirects the value to pointer n
def @3_ptr1: const @Int = @num;     // On access, redirects the value to pointer n and indicates that address n cannot be changed through it (compiler forbids changes)
def const @3_ptr3: @Int = @num;     // Access at compile time is replaced with access via address n
def const @3_ptr4: const @Int = @num;// Access at compile time is replaced with access via address n, but compiler forbids changing the variable
```

# Data Type Conversion

Data conversion is the process of converting values from one type to another. C provides built-in casting mechanisms and standard library functions for working with numbers, strings, and characters.

## Explicit Casting

**Explicit casting** is used to convert between compatible types.

```cpp
def a: Int = 10;
def b: Real = a:Real;   // Int -> Real
def c: Real<4> = 3.14159;
def d: Int = c:Int;     // Real<4> -> Int (fractional part is truncated)
```

## Automatic Casting

**Automatic casting** occurs during arithmetic operations:

```cpp
def x: Int = 5;
def y: Real = 2.5;
def result: Real = x + y;// Int is automatically cast to Real
```

# Type Definition

The type statement is used to determine the data `typeof`.

The `typeof` is a statement that allows you to obtain the type of an expression or object and use it in declarations, type casts, `sizeof`, and similar places.
This is useful when you need to write generic code, macros, or declarations that depend on an existing value.

## Syntax

```c
typeof(<expression>)
```

This statement can be used as a data type, for example:

```c
def x: Int = 10;
def y: typeof(x) = 20;
```

In this example, `y` is assigned the same type as `x`:

## Useful Uses

- In generic macros and functions where you need to preserve the argument type.
- When creating declarations that depend on existing variables.
- To reduce type duplication in complex code.

## Conclusion

`typeof` in C is a convenient extension for obtaining the type of an expression at compile time.

# Containers

Any data is stored in containers. Each container type has different methods of data storage.

Any named value—whether a simple variable, a complex data structure, or a function—is considered a container. A container associates a unique name with a memory location and a set of operations on it. Three statements are provided to manage the lifecycle and visibility of containers: `def`, `del`, and `pro`. These statements allow you to create new containers, declare their signatures in advance, and gracefully release allocated resources.

- The `def` statement is used to declare and define any named containers: variables, constants, functions, methods, and composite types. It introduces a name and associates it with a value or body.

```cpp
def num: Int;           // integer variable

def function(): Int ->  // parameterless function returning an Int
    return 2;
```

- The `del` statement destroys a previously created object and frees the memory associated with it. The @ operator (taking a reference to the container) is used to pass the object. After executing del, the name becomes invalid.

```cpp
def var: Int = 5;
del @var;               // delete var, free the memory
```

- The `pro` statement introduces a prototype (forward declaration) for a function or method. A prototype contains only the signature—name, parameters, and return type—but no body. This allows the name to be used before it is actually defined, which is necessary for mutual recursion or separate compilation.

A function definition using def must exactly match the previously declared prototype.

```cpp
pro calc(Int, Int): Int;// prototype of the calc function

// definition implementing the prototype
def calc(def num1: Int, def num2: Int): Int ->
    return num1 + num2;
```

The `def`, `del`, and `pro` statement form a set for working with containers. def universally creates named entities, pro allows for the separation of declaration and implementation, which is especially valuable for cyclic dependencies and modular design, and del ensures explicit and safe memory deallocation. Together, they give the developer complete control over the lifetime and visibility of objects.

## Variables

A **variable** is a memory area that can be allocated either on the stack or on the heap. Variables allow storing and manipulating data during program execution.

### Working with Variables

Before using any variable, it must be defined. The syntax for defining a variable is as follow:

Any variable must be defined before it can be used. The syntax for defining a variable is as follows:

```cpp
def <variable_name>: <data_type>;
```

For example, the simplest definition of a variable is:

```cpp
def age: Int;
```

Here, the variable age is defined, which is of type int. Since the variable definition is a statement, it is followed by a semicolon.

It's also worth keeping in mind that C++ is a case-sensitive language, meaning that the case of characters is important. Therefore, the following code defines two different variables:

```cpp
def age: Int;
def Age: Int;
```

Therefore, the variable Age will not represent the same thing as the variable age.

You also cannot declare more than one variable with the same name, for example:

```cpp
def age: Int;
def age: Int;   // Error
```

Such a definition will cause a compile-time error.

A variable name is a sequence of alphanumeric characters and the underscore `_`. A variable name must begin with an alphabetic character or an underscore.

Furthermore, keywords such as `do` or `if` cannot be used as variable names.

### Initialization of variables

Once a variable is defined, it can be assigned a value. Assigning an initial value to a variable is called *initialization*.

The essence of assignment is that we pass a value to a variable using the assignment operator (the equal sign or `=`):

```cpp
def age: Int;
age = 20;
```

Here, the number 20 is assigned to the variable. Constant values of any type, such as numbers, symbols, and strings, such as 20, 123.456 (a fractional number), "A", or "hello", are called literals. So, in this case, the integer literal 20 is assigned to the variable.

For example, let's define a variable in the program and print its value to the console:

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    def age: Int;
    age = 28;
    io.println("Age = %", age);

    signal(0x60) 0x80
    return Null;
}
```

After compiling and running the compiled program, the number 28 will be printed to the console.

```cpp
Age = 28
```

You can assign an initial value to the variable when defining it:

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    def age: Int = 28;
    io.println("Age = %", age);

    signal(0x60) 0x80
    return Null;
}
```

Variables can be used in any mathematical operations:

```cpp
number = 10 * 5;
```

For convenience, shorthand operations allow assigning the result of a computation involving the variable itself:

```cpp
number += 5;            // number = number + 5;
```

When declaring a variable, its data type can be explicitly specified. In this case, the variable will only store values in the given format:

```cpp
def number: Char = 100; // 'd' (ASCII code 100)
number += 2;            // 'f' (ASCII code 102)
```

### Machine garbage

If a variable isn't initialized, the compiler places it in the .bss section (for uninitialized data) during compilation. You can't access such a variable— the compiler blocks it for safety to prevent using uninitialized variables.

```cpp
def num: Int;
io.println("%", num);   // Error: uninitialized variable
```

In this uninitialized state, memory is allocated for the variable, but no value is assigned. It will hold "machine garbage"—leftover data from previous programs.

However, sometimes programmers need to work with this garbage data. You can pre-initialize the variable with `none`, which carries no actual data and doesn't alter the contents. This moves the variable to the .data segment, allowing access:

```cpp
def num: Int = none;    // 011101011101... (machine garbage)
io.println("%", num);   // Works now
```

## Arrays

**Arrays** are an ordered set of variables stored sequentially in memory (on the stack). All elements of an array have the same type and are accessed by index.

### Working with Arrays

An array represents a set of data of the same type. The formal definition of an array is as follows:

```cpp
def <array_name>[<array_length>]: <data_type>;
```

The variable type is followed by the name of the array, followed by the size of the array in square brackets. For example, let's define an array of 4 numbers:

```cpp
def numbers[4]: Int;
```

The number of elements of an array can also be determined by a constant:

```cpp
def n: Int = 4;
def numbers[n]: Int;
```

This array has four numbers, but all of these numbers have an undefined value. To set the values of the array elements, you specify curly braces (initializer), inside which the values for the array elements are listed:

```cpp
def numbers[]: Int<2> = {1, 2, 3, 4};
```

In this case, a certain area of four cells of 4 bytes each (int type) is allocated in memory, where each cell contains a certain element of the array:

| numbers[0] | numbers[1] | numbers[2] | numbers[3] |
|------------|------------|------------|------------|
|     1      |     2      |     3      |     4      |

If there are fewer values in the initializer than there are elements in the array, then the values are passed to the first elements:

```cpp
def numbers[4]: Int = {1, 2};   // {1, 2, /*.bss*/, /*.bss*/}
```

If there are more values in the initializer than there are elements in the array, then an error will occur during compilation:

```cpp
def numbers[4] : Int = {1, 2, 3, 4, 5, 6};  // Error
```

Here, the array has a size of 4, but 6 values are passed to it.
If the size of the array is not specified explicitly, it is inferred from the number of values passed:

```cpp
def numbers[] : Int = {1, 2, 3, 4, 5, 6};
```

In this case, there are 6 elements in the array.
At the same time, it is not allowed to assign to one array another array:

```cpp
def num1[]: Int = {1, 2, 3, 4};
def num2[]: Int = num1;                     // Error
```

### Length of the array

The length of the array is not always known. However, you may need to get one. There are several ways to do this. The first method, which came from the C language, is the use of the sizeof operator:

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    def numbers[]: Int = {11, 12, 13, 14};
    io.println("Length: %", sizeof(numbers) / sizeof(numbers[0]));

    signal(0x60) 0x80;
    return Null;
}
```

The length of the array is equal to the total length of its elements. All elements are of the same type and occupy the same size in memory. Therefore, with the help of the sizeof(numbers) expression, we find the length of the entire array in bytes, and with the help of the sizeof(numbers) expression, we find the length of one element in bytes. By dividing the two values, you can get the number of elements in the array.

## Structures

A *structure* is a composite data type composed of other components. Unlike an array, these components can represent different data types.

### Declaring and Defining a Structure

Before using a structure, it must be declared. To convert a structure, use the `Struct` data type.

```
def MyStructure: Struct;
```

The *structure name* represents an arbitrary identifier to which the same rules apply as for naming variables.

After the structure name, the structure components—the objects that make up the structure—are placed in curly braces. It's worth noting that, unlike a function, when defining a structure, a semicolon follows the closing curly brace.

For example, let's define a simple structure:

```cpp
def Person: Struct {
    name: Str<8>;
    age: Int<2>;
};
```

This defines a structure called person, which has two elements: age (representing an int) and name (representing a pointer to a char).

All structure elements are declared as regular variables. However, unlike variables, no memory is allocated for structure elements when they are defined, and they cannot be initialized. Essentially, we're simply defining a new data type.

### Using a Structure

After defining a structure, we can use it. First, we can define a structure object—essentially a regular variable that will represent the type created above:

```cpp
#entry @start

// Definition of the person structure
def Person: Struct {
    name: Str<8>;
    age: Int<2>;
};

def start(Null): Null {
    // Definition of a variable that represents the person structure
    def tom: Person;

    signal(0x60) 0x80;
    return Null;
}
```

Here, the variable tom is defined, which represents the person structure. Each time a variable of the structure type is defined, it will be allocated the memory needed to store its elements.
Initializing a Structure

When defining a structure variable, it can be initialized immediately by assigning it a value. Initializing structures is similar to initializing arrays: the values for the structure elements are passed in curly braces. There are two ways to initialize a structure.

- By position: values are passed to structure elements in the order they appear in the structure:

```cpp
def tom: Person = {"Tom", 23};
```

Since the first field defined in the person structure is name, which represents a pointer to a char or string, the string comes first. The second field is age, which represents an int (number), so the number in curly brackets follows the string and is passed to the age element. And so on for all structure elements in order.

- By name: values are passed to structure elements by name, regardless of order:

```cpp
def tom: Person = {.name="Tom", .age=23};
```

In this case, a period precedes the element name, for example, `.name`.

### Accessing Structure Elements

After creating a structure variable, you can also access its elements—retrieve their values or assign them new values. To access structure elements, use the dot operator:
1

```cpp
structure_variable_name.element_name
```

Now let's put everything together in a program:

```cpp
#using "inout"
#entry @start

def Person: Struct {
    name: Str<8>;
    age: Int<2>;
};

def start(Null): Null {
    def tom: Person = {"Tom", 23};
    io.println("Age: % \t Name: %", tom.age, tom.name);

    signal(0x60) 0x80;
    return Null;
}
```

Program console output:

```
Age: 23 Name: Tom
```

You can initialize the structure elements individually:

```cpp
#using "inout"
#entry @start

def Person: Struct {
    name: Str<8>;
    age: Int<2>;
};
  
def start(Null): Null {
    def tom: Person = {"Tom", 23};
    tom.name = "Tom";
    tom.age = 22;
    io.println("Age: % \t Name: %", tom.age, tom.name);

    signal(0x60) 0x80;
    return Null;
}
```

### Declaration, Definition, and Usage

It's worth noting that we can only fully use a structure (access its fields) after it's defined. In this case, it's important to note how the structure's definition affects its usage. For example:

```cpp
#using "inout"
#entry @start

pro Person: Struct; // The structure is declared but NOT defined, it still represents an incomplete type

// The structure is defined, we can use it fully
def Person: Struct {
    name: Str<8>;
    age: uInt<1>;
};
 
def start(Null): Null {
 
    struct person tom = {"Tom", 22};
    io.println("Age: % \t Name: %", tom.age, tom.name);

    signal(0x60) 0x80
    return Null;
}
```

Here we first declare a structure without defining it:

```cpp
pro Person: Struct;
```

And only then we determine:

```cpp
def Person: Struct {
    name: Str<8>;
    age: uInt<1>;
};
```

After this, in the main function, we can create its variables and access its fields.

```cpp
def tom: Person = {"Tom", 22};
io.println("Age: % \t Name: %", tom.age, tom.name);
```

But let's consider another situation:

```cpp
#using "inout"
#entry @start

pro Person: Struct;     // The structure is declared, but NOT defined; it currently represents an incomplete type.
  
def start(Null): Null {
    /*
     * At this point, the person structure is declared, but NOT defined. We cannot define its variables or access its fields.
     * Error: variable 'tom' has initializer but incomplete type.
     * def tom: Person = {"Tom", 22};
     * io.println("Age: % \t Name: %", tom.age, tom.name);
     */

    signal(0x60) 0x80
    return Null;
}

// The structure is defined, we can use it fully
def Person: Struct {
    name: Str<8>;
    age: uInt<1>;
};
```

Here, the person structure is defined after the main function, and before it is defined, it represents an incomplete type—the compiler doesn't know its size or any of its fields, so we can't use it fully. The only use case for an incomplete type (including an undefined structure) is defining a pointer to this type:

```cpp
#using "inout"
#entry @start

pro Person: Struct; // The structure is declared, but NOT defined; it currently represents an incomplete type.
  
def start(Null): Null {
    def tom: @Person;   // pointer to the person structure

    signal(0x60) 0x80
    return Null;
}

// The structure is defined, we can use it fully
def Person: Struct {
    name: Str<8>;
    age: uInt<1>;
};
```

Here, the variable tom represents a pointer to the person structure. We'll look at pointers to structures in more detail later, but in any case, this is the only way to use an incomplete type, since a pointer is a complete type—its size is known to the compiler and is 8 bytes on 64-bit systems.

### Structure Scope

Like functions and variables, structures have a scope and are visible only within the scope in which they are declared. If a structure is declared outside of functions at the file level, it is visible from the point where it is declared to the end of the file.

```cpp
#using "inout"
#entry @start

def Person: Struct {
    name: Str<8>;
    age: uInt<1>;
};

def print_person(Null): Null {
    def bob: Person = {"Bob", 33};
    io.println("Age: % \t Name: %", bob.age, bob.name);
    return Null;
}

def start(Null): Null {
    def tom: Person = {"Tom", 22};
    io.println("Age: % \t Name: %", tom.age, tom.name);
    print_person(Null);

    signal(0x60) 0x80;
    return Null;
}
```

In this case, the Person structure is declared outside of any function and is visible anywhere in the file after its declaration. For the sake of demonstration in the example above, we can use it in the startup function and the `print_person` function (and any other function that follows the structure declaration).

If a structure is declared in a code block, it is visible until the end of that block. 1

```cpp
#using "inout"
#entry @start

// The person structure cannot be used here because it is defined in the main function
def print_person(Null): Null {
    /*
     * pro Person: Struct;
     * def bob = {"Bob", 33};
     * io.println("Name: % Age: %", bob.name, bob.age);
     */
    return Null;
}

// The person structure is visible only in the startup function from the moment it is defined
def start(Null): Null {
    def Person: Struct {
        name: Str<8>;
        age: uInt<1>;
    };
    def tom: Perosn = {"Tom", 22};
    io.println("Age: % \t Name: %", tom.age, tom.name);

    signal(0x60) 0x80;
    return Null;
}
```

Moreover, any code block, not just a function, can serve as a scope. For example, an anonymous code block:

```cpp
#using "inout"
#entry @start

def start(Null): Null {

    // The person structure is not visible outside this code block
    def Person: Struct {
        name: Str<8>;
        age: uInt<1>;
    };
    def tom: Person = {"Tom", 22};
    io.println("Age: % \t Name: %", tom.age, tom.name);
    // The person structure is no longer visible here
    // bob: Person = {"Bob", 33};
    // io.println("Age: % \t Name: %", bob.age, bob.name);

    signal(0x60) 0x80;
    return Null;
}
```

Here, the person structure is declared within a code block, so we can't use it outside this block.

### Copying Structures

One structure can be assigned to another structure of the same type. When copied, the structure members receive copies of their values:

```cpp
#using "inout"
#entry @start

def Person: Struct {
    name: Str<8>;
    age: uInt<1>;
};

def start(Null): Null {
    def tom: Person = {"Tom", 38};
    // Copy values from the tom structure to the bob structure
    def bob: Person = tom;
    def bob.name = "Bob";
    io.println("Age: % \t Name: %", bob.age, bob.name);
    io.println("Age: % \t Name: %", tom.age, tom.name);

    signal(0x60) 0x80;
    return Null;
}
```

Here, the data from the tom structure is copied to the bob variable. Next, we change the value of the name field for the bob structure. As a result, we get the following console output:

```
Name: Bob Age: 38
Name: Tom Age: 38
```

## Objects

An **object** is an instance of a structure.

To declare an object, you specify an object name, which represents an arbitrary identifier. The same rules apply to naming functions as to naming variables.

```cpp
def <object_name>: <struct_name>
```

For example, the simplest definition of a object is:

```cpp
def obj: MyStruct;
```

After declaration, you can work with the elements of the structure on which the object was based:

```cpp
def children1: Human;
children1.age = 7;
children1.name = "Adam";

def children2: Human;
children2 = {12, "Tom"};    // Aggregate initialization
```

# Conditional Constructs

Conditional constructs allow executing different blocks of code depending on the truth value of certain conditions.

## Conditional Expressions

Conditional operators allow you to test the truth of a condition and operate with the concepts of `true` and `false`. `true` (the condition is true) corresponds to the value 1, and `false` (the condition is false) corresponds to the value 0. Conditional operators include comparison operators and logical operators. Both of these types of operations are applied to arithmetic operands, that is, numbers.

### Comparison Operators

Comparison operators (also known as relational operators) allow you to compare two values and return 1 if the expression is true and 0 if the expression is false. The language includes the following comparison operators:

`==`

The "equal to" operator. Returns 1 if both operands are equal, and 0 if they are not:

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    def a: Int<2> = 10;
    def b: Int<2> = 4;
    def c: Int<2> = a == b;     // 0 - the numbers are NOT equal
    io.println("c = %", c);     // c = 0

    def num: Int<2> = 5;
    def result: Int<2> = num == 2 + 3;  // 1 - the numbers are equal
    io.println("result = %", result);   // result = 1

    signal(0x60) 0x80;
    return Null;
}
```

In the first case, the variable c stores the result of the expression a == b. Since a and b are not equal, this expression will return 0. Therefore, the variable c will be equal to 0.

In the second case, the variable result stores the result of the expression num == 2 + 3;, where the second operand is the result of the operation 2 + 3. Since the variable num is equal to 5, this expression will return 1. Therefore, the variable result will be equal to 1.

`!=`

The "not equal" operator. Returns 1 if the first operand is not equal to the second, and 0 if both operands are equal:

```cpp
def c: Int<2> = 10 != 4;    // 1
def d: Int<2> = 4 != 4;     // 0
```

`>`

The "greater than" operator. Returns 1 if the first operand is greater than the second, and 0 if the first operand is less than or equal to the second:

```
def a: Int<2> = 10;
def b: Int<2> = 4;
def c: Int<2> = a > b;      // 1
```

`<`

The "less than" operator. Returns 1 if the first operand is less than the second, and 0 if the first operand is greater than or equal to the second:
1

def c: Int<2> = 10 < 4;     // 0

`<=`

The "less than or equal" operator. Returns 1 if the first operand is less than or equal to the second, and 0 if the first operand is greater than the second:
1

def c: Int<2> = 10 <= 4;    // 0

`>=`

The "greater than or equal" operator. Returns 1 if the first operand is greater than or equal to the second, and 0 if the first operand is less than the second:
1

def c: Int<2> = 10 >= 4;    // 1

Relational operators are typically used in conditional constructs like if...else, which we'll discuss next.

### Logical Operators

Logical operators are typically applied to relations and combine several relational operators. The following are logical operators:

`!` (negation operator):

If the operand is 0, it returns 1; otherwise, it returns 0.

```cpp
def c: Int<2> = !2;         // 0
def d: Int<2> = !0;         // 1
```

`and`:

Returns 1 if both operands are not 0. Returns 0 if at least one operand is 0.

```
def c: Int<2> = -2 and 5;   // 1
def d: Int<2> = 0 and 7;    // 0
```

`or`:

Returns 1 if at least one operand is not 0. Returns 0 if both operands are 0.

```cpp
def c: Int<2> = -2 or 5;    // 1
def d: Int<2> = 0 or 7;     // 1
def e: Int<2> = 0 or 0;     // 0
```

Using multiple logical and comparison operators simultaneously:

```cpp
def a: Int<2> = -2 > 5;         // 0
def b: Int<2> = 0 < 7;          // 1
def c: Int<2> = 0 == 0;         // 1
def d: Int<2> = a and b or c;   // 1

io.println("a = %", a);
io.println("b = %", b);
io.println("c = %", c);
io.println("d = %", d);
```

Comparison operators have higher precedence than logical operators, so we could substitute the comparison operators directly:

```ccp
d: Int = (-2 > 5 and 0 < 7 or 0 == 0);    // 1
```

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
- `elif` — a macro defined in the `basetools` library; the macro is `else->if`.

```cpp
def n: Int<2> = zero;       // Assuming 'zero' is defined
// ...
if (num > 10) {
    num = 10;
} elif (num < 0) {
    num = 0;
}
```

If only one statement needs to be executed in a block, the symbol `->` can be used instead of curly braces `{}`.

```cpp
def num: Int<2> = 0;
// ...
if (num > 10) -> num = 10;
elif (num < 0) -> num = 0;
else -> io.println("A number from 1 to 10");
```

## Ternary Operator

The **ternary operator** is somewhat similar to the if-else construct. It takes three operands in the following form:

```cpp
operand1 ? { operand2 } : { operand3 }
```

The first operand represents the condition. If this condition is true, then the second operand, which is placed after the `?` symbol, is selected/executed. If the condition is false, then the third operand, which is placed after the colon, is selected/executed.

For example, consider the following if-else construct:

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    def a: Int<2> = 5;
    def b: Int<2> = 8;
    def c: Int<2> = 0;

    if (a > b) ->
        c = a - b;
    else ->
        c = a + b;

    io.println("c = %", c); // c = 13

    signal(0x60) 0x80
    return Null;
}
```

Here, if a is greater than b, then c = a - b, otherwise c = a + b. Let's rewrite it using the ternary operator.

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    def a: Int<2> = 5;
    def b: Int<2> = 8;
    def c: Int<2> = (a > b) ? {a - b} : {a + b};

    io.println("c = %", c); // c = 13

    signal(0x60) 0x80;
    return;
}
```

Here, the first operand of the ternary operator is the condition a > b. If this condition is true, the second operand—the result of the expression a - b—is returned. If the condition is false, the third operand—a + b—is returned. The returned operand is assigned to the variable c.

The ternary operator doesn't necessarily have to return a value; it can simply perform certain actions. For example:

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    def a: Int<2> = 5;
    def b: Int<2> = 8;
    def c: Int<2> = a > b ? {a - b} : {a + b};

    io.println("%", a > b ? {a - b} : {a + b});

    signal(0x60) 0x80;
    return Null;
}
```

Here, the first operand is the same condition. If it's true, the second operand is executed `io.println("%", a-b;` if it's false, the third operand `io.println("%", a+b);`.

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
    else {
        <statements>
    }
}
```

`case(<value>)` — a block executed if the expression equals the specified value.
`else` — a block executed if none of the `case` blocks matched.

```cpp
def num: Int = 3;

match(num) {
    case(1) { io.println("Monday"); break; }
    case(2) { io.println("Tuesday"); break; }
    case(3) { io.println("Wednesday"); break; }
    case(4) { io.println("Thursday"); break; }
    case(5) { io.println("Friday"); break; }
    case(6) { io.println("Saturday"); break; }
    case(7) { io.println("Sunday"); break; }
    else -> io.println("Incorrect day of the week");
}
```

# Functions, Labels, and Loops

The structuring of executable code is based on functions, labels, and loops — three interrelated mechanisms that implement flow control through jumps and repetitions.

## Loops

*Loops* allow executing a set of statements multiple times as long as a certain condition holds true.

### do

The `do` loop has the following definition:

```cpp
do (<condition>) {
    <statements>
}
```

The loop checks the condition at the beginning. If it's true, it executes the statements inside.

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    def i: Int<1> = 0;
    do (i < 10) {
        io.println("%", i);
        i++;
    }

    signal(0x60) 0x80;
    return Null;
}
```

### Loop Control Statements

The `break` statement forcibly terminates the loop and exits it:

```cpp
def i: Int<1> = 0;
do(1) {
    io.println("% * % = %", (i), (i), (i*i));
    i++;
    if (i > 5) -> break;
}
del @i;
```

The `continue` statement jumps to the next iteration:

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    def result: Int<1> = zero;
    
    def i: Int<1. = 0;
    do (i < 10) {
        if (i % 2 == 0) {
            i++; // Important: increment before continue to avoid infinite loop
            continue;
        }
        result += i;
        i++;
    }
    io.println("result = %", result);   // 25 (1+3+5+7+9)

    signal(0x60) 0x80;
    return Null;
}
```

## Functions

A **function** defines the actions a program performs. Functions allow you to extract a set of instructions and assign it a name. They can then be called repeatedly by the assigned name in different parts of the program. Essentially, a function is a named block of code.

The formal definition of a function is as follows:

```cpp
def <function_name>(<parameter_list>): <type> {
    <statements>
    return <value>;
}
```

The first line is the function header. It begins with the function name, which is an arbitrary identifier. The same rules apply to naming functions as to naming variables.

Following the function name, in parentheses, comes a list of parameters. The function may have no parameters; in this case, empty parentheses are used.

Next, the function's return type is specified. If the function does not return a value, the Void type is used, or the type may not be specified at all.

Following the function header, in curly braces, comes the function body, which contains the instructions to be executed.

Any function, regardless of type, must end with the `return` statement. If a function has a return type other than void, it must return a value.

```cpp
def hello(Null): Null {             // Implicitly returns Void
    io.println("Hello, World!");
    return Null;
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
#entry @start

def add(def num1: Int<1>, def num2: Int<1>): Int<2> ->
    return num1 + num2;

def start(Null): Null {
    io.println("%", add(1, 2));     // Corrected: removed 'i', likely a typo

    signal(0x60) 0x80;
    return Null;
}
```

### Function Prototype

The compiler must know about a function before it is called. Therefore, a function call must occur after its definition, as in the case above. If, for example, we call first and define later, we will get an error at compile time, as in the following case:

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    io.println("%", add(1, 2));   // Error: add not declared yet

    signal(0x60) 0x80;
    return Null;
}

def add(num1: Int<1>, num2: Int<1>): Int<2> ->
    return num1 + num2;
```

A function description is also called a prototype. The formal definition of a prototype looks like this:

```cpp
pro <function_name>(<parameter_list>): <type>;
```

This is essentially the function header. That is, for the `add` function, the prototype would look like this:

```cpp
pro add(Int<1>, Int<1>): Int<2>;            // Return type Int (size unspecified)
```

Applying the function prototype:

```cpp
#using "inout"
#entry @start

pro add(Int<1>, Int<1>): Int<2>;            // Prototype

def start(Null): Null {
    io.println("%", add(1, 2));             // Ok, now the compiler knows about add
    signal(0x60) 0x80;
    return Null;
}

def add                                     // Definition
    ( def num1: Int<1>=zero
    , def num2: Int<1>=zero
): Int<1> ->
    return num1 + num2;
```

## Labels

A *label* is an identifier that marks a specific place in the code.

A label is declared using a at `@` and placed on a separate line before a statement. Label definition syntax:

```cpp
@<label_name>:
/* code ... */
```

### The jump Statement

The `jump` statement performs an unconditional transfer of control to the specified label (or pointer). This allows managing the program's execution flow by redirecting it to the desired point in the code.

Below is an example of a simple loop created using labels:

```cpp
def i: Int = 0;

@label:
if (i < 10) {
    io.println("Hello, World!");
    i++;
    jump @label;
}

del @i;
```

In this example:
- `@label` — the label marking the return point;
- `jump @label` — the statement that returns execution to the `@label` label as long as the condition `i < 10` is true.

We can repeat the same action by replacing the label-based condition with a loop, but in fact, a loop is also implemented using labels internally:

```cpp
def i: Int<1> = 0;
do (i < 10) {
    io.println("Hello, World!");
    i++;
}
del @i;
```

Besides jumping by label name, the `jump` statement can use a pointer (memory address) to return to a certain point in the code:

```cpp
jump @ptr;
```

Here, `@ptr` is a pointer containing the address where program execution should continue.

### Entry Point

Functions fundamentally work with labels, and we can refer to any function as if it were a label.

In the `entry` preprocessor directive, we set the label to which the jump is made as the first action of the program:

```cpp
#entry @label

@label:
/* code ... */
```

# Dynamic Memory

When creating a fixed-size array, a specific amount of memory is allocated for it. For example, suppose we have an array with five elements:

```cpp
def numbers[5]: Real<4> = {1.0, 2.0, 3.0, 4.0, 5.0};
```

This array allocates 5 \* 8 (the size of a Real) = 20 bytes of memory. This way, we know exactly how many elements are in the array and how much memory it takes up. However, this isn't always convenient. Sometimes it's necessary for the number of elements and, consequently, the size of the allocated memory for the array to be determined dynamically based on certain conditions. For example, the user might enter the array size. In this case, we can use dynamic memory allocation to create the array.

## Program Memory Organization and Segment Structure
TODO:   There's nothing here yet :(

## Memory Allocation and Free
TODO:   There's nothing here yet :(

## Dynamic Memory Management

Previous topics covered the allocation and deallocation of dynamic memory for arrays. When allocating memory using `alloc()`/`calloc()`/`realloc()`, we receive a pointer to the allocated memory block. We can use this allocated memory block anywhere the pointer is accessible.

A pointer has essentially the same scope as regular variables. However, the scope determines not only the context in which we can use the pointer, but also when the allocated dynamic memory must be deallocated. Depending on the pointer's scope, there are three possible scenarios:

- The pointer is defined within a code block. In this case, the pointer will only be accessible within that code block. Accordingly, the memory must be deallocated when exiting that block.

- The pointer is defined as a static object. In this case, the dynamic memory is allocated once and is accessible through the pointer each time the block is re-entered. In this case, the memory must be deallocated only after its use is complete.

- The pointer is a global object relative to the block. In this case, dynamic memory is available in all blocks where the pointer is available, and the memory only needs to be freed after its use is complete.

### Pointer as a local object

The first option, if the pointer is defined in a function:

```cpp
#using "inout"
#entry @start

def createPointer(Null): Null {
    def p: @Int<2> = alloc(16);
    if (!p) return Null;// if memory allocation was unsuccessful, exit the function

    @p = 1;
    io.println("%", @p);
    free(p);            // end of block - free memory
    return Null;
}

def start(Null): Null {
    createPointer(Null);
    createPointer(Null);
    createPointer(Null);

    signal(0x60) 0x80;
    return Null;
}
```

For demonstration purposes, the pointer p points to a 4-byte block of allocated dynamic memory, meaning it can hold a single int element. The pointer variable is defined in automatic memory as a local variable of the createPointer function, so the allocated dynamic memory is only accessible within this createPointer function. Accordingly, at the end of this function's execution, the memory must be freed by calling `free()`.

Each new call to createPointer in main will re-allocate the dynamic memory.

The same applies to nested blocks, for example:

```cpp
#using "inout"
#entry @start

def createPointer(Null): Int<1> {
    io.println("Code block starts");
    
    def p: @Int<2> = alloc(16);
    if (!p) return -1;    // if memory allocation was unsuccessful, exit the function
    @p = 1;
    io.println("%", @p);
    free(p);                // end of block - free memory    

    io.println("Code block ends");
    return 0;
}

def start(Null): Null {
    createPointer(Null);

    signal(0x60) 0x80;
    return Null;
}
```

Here, the pointer is defined in a nested unnamed block, and the memory must be freed before the end of this block.

### Pointer as a static object

Now let's consider the second option - the pointer is defined as a static object:

```cpp
#using "inout"
#entry @start

def createPointer(Null): @Int<1> {
    def static p: @Int<1> = zero;

    if (p == zero) {
        p = alloc(16);
        @p = 1;
    }
    io.println("%", @p);
    @p++;

    return p;
}

start(Void) {
    @ptr: Int<2>;
    ptr = createPointer();
    ptr = createPointer();
    ptr = createPointer();

    free(ptr);
    signal(0x60) 0x80;
    return;
}
```

Since the allocated dynamic memory is preserved after the createPointer function returns, there's no point in allocating it again. For this reason, the `p` pointer is initially `zero`, and by checking for this value, we can decide whether to allocate memory.

Since a static pointer is no longer needed at the end of the program, when we call the createPointer function, we receive a pointer in the ptr variable. At the end of the start function, we free the allocated memory using the free function.

Console output:

```bash
1
2
3
```

### A pointer as a global object

The third case, when a pointer is a global object:

```cpp
#using "inout"
#entry @start

def p: @Int<2> = zero;  // global object

def createPointer(Null): Null {
    io.println("%", @p);
    @p++;
    return Null;
}

def start(Null): Null {
    p = alloc(16);
    @p = 1;

    createPointer(Null);
    createPointer(Null);
    createPointer(Null);

    free(p);
    signal(0x60) 0x80;
    return Null;
}
```

The pointer is defined as a global object, so the dynamic memory must be freed when it is no longer needed. Therefore, the free() function is called near the end of the function.

# Working with the Processor
TODO:   There's nothing here yet :(

## Processor Signals
TODO:   There's nothing here yet :(

## Processor Registers
TODO:   There's nothing here yet :(

# Preprocessor

The preprocessor is a stage of source code processing that occurs *before compilation*. It works with the program's text, performing substitutions, file inclusions, and conditional compilation according to its *directives*.

## Basic Principles:
- Directives start with the `#` (hash) symbol.
- A directive must occupy a single line (except for exceptions with `\` for line continuation).
- The preprocessor does not know the language syntax — it works with plain text.

## Main Preprocessor Directives

### File Inclusion \#import and \#using

Replaces the directive line with the contents of the specified file. This is the foundation of modularity.

```cpp
#using "inout"      // includes the file inout.hp from the library path (/usr/lib/paxsy/x86_64-gnu_linux/lncl/inout typically)
#import "file.hp"   // includes the file file.hp from the relative path ./file.hp
```

The `using` directive differs from `import` in that the former includes a file relative to the library directory (which varies by OS), while `import` includes it relative to the current file's path.

### Defining Macros \#define

The directive allows defining a macro — a piece of text with a given name. When the preprocessor encounters the macro name in the code, it replaces it with the corresponding text.

```cpp
#define <macro> <text>
```

Example:

```cpp
#define PI (3.14159:Real<4>)

def num: Real<4> = PI;  // Becomes: num: Real = (3.14159);
```

We can define arguments for a macro, written in parentheses after the *macro name*:

```cpp
#define MAX(num1, num2) \
    (num1 > num2) ? {num1} : {num2}
```

### Undefining a Macro \#undef

Removes a previously defined macro.

```cpp
#undef PI
// Now PI is not defined
```

### Conditional Compilation (\#if, \#elif, \#else, \#endif)

Allows compiling code based on conditions. *Extremely important* for:
- Header include guards:

```cpp
// my_header.h
#if !defined(MY_HEADER_H)
#define MY_HEADER_H
// Header content...
#endif /* MY_HEADER_H */
```

- Cross-platform code:

```cpp
#if defined(__win__)
    // Code for Windows
#elif defined(__Linux__)
    // Code for Linux
#endif
```

### Entry Point \#entry

The program starts processing code from the `entry` directive. At program startup, it performs a jump to the specified label.

`entry` is the program's *entry point*. If the directive is not set in the code, the program will not start execution.

```cpp
#entry @start_function  // Jumps to the function start_function
```

### Generating Compilation Errors \#error

Forcibly stops compilation with an error message.

```cpp
#if !defined(__UNIX__)
    #error "This program only supports Unix-like systems"
#endif
```

### Predefined Macros

The preprocessor itself defines useful macros:

```cpp
__UNIX__                // Unix-like OS is defined (includes __BSD__, __Linux__, __macOS__, ...)
__Linux__               // Linux OS is defined
__BSD__                 // BSD OS is defined - Berkeley Software Distribution
__freeBSD__             // ...
__openBSD__             // ...
__netBSD__              // ...
__solaris__             // ...
__win__                 // Windows OS is defined
__DOS__                 // DOS OS is defined (msDOS, pcDOS, ...)
__macOS__               // macOS is defined

__file__                // Contains the current filename
__time__                // Contains compilation time
__date__                // Contains compilation date

__bits__                // Processor bitness (e.g., 32, 64)

__8086__                // Intel 8086, i386, i486, i586, i686, ... processor architecture
__x86__                 // Intel x86 processor architecture
__x86_64__              // Intel x86-64 processor architecture
__amd64__               // AMD64 processor architecture
__arm__                 // ARM processor architecture
__aarch64__             // ...
```

# Coding Standard, Pl26v1

## General Principles

Code should be understandable to a developer who did not participate in its writing.
- The formatting style must be consistent throughout the entire project.
- Preference is given to English vocabulary for identifiers and comments.
- Syntactic constructs must follow the Paxsy lang language specification.

## Choosing and Writing Identifiers

### Case and Notation

Identifiers for constants and macro definitions are recommended to be written in uppercase letters:

```cpp
#define PI (3.14:Real)

def const NUMBER: Int<2> = 5;
def compile_data: Str = __date__;
```

### Naming Styles

Three variants for writing multi-word identifiers are allowed. The chosen style is fixed in the project and applied uniformly.

1. All letters in the identifier are lowercase; the underscore `_` is used to separate words.

```cpp
def cnt_node: Int<2> = zero;    // Node count

/* Delete node with number i from the node list */
pro delete_node(def node: @Int<2>, def i: Int<1>): Null;
```

2. In identifiers, each constituent word starts with a capital letter; the rest are lowercase (PascalCase).

```cpp
def CntNode: Int<2> = zero;     // Node count

/* Delete node with number i from the node list */
pro DeleteNode(def Node: @Int<2>, def I: Int<1>): Null;
```

3. Similar to *2*, except the first letter of the identifier is lowercase (camelCase).

```cpp
def cntNode: Int<2> = zero;     // Node count

/* Delete node with number i from the node list */
pro deleteNode(def node: @Int<2>, def i: Int<1>): Null;
```

## Comments

### Content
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
def i: Int<1> = 0;
do (i < 5) {
    io.println("Hello, World");     // Print string to screen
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
pro is_leap_year(def year: Int<2>=none): Int<2>;
```

6. Semantics of parameters are obvious, semantics of the return value are not obvious:

```cpp
/*
 * Returns the day of the week for the date `d/m/y`
 * year `y` must be in the range `1984...4902`
 * result: SUN = 0, MON = 1, TUE = 2, ..., SAT = 6
 */
pro day_of_week
    ( def d: Int<2>=none
    , def m: Int<2>=none
    , def y: Int<2>=none
): Int<2>;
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
pro gauss
    ( def a[MAXN * 2]: Real<1>=none         // Size might be MAXN*2? Confusing
    , def b[MAXN]: Real<1>=none
    , def eps: Real<1>=none
    , def x[MAXN]: Real<1>=none
    , def has_solution: @Int<1>=none
    , def num_of_roots: @Int<1>=none
    , def det: @Real<2>=none
    , def afor_reverse[MAXN]: @Real<1>=none // Passing arrays by pointer?
    , def bfor_reverse[MAXN * 2]: @Real<2>=none
): Real<2>;     // Returns something? Maybe determinant or status?
```

\* *Note:
If a function implements a computational method (e.g., finding area using the trapezoidal rule, finding function minimum using Newton's method, etc.), it is recommended to place a comment in the function body with a brief description of the method, or a reference to the source describing the method.*

### Program File Specification

A program file should begin with a specification in the form of a comment containing the following information:
- Name of the program and a brief description.
- Author, contacts, year.
- License (e.g., GPL-3.0, MIT, "Proprietary").
- Version (if any).
- In brief – how to launch / use.

Example:

```cpp
/*
 * mytool - command‑line utility for processing XYZ files.
 *
 * Copyright (C) 2026 John Doe <jouh-doe@example.com>
 * Distributed under the MIT License (see LICENSE file).
 *
 * Version: 0.1
 * Usage: mytool [operations] <input>
 */
```

## Code Readability Conventions

### Indentation (The "Staircase")

Indentation should reflect the structural nesting of language constructs. An indent of at least 2 and no more than 8 spaces is recommended. The chosen indentation must be adhered to throughout the entire program text. Rules for writing constructs (K&R style):

1. if - else

```cpp
if (<condition>) {
    <statements>
} elif (<condition>) {
    <statements>
} else {
    <statements>
}

if (<condition>) -> <statement>
elif (<condition>) -> <statement>
else -> <statement>
```

2. Function Definition

```cpp
<function_name>(<parameter_list>): <type> {
    <statements>
    return <value>;
}
```

### Recommendations

Program line length should not exceed the screen width (80 characters). Statements longer than 80 characters should be broken into logical parts, which are always significantly shorter than the original line, and placed with an indent to the right. The same applies to function headers with long argument lists and long string constants. For example:

```cpp
#using "mathf"
#using "inout"

def func
    ( def param1: Real<4>=none
    , def param2: Real<4>=none
    , def param3: Real<4>=none
    , def param4: Real<4>=none
): Real<4> {
    def result: Real = zero;

    result
        = param1
        + mth.sqrt(param2)
        - param3
        + mth.pow(param3, param4)
        * mth.cos(param4);

    io.print
        ( "Attention! This is a long output with 5 parameters: \n"
          "1st parameter = %\n"
          "2nd parameter = %\n"
          "3rd parameter = %\n"
          "4th parameter = %\n"
          "result: %\n"
        , param1
        , param2
        , param3
        , param4
        , result
    );
}
```
