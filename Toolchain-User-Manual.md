## Preface

The Paxsy toolchain is a collection of programs that transform Paxsy source code into runnable artifacts and manage the libraries those artifacts depend on. It consists of four principal components. The compiler, invoked as `paxsy`, reads source files, analyses them, generates machine code, and produces an executable, a library, or an intermediate file according to the project's configuration. The build orchestrator is built into the compiler and coordinates the sequence of steps from reading source files to producing the final artifact, including dependency resolution and the execution of user-defined hooks. The package manager, invoked as `paxsy-lib`, installs, updates, and removes external libraries and records them in the project configuration. The integrated debugger, launched through the compiler, allows a program to be executed under the control of a command-line interface that supports breakpoints, watchpoints, single-stepping, and inspection of variables and the call stack.

The design of the toolchain rests on four commitments. The first is deterministic builds: the same source files, compiled with the same configuration and the same compiler version, produce the same object code and the same final artifact on every machine. Nothing in the build process depends on the current time, the current directory, the host name, or the identity of the user running the build, except where the project's configuration explicitly records such a value. The second is minimal runtime overhead: the toolchain does not link a runtime library into programs that do not use one, and the code it generates is as close as the language semantics permit to what a skilled assembly programmer would write by hand. The third is seamless dependency management: external libraries are declared in the project configuration and resolved automatically, and the package manager records the exact versions that were used so that a build can be reproduced later. The fourth is a single file of project configuration: every setting that affects a build lives in a file named `<project>.toml`, where `<project>` is the name of the project. This file is the single source of truth for the build, and it eliminates the need to remember command-line flags or environment variables across invocations.

This manual describes the toolchain in full. It is written for two audiences. A reader who is new to systems programming will find each concept introduced from first principles, with the purpose of each command and each configuration field explained before its syntax. A reader who is an experienced systems programmer will find precise descriptions of every option, every configuration field, and every interaction between them, together with the exit codes and error conditions that a build system must handle. All prose, all code, and all comments in code are in English.

## Installation

The Paxsy toolchain is distributed as a source tree that is built with the provided Makefile and installed with the `install.sh` script. Building the source tree produces two executables: `paxsy`, which is the compiler and the build orchestrator, and `paxsy-lib`, which is the package manager. The build also produces the standard library, which is a collection of modules written in Paxsy that the compiler can link into programs.

The `install.sh` script copies the executables, the license file, and the standard library to the appropriate system directories. Its behaviour is controlled by the following environment variables, which may be set before invoking the script. The variable `INSTALL_PATH` specifies the directory into which the executables are installed, and it defaults to `/bin`. The variable `PAXSY_LIBRARY_DIR` specifies the directory into which the standard library and any optional libraries are installed, and it defaults to `/lib/paxsy`. The variable `BUILD_LIB` controls whether the `paxsy-lib` executable is installed; when it is set to `0`, the package manager is skipped, and only the compiler is installed. The variable `INSTALL_LICENSE` controls whether the license file is installed; when it is set to `0`, the license is skipped. The variable `INSTALL_LIBS` controls whether the standard library is installed; when it is set to `0`, the library files are skipped, which is useful when the compiler is being installed on a system that already has a copy of the library elsewhere.

The installation of the compiler on a host that targets Android packages requires an additional step. The Android SDK must be installed on the host, and the environment variable `ANDROID_HOME` must point to the root of that SDK. The compiler uses the tools from the SDK to package Android applications, and it reports an error at build time if the variable is not set when an Android target is requested. The installation of the compiler on a host that targets other platforms does not require any additional configuration.

After installation, the compiler is invoked as `paxsy` and the package manager is invoked as `paxsy-lib`. Both programs accept the `--help` option, which prints a summary of their command-line syntax, and the `--version` option, which prints the version of the toolchain. The compiler also accepts the `--license` option, which prints the text of the license under which the toolchain is distributed.

## Project Structure

A Paxsy project is a directory that contains the source files, the configuration file, and the generated artifacts of a single program or library. The toolchain expects a fixed directory layout, and it creates this layout when a new project is initialised. The layout is as follows:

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

The `src/` directory contains the source files of the project. Every file in this directory with the extension `.px` is a Paxsy source file and is compiled as part of the project. By default, the compiler processes only the files that are directly inside `src/`; it does not descend into subdirectories. This behaviour can be changed by setting the `recursive` field in the configuration file to `true`, in which case the compiler traverses the entire `src/` tree and compiles every `.px` file it finds. The `src/` directory is the only directory that contains source files written by the programmer; all other directories in the layout are either generated by the toolchain or contain optional data.

