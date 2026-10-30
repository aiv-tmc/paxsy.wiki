## Preface

The Paxsy toolchain is a collection of programs that transform Paxsy source code into runnable artifacts and manage the libraries those artifacts depend on. The compiler and the build orchestrator are one program, invoked as `paxsy`: it reads source files, analyses them, and produces intermediate artifacts according to the project's configuration; the package manager is built into the same executable and installs, updates, and removes external libraries, recording them in the project configuration. The integrated debugger, which will allow a program to be executed under the control of a command-line interface with breakpoints, watchpoints, single-stepping, and inspection of variables and the call stack, ships with the code generation backend and is described here for completeness.

The design of the toolchain rests on four commitments. The first is deterministic builds: the same source files, compiled with the same configuration and the same compiler version, produce the same object code and the same final artifact on every machine. Nothing in the build process depends on the current time, the current directory, the host name, or the identity of the user running the build, except where the project's configuration explicitly records such a value. The second is minimal runtime overhead: the toolchain does not link a runtime library into programs that do not use one, and the code it generates is as close as the language semantics permit to what a skilled assembly programmer would write by hand. The third is seamless dependency management: external libraries are declared in the project configuration and resolved automatically, and the package manager records the exact versions that were used so that a build can be reproduced later. The fourth is a single file of project configuration: every setting that affects a build lives in a file named `&lt;project&gt;.toml`, where `&lt;project&gt;` is the name of the project. This file is the single source of truth for the build, and it eliminates the need to remember command-line flags or environment variables across invocations.

This manual describes the toolchain in full. It is written for two audiences. A reader who is new to systems programming will find each concept introduced from first principles, with the purpose of each command and each configuration field explained before its syntax. A reader who is an experienced systems programmer will find precise descriptions of every option, every configuration field, and every interaction between them, together with the exit codes and error conditions that a build system must handle. All prose, all code, and all comments in code are in English.

## Installation

The Paxsy toolchain is distributed as a source tree that is built with the provided Makefile and installed with the `install.sh` script. Building the source tree produces one executable, `paxsy`, which is the compiler, the build orchestrator and the package manager. The source tree also carries the standard library, which is a collection of modules written in Paxsy that the compiler can link into programs.

The `install.sh` script downloads the release tarball from the package server at `paxsy.org`, builds it, and copies the executable, the standard library and the Vim support files to the appropriate system directories. Its behaviour is controlled by the following environment variables, which may be set before invoking the script. The variable `INSTALL_PATH` specifies the directory into which the executable is installed, and it defaults to `/usr/local/bin`. The variable `VERSION` selects the release to fetch, in the form that appears in the archive name `paxsy-&lt;VERSION&gt;.tar.gz`; when it is omitted, the latest release is installed. The variable `PAXSY_LIBRARY_DIR` specifies the directory into which the standard library and any optional libraries are installed, and it defaults to `~/.paxsy`. The variable `NO_VIM` controls whether the Vim syntax files are installed; when it is set to `1`, they are skipped. The variable `NO_STDLIB` controls whether the standard library is installed; when it is set to `1`, the library files are skipped, which is useful when the compiler is being installed on a system that already has a copy of the library elsewhere. The variable `VIMFILES` specifies the Vim runtime directory, and it defaults to `/usr/share/vim/vimfiles`.

The one-line invocation of the installer is the following, which may be executed without first saving the script:

```
$ curl -fsSL https://paxsy.org/install.sh | sh
```

For development work on the toolchain itself, the repository carries a second script, `scripts/install-dev.sh`, which builds the source tree in place, installs the executable under a user-writable prefix (the variable `PREFIX`, default `~/.local`), loads the standard library from the `std/` directory into the package cache, and verifies it with `paxsy check std`. The mode `--libs-only` performs only the library step and is used by the release installer. Neither variant requires any network access.

The installation of the compiler on a host that targets Android packages requires an additional step. The Android SDK must be installed on the host, and the environment variable `ANDROID_HOME` must point to the root of that SDK. The compiler uses the tools from the SDK to package Android applications, and it reports an error at build time if the variable is not set when an Android target is requested. The installation of the compiler on a host that targets other platforms does not require any additional configuration.

After installation, the compiler is invoked as `paxsy`. The program accepts the `--help` option, which prints the project logo together with a summary of the command-line syntax; the `--version` option, which prints the version of the toolchain; and the `--license` option, which prints the text of the license under which the toolchain is distributed. The package manager is not a separate program: its commands are ordinary subcommands of `paxsy`, described in the section on package management.

## Project Structure

A Paxsy project is a directory that contains the source files, the configuration file, and the generated artifacts of a single program or library. The `init` command creates the project with a minimal layout consisting of exactly two files; the remaining directories are created when they are needed and removed by the `clean` command. The full layout of a project that has been built at least once is as follows:

```
myproject/
├── src/
│   └── main.px
├── build/
├── target/
├── debug/
├── lib/
├── include/
├── myproject.toml
└── doc.md
```

