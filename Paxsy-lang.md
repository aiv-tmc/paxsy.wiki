# Paxsy Language Specification

This document defines the syntax and semantics of the Paxsy programming language. It serves as the single source of truth for all language features.

---

## Program Structure

A program consists of a sequence of statements, each performing a specific action. Each statement terminates with a semicolon (`;`).

```paxsy
std::inout::println("Hello, World!");
```

---

## Entry Point

Program execution begins at the `main` function, which serves as the fixed entry point for all programs.

```paxsy
use std;

func main(): Void {
    std::inout::println("Hello, World!");
    /* program terminates automatically after the last statement */
}
```

Normal program termination occurs upon reaching the end of the `main` function. Early termination may be achieved by invoking `std::sys::exit(exit_code)` from the standard library.

---

## Comments

Source code may contain comments, which serve to elucidate program purpose and component functionality. Comments are ignored during compilation and have no effect on execution or binary size.

Two comment types are supported: *single-line* and *multi-line*. Multi-line comments are delimited by `/*` and `*/` and may span multiple lines:

```paxsy
use std;

/*
 * Definition of the main function
 * Prints the message "Hello, World!" to the screen
 */
func main(): Void {
    std::inout::println("Hello, World!");
}
```

Single-line comments begin with `//` and extend to the end of the line:

```paxsy
use std;

// The standard library is implicitly available
func main(): Void {            // Define the main function
    std::inout::println("Hello, World!");  // Print a string to the screen
}                                // End of function
```

---

## Compilation

The creation of an executable file from source code proceeds through several stages:
- The compiler processes all source files and generates object code.
- The linker combines object files and resolves symbols to produce the final executable.

All source files in the project are automatically visible to each other. External libraries are specified in the project configuration (`<project>.toml`) and are linked during compilation.

---

# Data Types

Typing in Paxsy constitutes a fundamental concept governing program behaviour with respect to data. The language employs static, nominative, and predominantly strong typing.

## Built-in Types

| Type | Description | Size (bytes) | Value Range |
|------|-------------|--------------|-------------|
| `Int8` | Signed 8‑bit integer | 1 | -128 to 127 |
| `Int16` | Signed 16‑bit integer | 2 | -32,768 to 32,767 |
| `Int32` | Signed 32‑bit integer | 4 | -2,147,483,648 to 2,147,483,647 |
| `Int64` | Signed 64‑bit integer | 8 | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |
| `Int128` | Signed 128‑bit integer | 16 | -(2¹²⁷) to (2¹²⁷-1) |
| `Int256` | Signed 256‑bit integer | 32 | -(2²⁵⁵) to (2²⁵⁵-1) |
| `UInt8` | Unsigned 8‑bit integer | 1 | 0 to 255 |
| `UInt16` | Unsigned 16‑bit integer | 2 | 0 to 65,535 |
| `UInt32` | Unsigned 32‑bit integer | 4 | 0 to 4,294,967,295 |
| `UInt64` | Unsigned 64‑bit integer | 8 | 0 to 18,446,744,073,709,551,615 |
| `UInt128` | Unsigned 128‑bit integer | 16 | 0 to (2¹²⁸-1) |
| `UInt256` | Unsigned 256‑bit integer | 32 | 0 to (2²⁵⁶-1) |
| `Real32` | Single‑precision floating‑point | 4 | ±1.18e‑38 to ±3.40e38 |
| `Real64` | Double‑precision floating‑point | 8 | ±2.23e‑308 to ±1.80e308 |
| `UTF8` | UTF‑8 code unit | 1 | 0 to 255 |
| `UTF16` | UTF‑16 code unit | 2 | 0 to 65,535 |
| `UTF32` | UTF‑32 code unit | 4 | 0 to 0x10FFFF |
| `Bool` | Boolean value | 1 | `true` or `false` |
| `Void` | Absence of value | 0 | N/A |
| `Auto` | Type‑inferred (static) | Varies | Varies |

The `Void` type represents the absence of a value. When used with the nullable modifier `?` (i.e., `Void?`), it denotes a variable that may hold no meaningful value. Assigning `none` to a nullable type leaves the memory unmodified; the variable retains whatever bit pattern was previously in that memory location (commonly referred to as "machine garbage"). This is useful for low‑level operations where explicit initialisation is not desired. The `null` value, by contrast, is used exclusively with pointer types (`&T`) and represents a pointer that does not point to valid memory.

## Type Aliases

The base names `Int`, `UInt`, `Real`, and `Char` are **type families** – they do not denote a single fixed type, but rather a set of related types. The concrete type is chosen automatically at the first assignment, based on the value provided.

- `Int` – resolves to the smallest signed integer type (`Int8`, `Int16`, `Int32`, `Int64`, `Int128`, or `Int256`) that can hold the initial value. Once chosen, the type is fixed for the lifetime of the variable.
- `UInt` – similarly, resolves to the smallest unsigned integer type (`UInt8`, `UInt16`, `UInt32`, `UInt64`, `UInt128`, or `UInt256`) that can hold the initial value.
- `Real` – resolves to `Real64` by default. If the literal is suffixed with `f`, the compiler selects the smallest `Real` type that can represent the value (i.e., `Real32` if the value fits within its range and precision; otherwise `Real64`). The chosen floating‑point type is then fixed.
- `Char` – resolves exclusively to `UTF8` (a 1‑byte UTF‑8 code unit). It does **not** automatically select UTF‑16 or UTF‑32; those must be annotated explicitly.

**Important:** The chosen concrete size is **platform‑independent**. It is determined solely by the value itself, not by the target architecture, CPU bitness, or operating system. For example, the literal `5` always becomes `Int8` on every platform (ARM, x86, 32‑bit, 64‑bit). Likewise, `3.14f` becomes `Real32` on all platforms because it fits in a `Real32`.

**Examples:**

```paxsy
let small: Int = 5;          // Int8  (smallest signed that fits 5)
let medium: Int = 300;       // Int16 (300 fits in 16 bits)
let large: Int = 100000;     // Int32
let huge: Int = 10_000_000_000; // Int64

let u: UInt = 255;           // UInt8
let u2: UInt = 100000;       // UInt32 (smallest unsigned that fits)

let pi: Real = 3.14159;      // Real64
let pi32: Real = 3.14159f;   // Real32 (f suffix forces selection of the smallest fitting Real)

let ch: Char = 'A';          // Char -> UTF8
```

**After the type is chosen, it remains fixed.** Assigning a value of a different kind (e.g., a floating‑point number to an `Int` variable) triggers an implicit conversion if allowed, or a compile‑time error if the conversion is not possible. The variable’s storage size and representation are determined at the moment of initialisation and never change.

---

## The `Auto` Type

`Auto` is a **fully generic type‑inference mechanism**. Unlike `Int`, `UInt`, `Real`, or `Char`, which are restricted to a specific family of types, `Auto` can become **any** concrete type – integer, floating‑point, pointer, array, structure, etc.

A variable declared with `Auto` does not have a fixed type at the point of declaration. Its type is determined **exactly once** – at the first assignment (or initialisation). From that point onward, the variable behaves as an ordinary statically‑typed variable of that concrete type; it cannot later change to a different type.

**Behaviour:**

- If no initial value is given, the variable is uninitialised and cannot be used until assigned.
- The first assignment fixes the type permanently.
- Subsequent assignments must be compatible with the fixed type (implicit conversions may apply, but the underlying type does not change).

**Examples:**

```paxsy
let var;                // var is Auto, currently unbound
var = 5;                // var becomes Int8
// var = 3.14;          // Error: cannot convert Real to Int8

let another = "hello";  // another becomes Char[] (inferred as Auto)
another = 'x';          // Error: Char cannot be assigned to Char[]
```

`Auto` can be used in any context where a type is expected, including function parameters (though parameter types must be explicitly annotated, so `Auto` is primarily used for local variables and return‑type inference in single‑expression functions).

**Type inference rules for literals:**

- Integer literals without a suffix select the smallest signed type that fits (or unsigned if the value does not fit in any signed type).
- Floating‑point literals default to `Real64`; with `f` suffix they become the smallest fitting `Real` type (i.e., `Real32` if it fits, otherwise `Real64`).
- String literals become `Char[]` (a null‑terminated array of UTF‑8 code units).
- Array literals become fixed‑size arrays of the inferred element type.
- Tuple literals become tuples of the inferred element types.

**Summary of differences:**

| Name   | Family             | Fixed after first assignment | Can become any type? |
|--------|--------------------|------------------------------|----------------------|
| `Int`  | signed integers    | yes                          | no (only integers)   |
| `UInt` | unsigned integers  | yes                          | no (only unsigned)   |
| `Real` | floating‑point     | yes                          | no (only floats)     |
| `Char` | `UTF8` only        | yes (always `UTF8`)          | no (only `UTF8`)     |
| `Auto` | any type           | yes                          | yes                  |

This design provides both flexibility (through `Auto`) and explicit control (through the family aliases) while keeping the language’s static typing discipline intact.

## Integer Literal Type Inference

When an integer literal does not have an explicit type, the compiler automatically selects the smallest signed integer type that can accommodate the value. If the value does not fit in any signed type, the smallest unsigned type is selected. Among several fitting types, the most compact one is chosen.

```paxsy
let small = 5;           // inferred as Int8 (1 byte, signed)
let medium = 300;        // inferred as Int16 (2 bytes)
let large = 100000;      // inferred as Int32 (4 bytes)
let huge = 10000000000;  // inferred as Int64 (8 bytes)
let hex = 0xDEAD_BEEF;   // 3735928559 – does not fit in signed 4‑byte, so inferred as UInt32 (4 bytes)
let neg = -1;            // inferred as Int8 (1 byte)
```

## Numeric Literals

Paxsy supports several formats for numeric literals to improve readability and allow different bases.

- **Binary:** prefix `0b`, digits `0` and `1`. Example: `0b1010_1010` (170).
- **Octal:** prefix `0o`, digits `0`–`7`. Example: `0o755` (493).
- **Hexadecimal:** prefix `0x`, digits `0`–`9` and `A`–`F` (case‑sensitive, uppercase only). Example: `0xDEAD_BEEF`.
- **Decimal:** the default, no prefix.

Underscores (`_`) can be inserted between digits as separators; they are ignored by the compiler.