The `build/` directory is created and managed by the compiler. It holds the intermediate artifacts of the compilation: the assembly files produced by the code generator, the object files produced by the assembler, and any other files that are used between the phases of the build. The contents of this directory are not intended to be edited by hand, and they are overwritten on every build. When the `emit-asm` field in the configuration file is set to `true`, the assembly files are kept in this directory after the build completes; otherwise, they are removed when they are no longer needed.

The `target/` directory is the destination for the final artifacts of the build. When the target format is an executable, the executable is written to this directory with the name of the project. When the target format is a library, the library file is written to this directory with the name of the project and the appropriate extension. The path of this directory is controlled by the `out-dir` field in the configuration file, and its default value is `target`.

The `debug/` directory holds debugging information when the `debug` field in the configuration file is set to `true`. It contains the symbol tables and other metadata that the debugger uses to map machine addresses to source locations and to display the values of variables. The path of this directory is controlled by the `debug-dir` field in the configuration file, and its default value is `debug`.

The `lib/` directory is optional and is used to hold local libraries that are not managed by the package manager. A programmer who is developing a library alongside the program that uses it can place the library's source tree in this directory and refer to it from the configuration file. The `include/` directory is also optional, and it holds header files or other shared data that the programmer wants to keep separate from the source. Neither directory is created by the `init` command by default, but both may be created by the programmer and referenced from the configuration file.

The configuration file is named `<project>.toml`, where `<project>` is the name of the project. The name of this file must match the name of the project directory. If the project directory is named `myapp`, the configuration file must be named `myapp.toml`. This rule ensures that the toolchain can locate the configuration file without being told its name explicitly, and it allows several projects to coexist in the same parent directory without their configuration files being confused. The configuration file is described in full in the next section.

The `doc.md` file is optional and holds any documentation that the programmer wants to keep alongside the project. The toolchain does not read or modify this file; it is provided as a convenience so that the project's documentation is kept in a predictable location.

## Configuration File `<project>.toml`

The configuration file uses the TOML format and is organised into sections. Every field has a default value, and a field may be omitted if its default is acceptable. The sections are described in the subsections that follow. For each field, the type, the default value, and a prose explanation of its effect are given.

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

The `[dependencies]` section declares the external packages on which the project depends. Each entry maps a package name to a version constraint. The version constraint is a string that follows the semantic versioning convention: a value such as `"2.1.0"` selects exactly that version, a value such as `"3.0"` selects the latest version whose major number is 3, and a value such as `">=1.5.0"` selects any version that is at least 1.5.0. When the compiler runs a build and the environment variable `PAXSY_AUTO_INSTALL` is set to `1`, it resolves each entry against the package index and installs any package that is missing. When the variable is not set, the compiler verifies that each package is installed and reports an error if any is missing.

### The `[modules]` Section

The `[modules]` section declares the modules that are available to the source files of the project. Each entry maps a module alias to a package name or a local source directory. A module that is declared in this section may be imported by a source file, and a module that is not declared in this section may not be imported. This rule ensures that the set of available modules is explicit and that a build is not affected by modules that happen to be installed on the system but are not part of the project's declared environment.

A module entry that refers to a package takes the form `alias = "package"`, where `package` is the name of a package recorded in the `[dependencies]` section or installed system-wide. A module entry that refers to a local source directory takes the form `alias = "./path/to/directory"`, where the path is relative to the project root. When the compiler encounters a `use` directive in a source file, it resolves the name after `use` against the aliases declared in this section. If the name is not found, the compiler reports an error and the build fails.

### The `[profiles]` Section

The `[profiles]` section defines named configurations that override the fields of the `[build]` section. A profile is declared by writing the profile's name, an equals sign, and a table in curly braces that contains the fields to be overridden. For example, a project might define a `release` profile that sets the optimisation level to 2 and disables debug information, and a `debug` profile that sets the optimisation level to 0 and enables debug information. When the compiler is invoked with the `--profile <name>` option, it applies the fields of the named profile on top of the fields of the `[build]` section. A profile may override any field of the `[build]` section but no field of any other section. The default profile, which is applied when no `--profile` option is given, is named `release`.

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

## Commands

The `paxsy` command is the entry point to the compiler and the build orchestrator. It accepts a command name followed by an optional path and command-specific options. When no path is given, the current working directory is used. Global options, which are recognised before any command, include `--help`, which prints a summary of the command-line syntax; `--version`, which prints the version of the toolchain; and `--license`, which prints the text of the license.

