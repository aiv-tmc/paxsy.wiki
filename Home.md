# Paxsy

**Paxsy** is a statically-typed, compiled systems programming language designed for software that must be fast, predictable, and safe — without a garbage collector. It targets native machine code and gives you direct control over memory layout, allocation, and CPU behaviour, while providing modern facilities for error handling, compile-time evaluation, and concurrency.

It is intended for operating system kernels, device drivers, embedded firmware, real-time controllers, game engines, network servers, and any domain where the cost of every allocation and every branch must be understood.

## Key Features

- **Native performance** — compiles to machine code with no hidden runtime, no tracing collector, no interpreter.
- **Determinism** — the same source, compiled with the same options, always produces the same machine code and memory layout.
- **Memory safety without GC** — explicit ownership conventions, zero-pointer checks, and error-as-value types prevent use-after-free, double-free, and zero-pointer dereference.
- **Two concurrency models** — lightweight cooperative `routine`s and parallel native `async` threads, both communicating through typed `chan`nels — no shared mutable state, no data races by construction.
- **First-class compile-time evaluation** — constants, types, functions, and blocks evaluated by the compiler, so array sizes, lookup tables, and configuration values cost nothing at runtime.
- **Errors as values** — no exceptions and no `panic`; every failure is a typed `T!` value propagated with `try` or handled with `catch`.
- **Built-in code quality checks** — the `paxsy lint` command finds dead code, unpaired resources, and style-guide violations before they reach review.

## Documentation

| Document | Contents |
| --- | --- |
| [Language Specification](https://github.com/aiv-tmc/paxsy/wiki/Language-Specification) | The authoritative description of Paxsy: syntax, semantics, data types, memory model, `comptime`, modules, concurrency, and inline assembly. |
| [Standard Library Reference](https://github.com/aiv-tmc/paxsy/wiki/Standard-Library-Reference) | Every `std::` module: console I/O, strings, Unicode, dynamic arrays, math, files, networking, HTTP, JSON, graphics, audio, threads, and more. |
| [Toolchain User Manual](https://github.com/aiv-tmc/paxsy/wiki/Toolchain-User-Manual) | The `paxsy` compiler, the `<project>.toml` configuration file, the build/run/test/debug/lint/publish commands, and the `paxsy-lib` package manager. |
| [Code Style Guide](https://github.com/aiv-tmc/paxsy/wiki/Code-Style-Guide) | The conventions used across the standard library, the compiler, and user projects: formatting, naming, error handling, resource management, and anti-patterns. |

## Quick Start

Create, build, and run a project in four commands:

```
$ paxsy init myapp
$ cd myapp
$ paxsy build
$ paxsy run
```

Check the project for dead code and style violations:

```
$ paxsy lint
No violations found.
```

A minimal Paxsy program:

```
func main(): Void {
    pass;
}
```

A taste of the language — error handling and resource safety are visible in the types:

```
func divide(a: Int32, b: Int32): Int32! {
    if b == 0 {
        return error 1;
    }
    return a / b;
}

func main(): Void! {
    let p: &Int32 = alloc Int32[1];
    if p == 0 {
        return error 1;
    }
    defer free p;   // released on every exit path

    @p = try divide(10, 2);
}
```

## Learn More

- New to Paxsy? Start with the [preface of the Language Specification](https://github.com/aiv-tmc/paxsy/wiki/Language-Specification), which introduces every concept from first principles.
- Writing code? Keep the [Code Style Guide](https://github.com/aiv-tmc/paxsy/wiki/Code-Style-Guide) open — the highest-priority rules are summarised in its postscript, and `paxsy lint` enforces them mechanically.
- Setting up a build? The [Toolchain User Manual](https://github.com/aiv-tmc/paxsy/wiki/Toolchain-User-Manual) describes the project layout, the configuration file, and every command.
- Looking for a function? The [Standard Library Reference](https://github.com/aiv-tmc/paxsy/wiki/Standard-Library-Reference) lists every module, its functions, signatures, error codes, and ownership rules.