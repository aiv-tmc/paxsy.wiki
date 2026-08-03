# Paxsy Toolchain User Manual

This document describes the Paxsy compiler, build system, and package manager. It covers project setup, configuration, compilation, debugging, and library management.

---

## Overview

Paxsy is a systems‑programming language with a modern build orchestration toolchain. The language syntax is C‑like with extensions for pattern matching, deferred execution (`defer`), inline variables, and error handling via `try`/`catch`. The compiler generates native code for ARM AArch64 (with x86‑64 in development) and supports multiple output formats: human‑readable assembly (`.s`), relocatable object files (`.o`), native executables (`.exe` or ELF), static archives (`.a`), shared objects (`.so`), and Android packages (`.apk`).

The toolchain is designed for deterministic builds, minimal runtime overhead, and seamless dependency management. All project‑specific settings—including target platform, optimisation level, debug mode, output directories, compiler/linker flags, dependencies, and pre‑/post‑build hooks—are stored in a single configuration file (named `<project>.toml`, where `<project>` is the name of your project) in the project root. This eliminates the need to remember lengthy command‑line options and ensures reproducible builds across different environments.

The package manager `paxsy-lib` handles external library dependencies. The compiler provides integrated debugging support with breakpoints, watchpoints, and source‑level stepping.

---

## Installation

After building the source tree (using the provided Makefile), the executables `paxsy` and `paxsy-lib` are built.  **Installation is performed by the `install.sh` script**, which copies the binaries, license, and optional libraries to the system directories.  The script respects the following environment variables:

- `INSTALL_PATH` – destination for executables (default `/bin`)
- `PAXSY_LIBRARY_DIR` – destination for libraries (default `/lib/paxsy`)
- `BUILD_LIB` – if set to `0`, skip operations related to `paxsy-lib` (default `1`)
- `INSTALL_LICENSE` – if set to `0`, skip installation of the license file (default `1`)
- `INSTALL_LIBS` – if set to `0`, skip installation of library files (default `1`)

For APK targets, additional SDKs must be installed and configured via environment variables (`ANDROID_HOME`). Refer to the platform‑specific setup guides for details.

---

## Project Structure

A Paxsy project follows a fixed directory layout, created by the `init` command:

```
myproject/
├── src/
│   └── main.px
├── build/          (generated – assembly and object files)
├── target/         (generated – final executable or library)
├── debug/          (generated – debug symbols and logs, if enabled)
├── lib/            (optional – local libraries not managed by paxsy-lib)
├── include/        (optional – local header files)
├── myproject.toml  (project configuration file – name matches the project)
└── doc.md          (optional project documentation)
```

The `src/` directory **must** contain all source files (extension `.px`). By default, the compiler processes only files directly inside `src/`; subdirectories are not traversed unless the `recursive` option is set in `<project>.toml` (or `--recursive` is passed on the command line).  
The `build/` directory stores intermediate artifacts (assembly and object files). The `target/` directory contains the final output(s). The `debug/` directory holds debugging information when the `debug` option is enabled.

The `<project>.toml` file is the **single source of truth** for all project‑level settings. It is automatically created by `paxsy init` with sensible defaults and can be edited manually. The file name **must** match the name of the project (i.e., the directory name created by `init`). For example, if your project is in `myapp/`, the configuration file must be `myapp.toml`.

---

# Configuration File – `<project>.toml`

The configuration file uses the TOML format and is organised into sections. All fields are optional unless marked as **required**. Below is a complete reference with default values.

## `[project]`

| Field         | Type   | Default          | Description |
|---------------|--------|------------------|-------------|
| `name`        | string | (directory name) | Name of the project – used for the output executable/library name. **Required**. |
| `version`     | string | `"0.1.0"`        | Project version (semantic versioning recommended). |
| `description` | string | `""`             | Short description. |
| `authors`     | array  | `[]`             | List of author names/emails. |

## `[build]`