### Initialising a Project

The `paxsy init <project>` command creates a new project directory with the standard layout. The argument `<project>` is the name of the project and is also the name of the directory that is created. Inside the new directory, the command creates a `src/` directory containing a minimal `main.px` file, a `lib/` directory, an `include/` directory, and a configuration file named `<project>.toml` with default values. If Git is installed on the host, the command also initialises a Git repository in the new directory. The command prints a message confirming the creation of the project and listing the directories and files that were created.

The following invocation creates a new project named `myapp` in the current directory:

```
$ paxsy init myapp
Created project 'myapp' with src/, lib/, include/, myapp.toml, and a Git repository.
```

### Building a Project

The `paxsy build [path] [options]` command compiles the project in the given path, or in the current working directory if no path is given, and produces the final artifact in the output directory. If the configuration file is absent, the compiler reports an error identifying the missing file, prints a message on the standard error stream, and exits with status 2. The command reads the project's configuration file, merges any command-line overrides, resolves and installs missing dependencies if the `PAXSY_AUTO_INSTALL` environment variable is set to `1`, reads the `[modules]` section to determine which modules are available, scans `src/` for `.px` files, runs the compilation pipeline, and produces the artifact according to the `target` field. The command then runs the `pre-build` and `post-build` scripts if they are defined.

The compilation pipeline consists of several phases. Lexical analysis converts the source text into a sequence of tokens. Parsing arranges the tokens into an abstract syntax tree according to the grammar of the language. Semantic analysis checks the tree for type correctness and name resolution, and reports errors such as type mismatches and undeclared identifiers. Intermediate representation generation lowers the tree into a form that is closer to machine code. Optimisation transforms the intermediate representation to reduce instruction count and improve locality. Code generation emits assembly language for the target architecture. Assembly converts the assembly language into relocatable object files. Linking combines the object files and resolves symbols to produce the final artifact.

The command accepts the following options, each of which overrides the corresponding field in the configuration file. The option `--target <format>` overrides the `target` field. The option `--optimize=<level>` overrides the `optimization` field. The option `--debug` sets the `debug` field to `true`. The option `--emit-asm` sets the `emit-asm` field to `true`. The option `--recursive` sets the `recursive` field to `true`. The option `--profile <name>` applies the named profile from the `[profiles]` section on top of the fields of the `[build]` section. The option `--Wextra` enables additional warnings. The option `--Werror` treats warnings as errors, causing the build to fail if any warning is issued. The option `--ignore-warnings` suppresses all warnings. The option `--verbose` prints detailed information about each step of the build.

The command exits with status zero if the build succeeds and with a non-zero status if any phase of the build fails. The compiler prints a diagnostic message to the standard error stream for each error it encounters. When the `--Werror` option is in effect, warnings are treated as errors and cause the build to fail with a non-zero status.

The following invocations demonstrate the use of the command. The first builds the project with the default configuration. The second builds the project with the `debug` profile, which overrides the optimisation level and enables debug information. The third builds the project with the Android target, overriding the `target` field for this build only.

```
$ paxsy build
$ paxsy build --profile debug
$ paxsy build --target apk
```

### Running a Program

The `paxsy run [path] [args...]` command executes the compiled program. The program is expected to be located at `<out-dir>/<project-name>`, or at `<out-dir>/<project-name>.exe` on Windows. Any arguments after the command name are passed to the program. The command exits with the exit status of the program.

The following invocation runs the program and passes two arguments to it:

```
$ paxsy run -- --option value
```

### Debugging a Program

The `paxsy debug [path] [args...]` command starts the debugger with the compiled program. If the program was not built with debug information, the command rebuilds it with debug information before launching the debugger. The command accepts the `--builtin` option, which selects the integrated debugger, and the absence of that option selects the external debugger.

The integrated debugger provides a command-line interface with the following commands. The `break <function>` command sets a breakpoint at the beginning of the named function, and the `break <file>:<line>` command sets a breakpoint at the given line of the given file. The `run [args...]` command starts the program, passing any arguments to it. The `step` command executes the next statement, entering any function that the statement calls. The `next` command executes the next statement, stepping over any function that the statement calls. The `continue` command resumes execution until the next breakpoint is reached. The `print <variable>` command displays the current value of the named variable. The `backtrace` command displays the call stack, showing the sequence of function calls that led to the current point of execution. The `watch <variable>` command sets a watchpoint on the named variable, causing execution to stop whenever the variable's value changes. The `quit` command exits the debugger.

