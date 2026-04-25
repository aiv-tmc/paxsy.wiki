# Contents

- [Overview](#overview)
- [Invocation Syntax](#invocation-syntax)
- [Command-Line Flags](#command-line-flags)
  - [Basic Flags](#basic-flags)
  - [Compilation Modes](#compilation-modes)
  - [Including Libraries](#including-libraries)
  - [Warnings](#warnings)
  - [Target Architecture](#target-architecture)
  - [Debug Output](#debug-output)
  - [Miscellaneous Flags](#miscellaneous-flags)
- [Argument Files (`@filename`)](#argument-files-filename)
- [Value Validation](#value-validation)
- [Processing Order](#processing-order)
- [Usage Examples](#usage-examples)
- [Notes](#notes)

# Overview

`paxsy` is the compiler for the Paxsy language. It accepts one or more source files (usually with a `.px` extension) and produces an executable or object file, and can also emit debug information at various compilation stages.

# Invocation Syntax

```
paxsy [operations] <output_file> <source_file>...
```

- **operations** – optional flags that control the compilation process.
- **output_file** – name of the file to be created (executable, object, or shared library). It can be specified either explicitly with the `-o <file>` flag, or as the first positional argument.
- **source_file** – one or more source code files (`.px` extension is recommended but not required).

If the `-o` flag is omitted, the **first argument that does not start with a hyphen and is not a flag parameter** is taken as the output file name. All subsequent such arguments are interpreted as source files.

Examples:
```bash
paxsy -c program main.px          # output file: program, source: main.px
paxsy -c -o prog main.px util.px  # output: prog, sources: main.px, util.px
```

# Command-Line Flags

## Basic Flags

| Flag | Parameter | Description |
|---|---|---|
| `-help`    | - | Display help information and exit. |
| `-version` | - | Display compiler version and exit. |

## Compilation Modes

| Flag | Parameter | Default Value | Description |
|---|---|---|---|
| `--c=<format>` | `elf`, `exe`, `app`, `nativ` | `nativ` | Specifies the output executable format. If the flag is given without a value (i.e. just `--c`), the format defaults to `nativ`. |
| `-o <file>`    | output file name             | –       | Sets the name of the output file. If omitted, the first positional argument is used.                                            |
| `-shared`      | –                            | –       | Generate a shared library (shared object) instead of an executable.                                                             |

## Including Libraries

| Flag | Parameter | Description |
|---|--------------|---|
| `--incl=<file>` | file path | Includes the specified library file in the compilation. |

## Warnings

| Flag | Description |
|---|---|
| `-Wall`   | Enable all basic warnings.                                       |
| `-Wextra` | Enable extended warnings.                                        |
| `-Werror` | Treat all warnings as errors (compilation stops on any warning). |
| `-Wignor` | Disable all warnings.                                            |

## Target Architecture

These flags allow you to specify the characteristics of the target platform for which code is generated. If a flag is provided without an explicit value (e.g., `--tarch`), the default `nativ` (native architecture of the current system) is used.

| Flag | Allowed Values | Default | Description |
|---|---|---|---|
| `--tarch=<arch>` | `x86`, `x86_64`, `amd64`, `arm`, `nativ`                   | `nativ` | Processor architecture.  |
| `--tcore=<core>` | `UNIX`, `BSD`, `GNUHurd`, `Linux`, `Darwin`, `NT`, `nativ` | `nativ` | Operating system kernel. |
| `--tbits=<bits>` | `64`, `32`, `16`, `8`, `nativ`                             | `nativ` | Processor bit width.     |

## Debug Output

The `--debug-info` flag controls the generation of debug output to stdout. **Debug output is now off by default**; it is only produced when this flag is explicitly given with a valid mode.  
Each invocation of `--debug-info` accepts exactly **one** mode. To enable multiple outputs, supply the flag multiple times.

| Mode | Description |
|---|---|
| `lexical`    | Output lexer tokens (result of lexical analysis). |
| `syntax`     | Output the abstract syntax tree (AST).            |
| `semantic`   | Output the results of semantic analysis.          |
| `preprocess` | Show preprocessor output (future).                |
| `ir`         | Show intermediate representation (IR).            |
| `optim`      | Show optimization stages.                         |
| `compile`    | Show code generation details.                     |
| `build`      | Show build process details.                       |
| `linker`     | Show linking information.                         |
| `all`        | Enable all available debug outputs.               |

Example:
```bash
paxsy --debug-info=lexical --debug-info=syntax -c prog main.px
```

## Miscellaneous Flags

| Flag      | Description |
|---|---|
| `-safe`   | Enables safe memory mode.              |
| `-time`   | Output the time taken for compilation. |
| `-stats`  | Display compilation statistics.        |

# Argument Files (`@filename`)

Instead of listing all flags directly on the command line, you can place them in a text file and pass the file name prefixed with `@`. The contents of the file are split on whitespace (space, tab, newline) and each token is inserted into the command line in place of the `@filename`.

**Example file `flags.txt`:**
```
-Wignor -time -stats
--tarch=arm
```

**Invocation:**
```bash
paxsy @flags.txt -o prog main.px
```
This is equivalent to:
```bash
paxsy -Wignor -time -stats --tarch=arm -o prog main.px
```

Argument files can be nested (one file may reference another `@file`). There is no fixed limit on nesting depth, but beware of circular references.

# Value Validation

For flags with a restricted set of allowed values (`--c`, `--tarch`, `--tcore`, `--tbits`, `--debug-info`), the compiler checks that the provided value is among the permitted ones. If not, an error message is displayed along with a suggestion to consult `-help`.

# Processing Order

1. All `@filename` expansions are performed first (recursively).
2. Flags and positional arguments are then processed in the order they appear.
3. If the `-o` flag is not given, the first positional argument becomes the output file name.
4. The remaining positional arguments are treated as source files.
5. Compilation of each source file proceeds in the given order.

# Usage Examples

## Simple Compilation
```bash
paxsy -c prog main.px
```
Creates an executable named `prog` (default format `nativ`).

## Compile to Object File
```bash
paxsy -c -o main.o main.px
```

## Generate Debug Output to stdout
```bash
paxsy --debug-info=lexical main.px
```

## Specify Multiple Debug Modes
```bash
paxsy --debug-info=lexical --debug-info=syntax --debug-info=semantic main.px
```

## Compile with Warnings as Errors
```bash
paxsy -c -Werror -Wall prog main.px
```

## Using Arguments from a File
```bash
paxsy @build_flags.txt prog main.px
```