Floating‑point literals support decimal and hexadecimal forms:
- Decimal floating‑point: `123.456e78` (base‑10 exponent after `e`).
- Hexadecimal floating‑point: `0x1.234p5` (base‑2 exponent after `p`; the exponent is decimal but denotes a power of two). Example: `0x1.2p3` equals `1.25 * 8 = 10.0`.

**Suffixes:**
- `U` – indicates that the literal belongs to the `UInt` family; the compiler selects the smallest unsigned integer type that can hold the value (e.g., `100U` → `UInt8` if it fits).
- `f` – indicates that the literal belongs to the `Real` family; the compiler selects the smallest `Real` type that can represent the value (i.e., `Real32` if the value fits in `Real32`, otherwise `Real64`).
- No suffix – default type selection: integer literals become the smallest signed type that fits; floating‑point literals become `Real64`.

**Examples:**

```paxsy
let decimal = 1_000_000;            // 1,000,000
let binary = 0b1010_1100;           // 172
let octal = 0o755;                  // 493
let hex = 0xDEAD_BEEF;              // 3735928559, UInt32
let float1 = 3.14e-2;               // 0.0314, Real64
let float2 = 0x1.2p4;               // 18.0 (1.125 * 16), Real64
let float3 = 3.14f;                 // Real32 (fits)
let float4 = 1e40f;                 // Real64 (does not fit in Real32)
let unsigned = 255U;                // UInt8 (if fits)
```

---

# Memory Model

Paxsy uses a straightforward memory model where variables reside on the stack and memory management is explicit.

## Stack Allocation

All variables are allocated on the stack. Each variable occupies a fixed amount of memory determined by its type. When a function is called, a stack frame is created containing all local variables. When the function returns, the stack frame is destroyed, and all local variables are deallocated.

```paxsy
func example(): Void {
    let a: Int32 = 5;    // a is allocated on the stack (4 bytes)
    let b: Real64 = 3.14; // b is allocated on the stack (8 bytes)
    // When the function returns, a and b are deallocated
}
```

## Pointers

A pointer stores the address of a variable. The address‑of operator `&` obtains the address of a variable. Pointers allow indirect access to variables.

**Syntax:**
```paxsy
let ptr: &Type = &variable;
```

**Example:**
```paxsy
let a: Int32 = 5;
let ptr: &Int32 = &a;    // ptr holds the address of a
@ptr = 10;               // Dereference pointer to modify a (a becomes 10)
```

Pointers can be `null`, which indicates that they do not point to valid memory. Dereferencing a `null` pointer results in a runtime error.

```paxsy
let ptr: &Int32 = null;
// @ptr = 5;             // ERROR: null pointer dereference
```

Pointers are useful for:
- Passing large structures to functions without copying
- Implementing data structures
- Interfacing with hardware

## Manual Memory Management

Paxsy does not provide automatic garbage collection. Memory is managed manually via the built‑in operators `alloc` and `free`. The `comptime` context can be used to define compile‑time entities, but runtime memory allocation (e.g., arrays) must be handled explicitly.

```paxsy
let buffer[1024]: Int8;    // Stack‑allocated array
```

For dynamic memory, the built‑in operators `alloc` and `free` are available.

### `alloc`

Allocates a block of memory on the heap. There are two forms:

- `alloc none as T` – allocates an uninitialised block large enough for one value of type `T`. Returns `&T` (pointer) or `null` on failure.
- `alloc [initialiser] as T` – allocates an array of `T`, initialises it with the given values. The initialiser may be a comma‑separated list of values, or a range expression (e.g., `0..10`) which fills the array with the values from the range (inclusive). Returns `&T` (pointer to the first element) or `null` on failure.

The allocated memory is not initialised unless an initialiser is provided.

```paxsy
// Single value
let ptr: &Int32 = alloc none as Int32;
if ptr == null {
    return error 1;
}
@ptr = 42;
defer free ptr;

// Array initialised with explicit values
let nums: &Int32 = alloc [1, 2, 3, 4, 5] as Int32;
defer free nums;   // frees the entire block

// Array initialised with a range (inclusive)
let range_array: &Int32 = alloc [0..10] as Int32;  // elements 0..10 inclusive
defer free range_array;
```

### `free`

Deallocates a heap block previously allocated with `alloc`. After `free`, the pointer must not be used.

```paxsy
let ptr: &Int32 = alloc none as Int32;
// ... use ptr ...
free ptr;   // ptr becomes invalid
```

### Example: Function with Heap Allocation and Defer

```paxsy
use std;

func create_buffer(size: Int32): &Int32! {
    let buf: &Int32 = alloc none as Int32;
    if buf == null {
        return error 1;
    }
    // Use buf...
    return buf;
}

func main(): Void {
    let buffer: &Int32 = try create_buffer(1024);
    defer free buffer;   // automatically freed on function exit
    // ... work with buffer ...
}
```

### Multiple Allocations and Defer

```paxsy
let list: &(&Int32) = alloc [alloc 1 as Int32, alloc 2 as Int32] as &Int32;
defer {
    for 0..2 |i| { free(list[i]); }
    free list;
}
// list[0] and list[1] are valid pointers to Int32
```

## Scope and Lifetime

Variables have a lifetime determined by their scope:
- Variables declared inside a function exist only while the function executes.
- Variables declared in a block exist only within that block.
- Parameters exist only during function execution.

```paxsy
func example(): Void {
    let x: Int32 = 0;
    {
        let y: Int32 = 1;    // y exists only in this block
        x = y;               // x can be modified from outer scope
    }
    // y is not accessible here
    let z: Int32 = x;        // z gets the value of x (which is 1)
}
```

## Copying vs. Pointers

For non‑pointer types, assignment creates a copy of the value:

```paxsy
let a: Int32 = 5;
let b: Int32 = a;    // b is a copy (a remains valid)
b = 10;              // a is still 5
```

Using pointers allows multiple variables to refer to the same memory:

```paxsy
let a: Int32 = 5;
let ptr1: &Int32 = &a;
let ptr2: &Int32 = &a;
@ptr1 = 10;          // a becomes 10
// ptr2 now points to a which is 10
```

## Nullable Types and `none`

The `?` suffix on a type indicates that the variable may hold a special `none` value. The `none` value represents **uninitialised or intentionally undefined memory**. Unlike `null`, which is a pointer that points to no valid memory, `none` is a value that can be assigned **only** to nullable types (`T?`). Assigning `none` does **not** overwrite the memory with a specific bit pattern; the variable retains whatever bit pattern was already present (machine garbage). This allows programmers to work with raw memory, interact with hardware registers, or deliberately leave a variable in an undefined state.

If a variable of type `T?` is declared without an initialiser, it is implicitly `none`. Attempting to assign `none` to a non‑nullable type (e.g., `Int32`) results in a compile‑time error.

```paxsy
let var: Void? = none;   // var contains machine garbage – whatever bits were in that memory
let x: Int32? = none;    // OK
// let y: Int32 = none; // Error: cannot assign none to non‑nullable type
```

---

# Type Conversion

Data conversion is the process of converting values from one type to another. In Paxsy, explicit casting using the `as` operator permits conversion between any two types. The programmer is responsible for ensuring that the conversion is meaningful; the compiler performs the conversion as requested, potentially truncating or reinterpreting bits.

## Explicit Casting

Explicit casting is used to convert between types. The syntax uses the `as` operator:

```paxsy
<value> as <destination_type>
```

Parentheses around the value are optional. The `as` operator always produces a value of the destination type and never modifies the source variable.

```paxsy
let a: Int32 = 10;
let b: Real64 = a as Real64;          // Int32 -> Real64: value is preserved
let c: Real64 = 3.14159;
let d: Int32 = c as Int32;            // Real64 -> Int32: fractional part is truncated
let e: Int32 = 'A' as Int32;          // Char -> Int32: yields ASCII code (65)
let ch: Char = 66 as Char;            // Int32 -> Char: yields 'B'
let ptr: &Int32 = &a;
let addr: Int32 = ptr as Int32;       // pointer to integer (unsafe)
```

Any conversion between types is syntactically permitted, but narrowing conversions (larger type → smaller type) may truncate bits. It is the programmer's responsibility to ensure the value fits when necessary.

## Automatic Casting

Automatic casting occurs during arithmetic operations when the two operands differ in type. The narrower type is promoted to the wider type:

```paxsy
let x: Int32 = 5;
let y: Real64 = 2.5;
let result: Real64 = x + y;   // Int32 is automatically promoted to Real64
```

---

# Enumeration

An **enumeration** defines a type consisting of a set of named constant values. Enumerations increase code readability and type safety.

```paxsy
comptime Color = Enum [ RED, GREEN, BLUE ];

let my_color: Color = Color.GREEN;
```

Enums may have explicit values:

```paxsy
comptime Status = Enum [
    OK = 0,
    NOTE = 1,
    WARNING = 2,
    ERROR = 3,
    FATAL = 4
];

let code: Status = Status.ERROR;
```

Enums work seamlessly with `match`:

```paxsy
let status: Status = Status.OK;
match status {
    case Status.OK      { std::inout::println("Success"); }
    case Status.NOTE    { std::inout::println("Note"); }
    case Status.WARNING { std::inout::println("Warning"); }
    case Status.ERROR   { std::inout::println("Error"); }
    case Status.FATAL   { std::inout::println("Fatal"); }
    else                { std::inout::println("Unknown"); }
}
```

The underlying type is `Int32` by default.

---

# Range Expressions

A range expression represents a sequence of values between two boundaries. **Ranges are always inclusive on both ends.** The syntax uses the `..` operator with optional boundary inclusion modifiers (`<` and `>`).

**General form:** `[boundary1] [modifier] .. [modifier] [boundary2]`

- `boundary1` and `boundary2` are optional integer expressions.
- Modifiers: `<` means **exclude** the following boundary; `>` means **include** (the default).
- By default, both boundaries are **inclusive**.
- If a boundary is omitted, it defaults to the start or the end of the container (e.g., array) in slice contexts. In a standalone range (e.g., `0..`), the omitted boundary creates an open‑ended range that must be terminated with a `break` inside the loop.

```paxsy
for 0..9 |index| {       // Iterates from 0 to 9 inclusive
    // ...
}
```