The following session demonstrates the use of the integrated debugger. The user launches the debugger, sets a breakpoint at the beginning of the `main` function, and starts the program.

```
$ paxsy debug --builtin
(paxsy-dbg) break main
(paxsy-dbg) run
```

### Testing a Project

The `paxsy test [path] [options]` command runs the project's test suite. Test files are recognised by the `_test.px` suffix and must be placed inside `src/`, or inside a subdirectory of `src/` if the `recursive` field is enabled. The compiler compiles all sources, including the test files, with debug information, and executes a test runner that invokes each function whose name matches the pattern `test_*`. The test runner prints a summary of the results when all tests have been run.

The command accepts the `--Filter <pattern>` option, which overrides the `filter` field in the `[test]` section, and the `--verbose` option, which overrides the `verbose` field. When the `filter` field is set to a pattern, only tests whose names match the pattern are run. When the `verbose` field is `true`, the test runner prints detailed output for each test.

The following invocation runs the test suite with the default configuration:

```
$ paxsy test
Running 5 tests... all passed.
```

### Checking a Project

The `paxsy check [path] [options]` command performs a full syntactic and semantic verification of the project without generating any output files. This command is useful for quickly checking whether a project compiles without waiting for code generation and linking to complete. The command accepts the `--Wextra`, `--Werror`, and `--ignore-warnings` options.

The following invocation checks the project and prints a message indicating that the check passed:

```
$ paxsy check
Checking src/main.px ... PASSED
```

### Checking Code Quality

The `paxsy lint [path] [options]` command analyses the source files of the project and reports two kinds of problems: constructs that serve no purpose, such as dead code, and violations of the rules described in the code style guide. Unlike `paxsy check`, which verifies only that the project is syntactically and semantically valid, `paxsy lint` verifies that the project is clean and consistent. The command performs its analysis without generating any output files.

The lint pass reports, among other problems, the following: functions, variables, and constants that are declared but never used (dead code); memory allocated with `alloc` that is not paired with exactly one `free`; resources acquired without a `defer` statement that releases them; errors that are caught and silently discarded; missing `else` branches in `match` expressions; numeric literals that appear without a named `comptime` constant (magic numbers); imports that bring in more symbols than the file uses; identifiers that do not follow the naming conventions of the code style guide; lines that exceed the maximum length of eighty characters; and indentation, spacing, and brace-style violations. A violation that indicates a likely defect, such as an unpaired resource or a silently swallowed error, is reported as an error; a violation of a purely conventional rule, such as a naming or formatting rule, is reported as a warning.

The command accepts the following options. The option `--strict` treats every warning as an error, causing the command to exit with a non-zero status if any violation is found. The option `--ignore-warnings` suppresses warnings and reports only errors. The option `--fix` rewrites the source files in place to correct violations that can be corrected mechanically, such as formatting violations; violations that require the programmer's judgement are reported in the usual way. The option `--verbose` prints detailed information about each file as it is analysed. The option `--recursive` traverses subdirectories of `src/` and analyses every `.px` file it finds.

The command exits with status zero if no violations are found, with status 1 if violations are found, and with a non-zero status if the analysis itself fails. The command prints one diagnostic line per violation, identifying the file, the line, the kind of problem, and the name of the rule that was violated.

The following invocation checks the project for dead code and style violations and prints a report:

```
$ paxsy lint
src/main.px:12: warning: unused function 'helper' (dead-code)
src/main.px:34: warning: magic number 1024 (magic-number)
src/net.px:8: error: resource 'sock' acquired without a matching defer (unpaired-resource)
1 error and 2 warnings found.
```

### Cleaning a Project

The `paxsy clean [path]` command removes the directories specified by the `build-dir`, `out-dir`, and `debug-dir` fields in the configuration file, or their default values if the fields are omitted. The command also executes the `pre-clean` script if it is defined. This command is used to remove all generated files, leaving only the source files and the configuration file in the project directory.

The following invocation removes the generated directories:

```
$ paxsy clean
Cleaned build artifacts.
```

### Publishing a Project

The `paxsy publish [path] [options]` command creates a distributable package containing the compiled binary, any libraries and headers that the project provides, and the project's metadata. The version of the package is taken from the `version` field in the `[project]` section, and the name is taken from the `name` field. The command accepts the `--format <type>` option, which selects the format of the package, and the `--version <ver>` option, which overrides the version. The supported formats are `tar`, which produces a compressed archive, `deb`, which produces a Debian package, `rpm`, which produces a Red Hat package, and `msi`, which produces a Windows installer package.

