# Paxsy Documentation

## Table of Contents

1. [General Principles of Compilers](#general-principles-of-compilers)
2. [Working with paxsy](#working-with-paxsy)
3. [Paxsy lang / Program Structure](#paxsy-lang--program-structure)
4. [Paxsy lang / Data Types](#paxsy-lang--data-types)
5. [Paxsy lang / Containers](#paxsy-lang--containers)
6. [Paxsy lang / Conditional Constructs](#paxsy-lang--conditional-constructs)
7. [Paxsy lang / Functions, Labels, and Loops](#paxsy-lang--functions-labels-and-loops)
8. [Paxsy lang / Preprocessor](#paxsy-lang--preprocessor)
9. [Paxsy lang / Code Writing Standard, Pl26v1](#paxsy-lang--code-writing-standard-pl26v1)
10. [Compiler Error Codes](#compiler-error-codes)

---

## General Principles of Compilers

A **compiler** is a specialized program that translates source code into processor instructions (commands).

### Compiler Architectural Model

A modern compiler is traditionally structured as a pipeline of seven main phases, each performing a strictly defined task. Let's examine them in detail.

- **Preprocessor**: preliminary processing of source text before compilation begins.
- **Lexical analysis (lexer)**: splitting the input character stream into meaningful units — tokens.
- **Syntax analysis (parser)**: checking the grammatical correctness of the program and building an Abstract Syntax Tree (AST).
- **Semantic analysis**: checking the semantic correctness of the program based on its syntactic structure.
- **Intermediate code generation (IR — Intermediate Representation)**: transforming the AST into a low-level but machine-independent representation.
- **Code optimization**: improving program characteristics without changing its semantics.
- **Machine code generation**: translating the optimized IR into target processor instructions.

### Conclusion

A classic compiler is a multi-stage pipeline where each phase is responsible for a strictly defined aspect of translation. Omitting stages (as in Paxsy) simplifies implementation but imposes limitations on optimization and portability. Understanding this architecture is critically important for developing static analysis tools, programming languages, and optimizing compilers.

---

## Working with paxsy

Some compiler options you can use:

| Compilation Flag | Description |
|-----------------|-------------|
| `--compile` or `-c` | Compile source code |
| `--ignore` or `-i` | Ignore warnings during compilation (used only together with `--compile` or `-c`) |
| `--write` or `-w` | Print all actions of each component to the console (used only together with `--compile` or `-c`) |
| `--log` or `-l` | Create a log file with all actions of each component (used only together with `--compile` or `-c`) |

To link one or more object files into a single executable, enter the command:

```bash
paxsy -c output_file file1.o file2.o
```

---

## Paxsy lang / Program Structure

### Instructions

A program consists of a set of instructions. Each instruction performs a specific action. A semicolon `;` is placed at the end of each instruction.

```cpp
io::printfL("Hello, World!");
```

### Preprocessor Directives

In the example above, a string is printed to the console, but to use console output, you must include the `inout` library at the beginning of the source code file using the `inclib` directive.

```cpp
#inclib "inout"     // Include the inout library
```

The `inclib` and `incfile` directives are preprocessor directives. Each preprocessor directive is placed on a single line. Unlike regular instructions, which end with a semicolon, the end of a preprocessor directive is marked by a newline. Furthermore, the directive must begin with a hash sign `#`. The `inclib` directive defines which libraries should be included at that point in the program code, and the `incfile` directive defines the inclusion of external files.

For a more detailed study of the preprocessor, refer to the chapter *Paxsy lang / Preprocessor*.

### Entry Point

Any program starts its execution from the entry point — a label specified in the `go` preprocessor directive:

```cpp
#go .start

start:
    // Code
```

Functions and labels in the Paxsy lang are considered the same, so we can use a function instead of a label:

```cpp
#go .start
func start(none) : Void {
    // Code
}
```

At the end of any program, we must terminate it correctly for each operating system. For this, there is a method defined in the `sigf` library:

```cpp
sig::exit(0);
```

This function terminates the program's execution, returning control to the environment from which the program was launched.

The number `0` after the `exit` function indicates that the program terminated successfully, without errors.

### Comments

Source code can contain comments. Comments help understand the meaning of the program, what its various parts do. During compilation, comments are ignored and have no effect on the application's operation or its size.

There are two types of comments: *single-line* and *multi-line*.

A multi-line comment is enclosed between `/* comment text */` symbols. It can span multiple lines:

```cpp
#inclib "inout"
#go .start
/*
 * Definition of the start function
 * Prints the message "Hello, World!" to the screen
 */
 func start(none) : Void {
    io::printL(\"Hello, World!\");
    sig::exit(0);
}
```

A single-line comment is placed on one line after a double slash `// comment text`:

```cpp
#inclib "inout"                     // Include the inout library
#go .start                          // Initialize the entry point start

func start(none) : Void {           // Define the start function
    io::printL(\"Hello, World!\");  // Print a string to the screen
    sig::exit(0);                   // Terminate the program
}                                   // End of function
```

### Compilation

Creating an executable file from source code consists of two global stages:
1. The preprocessor processes all preprocessor directives.
2. The compiler processes each source code file and creates an object file from it, which contains machine code. For example, code can be spread across several source files, and an object file is created for each.

---

## Paxsy lang / Data Types

Typing in paxsy-lang is a fundamental language concept that defines how the program works with data types. The language uses static, nominal, and predominantly strong typing.

### Basic Types

- **`Int`** — integer type. Stores integer numbers.
  ```cpp
  var apples : Int = 10;
  ```

- **`Real`** — floating-point number. Uses the *IEEE 754* format. Stores *approximate* values.
  ```cpp
  var pi : Real = 3.14159;
  var speed : Real = 120.5;
  ```

- **`Char`** — character. Stores one character from the ASCII character set.
  ```cpp
  var letter : Char = 'A';
  var newline : Char = '\n';
  ```

- **`Void`** — absence of type. Indicates that a value is not convertible to a specific data type.
  ```cpp
  var value : Void = 4;

  func Function() : Void {
      return 0;
  }
  ```

- **`Bool`** — boolean values. Stores logical values `true` or `false`.
  *Note: Included by the standard `bool` library*
  ```cpp
  #inclib "bool"

  var isReady : Bool = true;
  var isEmpty : Bool = false;
  var x : Int = isReady;  // x = 1
  ```

- **`Str`** — string. Stores a string, a set of characters.
  *Note: Included by the standard `string` library*
  ```cpp
  #inclib "string"

  var msg : Str = "Hello, World!";
  ```

- **`Nil`** — empty type. Cannot store any data, the type does not occupy memory space.
  *Note: Included by the standard `type` library*
  ```cpp
  #inclib "type"

  func write(var msg : Str) : Nil {
      io::print("Hello, World!");
  }

  func pow(var num) : Nil {
      return num * num;   // ERROR: we cannot use return with the Nil type
  }
  ```

### Modifiers

*Modifiers* are keywords that change the behavior or characteristics of data types, variables, methods, and classes. They provide control over scope, lifetime, and other aspects.

Understanding modifiers is critically important for writing correct, safe, and efficient code. They are the foundation of principles such as encapsulation, polymorphism, and resource management.

#### const
The value cannot be changed after initialization.
```cpp
var MAX_SIZE : const Int = 100;
// MAX_SIZE = 200; // ERROR
```

#### fixed
Specifies that the value of a variable or function *must be computed at compile time*. Allows using them where the compiler requires a constant (array size, templates).
```cpp
func square(var x : Int) : fixed Int => return x * x;
var SIZE : fixed Int = square(5);   // 25 Computed at compile time

var matrix[SIZE] : Int;           // Array of 25 elements
int arr[SIZE]; // Array of 25 elements
```

#### static
A variable retains its value between function calls. Created once.
```cpp
func counter() {
    static int count = 0;   // Initialized once!
    count++;
    std::cout << count << " ";
}

counter();                  // 1
counter();                  // 2
counter();                  // 3
```

In file scope (global variable): makes a variable or function visible *only in the current compilation module*. Removes external linkage.
```cpp
// File.px
static int localHelper = 5; // Not visible in other files
```

In a class, the variable becomes common for all objects of the class (single instance).
```cpp
class MyClass {
    var sharedCounter   : public static Int = 0;
    
    func printCounter() : public static Void =>
        io::print(sharedCounter);
    
    obj a : MyClass;
    a::sharedCounter = 5;
    io::print(a::sharedCounter);
    MyClass::printCounter();
}
```

#### extern
Declares a variable or function but does *not define* it.
```cpp
// File.hp
var globalCounter : extern Int; // Declaration
// File.px
var globalCounter : Int = 10; // Definition
```

### Access Modifiers

Access modifiers allow defining which class members are accessible to other classes and functions, and which are not.

Paxsy lang has three main access modifiers that regulate the visibility of classes, structures, and methods. They ensure encapsulation and code security by defining where elements can be accessed from.

#### Public
Elements with the `public` modifier are accessible from anywhere in the program, regardless of package or class. This is the maximum access level, suitable for public methods.

#### Protected
`Protected` allows access within the same package and in subclasses (even from other packages). Useful for inheritance, when a base class provides methods to inheritors.

#### Private
`Private` restricts access only within the declaring class. Used to hide internal implementation and protect data.

### Memory

We can specify the amount of memory allocated for a data type. To do this, specify the number of allocated bytes in angle brackets to the right of the type:

```cpp
var num Int<1>; // can store values from 0 to 255
```

By default, memory for a type is allocated according to the table:

| Type | Default Size (bytes) |
|------|----------------------|
| Int  | 2 |
| Real | 4 |
| Char | 1 |
| Void | 1 |
| Bool | 1 |
| Str  | 1 |
| Nil  | 0 |

The size of a type can be a variable:

```cpp
var size : Int<1> = 10;
var num : Real<size>;
```

### References

A *reference* is an alternative name for an already existing variable. It is not a separate object in memory, but merely another way to refer to the same memory area.

A reference must be initialized upon declaration and cannot be changed later or be without a value.

```cpp
func start(none) {
    var original : Int = 93;
    var ref : &Int = original;  // ref - reference to original
    
    ref = 100;                  // original = 100
    
    var ref2 : &Int;            // ERROR: reference must be initialized
}
```

References can refer to temporary objects and do not allow changing the value.

```cpp
var ref1 : const &Int = 10;
var ref2 : const &Int = x;
ref2 = 20;       // ERROR: cannot change through a const reference
```

Designed to implement move semantics.

```cpp
var rref : &&Int= 10;   // OK for rvalue reference
rref = 20;              // Can be changed
```

Passing parameters by reference in functions avoids copying and allows modifying original objects.

```cpp
func swap(var a : &Int, var b : &Int) {
    {a, b} = {b, a};
}

func start() {
    var x : Int = 5;
    var y : Int = 10;
    swap(x, y);
    
    sig::exit(0);
    return;
}
```

Returning by reference avoids copying when returning, but you need to be careful about the object's lifetime.

```cpp
func getElement
    ( var arr[] : &Int
    , var index : Size
) : &Int {
    return arr[index];
};

func start() {
    var nums[] = {1, 2, 3};
    getElement(nums, 1) = 42;
    
    sig::exit(0);
    return;
}
```

### Pointers

A *pointer* is a variable that stores the *memory address* of another variable (or object).

To indicate that a variable is a pointer, we can specify the at sign `@` before the type.

```cpp
var value : Int = 42;       // Regular variable
var ptr : @Int = &value;    // ptr — pointer to Int, stores address of value
```

A pointer may point to nothing (like an "empty reference"). For this, `null` is used.

```cpp
var ptr : @Int = null;
if (ptr != null) =>
    @ptr = 5;   // Safe check
// @ptr = 5;    // ERROR: Dereferencing null - undefined behavior
```

Pointers can be incremented/decremented. The change occurs by the *size of the type* in bytes.

```cpp
var arr[3] : Int<1> = { 10, 20, 30 };
var ptr : @Int = arr;   // ptr points to arr[0], 10

ptr++;                  // Shift pointer by 1 byte, 20
ptr += 2;               // Shift pointer by 2 bytes, we've left the array bounds and now it will contain garbage
```

An array name in most contexts implicitly converts to a pointer to its first element.

```cpp
var arr[5] : Int = { 1, 2, 3, 4, 5 };
var ptr : @Int = arr;       // Equivalent to int* p = &arr[0];

var i : Int<1> = 0;
while (i < 5) {
    io::printL(@(arr + i)); // Works via pointer arithmetic
    i++;
}
```

You can create pointers that point to other pointers.

```cpp
var value : Int<1> = 42;
var ptr : @Int = &value;
var ptr_to_ptr : @@Int = &ptr; // Pointer to pointer to Int, 42
```

Passing by pointer:

```cpp
func increment(var ptr : @Int) {
    (@ptr)++;       // Change the value of the variable "outside"
}

func start() {
    var a : Int = 5;
    increment(&a);  // Pass the address
}
```

The function receives a pointer to the first element.

```cpp
func printArray(var arr : const @Int, var size : Int) {
    var i : Int = 0;
    while (i < size) {
        io::printL(arr[i]);
        i++;
    }
}
```

Here are several options, it's important to distinguish them:

```cpp
var a : Int = 10;
var b : Int = 20;
var ptr1 : const @Int = &a;
// @ptr1 = 30;  // ERROR
ptr1 = &b;      // OK

var ptr2 : const @Int = &a; // Constant pointer. Address cannot be changed, value — can.
@ptr2 = 30;                 // OK
// ptr2 = &b;               // Error!

var ptr3 : const @Int = &a; // Constant pointer to a constant. Nothing can be changed.
```

---

## Paxsy lang / Containers

All data is stored in containers, each of which has different data storage methods.

### Variables

A *variable* is a memory area that can be allocated either on the stack or on the heap. Variables allow storing and manipulating data during program execution.

#### Working with Variables

To declare a variable, one of the keywords is used:
- `var` — variable is placed on the stack;
- `let` — variable is placed on the heap.

After the keyword, the variable name is specified:

```cpp
var number1;
let number2;
```

After declaration, the variable is called by name:

```cpp
var number;     // init var
number;         // call var
```

To assign a value to a variable, after its name, the equals sign (`=`) and the required value are specified:

```cpp
var number = 0;
number = 10;
```

Any mathematical operations can be performed with variables:

```cpp
number = 10 * 5;
```

For convenience, shorthand operations are provided that assign the variable the result of a computation involving itself:

```cpp
number += 5;    // number = number + 5;
```

When declaring a variable, its data type can be explicitly specified. In this case, the variable will store values only in the specified format:

```cpp
var number : Char = 100;    // d
number += 2;                // f
```

### Arrays and Lists

*Arrays* — an ordered set of variables located sequentially in memory (on the stack). All elements of an array have the same type and are accessible by index.

*A singly-linked list* — a data structure where elements are distributed in dynamic memory (on the heap). Each element contains a value and a pointer to the next (right) element of the list.

*A doubly-linked list* extends the singly-linked list: each element additionally contains a pointer to the previous (left) element, allowing traversal in both directions.

#### Working with Arrays / Lists

Square brackets after the variable name are used to declare an array / list.

The keyword `let` is used to declare a list.
The keyword `var` is used to declare an array.

Square brackets `[]` must be specified after the structure name:

```cpp
var numbers1[] : unsigned 10Int<2>;
let numbers2[] : unsigned 10Int<2>;
```

An arbitrary integer / variable can be specified in the square brackets to indicate the number of elements:

```cpp
var numbers[10];
```

If the size is not specified in brackets, it is determined by the number of elements in curly braces.

When accessing an array/list without square brackets, a pointer to the first element is returned.

Element values can be set in curly braces:

```cpp
var numbers[8] = { 1, 2, 3, 4, 5, 6, 7 };
```

*Note: The number of initializing values must not exceed the declared size.*

### Structures and Classes

*Structures* serve to combine related data. All structure fields are stored inside curly braces.

*Classes*, in addition to storing data, support encapsulation, inheritance, and methods. When defining class fields, access modifiers must be specified — otherwise `public` is applied by default.

#### Working with Structures / Classes

To declare a variable, one of the keywords is used:
- `struct` — to denote a structure container
- `class` — to denote a class container

To create a structure/class, the keyword `struct` or `class` must be specified.

```cpp
struct MyStruct;
class  MyClass();
```

All container arguments are stored inside curly braces; for a class, it is important to specify access modifiers for the argument, otherwise `public` will be used by default.

```cpp
struct MyStruct {
    var arg1 : Int;
    var arg2 : Int;
};

class MyClass() {
    var arg1 : Int;             // public
    var arg2 : public   Int;    // public
    var arg3 : private  Int;    // private
    var arg4 : protected Int;   // protected
    
    func setter(var _arg2) : private Void {
        arg2 = _arg2;
    }
};
```

Modifiers determine where class fields and methods can be accessed from:
- `public` - allows working with the argument from any point in the code.
- `private` - allows working with the argument only inside the class.
- `protected` - allows working with the argument only inside the class or from derived classes.

To call an argument from a structure/class, you must specify their name, then after the symbol `->` for a structure, and `::` for a class, specify the called argument to work with it:

```cpp
MyStruct->arg1 = 5;

MyClass::arg1 = 5;
MyClass::setter(5);     // arg2 = 5
```

All parameters can be assigned to structures and classes at once using curly braces:

```cpp
MyClass = { 5, 7, 10, "Hello" };
```

Classes can inherit fields and methods from other classes. To specify a parent class, its name is indicated in parentheses after the child class name.

```cpp
class MainClass() {
    var arg : protected Void;
};

class Children(MainClass);

Children::arg = 5;
```

### Objects

An *object* is an instance of a class/structure.

To declare an object, the keyword `obj` is used.

After declaration, you can work with the elements of the class/structure on which the object was based:

```cpp
obj children1 : Human;
children1::age = 7;
children1::name = "Adam";

obj children2 : Human;
children2 = {12, "Tom"};
```

---

## Paxsy lang / Conditional Constructs

Conditional constructs allow executing different code blocks depending on the truth of certain conditions.

### if / else Construct

The `if … else` construct checks the truth of a given condition and, depending on the result, executes the corresponding code block.

```cpp
if (<condition>) {
    <instructions>
} else if (<condition>) {
    <instructions>
} else {
    <instructions>
}
```

- `if` - begins checking the first condition.
- `else` - executes code if none of the previous conditions were true.
- `elif` - a macro defined in the basetools library, the macro is `else if`.

```cpp
var n : Int = zero;
// ...
if (num > 10) {
    num = 10;
} elif (num < 0) {
    num = 0;
}
```

If only one instruction needs to be executed in the block, instead of curly braces `{}`, the symbol `=>` can be used.

```cpp
var n : Int = zero;
// ...
if (num > 10) => num = 10;
else if (num < 0) => num = 0;
else => io::printL("A number from 1 to 10");
```

### Logical Operators

Conditions can include logical operators:

- **`and`** — logical AND;

| A | B | A and B |
|---|---|---------|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

- **`or`** — logical OR;

| A | B | A or B |
|---|---|--------|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

```cpp
if (num > 0 and num <= 10) =>
    io::printL("A number from 1 to 10");
```

### match-case

The `match-case` construct is included via the third-party "match" library.

`match-case` allows comparing an expression with a set of possible values and executing the corresponding code block. It is convenient when you need to check many discrete options.

```cpp
match(num) {
    case(1) {
        <instructions>
    }
    case(2) {
        <instructions>
    }
    // ...
    def {
        <instructions>
    }
}
```

`case(<value>)` - block executed if the expression equals the specified value.
`def` — block executed if none of the `case` matched.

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

---

## Paxsy lang / Functions, Labels, and Loops

At the core of structuring executable code are functions, labels, and loops — three interrelated mechanisms that implement control flow through a system of jumps and repetitions.

### Loops

*Loops* allow executing a set of instructions multiple times while a certain condition holds.

*Note: Loops are available only in the `cyclic` library*

#### while

The `while` loop has the following definition:

```cpp
while (<condition>) {
    <instructions>
}
```

The loop checks the condition at the beginning and if it is true, it executes the action inside itself.

```cpp
#inclib "_zero"
#inclib "inout"
#inclib "cyclic"
#go .start

func start(none) : Void {
    var i : Int<1> = zero;
    
    while (i < 10) {
        io::printL(i);
    i++;}
}
```

#### do..while

In the `do..while` loop, the loop code is executed first, and then the condition in the `while` instruction is checked. And as long as this condition is true, that is, not equal to 0, the loop repeats.

```cpp
do {
    <instructions>
} while(<condition>;
```

Example:

```cpp
#inclib "inout"
#inclib "cyclic"
#go .start

func start(none) : Void {
    var i : Int<1> = 6;
    do {
        io::printL(i);
    i--;} while (i > 0);
}
```

The `do` loop guarantees at least one execution of actions, even if before the first execution the condition in the `while` instruction is not true.

#### Loop Operators

The `break` instruction forcibly terminates the loop and exits it:

```cpp
while(1) {
    io::printL(i, " * ", i, " = ",  i * i);
    i++;
    if (i > 5) => break;
}
```

The `continue` instruction jumps to the next iteration:

```cpp
#inclib "_zero"
#inclib "inout"
#inclib "cyclic"
#go start

func start(none) : Void {
    var result : Int = zero;
    
    var i : Int = zero;
    while (i < 10) {
        if (i % 2 == 0) => continue;
        result += i;
    i++;}
    io::printL("result = ", result);  // 25
    sig::exit(0);
}
```

### Functions

A *function* is an autonomous named block of code with parameters and a return value, designed for repeated calls.

```cpp
func <function_name>(<parameters>) : <return_type> {
    <function_body>
}
```

Example application:

```cpp
var i : Int = 0;

.label:
if (i < 10) {
    io::printL("Hello, World!");
    i++;
    jump .label;
}
```

In the example above, the simplest loop created based on labels was shown.

We can repeat a similar action by replacing the condition with the label with a loop, but in fact, the loop is also a label:

```cpp
var i : Int = 0;

while (i < 10) {
    io::printL("Hello, World!");
i++;}
```

Labels are the basis of any looped code and serve as the foundation in functions and loops.

A function begins with the keyword `func`, followed by the *function name* for the ability to call it.

After the function name, parameters are listed in parentheses. A function may have no parameters; in this case, empty parentheses are specified.

At the end, the return type of the function is specified. If the function does not return any value, the type may be omitted.

```cpp
func hello() {
    io::printL("Hello, World!");
}
```

#### Function Call

To execute a function, it must be called. A function call is made in the form:

```cpp
<function_name>(<arguments>);
```

After the function name, parentheses are specified, in which arguments - values for the function parameters - are listed.

```cpp
#inclib "inout"
#go .start

func add(var num1 : Int<1>, var num2 : Int<1>) : Int<1> {
    return num1 + num2;
}

func start(none) : Void {
    io::printL('i', add(1, 2));
    sig::exit(0);
}
```

#### Function Prototype

The compiler must know about the function before it is called. Therefore, the function call must occur after its definition, as in the case above. And if, for example, we call first and then define the function, we will get an error at the compilation stage, as in the following case:

```cpp
#inclib "inout"
#go .start

func start(none) : Void {
    io::printL('i', add(1, 2));
    sig::exit(0);
}

func add(var num1 : Int<1>, var num2 : Int<1>) : Int<1> {
    return num1 + num2;
}
```

The description of a function is also called a prototype. The formal definition of a prototype looks as follows:

```cpp
func <function_name>(<arguments>) : <type>;
```

In fact, this is the function header. That is, for the `add` function, the prototype will look like this:

```cpp
func add(var num1 : Int<1>, var num2 : Int<1>) : Int;
```

Let's apply the function prototype:

```cpp
#inclib "inout"
#go .start

func add(var num1 : Int<1>, var num2 : Int<1>) : Int;

func start(none) : Void {
    io::printL('i', add(1, 2));
    sig::exit(0);
}

func add(var num1 : Int<1>, var num2 : Int<1>) : Int<1> {
    return num1 + num2;
}
```

### Labels

A *label* is an identifier denoting a specific place in the code.

A label is declared using the `.` symbol and is placed on a separate line before the instruction. Label definition syntax:

```cpp
.<label_name>:
<instructions>
```

#### jump Instruction

The `jump` instruction performs an unconditional jump to the specified label (pointer). This allows controlling the program execution flow, redirecting it to the desired point in the code.

Below is an example of the simplest loop created based on labels:

```cpp
var i : Int = 0;

while (i < 10) {
    io::printL("Hello, World!");
i++;}
```

In this example:
- `.label` — a label denoting the return point;
- `jump .label` — an instruction that returns execution to the `.label` label while the condition `i < 10` is true.

We can repeat a similar action by replacing the condition with the label with a loop, but in fact, the loop is also a label:

```cpp
var i : Int = 0;

while (i < 10) {
    io::printL("Hello, World!");
i++;}
```

In addition to jumping by label name, the `jump` instruction can use a pointer (memory address) to return to a specific point in the code:

```cpp
jump @ptr;
```

Here `@ptr` is a pointer containing the address where program execution should continue.

#### Entry Point

Functions are fundamentally based on working with labels, and we can refer to any function as a label.

In the `go` preprocessor directive, we set the label, the jump to which will be the program's first action:

```cpp
#go .label

.label:
// code
```

---

## Paxsy lang / Preprocessor

The preprocessor is the stage of source code processing that is performed *before compilation*. It works with the program text, performing substitutions, file inclusions, and conditional compilation according to its *directives*.

### Basic principles:
- Directives begin with the `#` (hash) symbol.
- A directive must occupy a separate line (except for exceptions with `\`).
- The preprocessor does not know the language syntax — it works with plain text.

### Main Preprocessor Directives

#### Including Files \#inclib / \#incfile

Replaces the directive line with the contents of the specified file. This is the basis of modularity.

```cpp
#inclib "inout"     // include the inout.h file at the path /usr/lib/paxsy/linux/lib/inout.h
#include "file.h"   // include the file.h file at the path ./file.h
```

The `inclib` directive differs from `incfile` in that the first includes a file relative to the library directory (it differs in different OSes), and `incfile` includes by relative path.

#### Defining Macros \#define

The directive allows defining a macro — text with a given name. When the preprocessor encounters a macro name in the code, it replaces it with the corresponding text.

```cpp
#define <macro> <text>
```

Example:

```cpp
#define PI 3.14159

var num : Real = PI;
```

For a macro, we can define arguments; they are written in parentheses after the *macro name*:

```cpp
#define MAX(num1, num2) \
    if ((num1) > (num2)) => (num1); \
    else => (num2); \
```

#### Removing a Macro \#undef

Removes a previously defined macro.

```cpp
#undef PI
// Now PI is undefined
```

#### Conditional Compilation (\#ifdef, \#ifndef, \#if, \#elif, \#else, \#endif)

Allows compiling code depending on conditions. *Extremely important* for:

- Protection against multiple inclusion of headers:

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

#### Entry Point \#go

The program starts processing code from the `#go` directive. At program start, it makes a jump to the label.

`#go` is the *entry point* to the program, and if the directive is not set in the code, the code will not start working.

```cpp
#go .start_function
```

#### Compilation Error Generation \#error

Forces the compilation to stop with an error message.

```cpp
#if defined(__UNIX__)
    #error "Program only supports unix-like systems"
#endif
```

#### Changing Line Number and File Name \#line

Changes the information that the compiler passes in error messages. Rarely used, mainly by code generators.

```cpp
#line 100 "my_file.px"
// The next line will be considered the 100th line of the file "my_file.px"
```

#### Predefined Macros

The preprocessor itself defines useful macros:

```cpp
__UNIX__                // Unix operating system is defined (includes __BSD__, __LINUX__, __GNU__ macros)
__LINUX__               // Linux operating system is defined
__BSD__                 // BSD - Berkeley Software Distribution operating system is defined
__WIN__                 // Windows operating system is defined
__DOS__                 // DOS operating system is defined (msDOS, pcDOS, ...)
__APPLE__               // Apple operating system is defined (macOS, iOS, iPadOS, TVOS, VisionOS, ...)
__GNU__                 // GNU operating system is defined (Gnu Not Unix)

__FILE__                // Contains the file name
__TIME__                // Contains the compilation time
__DATE__                // Contains the compilation date

__BITS__                // Processor bitness
__CPU__                 // Processor serial number (8086, 80386, ...)
__ARCH_x86__            // Intel x86 processor architecture
__ARCH_x86_64__         // Intel x86-64 processor architecture
__ARCH_AMD64__          // AMD64 processor architecture
__ARCH_POWER__          // PowerPC processor architecture
__ARCH_ARM__            // ARM processor architecture
__ARCH_APPLE_SILICON__  // Apple Silicon processor architecture
```

---

## Paxsy lang / Code Writing Standard, Pl26v1

### General Principles

Code should be understandable to a developer who did not participate in its writing.
- Styling is maintained uniformly throughout the project.
- Preference is given to English lexicon for identifiers and comments.
- Syntactic constructions follow the Paxsy lang specification.

### Selecting and Writing Identifiers

#### Semantic Load

All identifiers should be chosen based on readability and maximum semantic load:

```cpp
#define EPS (0.0001)        // Computation precision
var sum : Int;              // Sum of values
var message : @Char;        // Text message

/*
 * Sound signal
 */
 func beep(var hertz : Int, var msec : Int);

/*
 * Check file existence
 */
func exist_file(var fname : @Char);
```

Incorrect:

```cpp
#define uU (0.0001)         // Unclear what uU means
var uu : Int;               // Meaningless identifier
var zz : @Char;             // No semantics

/*
 * Russian roots
 */
func zvuk(var chast : Int, var dlit : Int);

/*
 * Unclear semantics
 */
 func est_file(var Im : @Char)
```

#### Case and Notation

Identifiers for constants and macro definitions are recommended to be written in uppercase letters:

```cpp
#define PI (3.14)

var NUMBER : const Int = 5;
var compile_data[] : Int = (Int)__COMPILE_DATA__;
```

#### Naming Styles

Three variants of writing multi-word identifiers are allowed. The chosen style is fixed in the project and applied uniformly.

1. All letters of the identifier are written in lowercase, and the underscore `_` is used to separate words in the identifier.

```cpp
#inclib "arg"
var cnt_node : Int;         // Number of links

/* Delete link number i from the node list */
func delete_node(var node : @VLS, var i : Int);
```

2. In identifiers, each word included in the identifier is written starting with a capital letter, the remaining letters are lowercase.

```cpp
#inclib "arg"
var CntNode : Int;          // Number of links

/* Delete link number i from the node list */
func DeleteNode(var Node : @VLS, var I : Int);
```

3. Similar to *2* except that the first letter of the identifier is written in lowercase.

```cpp
#inclib "arg"
var cntNode : Int;          // Number of links

/* Delete link number i from the node list */
func deleteNode(var node : @VLS, var i : Int);
```

### Comments

#### Language and Content

- Comments are written in English or in a language understandable to the entire team.
- Content — the essence of the operation, not a literal translation of the code.
- Avoid redundancy: the comment should not repeat the obvious.

#### Types of Comments

There are 2 types of comments: inline and multi-line, the first is used to explain a single line, the second to describe code blocks or preconditions:

```cpp
/*
 * Loop prints the string "Hello, World!" 5 times.
 * Uses the system call signal with parameters:
 *   - output descriptor (1)
 *   - string length (13)
 */
 var i : Int = zero;
 while (i < 5) {
    signal(1, 1, "Hello, World!", 13); // Print string to screen
 i++;}
```

#### Function and Prototype Specification

For each user function, a specification should be described in the form of a comment, containing the following information:
1. Function purpose;
2. Description of the semantics of value parameters (parameters passed by value), if it is not obvious;
3. Description of the semantics of variable parameters (parameters passed by reference), if it is not obvious.
4. Description of the semantics of the return value, if it is not obvious.

For example:

5. The semantics of parameters and the return value are obvious:

```cpp
/*
 * Returns 1 if the year is a leap year
 */
 func is_leap_year(var year : Int) : Int
```

6. The semantics of parameters are obvious, the semantics of the return value are not obvious

```cpp
/*
 * Returns the day of the week of the date `d/m/y`
 * year `y` must be in the range `1984...4902`
 * result: SUN = 0, MON = 1, TUE = 2, ..., SAT = 6
 */
func day_of_week(var d : Int, var m : Int, var y : Int) : Int
```

7. The semantics of parameters and the return value are not obvious

```cpp
#define MAXN (10)

/*
 * Solving a system of linear algebraic equations
 * by the Gauss method.
 * Input data:
 * a   -- matrix of system coefficients;
 * b   -- column of free terms of the system;
 * eps -- computation precision.
 * Output data:
 * x            -- solution vector;
 * has_solution -- flag set to 1 if a solution
 *                 to the system exists, and to 0 in all
 *                 other cases;
 * num_of_roots -- number of roots in the system solution, can
 *                 take values:
 *                 0      -- if a solution to the system does not exist,
 *                 MAXN   -- if a solution to the system exists and
 *                           is unique,
 *                 MAXINT -- if there are infinitely many
 *                           solutions;
 * det          -- value of the determinant of matrix a;
 * afor_reverse -- lower triangular matrix obtained from a
 *                 as a result of performing the forward pass of the Gauss
 *                 algorithm;
 * bfor_reverse -- column of free terms obtained from b
 *                 as a result of performing the forward pass of the Gauss
 *                 algorithm.
 */
func gauss
    ( var a[MAXN * 2] : Real<1>
    , var b[MAXN] : Real<1>
    , var eps : Real<1>
    , var x[MAXN] : Real<1>
    , var has_solution : @Int<1>
    , var num_of_roots : @Int<1>
    , var det : @Real<2>
    , var afor_reverse[MAXN] : @Real<1>
    , var bfor_reverse[MAXN * 2] : @Real<2>
) : Real<2>
```

*Note: If a function implements some computational method (for example: finding the area of a figure by the trapezoidal method, searching for the minimum of a function by Newton's method, etc.), it is recommended to place a comment in the function body with a brief description of the method, or a reference to the source describing the method.*

#### Software File Specification

A software file should begin with a specification in the form of a comment containing the following information:
- File identification (name);
- Author's surname and copyright or legal name of the organization;
- Date of file creation;
- Programming language version and remarks on compiling the software file in other language versions (if required);
- Purpose of the software file;

For example:

```cpp
/* ***************************
 * Author: Artem I.D
 * DATE:      20/11/2025
 * for:       Paxsy lang, Pl26v1
 * ***************************/
```

### Readability Convention

#### Indentation

*"Indentation"* should reflect the structural nesting of language constructs. An indent of at least 2 and no more than 8 spaces is recommended. The adopted indent must be adhered to throughout the program text. Rules for writing constructs (K&R style):

1. if - else

```cpp
if (<condition>) {
    <instructions>
} else if (<condition>) {
    <instructions>
} else {
    <instructions>
}

if (<condition>) => <instruction>
else if (<condition>) => <instruction>
else => <instruction>
```

2. Function definition

```cpp
func <function_name>(<parameter_list>) : <type> {
    <instructions>
}
```

#### Recommendations

The length of program lines should not exceed the screen width (80 characters). Instructions longer than 80 characters are split into logical parts, which are always significantly shorter than the original line, and placed with a shift to the right. The same applies to function headers with a long list of arguments and long string constants. For example:

```cpp
#inclib "math"
#inclib "locale"
#inclib "inout"

locale::globalset("ru_RU.UTF-8", "UTF-8");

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

It is recommended to put one space `" "` after the comma `","` when enumerating identifiers. For example:

```cpp
var a : Real<8> = (Real)2;
var b : Real<8> = (Real)2;

io::print
    ( "Sum: "
    , a + b
    , ". "
    , "Difference: ", a - b
);
```

---

## Compiler Error Codes

Error codes consist of 4 hexadecimal digits: **XXYY**, where:

- **XX** - error category
- **YY** - error identifier within the category

### Error Categories

- **7A**: Syntax Errors
- **E0**: Lexer Errors
- **A4**: Semantic Errors
- **4C**: Preprocessor Errors
- **FF**: Compilation Errors
- **6B**: Memory Errors
- **23**: Runtime Errors
- **82**: I/O Errors
- **89**: Input Flags Errors

---

### Code: 7A00

**Description:** General Syntax Error

**Causes and possible consequences:**
- Undefined syntax error, used as a general code

**Resolution:**
- Check syntax of construct according to paxsy-lang specification

---

### Code: 7A01

**Description:** Unexpected Token

**Causes and possible consequences:**
- Encountered a token that does not match the current grammar context

**Resolution:**
- Check operator placement correctness
- Ensure keyword correctness
- Check correspondence of opening and closing symbols

---

### Code: 7A02

**Description:** Unexpected End of File

**Causes and possible consequences:**
- File ended in the middle of a construct

**Resolution:**
- Check for missing closing brackets, quotes
- Ensure all expressions are complete

---

### Code: 7A03

**Description:** Invalid Character

**Causes and possible consequences:**
- Encountered a character invalid in the current context

**Resolution:**
- Remove or escape the invalid character

---

### Code: 7A04

**Description:** Missing Semicolon

**Causes and possible consequences:**
- Terminating semicolon is missing, ambiguity in expression boundaries

**Resolution:**
- Add `;` at the end of the instruction

---

### Code: 7A05

**Description:** Invalid Expression

**Causes and possible consequences:**
- Construct does not match language grammar

**Resolution:**
- Rewrite expression according to syntax

---

### Code: 7A06

**Description:** Unclosed Quote

**Causes and possible consequences:**
- Missing closing quote of a string literal

**Resolution:**
- Add closing quote

---

### Code: 7A07

**Description:** Mismatched Brackets

**Causes and possible consequences:**
- Number of opening and closing brackets does not match

**Resolution:**
- Check bracket balance

---

### Code: E001

**Description:** Invalid Number

**Causes and possible consequences:**
- Incorrect numeric literal format
- Exceeding allowable range
- Invalid characters in number

**Resolution:**
- Check number format (integer/real)
- Ensure use of allowable characters
- Check number size

---

### Code: E002

**Description:** Invalid Escape Sequence

**Causes and possible consequences:**
- Incorrect or unknown escape sequence in string

**Resolution:**
- Correct escape sequence according to specification

---

### Code: E003

**Description:** Unclosed String

**Causes and possible consequences:**
- String literal continues to end of line/file without closing quote

**Resolution:**
- Close string with quote

---

### Code: E004

**Description:** Unknown Character

**Causes and possible consequences:**
- Character does not correspond to any token category of the language

**Resolution:**
- Remove or replace the character, or add support for it in the lexer

---

### Code: A400

**Description:** Type Mismatch

**Causes and possible consequences:**
- Operation applied to operands of incompatible types

**Resolution:**
- Convert types to compatible ones or change operation

---

### Code: A401

**Description:** Invalid Cast

**Causes and possible consequences:**
- Attempt to cast between different (incompatible) types

**Resolution:**
- Use explicit cast or change types

---

### Code: A402

**Description:** Undefined Variable

**Causes and possible consequences:**
- Using a variable without prior declaration

**Resolution:**
- Declare variable before use

---

### Code: A403

**Description:** Invalid Operation

**Causes and possible consequences:**
- Operation not supported for the given type

**Resolution:**
- Use supported operations for the type

---

### Code: A404

**Description:** Redefinition

**Causes and possible consequences:**
- Variable/function declared more than once in the same scope

**Resolution:**
- Remove duplicate declaration or rename

---

### Code: A405

**Description:** Undeclared Symbol

**Causes and possible consequences:**
- Reference to non-existent symbol

**Resolution:**
- Declare symbol or correct name

---

### Code: A406

**Description:** Uninitialized Variable

**Causes and possible consequences:**
- Using a variable without prior initialization

**Resolution:**
- Initialize variable before use

---

### Code: A407

**Description:** Assignment to Constant

**Causes and possible consequences:**
- Attempt to change the value of a constant variable

**Resolution:**
- Use non-constant variable or remove assignment

---

### Code: A408

**Description:** Type Error

**Causes and possible consequences:**
- General error related to the type system

**Resolution:**
- Check expression types and convert if necessary

---

### Code: A409

**Description:** Unused Variable

**Causes and possible consequences:**
- Declared variable is not used anywhere

**Resolution:**
- Remove declaration or use the variable

---

### Code: FF00

**Description:** Compilation File Creation Error

**Causes and possible consequences:**
- Compiler cannot create output file

**Resolution:**
- Check write permissions for output directory and available free space

---

### Code: 4C00

**Description:** Unknown Preprocessor Directive

**Causes and possible consequences:**
- Encountered a preprocessor directive not supported by the compiler

**Resolution:**
- Check directive syntax or use supported directives

---

### Code: 4C01

**Description:** Preprocessor Directive Too Long

**Causes and possible consequences:**
- Preprocessor directive exceeds maximum allowed length

**Resolution:**
- Split directive into several or reduce length

---

### Code: 6B00

**Description:** Memory Allocation Error

**Causes and possible consequences:**
- Insufficient memory or heap corruption. Cannot allocate memory, potential crash

**Resolution:**
- Free unused memory
- Check for memory leaks
- Increase available memory

---

### Code: 6B01

**Description:** Memory Overflow

**Causes and possible consequences:**
- Exceeding allocated buffer or stack. Memory corruption, undefined behavior

**Resolution:**
- Check array bounds
- Use dynamic allocation

---

### Code: 6B02

**Description:** Invalid Free

**Causes and possible consequences:**
- Attempt to free already freed memory
- Freeing memory not allocated via malloc/calloc

**Resolution:**
- Track pairing of allocation/free
- Use memory debugging tools

---

### Code: 2300

**Description:** Division by Zero

**Causes and possible consequences:**
- Denominator in division operation is zero

**Resolution:**
- Check denominator value before division

---

### Code: 2301

**Description:** Out of Bounds

**Causes and possible consequences:**
- Array index exceeds allowable bounds

**Resolution:**
- Check array bounds before accessing by index

---

### Code: 2302

**Description:** Overflow

**Causes and possible consequences:**
- Result of arithmetic operation exceeds maximum value of type

**Resolution:**
- Use types with larger capacity
- Check bounds before operations

---

### Code: 8200

**Description:** File Not Found

**Causes and possible consequences:**
- Specified file does not exist or is inaccessible. Cannot open file for reading/writing

**Resolution:**
- Check file path and its existence

---

### Code: 8201

**Description:** Access Denied

**Causes and possible consequences:**
- Insufficient permissions to access file. Cannot perform file operation

**Resolution:**
- Check file access permissions

---

### Code: 8202

**Description:** I/O Errors

**Causes and possible consequences:**
- File corruption
- Storage device error
- Insufficient space for buffering

**Resolution:**
- Check file integrity
- Check storage device status

---

### Code: 8203

**Description:** Write Error

**Causes and possible consequences:**
- Insufficient disk space
- Storage device corruption
- Write permission error

**Resolution:**
- Free up disk space
- Check write permissions
- Check storage device

---

### Code: 8900

**Description:** Multiple Modification Flags

**Causes and possible consequences:**
- Multiple modification flags specified that conflict with each other

**Resolution:**
- Specify only one modification flag

---

### Code: 8901

**Description:** Invalid Flag

**Causes and possible consequences:**
- Specified flag not supported by the compiler

**Resolution:**
- Check list of supported flags and use only them

---

### Code: 8902

**Description:** No Source File Specified

**Causes and possible consequences:**
- Compiler was not given a source file to compile

**Resolution:**
- Specify path to source file in command line arguments