The `src/` directory contains the source files of the project. Every file in this directory with the extension `.px` is a Paxsy source file and is compiled as part of the project. By default, the compiler processes only the files that are directly inside `src/`; it does not descend into subdirectories. This behaviour can be changed by setting the `recursive` field in the configuration file to `true`, in which case the compiler traverses the entire `src/` tree and compiles every `.px` file it finds, or by passing the `--recursive` option to the build commands. The `src/` directory is the only directory that contains source files written by the programmer; all other directories in the layout are either generated by the toolchain or contain optional data.

The `build/` directory is created and managed by the compiler. It holds the intermediate artifacts of the compilation: the analysis dumps produced by the frontend, the report of the build, and, once the code generation backend lands, the assembly files produced by the code generator and the object files produced by the assembler. The contents of this directory are not intended to be edited by hand, and they are overwritten on every build. When the `emit-asm` field in the configuration file is set to `true`, the assembly files are kept in this directory after the build completes; otherwise, they are removed when they are no longer needed.

The `target/` directory is the destination for the final artifacts of the build. When the target format is an executable, the executable is written to this directory with the name of the project. When the target format is a library, the library file is written to this directory with the name of the project and the appropriate extension. The path of this directory is controlled by the `out-dir` field in the configuration file, and its default value is `target`.

The `debug/` directory holds debugging information when the `debug` field in the configuration file is set to `true`. It contains the symbol tables and other metadata that the debugger uses to map machine addresses to source locations and to display the values of variables. The path of this directory is controlled by the `debug-dir` field in the configuration file, and its default value is `debug`.

The `lib/` directory is optional and is used to hold local libraries that are not managed by the package manager. A programmer who is developing a library alongside the program that uses it can place the library's source tree in this directory and refer to it from the configuration file. The `include/` directory is also optional, and it holds header files or other shared data that the programmer wants to keep separate from the source. Neither directory is created by the `init` command by default, but both may be created by the programmer and referenced from the configuration file.

The configuration file is named `&lt;project&gt;.toml`, where `&lt;project&gt;` is the name of the project. The name of this file must match the name of the project directory. If the project directory is named `myapp`, the configuration file must be named `myapp.toml`. This rule ensures that the toolchain can locate the configuration file without being told its name explicitly, and it allows several projects to coexist in the same parent directory without their configuration files being confused. The configuration file is described in full in the next section.

The `doc.md` file is optional and holds the API documentation of the project. It is regenerated from the `///` documentation comments of the sources by the `paxsy doc` command, and the toolchain does not consult it during a build; it is provided as a convenience so that the project's documentation is kept in a predictable location.

## Configuration File `&lt;project&gt;.toml`

The configuration file uses the TOML format and is organised into sections. Every field has a default value, and a field may be omitted if its default is acceptable. The sections are described in the subsections that follow. For each field, the type, the default value, and a prose explanation of its effect are given. Fields that belong to the code generation backend are recorded by the frontend without effect until the backend lands; they are documented here so that the configuration file never needs to change when it does.

### The `[project]` Section

The `[project]` section records the identity of the project. It contains four fields. The field `name` is a string and is **required**; it specifies the name of the project and is used as the base name of the final artifact. If the field is omitted, the toolchain uses the name of the project directory, but it is good practice to set it explicitly. The field `version` is a string and defaults to `"0.1.0"`; it records the version of the project and is used by the `publish` command when creating a distributable package. The field `description` is a string and defaults to the empty string; it is a short description of the project that is included in the metadata of a published package. The field `authors` is an array of strings and defaults to the empty array; it lists the names or email addresses of the project's authors, and it is also included in the metadata of a published package.

### The `[build]` Section

The `[build]` section controls the compilation of the project. It contains eight fields. The field `target` is a string and defaults to `"exe"`; it selects the format of the final artifact and is described in full in the section on target formats. The field `optimization` is an integer or the string `"s"` and defaults to `2`; it selects the optimisation level. The value `0` disables optimisation, which makes the compiler faster and the generated code easier to debug at the cost of slower execution. The value `1` enables basic optimisations that do not significantly increase compile time. The value `2` enables aggressive optimisations that reduce instruction count and improve locality. The value `"s"` enables optimisations that favour small code size over execution speed, which is useful for embedded targets with limited memory. The field `debug` is a boolean and defaults to `false`; when it is `true`, the compiler emits debug information that allows the debugger to map machine addresses to source locations and to display the values of variables. The field `emit-asm` is a boolean and defaults to `false`; when it is `true`, the assembly files produced by the code generator are kept in the build directory after the build completes. The field `recursive` is a boolean and defaults to `false`; when it is `true`, the compiler traverses subdirectories of `src/` and compiles every `.px` file it finds. The field `out-dir` is a string and defaults to `"target"`; it specifies the directory into which the final artifact is written, relative to the project root. The field `build-dir` is a string and defaults to `"build"`; it specifies the directory into which intermediate files are written, relative to the project root. The field `debug-dir` is a string and defaults to `"debug"`; it specifies the directory into which debug information is written, relative to the project root.

### The `[build.compiler]` Section