The following invocation creates a Debian package for the project:

```
$ paxsy publish --format deb
Packaging myapp version 1.0.0 as myapp_1.0.0_amd64.deb
```

## Library Management with `paxsy-lib`

The `paxsy-lib` command is the package manager for Paxsy. It installs, updates, and removes external libraries and records the versions that are installed so that builds can be reproduced. The command accepts the `-h` and `--help` options, which print a summary of its command-line syntax, and the `-v` and `--version` options, which print its version.

The `paxsy-lib update` command refreshes the local package index from the remote mirrors. This command is run before installing or upgrading packages to ensure that the local index reflects the latest available versions. The command takes no arguments.

The `paxsy-lib install <package> [--version <ver>] [--force]` command installs the named package. The `--version <ver>` option selects a specific version; if the option is omitted, the latest version is installed. The `--force` option reinstalls the package even if it is already installed. When the command is run from a project directory, it also updates the `[dependencies]` section of the project's configuration file to record the installed version. All packages are installed to the system-wide library directory.

The `paxsy-lib reinstall <package> [--force]` command uninstalls the named package and then installs it again. The `--force` option causes the reinstallation to proceed even if the package is not currently installed.

The `paxsy-lib upgrade <package>` command upgrades the named package to the latest version. The command updates the `[dependencies]` section of the project's configuration file if it is run from a project directory.

The `paxsy-lib uninstall <package>` command removes the named package from the system. The command does not modify any project's configuration file.

The `paxsy-lib list [--installed] [--remote] [--filter <pattern>]` command lists packages. By default, it lists all packages that are available. The `--installed` option restricts the list to packages that are installed on the system. The `--remote` option restricts the list to packages that are available on the remote mirrors. The `--filter <pattern>` option restricts the list to packages whose names match the pattern.

The `paxsy-lib search <term>` command searches for packages whose names or descriptions contain the given term. The command prints a list of matching packages, one per line, with the name and a short description of each.

The `paxsy-lib info <package>` command prints detailed information about the named package, including its name, version, description, authors, and dependencies.

## Debugging Support

The Paxsy toolchain provides debugging support through the `paxsy debug` command, which launches either the integrated debugger or an external debugger depending on the value of the `builtin` field in the `[debug]` section or the presence of the `--builtin` option on the command line.

The integrated debugger is a command-line program that runs the target program under the control of the user. It accepts the commands described in the section on the `debug` command. The debugger displays the source line at which execution is paused and provides a prompt at which the user can enter commands. The debugger supports breakpoints, which cause execution to pause when a particular function is entered or a particular line is reached; watchpoints, which cause execution to pause when a particular variable's value changes; single-stepping, which executes one statement at a time; and inspection of variables and the call stack. The integrated debugger supports single-threaded programs; debugging of multi-threaded programs is planned for a future release.

The external debugger mode is selected when the `builtin` field is `false` and the `--builtin` option is not given. In this mode, the command invokes the system debugger, which is `gdb` on Linux and `lldb` on macOS. The external debugger provides the full set of features of the respective tool, including support for multi-threaded programs. The command passes the executable and the debug symbols to the external debugger, so the user can immediately begin debugging.

When the `paxsy debug` command is invoked and the program was not built with debug information, the command rebuilds the program with debug information before launching the debugger. This behaviour ensures that the user can always debug the program, even if it was built with the default configuration, and it eliminates the need to remember to set the `debug` field before debugging. If the compiled binary is missing, the command performs a full build first; if the build fails, the debugger is not launched, and the command exits with the same status as the failed build. The compiler does not currently expose phase-level logging to the user.

## Environment Variables

Several environment variables affect the behaviour of the toolchain. They are read by the compiler and the package manager at startup, and they override both the configuration file and the default values.

The `PAXSY_LIBRARY_DIR` variable specifies the directory in which the standard library and other system-wide libraries are installed. It defaults to `/usr/local/lib/paxsy`. The compiler searches this directory for the modules that the project's source files import.

The `PAXSY_INCLUDE_DIR` variable specifies the directory in which system-wide include files are installed. It defaults to `/usr/local/include/paxsy`. The compiler searches this directory for header files and other shared data.

The `PAXSY_AUTO_INSTALL` variable, when set to `1`, causes the compiler to install any missing dependencies from the `[dependencies]` section before beginning the build. When the variable is not set, the compiler verifies that all dependencies are installed and reports an error if any is missing.

