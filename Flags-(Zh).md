# 目录

- [概述](#overview)
- [调用语法](#invocation-syntax)
- [命令行标志](#command-line-flags)
  - [基本标志](#basic-flags)
  - [编译模式](#compilation-modes)
  - [包含库](#including-libraries)
  - [警告](#warnings)
  - [目标架构](#target-architecture)
  - [调试输出](#debug-output)
  - [其他标志](#miscellaneous-flags)
- [参数文件 (`@filename`)](#argument-files-filename)
- [值验证](#value-validation)
- [处理顺序](#processing-order)
- [使用示例](#usage-examples)

# <a id="overview"></a> 概述

`paxsy` 是 Paxsy 语言的编译器。它接受一个或多个源文件（通常扩展名为 `.px`），生成可执行文件或目标文件，也可以在编译的不同阶段输出调试信息。

# <a id="invocation-syntax"></a> 调用语法

```
paxsy [操作] <输出文件> <源文件>...
```

- **操作** – 控制编译过程的可选标志。
- **输出文件** – 要创建的文件的名称（可执行文件、目标文件或共享库）。
- **源文件** – 一个或多个源代码文件（建议使用 `.px` 扩展名，但不是必需的）。

**第一个不以连字符开头且不是标志参数的参数** 被视为输出文件名。所有后续的此类参数都被解释为源文件。

示例：
```bash
paxsy -o program main.px          # 输出文件: program, 源文件: main.px
paxsy -o program main.px util.px  # 输出文件: program, 源文件: main.px, util.px
```

# <a id="command-line-flags"></a> 命令行标志

## <a id="basic-flags"></a> 基本标志

| 标志 | 参数 | 描述 |
|---|---|---|
| `-help`    | — | 显示帮助信息。 |
| `-version` | — | 显示编译器版本。 |

## <a id="compilation-modes"></a> 编译模式

| 标志 | 参数 | 默认值 | 描述 |
|---|---|---|---|
| `--c=<format>` | `elf`, `exe`, `app`, `nativ` | `nativ` | 以参数指定的格式编译可执行文件。 |
| `-o`           | —                            | –       | 编译目标文件。 |
| `-shared`      | –                            | –       | 创建共享库（共享对象）。 |

## <a id="including-libraries"></a> 包含库

| 标志 | 参数 | 描述 |
|---|---|---|
| `--incl=<file>` | 文件路径 | 在编译中包含指定的库文件。 |

## <a id="warnings"></a> 警告

| 标志 | 描述 |
|---|---|
| `-Wall`   | 启用所有基本警告。 |
| `-Wextra` | 启用扩展警告。 |
| `-Werror` | 将所有警告视为错误（遇到任何警告时编译停止）。 |
| `-Wignor` | 禁用所有警告。 |

## <a id="target-architecture"></a> 目标架构

这些标志允许您指定生成代码的目标平台的特性。如果未提供显式值（例如 `--tarch`），则使用默认值 `nativ`（当前系统的原生架构）。

| 标志 | 允许的值 | 默认值 | 描述 |
|---|---|---|---|
| `--tarch=<arch>` | `x86`, `x86_64`, `amd64`, `arm`, `nativ`                   | `nativ` | 处理器架构。 |
| `--tcore=<core>` | `UNIX`, `BSD`, `GNUHurd`, `Linux`, `Darwin`, `NT`, `nativ` | `nativ` | 操作系统内核。 |
| `--tbits=<bits>` | `64`, `32`, `16`, `8`, `nativ`                             | `nativ` | 处理器位数。 |

## <a id="debug-output"></a> 调试输出

标志 `--debug-info` 控制发送到 stdout 的调试信息的生成。**默认情况下调试输出是关闭的**；只有当显式使用有效模式指定此标志时才会生成输出。  
每次调用 `--debug-info` 仅接受 **一个** 模式。要启用多个输出，请多次提供该标志。

| 模式 | 描述 |
|---|---|
| `lexical`    | 输出词法分析器标记（词法分析的结果）。 |
| `syntax`     | 输出抽象语法树（AST）。 |
| `semantic`   | 输出语义分析的结果。 |
| `preprocess` | 显示预处理器输出（未来功能）。 |
| `ir`         | 显示中间表示（IR）。 |
| `optim`      | 显示优化阶段。 |
| `compile`    | 显示代码生成细节。 |
| `build`      | 显示构建过程细节。 |
| `linker`     | 显示链接信息。 |
| `all`        | 启用所有可用的调试输出。 |

示例：
```bash
paxsy --debug-info=lexical --debug-info=syntax -c prog main.px
```

## <a id="miscellaneous-flags"></a> 其他标志

| 标志 | 描述 |
|---|---|
| `-time`  | 输出编译所用时间。 |
| `-stats` | 显示编译统计信息。 |
| `-g`     | 在输出文件中生成调试信息（类似 GCC 的 `-g`）。 |

# <a id="argument-files-filename"></a> 参数文件 (`@filename`)

不必在命令行中直接列出所有标志，您可以将它们放入文本文件中，并在文件名前加上 `@` 来传递。文件内容会按空白字符（空格、制表符、换行符）进行分割，每个词元会插入到命令行中 `@filename` 所在的位置。

**示例文件 `flags.txt`：**
```
-Wignor -time -stats
--tarch=arm
```

**调用：**
```bash
paxsy @flags.txt -o prog main.px
```
这等效于：
```bash
paxsy -Wignor -time -stats --tarch=arm -o prog main.px
```

参数文件可以嵌套（一个文件可以通过 `@file` 引用另一个文件）。对嵌套深度没有固定限制，但请注意避免循环引用。

# <a id="value-validation"></a> 值验证

对于具有受限允许值集合的标志（`--c`、`--tarch`、`--tcore`、`--tbits`、`--debug-info`），编译器会检查提供的值是否在允许的值之列。如果没有，则会显示错误消息，并建议查阅 `-help`。

# <a id="processing-order"></a> 处理顺序

1. 首先执行所有 `@filename` 扩展（递归地）。
2. 然后按出现的顺序处理标志和位置参数。
3. 之后确定输出文件的名称。
4. 剩余的位置参数被视为源文件。
5. 每个源文件的编译按给定的顺序进行。

# <a id="usage-examples"></a> 使用示例

## 简单编译
```bash
paxsy -c prog main.px
```
创建名为 `prog` 的可执行文件（默认格式 `nativ`）。

## 编译为目标文件
```bash
paxsy -c -o main.o main.px
```

## 将调试信息输出到 stdout
```bash
paxsy --debug-info=lexical main.px
```

## 指定多个调试模式
```bash
paxsy --debug-info=lexical --debug-info=syntax --debug-info=semantic main.px
```

## 将警告视为错误进行编译
```bash
paxsy -c -Werror -Wall prog main.px
```

## 使用文件中的参数
```bash
paxsy @build_flags.txt prog main.px
```