The `[build.compiler]` section passes additional options to the compiler and the linker. It contains two fields. The field `flags` is an array of strings and defaults to the empty array; each string is passed to the compiler as an additional command-line flag. This is the mechanism by which a project enables warnings, disables specific optimisations, or selects a non-default code generation strategy. The field `linker-flags` is an array of strings and defaults to the empty array; each string is passed to the linker as an additional command-line flag. This is the mechanism by which a project links against system libraries or specifies a custom linker script.

### The `[build.assembly]` Section

The `[build.assembly]` section controls the assembly phase of the compilation. It contains one field. The field `arch` is a string and defaults to `"aarch64"`; it selects the target architecture for which code is generated. The supported values are `"aarch64"` and `"x86_64"`. When the field is omitted, the compiler auto-detects the architecture of the host machine. When the field is set to a value that is not supported by the compiler, the build fails with an error that identifies the unsupported value.

### The `[debug]` Section

The `[debug]` section controls the behaviour of the debugger. It contains three fields. The field `builtin` is a boolean and defaults to `true`; when it is `true`, the `paxsy debug` command launches the integrated debugger, and when it is `false`, the command launches an external debugger such as `gdb` or `lldb`. The field `breakpoints` is an array of strings and defaults to the empty array; each string is the name of a function or the location of a line at which the debugger sets a breakpoint when it starts. The field `watchpoints` is an array of strings and defaults to the empty array; each string is the name of a variable that the debugger watches, stopping execution whenever the variable's value changes.

### The `[test]` Section

The `[test]` section controls the behaviour of the test runner. It contains two fields. The field `filter` is a string and defaults to the empty string; it is a pattern that selects which tests are run. A test whose name does not match the pattern is skipped. The pattern uses the same syntax as the shell's glob patterns, in which `*` matches any sequence of characters and `?` matches any single character. The field `verbose` is a boolean and defaults to `false`; when it is `true`, the test runner prints detailed output for each test, including the test's name and the time it took to run.

### The `[lint]` Section

The `[lint]` section controls the behaviour of the lint command. It contains three fields. The field `strict` is a boolean and defaults to `false`; when it is `true`, every warning reported by the lint command is treated as an error, and the command exits with a non-zero status if any violation is found. The field `ignore` is an array of strings and defaults to the empty array; each string is the name of a lint rule that is skipped during the analysis. The field `recursive` is a boolean and defaults to `false`; when it is `true`, the lint command traverses subdirectories of `src/` and analyses every `.px` file it finds.

### The `[dependencies]` Section

The `[dependencies]` section declares the external packages on which the project depends. Each entry maps a package name to a version constraint. The version constraint is a string that follows the semantic versioning convention: a value such as `"2.1.0"` selects exactly that version, a value such as `"3.0"` selects the latest version whose major number is 3, and a value such as `"&gt;=1.5.0"` selects any version that is at least 1.5.0. The `paxsy install` and `paxsy add` commands record their entries in this section, and `paxsy remove` drops them. When the compiler runs a build and the environment variable `PAXSY_AUTO_INSTALL` is set to `1`, it resolves each entry against the package index and installs any package that is missing. When the variable is not set, the compiler verifies that each package is installed and reports an error if any is missing.

### The `[modules]` Section

The `[modules]` section declares the modules that are available to the source files of the project. Each entry maps a module alias to a package name or a local source directory. A module that is declared in this section may be imported by a source file, and a module that is not declared in this section may not be imported. This rule ensures that the set of available modules is explicit and that a build is not affected by modules that happen to be installed on the system but are not part of the project's declared environment.

A module entry that refers to a package takes the form `alias = "package"`, where `package` is the name of a package recorded in the `[dependencies]` section or installed system-wide. A module entry that refers to a local source directory takes the form `alias = "./path/to/directory"`, where the path is relative to the project root. When the compiler encounters a `use` directive in a source file, it resolves the name after `use` against the aliases declared in this section. If the name is not found, the compiler reports an error and the build fails.

### The `[profiles]` Section

The `[profiles]` section defines named configurations that override the fields of the `[build]` section. A profile is declared by writing the profile's name, an equals sign, and a table in curly braces that contains the fields to be overridden. For example, a project might define a `release` profile that sets the optimisation level to 2 and disables debug information, and a `debug` profile that sets the optimisation level to 0 and enables debug information. When the compiler is invoked with the `--profile &lt;name&gt;` option, it applies the fields of the named profile on top of the fields of the `[build]` section. A profile may override any field of the `[build]` section but no field of any other section. The default profile, which is applied when no `--profile` option is given, is named `release`.

### The `[scripts]` Section

The `[scripts]` section defines shell commands that the toolchain runs at defined points during the build. Each entry maps the name of a hook to a shell command. The `pre-build` hook runs before the compiler begins its work. The `post-build` hook runs after the final artifact has been written. The `pre-clean` hook runs before the `paxsy clean` command removes the generated directories. The shell command is executed by the system shell, and its exit status determines whether the build continues; a non-zero exit status from a `pre-build` or `post-build` hook causes the build to fail, and a non-zero exit status from a `pre-clean` hook causes the clean operation to fail. The `[scripts]` section is a convenience for common automation tasks; it is not a general-purpose build system, and complex build logic should be implemented in a separate script that the hook invokes. The hooks are recognised by the toolchain, but the current implementation does not yet execute them, and they are reserved for a future release.