| Field            | Type    | Default       | Description |
|------------------|---------|---------------|-------------|
| `target`         | string  | `"exe"`       | Output format (see [Target Formats](#target-formats)). |
| `optimization`   | integer or string | `2` | Optimisation level: `0` (none), `1` (basic), `2` (aggressive), `"s"` (size). |
| `debug`          | boolean | `false`       | Enable debug information and symbols. |
| `emit-asm`       | boolean | `false`       | Keep generated `.s` files in `build/`. |
| `recursive`      | boolean | `false`       | Traverse `src/` recursively for `.px` files. |
| `out-dir`        | string  | `"target"`    | Directory for final artifacts (relative to project root). |
| `build-dir`      | string  | `"build"`     | Directory for intermediate files. |
| `debug-dir`      | string  | `"debug"`     | Directory for debug symbols and logs. |

## `[build.compiler]`

| Field            | Type    | Default | Description |
|------------------|---------|---------|-------------|
| `flags`          | array   | `[]`    | Extra flags passed to the compiler (e.g., `"-Wall"`). |
| `linker-flags`   | array   | `[]`    | Extra flags passed to the linker (e.g., `"-lm"`). |

## `[build.assembly]`

| Field | Type   | Default        | Description |
|-------|--------|----------------|-------------|
| `arch`| string | `"aarch64"`    | Target architecture: `aarch64` or `x86_64` (auto‑detected if omitted). |

## `[debug]`

| Field          | Type    | Default | Description |
|----------------|---------|---------|-------------|
| `builtin`      | boolean | `true`  | Use the built‑in debugger; if `false`, use `gdb`/`lldb`. |
| `breakpoints`  | array   | `[]`    | List of function names or line numbers for initial breakpoints. |
| `watchpoints`  | array   | `[]`    | List of variable names to watch. |

## `[test]`

| Field     | Type    | Default | Description |
|-----------|---------|---------|-------------|
| `filter`  | string  | `""`    | Pattern to filter test names (e.g., `"test_*"`). |
| `verbose` | boolean | `false` | Print detailed test output. |

## `[dependencies]`

This section maps package names to version constraints. Example:
```toml
[dependencies]
web = "2.1.0"
crypto = "3.0"           // latest 3.x
```
The `paxsy-lib` tool reads this section to install missing packages automatically during `paxsy build` **only if** the environment variable `PAXSY_AUTO_INSTALL` is set to `1`.

## `[modules]`

This section lists all **modules** (external libraries or local source trees) that are **loaded** for the project. Each entry defines an alias and the corresponding package or file path. The compiler will make the module's symbols available according to the module system, but these modules are **not automatically imported** – each source file must still use the `use` directive to bring them into scope.

**Important:** The `use` directive can only refer to modules that are explicitly declared in `[modules]`. If a module is not listed here, any attempt to import it results in a compilation error.

Example:
```toml
[modules]
mylib = "./lib/mylib"     // local source directory
math = "math"             // standard math library package
```

In source code, imports use these aliases:
```paxsy
use mylib::some_function;
use math::sqrt;
```

## `[profiles]`

Named profiles allow quick switching between build configurations. For example:
```toml
[profiles]
release = { optimization = 2, debug = false, target = "exe" }
debug   = { optimization = 0, debug = true, target = "exe" }
```
When building, the default profile is `release`. Use `--profile <name>` to select another. Profiles can override any field from the `[build]` section **only**; they do not affect `[dependencies]`, `[modules]`, or other sections.

## `[scripts]`

Pre‑ and post‑build hooks (shell commands) for automation:
```toml
[scripts]
pre-build  = "echo 'Starting build...'"
post-build = "cp target/myapp /usr/local/bin/"
pre-clean  = "rm -rf build/ target/"
```

---

# Target Formats

The `target` field in `[build]` (or `--target` override) accepts the following values:

| Value    | Description |
|----------|-------------|
| `exe`    | Executable file for Windows (`.exe` extension). |
| `elf`    | Executable file for Linux (ELF format, no extension). |
| `asm`    | Generate only assembly code (`.s` files) for each source, without linking. |
| `obj`    | Generate relocatable object files (`.o`) for each source. |
| `static` | Static library archive (`.a`). |
| `shared` | Shared library (`.so` on Linux, `.dll` on Windows). |
| `apk`    | Android package (requires `ANDROID_HOME` environment variable). |

---

# Commands

All commands accept `--help` and `--version`; they also honour an optional `path` argument (defaults to the current working directory) and override options from `<project>.toml` when passed explicitly. Global flags `--help`, `--version`, and `--license` are recognised before any command.

## `paxsy init <project>`

**Description**  
Creates a new project directory with the standard layout, a minimal `main.px` file, and a `<project>.toml` with default settings. If Git is installed, it also initialises a Git repository in the new project directory.

**Example**  
```bash
$ paxsy init myapp
Created project 'myapp' with src/, lib/, include/, myapp.toml, and a Git repository.
```

---

## `paxsy build [path] [options]`

**Description**  
Compiles all sources according to the settings in `<project>.toml` (or command‑line overrides) and produces the final artifact in the directory specified by `out-dir` (default: `target/`).

**Common options** (override config):
- `--target <format>` – override output format (see [Target Formats](#target-formats)).
- `--optimize=<level>` – override optimisation level.
- `--debug` – enable debug information (sets `debug = true`).
- `--emit-asm` – keep assembly files.
- `--recursive` – traverse subdirectories in `src/`.
- `--profile <name>` – use a predefined profile from `[profiles]`.
- `--Wextra` – enable extra warnings.
- `--Werror` – treat warnings as errors.
- `--ignore-warnings` – suppress all warnings.
- `--verbose` – print detailed build steps.
- `--debug-info=<phase>` – write logs for the specified compiler phase; `phase` can be `lexical`, `syntax`, `semantic`, `ir`, `optim`, or `all`. Logs are placed in the directory given by `debug-dir` (default: `debug/`).

**Behaviour**  
1. Reads `<project>.toml` from the project root.  
2. Merges command‑line overrides.  
3. If `PAXSY_AUTO_INSTALL=1` is set, resolves and automatically installs missing dependencies from `[dependencies]` (via `paxsy-lib install`).  
4. Reads the `[modules]` section to determine which modules are available.  
5. Scans `src/` for `.px` files. All files are compiled together; they automatically see each other's symbols according to the module system. The `use` directives in source files are resolved against the modules listed in `[modules]`. Any reference to a module not present in that list will cause a compilation error.  
6. Runs lexical analysis, parsing, semantic analysis, IR generation, optimisation, and assembly emission.  
7. Depending on `target`, assembles, links, or packages the result.  
8. Executes `pre-build` and `post-build` scripts (if defined).

**Note:** The built‑in `alloc` and `free` operators are provided by the compiler and do not require any module import or library link. They are always available.

**Example**  
```bash
$ paxsy build                       // uses config defaults
$ paxsy build --profile debug       // switch to debug profile
$ paxsy build --target apk          // override target for this build
$ paxsy build --debug-info=ir       // log IR generation phase
```

---

## `paxsy run [path] [args...]`

**Description**  
Executes the compiled program. The executable is expected at `<out-dir>/<project-name>` (or `.exe` on Windows). Any additional arguments are passed to the program.

**Example**  
```bash
$ paxsy run -- --option value
Hello, World!
```

---

## `paxsy debug [path] [args...]`

**Description**  
Starts the debugger with the compiled program. If the project was not built with debug information (`debug = false`), the command automatically rebuilds it with `debug = true` (using current settings).  
- Without `--builtin`, invokes the system debugger (`gdb` on Linux, `lldb` on macOS).  
- With `--builtin` (or if `builtin = true` in `[debug]`), starts the integrated CLI debugger, which supports the following commands:  
  - `break <function>` or `break <file>:<line>` – set breakpoint.  
  - `run [args...]` – start execution.  
  - `step` – step into function calls.  
  - `next` – step over function calls.  
  - `continue` – resume execution until next breakpoint.  
  - `print <variable>` – display variable value.  
  - `backtrace` – show call stack.  
  - `watch <variable>` – set watchpoint.  
  - `quit` – exit debugger.

**Example**  
```bash
$ paxsy debug --builtin
(paxsy-dbg) break main
(paxsy-dbg) run
```

---

## `paxsy test [path] [options]`

**Description**  
Runs the test suite. Test files are recognised by the `_test.px` suffix **and must be placed inside `src/`** (or in subdirectories if `recursive` is enabled). The compiler compiles all sources (including tests) with debug information and executes a test runner that invokes each function whose name matches the pattern `test_*`.

**Options**  
- `--filter <pattern>` – override `test.filter`.  
- `--verbose` – override `test.verbose`.

**Example**  
```bash
$ paxsy test
Running 5 tests... all passed.
```

---

## `paxsy check [path] [options]`

**Description**  
Performs full syntactic and semantic verification without generating any output files. Useful for fast error checking.

**Options**  
- `--Wextra` – enable extra warnings.  
- `--Werror` – treat warnings as errors.  
- `--ignore-warnings` – suppress warnings.  
- `--debug-info=<phase>` – write logs for the specified compiler phase (same as for `build`).

**Example**  
```bash
$ paxsy check
Checking src/main.px ... PASSED
```

---

## `paxsy clean [path]`

**Description**  
Removes all generated directories specified by `build-dir`, `out-dir`, and `debug-dir` in the configuration (defaults: `build/`, `target/`, `debug/`). If these paths are overridden, the command respects the overrides. Also executes the `pre-clean` script if defined.

**Example**  
```bash
$ paxsy clean
Cleaned build artifacts.
```

---

## `paxsy publish [path] [options]`

**Description**  
Creates a distributable package (e.g., `.tar.gz`, `.deb`, `.rpm`, `.msi`) containing the compiled binary, libraries, headers, and metadata. The package version is taken from `project.version`.

**Options**  
- `--format <type>` – `tar`, `deb`, `rpm`, `msi` (default `tar`).  
- `--version <ver>` – override version.

**Example**  
```bash
$ paxsy publish --format deb
Packaging myapp version 1.0.0 as myapp_1.0.0_amd64.deb
```

---

## Global options

- `paxsy --help` or `-h` – usage summary.  
- `paxsy --version` or `-v` – version and build info.  
- `paxsy --license` – prints the Mozilla Public License v2.0.

---

# Library Management with `paxsy-lib`

Although `paxsy build` can automatically install dependencies (if `PAXSY_AUTO_INSTALL=1`), the standalone `paxsy-lib` utility gives full control over package management.

All commands accept `-h`/`--help` and `-v`/`--version`.

## `paxsy-lib update`
Refreshes the local package index from remote mirrors.

## `paxsy-lib install <package> [--version <ver>] [--force]`
Installs a package system‑wide (or locally, if `PAXSY_LOCAL_LIB` is set). Also updates `<project>.toml` dependencies if run from a project directory.

## `paxsy-lib reinstall <package> [--force]`
Uninstalls and then reinstalls the specified package.

## `paxsy-lib upgrade <package>`
Upgrades a package to the latest version.

## `paxsy-lib uninstall <package>`
Removes an installed package.

## `paxsy-lib list [--installed] [--remote] [--filter <pattern>]`
Lists available or installed packages.

## `paxsy-lib search <term>`
Searches packages by name or description.

## `paxsy-lib info <package>`
Shows detailed package metadata.

---

# Debugging Support

The Paxsy toolchain offers a rich debugging experience:

- **Integrated debugger** – launched with `paxsy debug --builtin` (or when `builtin = true`). Supports breakpoints, watchpoints, step‑over/into, stack traces, and variable inspection. Command list includes `break`, `run`, `step`, `next`, `continue`, `print`, `backtrace`, `watch`, `quit`.
- **External debugger** – if `builtin = false`, `paxsy debug` invokes `gdb` (or `lldb` on macOS) with the executable and debug symbols.
- **Automatic rebuild** – if the binary lacks debug info (`debug = false`), `paxsy debug` rebuilds it with `debug = true` using the current `[build]` settings.
- **Logging** – the compiler’s internal phases can be traced using the `--debug-info=<phase>` option, which writes logs to the directory specified by `debug-dir` (default: `debug/`).

---

# Environment Variables

The following environment variables influence the toolchain; they override both config file and defaults:

- `PAXSY_LIBRARY_DIR` – system library installation directory (default `/usr/local/lib/paxsy`).
- `PAXSY_INCLUDE_DIR` – system include directory (default `/usr/local/include/paxsy`).
- `PAXSY_AUTO_INSTALL` – if set to `1`, `paxsy build` automatically installs missing dependencies from `[dependencies]`.
- `PAXSY_DEBUG_DIR` – override debug directory (default `<project>/debug`).
- `PAXSY_TARGET` – default target format (overridden by `--target`).
- `PAXSY_OPT_LEVEL` – default optimisation level.
- `ANDROID_HOME` – required for APK builds.
- `CC` / `AS` / `AR` – paths to the C compiler, assembler, and archiver (defaults: `gcc`, `as`, `ar`).

---

# Example Workflow

```bash
# Create a new project
$ paxsy init app
$ cd app

# Edit app.toml – add dependencies, set target to "elf", etc.
# Write source code in src/main.px

# Build the project (uses release profile by default)
$ paxsy build

# Run the resulting executable
$ paxsy run

# Build with debug profile and launch debugger
$ paxsy build --profile debug
$ paxsy debug --builtin

# Run the test suite
$ paxsy test

# Build an Android APK (override target)
$ paxsy build --target apk

# Publish a Debian package
$ paxsy publish --format deb

# Clean all generated files
$ paxsy clean
```

---

# Limitations and Future Work

- **Architecture** – only AArch64 is fully supported; x86‑64 is under development.
- **APK** – require external SDKs; integration is experimental.
- **Debugger** – the built‑in debugger supports single‑threaded programs only; multi‑threading planned.
- **Windows** – shared libraries (`.dll`) are not yet implemented.
- **Remote packages** – `paxsy-lib` mirrors are not operational; it currently uses a local cache.
- **Manifest fields** – some `<project>.toml` fields (e.g., `[scripts]`) are placeholders and may be extended in future releases.
