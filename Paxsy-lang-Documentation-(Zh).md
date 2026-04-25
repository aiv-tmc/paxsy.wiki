# 目录

- [程序结构](#程序结构)
  - [语句](#语句)
  - [预处理器指令](#预处理器指令)
  - [入口点](#入口点)
  - [注释](#注释)
  - [编译](#编译)
- [数据类型](#数据类型)
  - [修饰符](#修饰符)
  - [内存](#内存)
  - [引用](#引用)
  - [指针](#指针)
  - [数据类型转换](#数据类型转换)
  - [类型定义](#类型定义)
- [容器](#容器)
  - [变量](#变量)
  - [数组](#数组)
  - [结构体](#结构体)
  - [对象](#对象)
- [条件结构](#条件结构)
  - [条件表达式](#条件表达式)
  - [if / else 结构](#if--else-结构)
  - [三元运算符](#三元运算符)
  - [match-case](#match-case)
- [函数、标签与循环](#函数标签与循环)
  - [循环](#循环)
  - [函数](#函数)
  - [标签](#标签)
- [动态内存](#动态内存)
  - [程序内存组织与段结构](#程序内存组织与段结构)
  - [内存分配与释放](#内存分配与释放)
  - [动态内存管理](#动态内存管理)
- [与处理器交互](#与处理器交互)
  - [处理器信号](#处理器信号)
  - [处理器寄存器](#处理器寄存器)
- [预处理器](#预处理器)
  - [基本原理](#基本原理)
  - [主要预处理器指令](#主要预处理器指令)
- [编码规范，Pl26v1](#编码规范pl26v1)
  - [一般原则](#一般原则)
  - [标识符的选择与书写](#标识符的选择与书写)
  - [注释](#注释-1)
  - [代码可读性约定](#代码可读性约定)

# 程序结构

## 语句

程序由一组语句组成。每个语句执行一个特定的操作。每个语句以分号 `;` 结束。

```cpp
io.println("Hello, World!");
```

## 预处理器指令

在上面的例子中，字符串被输出到控制台。要使用控制台输出，必须在源文件开头使用 `using` 指令包含 `inout` 库。

```cpp
#using "inout"      // 包含 inout 库
```

`using` 和 `import` 指令是预处理器指令。每条预处理器指令单独占一行。与以分号结束的普通语句不同，预处理器指令的结束由换行符表示。此外，指令必须以井号 `#` 开头。`using` 指令指定在代码的该位置包含哪些库，而 `import` 指令则指定包含外部文件。

若要更詳細地了解预处理器，請參閱 [预处理器](#预处理器) 章節。

## 入口点

每个程序的执行都从入口点开始——即在 `entry` 预处理器指令中指定的标签：

```cpp
#entry start

start:
    /* 代码 ... */
```

要正确退出程序，使用 "signal(0x60) 0x80" 指令。

```cpp
signal(0x60) 0x80;
```

有關訊號的更詳細研究，請參閱 [与处理器交互](与处理器交互) 章節。

该语句终止程序执行，将控制权返回给启动程序的环境。

## 注释

源代码可以包含注释。注释有助于理解程序的目的及其各个部分的作用。在编译过程中，注释会被忽略，不会影响应用程序的运行或大小。

注释有两种类型：*单行* 和 *多行*。
多行注释用 `/* 注释文本 */` 括起来。它可以跨越多行：

```cpp
#using "inout"
#entry @start
/*
 * 定义 start 函数
 * 在屏幕上打印消息 "Hello, World!"
 */
def start(Null): Null {
    io.println("Hello, World!");
    signal(0x60) 0x80;
    return Null;
}
```

单行注释放在双斜杠 `// 注释文本` 之后，位于一行内：

```cpp
#using "inout"                      // 包含 inout 库
#entry @start                       // 初始化 start 入口点

def start(Void): Void {             // 定义 start 函数
    io.println("Hello, World!");    // 在屏幕上打印字符串
    signal(0x60) 0x80;              // 终止程序
    return Null;                    // 任何函数都必须以 'return' 区域结束
}                                   // 函数结束
```

## 编译

从源代码创建可执行文件包含两个全局阶段：
- 预处理器处理所有预处理器指令。
- 编译器处理每个源代码文件，并从中创建包含机器码的目标文件。例如，代码可能分布在多个源文件中，每个文件都会生成一个单独的目标文件。

# 数据类型

paxsy-lang 中的类型系统是一个基础概念，它决定了程序如何处理数据类型。该语言使用静态、名义化和主要强类型的类型系统。

- `Int` — 整型。

存储整数。

```cpp
def apples: Int = 10;
```

- `Real` — 浮点数。

使用 *IEEE 754* 格式。存储 *近似* 值。

```cpp
def pi: Real = 3.14;
def speed: Real = 120.5;
```

- `Char` — 字符。

存储一个 ASCII 字符集中的字符。

```cpp
def letter: Char = 'A';
def newline: Char = '\n';
```

- `Auto` — 自动适应传入数据的类型。

存储任何类型的数据。

```cpp
def var: Auto = 5;  // var: Int
var = 'C';      // var: Char
```

- `Void` — 无类型。

表示该值不转换为特定的数据类型。

```cpp
def value: Void = 4; // 注意：给 Void 赋值可能不合逻辑

def function(Null): Null {
    return /*0*/;   // 通常，返回类型为 Null 的函数不应该返回值
}
```

- `Bool` — 布尔值。

存储逻辑值 `true` 或 `false`。

```cpp
def isReady: Bool = true;
def isEmpty: Bool = false;
defx: Int = isReady;       // x = 1 (隐式转换)
```

- `Str` — 字符串。

存储一个字符串，即字符序列。

```cpp
def msg: Str = "Hello, World!";
```

- `Null` — 空类型。

不能存储任何数据；该类型不占用内存。

```cpp
def write(def msg: Str=none): Null {
    io.print("Hello, World!");
    return Null;
}

def pow(def num: Int=none): Null ->
    return num * num;   // 错误：不能对 Null 类型使用 return
```

## 修饰符

*修饰符* 是改变数据类型、变量、方法和类行为或特性的关键字。它们提供了对作用域、生命周期和其他方面的控制。

理解修饰符对于编写正确、安全和高效的代码至关重要。它们是封装、多态和资源管理等原则的基础。

### unsigned 与 signed

控制整数值的解释方式。`unsigned` 指定无符号表示（只有正值），而 `signed` 指定有符号表示（`Int` 和 `Real` 的默认方式）。修饰符仅适用于数值类型。

```cpp
pro distance: unsigned Int;
pro delta: signed Int;
```

### volatile

告知编译器，变量的值可能在当前执行线程之外被更改（由硬件、中断处理程序或其他线程更改）。所有读取和写入都严格按照代码执行，不进行优化或寄存器缓存。

```cpp
pro status_register: volatile Int;
```

### const

值在初始化后不能被修改。

```cpp
def MAX_SIZE: const Int = 100;
// MAX_SIZE = 200;      // 错误
```

值不能被修改，并且在转换为汇编后，常量会被放置在 .rodata 段中。

### fixed

在编译时将对常量的引用直接替换为其实际值。

```cpp
def const MAX_SIZE: Int = 100;
// MAX_SIZE = 200           // 错误

def num: Int = MAX_SIZE;    // num: Int = 100;
```

### close
TODO:   这里目前还没有内容 :(

### open
TODO:   这里目前还没有内容 :(

### extern

声明一个变量或函数，但 *不定义* 它。

```cpp
// File.hp
pro extern globalCounter: Int;  // 声明
// File.px
def globalCounter: Int = 10;    // 定义
```

### static

变量在函数调用之间保留其值。只创建一次。

```cpp
def counter(Null): Null {
    def static count: Int = 0;  // 只初始化一次！
    count++;
    io.println("%", count);      // 假设为标准输出
    return Null;
}

counter();                      // 1
counter();                      // 2
counter();                      // 3
```

### regis

请求将变量放置在处理器寄存器文件中。不能获取此类变量的地址。对结构体和数组忽略此修饰符。

```cpp
def regis counter: Int = 0;
```

### inline

建议编译器将函数体直接嵌入调用处，以消除调用开销。仅对函数有效。实际是否内联取决于优化器。

```cpp
def inline max(def a: Int, def b: Int): Int ->
    return a > b ? a : b;
```

## 内存

可以指定为数据类型分配的内存大小。在类型右侧用尖括号指定字节数：

```cpp
def num: Int<1>;    // 可以存储 0 到 255（如果是 unsigned）或 -128 到 127（如果是 signed）的值
```

默认情况下，为类型分配的内存按照下表：

| 类型   | 大小 (字节) |
|--------|--------------|
| Int    | 2            |
| Real   | 4            |
| Char   | 1            |
| Auto   | 2            |
| Void   | 1            |
| Bool   | 1            |
| Str    | 1            |
| Null   | 0            |

大小说明符可以是一个变量：

```cpp
def size: Int<1> = 10;
def num: Real<size>;    // 声明一个需要 'size' 字节的 Real？这可能由实现决定。
```

## 引用

*引用* 是已存在变量的另一个名字。它不是内存中独立的对象，只是访问同一内存区域的另一种方式。

引用必须在声明时初始化，并且之后不能更改为引用其他对象，也不能为空。

```cpp
def start(Null): Null {
    original: Int = 93;
    ref: &Int = original;   // ref 是 original 的引用
    
    ref = 100;              // original = 100
    
    ref2: &Int;             // 错误：引用必须初始化

    signal(0x60) 0x80;
    return Null;
}
```

引用可以绑定到临时对象（右值）并阻止修改值。

```cpp
def const ref1: &Int = 10;      // 正确，常量引用绑定到临时对象
x: Int = 5;
def const ref2: &Int = x;
// ref2 = 20;               // 错误：不能通过常量引用修改
```

旨在实现移动语义（右值引用）。

```cpp
def rref: &&Int = 10;          // 对右值引用有效
rref = 20;                  // 可以修改
```

在函数中通过引用传递参数可以避免复制并允许修改原始对象。

```cpp
def swap(def a: &Int, def b: &Int): Null {
    // 假设元组赋值语法：{a, b} = {b, a};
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

通过引用返回可以避免返回时的复制，但必须注意对象的生命周期。

```cpp
def getElement
    ( def arr[]: &Int       // 数组引用？还是 Int 引用？
    , def index: Int        // 假设 Size 是 Int
): &Int ->
    return &arr[index];

def start(Null): Null {
    def nums[] = {1, 2, 3};
    getElement(@nums, 1) = 42;
    
    signal(0x60) 0x80;
    return Null;
}
```

## 指针

*指针* 是一个变量，它存储另一个变量（或对象）的 *内存地址*。

要指示一个变量是指针，可以在类型前放置 `@` 符号。

```cpp
def value: Int = 42;        // 普通变量
def ptr: @Int = @value;     // ptr — 指向 Int 的指针，存储 value 的地址
```

指针可以不指向任何东西（类似“空引用”）。使用 `zero` 来实现。

```cpp
def ptr: @Int = zero;
if (ptr != zero) ->
    @ptr = 5;               // 解引用前的安全检查
```

指针可以进行自增/自减。改变量是 *类型大小* 的字节数。

```cpp
def arr[3]: Int<1> = { 10, 20, 30 };
def ptr: @Int = arr;    // ptr 指向 arr[0] = 10

ptr++;                  // 指针移动 1 个字节（Int<1> 的大小），现在指向 20
ptr += 2;               // 指针移动 2 个字节（2 * Int<1> 的大小），现在指向 30 + ??? 可能越界
```

在大多数上下文中，数组名会隐式转换为指向其第一个元素的指针。

```cpp
def arr[5]: Int = { 1, 2, 3, 4, 5 };
def ptr: @Int = arr;            // 等价于 @p: Int = @arr[0];

def i: Int<1> = 0;
do (i < 5) {
    io.println("%", @(arr+i));  // 通过指针算术工作（加法后解引用）
    i++;
}
del @i;
```

可以创建指向其他指针的指针。

```cpp
def value: Int<1> = 42;
def ptr: @Int = @value;
def ptr_to_ptr: @@Int = @ptr;   // 指向 Int 的指针的指针，value = 42
```

通过指针传递：

```cpp
def increment(def ptr: @Int): Null {
    (@ptr)++;                   // 修改“外部”变量的值
    return Null;
}

def start(Null): Null {
    def a: Int = 5;
    increment(@a);              // 传递地址

    signal(0x60) 0x80;
    return Null;
}
```

函数接收指向第一个元素的指针。

```cpp
def printArray(def arr: const @Int, def size: Int): Null {
    def i: Int = 0;
    do (i < size) {
        io.println("%", arr[i]);    // arr[i] 等价于 @(arr + i)
        i++;
    }
    return Null;
}
```

有多种变体，区分它们很重要：

```cpp
def a: Int = 10;
def b: Int = 20;
def ptr1: const @Int = @a;// 指向 const Int 的指针。不能通过指针修改值，但可以修改地址。
// @ptr1 = 30;          // 错误，不能修改 ptr1 的值
ptr1 = b;               // 正确，a = b
ptr1 = @b;              // 正确，a = @b

def ptr2: @Int = @a;    // 可变的指针，指向可变的 Int。可以修改地址和值。
ptr2 = @b;              // 正确，a = @b
@ptr2 = 30;             // 正确，@ptr2 = 30;
```

```cpp
def 1_ptr1: @Int;                   // 变量存储一个内存地址
def 1_ptr2: const @Int;             // 变量存储一个常量内存地址（编译器禁止修改）
def const 1_ptr3: @Int = @num;      // 在编译时替换地址值
def const 1_ptr4: const @Int = @num;// 在编译时替换不可修改的常量地址值

def @2_ptr1: Int = num;             // 访问时重定向值到 n
def @2_ptr2: const Int = num;       // 访问时重定向值到 n，并指示不能通过它修改变量 n（编译器禁止修改）
def const @2_ptr3: Int = num;       // 编译时访问被替换为直接访问 n
def const @2_ptr4: const Int = num; // 编译时访问被替换为直接访问 n，但编译器禁止修改变量

def @3_ptr1: @Int = @num;           // 访问时重定向值到指针 n
def @3_ptr1: const @Int = @num;     // 访问时重定向值到指针 n，并指示不能通过它修改地址 n（编译器禁止修改）
def const @3_ptr3: @Int = @num;     // 编译时访问被替换为通过地址 n 访问
def const @3_ptr4: const @Int = @num;// 编译时访问被替换为通过地址 n 访问，但编译器禁止修改变量
```

# 数据类型转换

数据转换是将值从一种类型转换到另一种类型的过程。该语言提供了内置的类型转换机制以及用于处理数字、字符串和字符的标准库函数。

## 显式转换

**显式转换** 用于在兼容类型之间进行转换。

```cpp
def a: Int = 10;
def b: Real = a:Real;   // Int -> Real
def c: Real<4> = 3.14159;
def d: Int = c:Int;     // Real<4> -> Int（小数部分被截断）
```

## 自动转换

**自动转换** 在算术运算期间发生：

```cpp
def x: Int = 5;
def y: Real = 2.5;
def result: Real = x + y;// Int 自动转换为 Real
```

# 类型定义

`typeof` 运算符用于获取表达式或对象的数据类型，并将其用于声明、类型转换、`sizeof` 及类似场合。
当需要编写泛型代码、宏或依赖于现有值的声明时，这非常有用。

## 语法

```c
typeof(<表达式>)
```

此运算符可用作数据类型，例如：

```c
def x: Int = 10;
def y: typeof(x) = 20;
```

在此示例中，`y` 被赋予了与 `x` 相同的类型。

## 有用的应用

- 在泛型宏和函数中，需要保留参数类型时。
- 在创建依赖于现有变量的声明时。
- 减少复杂代码中的类型重复。

## 结论

`typeof` 是在编译时获取表达式类型的便捷扩展。

# 容器

所有数据都存储在容器中。每种容器类型都有不同的数据存储方式。

任何具名值——无论是简单变量、复杂数据结构还是函数——都被视为一个容器。容器将唯一名称与一块内存及一组操作关联起来。提供了三个操作符来管理容器的生命周期和可见性：`def`、`del` 和 `pro`。这些操作符允许创建新容器、预先声明其签名以及正确释放已分配的资源。

- `def` 操作符用于声明和定义任何具名容器：变量、常量、函数、方法和复合类型。它引入一个名称并将其与一个值或函数体关联起来。

```cpp
def num: Int;           // 整型变量

def function(): Int ->  // 无参函数，返回 Int
    return 2;
```

- `del` 操作符销毁先前创建的对象并释放其关联的内存。使用 `@` 操作符（获取容器的引用）来传递对象。执行 `del` 后，名称失效。

```cpp
def var: Int = 5;
del @var;               // 删除 var，释放内存
```

- `pro` 操作符为函数或方法引入原型（前向声明）。原型仅包含签名——名称、参数和返回类型——但不包含函数体。这允许在正式定义之前使用该名称，这对于相互递归或分离编译是必需的。

使用 `def` 进行的函数定义必须与先前声明的原型完全匹配。

```cpp
pro calc(Int, Int): Int;// calc 函数的原型

// 实现原型的定义
def calc(def num1: Int, def num2: Int): Int ->
    return num1 + num2;
```

`def`、`del` 和 `pro` 操作符构成了一组处理容器的工具。`def` 通用地创建具名实体，`pro` 允许将声明与实现分离，这对于循环依赖和模块化设计尤其有价值，而 `del` 则确保显式且安全地释放内存。它们共同赋予开发者对对象生命周期和可见性的完全控制。

## 变量

**变量** 是一块可以分配在栈上或堆上的内存区域。变量允许在程序执行期间存储和操作数据。

### 使用变量

在任何变量使用之前，都必须先定义它。定义变量的语法如下：

任何变量在使用前都必须定义。变量定义的语法如下：

```cpp
def <变量名>: <数据类型>;
```

例如，最简单的变量定义：

```cpp
def age: Int;
```

这里定义了一个变量 `age`，其类型为 `int`。由于变量定义是一个语句，因此以分号结束。

还需要记住，该语言是区分大小写的，即字符的大小写很重要。因此，以下代码定义了两个不同的变量：

```cpp
def age: Int;
def Age: Int;
```

因此，变量 `Age` 不会与变量 `age` 表示同一个东西。

也不能声明多个同名的变量，例如：

```cpp
def age: Int;
def age: Int;   // 错误
```

这样的定义会导致编译时错误。

变量名是由字母数字字符和下划线 `_` 组成的序列。变量名必须以字母字符或下划线开头。

此外，诸如 `do` 或 `if` 之类的关键字不能用作变量名。

### 变量的初始化

变量定义后，可以为其赋值。给变量赋初始值称为 *初始化*。

赋值的本质是使用赋值运算符（等号 `=`）将值传递给变量：

```cpp
def age: Int;
age = 20;
```

这里将数字 20 赋给了变量 `age`。任何类型的常量值，例如数字、字符和字符串，如 20、123.456（小数）、“A” 或 “hello”，都称为字面量。因此，在本例中，整数字面量 20 被赋给了变量。

例如，在程序中定义一个变量并将其值输出到控制台：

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

编译并运行编译后的程序后，控制台将输出数字 28。

```cpp
Age = 28
```

可以在定义变量时为其赋初始值：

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

变量可用于任何数学运算：

```cpp
number = 10 * 5;
```

为方便起见，有一些简写操作允许将涉及变量自身的计算结果赋回：

```cpp
number += 5;            // number = number + 5;
```

声明变量时，可以显式指定其数据类型。此时，变量将只存储给定格式的值：

```cpp
def number: Char = 100; // 'd' (ASCII 码 100)
number += 2;            // 'f' (ASCII 码 102)
```

### 机器垃圾

如果变量未初始化，编译器在汇编时会将其放入 .bss 段（用于未初始化数据）。不能访问这样的变量——编译器出于安全考虑会阻止访问，以防止使用未初始化的变量。

```cpp
def num: Int;
io.println("%", num);   // 错误：未初始化的变量
```

在这种未初始化状态下，变量已分配内存，但未赋值。它将包含“机器垃圾”——先前程序留下的残余数据。

但是，有时程序员需要处理这些垃圾数据。可以用 `none` 值预初始化变量，该值不携带实际数据且不改变内容。这会将变量移至 .data 段，允许访问：

```cpp
def num: Int = none;    // 011101011101... (机器垃圾)
io.println("%", num);   // 现在可以工作
```

## 数组

**数组** 是一组按顺序存储在内存（栈）中的有序变量集合。数组的所有元素具有相同的类型，并通过索引访问。

### 使用数组

数组表示一组相同类型的数据。数组的正式定义如下：

```cpp
def <数组名>[<数组长度>]: <数据类型>;
```

在变量类型之后是数组名，然后用方括号指定数组大小。例如，定义一个包含 4 个数字的数组：

```cpp
def numbers[4]: Int;
```

数组的元素个数也可以由常量定义：

```cpp
def n: Int = 4;
def numbers[n]: Int;
```

这个数组包含四个数字，但所有这些数字的值都是未定义的。要设置数组元素的值，使用花括号（初始化器），其中列出数组元素的值：

```cpp
def numbers[]: Int = {1, 2, 3, 4};
```

在这种情况下，内存中分配了一个由四个单元格组成的区域，每个单元格占 4 字节（int 类型），每个单元格包含数组的一个特定元素：

| numbers[0] | numbers[1] | numbers[2] | numbers[3] |
|------------|------------|------------|------------|
|     1      |     2      |     3      |     4      |

如果初始化器中的值少于数组中的元素，则值将被赋给前面的元素：

```cpp
def numbers[4]: Int = {1, 2};   // {1, 2, /*.bss*/, /*.bss*/}
```

如果初始化器中的值多于数组中的元素，则编译时将发生错误：

```cpp
def numbers[4] : Int = {1, 2, 3, 4, 5, 6};  // 错误
```

这里数组大小为 4，但传入了 6 个值。
如果未明确指定数组大小，则根据传入值的数量推断：

```cpp
def numbers[] : Int = {1, 2, 3, 4, 5, 6};
```

在这种情况下，数组中有 6 个元素。
同时，不允许将一个数组赋给另一个数组：

```cpp
def num1[]: Int = {1, 2, 3, 4};
def num2[]: Int = num1;                     // 错误
```

### 数组长度

数组的长度并不总是已知的。但可能需要获取它。有几种方法。第一种方法源于 C 语言，即使用 `sizeof` 运算符：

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

数组的长度等于其元素的总长度。所有元素类型相同，占用相同大小的内存。因此，通过表达式 `sizeof(numbers)` 我们得到整个数组的字节长度，通过 `sizeof(numbers[0])` 我们得到一个元素的字节长度。将两个值相除，即可得到数组中元素的数量。

## 结构体

*结构体* 是由其他组件组成的复合数据类型。与数组不同，这些组件可以表示不同的数据类型。

### 结构体的声明与定义

在使用结构体之前，必须先声明它。要将结构体进行类型转换，使用 `Struct` 数据类型。

```
def MyStructure: Struct;
```

*结构体名* 是任意标识符，适用与变量命名相同的规则。

在结构体名称之后的花括号内，放置结构体的组件——构成结构体的对象。值得注意的是，与函数不同，在定义结构体时，右花括号后面跟着分号。

例如，定义一个简单的结构体：

```cpp
def Person: Struct {
    name: Str<8>;
    age: Int<2>;
};
```

这里定义了一个名为 `person` 的结构体，它有两个元素：`age`（表示 `int` 类型）和 `name`（表示指向 `char` 的指针）。

所有结构体元素都像普通变量一样声明。但是，与变量不同的是，在定义时为结构体元素不分配内存，它们也不能被初始化。本质上，我们只是定义了一个新的数据类型。

### 使用结构体

定义结构体后，我们就可以使用它。首先，我们可以定义一个结构体对象——本质上是一个普通变量，它将表示上面创建的类型：

```cpp
#entry @start

// 定义 person 结构体
def Person: Struct {
    name: Str<8>;
    age: Int<2>;
};

def start(Null): Null {
    // 定义一个表示 person 结构体的变量
    def tom: Person;

    signal(0x60) 0x80;
    return Null;
}
```

这里定义了一个变量 `tom`，它表示 `person` 结构体。每当定义一个结构体类型的变量时，都会为其分配存储其元素所需的内存。
结构体的初始化

在定义结构体变量时，可以立即对其进行初始化，即为其赋值。结构体的初始化类似于数组的初始化：在花括号中传递结构体元素的值。有两种方式初始化结构体。

- 按位置：值按结构体中出现的顺序传递给元素：

```cpp
def tom: Person = {"Tom", 23};
```

因为在 `person` 结构体中第一个定义的字段是 `name`，它表示指向 `char` 或字符串的指针，所以字符串放在第一位。第二个字段是 `age`，表示 `int`（数字），因此花括号中的数字跟在字符串后传递给 `age` 元素。对于结构体的所有元素，依此类推。

- 按名称：值按名称传递给结构体元素，与顺序无关：

```cpp
def tom: Person = {.name="Tom", .age=23};
```

这种情况下，元素名称前有一个点，例如 `.name`。

### 访问结构体元素

创建结构体变量后，也可以访问其元素——获取它们的值或为其赋新值。访问结构体元素使用点运算符：

```cpp
结构体变量名.元素名
```

现在将所有内容组合在一个程序中：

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

控制台程序输出：

```
Age: 23 Name: Tom
```

可以单独初始化结构体的各个元素：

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

### 声明、定义和使用

值得注意的是，只有在结构体被定义之后，才能完全使用它（访问其字段）。同时，结构体的定义如何影响其使用也很重要。例如：

```cpp
#using "inout"
#entry @start

pro Person: Struct; // 结构体已声明但未定义，它仍然表示一个不完整类型

// 结构体已定义，可以完全使用它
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

这里我们先声明了一个结构体，但没有定义它：

```cpp
pro Person: Struct;
```

然后才进行定义：

```cpp
def Person: Struct {
    name: Str<8>;
    age: uInt<1>;
};
```

之后在主函数中，我们就可以创建它的变量并访问其字段。

```cpp
def tom: Person = {"Tom", 22};
io.println("Age: % \t Name: %", tom.age, tom.name);
```

但考虑另一种情况：

```cpp
#using "inout"
#entry @start

pro Person: Struct;     // 结构体已声明，但未定义；此时它表示一个不完整类型。
  
def start(Null): Null {
    /*
     * 此时 person 结构体已声明，但未定义。我们不能定义其变量或访问其字段。
     * 错误：变量 'tom' 有初始化器但类型不完整。
     * def tom: Person = {"Tom", 22};
     * io.println("Age: % \t Name: %", tom.age, tom.name);
     */

    signal(0x60) 0x80
    return Null;
}

// 结构体已定义，可以完全使用它
def Person: Struct {
    name: Str<8>;
    age: uInt<1>;
};
```

这里，`person` 结构体在主函数之后定义，在其定义之前，它表示一个不完整类型——编译器既不知道它的大小，也不知道它的任何字段，因此我们无法完全使用它。使用不完整类型（包括未定义的结构体）的唯一方式是定义指向该类型的指针：

```cpp
#using "inout"
#entry @start

pro Person: Struct; // 结构体已声明，但未定义；此时它表示一个不完整类型。
  
def start(Null): Null {
    def tom: @Person;   // 指向 person 结构体的指针

    signal(0x60) 0x80
    return Null;
}

// 结构体已定义，可以完全使用它
def Person: Struct {
    name: Str<8>;
    age: uInt<1>;
};
```

这里变量 `tom` 表示一个指向 `person` 结构体的指针。稍后我们将更详细地了解指向结构体的指针，但无论如何，这是使用不完整类型的唯一方法，因为指针是一个完整类型——其大小对编译器已知，在 64 位系统上为 8 字节。

### 结构体的作用域

与函数和变量一样，结构体也有作用域，并且仅在声明它的作用域内可见。如果结构体在函数外的文件级别声明，则从声明点直到文件末尾都是可见的。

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

这种情况下，结构体 `Person` 在任何函数之外声明，并在其声明之后的文件任何地方都可见。为了演示，上面的例子中我们可以在 `startup` 函数和 `print_person` 函数（以及任何在结构体声明之后的函数）中使用它。

如果结构体在代码块中声明，则它在该块结束前都是可见的。

```cpp
#using "inout"
#entry @start

// 此处不能使用 person 结构体，因为它是在主函数中定义的
def print_person(Null): Null {
    /*
     * pro Person: Struct;
     * def bob = {"Bob", 33};
     * io.println("Name: % Age: %", bob.name, bob.age);
     */
    return Null;
}

// person 结构体仅在 startup 函数中从其定义点开始可见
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

而且，任何代码块而不仅仅是函数，都可以作为作用域。例如，匿名代码块：

```cpp
#using "inout"
#entry @start

def start(Null): Null {

    // person 结构体在此代码块之外不可见
    def Person: Struct {
        name: Str<8>;
        age: uInt<1>;
    };
    def tom: Person = {"Tom", 22};
    io.println("Age: % \t Name: %", tom.age, tom.name);
    // 此处 person 结构体已不可见
    // bob: Person = {"Bob", 33};
    // io.println("Age: % \t Name: %", bob.age, bob.name);

    signal(0x60) 0x80;
    return Null;
}
```

这里，`person` 结构体在代码块内部声明，因此我们不能在该块之外使用它。

### 复制结构体

可以将一个结构体赋给另一个相同类型的结构体。复制时，结构体成员获得其值的副本：

```cpp
#using "inout"
#entry @start

def Person: Struct {
    name: Str<8>;
    age: uInt<1>;
};

def start(Null): Null {
    def tom: Person = {"Tom", 38};
    // 将 tom 结构体的值复制到 bob 结构体
    def bob: Person = tom;
    def bob.name = "Bob";
    io.println("Age: % \t Name: %", bob.age, bob.name);
    io.println("Age: % \t Name: %", tom.age, tom.name);

    signal(0x60) 0x80;
    return Null;
}
```

这里将 `tom` 结构体的数据复制到 `bob` 变量。接着，我们为 `bob` 结构体修改了 `name` 字段的值。结果得到如下控制台输出：

```
Name: Bob Age: 38
Name: Tom Age: 38
```

## 对象

**对象** 是结构体的一个实例。

要声明一个对象，需指定对象名，它是一个任意标识符。对函数的命名规则与对变量的命名规则相同。

```cpp
def <对象名>: <结构体名>
```

例如，最简单的对象定义：

```cpp
def obj: MyStruct;
```

声明后，可以操作创建该对象所基于结构体的元素：

```cpp
def children1: Human;
children1.age = 7;
children1.name = "Adam";

def children2: Human;
children2 = {12, "Tom"};    // 聚合初始化
```

# 条件结构

条件结构允许根据某些条件的真假来执行不同的代码块。

## 条件表达式

条件运算符允许检查条件的真假，并使用 `true` 和 `false` 的概念。`true`（条件为真）对应值 1，`false`（条件为假）对应值 0。条件运算符包括比较运算符和逻辑运算符。这两种类型的操作都适用于算术操作数，即数字。

### 比较运算符

比较运算符（也称为关系运算符）允许比较两个值，如果表达式为真则返回 1，如果表达式为假则返回 0。该语言包含以下比较运算符：

`==`

“等于”运算符。如果两个操作数相等则返回 1，不等则返回 0：

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    def a: Int<2> = 10;
    def b: Int<2> = 4;
    def c: Int<2> = a == b;     // 0 - 数字不相等
    io.println("c = %", c);     // c = 0

    def num: Int<2> = 5;
    def result: Int<2> = num == 2 + 3;  // 1 - 数字相等
    io.println("result = %", result);   // result = 1

    signal(0x60) 0x80;
    return Null;
}
```

在第一种情况下，变量 `c` 存储表达式 `a == b` 的结果。因为 `a` 和 `b` 不相等，该表达式将返回 0。因此，变量 `c` 将等于 0。

在第二种情况下，变量 `result` 存储表达式 `num == 2 + 3;` 的结果，其中第二个操作数是操作 `2 + 3` 的结果。因为变量 `num` 等于 5，该表达式将返回 1。因此，变量 `result` 将等于 1。

`!=`

“不等于”运算符。如果第一个操作数不等于第二个则返回 1，如果两个操作数相等则返回 0：

```cpp
def c: Int<2> = 10 != 4;    // 1
def d: Int<2> = 4 != 4;     // 0
```

`>`

“大于”运算符。如果第一个操作数大于第二个则返回 1，如果第一个操作数小于或等于第二个则返回 0：

```
def a: Int<2> = 10;
def b: Int<2> = 4;
def c: Int<2> = a > b;      // 1
```

`<`

“小于”运算符。如果第一个操作数小于第二个则返回 1，如果第一个操作数大于或等于第二个则返回 0：

```
def c: Int<2> = 10 < 4;     // 0
```

`<=`

“小于或等于”运算符。如果第一个操作数小于或等于第二个则返回 1，如果第一个操作数大于第二个则返回 0：

```
def c: Int<2> = 10 <= 4;    // 0
```

`>=`

“大于或等于”运算符。如果第一个操作数大于或等于第二个则返回 1，如果第一个操作数小于第二个则返回 0：

```
def c: Int<2> = 10 >= 4;    // 1
```

关系运算符通常用于条件结构中，例如 `if...else`，我们将在下面讨论。

### 逻辑运算符

逻辑运算符通常应用于关系表达式，并组合多个比较操作。以下是逻辑运算符：

`!` (否定运算符):

如果操作数为 0 则返回 1；否则返回 0。

```cpp
def c: Int<2> = !2;         // 0
def d: Int<2> = !0;         // 1
```

`and`:

如果两个操作数都不为 0 则返回 1。如果至少一个操作数为 0 则返回 0。

```
def c: Int<2> = -2 and 5;   // 1
def d: Int<2> = 0 and 7;    // 0
```

`or`:

如果至少一个操作数不为 0 则返回 1。如果两个操作数都为 0 则返回 0。

```cpp
def c: Int<2> = -2 or 5;    // 1
def d: Int<2> = 0 or 7;     // 1
def e: Int<2> = 0 or 0;     // 0
```

同时使用多个逻辑运算符和比较运算符：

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

比较运算符的优先级高于逻辑运算符，因此我们可以直接代入比较运算：

```ccp
d: Int = (-2 > 5 and 0 < 7 or 0 == 0);    // 1
```

## if / else 结构

`if … else` 结构检查给定条件的真假，并根据结果执行相应的代码块。

```cpp
if (<条件>) {
    <语句>
} else if (<条件>) {
    <语句>
} else {
    <语句>
}
```

- `if` — 开始检查第一个条件。
- `else` — 如果之前的所有条件都不为真，则执行代码。
- `elif` — 在 `basetools` 库中定义的宏；该宏展开为 `else->if`。

```cpp
def n: Int<2> = zero;       // 假设 'zero' 已定义
// ...
if (num > 10) {
    num = 10;
} elif (num < 0) {
    num = 0;
}
```

如果在一个块中只需要执行一条语句，可以用 `->` 符号代替花括号 `{}`。

```cpp
def num: Int<2> = 0;
// ...
if (num > 10) -> num = 10;
elif (num < 0) -> num = 0;
else -> io.println("A number from 1 to 10");
```

## 三元运算符

**三元运算符** 在某种程度上类似于 if-else 结构。它按以下形式接受三个操作数：

```cpp
操作数1 ? { 操作数2 } : { 操作数3 }
```

第一个操作数代表条件。如果此条件为真，则选择/执行第二个操作数，它位于 `?` 符号之后。如果条件为假，则选择/执行第三个操作数，它位于冒号之后。

例如，考虑以下 if-else 结构：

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

这里，如果 `a` 大于 `b`，则 `c = a - b`，否则 `c = a + b`。我们使用三元运算符重写它。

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

这里，三元运算符的第一个操作数是条件 `a > b`。如果此条件为真，则返回第二个操作数——表达式 `a - b` 的结果。如果条件为假，则返回第三个操作数——`a + b`。返回的操作数被赋给变量 `c`。

三元运算符不必返回一个值，它可以简单地执行某些操作。例如：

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

这里，第一个操作数是相同的条件。如果为真，则执行第二个操作数 `io.println("%", a-b;`，如果为假，则执行第三个操作数 `io.println("%", a+b);`。

## match-case

`match-case` 结构通过外部的 "match" 库包含。

`match-case` 允许将表达式与一组可能的值进行比较，并执行相应的代码块。当需要检查许多离散选项时，这很方便。

```cpp
match(num) {
    case(1) {
        <语句>
    }
    case(2) {
        <语句>
    }
    // ...
    else {
        <语句>
    }
}
```

`case(<值>)` — 如果表达式等于指定值，则执行该块。
`else` — 如果没有 `case` 块匹配，则执行该块。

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

# 函数、标签与循环

可执行代码的结构化基于函数、标签和循环——这三种相互关联的机制，通过跳转和重复来实现执行流控制。

## 循环

*循环* 允许在给定条件成立时多次执行一组语句。

### do

`do` 循环具有以下定义：

```cpp
do (<条件>) {
    <语句>
}
```

循环在开始时检查条件。如果条件为真，则执行内部的语句。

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

### 循环控制语句

`break` 语句强制终止循环并退出：

```cpp
def i: Int<1> = 0;
do(1) {
    io.println("% * % = %", (i), (i), (i*i));
    i++;
    if (i > 5) -> break;
}
del @i;
```

`continue` 语句跳转到下一次迭代：

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    def result: Int<1> = zero;
    
    def i: Int<1. = 0;
    do (i < 10) {
        if (i % 2 == 0) {
            i++; // 重要：在 continue 之前递增以避免无限循环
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

## 函数

**函数** 定义了程序执行的操作。函数允许将一组指令提取出来并为其命名。然后可以在程序的不同部分通过指定的名称多次调用它们。本质上，函数是一个具名的代码块。

函数的正式定义如下：

```cpp
def <函数名>(<参数列表>): <类型> {
    <语句>
    return <值>;
}
```

第一行是函数头。它以函数名开始，函数名是任意标识符。对函数的命名规则与对变量的命名规则相同。

函数名之后，在圆括号中是参数列表。函数可以没有参数，此时使用空括号。

接着指定函数的返回类型。如果函数不返回值，则使用 `Void` 类型，或者可以不指定类型。

在函数头之后，花括号中是函数体，包含要执行的指令。

任何函数，无论类型如何，都必须以 `return` 语句结束。如果函数的返回类型不是 `void`，则必须返回一个值。

```cpp
def hello(Null): Null {             // 隐式返回 Void
    io.println("Hello, World!");
    return Null;
}
```

### 调用函数

要执行一个函数，必须调用它。函数调用采用以下形式：

```cpp
<函数名>(<参数>);
```

在函数名后的括号中，指定参数——传递给函数参数的值。

```cpp
#using "inout"
#entry @start

def add(def num1: Int<1>, def num2: Int<1>): Int<2> ->
    return num1 + num2;

def start(Null): Null {
    io.println("%", add(1, 2));     // 更正：移除了 'i'，可能是笔误

    signal(0x60) 0x80;
    return Null;
}
```

### 函数原型

编译器在调用函数之前必须知道该函数。因此，函数调用必须在其定义之后发生，如上面的情况。如果，例如，我们先调用后定义，则会在编译时出现错误，如下面的情况：

```cpp
#using "inout"
#entry @start

def start(Null): Null {
    io.println("%", add(1, 2));   // 错误：add 尚未声明

    signal(0x60) 0x80;
    return Null;
}

def add(num1: Int<1>, num2: Int<1>): Int<2> ->
    return num1 + num2;
```

函数的描述也称为原型。原型的正式定义如下：

```cpp
pro <函数名>(<参数列表>): <类型>;
```

这本质上是函数头。也就是说，对于 `add` 函数，原型将如下所示：

```cpp
pro add(Int<1>, Int<1>): Int<2>;            // 返回类型 Int (大小未指定)
```

使用函数原型：

```cpp
#using "inout"
#entry @start

pro add(Int<1>, Int<1>): Int<2>;            // 原型

def start(Null): Null {
    io.println("%", add(1, 2));             // 正确，现在编译器知道 add
    signal(0x60) 0x80;
    return Null;
}

def add                                     // 定义
    ( def num1: Int<1>=zero
    , def num2: Int<1>=zero
): Int<1> ->
    return num1 + num2;
```

## 标签

*标签* 是一个标识符，用于标记代码中的特定位置。

标签使用符号 `@` 声明，并单独一行放在语句之前。标签定义语法：

```cpp
@<标签名>:
/* 代码 ... */
```

### jump 语句

`jump` 语句执行到指定标签（或指针）的无条件控制转移。这允许通过将执行流重定向到代码中的所需点来管理程序的执行流。

下面是一个使用标签创建的简单循环示例：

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

在此示例中：
- `@label` — 标记返回点的标签；
- `jump @label` — 只要条件 `i < 10` 为真，就将执行返回到 `@label` 标签的语句。

我们可以用循环代替基于标签的条件来重复相同的操作，但实际上循环内部也是使用标签实现的：

```cpp
def i: Int<1> = 0;
do (i < 10) {
    io.println("Hello, World!");
    i++;
}
del @i;
```

除了按标签名跳转外，`jump` 语句还可以使用指针（内存地址）返回到代码中的某个点：

```cpp
jump @ptr;
```

这里 `@ptr` 是一个指针，包含程序应继续执行的地址。

### 入口点

函数在根本上使用标签，我们可以像引用标签一样引用任何函数。

在预处理器指令 `entry` 中，我们设置一个标签，作为程序的第一步操作进行跳转：

```cpp
#entry @label

@label:
/* 代码 ... */
```

# 动态内存

创建固定大小的数组时，会为其分配特定数量的内存。例如，假设我们有一个包含五个元素的数组：

```cpp
def numbers[5]: Real<4> = {1.0, 2.0, 3.0, 4.0, 5.0};
```

这个数组分配了 5 \* 8（Real 的大小）= 20 字节的内存。这样，我们确切地知道数组中有多少元素以及它占用多少内存。然而，这并不总是方便的。有时，需要根据某些条件动态确定元素的数量以及因此需要为数组分配的内存大小。例如，用户可能会输入数组的大小。在这种情况下，我们可以使用动态内存分配来创建数组。

## 程序内存组织与段结构
TODO:

## 内存分配与释放
TODO:

## 动态内存管理

前面的主题讨论了数组的动态内存分配和释放。使用 `alloc()`/`calloc()`/`realloc()` 分配内存时，我们会收到一个指向已分配内存块的指针。我们可以在指针可访问的任何地方使用这个已分配的内存块。

指针基本上具有与普通变量相同的作用域。但是，作用域不仅决定了我们可以使用指针的上下文，还决定了必须何时释放已分配的动态内存。根据指针的作用域，有三种可能的情况：

- 指针在代码块内定义。在这种情况下，指针只能在该代码块内访问。相应地，退出该块时必须释放内存。

- 指针被定义为静态对象。在这种情况下，动态内存只分配一次，并且在每次重新进入该块时都可通过该指针访问。在这种情况下，必须在使用完毕后释放内存。

- 指针是相对于块的全局对象。在这种情况下，动态内存在所有该指针可用的块中都可用，并且只需要在使用完毕后释放内存。

### 指针作为局部对象

第一种选择——如果指针在函数中定义：

```cpp
#using "inout"
#entry @start

def createPointer(Null): Null {
    def p: @Int<2> = alloc(16);
    if (!p) return Null;// 如果内存分配失败，退出函数

    @p = 1;
    io.println("%", @p);
    free(p);            // 块结束 - 释放内存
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

为了演示，指针 `p` 指向一个 4 字节的已分配动态内存块，这意味着它可以保存一个 `int` 元素。指针变量在自动内存中定义为 `createPointer` 函数的局部变量，因此分配的动态内存只能在此 `createPointer` 函数内访问。相应地，在该函数执行结束时，必须通过调用 `free()` 来释放内存。

每次在 main 中调用 `createPointer` 都会重新分配动态内存。

这同样适用于嵌套块，例如：

```cpp
#using "inout"
#entry @start

def createPointer(Null): Int<1> {
    io.println("Code block starts");
    
    def p: @Int<2> = alloc(16);
    if (!p) return -1;    // 如果内存分配失败，退出函数
    @p = 1;
    io.println("%", @p);
    free(p);                // 块结束 - 释放内存    

    io.println("Code block ends");
    return 0;
}

def start(Null): Null {
    createPointer(Null);

    signal(0x60) 0x80;
    return Null;
}
```

这里，指针在一个嵌套的匿名块中定义，内存必须在此块结束之前释放。

### 指针作为静态对象

现在考虑第二种选择——指针被定义为静态对象：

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

由于分配的动态内存在 `createPointer` 函数返回后仍然保留，因此没有理由再次分配它。因此，`p` 指针最初为 `zero`，通过检查这个值，我们可以决定是否需要分配内存。

由于静态指针在程序结束时不再需要，当我们调用 `createPointer` 函数时，我们在变量 `ptr` 中接收到一个指针。在 `start` 函数结束时，我们使用 `free` 函数释放分配的内存。

控制台输出：

```bash
1
2
3
```

### 指针作为全局对象

第三种情况，当指针是全局对象时：

```cpp
#using "inout"
#entry @start

def p: @Int<2> = zero;  // 全局对象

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

指针被定义为全局对象，因此动态内存必须在不需使用时释放。因此，`free()` 函数在函数结束附近被调用。

# 与处理器交互
TODO:   这里目前还没有内容 :(

## 处理器信号
TODO:   这里目前还没有内容 :(

## 处理器寄存器
TODO:   这里目前还没有内容 :(

# 预处理器

预处理器是源代码处理的一个阶段，发生在 *编译之前*。它处理程序文本，根据其 *指令* 执行替换、文件包含和条件编译。

## 基本原理：
- 指令以 `#`（井号）符号开头。
- 指令必须单独占一行（使用 `\` 进行行继续的情况除外）。
- 预处理器不了解语言语法——它处理纯文本。

## 主要预处理器指令

### 文件包含 \#import 和 \#using

用指定文件的内容替换指令行。这是模块化的基础。

```cpp
#using "inout"      // 包含来自库路径的文件 inout.hp（通常为 /usr/lib/paxsy/x86_64-gnu_linux/lncl/inout）
#import "file.hp"   // 包含来自相对路径 ./file.hp 的文件 file.hp
```

`using` 指令与 `import` 的区别在于，前者相对于库目录（因操作系统而异）包含文件，而 `import` 相对于当前文件路径包含文件。

### 定义宏 \#define

该指令允许定义一个宏——一个带有给定名称的文本片段。当预处理器在代码中遇到宏名称时，会用相应的文本替换它。

```cpp
#define <宏> <文本>
```

示例：

```cpp
#define PI (3.14159:Real<4>)

def num: Real<4> = PI;  // 变为：num: Real = (3.14159);
```

我们可以为宏定义参数，写在 *宏名称* 之后的括号中：

```cpp
#define MAX(num1, num2) \
    (num1 > num2) ? {num1} : {num2}
```

### 取消宏定义 \#undef

删除之前定义的宏。

```cpp
#undef PI
// 现在 PI 未定义
```

### 条件编译 (\#if, \#elif, \#else, \#endif)

允许根据条件编译代码。*极其重要*，用于：
- 头文件保护，防止重复包含：

```cpp
// my_header.h
#if !defined(MY_HEADER_H)
#define MY_HEADER_H
// 头文件内容...
#endif /* MY_HEADER_H */
```

- 跨平台代码：

```cpp
#if defined(__win__)
    // Windows 代码
#elif defined(__Linux__)
    // Linux 代码
#endif
```

### 入口点 \#entry

程序从 `entry` 指令开始处理代码。程序启动时，会跳转到指定的标签。

`entry` 是程序的 *入口点*。如果代码中未设置该指令，程序将不会开始执行。

```cpp
#entry @start_function  // 跳转到函数 start_function
```

### 生成编译错误 \#error

强制停止编译并显示错误消息。

```cpp
#if !defined(__UNIX__)
    #error "此程序仅支持类 Unix 系统"
#endif
```

### 预定义宏

预处理器本身定义了一些有用的宏：

```cpp
__UNIX__                // 类 Unix 操作系统已定义（包括 __BSD__、__Linux__、__macOS__ 等）
__Linux__               // Linux 操作系统已定义
__BSD__                 // BSD 操作系统已定义 - Berkeley Software Distribution
__freeBSD__             // ...
__openBSD__             // ...
__netBSD__              // ...
__solaris__             // ...
__win__                 // Windows 操作系统已定义
__DOS__                 // DOS 操作系统已定义 (msDOS, pcDOS, ...)
__macOS__               // macOS 已定义

__file__                // 包含当前文件名
__time__                // 包含编译时间
__date__                // 包含编译日期

__bits__                // 处理器位数 (例如 32, 64)

__8086__                // Intel 8086, i386, i486, i586, i686 等处理器架构
__x86__                 // Intel x86 处理器架构
__x86_64__              // Intel x86-64 处理器架构
__amd64__               // AMD64 处理器架构
__arm__                 // ARM 处理器架构
__aarch64__             // ...
```

# 编码规范，Pl26v1

## 一般原则

代码应对未参与编写它的开发人员易于理解。
- 格式化风格在整个项目中必须保持一致。
- 标识符和注释优先使用英语词汇。
- 语法结构必须符合 Paxsy lang 语言规范。

## 标识符的选择与书写

### 语义负载

所有标识符的选择都应出于可读性和最大语义负载的考虑：

```cpp
#define EPS (0.0001)        // 计算精度
def sum: Int<2>;            // 值的总和
def message: Str<8>;        // 文本消息

/*
 * 声音信号
 */
pro beep(def hertz: Int<2>, def msec: Int<2>): Null;

/*
 * 检查文件是否存在
 */
pro exist_file(def fname: Str<8>): Null;
```

不正确：

```cpp
#define uU (0.0001)         // 不清楚 uU 代表什么
def uu: Int<2>;             // 无意义的标识符
def zz: Str<8>;             // 无语义

/*
 * 中文字根
 */
pro shengyin(def chast: Int<2>, def dlit: Int<2>): Null;

/*
 * 语义不清
 */
pro est_file(def Im: Str<8>): Null;
```

### 大小写与记号

常量和宏定义的标识符推荐使用大写字母书写：

```cpp
#define PI (3.14:Real)

def const NUMBER: Int<2> = 5;
def compile_data: Str = __date__;
```

### 命名风格

允许三种多词标识符的书写变体。所选风格在项目中固定并统一应用。

1. 标识符中所有字母均为小写；使用下划线 `_` 分隔单词。

```cpp
def cnt_node: Int<2> = zero;    // 节点计数

/* 从节点列表中删除编号为 i 的节点 */
pro delete_node(def node: @Int<2>, def i: Int<1>): Null;
```

2. 标识符中每个组成单词以大写字母开头；其余为小写 (PascalCase)。

```cpp
def CntNode: Int<2> = zero;     // 节点计数

/* 从节点列表中删除编号为 i 的节点 */
pro DeleteNode(def Node: @Int<2>, def I: Int<1>): Null;
```

3. 类似 *2*，只是标识符的第一个字母为小写 (camelCase)。

```cpp
def cntNode: Int<2> = zero;     // 节点计数

/* 从节点列表中删除编号为 i 的节点 */
pro deleteNode(def node: @Int<2>, def i: Int<1>): Null;
```

## 注释

### 语言与内容
- 注释用英语或整个团队都能理解的语言编写。
- 内容应解释操作的本质，而不是逐字翻译代码。
- 避免冗余：注释不应陈述显而易见的内容。

### 注释类型

注释有 2 种类型：单行和多行。第一种用于解释单行，第二种用于描述代码块或前提条件：

```cpp
/*
 * 循环 5 次打印字符串 "Hello, World!"。
 * 使用系统调用 signal，参数为：
 *   - 输出描述符 (1)
 *   - 字符串长度 (13)
 */
def i: Int<1> = 0;
do (i < 5) {
    io.println("Hello, World");     // 打印字符串到屏幕
    i++;
}
```

### 函数与原型规范

对于每个用户自定义函数，应以注释形式提供包含以下信息的规范：
1. 函数的目的；
2. 值参数（按值传递）的语义描述（如果不明显的话）；
3. 变量参数（按引用传递）的语义描述（如果不明显的话）。
4. 返回值的语义描述（如果不明显的话）。

示例：

5. 参数和返回值的语义是明显的：

```cpp
/*
 * 如果年份是闰年，则返回 1
 */
pro is_leap_year(def year: Int<2>=none): Int<2>;
```

6. 参数的语义明显，返回值的语义不明显：

```cpp
/*
 * 返回日期 `d/m/y` 的星期几
 * 年份 `y` 必须在范围 `1984...4902` 内
 * 结果：SUN = 0, MON = 1, TUE = 2, ..., SAT = 6
 */
pro day_of_week
    ( def d: Int<2>=none
    , def m: Int<2>=none
    , def y: Int<2>=none
): Int<2>;
```

7. 参数和返回值的语义不明显：

```cpp
#define MAXN (10)

/*
 * 使用高斯消元法求解线性代数方程组。
 * 输入数据：
 * a   -- 系统系数矩阵；
 * b   -- 系统自由项列；
 * eps -- 计算精度。
 * 输出数据：
 * x            -- 解向量；
 * has_solution -- 标志，如果解存在则设置为 1，
 *                 所有其他情况设置为 0；
 * num_of_roots -- 系统解中根的数量，可以是：
 *                 0      -- 如果无解，
 *                 MAXN   -- 如果存在唯一解，
 *                 MAXINT -- 如果存在无穷多解；
 * det          -- 矩阵 a 的行列式；
 * afor_reverse -- 在高斯算法正向消元阶段从 a 得到的下三角矩阵；
 * bfor_reverse -- 在高斯算法正向消元阶段从 b 得到的自由项列。
 */
pro gauss
    ( def a[MAXN * 2]: Real<1>=none         // 大小可能是 MAXN*2？令人困惑
    , def b[MAXN]: Real<1>=none
    , def eps: Real<1>=none
    , def x[MAXN]: Real<1>=none
    , def has_solution: @Int<1>=none
    , def num_of_roots: @Int<1>=none
    , def det: @Real<2>=none
    , def afor_reverse[MAXN]: @Real<1>=none // 通过指针传递数组？
    , def bfor_reverse[MAXN * 2]: @Real<2>=none
): Real<2>;     // 返回了什么？可能是行列式或状态？
```

\* _注意：
如果一个函数实现了一种计算方法（例如，使用梯形法则求面积，使用牛顿法求函数最小值等），建议在函数体中放置一条注释，简要描述该方法或引用描述该方法的来源。_

### 程序文件规范

程序文件应以包含以下信息的注释规范开头：
- 程序名称和简要描述。
- 作者、联系方式、年份。
- 许可证（例如 GPL-3.0、MIT、“专有”）。
- 版本（如果有）。
- 简要说明如何启动/使用。

示例：

```cpp
/*
 * mytool - 用于处理 XYZ 文件的命令行实用程序。
 *
 * Copyright (C) 2026 John Doe <jouh-doe@example.com>
 * 在 MIT 许可证下分发（请参阅 LICENSE 文件）。
 *
 * 版本：0.1
 * 用法：mytool [操作] <输入文件>
 */
```

## 代码可读性约定

### 缩进（“阶梯式”）

缩进应反映语言结构的嵌套层次。建议使用至少 2 个空格，最多不超过 8 个空格的缩进。所选的缩进必须在整个程序文本中保持一致。结构书写规则（K&R 风格）：

1. if - else

```cpp
if (<条件>) {
    <语句>
} elif (<条件>) {
    <语句>
} else {
    <语句>
}

if (<条件>) -> <语句>
elif (<条件>) -> <语句>
else -> <语句>
```

2. 函数定义

```cpp
<函数名>(<参数列表>): <类型> {
    <语句>
    return <值>;
}
```

### 建议

程序行的长度不应超过屏幕宽度（80 个字符）。超过 80 个字符的语句应分解为逻辑部分，这些部分总是比原始行短得多，并带有向右缩进。这同样适用于参数列表较长的函数头以及长字符串常量。例如：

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
        ( "注意！这是一个带有 5 个参数的长输出：\n"
          "第 1 个参数 = %\n"
          "第 2 个参数 = %\n"
          "第 3 个参数 = %\n"
          "第 4 个参数 = %\n"
          "结果：%\n"
        , param1
        , param2
        , param3
        , param4
        , result
    );
}
```