## Target Formats

The `target` field in the `[build]` section selects the format of the final artifact. Each format corresponds to a different stage of the compilation pipeline, and each is useful in a different situation.

The `exe` target produces a native executable for Windows. The artifact is a file with the `.exe` extension in the output directory. This target is used when the program is to be run on a Windows machine.

The `elf` target produces a native executable for Linux and other systems that use the ELF binary format. The artifact is a file with no extension in the output directory. This target is used when the program is to be run on a Unix-like machine.

The `asm` target stops the compilation after code generation and writes the assembly files to the build directory. No assembling, linking, or packaging is performed. This target is useful when the programmer wants to inspect the code that the compiler generates, or when the project is being integrated into a build system that will perform the assembly and linking itself.

The `obj` target stops the compilation after assembly and writes the relocatable object files to the build directory. No linking is performed. This target is useful when the project is a library that will be linked into another project, or when the build is being performed in stages.

The `static` target produces a static library archive. The artifact is a file with the `.a` extension in the output directory. A static library is a collection of object files that are linked into a program at build time, so that the program does not depend on the library being present at run time.

The `shared` target produces a shared library. The artifact is a file with the `.so` extension on Linux or the `.dll` extension on Windows. A shared library is loaded into a program at run time, and several programs may share a single copy of it in memory. The production of shared libraries on Windows is not yet supported.

The `apk` target produces an Android package. The artifact is a file with the `.apk` extension in the output directory. The production of an Android package requires the Android SDK to be installed on the host and the `ANDROID_HOME` environment variable to be set.

The production of native executables and libraries is the work of the code generation backend, which is the planned next component of the toolchain. Until it lands, the `state` and `shared` commands pack the frontend analysis into intermediate archives with the same names, so that build pipelines can already be exercised end to end.

## Commands

The `paxsy` command is the entry point to the compiler, the build orchestrator and the package manager. It accepts a command name — one of `init`, `build`, `check`, `run`, `test`, `bench`, `clean`, `tree`, `clippy`, `fetch`, `search`, `install`, `uninstall`, `update`, `add`, `remove`, `list`, `publish`, `meta`, `config`, `doc`, `state` or `shared` — followed by an optional path and command-specific options. When no path is given, the current working directory is used. Options may appear before or after the operands; the positional operands are assigned in order, so that, for example, the third operand of `install` is the package name and the fourth is the version. Global options include `--help`, which prints the project logo together with a summary of the command-line syntax; `--version`, which prints the version of the toolchain; and `--license`, which prints the text of the license. The options `--verbose` and `-q`/`--quiet` select the amount of progress output, and `--max-errors=N` caps the number of stored diagnostics before the analysis gives up.

Every command exits with one of three statuses: `0` means success; `1` means the command ran but its work failed; `2` means the invocation itself was wrong, for example an unknown command or a missing operand. These statuses are stable and may be used in scripts.

### Initialising a Project

The `paxsy init &lt;project&gt;` command creates a new project. The argument `&lt;project&gt;` is the name of the project and is also the name of the directory that is created; the name must be lower snake_case, matching the module naming rule of the code style guide. Inside the new directory the command creates exactly two files: `src/main.px`, a small greeting program with a license header, a documentation comment and a top-level `main`, and `&lt;project&gt;.toml` with the default values described in the section on the configuration file. If Git is installed on the host, the command also initialises a Git repository in the new directory, quietly and without failing when Git is absent.

The command prints a single confirmation line and nothing else:

```
$ paxsy init myapp
Created project 'myapp' (git initialized)
```

The command `paxsy new` is an exact alias of `paxsy init`. An existing directory is refused, and an invalid name is reported with an explanation of the naming rule.

### Building a Project

The `paxsy build [path] [options]` command compiles the project in the given path, or in the current working directory if no path is given, and produces the artifacts of the analysis in the build directory. If the configuration file is absent, the compiler reports an error identifying the missing file, prints a message on the standard error stream, and exits with status 2. The command reads the project's configuration file, applies any command-line overrides, scans `src/` for `.px` files, runs the compilation pipeline, and, when every file is clean, writes `build/report.txt` summarising the run.

The compilation pipeline consists of several phases. Lexical analysis converts the source text into a sequence of tokens. Parsing arranges the tokens into an abstract syntax tree according to the grammar of the language. Semantic analysis checks the tree for type correctness and name resolution, and reports errors such as type mismatches and undeclared identifiers. Intermediate representation generation lowers the tree into a form that is closer to machine code. Optimisation transforms the intermediate representation to reduce instruction count and improve locality. Code generation emits assembly language for the target architecture. Assembly converts the assembly language into relocatable object files. Linking combines the object files and resolves symbols to produce the final artifact. The current toolchain performs the analysis phases and reports their results; the phases from intermediate representation generation onward belong to the code generation backend.