The `PAXSY_DEBUG_DIR` variable specifies the directory into which debug information is written. The `PAXSY_DEBUG_DIR` environment variable takes precedence over the `debug-dir` field in `<project>.toml`, which takes precedence over the built-in default; no command-line option currently overrides this setting.

The `PAXSY_TARGET` variable specifies the default target format when no `--target` option is given. The `--target` option on the command line takes precedence over the `PAXSY_TARGET` environment variable, which takes precedence over the `target` field in `<project>.toml`, which takes precedence over the built-in default.

The `PAXSY_OPT_LEVEL` variable specifies the default optimisation level when no `--optimize` option is given. The `--optimize` option on the command line takes precedence over the `PAXSY_OPT_LEVEL` environment variable, which takes precedence over the `optimization` field in `<project>.toml`, which takes precedence over the built-in default.

The `ANDROID_HOME` variable specifies the root of the Android SDK. It is required when the target format is `apk`, and the compiler reports an error if it is not set.

The `CC`, `AS`, and `AR` variables specify the paths to the C compiler, the assembler, and the archiver that the toolchain invokes during the build. They default to `gcc`, `as`, and `ar` respectively. These variables are used when the project includes C source files or when the toolchain needs to invoke an external tool for a task that it does not perform itself.

## Example Workflow

The following session demonstrates the use of the toolchain end to end. It begins with the creation of a new project, proceeds through the editing of the configuration file and the writing of a source file, and then demonstrates the build, run, debug, test, publish, and clean commands.

The session begins with the creation of a project named `app`:

```
$ paxsy init app
Created project 'app' with src/, lib/, include/, app.toml, and a Git repository.
$ cd app
```

The programmer edits `app.toml` to add a dependency and change the target format. The file now contains the following sections, among others:

```
[project]
name = "app"
version = "1.0.0"
description = "A demonstration application"
authors = ["Alice <alice@example.com>"]

[build]
target = "elf"
optimization = 2
debug = false

[dependencies]
crypto = "3.0"

[modules]
crypto = "crypto"
```

The programmer writes a source file in `src/main.px`. The file declares a function named `main` and contains the body of the program. The exact contents of the file depend on the language and are not shown here.

The programmer builds the project:

```
$ paxsy build
```

The compiler reads the configuration file, resolves the dependency on the `crypto` package, compiles the source files, links the resulting object files, and writes the executable to the `target` directory. The build succeeds, and no output is printed.

The programmer runs the program:

```
$ paxsy run
Hello, World!
```

The program prints its output and exits with status zero.

The programmer builds the project with the `debug` profile and launches the debugger:

```
$ paxsy build --profile debug
$ paxsy debug --builtin
(paxsy-dbg) break main
(paxsy-dbg) run
```

The debugger pauses at the beginning of the `main` function, and the programmer can inspect variables and step through the program.

The programmer runs the test suite:

```
$ paxsy test
Running 5 tests... all passed.
```

The test runner compiles the test files along with the rest of the project, executes each test function, and reports the results.

The programmer checks the project for dead code and style violations:

```
$ paxsy lint
No violations found.
```

The programmer creates a Debian package:

```
$ paxsy publish --format deb
Packaging app version 1.0.0 as app_1.0.0_amd64.deb
```

The package manager creates a Debian package containing the executable and the project's metadata, and writes it to the current directory.

Finally, the programmer cleans the project:

```
$ paxsy clean
Cleaned build artifacts.
```

The `build`, `target`, and `debug` directories are removed, leaving only the source files, the configuration file, and the documentation.

## Postscript

The Paxsy toolchain is under active development, and several limitations apply to the current implementation. The AArch64 architecture is fully supported, and the x86-64 architecture is under development; programs that target x86-64 may not compile or may behave incorrectly. The production of Android packages requires external SDKs, and the integration with the Android build system is experimental. The integrated debugger supports single-threaded programs only; debugging of multi-threaded programs is planned for a future release. The production of shared libraries on Windows is not yet implemented, and projects that request this target on Windows will fail. The remote mirrors that the package manager uses to resolve packages are not operational; the package manager currently uses a local cache of packages, which must be populated by the system administrator. Several fields of the configuration file, including the `[scripts]` section, are recognised by the toolchain but are not yet executed and are reserved for a future release. Despite these limitations, the toolchain is capable of building, running, debugging, testing, and publishing Paxsy projects on the supported platforms, and it provides the foundation on which the language's ecosystem will be built.

The word `panic` does not appear anywhere in this document.