Range expressions are evaluated lazily and can be used in `for` loops and array slicing (see [Array Slicing](#array-slicing)).

**Examples:**
```paxsy
0..9      // 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
0..<10    // 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 (excludes 10)
..<5      // 0, 1, 2, 3, 4 (from start of container)
5>..      // 6, 7, ... to end of container (excludes 5)
```

**Note:** An open‑ended range like `0..` requires an explicit `break` condition inside the loop to avoid infinite iteration.

---

# Arithmetic Operators

Paxsy provides the following arithmetic operators for numeric types (`Int*`, `UInt*`, `Real*`):

| Operator | Description          | Example                  |
|----------|----------------------|--------------------------|
| `+`      | addition             | `a + b`                  |
| `-`      | subtraction          | `a - b`                  |
| `*`      | multiplication       | `a * b`                  |
| `/`      | division             | `a / b`                  |
| `%`      | modulus (remainder)  | `a % b` (integer types only) |

```paxsy
let a: Int32 = 10;
let b: Int32 = 3;
let result: Int32;

result = a + b;   // 13
result = a - b;   // 7
result = a * b;   // 30
result = a / b;   // 3 (integer division truncates)
result = a % b;   // 1
```

For floating‑point numbers:

```paxsy
let x: Real64 = 7.5;
let y: Real64 = 2.0;
let z: Real64 = x / y;   // 3.75
```

## Compound Assignment Operators

These operators perform an arithmetic operation and assign the result to the left operand:

| Operator | Equivalent to      |
|----------|--------------------|
| `+=`     | `a = a + b`        |
| `-=`     | `a = a - b`        |
| `*=`     | `a = a * b`        |
| `/=`     | `a = a / b`        |
| `%=`     | `a = a % b`        |

```paxsy
let val: Int32 = 10;
val += 5;   // val = 15
val -= 3;   // val = 12
val *= 2;   // val = 24
val /= 4;   // val = 6
val %= 5;   // val = 1
```

---

# Bitwise Operations

Bitwise operators operate on the binary representation of integer types (`Int*`, `UInt*`, and unsigned variants).

| Operator | Description               | Example       |
|----------|---------------------------|---------------|
| `~`      | bitwise NOT (one's complement) | `~a`    |
| `$`      | bitwise OR                | `a $ b`       |
| `&`      | bitwise AND               | `a & b`       |
| `^`      | bitwise XOR               | `a ^ b`       |
| `>>`     | arithmetic right shift    | `a >> n`      |
| `<<`     | left shift                | `a << n`      |
| `>>>`    | logical right shift (zero fill) | `a >>> n` |
| `<<<`    | logical left shift (same as `<<`) | `a <<< n` |

Compound assignment versions:

`$=`, `&=`, `^=`, `>>=`, `<<=`, `>>>=`, `<<<=`

```paxsy
let a: Int32 = 0b1100;   // 12
let b: Int32 = 0b1010;   // 10

let c: Int32;
c = a & b;    // 0b1000 (8)
c = a $ b;    // 0b1110 (14)
c = a ^ b;    // 0b0110 (6)
c = ~a;       // 0b...0011 (bitwise NOT, depends on width)
c = a << 1;   // 0b11000 (24)
c = a >> 1;   // 0b0110 (6) – arithmetic shift
c = a >>> 1;  // 0b0110 (6) for positive numbers, zero fill for negatives
c = a <<< 1;  // 0b11000 (same as <<)

// Compound assignments
let d: Int32 = 0b1010;
d &= 0b1100;   // d = 0b1000
d $= 0b0011;   // d = 0b1011
d ^= 0b1111;   // d = 0b0100
d <<= 1;       // d = 0b1000
d >>= 2;       // d = 0b0010
```

> **Note:** Shifts by a negative count or by a count ≥ bit width produce implementation‑defined behaviour (usually treated as shift by `count % bit_width`).

---

# Declarations

A declaration introduces a name and associates it with a value, type, or function. The `let` statement is used to create variables and constants. Functions are declared with `func`, and types with `comptime`.

- Without any special modifiers, variables are mutable by default.
- Types are declared with `comptime` at compile time.

```paxsy
let num: Int32;               // mutable, assigned later
let counter: Int32 = 0;       // mutable variable
func add(): Int32 { /* ... */ }    // function
comptime Person = Struct [ /* fields */ ]; // type definition
```

## Variables

A **variable** is a memory area that stores a value. Variables permit storing and manipulating data during program execution.

### Working with Variables

Before any variable may be used, it must be defined. The syntax for defining a variable is:

```paxsy
let name: Type;          // assigned later
let name: Type = value;  // assigned now
```

For example:

```paxsy
let age: Int32;          // assigned later
let count: Int32;        // mutable, can be changed
```

The language is case‑sensitive; therefore, the following code defines two distinct variables:

```paxsy
let age: Int32;
let Age: Int32;
```

It is not permissible to declare more than one variable with the same name:

```paxsy
let age: Int32;
let age: Int32;   // Error
```

A variable name consists of a sequence of alphanumeric characters and the underscore `_`. A variable name must begin with an alphabetic character or an underscore.

### Initialization of Variables

Once a variable is defined, it may be assigned a value. Assigning an initial value to a variable is termed *initialization*.

Assignment involves passing a value to a variable using the assignment operator (`=`):

```paxsy
let age: Int32;
age = 20;
```

Define a variable in the program and print its value to the console:

```paxsy
use std;

func main(): Void {
    let age: Int32;
    age = 28;
    std::inout::println("Age = {age}");
}
```

After compilation and execution, the number 28 will be printed to the console:

```
Age = 28
```

An initial value may be assigned to the variable at the time of definition:

```paxsy
use std;

func main(): Void {
    let age: Int32 = 28;   // mutable, can be changed later
    std::inout::println("Age = {age}");
}
```

Variables may be used in any mathematical operations:

```paxsy
number = 10 * 5;
```

Shorthand operations permit assigning the result of a computation involving the variable itself:

```paxsy
number += 5;            // number = number + 5;
```

When declaring a variable, its data type may be explicitly specified. In this case, the variable will only store values in the given format:

```paxsy
let number: Char = 100; // 'd' (ASCII code 100)
number += 2;            // 'f' (ASCII code 102)
```

### Uninitialized Variables

If a variable is not initialized, the compiler places it in the `.bss` section (for uninitialized data) during compilation. Access to such a variable is blocked by the compiler for safety to prevent use of uninitialized variables.

```paxsy
let num: Int32;
std::inout::println("{num}");   // Error: uninitialized variable
```

In this uninitialized state, memory is allocated for the variable, but no value is assigned. It will hold "machine garbage"—leftover data from previous programs. To explicitly indicate that a variable is uninitialised, assign `none` to a nullable type:

```paxsy
let num: Int32? = none;   // num contains machine garbage; accessible
std::inout::println("{num}");   // Works, but prints garbage
```

Assigning `none` does not modify the memory; it simply marks the variable as intentionally uninitialised, allowing the programmer to work with raw memory. This is distinct from `null`, which is used only for pointers.

### Multiple Variable Declarations

Paxsy supports declaring multiple variables in a single `let` statement using parentheses. All variables in the group share the same modifiers.

**Declaration without type:**

```paxsy
let (num1, num2);
```

**Declaration with type annotation:**

```paxsy
let (num1: Int32, num2: Int32);
```

**Declaration with type and initialisation:**

```paxsy
let (num1: Int32 = 5, num2: Int32 = 5);
```

**Mixed types and values:**

```paxsy
let (name: Char[20]?, age: Int32 = 0, active: Bool = true);
```

Each variable in the group may independently have its own type annotation and initial value.

## Arrays

**Arrays** are an ordered set of values stored sequentially in memory (on the stack if fixed‑size). All elements of an array have the same type and are accessed by index.

### Working with Arrays

An array represents a set of data of the same type. The formal definition of an array is as follows:

```paxsy
let name[length]: Type;
```

The variable type is followed by the name of the array, followed by the size of the array in square brackets. For example, define an array of 4 numbers:

```paxsy
let numbers[4]: Int32;
```

The number of elements of an array must be a compile‑time constant expression. See [Variable‑Length Arrays](#variable-length-arrays) for runtime‑sized arrays.

To set the values of the array elements, square brackets (initializer) are used, inside which the values for the array elements are listed:

```paxsy
let numbers[]: Int32 = [1, 2, 3, 4];
```

In this case, a certain area of four cells is allocated in memory, where each cell contains a certain element of the array.

If there are fewer values in the initializer than there are elements in the array, then the values are passed to the first elements:

```paxsy
let numbers[4]: Int32 = [1, 2];   // [1, 2, /*.bss*/, /*.bss*/]
```

If there are more values in the initializer than there are elements in the array, then an error will occur during compilation:

```paxsy
let numbers[4]: Int32 = [1, 2, 3, 4, 5, 6];  // Error
```

If the size of the array is not specified explicitly, it is inferred from the number of values passed:

```paxsy
let numbers[]: Int32 = [1, 2, 3, 4, 5, 6];
```

In this case, there are 6 elements in the array.

### Variable‑Length Arrays

Arrays can be declared with a size that is a runtime variable using the `std::array::create` function (or similar standard library facility). The size expression is evaluated once at the point of declaration; the array length is fixed thereafter. The array is allocated on the heap.

```paxsy
let n: Int32 = 5;
let arr = std::array::create(n, Int32);   // array of 5 integers
```

### Array Slicing

Using range expressions, you can create sub‑arrays from existing arrays. The syntax is `array[range]` where `range` is a range expression (see [Range Expressions](#range-expressions)).

```paxsy
let data[10]: Int32 = [0,1,2,3,4,5,6,7,8,9];
let slice1 = data[2..5];   // [2,3,4,5]
let slice2 = data[..<5];   // [0,1,2,3,4]
let slice3 = data[5>..];   // [6,7,8,9]
let slice4 = data[..];     // entire array
```

Slices return a new array containing copies of the selected elements.

## Tuples

A **tuple** is a composite type that can hold a fixed number of values of possibly different types. Tuples are useful for returning multiple values from a function or for grouping related data without defining a full structure.

### Tuple Types

The type of a tuple is written as a comma‑separated list of types enclosed in parentheses: `(Type1, Type2, ...)`.

### Tuple Literals

A tuple literal is written as a comma‑separated list of values enclosed in square brackets: `[value1, value2, ...]`.

```paxsy
let point: (Int32, Real64) = [5, 3.14];
```

### Accessing Tuple Elements

Tuple elements are accessed by index using square brackets: `tuple[index]`. Indexing is 0‑based.

```paxsy
let coord: Real64 = point[1];   // 3.14
```

### Tuple Destructuring

Tuples can be destructured into separate variables using a `let` declaration with a tuple pattern:

```paxsy
let (x, y) = point;   // x = 5, y = 3.14
```

Destructuring can also be used in function parameters and `for` loops.

### Tuple Assignment

Tuples can be assigned to each other if their types match.

```paxsy
let p: (Int32, Real64) = [1, 2.0];
p = [10, 20.5];
```

### Tuple in Function Returns

Functions can return tuples, enabling multiple return values.

```paxsy
func divide_with_remainder(a: Int32, b: Int32): (Int32, Int32) {
    return [a / b, a % b];
}

let (quot, rem) = divide_with_remainder(10, 3);   // quot=3, rem=1
```

### Tuple Equality

Tuples are compared element‑wise. They are equal if all corresponding elements are equal.

## Structures

A *structure* is a composite data type consisting of other components. Unlike an array, these components may represent different data types.

### Declaring and Defining a Structure

Structures must be declared inside a `comptime` context. To define a structure, use the `Struct` type with the `comptime` keyword.

```paxsy
comptime MyStructure = Struct [
    /* fields */
];
```

Struct members are declared inside the square brackets using the syntax `name: Type`, with commas separating the fields. Default values may be specified after an equals sign. For array fields, the syntax `name[]: Type` may be used to denote an array whose size is inferred from initialisation.

The *structure name* is an arbitrary identifier, subject to the same rules as variable naming.

For example, define a simple structure:

```paxsy
comptime Person = Struct [
    name[]: Char,
    age: Int32,
];
```

Here a structure named `Person` is defined, which has two members: `age` (representing an `Int32` type) and `name` (representing a character array).

All members of the structure are declared as regular variables. However, unlike variables, no memory is allocated for structure members when they are defined, and they cannot be initialized. Essentially, a new data type is being defined.

### Using a Structure

Once the structure is defined, it may be used. First, a structure object may be defined—essentially a regular variable that will represent the type created above:

```paxsy
// Definition of the person structure
comptime Person = Struct [
    name[]: Char,
    age: Int32,
];

func main(): Void {
    // Definition of a variable representing the person structure
    let tom: Person;
}
```

### Structure Initialization

When defining a structure variable, it may be initialized immediately by assigning it a value. Initializing structures is similar to initializing arrays: values for the structure elements are passed in square brackets. There are two ways to initialize a structure.

- By position: values are passed to the structure elements in the order they appear in the structure:

```paxsy
let tom: Person = ["Tom", 23];
```

- By name: values are passed to structure elements by name, regardless of order:

```paxsy
let tom: Person = [.name = "Tom", .age = 23];
```

In this case, a period is placed before the element name, for example, `.name`.

### Accessing Structure Elements

After creating a structure variable, its elements may be accessed—their values may be retrieved or new values assigned. To access structure elements, use the dot operator:

```paxsy
structure_variable_name.element_name
```

Now combine all in a program:

```paxsy
use std;

comptime Person = Struct [
    name[]: Char,
    age: Int32,
];

func main(): Void {
    let tom: Person = ["Tom", 23];
    std::inout::println("Age: {tom.age} \t Name: {tom.name}");
}
```

Program output to the console:

```
Age: 23 Name: Tom
```

Structure elements may be initialized individually:

```paxsy
use std;

comptime Person = Struct [
    name[]: Char,
    age: Int32,
];

func main(): Void {
    let tom: Person = ["Tom", 23];
    tom.name = "Tom";
    tom.age = 22;
    std::inout::println("Age: {tom.age} \t Name: {tom.name}");
}
```

### Incomplete Types and Forward Declaration

A structure may be declared without a definition using `comptime` with no body. This creates an incomplete type, which may be used only for pointers and references until the full definition is provided. The definition must appear later in the same translation unit or in another file.

```paxsy
comptime Person: Struct;   // incomplete type declaration

// ... later ...
comptime Person = Struct [
    name[]: Char,
    age: Int32,
];
```

### Copying Structures

Assignment creates a copy of the structure:

```paxsy
comptime Person = Struct [
    name[]: Char,
    age: Int32,
];

func main(): Void {
    let tom: Person = ["Tom", 38];
    // Copy tom to bob
    let bob: Person = tom;   // tom remains valid
    bob.name = "Bob";        // modifies bob's copy
    // tom is still "Tom"
}
```

### Associated Functions

You can declare function prototypes inside a structure using `func`. The actual implementation is a top‑level function with the same name and parameters. These are **static functions** associated with the type – they are called using the instance syntax for convenience, but the instance is not passed as a parameter.

**Syntax inside struct:**

```paxsy
comptime MyStruct = Struct [
    // fields...
    func function_name(param: Type): ReturnType,
];
```

**Implementation:**

```paxsy
func function_name(param: Type): ReturnType {
    // function body
}
```

**Example:**

```paxsy
comptime Calculator = Struct [
    func add(a: Int32, b: Int32): Int32,
    func multiply(a: Int32, b: Int32): Int32,
];

func add(a: Int32, b: Int32): Int32 { return a + b; }
func multiply(a: Int32, b: Int32): Int32 { return a * b; }

let calc: Calculator;
let sum = calc.add(3, 4);       // calls add(3,4)
let product = calc.multiply(3, 4);
```

## Unions

Unions are similar to structures in many ways. Unions also permit defining a data type and storing a set of elements, but unlike a structure, all elements of a union have an offset of zero. This means that different elements occupy the same memory space, overlapping each other.

To define unions, use the `Union` type with the `comptime` keyword.

```paxsy
comptime <union_name> = Union [
    // code ...
];
```

A union is essentially defined in the same way as a structure, except that the `Union` type is used instead of the `Struct` keyword.

So, create a simple union that stores a character and its numeric code from the ASCII table:

```paxsy
comptime CharUnion = Union [
    digit: Int32,
    letter: Char,
];
```

A `CharUnion` union stores an `Int32` object (the numeric code of the character) and a `Char` object (the character itself) in the same memory space. The exact size of the allocated memory will depend on the system and implementation, but in general, it will look something like:

```paxsy
let letter: Char      // 1 byte (overlap)
let digit: Int32      // 4 bytes (overlap)
```

In this case, the union size is the size of its largest member (rounded to alignment). After defining the union, a variable may be created for it and a value assigned:

```paxsy
let code: CharUnion;
```

When defining a union variable, it may be initialized immediately, but it is important to note that only the first element of the union may be initialized. In this case, it is the `digit` element of type `Int32`, so only an integer may be passed:

```paxsy
let code: CharUnion = [120];
```

To access union elements, as with structures, the dot operator may be used:

```paxsy
use std;

comptime CharUnion = Union [
    digit: Int32,
    letter: Char,
];

func main(): Void {
    let code: CharUnion;
    code.digit = 120;
    std::inout::println("{code.digit} - {code.letter}"); // 120 - x
    std::inout::println("{code.digit} - {code.letter}"); // 120 - 120

    code.letter = 87;
    std::inout::println("{code.digit} - {code.letter}"); // 87 - W
}
```

Here, a variable named `code` is created, representing the `CharUnion` union. Then, its `digit` element (the numeric character code) is assigned the number 120:

```paxsy
code.digit = 120;
```

It is worth noting that since both `letter` and `digit` elements occupy the same memory, the data is actually the same. It is just that when accessing `code.digit`, the data is interpreted as an `Int32` object, while when accessing `code.letter`, it is interpreted as a `Char` object.

And changing one will change the other.

```paxsy
code.letter = 87;
std::inout::println("{code.digit} - {code.letter}"); // 87 - W
```

---

# Conditional Constructs

Conditional constructs permit executing different blocks of code depending on the truth value of certain conditions.

## Conditional Expressions

Conditional operators permit testing the truth of a condition and working with the concepts of `true` and `false`. `true` (the condition is true) corresponds to the value 1, and `false` (the condition is false) corresponds to the value 0. Conditional operators include comparison operators and logical operators. Both of these types of operations are applied to arithmetic operands, that is, numbers.

### Comparison Operators

Comparison operators (also known as relational operators) permit comparing two values and return 1 if the expression is true and 0 if the expression is false. The language includes the following comparison operators:

`==` (equal to), `<>` (not equal), `>` (greater than), `<` (less than), `>=` (greater or equal), `<=` (less or equal). They return 1 if the condition holds, 0 otherwise.

```paxsy
use std;

func main(): Void {
    let a: Int32 = 10;
    let b: Int32 = 4;
    let c: Int32 = a == b;     // 0 - the numbers are NOT equal
    std::inout::println("c = {c}");     // c = 0

    let num: Int32 = 5;
    let result: Int32 = num == 2 + 3;  // 1 - the numbers are equal
    std::inout::println("result = {result}");   // result = 1
}
```

### Logical Operators

Logical operators are typically applied to relations and combine several relational operators. The following are logical operators:

`not` (negation): If the operand is 0, it returns 1; otherwise, it returns 0.

`and`: Returns 1 if both operands are not 0. Returns 0 if at least one operand is 0.

`or`: Returns 1 if at least one operand is not 0. Returns 0 if both operands are 0.

```paxsy
let c: Int32 = not 2;         // 0
let d: Int32 = not 0;         // 1
let e: Int32 = -2 and 5;      // 1
let f: Int32 = 0 and 7;       // 0
let g: Int32 = -2 or 5;       // 1
let h: Int32 = 0 or 7;        // 1
let i: Int32 = 0 or 0;        // 0
```

Using multiple logical and comparison operators simultaneously:

```paxsy
let a: Int32 = -2 > 5;         // 0
let b: Int32 = 0 < 7;          // 1
let c: Int32 = 0 == 0;         // 1
let d: Int32 = a and b or c;   // 1

std::inout::println("a = {a}");
std::inout::println("b = {b}");
std::inout::println("c = {c}");
std::inout::println("d = {d}");
```

Comparison operators have higher precedence than logical operators, so the comparison operators could be substituted directly:

```paxsy
let d: Int32 = -2 > 5 and 0 < 7 or 0 == 0;    // 1
```

## if / else

The `if` … `else` construct checks the truth value of a given condition and executes the corresponding block of code based on the result. The condition is **not** enclosed in parentheses.

```paxsy
if condition {
    <statements>
} else if condition {
    <statements>
} else {
    <statements>
}
```

- `if` — starts checking the first condition.
- `else` — executes code if none of the previous conditions were true.

```paxsy
let n: Int32 = 0;
if num > 10 {
    num = 10;
} else if num < 0 {
    num = 0;
}
```

**Important:** The body of `if`, `else if`, and `else` must always be enclosed in curly braces `{}`, even if it contains only one statement.

## if as an Expression

In Paxsy, `if` may be used as an expression that returns a value. The syntax is:

```paxsy
<variable> = if condition { expression } else { expression };
```

If the `else` branch is omitted, the `if` expression returns a `Bool` (the result of the condition):

```paxsy
<variable> = if condition;
```

**Examples:**

```paxsy
let max = if a > b { a } else { b };
let is_positive: Bool = if num > 0;   // is_positive is Bool
let value: Bool = if x <> 0;
```

This replaces the traditional ternary operator. The `if` expression must always have braces around each branch. The type of both branches must be compatible (or the expression becomes `Bool` if `else` is omitted).

## match‑case

The `match` construct permits comparing an expression against a set of possible values and executing the corresponding block of code. It is convenient when many discrete options need to be checked. The expression is **not** enclosed in parentheses.

```paxsy
match num {
    case 1 {
        <statements>
    }
    case 2 {
        <statements>
    }
    // ...
    else {
        <statements>
    }
}
```

`case value` — a block executed if the expression equals the specified value.
`else` — a block executed if none of the `case` blocks matched.

**Behaviour:** After one `case` is executed, control leaves the match block automatically. No `break` is required. `break` is used only in loops (`while`, `for`, `do‑while`) for early exit.

```paxsy
let num: Int32 = 3;

match num {
    case 1 { std::inout::println("Monday"); }
    case 2 { std::inout::println("Tuesday"); }
    case 3 { std::inout::println("Wednesday"); }
    case 4 { std::inout::println("Thursday"); }
    case 5 { std::inout::println("Friday"); }
    case 6 { std::inout::println("Saturday"); }
    case 7 { std::inout::println("Sunday"); }
    else { std::inout::println("Incorrect day of the week"); }
}
```

---

# Functions and Loops

The structuring of executable code is based on functions and loops — two interrelated mechanisms that implement flow control.

## Loops: while, do‑while and for

*Loops* permit executing a set of statements multiple times as long as a certain condition holds true.

### while

The `while` loop checks the condition **before** each iteration. If the condition is false from the start, the body is never executed. The condition is **not** enclosed in parentheses.

```paxsy
while condition {
    <statements>
}
```

```paxsy
use std;

func main(): Void {
    let i: Int32 = 0;
    while i < 10 {
        std::inout::println("{i}");
        i++;
    }
}
```

### do‑while

The `do‑while` loop is a variation of the `while` loop that checks the condition **after** each iteration. This guarantees that the body is executed at least once, regardless of the condition.

Syntax:

```paxsy
do {
    <statements>
} while condition;
```

The semicolon after `while condition` is mandatory because the entire construct is a statement.

Example:

```paxsy
use std;

func main(): Void {
    let i: Int32 = 0;
    do {
        std::inout::println("{i}");
        i++;
    } while i < 10;
}
```

The `break` and `continue` statements work inside `do‑while` in the same way as in `while` and `for`: `break` exits the loop immediately, while `continue` skips the rest of the current iteration and jumps to the condition evaluation (which happens at the end of the loop body).

```paxsy
let x: Int32 = 0;
do {
    if x == 5 {
        x++;
        continue;   // skip printing 5
    }
    if x > 7 { break; }
    std::inout::println("{x}");
    x++;
} while x < 10;
```

### for

The `for` loop iterates over a range and captures the current value. The `||` syntax introduces a variable binding that is valid only within the loop body. The range is **not** enclosed in parentheses.

**Syntax**:

```paxsy
for range |index_variable: Type| {
    <statements>
}
```

The range may be any expression that yields an iterable sequence, most commonly a range using `..` (see [Range Expressions](#range-expressions)). The index variable is declared inside the `|...|` and is only valid inside the loop body. The type is optional; it is inferred from the range expression.

**Examples**:

```paxsy
// Iterate from 1 to 9 (inclusive)
for 1..9 |i| {
    std::inout::println("index: {i}");
}

// With explicit type
for 0..4 |i: Int32| {
    std::inout::println("value: {i}");
}

// Using an open‑ended range (requires a break condition inside)
for 0.. |i| {
    if i >= 10 { break; }
    // ...
}
```

The loop variable is a copy of each element of the range. The range expression is evaluated once before the loop begins.

### Loop Labels

Paxsy allows you to label loops and then refer to those labels in `break` and `continue` statements to control outer loops.

**Syntax:** Put an identifier followed by a colon (`:`) before the loop keyword.

```paxsy
label: while condition {
    // ...
}
```

Inside the loop, you can use `break label;` to exit that specific loop, or `continue label;` to skip to the next iteration of that loop.

**Example:**

```paxsy
outer: for 0..9 |i| {
    for 0..9 |j| {
        if i * j > 20 {
            break outer;   // exit both loops
        }
        if j % 2 == 0 {
            continue outer; // skip to next i, not just inner j
        }
        std::inout::println("{i} * {j} = {i * j}");
    }
}
```

Labels must be unique within the function.

## Loop Control: break and continue

- `break` – immediately exits the innermost enclosing loop (`while`, `do‑while`, or `for`), unless a label is specified.
- `continue` – skips the rest of the current iteration and jumps to the next iteration (for a `for` loop, moves to the next element; for `while` and `do‑while`, jumps to the condition check), unless a label is specified.

Both `break` and `continue` have no arguments when used inside loops, or they can take a label.

Example with labels:

```paxsy
outer: while true {
    inner: while true {
        if condition1 { break outer; }
        if condition2 { continue inner; }
        // ...
    }
}
```

## Functions

A **function** defines the actions a program performs. Functions permit extracting a set of instructions and assigning it a name. They may then be called repeatedly by the assigned name in different parts of the program. Essentially, a function is a named block of code.

The formal definition of a function is as follows:

```paxsy
func name ( parameter_list ) : return_type {
    <statements>
    return <value>;   // if non‑void
}
```

The first line is the function header. It begins with the `func` keyword, followed by optional modifiers, then the function name, which is an arbitrary identifier. The same rules apply to naming functions as to naming variables.

Following the function name, in parentheses, comes a list of parameters. The function may have no parameters; in this case, empty parentheses `()` are used.

Next, the function's return type is specified. If the function does not return a value, the `Void` type is used.

Following the function header, in curly braces, comes the function body, which contains the instructions to be executed.

For functions with a return type other than `Void`, the function must return a value using the `return` statement:

```paxsy
return <value>;
```

For `Void` functions, `return` may be used without an expression to exit early:

```paxsy
return;
```

`return` without an argument is used exclusively inside a `Void` function to exit early. It cannot be used to return a value.

Example:

```paxsy
func hello(): Void {             // Returns Void
    std::inout::println("Hello, World!");
    return;                      // optional early exit
}

func early_exit(): Void {
    if some_condition { return; }   // exit early
    std::inout::println("This may not be printed");
}
```

### Single‑Expression Functions

If a function body consists of a single expression, you may omit the braces and the `return` keyword:

```paxsy
func name ( params ) : type = expression;
```

Example:

```paxsy
func square(x: Int32): Int32 = x * x;
```

This is equivalent to:

```paxsy
func square(x: Int32): Int32 {
    return x * x;
}
```

### Calling a Function

To execute a function, it must be called. A function call is made in the form:

```paxsy
name ( arguments );
```

After the function name, parentheses are specified, listing the arguments — values for the function's parameters.

```paxsy
use std;

func add(num1: Int32, num2: Int32): Int32 {
    return num1 + num2;
}

func main(): Void {
    std::inout::println("{add(1, 2)}");
}
```

### Function Declaration (Prototype)

The compiler must know about a function before it is called. If a function is defined after its first use, a forward declaration (prototype) is required. The declaration uses the `func` keyword without a body.

```paxsy
use std;

func add(Int32, Int32): Int32;   // prototype

func main(): Void {
    std::inout::println("{add(1, 2)}");     // Ok, compiler knows about add
}

func add(num1: Int32, num2: Int32): Int32 {
    return num1 + num2;
}
```

The declaration consists of the `func` keyword, the function name, parameter types (names are optional), and the return type. It must match the definition exactly.

### Complete Example: Heap Allocation, Defer, and Error Handling

The following function allocates a heap buffer, processes it, and ensures it is freed even on error.

```paxsy
use std;

func process_data(size: Int32): Void! {
    // Allocate a heap buffer for Int32 elements
    let buffer: &Int32 = alloc none as Int32;
    if buffer == null {
        return error 1;   // allocation failure
    }
    // Ensure the buffer is freed when the function exits
    defer free buffer;

    // Simulate processing: fill the buffer with some values
    for 0..(size - 1) |i| {
        buffer[i] = i as Int32;
        if i > 100 {
            // An error occurred; defer will free buffer
            return error 2;
        }
    }
    // Use the buffer further...
    std::inout::println("Buffer initialised");
    // buffer is freed automatically via defer
}
```

---

# Defer

The `defer` statement schedules a statement or block to be executed when the current function exits, regardless of whether it exits normally or via a `return`. This is useful for cleanup actions such as closing files, freeing memory, or unlocking mutexes.

The syntax permits two forms:

- Single statement: `defer <statement>;` (no braces, for a single statement)
- Block: `defer { <statements> }`

The body can be `pass;` to emit a NOP.

Deferred calls are executed in last‑in‑first‑out (LIFO) order: each `defer` is pushed onto a stack, and when the function exits, the deferred statements are popped and executed in reverse order.

**Examples:**

```paxsy
defer file.close();             // single statement
defer {                         // block
    std::inout::println("Cleaning up");
}
defer pass;                     // emits a NOP
```

**Example – file handling:**

```paxsy
// Assume std::file module from standard library
func read_data(path: Char[256]): Void {
    let data = std::file::open(path);
    defer std::file::close(data);   // close will be called automatically when the function exits

    // ... work with data ...
} // close(data) is executed here
```

**Example – heap memory cleanup:**

```paxsy
func process(): Void! {
    let ptr: &Int32 = alloc none as Int32;
    if ptr == null { return error 1; }
    defer free ptr;   // ptr freed even if error occurs later
    // ... use ptr ...
}
```

**Example – volatile defer for critical cleanup:**

```paxsy
volatile defer free(critical_ptr);   // ensures deallocation is never optimised away
```

**Example – multiple defers:**

```paxsy
use std;

func main(): Void {
    defer std::inout::println("First defer");   // printed last
    defer std::inout::println("Second defer");  // printed second
    std::inout::println("Inside function");
} // Output:
  // Inside function
  // Second defer
  // First defer
```

`defer` is particularly useful when a function has multiple exit points, ensuring that cleanup code is not duplicated.

---

# Error Handling

Paxsy uses a simple error handling model based on return values and explicit handling. Any function that may fail can return an error value. **Every type is capable of holding an error** – a value is either a normal value or an error (represented as an integer code). The idiomatic way is to use `try` and `catch`.

It is important to distinguish between three distinct sentinel values:
- `none` – indicates an uninitialised or deliberately undefined value for nullable types (`T?`). The memory is not overwritten.
- `null` – indicates a pointer (`&T`) that does not point to valid memory.
- `error` – an expression used to generate an error value within a function returning `!`; it aborts the function and returns an error code.

## Generating Errors with `error`

`error` is an expression that generates an error and immediately aborts the current function, returning the specified integer value as an error. To return the error, you must use `return error <expression>;`.

```paxsy
func divide(a: Int32, b: Int32): Int32! {
    if b == 0 {
        return error 1;   // return error code 1
    }
    return a / b;
}
```

The error code may be any integer expression. It is the caller's responsibility to interpret the error code appropriately.

## Error‑Carrying Types

Any type that can carry an error must be suffixed with `!`. This suffix indicates that a variable may hold either a normal value or an error value.

```paxsy
let var1: Void! = error 5;   // Ok: Void! can carry an error
let var2: Void = error 5;    // Error: Void cannot carry an error
let var3: Int32! = error 1;  // Ok: Int32! can carry an error
let var4: Int32 = error 1;   // Error: Int32 cannot carry an error
```

If a function may return an error, its return type must be suffixed with `!`. For example, `Int32!` means the function returns either an `Int32` or an error.

## Propagating Errors with `try`

To propagate an error from a called function to the current function (which must also be able to return an error), use the `try` prefix operator. If the expression results in an error, `try` immediately returns that error from the current function. If it succeeds, `try` yields the successful value.

`try` can only be used inside a function whose return type is marked with `!`. For example, a function returning `Int32!` can use `try`; a plain `Int32` function cannot.

```paxsy
func read_config(path: Char[256]): Char[256]! {
    let file = try std::file::open(path);   // propagates error if any
    let content = try std::file::read(file);
    return content;
}
```

## Handling Errors with `catch`

To handle an error on the spot rather than propagate it, use the postfix `catch` block. `catch` captures the error value in a named variable and executes a block. The block must return a value of the same type as the expression's successful type.

**Syntax:**

```paxsy
<expression> catch |<name>| {
    <statements>
    // must return a value of the expected type
}
```

**Examples:**

```paxsy
// Handle inline, provide a fallback value
let value: Int32 = divide(10, 0) catch |e| {
    std::inout::println("error code: {e}");
    return 0;   // return from the catch block (which yields the value for the assignment)
};

// Handle and continue without a value (side effects only) — still must return a value
let result: Int32 = divide(10, 0) catch |e| {
    std::inout::println("divide failed: {e}");
    return 0;   // or any default value
};
```

Assigning a potentially error‑producing expression to a variable without handling the error is not allowed; you must use `try` to propagate or `catch` to handle it. The compiler will enforce that errors are not silently ignored.

**Complete example with heap allocation failure:**

```paxsy
use std;

func allocate_and_use(): Void! {
    let buf: &Int32 = alloc none as Int32;
    if buf == null {
        return error 2;   // allocation failure
    }
    defer free buf;
    // ... use buf ...
}

func main(): Void {
    try allocate_and_use() catch |e| {
        std::inout::println("Allocation failed with code {e}");
    };
}
```

---

# Compile‑Time Constants (`comptime`)

Paxsy distinguishes between compile‑time values and type aliases. Compile‑time values are evaluated at compile time and are inlined wherever used.

`comptime` is a universal container that can hold values, types, code fragments, functions, blocks, and more.

## Constant Values

`comptime` defines a **value** that is evaluated at compile time. The value is substituted directly at compile time. No memory is allocated for the constant at runtime.

A `comptime` declaration must include the value at the point of declaration. There is no deferred assignment. The type is inferred from the initial value and cannot be specified explicitly.

**Valid forms:**

```paxsy
comptime MAX_SIZE = 1024;           // Ok: inferred type
comptime PI = 3.14159;              // Ok: inferred type
comptime T = Int32;                 // Stores a type
```

**Invalid forms:**

```paxsy
comptime N: Int32 = 5;    // Error: explicit type not allowed
comptime N;               // Error: missing value
```

**Semantics:** Once assigned, a constant cannot be reassigned. The value is substituted directly at compile time.

Constants can be used anywhere a constant expression is required, such as array sizes, initializers, and in other constants.

```paxsy
comptime ARRAY_SIZE = 5;
comptime PI = 3.14159;
let arr[ARRAY_SIZE]: Int32;          // array of 5 integers
let radius: Real64 = PI * 2.0;
```

## Compile‑Time Types

`comptime` can also store types in named constants:

```paxsy
comptime T = Int32;                  // Store type in compile‑time constant
let value: T = 42;                   // value is Int32
```

## Constant Functions (Macros)

A constant function (also called a `comptime` function) is a compile‑time function that returns a value. It is declared with `comptime`, a name, parameters, and a body that returns a value. The body can be a block with a `return` statement, or a single expression.

**Important:** `comptime` functions behave as **macros** – they are expanded at compile time, and their arguments must be compile‑time constants. They can be used in constant expressions and are evaluated purely during compilation.

```paxsy
comptime square(x: Int32): Int32 = x * x;
comptime cube(x: Int32): Int32 {
    return x * x * x;
}
```

Constant functions can be used in constant expressions and can call other constant functions.

```paxsy
comptime array_size = square(5) + 1;   // 26
let my_array[array_size]: Int32;
```

Constant functions cannot perform I/O, allocate dynamic memory, or call non‑constant (runtime) functions. They are evaluated purely at compile time.

Here is an example of a constant function with a block returning a value:

```paxsy
comptime pwr(num: Int) = { num * num };
```

This is equivalent to a function that returns the square, but the braces indicate a block that yields a value. All paths must return a value.

## Compile‑Time Blocks

`comptime` blocks can have optional names and are evaluated at compile time:

```paxsy
comptime {                          // Unnamed block
    let sum: Int32 = 0;
    for 0..9 |i| { sum += i; }
    // The result can be stored in a comptime variable declared inside the block
    comptime RESULT = sum;          // RESULT = 45 at compile time
}

comptime compute_constants {        // Named block
    let value = 3 * 7;
    // ...
}
```

Note that `comptime` variables declared inside a block must be initialised and their type is inferred.

---

# Modules

Paxsy uses a module system to organise code and control visibility. The `module` keyword is used to declare a module within a file.

## Module Declaration

A module can be named or unnamed.

### Named Module

```paxsy
module mymodule {
    // code here
}
```

All declarations inside a named module are accessible from outside only through the module name using the `::` operator: `mymodule::symbol`.

### Unnamed Module

```paxsy
module {
    // code here
}
```

Declarations inside an unnamed module are globally accessible (without a prefix) within the entire project.

### Top‑Level Declarations

Any declaration placed outside a module is **private** to the current file and is not visible to other files.

## Example

```paxsy
// file1.px
module fl {
    func public_func_file1(): Void {}
}
func private_func_file1(): Void {}   // not visible outside

// file2.px
module {
    func public_func_file2(): Void {}
}
func private_func_file2(): Void {}

// file3.px
func private_func_file3(): Void {}   // not visible

// main.px
fl::public_func_file1();   // OK
// fl::private_func_file1(); // error
public_func_file2();      // OK (unnamed module)
// private_func_file2();    // error
// private_func_file3();    // error
```

## Accessing Module Members Inside the Same File

Within a file, all modules are visible to each other. You can refer to a named module's members by its name, even from other modules in the same file.

```paxsy
module m1 {
    let var: Int32 = 5;
}
module m2 {
    comptime St = Struct [ // ... ];
    func attribute(): Int32 {
        return m1::var;   // access another module in the same file
    }
}
```

## The `use` Directive

To bring symbols from a module into the current scope, use the `use` directive.

**Syntax:**

- `use <module_name>;` – imports the whole module, making its symbols available without prefix.
- `use <module_path>::{symbol1, symbol2};` – imports specific symbols from a module.
- `use <module_path>::*;` – imports all symbols (equivalent to the first form).

The `<module_path>` is a sequence of identifiers separated by `::`, e.g., `std::inout`.

**Important**: `use` can only refer to **modules**, not individual files. You cannot use a file path directly.

**Examples:**

```paxsy
use std::inout;                     // import whole module
std::inout::println("Hello");       // fully qualified call

use std::inout::{println, print};   // import specific functions
std::inout::println("Hello");       // still fully qualified

use std::inout::*;                  // import all symbols
std::inout::println("Hello");
```

## Project‑Level Modules (in `<project>.toml`)

The `[modules]` section in `<project>.toml` serves to **declare and load** modules (libraries or local source directories) for the whole project.

A module can be:
- An installed package (managed by `paxsy‑lib`).
- A local source directory (relative path).

Example `<project>.toml`:

```toml
[modules]
std = "std"                     // standard library package
mylib = "./lib/mylib"           // local source directory
crypto = "crypto"               // installed package
```

These modules become **available** to all source files, but are **not automatically imported** – each file must still `use` them explicitly if it needs their symbols.

## External Dependencies

External libraries are specified in the project configuration (`<project>.toml`). The compiler will automatically make their symbols available according to the module system. Typically, a library provides one or more named modules; you can use them by prefixing with the module name and `::` (unless imported with `use`).

---

# Concurrency

Paxsy provides lightweight processes with message‑passing communication, similar to Erlang/Elixir. Processes are isolated, share no memory, and communicate exclusively via messages.

## Process Definition

A process behaviour is defined using the `proc` keyword, followed by a name and a block of code. This block is executed when a process is spawned.

```paxsy
proc Pinger {
    while true {
        receive {
            case {"ping", none} |none, from| {
                from <- {"pong", self};
            }
            else { break; }
        }
        std::time::sleep(1000);
    }
}
```

## Spawning a Process

To create a new process, use the `spawn` keyword followed by either a `proc` name or an inline block. The `spawn` expression returns a `Thread` value (the process ID, or PID) that can be used to send messages to the process.

```paxsy
let pinger: Thread = spawn Pinger;
let printer: Thread = spawn {
    while true {
        receive {
            case {"print", none} |none, from| {
                std::inout::println("pid: {from}");
                from <- {"ok", self};
            }
            else { break; }
        }
        std::time::sleep(1000);
    }
};
```

## The `Thread` Type

The `Thread` type represents a process identifier. It can be stored, compared, and used as the target for sending messages.

## Sending Messages

Messages are sent using the `<-` operator: `target <- message`. The message can be any value – a tuple, an integer, a string, etc. The sender does not block; the message is delivered asynchronously.

```paxsy
pinger <- {"ping", self};
printer <- {"print", self};
```

## Receiving Messages

A process receives messages using the `receive` block. Inside the block, you provide one or more `case` branches to match incoming messages. The `case` syntax: `case pattern |captures| { ... }`. The pattern can be a literal or a tuple pattern. After the `|`, you can specify capture variables for parts of the message (e.g., the payload, the sender PID). If a part is not needed, use `none` as a placeholder.

An optional `else` branch is executed if no pattern matches; if omitted, unmatched messages are discarded.

```paxsy
receive {
    case {"pong", none} |none, from| {
        std::inout::println("got pong from {from}");
    }
    case {"ok", none} |none, from| {
        std::inout::println("got ok from {from}");
    }
    else {
        std::inout::println("unknown message");
        break;
    }
}
```

## The `self` Expression

Inside a process, `self` returns the `Thread` of the current process. This is useful for replying to the sender.

## Blocking Behaviour

`receive` is blocking: if no matching message is immediately available, the process waits until one arrives. If an `else` branch is present and no match is found, the `else` block is executed; otherwise, the process waits indefinitely.

## Example: Ping‑Pong with Print

```paxsy
use std;

proc Pinger {
    while true {
        receive {
            case {"ping", none} |none, from| {
                from <- {"pong", self};
            }
            else { break; }
        }
        std::time::sleep(1000);
    }
}

func main(): Void {
    let pinger: Thread = spawn Pinger;
    let printer: Thread = spawn {
        while true {
            receive {
                case {"print", none} |none, from| {
                    std::inout::println("pid: {from}");
                    from <- {"ok", self};
                }
                else { break; }
            }
            std::time::sleep(1000);
        }
    };

    pinger <- {"ping", self};
    printer <- {"print", self};

    while true {
        receive {
            case {"pong", none} |none, from| {
                std::inout::println("got pong from {from}");
            }
            case {"ok", none} |none, from| {
                std::inout::println("got ok from {from}");
            }
            else { break; }
        }
        std::time::sleep(1000);
    }
}
```

---

# Inline Assembly

The `asm` statement allows you to embed raw assembly code directly into your Paxsy program. The syntax is:

```paxsy
asm <string_literal>;
```

The string literal contains assembly instructions. The `asm` statement can appear anywhere a normal statement is allowed. The string is passed verbatim to the assembler; no validation is performed by the compiler.

**Example:**

```paxsy
func main(): Void {
    asm "mov eax, 42";
    asm "add eax, 10";
}
```

**Important:** Always use `volatile asm` when the assembly must not be reordered or removed, e.g., for device I/O or timing. The `volatile` keyword ensures the assembly instruction is emitted exactly as written, even if the compiler would otherwise consider it redundant.

```paxsy
volatile asm "outb 0x80, al";   // prevents reordering
```

---

# Volatile

The `volatile` keyword forces the compiler to emit the annotated code exactly as written, without any optimisation, reordering, or removal. This is critical for memory‑mapped I/O, interrupt handlers, precise timing, and any situation where the compiler’s assumptions about side effects or dead code are unsafe.

## Syntax

`volatile` can be applied to statements, blocks, or used as a modifier on `asm` and `defer`.

- **Single statement:** `volatile <statement>;`
- **Block:** `volatile { <statements> }`
- **With `asm`:** `volatile asm "..." ;`
- **With `defer`:** `volatile defer <statement>;`

## Examples

**Single Statement:**
```paxsy
volatile let flag: Bool = true;   // prevents the variable from being optimised away
volatile if (status & 0x01) {
    // critical section
}
```

**Block:**
```paxsy
volatile {
    let reg = read_mmio(0x4000);
    if reg & 0x02 {
        // ...
    }
}
```

**Precise Delay Loop:**
```paxsy
volatile for i in 0..1000 { pass; }   // each pass emits a NOP, not optimised
```

**Defer with Volatile:**
```paxsy
volatile defer free(ptr);   // ensures the deallocation is never removed
```

**Inline Assembly:**
```paxsy
volatile asm "cli";   // disable interrupts, must not be reordered
```

## When to Use Volatile

- **Memory‑mapped I/O:** Reading/writing hardware registers that change outside program control.
- **Interrupt handlers:** Variables shared with an interrupt service routine.
- **Timing loops:** Deliberate delays where each iteration must be preserved.
- **Critical assembly:** Instructions like `cli`, `sti`, or `outb` that must not be reordered.

**Caution:** Overuse of `volatile` can degrade performance. Use it only when necessary.

---

# Compile‑Time Contexts

The `comptime` keyword forces the code inside a `comptime` block or statement to be evaluated at compile time. If it cannot be fully evaluated, a compile error is issued.

## Comptime Statement

```paxsy
comptime <statement>;
```

## Comptime Block

```paxsy
comptime {
    <statements>
}
```

This is useful for compile‑time computation and generating static data.

## Example

```paxsy
comptime {
    let sum: Int32 = 0;
    for 0..9 |i| {
        sum += i;
    }
    comptime RESULT = sum;   // RESULT becomes 45 at compile time
}
```

---

# Miscellaneous Instructions

## pass – No Operation

The `pass` statement performs no operation but **emits a real machine `NOP` instruction** (or equivalent). Unlike an empty statement (`;`), `pass` occupies space and consumes CPU cycles. It is useful for:

- Busy‑wait loops that require a deliberate delay.
- Alignment padding.
- Placeholder code that must remain during development.
- Breakpoints in debugging.

```paxsy
pass;   // emits a NOP
```

**Example – busy‑wait loop:**

```paxsy
let i: Int32 = 0;
while i < 1000000 {
    pass;   // emits a real NOP each iteration
    i++;
}
```

**With volatile to guarantee preservation:**

```paxsy
volatile for i in 0..1000 { pass; }   // guaranteed NOPs, not optimised
```

`pass` is distinct from an empty statement `;`, which is a syntactic placeholder and produces no code.

---

# String Literals

A string literal is a sequence of characters enclosed in double quotes, e.g., `"Hello"`. The type of a string literal is `Char[]` (a stack‑allocated array of UTF‑8 code units, null‑terminated).

String literals support **interpolation** using the `{expression}` syntax inside the string. Any expression can be placed inside `{}`; it is evaluated and converted to a string, and the result is inserted at that position.

```paxsy
let num: Int32 = 5;
let st: Char[] = "num: {num}";          // "num: 5"
let calc: Char[] = "sum: {num + 3}";    // "sum: 8"
```

**Rules:**
- Any expression can be placed inside `{}`.
- The expression is evaluated and converted to a string.
- The result is inserted into the string at that position.
- The type of the string remains `Char[]`.

When assigning a string literal to a fixed‑size array of `Char`, the target must be large enough to hold the string (including the null terminator). If the target is larger, the string is padded with null bytes.

```paxsy
let name[8]: Char = "Tom";   // 'T','o','m',0,0,0,0,0
let name2[4]: Char = "Tom";  // 'T','o','m',0  (exact size)
let name3[3]: Char = "Tom";  // Error: not enough space (null terminator needed)
```

String literals are implicitly convertible to arrays of `Char` of appropriate size. A compile error is issued if the target array is too small.

**Character Type Differences:**
- `UTF8` → UTF‑8 code unit (1 byte, range 0–255)
- `UTF16` → UTF‑16 code unit (2 bytes)
- `UTF32` → UTF‑32 code unit (4 bytes)

---

# Coding Standard

## General Principles

Code should be understandable to a developer who did not participate in its writing.
- The formatting style must be consistent throughout the entire project.
- Preference is given to English vocabulary for identifiers and comments.
- Syntactic constructs must follow the Paxsy language specification.

## File Organisation

### File Header

Every source file should begin with a file header comment containing:
- Copyright and license information
- A brief description of the file's purpose
- The module name (if applicable)

```paxsy
/*
 * Copyright (C) 2026 John Doe <john.doe@example.com>
 * Distributed under the MIT License (see LICENSE file).
 *
 * Module: user_management
 * Provides user authentication and profile management functions.
 */
```

### Import Organisation

Imports should be organised in the following order, with a blank line between groups:

1. Standard library modules
2. Third‑party library modules (if any)
3. Local project modules (if any)

```paxsy
use std::inout;
use std::file;
use std::time;

use std::hash;
use std::web;

use local::database;
use local::config;
```

### Module Structure

Each module should be self‑contained and have a single, well‑defined responsibility. Related functions should be grouped together within the module.

```paxsy
module user_management {
    // Type definitions
    comptime User = Struct [ // ... ];
    
    // User creation and deletion
    func create_user(// ...): User! { // ... }
    func delete_user(// ...): Void! { // ... }
    
    // User queries
    func find_user(// ...): User? { // ... }
    func list_users(// ...): User[] { // ... }
}
```

## Naming Conventions

### Variables and Functions (snake_case)

Variables, function names, and parameters should use `snake_case` (lowercase with underscores between words).

```paxsy
let user_name = "Alice";
let max_connections = 100;

func calculate_total(items: Item[]): Int32 {
    // ...
}

func process_user_request(request: Request): Response {
    // ...
}
```

**Rationale:** `snake_case` improves readability for longer names and is consistent with the standard library's naming style. It clearly separates words, reducing ambiguity.

### Types (PascalCase)

Types (structures, unions, enums) should use `PascalCase` (each word capitalised, no underscores).

```paxsy
comptime User = Struct [ // ... ];
comptime ResponseCode = Enum [ OK, ERROR, TIMEOUT ];
comptime NetworkConnection = Union [ // ... ];
```

**Rationale:** `PascalCase` distinguishes types from variables and functions at a glance, making code more readable. This convention is common in many systems programming languages.

### Compile‑Time Constants (SCREAMING_SNAKE_CASE)

Compile‑time constants (declared with `comptime`) should use `SCREAMING_SNAKE_CASE`.

```paxsy
comptime MAX_BUFFER_SIZE = 1024;
comptime DEFAULT_PORT = 8080;
comptime PI = 3.14159;
```

**Rationale:** `SCREAMING_SNAKE_CASE` clearly identifies compile‑time constants and distinguishes them from runtime variables. This helps developers recognise that these values are evaluated at compile time and cannot be changed at runtime.

### Private vs Public

- Public symbols (exported from a module) should follow the standard naming conventions.
- Private symbols (internal to a module or file) may use the same conventions, but consider prefixing with an underscore to make their visibility clear:

```paxsy
module example {
    func public_function(): Void { // ... }
    func _internal_helper(): Void { // ... }   // private
}
```

**Rationale:** Explicitly marking private symbols helps maintainers understand which functions are part of the public API and which are internal implementation details.

## Comment Styles

### File Comments

Every file should begin with a file header comment (see above).

### Documentation Comments

Use `///` for documentation comments that describe functions, types, and modules. These comments should appear immediately before the declaration.

```paxsy
/// `User` represents a registered user in the system.
/// 
/// Fields:
/// - `id`: Unique identifier
/// - `name`: Display name
/// - `email`: Contact email address
comptime User = Struct [
    id: Int32,
    name[]: Char,
    email[]: Char,
];

/// Calculates the total price of items in a shopping cart.
/// 
///  Arguments
/// * `items` - Array of items with `price` and `quantity` fields
/// 
///  Returns
/// Total price as a `Real64`, or an error if any item has negative quantity
func calculate_total(items: Item[]): Real64! {
    // ...
}
```

### Inline Comments

Use `//` for explanatory comments within function bodies. These should explain *why* the code does something, not *what* it does (the code itself should be self‑documenting).

```paxsy
func process_file(path: Char[]): Void! {
    let file = try std::file::open(path);
    defer std::file::close(file);   // Ensure file is closed even on error
    
    // Skip header line (the first 8 bytes are metadata)
    try std::file::seek(file, 8, SEEK_SET);
    
    // Process the data using the new format introduced in v2.0
    let data = try std::file::read(file, 1024);
    // ...
}
```

### Multi‑line Comments

Use `/* */` for longer comments or when commenting out blocks of code during debugging.

```paxsy
/*
 * The following algorithm implements the SHA‑256 hash function.
 * It processes the input in 512‑bit blocks and produces a 256‑bit digest.
 * 
 * For details, see FIPS PUB 180‑4.
 */
func sha256(data: Char[]): Char[32] {
    // ...
}
```

## Error Handling Conventions

### When to Use `try`

Use `try` when you want to propagate errors up to the caller and let the caller decide how to handle them.

```paxsy
func load_config(path: Char[]): Config! {
    let content = try std::file::read_file(path);   // Propagate errors
    return try parse_config(content);         // Propagate errors
}
```

### When to Use `catch`

Use `catch` when you can handle the error immediately, provide a fallback value, or log the error and continue.

```paxsy
let config = try load_config("config.json") catch |e| {
    std::inout::println("Warning: Using default config, error: {e}");
    return default_config();
};
```

### Avoid Swallowing Errors

Never ignore errors without handling them. Use `catch` and handle the error appropriately, even if only to log it.

```paxsy
// BAD: Silently ignoring an error
let result = try operation() catch { return 0; };

// GOOD: Logging the error and providing a fallback
let result = try operation() catch |e| {
    std::inout::println("Operation failed: {e}");
    return fallback_value;
};
```

## Function Organisation

Within a function, organise code in the following order:

1. Variable declarations
2. Input validation
3. Resource acquisition (with `defer` for cleanup)
4. Main logic
5. Return

```paxsy
func process_user_data(user_id: Int32, data: &Char): Int32! {
    // 1. Declarations
    let user_info = fetch_user(user_id);
    let connection = try std::db::connect();   // assume std::db
    defer std::db::disconnect(connection);   // Cleanup even on error
    
    // 2. Validation
    if user_info == null {
        return error 1;
    }
    
    // 3. Resource acquisition
    let transaction = try std::db::begin_transaction(connection);
    defer std::db::rollback(transaction);   // Rollback on error
    
    // 4. Main logic
    let result = try transform_data(user_info, data);
    let saved = try std::db::save(transaction, result);
    
    // 5. Commit and return
    try std::db::commit(transaction);
    return saved;
}
```

## Spacing and Line Length

- Indent using 4 spaces (not tabs).
- Maximum line length is 80 characters.
- Break long lines after commas, operators, or at logical points.

```paxsy
let result = calculate_complex_value(
    first_parameter,
    second_parameter,
    third_parameter,
);
```

## Braces Placement (K&R Style)

Opening braces should be on the same line as the statement, with a space before the brace.

```paxsy
if condition {
    statements;
} else {
    statements;
}

func example(param: Int32): Void {
    statements;
}

match value {
    case 1 { statements; }
    case 2 { statements; }
    else { statements; }
}
```

## Defer Usage

Use `defer` for any resource that needs cleanup, even if the function succeeds. This ensures resources are freed even on error paths.

```paxsy
func read_file(path: Char[]): Char[]! {
    let file = try std::file::open(path);
    defer std::file::close(file);   // Always close the file
    
    let data = try std::file::read(file, 1024);
    return data;
}
```

Multiple `defer` statements should be ordered logically (resources acquired later are freed first).

```paxsy
func process_data(): Void! {
    let resource1 = try acquire_resource1();
    defer release_resource1(resource1);
    
    let resource2 = try acquire_resource2();
    defer release_resource2(resource2);   // Freed before resource1
    
    // ...
}
```

## Pointer Usage Guidelines

- Use pointers sparingly; prefer stack‑allocated variables.
- When pointers are necessary, document the lifetime of the pointed‑to data.
- Avoid pointer arithmetic unless absolutely necessary (consider arrays instead).
- Never dereference a pointer without checking for `null`.

```paxsy
func process_buffer(buffer: &Int32, length: Int32): Void {
    if buffer == null {
        return error 1;
    }
    // Process buffer
}
```

## Pattern Matching Best Practices

- Use `match` for discrete values, not for ranges (use `if‑else` for ranges).
- Always include an `else` branch to handle unexpected values.
- No `break` is required after each `case`; control automatically exits the match block.

```paxsy
match status_code {
    case 200 { std::inout::println("OK"); }
    case 404 { std::inout::println("Not Found"); }
    case 500 { std::inout::println("Server Error"); }
    else { std::inout::println("Unknown code: {status_code}"); }
}
```

## Module Organisation

- Keep modules focused on a single responsibility.
- Use the module system to control visibility.
- Export only what is necessary.
- Document the public API of each module.

```paxsy
module user_service {
    // Exported types
    comptime User = Struct [ // ... ];
    comptime UserService = Struct [ // ... ];
    
    // Exported functions
    func create_user(// ...): User! { // ... }
    func find_user(// ...): User? { // ... }
    
    // Private helpers (not exported)
    func _validate_email(email: Char[]): Bool { // ... }
    func _hash_password(password: Char[]): Char[] { // ... }
}
```

## Code Example: Complete Well‑Structured Function

```paxsy
/*
 * Calculates the average score for a list of student results.
 * 
 *  Arguments
 * * `scores` - Pointer to an array of test scores (0‑100)
 * * `count` - Number of elements in the array
 * 
 *  Returns
 * The average score, or an error if the input is invalid.
 */
func calculate_average(scores: &Int32, count: Int32): Real64! {
    // 1. Validate input
    if scores == null or count <= 0 {
        return error 1;
    }
    
    // 2. Main logic
    let sum: Int32 = 0;
    for 0..(count-1) |i| {
        let score = scores[i];
        if score < 0 or score > 100 {
            return error 2;
        }
        sum += score;
    }
    
    // 3. Return result
    return sum as Real64 / count as Real64;
}
```

## Common Anti‑Patterns to Avoid

1. **Magic numbers**: Use named constants instead.

```paxsy
// BAD:
let buffer[1024]: Char;

// GOOD:
comptime BUFFER_SIZE = 1024;
let buffer[BUFFER_SIZE]: Char;
```

2. **Deep nesting**: Refactor deeply nested code into helper functions.

```paxsy
// BAD:
func process(x: Int32): Void {
    if condition1 {
        if condition2 {
            if condition3 {
                // ...
            }
        }
    }
}

// GOOD:
func process(x: Int32): Void {
    if not condition1 { return; }
    if not condition2 { return; }
    if not condition3 { return; }
    // ...
}
```

3. **Code duplication**: Extract repeated code into functions.

```paxsy
// BAD:
func process_a(): Void {
    let file = std::file::open("a.txt");
    // process
    std::file::close(file);
}
func process_b(): Void {
    let file = std::file::open("b.txt");
    // process
    std::file::close(file);
}

// GOOD:
func process_file(name: Char[]): Void {
    let file = std::file::open(name);
    defer std::file::close(file);
    // process
}
```