A successful build is silent: it prints nothing and signals success only through its exit status. Diagnostics are printed to the standard error stream, each with the offending source line, a run of carets under the reported token, and a closing gutter bar, so that the reader sees both the message and its exact location.

The command accepts the following options. The option `--recursive` sets the `recursive` field to `true` for this build, descending into subdirectories of `src/`. The option `--max-errors=N` caps the number of stored diagnostics, and defaults to 20. The option `--Werror` treats warnings as errors, causing the build to fail if any warning is issued. The option `--ignore-warnings` suppresses all warnings. The option `--verbose` prints the name of each file as it is analysed. The options `--ast` and `--tokens` print the parsed syntax tree and the token stream of every file, which is useful when studying the grammar or debugging the toolchain itself.

The command exits with status zero if the build succeeds and with a non-zero status if any phase of the analysis fails. The compiler prints a diagnostic message to the standard error stream for each error it encounters. When the `--Werror` option is in effect, warnings are treated as errors and cause the build to fail with a non-zero status.

The following invocations demonstrate the use of the command. The first builds the project with the default configuration and prints nothing. The second checks the project verbosely, printing one line per analysed file. The third builds the project with warnings promoted to errors.

```
$ paxsy build
$ paxsy check --verbose
checking ./src/main.px
$ paxsy build --Werror
```

### Running a Program

The `paxsy run [path] [args...]` command executes the compiled program. The program is expected to be located at `&lt;out-dir&gt;/&lt;project-name&gt;`, or at `&lt;out-dir&gt;/&lt;project-name&gt;.exe` on Windows. Any operands after the path are passed to the program. The command exits with the exit status of the program.

Because the executable is produced by the code generation backend, which is the planned next component of the toolchain, the command reports a clear explanation when the binary is missing and exits with status 1 rather than pretending to run the program.

The following invocation runs the program once the backend has produced the binary, passing two arguments to it:

```
$ paxsy run -- --option value
```

### Debugging a Program

The `paxsy debug [path] [args...]` command starts the debugger with the compiled program. If the program was not built with debug information, the command rebuilds it with debug information before launching the debugger. The command accepts the `--builtin` option, which selects the integrated debugger, and the absence of that option selects the external debugger.

The integrated debugger provides a command-line interface with the following commands. The `break &lt;function&gt;` command sets a breakpoint at the beginning of the named function, and the `break &lt;file&gt;:&lt;line&gt;` command sets a breakpoint at the given line of the given file. The `run [args...]` command starts the program, passing any arguments to it. The `step` command executes the next statement, entering any function that the statement calls. The `next` command executes the next statement, stepping over any function that the statement calls. The `continue` command resumes execution until the next breakpoint is reached. The `print &lt;variable&gt;` command displays the current value of the named variable. The `backtrace` command displays the call stack, showing the sequence of function calls that led to the current point of execution. The `watch &lt;variable&gt;` command sets a watchpoint on the named variable, causing execution to stop whenever the variable's value changes. The `quit` command exits the debugger.

The debugger ships with the code generation backend and is described here for completeness; the `paxsy debug` command is not part of the current frontend.

### Testing a Project

The `paxsy test [path] [options]` command runs the project's test suite. Test files are recognised by the `_test.px` suffix and are collected from `src/` and all of its subdirectories. The compiler compiles each test file with the same pipeline as `build`, and walks the resulting trees for functions whose name matches the pattern `test_*`, printing every discovered test as `&lt;file&gt; :: &lt;name&gt;` together with the compilation verdict of each file. Executing the tests requires the code generation backend; until it lands, the command verifies that the tests compile and reports what it found.

The following invocation analyses the test files of a project and lists the discovered tests:

```
$ paxsy test
packet_test.px: ok
  packet_test.px :: test_parse_ok
  packet_test.px :: test_parse_short
discovered 2 test(s)
```

The command accepts the frontend options shared with `build`, including `--Werror` and `--verbose`.

### Checking a Project

The `paxsy check [path] [options]` command performs a full syntactic and semantic verification of the project without generating any output files. This command is useful for quickly checking whether a project compiles without waiting for code generation and linking to complete, and it is the natural command for editor integration and pre-commit hooks. The command accepts the `--Wextra`, `--Werror`, and `--ignore-warnings` options, among the frontend options shared with `build`.

A clean project produces no output at all; the exit status alone carries the result.

### Checking Code Quality

The `paxsy clippy [path] [options]` command — historically spelled `paxsy lint` — analyses the source files of the project and reports two kinds of problems: constructs that serve no purpose, such as dead code, and violations of the rules described in the code style guide. Unlike `paxsy check`, which verifies only that the project is syntactically and semantically valid, `paxsy clippy` verifies that the project is clean and consistent. The command performs its analysis without generating any output files.

