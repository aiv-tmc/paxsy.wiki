# Contents

- [General Principles of Compiler Operation](#general-principles-of-compiler-operation)
- [Compiler Architectural Model](#compiler-architectural-model)
- [Working with paxsy](#working-with-paxsy)
- [Compiler Error Codes](#compiler-error-codes)

# General Principles of Compiler Operation

a **compiler** is a system program that translates source code written in a high‑level programming language into an equivalent sequence of machine instructions or bytecode suitable for execution on a target architecture or runtime environment; it analyzes the program’s structure, checks syntactic and semantic correctness, detects errors and warnings, builds an internal representation, performs optimizations on this representation, and then generates low‑level code that can be executed directly by the processor or virtual machine without reprocessing the original source text at runtime.

# Compiler Architectural Model

A modern compiler is traditionally structured as a pipeline of seven main phases, each performing a strictly defined task. Let's examine them in detail.

- **Preprocessor**: Performs preliminary processing of the source text before compilation begins.
- **Lexical Analysis (Lexer)**: Breaks the input character stream into meaningful units — tokens.
- **Syntax Analysis (Parser)**: Checks the grammatical correctness of the program and builds an Abstract Syntax Tree (AST).
- **Semantic Analysis**: Checks the logical (meaning) correctness of the program based on its syntactic structure.
- **Intermediate Representation (IR) Generation**: Transforms the AST into a low-level but machine-independent representation.
- **Code Optimization**: Improves program characteristics (speed, size) without changing its semantics.
- **Machine Code Generation**: Translates the optimized IR into instructions for the target processor.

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

**Description:**

General syntax error

**Causes and possible consequences:**
- An undefined syntax error, used as a general code

**Resolution:**
- Check the syntax of the construct according to the paxsy-lang specification

---

### **Code: 7A01**

**Description:**

Unexpected token

**Causes and possible consequences:**
- A token was encountered that does not match the current grammatical context

**Resolution:**
- Check the correct placement of operators
- Ensure keywords are correct
- Check for matching opening and closing symbols

---

### **Code: 7A02**

**Description:**

Unexpected end of file

**Causes and possible consequences:**
- The file ended in the middle of a construct

**Resolution:**
- Check for closing brackets, quotes
- Ensure all expressions are complete

---

### **Code: 7A03**

**Description:**

Invalid character

**Causes and possible consequences:**
- A character not allowed in the current context was encountered

**Resolution:**
- Remove or escape the invalid character

---

### **Code: 7A04**

**Description:**

Missing semicolon

**Causes and possible consequences:**
- A terminating semicolon is missing, causing ambiguity in statement boundaries

**Resolution:**
- Add `;` at the end of the statement

---

### **Code: 7A05**

**Description:**

Invalid expression

**Causes and possible consequences:**
- The construct does not match the language grammar

**Resolution:**
- Rewrite the expression according to the syntax

---

### **Code: 7A06**

**Description:**

Unclosed quote

**Causes and possible consequences:**
- Missing closing quote for a string literal

**Resolution:**
- Add a closing quote

---

### **Code: 7A07**

**Description:**

Mismatched parentheses/brackets

**Causes and possible consequences:**
- The number of opening and closing parentheses/brackets does not match

**Resolution:**
- Check the balance of parentheses/brackets

---

### **Code: E001**

**Description:**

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

**Description:**

Invalid escape sequence

**Causes and possible consequences:**
- An incorrect or unknown escape sequence in a string

**Resolution:**
- Correct the escape sequence according to the specification

---

### **Code: E003**

**Description:**

Unclosed string

**Causes and possible consequences:**
- A string literal continues to the end of the line/file without a closing quote

**Resolution:**
- Close the string with a quote

---

### **Code: E004**

**Description:**

Unknown character

**Causes and possible consequences:**
- The character does not match any token category of the language

**Resolution:**
- Remove or replace the character, or add its support to the lexer

---

### **Code: A400**

**Description:**

Type mismatch

**Causes and possible consequences:**
- An operation is applied to operands of incompatible types

**Resolution:**
- Cast types to compatible ones or change the operation

---

### **Code: A401**

**Description:**

Invalid cast

**Causes and possible consequences:**
- Attempt to cast between different (incompatible) types

**Resolution:**
- Use explicit casting or change the types

---

### **Code: A402**

**Description:**

Undefined variable

**Causes and possible consequences:**
- Using a variable without prior declaration

**Resolution:**
- Declare the variable before use

---

### **Code: A403**

**Description:**

Invalid operation

**Causes and possible consequences:**
- Operation not supported for the given type

**Resolution:**
- Use operations supported by the type

---

### **Code: A404**

**Description:**

Redeclaration

**Causes and possible consequences:**
- A variable/function is declared more than once in the same scope

**Resolution:**
- Remove the duplicate declaration or rename

---

### **Code: A405**

**Description:**

Undeclared symbol

**Causes and possible consequences:**
- Reference to a non-existent symbol

**Resolution:**
- Declare the symbol or correct the name

---

### **Code: A406**

**Description:**

Uninitialized variable

**Causes and possible consequences:**
- Using a variable without prior initialization

**Resolution:**
- Initialize the variable before use

---

### **Code: A407**

**Description:**

Assignment to const

**Causes and possible consequences:**
- Attempt to change the value of a constant variable

**Resolution:**
- Use a non-const variable or remove the assignment

---

### **Code: A408**

**Description:**

Type error

**Causes and possible consequences:**
- General error related to the type system

**Resolution:**
- Check the types of expressions and convert if necessary

---

### **Code: A409**

**Description:**

Unused variable

**Causes and possible consequences:**
- A declared variable is never used

**Resolution:**
- Remove the declaration or use the variable

---

### **Code: A40A**

**Description:**

Function does not end with a return statement

**Causes and possible consequences:**
- In the body of a function with a return type, a return command is missing

**Resolution:**
- Add a `return` statement to the function

---

### **Code: A40B**

**Description:**

Cannot change type of a constant variable

**Causes and possible consequences:**
- Attempt to use a type‑switch expression on a variable declared as `const`.

**Resolution:**
- Declare the variable without `const` if its type needs to be changed at runtime.

---

### **Code: A40C**

**Description:**

Type switch applied to a non‑variable symbol

**Causes and possible consequences:**
- A type‑switch expression was used on a function, label or compound type.

**Resolution:**
- Type switching is only available for mutable variables.

---

### **Code: A40D**

**Description:**

`def` variable missing type annotation

**Causes and possible consequences:**
- A variable declared with `def` does not have an explicit type specified.

**Resolution:**
- Add a type annotation after the colon, e.g. `def x: Int = 0;`.

---

### **Code: A40E**

**Description:**

`def` variable missing initialiser

**Causes and possible consequences:**
- A variable declared with `def` does not have an initialiser expression.

**Resolution:**
- Provide a value to initialise the variable, e.g. `def x: Int = 42;`.

---

### **Code: A40F**

**Description:**

`pro` variable must not have an initialiser

**Causes and possible consequences:**
- A prototype variable (`pro`) was given an initialiser.

**Resolution:**
- Remove the `=` and the initialiser; prototypes only declare a name and type.

---

### **Code: A410**

**Description:**

`pro` variable missing type annotation

**Causes and possible consequences:**
- A prototype variable does not specify a type.

**Resolution:**
- Add a type annotation, e.g. `pro x: Int;`.

---

### **Code: A411**

**Description:**

`del` applied to an invalid target

**Causes and possible consequences:**
- `del` was used on a function, label, or constant, which cannot be deleted.

**Resolution:**
- Use `del` only on mutable variables that were previously declared in the same scope.

---

### **Code: A412**

**Description:**

Prototype function must not have a body

**Causes and possible consequences:**
- A function declared with `pro` was given a body block or expression.

**Resolution:**
- Remove the body or change the modifier to `def` if you intend to provide a definition.

---

### **Code: A413**

**Description:**

`def` function missing a body

**Causes and possible consequences:**
- A function declared with `def` does not have a body.

**Resolution:**
- Add a body to the function definition, or use `pro` if only a forward declaration is needed.

---

### **Code: A414**

**Description:**

`def` function cannot have a `none` body

**Causes and possible consequences:**
- A `def` function was given the special `none` stub instead of a real body.

**Resolution:**
- Provide an actual function body or use `pro` for a forward declaration without implementation.

---

### **Code: A415**

**Description:**

Prototype parameter must not have a default value

**Causes and possible consequences:**
- A parameter in a `pro` function signature was given a default argument.

**Resolution:**
- Remove the default value; defaults are only allowed in full definitions.

---

### **Code: A416**

**Description:**

Return type mismatch

**Causes and possible consequences:**
- The type of the expression in a `return` statement does not match the function's declared return type.

**Resolution:**
- Change the expression type or add an explicit cast.

---

### **Code: A417**

**Description:**

Duplicate function body

**Causes and possible consequences:**
- A second body was provided for a function that already has a definition.

**Resolution:**
- Keep only one `def` with a body; all other declarations must be `pro` or repeats of the prototype.

---

### **Code: A418**

**Description:**

Redeclaration of a symbol as a different kind

**Causes and possible consequences:**
- An existing name (variable, function, label) is being reused with a different symbol category.

**Resolution:**
- Choose a unique name for each symbol.

---

### **Code: A419**

**Description:**

Void function must not return a value

**Causes and possible consequences:**
- A `return` statement inside a function with return type `Void` includes an expression.

**Resolution:**
- Use `return;` without a value, or remove the expression.

---

### **Code: A41A**

**Description:**

Cast to a constant forbidden

**Causes and possible consequences:**
- An attempt was made to change the type of a constant through a cast operation.

**Resolution:**
- Declare the variable as non‑const if runtime type changes are required.

---

### **Code: 4C00**

**Description:**

Unknown preprocessor directive

**Causes and possible consequences:**
- The preprocessor encountered a directive it does not recognize

**Resolution:**
- Check the spelling and ensure the used directive is supported

---

### **Code: 4C01**

**Description:**

Preprocessor directive too long

**Causes and possible consequences:**
- The length of the directive exceeds the allowed limit

**Resolution:**
- Shorten the directive or break it into multiple lines

---

### **Code: 4C02**

**Description:**

Macro definition error

**Causes and possible consequences:**
- Failed to define a macro (e.g., due to incorrect syntax or overflow)

**Resolution:**
- Check the correctness of the macro definition

---

### **Code: 4C03**

**Description:**

Incorrect preprocessor directive

**Causes and possible consequences:**
- The directive contains a syntax error or invalid arguments

**Resolution:**
- Ensure correct usage of the directive according to the documentation

---

### **Code: 4C04**

**Description:**

Undefined macro

**Causes and possible consequences:**
- A macro or identifier was used that was not defined

**Resolution:**
- Define it before use or check conditional compilation logic

---

### **Code: 4C05**

**Description:**

Recursion in macro

**Causes and possible consequences:**
- Direct or indirect recursion detected during macro expansion

**Resolution:**
- Modify the macro definition to avoid self-reference

---

### **Code: 4C06**

**Description:**

Duplicate preprocessor directive

**Causes and possible consequences:**
- A duplicate directive was encountered

**Resolution:**
- Use protective mechanisms (#if !defined()) for definitions

---

### **Code: 4C07**

**Description:**

User-defined compilation error triggered by the #error directive.

**Causes and possible consequences:**
- The preprocessor encountered a #error directive.
- Used to intentionally stop compilation and output a custom diagnostic message.
- Commonly employed to guard against unsupported target platforms, invalid configuration macros, or missing prerequisites.
- Compilation is halted and the specified message is emitted as a fatal error.

**Resolution:**
- Examine the condition that leads to the #error directive.
- Modify the code or compilation settings so that the directive is not activated, or provide the required environment/macro definitions.
- If the error is deliberate, update the build configuration to meet the expectations of the code.

---

### **Code: FF00**

**Description:**

Error creating compilation file

**Causes and possible consequences:**
- The compiler cannot create the output file

**Resolution:**
- Check write permissions for the output directory and available disk space

---

### **Code: 6B00**

**Description:**

Memory allocation error

**Causes and possible consequences:**
- Insufficient memory or heap corruption. Unable to allocate memory, potential crash

**Resolution:**
- Free unused memory
- Check for memory leaks
- Increase available memory

---

### **Code: 6B01**

**Description:**

Memory overflow (buffer overflow)

**Causes and possible consequences:**
- Exceeded allocated buffer or stack. Memory corruption, undefined behavior

**Resolution:**
- Check array bounds
- Use dynamic allocation appropriately

---

### **Code: 6B02**

**Description:**

Invalid deallocation

**Causes and possible consequences:**
- Attempt to free already freed memory
- Freeing memory not allocated via standard mechanisms (like malloc)

**Resolution:**
- Ensure paired allocation/deallocation
- Use memory debugging tools

---

### **Code: 2300**

**Description:**

Division by zero

**Causes and possible consequences:**
- The denominator in a division operation is zero

**Resolution:**
- Check the denominator's value before division

---

### **Code: 2301**

**Description:**

Out of bounds access

**Causes and possible consequences:**
- Array index is outside the valid range

**Resolution:**
- Check array bounds before index access

---

### **Code: 2302**

**Description:**

Overflow

**Causes and possible consequences:**
- The result of an arithmetic operation exceeds the maximum value for the type

**Resolution:**
- Use types with larger capacity
- Check boundaries before operations

---

### **Code: 8200**

**Description:**

File not found

**Causes and possible consequences:**
- The specified file does not exist or is inaccessible. Unable to open file for reading/writing

**Resolution:**
- Check the file path and its existence

---

### **Code: 8201**

**Description:**

File already open / Attempt to reopen file

**Causes and possible consequences:**
- Attempt to reopen an already opened file without closing it in between

**Resolution:**
- Ensure the file is correctly closed before reopening

---

### **Code: 8202**

**Description:**

File access denied

**Causes and possible consequences:**
- Insufficient permissions to read or write the file

**Resolution:**
- Check file and directory permissions

---

### **Code: 8203**

**Description:**

File read error

**Causes and possible consequences:**
- An error occurred while reading data from the file

**Resolution:**
- Check file integrity and media availability

---

### **Code: 8204**

**Description:**

File write error

**Causes and possible consequences:**
- Failed to write data to the file

**Resolution:**
- Free up disk space or check write permissions

---

### **Code: 8900**

**Description:**

Multiple conflicting modification flags

**Causes and possible consequences:**
- Several modification flags were specified that conflict with each other

**Resolution:**
- Specify only one modification flag

---

### **Code: 8901**

**Description:**

Invalid flag

**Causes and possible consequences:**
- A flag was specified that is not supported by the compiler

**Resolution:**
- Check the list of supported flags and use only those

---

### **Code: 8902**

**Description:**

No source file specified

**Causes and possible consequences:**
- The compiler was not provided with a source file to compile

**Resolution:**
- Specify the path to the source file in the command line arguments