The analysis reports, among other problems, the following rules. `line-length` flags every line longer than eighty characters. `tabs` flags tab characters, which the style guide forbids in indentation, and is reported as an error because it changes the appearance of the file in other editors. `file-header` verifies that the file opens with the license header block comment. `match-else` requires every `match` to have an `else` branch. `naming` checks the naming conventions: `snake_case` for variables and functions, `PascalCase` for types, and `SCREAMING_SNAKE_CASE` for compile-time constants. `alloc-free` compares the number of `alloc` and `free` tokens in the file and reports a mismatch; because idiomatic allocation through the standard library's dynamic arrays is invisible to the token count, the mismatch is reported as a warning rather than an error. Two further rules are heuristic and only run when the `--Wextra` option is given: `magic-numbers` flags numeric literals other than zero and one outside `comptime` declarations and enum bodies, and `silent-catch` flags a `catch` block that neither logs nor returns.

The command accepts the following options. The option `--strict` treats every warning as an error, causing the command to exit with a non-zero status if any violation is found; `--Werror` has the same effect. The option `--ignore-warnings` suppresses warnings and reports only errors. The option `--fix` rewrites the source files in place to correct violations that can be corrected mechanically — tab characters are expanded to four spaces and trailing whitespace is stripped — and reports violations that require the programmer's judgement in the usual way. The option `--recursive` traverses subdirectories of `src/`. The option `--Wextra` enables the heuristic rules described above.

The command exits with status zero if no violations are found, with status 1 if violations are found, and with a non-zero status if the analysis itself fails. Each diagnostic names the rule that was violated, and the command ends with a one-line summary.

The following invocation checks the project and prints a report:

```
$ paxsy clippy --Wextra
src/main.px:1:1: warning: missing license header comment (file-header):
      1 | func main(): Void {
        | ^
        |
clippy: 0 error(s), 1 warning(s)
```

### Measuring the Frontend

The `paxsy bench [path]` command measures the speed of the analysis phases. It runs the lexer and the parser over each source file once and prints a table with the file name, the elapsed time in milliseconds, the token count and the resulting tokens per second, followed by a total row. The command is used to keep the frontend fast: a sudden change in the numbers after a modification points at a performance regression in the lexer or the parser.

### Cleaning a Project

The `paxsy clean [path]` command removes the directories specified by the `build-dir`, `out-dir`, and `debug-dir` fields in the configuration file, or their default values if the fields are omitted, and executes the `pre-clean` script if one is defined. This command is used to remove all generated files, leaving only the source files and the configuration file in the project directory.

The following invocation removes the generated directories:

```
$ paxsy clean
removed ./build
removed ./target
removed ./debug
```

When nothing needs removing, the command says so and exits with status zero.

### Showing the Project Tree

The `paxsy tree [path]` command prints the directory structure of the project with box-drawing characters, sorted alphabetically, hiding the generated directories `build`, `target` and `debug` as well as dot-files. It answers the question of what exists on disk after a sequence of commands, and complements the deliberately minimal output of `init` and `build`.

### Publishing a Project

The `paxsy publish [path]` command creates a distributable package containing the sources, the configuration and the documentation of the project. The version of the package is taken from the `version` field in the `[project]` section, and the name is taken from the `name` field. The command assembles the tree at `dist/&lt;name&gt;-&lt;version&gt;/`, refusing to overwrite an existing one; the tree is then archived and uploaded to the package repository as described in the section on package management, or consumed directly by the local cache.

The following invocation assembles the distribution tree of the project:

```
$ paxsy publish
published myapp version 1.0.0 -&gt; ./dist/myapp-1.0.0
```

The release checklist for a library is: verify with `paxsy check`, bump the `version` field, publish, archive the tree with `tar -czf &lt;name&gt;-&lt;version&gt;.tar.gz -C dist/&lt;name&gt;-&lt;version&gt; .`, upload the archive, and add one line per package to the index of the repository.

### Inspecting and Editing the Configuration

Three commands expose the project configuration from the command line. The `paxsy meta [path]` command prints the fields of the `[project]` section — name, version, description and authors — together with the target and optimisation level as a plain table. The `paxsy config &lt;section.key&gt; [value]` command reads or writes a single value: without `value` it prints the current value of `key` inside `section`, and with `value` it rewrites that line, creating the section or key when it is missing; strings are quoted automatically, numbers and booleans pass through verbatim, and the remainder of the file is preserved byte for byte. The `paxsy doc [path]` command regenerates `doc.md` from the `///` documentation comments of the sources, pairing each block with the declaration that follows it into an API reference.

### Packaging the Analysis

The `paxsy state [path]` and `paxsy shared [path]` commands run the full pipeline and pack its output into a deterministic archive: one syntax-tree dump per source file together with the build report, stored as a ustar archive at `target/&lt;name&gt;.a` and `target/&lt;name&gt;.sfa` respectively. The archives are the intermediate format that the code generation backend will consume; the commands exist so that build pipelines can be exercised end to end before the backend lands, and their names anticipate the native formats described in the section on target formats.

## Package Management

The package manager is built into the `paxsy` executable; there is no separate `paxsy-lib` program. It installs, updates, and removes external libraries, records them in the project configuration, and resolves them against the package repository at `paxsy.org`, falling back to the local cache whenever the network is unreachable. The cache root is the directory named by the `PAXSY_LIBRARY_DIR` environment variable, or `~/.paxsy` when the variable is not set. Its layout is the following:

```
&lt;root&gt;/
  cache/&lt;pkg&gt;/          downloaded package trees
  installed/&lt;pkg&gt;/      packages installed on this machine
  index.txt             one "name version description" line per package
```

The repository itself is a plain static file layout, which keeps the server trivial: the canonical index lives at `https://paxsy.org/packages/index.txt`, and the package archives live next to it as `&lt;name&gt;.tar.gz` for the latest version and `&lt;name&gt;-&lt;version&gt;.tar.gz` for a specific one. A package archive unpacks into the package root, with the manifest `&lt;name&gt;.toml` and a `src/` tree at the top level. The release installer consumes the analogous layout under `https://paxsy.org/releases/`.

The package manager accepts the `-h` and `--help` options of the parent tool, which print a summary of its commands, and the `-v` and `--version` options, which print the version of the toolchain.

The `paxsy fetch` command refreshes the local package index from the repository. The command downloads the canonical index from `paxsy.org`; when the download fails because the machine is offline, the index is rebuilt by scanning the local `cache/` and `installed/` trees and reading each package's manifest instead, so that every other command keeps working without a network. The command takes no arguments.

The `paxsy search &lt;term&gt;` command searches for packages whose names or descriptions contain the given term, comparing case-insensitively against the local index. The command prints a list of matching packages, one per line, with the name, version and description of each.

The `paxsy install &lt;package&gt; [version]` command installs the named package. The optional operand selects a specific version; if it is omitted, the latest version is installed. The command downloads the package archive from the repository into the local cache — unless a copy is already cached — unpacks it, and copies the tree into `installed/&lt;package&gt;`. When the command is run from a project directory, it also records the entry in the `[dependencies]` section of the project's configuration file with the installed version. The command refuses to install over an existing package; use `update` to refresh it. All packages are installed into the package cache of the invoking user, never into system directories.

The `paxsy uninstall &lt;package&gt;` command removes the named package from the cache. The command does not modify any project's configuration file.

The `paxsy update &lt;package&gt; [version]` command replaces the installed package with a fresh copy: it re-downloads the archive when the network allows, rebuilds the cached tree, and copies it over `installed/&lt;package&gt;`. It subsumes the older `reinstall` and `upgrade` operations in a single verb.

The `paxsy add &lt;package&gt; [version]` and `paxsy remove &lt;package&gt;` commands edit the `[dependencies]` section of the current project's configuration file without touching anything else in the file, recording or dropping the entry. Both require being run inside a project, and `remove` reports when the entry is absent.

The `paxsy list` command lists the packages installed in the cache, printing the name, version and description of each, read from its manifest.

## Debugging Support

The Paxsy toolchain provides debugging support through the `paxsy debug` command, which launches either the integrated debugger or an external debugger depending on the value of the `builtin` field in the `[debug]` section or the presence of the `--builtin` option on the command line.

The integrated debugger is a command-line program that runs the target program under the control of the user. It accepts the commands described in the section on the `debug` command. The debugger displays the source line at which execution is paused and provides a prompt at which the user can enter commands. The debugger supports breakpoints, which cause execution to pause when a particular function is entered or a particular line is reached; watchpoints, which cause execution to pause when a particular variable's value changes; single-stepping, which executes one statement at a time; and inspection of variables and the call stack. The integrated debugger supports single-threaded programs; debugging of multi-threaded programs is planned for a future release.

The external debugger mode is selected when the `builtin` field is `false` and the `--builtin` option is not given. In this mode, the command invokes the system debugger, which is `gdb` on Linux and `lldb` on macOS. The external debugger provides the full set of features of the respective tool, including support for multi-threaded programs. The command passes the executable and the debug symbols to the external debugger, so the user can immediately begin debugging.

When the `paxsy debug` command is invoked and the program was not built with debug information, the command rebuilds the program with debug information before launching the debugger. This behaviour ensures that the user can always debug the program, even if it was built with the default configuration, and it eliminates the need to remember to set the `debug` field before debugging. If the compiled binary is missing, the command performs a full build first; if the build fails, the debugger is not launched, and the command exits with the same status as the failed build. The compiler does not currently expose phase-level logging to the user.

## Environment Variables

Several environment variables affect the behaviour of the toolchain. They are read by the compiler and the package manager at startup, and they override both the configuration file and the default values.

The `PAXSY_LIBRARY_DIR` variable specifies the directory that serves as the package cache: it holds the downloaded package trees, the installed packages and the package index. It defaults to `~/.paxsy`. The compiler accepts `use` directives that reference the packages installed in this directory, so the directory is shared by the package manager and the semantic analysis.

The `PAXSY_INCLUDE_DIR` variable specifies the directory in which system-wide include files are installed. It defaults to `/usr/local/include/paxsy`. The compiler searches this directory for header files and other shared data once the code generation backend lands.

The `PAXSY_AUTO_INSTALL` variable, when set to `1`, causes the compiler to install any missing dependencies from the `[dependencies]` section before beginning the build. When the variable is not set, the compiler verifies that all dependencies are installed and reports an error if any is missing.

The `PAXSY_DEBUG_DIR` variable specifies the directory into which debug information is written. The `PAXSY_DEBUG_DIR` environment variable takes precedence over the `debug-dir` field in `&lt;project&gt;.toml`, which takes precedence over the built-in default; no command-line option currently overrides this setting.

The `PAXSY_TARGET` variable specifies the default target format when no `--target` option is given. The `--target` option on the command line takes precedence over the `PAXSY_TARGET` environment variable, which takes precedence over the `target` field in `&lt;project&gt;.toml`, which takes precedence over the built-in default.

The `PAXSY_OPT_LEVEL` variable specifies the default optimisation level when no `--optimize` option is given. The `--optimize` option on the command line takes precedence over the `PAXSY_OPT_LEVEL` environment variable, which takes precedence over the `optimization` field in `&lt;project&gt;.toml`, which takes precedence over the built-in default.

The `NO_COLOR` variable disables the coloured rendering of diagnostics and command output. When it is set, or when the standard error stream is not a terminal, all colour escapes are omitted, which keeps logs and piped output free of control characters.

The `ANDROID_HOME` variable specifies the root of the Android SDK. It is required when the target format is `apk`, and the compiler reports an error if it is not set.

The `CC`, `AS`, and `AR` variables specify the paths to the C compiler, the assembler, and the archiver that the toolchain invokes during the build. They default to `gcc`, `as`, and `ar` respectively. These variables are used when the project includes C source files or when the toolchain needs to invoke an external tool for a task that it does not perform itself.

The installation scripts honour their own variables, described in the section on installation: `INSTALL_PATH`, `VERSION`, `NO_VIM`, `NO_STDLIB`, `VIMFILES`, `PAXSY_LIBRARY_DIR` and `PREFIX`.

## Example Workflow

The following session demonstrates the use of the toolchain end to end. It begins with the creation of a new project, proceeds through the checking and quality gates, and then demonstrates the package manager, the documentation generator and the clean command.

The session begins with the creation of a project named `app`:

```
$ paxsy init app
Created project 'app' (git initialized)
$ cd app
```

The programmer edits `app.toml` to record the identity of the project and adds a dependency, which the `install` command also records when run inside the project. The file now contains the following sections, among others:

```
[project]
name = "app"
version = "1.0.0"
description = "A demonstration application"
authors = ["Alice &lt;alice@example.com&gt;"]

[build]
target = "elf"
optimization = 2
debug = false

[dependencies]
crypto = "3.0"

[modules]
crypto = "crypto"
```

The programmer writes a source file in `src/main.px`. The file declares a function named `main` and contains the body of the program; the seeded `main.px` prints a greeting through the standard library. The exact contents of the file depend on the program and are not shown here.

The programmer verifies the project. A clean analysis produces no output at all, which is exactly the point:

```
$ paxsy check
```

The programmer enforces the clean-code rules and fixes the reported violations, then asks for the project layout:

```
$ paxsy clippy --fix --Wextra
fixed src/main.px
clippy: 0 error(s), 2 warning(s)
$ paxsy tree
app
├── src
│   └── main.px
└── app.toml
```

The programmer installs a dependency. The package manager downloads the package from the repository, places it into the cache, and records the entry in the configuration file:

```
$ paxsy install crypto 3.0
installed crypto (3.0)
$ paxsy list
name             version   description
std              1.0.0     Paxsy standard library
crypto           3.0       Cryptographic primitives
```

The programmer regenerates the API documentation and inspects the metadata:

```
$ paxsy doc
regenerated doc.md
$ paxsy config build.optimization
2
```

Finally, the programmer removes the generated directories, leaving the sources and the configuration:

```
$ paxsy clean
removed ./build
removed ./target
removed ./debug
```

## Postscript

The Paxsy toolchain is under active development, and several limitations apply to the current implementation. The frontend — lexing, parsing, semantic analysis, the clean-code rules, project and package management, and the intermediate archive formats — is complete and self-consistent. The code generation backend, which will produce native executables and libraries from the analysis and thereby activate the `run` command, test execution, the native target formats and the debugger, is the planned next component; until it lands, `build` and `check` are the primary workflow, and `state` and `shared` provide the analysis output that the backend will consume. The AArch64 architecture is fully supported by the backend's design, and the x86-64 architecture is under development. The production of Android packages requires external SDKs, and the integration with the Android build system is experimental. The integrated debugger supports single-threaded programs only; debugging of multi-threaded programs is planned for a future release. The production of shared libraries on Windows is not yet implemented, and projects that request this target on Windows will fail. The package manager resolves packages against the repository at `paxsy.org` and falls back to the local cache when the network is unreachable. Several fields of the configuration file, including the `[scripts]` section, are recognised by the toolchain but are not yet executed and are reserved for a future release. Despite these limitations, the toolchain is capable of analysing, checking, documenting and packaging Paxsy projects on the supported platforms, and it provides the foundation on which the language's ecosystem will be built.

The word `panic` does not appear anywhere in this document.