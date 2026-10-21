## Preface

The Paxsy standard library provides the essential building blocks from which programs are constructed. It covers console input and output, string and Unicode manipulation, dynamic arrays, low-level memory operations, mathematics, randomness, regular expressions, timekeeping, the filesystem, the operating system interface, networking, data formats, cryptography, database connectivity, logging, desktop graphics, audio, low-level threading and synchronisation, compression, and terminal control. Functionality that is specific to a particular application domain, a particular database engine, or a particular piece of hardware is left to external packages, so that the standard library remains small, portable, and dependable.

Every entity in the library is reachable through the `std::` namespace. A program that wishes to print to the console calls `std::inout::println`, and a program that wishes to read a file calls `std::file::read_file`. The `use` directive may bring a module or a single symbol into the current scope so that the fully qualified name is not required at every call site, but this reference always writes fully qualified names so that each function's origin is unambiguous.

Functions that can fail return a type suffixed with `!`, and the error value is an integer code. The library does not define a single global error enumeration; instead, each module declares constants for the errors that its functions can produce. A caller who wishes to distinguish between errors compares the error code with the relevant constants, and a caller who wishes to propagate the error uses `try`. A caller who wishes to handle the error locally uses `catch`.

Every resource that the library creates has a corresponding function that releases it. A file handle opened with `std::file::open` is closed with `std::file::close`; a graphics buffer created with `std::graphics::create_buffer` is destroyed with `std::graphics::destroy_buffer`; a dynamic array created with `std::array::create` is released with the language's built-in `free`. The idiomatic way to ensure that a resource is released on every exit path, including error paths, is to schedule the release with a `defer` statement placed immediately after the resource is acquired.

Opaque handle types such as those returned by file, socket, and graphics functions are declared with `comptime` as type aliases for pointers to opaque internal types; the internal types are not exported and their contents are not part of the public interface.

All prose, all code, and all code comments in the library and in this reference are written in English. Identifiers use the naming conventions of the language: `snake_case` for functions and variables, `PascalCase` for types, and `SCREAMING_SNAKE_CASE` for compile-time constants.

## Module Overview

The following table lists every module in the standard library, the responsibility that it fulfils, the modules that it depends upon, and its platform availability. A module whose availability is marked **All** is implemented in a platform-independent way. A module whose availability is marked **Native** relies on services provided by the operating system or by a hardware subsystem; its API is consistent across platforms, but the functions may return errors on platforms that lack the underlying capability. A module whose availability is marked **Abstract** defines an interface whose implementation is provided by an external package.

| Module | Responsibility | Dependencies | Platform |
| --- | --- | --- | --- |
| `std::inout` | Console input and output | — | All |
| `std::string` | String manipulation | `std::unicode` (optional) | All |
| `std::unicode` | Unicode and encoding | — | All |
| `std::array` | Dynamic arrays | — | All |
| `std::mem` | Low-level memory operations | — | All |
| `std::math` | Mathematics and vector/matrix types | — | All |
| `std::random` | Pseudorandom number generation | — | All |
| `std::regex` | Regular expressions | `std::string` | All |
| `std::time` | Wall-clock time and sleeping | `std::sys` | All |
| `std::clock` | High-resolution monotonic timers | — | All |
| `std::file` | File operations | `std::path` (optional) | All |
| `std::path` | Path manipulation | — | All |
| `std::dir` | Directory operations | `std::path` | All |
| `std::sys` | System calls | — | All |
| `std::env` | Environment and arguments | — | All |
| `std::process` | Child processes | `std::sys` | Native |
| `std::net` | Low-level networking | — | Native |
| `std::http` | HTTP client and server | `std::net`, `std::url`, `std::string` | Native |
| `std::url` | URL parsing and encoding | `std::string` | All |
| `std::json` | JSON parsing and serialisation | `std::string`, `std::array` | All |
| `std::serialize` | Binary serialisation | `std::mem` | All |
| `std::hash` | Non-cryptographic hashing | — | All |
| `std::crypto` | Cryptographic primitives | — | All |
| `std::db` | Database connectivity | — | Abstract |
| `std::log` | Application logging | `std::inout` (optional) | All |
| `std::window` | Desktop windows | — | Native |
| `std::input` | Keyboard and mouse input | `std::window` | Native |
| `std::graphics` | 2D and 3D rendering | `std::window`, `std::image` | Native |
| `std::image` | Image loading and manipulation | — | Native |
| `std::audio` | Audio playback | — | Native |
| `std::thread` | Low-level native threads | `std::sync` | Native |
| `std::sync` | Synchronisation primitives | — | Native |
| `std::compression` | Data compression | — | All |
| `std::terminal` | Terminal control | `std::inout` | Native |

A module whose availability is marked **Native** may return an error when its functions are invoked on a platform that does not provide the underlying service. For example, a program that attempts to create a desktop window on a system without a graphical display receives an error from `std::window::create`. The error code identifies the reason for the failure, and the caller is expected to handle it in whatever way is appropriate for the program.

## Console Input and Output

The `std::inout` module provides access to the program's standard input, standard output, and standard error streams. These streams are the program's default channels for text-based interaction with the user and with the surrounding environment. The module is platform-independent: the same functions operate on every supported platform, and the underlying implementation is responsible for translating the operations into whatever the platform requires.

The functions in this module are the standard way to display information to the user and to read information from the user. They are buffered, so a program that calls them repeatedly does not incur the overhead of a system call for each invocation.

### Functions

#### `std::inout::print`

Signature: `std::inout::print(message: Char[]) -> Void!`

Writes the string `message` to standard output without a trailing newline. The characters of the string are emitted in order until the null terminator is reached. The function returns a `Void` value on success and an error on failure.

Parameters: `message` is the string to write. It must be a null-terminated `Char[]`.

Returns: a `Void` value on success.

Errors: `std::inout::ERR_WRITE` is returned if the underlying write operation fails, which can happen if the output stream is closed or if an I/O error occurs.

Example: the following function writes a greeting to standard output:

```
func greet(name: Char[]): Void! {
    try std::inout::print("Hello, ");
    try std::inout::print(name);
    try std::inout::print("!");
}
```

Ownership: the caller retains ownership of the string `message`. The function does not modify it.

#### `std::inout::println`

Signature: `std::inout::println(message: Char[]) -> Void!`

Writes the string `message` to standard output followed by a single newline character. The behaviour is otherwise identical to `std::inout::print`.

Parameters: `message` is the string to write.

Returns: a `Void` value on success.

Errors: `std::inout::ERR_WRITE` is returned if the write operation fails.

Example: the following function prints a formatted message:

```
func report(count: Int32): Void! {
    try std::inout::println("Found {count} items.");
}
```

#### `std::inout::readln`

Signature: `std::inout::readln() -> Char[]!`

Reads a line from standard input and returns it as a null-terminated `Char[]`. The returned string does not include the newline character that terminated the line. If the end of the input is reached before any characters are read, an error is returned.

Parameters: none.

Returns: a newly allocated `Char[]` containing the line that was read. The caller owns the returned string and is responsible for releasing it.

Errors: `std::inout::ERR_EOF` is returned if the end of the input is reached before any characters are read. `std::inout::ERR_READ` is returned if the underlying read operation fails.

Example: the following function reads a name from the user and greets the user:

```
func interactive_greeting(): Void! {
    try std::inout::print("Enter your name: ");
    let name = try std::inout::readln();
    defer free name;
    try std::inout::println("Hello, {name}!");
}
```

Ownership: the caller owns the returned string and must release it with `free` when it is no longer needed.

#### `std::inout::read`

Signature: `std::inout::read() -> Char[]!`

Reads all available input from standard input until the end of the stream and returns it as a null-terminated `Char[]`. This function is useful for reading piped input or for reading a file that has been redirected to standard input.

Parameters: none.

Returns: a newly allocated `Char[]` containing all available input.

Errors: `std::inout::ERR_READ` is returned if the underlying read operation fails.

Example: the following function reads all input and prints its length:

```
func count_input(): Void! {
    let data = try std::inout::read();
    defer free data;
    let n = std::string::length(data);
    try std::inout::println("Read {n} characters.");
}
```

Ownership: the caller owns the returned string and must release it with `free` when it is no longer needed.

## String Manipulation

The `std::string` module provides functions for working with null-terminated strings of `Char` values. The functions in this module treat strings as sequences of code units and do not assume any particular character encoding for the operations that do not require one. Functions that perform case conversion and Unicode-aware processing coordinate with the `std::unicode` module.

Unless a function is explicitly described as modifying its argument, the functions in this module are pure: they read their arguments and return a new value without modifying the original. Functions that allocate a new string return a `Char[]!`; the caller owns the returned string and must release it.

### Functions

#### `std::string::length`

Signature: `std::string::length(s: Char[]) -> Int32`

Returns the number of code units in the string `s`, excluding the null terminator. For a string of UTF-8 code units, this is the number of bytes, which is not necessarily the number of characters.

Parameters: `s` is the string whose length is to be measured.

Returns: the number of code units before the null terminator.

Example: the following function checks whether a string is empty:

```
func is_empty(s: Char[]): Bool {
    return std::string::length(s) == 0;
}
```

#### `std::string::compare`

Signature: `std::string::compare(a: Char[], b: Char[]) -> Int32`

Compares two strings lexicographically. The comparison is performed code unit by code unit. The function returns a negative value if `a` is less than `b`, zero if the two strings are equal, and a positive value if `a` is greater than `b`.

Parameters: `a` and `b` are the strings to compare.

Returns: a negative, zero, or positive integer according to the ordering.

Example: the following function sorts two strings by placing the smaller first:

```
func order(a: Char[], b: Char[]): Void {
    if std::string::compare(a, b) > 0 {
        // a comes after b
    }
}
```

#### `std::string::search`

Signature: `std::string::search(haystack: Char[], needle: Char[]) -> Int32!`

Returns the index of the first occurrence of `needle` within `haystack`, or `-1` if `needle` does not appear. The search is performed over code units and may split a multi-byte character if the needle is not aligned to a character boundary.

Parameters: `haystack` is the string to search within; `needle` is the string to search for.

Returns: the zero-based index of the first occurrence, or `-1` if the needle is not found.

Errors: `std::string::ERR_INVALID_UTF8` is returned if either string contains an invalid UTF-8 sequence.

Example: the following function reports whether a substring is present:

```
func contains(text: Char[], word: Char[]): Bool! {
    let idx = try std::string::search(text, word);
    return idx >= 0;
}
```

#### `std::string::substring`

Signature: `std::string::substring(s: Char[], start: Int32, end: Int32) -> Char[]!`

Returns a new string containing the code units of `s` from index `start` (inclusive) to index `end` (exclusive). The indices are zero-based and must satisfy `0 <= start <= end <= length(s)`.

Parameters: `s` is the source string; `start` is the starting index; `end` is the ending index.

Returns: a newly allocated `Char[]` containing the requested substring.

Errors: `std::string::ERR_OUT_OF_RANGE` is returned if the indices are invalid.

Example: the following function extracts the first three characters of a string:

```
func prefix3(s: Char[]): Char[]! {
    return try std::string::substring(s, 0, 3);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::string::split`

Signature: `std::string::split(s: Char[], delimiter: Char) -> Char[][]`

Splits `s` into an array of substrings separated by `delimiter`. The delimiter itself is not included in the returned substrings. If `s` is empty, an empty array is returned. If `s` contains no delimiter, an array containing a single copy of `s` is returned.

Parameters: `s` is the string to split; `delimiter` is the character that separates the parts.

Returns: an array of substrings. The caller owns the array and each of its elements.

Example: the following function splits a comma-separated list and prints each element:

```
func print_parts(line: Char[]): Void! {
    let parts = std::string::split(line, ',');
    for 0..std::array::length(Char[], parts) - 1 |i| {
        try std::inout::println(parts[i]);
    }
}
```

#### `std::string::trim`

Signature: `std::string::trim(s: Char[]) -> Char[]`

Returns a new string that is a copy of `s` with leading and trailing whitespace removed. Whitespace is defined as the space character, the tab character, the newline character, and the carriage return character.

Parameters: `s` is the string to trim.

Returns: a newly allocated string containing the trimmed contents.

Example: the following function trims a line of input before processing it:

```
func process_line(line: Char[]): Void! {
    let clean = std::string::trim(line);
    defer free clean;
    try std::inout::println("Processing: {clean}");
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::string::replace`

Signature: `std::string::replace(s: Char[], old: Char[], new: Char[]) -> Char[]!`

Returns a new string in which every non-overlapping occurrence of `old` in `s` has been replaced by `new`. If `old` is empty, the original string is returned unchanged.

Parameters: `s` is the source string; `old` is the substring to find; `new` is the replacement.

Returns: a newly allocated string containing the result.

Errors: `std::string::ERR_INVALID_ARGUMENT` is returned if any argument is invalid.

Example: the following function replaces tabs with spaces:

```
func detab(line: Char[]): Char[]! {
    return try std::string::replace(line, "\t", "    ");
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::string::starts_with`

Signature: `std::string::starts_with(s: Char[], prefix: Char[]) -> Bool`

Returns `true` if the string `s` begins with the string `prefix`. An empty prefix is considered to match any string.

Parameters: `s` is the string to test; `prefix` is the prefix to test for.

Returns: `true` if `s` starts with `prefix`, `false` otherwise.

Example: the following function checks whether a path is absolute on a Unix-like system:

```
func is_absolute(path: Char[]): Bool {
    return std::string::starts_with(path, "/");
}
```

#### `std::string::ends_with`

Signature: `std::string::ends_with(s: Char[], suffix: Char[]) -> Bool`

Returns `true` if the string `s` ends with the string `suffix`. An empty suffix is considered to match any string.

Parameters: `s` is the string to test; `suffix` is the suffix to test for.

Returns: `true` if `s` ends with `suffix`, `false` otherwise.

Example: the following function checks whether a file name has a particular extension:

```
func has_extension(name: Char[], ext: Char[]): Bool {
    return std::string::ends_with(name, ext);
}
```

#### `std::string::to_upper`

Signature: `std::string::to_upper(s: Char[]) -> Char[]!`

Returns a new string in which every character of `s` has been converted to its uppercase form according to the Unicode case-mapping rules. The conversion is performed by the `std::unicode` module and may change the number of code units if the string contains characters whose uppercase mapping has a different length.

Parameters: `s` is the string to convert.

Returns: a newly allocated string containing the uppercase form.

Errors: `std::string::ERR_INVALID_UTF8` is returned if the input is not valid UTF-8.

Example: the following function shouts a message:

```
func shout(message: Char[]): Char[]! {
    return try std::string::to_upper(message);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::string::to_lower`

Signature: `std::string::to_lower(s: Char[]) -> Char[]!`

Returns a new string in which every character of `s` has been converted to its lowercase form according to the Unicode case-mapping rules.

Parameters: `s` is the string to convert.

Returns: a newly allocated string containing the lowercase form.

Errors: `std::string::ERR_INVALID_UTF8` is returned if the input is not valid UTF-8.

Example: the following function normalises a command name to lowercase:

```
func normalise_command(cmd: Char[]): Char[]! {
    return try std::string::to_lower(cmd);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::string::parse_int`

Signature: `std::string::parse_int(s: Char[]) -> Int64!`

Parses a signed integer from the decimal string `s`. The string may contain an optional leading `+` or `-` sign followed by one or more decimal digits. Leading and trailing whitespace are not permitted.

Parameters: `s` is the string to parse.

Returns: the parsed integer value as an `Int64`.

Errors: `std::string::ERR_INVALID_INT` is returned if the string is not a valid decimal integer or if the value does not fit in an `Int64`.

Example: the following function reads a number from the user:

```
func read_number(): Int64! {
    let line = try std::inout::readln();
    defer free line;
    return try std::string::parse_int(line);
}
```

#### `std::string::parse_uint`

Signature: `std::string::parse_uint(s: Char[]) -> UInt64!`

Parses an unsigned integer from the decimal string `s`. The string may contain an optional leading `+` sign followed by one or more decimal digits. Negative values are not permitted.

Parameters: `s` is the string to parse.

Returns: the parsed integer value as a `UInt64`.

Errors: `std::string::ERR_INVALID_INT` is returned if the string is not a valid unsigned decimal integer or if the value does not fit in a `UInt64`.

Example: the following function parses a port number:

```
func read_port(s: Char[]): UInt64! {
    return try std::string::parse_uint(s);
}
```

#### `std::string::parse_real`

Signature: `std::string::parse_real(s: Char[]) -> Real64!`

Parses a floating-point number from the string `s`. The string may contain an optional sign, a decimal point, and an exponent introduced by `e` or `E`.

Parameters: `s` is the string to parse.

Returns: the parsed value as a `Real64`.

Errors: `std::string::ERR_INVALID_REAL` is returned if the string is not a valid floating-point number.

Example: the following function parses a scientific measurement:

```
func read_measurement(s: Char[]): Real64! {
    return try std::string::parse_real(s);
}
```

#### `std::string::format_int`

Signature: `std::string::format_int(value: Int64) -> Char[]!`

Returns a new string containing the decimal representation of `value`. Negative values are prefixed with `-`.

Parameters: `value` is the integer to format.

Returns: a newly allocated string containing the decimal representation.

Errors: `std::string::ERR_ALLOC` is returned if the allocation of the result fails.

Example: the following function prints a counter value:

```
func print_counter(n: Int64): Void! {
    let s = try std::string::format_int(n);
    defer free s;
    try std::inout::println("Counter: {s}");
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::string::format_real`

Signature: `std::string::format_real(value: Real64) -> Char[]!`

Returns a new string containing a decimal representation of `value`. The representation uses the shortest form that preserves the value, which may include an exponent.

Parameters: `value` is the floating-point number to format.

Returns: a newly allocated string containing the representation.

Errors: `std::string::ERR_ALLOC` is returned if the allocation of the result fails.

Example: the following function prints a measurement:

```
func print_measurement(v: Real64): Void! {
    let s = try std::string::format_real(v);
    defer free s;
    try std::inout::println("Measured: {s}");
}
```

Ownership: the caller owns the returned string and must release it with `free`.

## Unicode Processing

The `std::unicode` module provides functions for converting between Unicode encodings, for normalising strings, for classifying characters, and for mapping characters between cases. The functions in this module treat strings as sequences of code units and return errors when the input is not valid in the expected encoding.

### Types

```
comptime CodePoint = UInt32;
```

The `CodePoint` type is an alias for `UInt32`. It represents a Unicode code point, which is a value in the range 0 through 0x10FFFF, excluding the surrogate range 0xD800 through 0xDFFF.

### Constants

The module defines constants that identify the categories to which a code point belongs. The constants are bit masks that may be combined.

| Constant | Value | Meaning |
| --- | --- | --- |
| `CLASS_LETTER` | 0x01 | Letter |
| `CLASS_DIGIT` | 0x02 | Decimal digit |
| `CLASS_SPACE` | 0x04 | Whitespace |
| `CLASS_PUNCT` | 0x08 | Punctuation |
| `CLASS_SYMBOL` | 0x10 | Symbol |
| `CLASS_CONTROL` | 0x20 | Control character |

### Functions

#### `std::unicode::utf8_to_utf16`

Signature: `std::unicode::utf8_to_utf16(src: Char[]) -> UTF16[]!`

Converts a UTF-8 encoded string to an array of UTF-16 code units.

Parameters: `src` is the UTF-8 string to convert.

Returns: a newly allocated array of UTF-16 code units.

Errors: `std::unicode::ERR_INVALID_UTF8` is returned if the input is not valid UTF-8.

Example: the following function converts a string to UTF-16 for interoperability with a UTF-16 API:

```
func to_utf16(s: Char[]): UTF16[]! {
    return try std::unicode::utf8_to_utf16(s);
}
```

Ownership: the caller owns the returned array and must release it with `free`.

#### `std::unicode::utf8_to_utf32`

Signature: `std::unicode::utf8_to_utf32(src: Char[]) -> UTF32[]!`

Converts a UTF-8 encoded string to an array of UTF-32 code units.

Parameters: `src` is the UTF-8 string to convert.

Returns: a newly allocated array of UTF-32 code units.

Errors: `std::unicode::ERR_INVALID_UTF8` is returned if the input is not valid UTF-8.

Example: the following function converts a string for processing that requires code point access:

```
func to_utf32(s: Char[]): UTF32[]! {
    return try std::unicode::utf8_to_utf32(s);
}
```

Ownership: the caller owns the returned array and must release it with `free`.

#### `std::unicode::utf16_to_utf8`

Signature: `std::unicode::utf16_to_utf8(src: UTF16[]) -> Char[]!`

Converts an array of UTF-16 code units to a UTF-8 string.

Parameters: `src` is the UTF-16 array to convert.

Returns: a newly allocated UTF-8 string.

Errors: `std::unicode::ERR_INVALID_UTF16` is returned if the input is not valid UTF-16.

Example: the following function converts a UTF-16 string to UTF-8 for display:

```
func from_utf16(s: UTF16[]): Char[]! {
    return try std::unicode::utf16_to_utf8(s);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::unicode::utf32_to_utf8`

Signature: `std::unicode::utf32_to_utf8(src: UTF32[]) -> Char[]!`

Converts an array of UTF-32 code units to a UTF-8 string.

Parameters: `src` is the UTF-32 array to convert.

Returns: a newly allocated UTF-8 string.

Errors: `std::unicode::ERR_INVALID_UTF32` is returned if the input contains invalid code points.

Example: the following function converts a UTF-32 string back to UTF-8:

```
func from_utf32(s: UTF32[]): Char[]! {
    return try std::unicode::utf32_to_utf8(s);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::unicode::normalize_nfc`

Signature: `std::unicode::normalize_nfc(src: Char[]) -> Char[]!`

Normalises a UTF-8 string to Unicode Normalization Form C, in which characters are composed where possible.

Parameters: `src` is the string to normalise.

Returns: a newly allocated string in NFC form.

Errors: `std::unicode::ERR_INVALID_UTF8` is returned if the input is not valid UTF-8.

Example: the following function normalises a user-supplied string for comparison:

```
func canonical(s: Char[]): Char[]! {
    return try std::unicode::normalize_nfc(s);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::unicode::normalize_nfd`

Signature: `std::unicode::normalize_nfd(src: Char[]) -> Char[]!`

Normalises a UTF-8 string to Unicode Normalization Form D, in which characters are decomposed.

Parameters: `src` is the string to normalise.

Returns: a newly allocated string in NFD form.

Errors: `std::unicode::ERR_INVALID_UTF8` is returned if the input is not valid UTF-8.

Example: the following function decomposes a string for comparison that ignores diacritics:

```
func decomposed(s: Char[]): Char[]! {
    return try std::unicode::normalize_nfd(s);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::unicode::char_class`

Signature: `std::unicode::char_class(cp: CodePoint) -> UInt8!`

Returns a bit mask describing the categories to which the code point belongs. The bits are the constants described in the constants table above.

Parameters: `cp` is the code point to classify.

Returns: a bit mask of the categories to which the code point belongs.

Errors: `std::unicode::ERR_INVALID_CODE_POINT` is returned if the code point is outside the valid range or is a surrogate.

Example: the following function checks whether a code point is a letter:

```
func is_letter(cp: std::unicode::CodePoint): Bool! {
    let cls = try std::unicode::char_class(cp);
    return (cls & std::unicode::CLASS_LETTER) != 0;
}
```

#### `std::unicode::to_upper_cp`

Signature: `std::unicode::to_upper_cp(cp: CodePoint) -> CodePoint!`

Returns the uppercase mapping of the code point. If the code point has no uppercase mapping, the same code point is returned.

Parameters: `cp` is the code point to map.

Returns: the uppercase mapping.

Errors: `std::unicode::ERR_INVALID_CODE_POINT` is returned if the input is invalid.

Example: the following function uppercases a single code point:

```
func upper_cp(cp: std::unicode::CodePoint): std::unicode::CodePoint! {
    return try std::unicode::to_upper_cp(cp);
}
```

#### `std::unicode::to_lower_cp`

Signature: `std::unicode::to_lower_cp(cp: CodePoint) -> CodePoint!`

Returns the lowercase mapping of the code point. If the code point has no lowercase mapping, the same code point is returned.

Parameters: `cp` is the code point to map.

Returns: the lowercase mapping.

Errors: `std::unicode::ERR_INVALID_CODE_POINT` is returned if the input is invalid.

Example: the following function lowercases a single code point:

```
func lower_cp(cp: std::unicode::CodePoint): std::unicode::CodePoint! {
    return try std::unicode::to_lower_cp(cp);
}
```

## Dynamic Arrays

The `std::array` module provides functions for creating and manipulating dynamic arrays. A dynamic array is a contiguous sequence of values of a single element type, stored on the heap, whose size can change during the lifetime of the array. The metadata that describes the array, including its current length and its capacity, is stored by the allocator and is not visible to the program.

All functions that may reallocate the array return a possibly new pointer. After a call to such a function, the previous pointer must not be used. The idiomatic pattern is to assign the result of the function back to the same variable.

Every function in this module takes the element type as its first argument. The argument is a compile-time constant — a type name such as `Int32` — and the compiler substitutes it into the function body before generating code. Because the argument is known at compile time, the substitution has no runtime cost, and the resulting function is specialised to the element type that was supplied at the call site.

### Functions

#### `std::array::create`

Signature: `std::array::create(comptime T, size: Int32) -> &T!`

Allocates a heap array capable of holding `size` elements of type `T`. The elements are uninitialised.

Parameters: `T` is the element type, passed as a compile-time argument; `size` is the initial number of elements.

Returns: a pointer to the first element of the array.

Errors: `std::array::ERR_ALLOC` is returned if the allocation fails.

Example: the following function creates an array of ten integers:

```
func make_array(): &Int32! {
    return try std::array::create(Int32, 10);
}
```

Ownership: the caller owns the array and must release it with `free` when it is no longer needed.

#### `std::array::length`

Signature: `std::array::length(comptime T, arr: &T) -> Int32!`

Returns the number of elements currently stored in the array.

Parameters: `T` is the element type, passed as a compile-time argument; `arr` is the array whose length is to be measured.

Returns: the number of elements.

Errors: `std::array::ERR_INVALID_ARRAY` is returned if the pointer is not a valid dynamic array.

Example: the following function prints the length of an array:

```
func print_length(arr: &Int32): Void! {
    let n = try std::array::length(Int32, arr);
    try std::inout::println("Length: {n}");
}
```

#### `std::array::append`

Signature: `std::array::append(comptime T, arr: &T, value: T) -> &T!`

Appends `value` to the end of the array, reallocating if necessary.

Parameters: `T` is the element type, passed as a compile-time argument; `arr` is the array to append to; `value` is the value to append.

Returns: a pointer to the array, which may or may not be the same as `arr`.

Errors: `std::array::ERR_ALLOC` is returned if the reallocation fails.

Example: the following function builds an array of the first ten squares:

```
func make_squares(): &Int32! {
    let arr = try std::array::create(Int32, 0);
    for 1..10 |i| {
        arr = try std::array::append(Int32, arr, i * i);
    }
    return arr;
}
```

Ownership: the returned pointer replaces the previous pointer. The caller must use the returned pointer and must release the array with `free` when done.

#### `std::array::resize`

Signature: `std::array::resize(comptime T, arr: &T, new_size: Int32) -> &T!`

Changes the length of the array to `new_size`. If the array grows, the new elements are uninitialised. If the array shrinks, the removed elements are discarded.

Parameters: `T` is the element type, passed as a compile-time argument; `arr` is the array to resize; `new_size` is the new length.

Returns: a pointer to the array, which may or may not be the same as `arr`.

Errors: `std::array::ERR_ALLOC` is returned if the reallocation fails.

Example: the following function ensures that an array has at least twenty elements:

```
func grow(arr: &Int32): &Int32! {
    return try std::array::resize(Int32, arr, 20);
}
```

Ownership: the returned pointer replaces the previous pointer.

#### `std::array::reserve`

Signature: `std::array::reserve(comptime T, arr: &T, capacity: Int32) -> &T!`

Ensures that the array has a capacity of at least `capacity` elements. The length is unchanged. This function is useful when the program knows in advance how many elements the array will eventually hold, because it avoids repeated reallocations as the array grows.

Parameters: `T` is the element type, passed as a compile-time argument; `arr` is the array to reserve space in; `capacity` is the requested capacity.

Returns: a pointer to the array, which may or may not be the same as `arr`.

Errors: `std::array::ERR_ALLOC` is returned if the reallocation fails.

Example: the following function reserves space before appending many elements:

```
func build(): &Int32! {
    let arr = try std::array::create(Int32, 0);
    arr = try std::array::reserve(Int32, arr, 100);
    for 1..100 |i| {
        arr = try std::array::append(Int32, arr, i);
    }
    return arr;
}
```

Ownership: the returned pointer replaces the previous pointer.

#### `std::array::insert`

Signature: `std::array::insert(comptime T, arr: &T, index: Int32, value: T) -> &T!`

Inserts `value` at position `index`, shifting the elements at positions `index` and beyond one place to the right. The index must be between 0 and the current length, inclusive.

Parameters: `T` is the element type, passed as a compile-time argument; `arr` is the array to insert into; `index` is the position at which to insert; `value` is the value to insert.

Returns: a pointer to the array, which may or may not be the same as `arr`.

Errors: `std::array::ERR_INDEX_OUT_OF_RANGE` is returned if `index` is invalid. `std::array::ERR_ALLOC` is returned if the reallocation fails.

Example: the following function inserts a value at the beginning of an array:

```
func prepend(arr: &Int32, value: Int32): &Int32! {
    return try std::array::insert(Int32, arr, 0, value);
}
```

Ownership: the returned pointer replaces the previous pointer.

#### `std::array::remove`

Signature: `std::array::remove(comptime T, arr: &T, index: Int32) -> &T!`

Removes the element at position `index`, shifting the elements that follow it one place to the left.

Parameters: `T` is the element type, passed as a compile-time argument; `arr` is the array to remove from; `index` is the position of the element to remove.

Returns: a pointer to the array, which may or may not be the same as `arr`.

Errors: `std::array::ERR_INDEX_OUT_OF_RANGE` is returned if `index` is invalid.

Example: the following function removes the second element of an array:

```
func remove_second(arr: &Int32): &Int32! {
    return try std::array::remove(Int32, arr, 1);
}
```

Ownership: the returned pointer replaces the previous pointer.

#### `std::array::slice`

Signature: `std::array::slice(comptime T, arr: &T, start: Int32, end: Int32) -> &T!`

Returns a new dynamic array that contains copies of the elements of `arr` from position `start` (inclusive) to position `end` (exclusive).

Parameters: `T` is the element type, passed as a compile-time argument; `arr` is the source array; `start` is the starting index; `end` is the ending index.

Returns: a newly allocated dynamic array containing the requested elements.

Errors: `std::array::ERR_INDEX_OUT_OF_RANGE` is returned if the indices are invalid. `std::array::ERR_ALLOC` is returned if the allocation fails.

Example: the following function extracts the middle portion of an array:

```
func middle(arr: &Int32): &Int32! {
    let n = try std::array::length(Int32, arr);
    return try std::array::slice(Int32, arr, 1, n - 1);
}
```

Ownership: the caller owns the returned array and must release it with `free`. The original array is unchanged.

#### `std::array::clear`

Signature: `std::array::clear(comptime T, arr: &T) -> &T!`

Removes all elements from the array, setting its length to zero. The capacity is not reduced, so subsequent appends do not need to reallocate.

Parameters: `T` is the element type, passed as a compile-time argument; `arr` is the array to clear.

Returns: a pointer to the array, which is the same as `arr`.

Errors: `std::array::ERR_INVALID_ARRAY` is returned if the pointer is not a valid dynamic array.

Example: the following function empties an array before reusing it:

```
func reset(arr: &Int32): Void! {
    arr = try std::array::clear(Int32, arr);
}
```

Ownership: the array remains owned by the caller. The elements are discarded, but the memory is retained until the array is released with `free`.

## Low-Level Memory Operations

The `std::mem` module provides functions for copying, moving, setting, and comparing blocks of memory. These operations are typically used when the type of the data is not known at compile time or when the data must be interpreted as a sequence of bytes. The functions in this module complement the built-in `alloc` and `free` operators, which manage the allocation and release of memory but do not provide ways to manipulate its contents.

### Functions

#### `std::mem::copy`

Signature: `std::mem::copy(dest: &Char, src: &Char, count: Int32) -> Void!`

Copies `count` bytes from the location pointed to by `src` to the location pointed to by `dest`. The two regions must not overlap; if they may overlap, use `std::mem::move` instead.

Parameters: `dest` is the destination pointer; `src` is the source pointer; `count` is the number of bytes to copy.

Returns: a `Void` value on success.

Errors: `std::mem::ERR_INVALID_POINTER` is returned if either pointer is zero.

Example: the following function copies the contents of one buffer into another:

```
func copy_buffer(dst: &Char, src: &Char, n: Int32): Void! {
    return try std::mem::copy(dst, src, n);
}
```

#### `std::mem::move`

Signature: `std::mem::move(dest: &Char, src: &Char, count: Int32) -> Void!`

Copies `count` bytes from `src` to `dest`, handling the case in which the two regions overlap. If the regions overlap, the copy is performed in such a way that the original data is preserved.

Parameters: `dest` is the destination pointer; `src` is the source pointer; `count` is the number of bytes to copy.

Returns: a `Void` value on success.

Errors: `std::mem::ERR_INVALID_POINTER` is returned if either pointer is zero.

Example: the following function shifts a buffer one byte to the right:

```
func shift_right(buf: &Char, n: Int32): Void! {
    return try std::mem::move(buf + 1, buf, n);
}
```

#### `std::mem::set`

Signature: `std::mem::set(ptr: &Char, value: Char, count: Int32) -> Void!`

Fills `count` bytes starting at `ptr` with the byte value `value`.

Parameters: `ptr` is the starting pointer; `value` is the byte value to write; `count` is the number of bytes to write.

Returns: a `Void` value on success.

Errors: `std::mem::ERR_INVALID_POINTER` is returned if `ptr` is zero.

Example: the following function zeroes a buffer:

```
func zero_buffer(buf: &Char, n: Int32): Void! {
    return try std::mem::set(buf, 0, n);
}
```

#### `std::mem::compare`

Signature: `std::mem::compare(a: &Char, b: &Char, count: Int32) -> Int32!`

Compares `count` bytes starting at `a` with `count` bytes starting at `b`. Returns a negative value if the first differing byte of `a` is less than the corresponding byte of `b`, a positive value if it is greater, and zero if all bytes are equal.

Parameters: `a` and `b` are the pointers to the memory blocks; `count` is the number of bytes to compare.

Returns: a negative, zero, or positive integer according to the ordering.

Errors: `std::mem::ERR_INVALID_POINTER` is returned if either pointer is zero.

Example: the following function checks whether two buffers are identical:

```
func buffers_equal(a: &Char, b: &Char, n: Int32): Bool! {
    return try std::mem::compare(a, b, n) == 0;
}
```

## Mathematics

The `std::math` module provides mathematical constants, scalar functions, and types for vectors, matrices, and quaternions. The types are used primarily in graphics and simulation, and the scalar functions are used throughout numerical code.

### Constants

| Constant | Value |
| --- | --- |
| `PI` | 3.14159265358979323846 |
| `E` | 2.71828182845904523536 |

### Types

The module defines the following types. Each type is a struct that groups the fields that constitute the value.

```
comptime Vec2 = Struct {
    x: Real64,
    y: Real64,
};

comptime Vec3 = Struct {
    x: Real64,
    y: Real64,
    z: Real64,
};

comptime Vec4 = Struct {
    x: Real64,
    y: Real64,
    z: Real64,
    w: Real64,
};

comptime Mat3 = Struct {
    m0: Vec3,
    m1: Vec3,
    m2: Vec3,
};

comptime Mat4 = Struct {
    m0: Vec4,
    m1: Vec4,
    m2: Vec4,
    m3: Vec4,
};

comptime Quat = Struct {
    x: Real64,
    y: Real64,
    z: Real64,
    w: Real64,
};
```

### Scalar Functions

The module provides the following scalar functions. Each function returns a `Real64` unless otherwise noted. Functions that can fail return a `Real64!`.

- `std::math::abs(x: Real64) -> Real64` returns the absolute value of `x`.
- `std::math::fabs(x: Real64) -> Real64` returns the absolute value of `x`, equivalent to `abs`.
- `std::math::min(a: Real64, b: Real64) -> Real64` returns the smaller of `a` and `b`.
- `std::math::max(a: Real64, b: Real64) -> Real64` returns the larger of `a` and `b`.
- `std::math::sqrt(x: Real64) -> Real64!` returns the square root of `x`, or an error if `x` is negative.
- `std::math::pow(base: Real64, exp: Real64) -> Real64!` returns `base` raised to the power `exp`.
- `std::math::sin(x: Real64) -> Real64` returns the sine of `x` radians.
- `std::math::cos(x: Real64) -> Real64` returns the cosine of `x` radians.
- `std::math::tan(x: Real64) -> Real64` returns the tangent of `x` radians.
- `std::math::asin(x: Real64) -> Real64!` returns the arc sine of `x`, or an error if `x` is outside the range [-1, 1].
- `std::math::acos(x: Real64) -> Real64!` returns the arc cosine of `x`, or an error if `x` is outside the range [-1, 1].
- `std::math::atan(x: Real64) -> Real64` returns the arc tangent of `x`.
- `std::math::atan2(y: Real64, x: Real64) -> Real64` returns the arc tangent of `y / x`, using the signs of the arguments to determine the quadrant.
- `std::math::floor(x: Real64) -> Real64` returns the largest integer not greater than `x`.
- `std::math::ceil(x: Real64) -> Real64` returns the smallest integer not less than `x`.
- `std::math::round(x: Real64) -> Real64` returns the nearest integer to `x`, rounding halves away from zero.
- `std::math::log(x: Real64) -> Real64!` returns the natural logarithm of `x`, or an error if `x` is not positive.
- `std::math::log10(x: Real64) -> Real64!` returns the base-10 logarithm of `x`, or an error if `x` is not positive.
- `std::math::exp(x: Real64) -> Real64` returns `e` raised to the power `x`.

Example: the following function computes the distance between two points using the scalar functions:

```
func distance_2d(ax: Real64, ay: Real64, bx: Real64, by: Real64): Real64! {
    let dx = ax - bx;
    let dy = ay - by;
    return try std::math::sqrt(dx * dx + dy * dy);
}
```

### Vector Constructors

- `std::math::vec2(x: Real64, y: Real64) -> Vec2` constructs a `Vec2`.
- `std::math::vec3(x: Real64, y: Real64, z: Real64) -> Vec3` constructs a `Vec3`.
- `std::math::vec4(x: Real64, y: Real64, z: Real64, w: Real64) -> Vec4` constructs a `Vec4`.

### Vector Operations

- `std::math::dot(a: Vec3, b: Vec3) -> Real64` returns the dot product of two vectors. Also available for `Vec2` and `Vec4`.
- `std::math::cross(a: Vec3, b: Vec3) -> Vec3` returns the cross product of two three-dimensional vectors.
- `std::math::normalize(v: Vec3) -> Vec3` returns a vector with the same direction as `v` and unit length. If `v` has zero length, the result is a zero vector. Also available for `Vec2` and `Vec4`.
- `std::math::length(v: Vec3) -> Real64` returns the Euclidean length of `v`.
- `std::math::distance(a: Vec3, b: Vec3) -> Real64` returns the distance between two points.

### Matrix Constructors

- `std::math::mat3(m00: Real64, m01: Real64, m02: Real64, m10: Real64, m11: Real64, m12: Real64, m20: Real64, m21: Real64, m22: Real64) -> Mat3` constructs a `Mat3` from nine scalar components in row-major order.
- `std::math::mat4(...) -> Mat4` constructs a `Mat4` from sixteen scalar components in row-major order.
- `std::math::identity_mat3() -> Mat3` returns the three-by-three identity matrix.
- `std::math::identity_mat4() -> Mat4` returns the four-by-four identity matrix.

### Matrix Operations

- `std::math::mul(a: Mat4, b: Mat4) -> Mat4` returns the matrix product of `a` and `b`.
- `std::math::mul_vec3(m: Mat4, v: Vec3) -> Vec3` multiplies the matrix `m` by the vector `v`, treating `v` as a four-component vector with a `w` component of one.
- `std::math::mul_vec4(m: Mat4, v: Vec4) -> Vec4` multiplies the matrix `m` by the vector `v`.
- `std::math::transpose(m: Mat4) -> Mat4` returns the transpose of `m`.
- `std::math::inverse(m: Mat4) -> Mat4!` returns the inverse of `m`, or an error if `m` is singular.

### Transformation Functions

- `std::math::translate(offset: Vec3) -> Mat4` returns a matrix that translates by `offset`.
- `std::math::rotate(angle: Real64, axis: Vec3) -> Mat4` returns a matrix that rotates by `angle` radians about `axis`.
- `std::math::scale(factor: Vec3) -> Mat4` returns a matrix that scales by `factor`.

### Camera and Projection Functions

- `std::math::perspective(fov: Real64, aspect: Real64, near: Real64, far: Real64) -> Mat4` returns a perspective projection matrix. The field of view is in radians.
- `std::math::orthographic(left: Real64, right: Real64, bottom: Real64, top: Real64, near: Real64, far: Real64) -> Mat4` returns an orthographic projection matrix.
- `std::math::look_at(eye: Vec3, center: Vec3, up: Vec3) -> Mat4` returns a view matrix that looks from `eye` toward `center` with the given up vector.

### Quaternion Functions

- `std::math::quat(x: Real64, y: Real64, z: Real64, w: Real64) -> Quat` constructs a quaternion.
- `std::math::quat_from_axis_angle(axis: Vec3, angle: Real64) -> Quat` constructs a quaternion that represents a rotation by `angle` radians about `axis`.
- `std::math::quat_normalize(q: Quat) -> Quat` returns a quaternion with unit length.
- `std::math::quat_mul(a: Quat, b: Quat) -> Quat` returns the product of two quaternions.
- `std::math::quat_to_mat4(q: Quat) -> Mat4` converts a quaternion to a rotation matrix.

Example: the following function builds a model-view-projection matrix for a rotating object:

```
func make_mvp(angle: Real64, width: Real64, height: Real64): std::math::Mat4 {
    let model = std::math::rotate(angle, std::math::vec3(0, 1, 0));
    let view = std::math::look_at(
        std::math::vec3(0, 0, 5),
        std::math::vec3(0, 0, 0),
        std::math::vec3(0, 1, 0)
    );
    let proj = std::math::perspective(
        std::math::PI / 4,
        width / height,
        0.1,
        100.0
    );
    return std::math::mul(proj, std::math::mul(view, model));
}
```

## Pseudorandom Number Generation

The `std::random` module provides pseudorandom number generators. A generator is created with a seed, which may be supplied by the program or drawn from system entropy. The functions that produce values from the generator take a pointer to the generator as their first parameter.

### Types

```
comptime Rng = Struct {
    // Opaque implementation details.
};
```

The `Rng` type is opaque: its internal fields are not part of the public interface. A generator is created by one of the constructor functions and is passed by pointer to the functions that produce values.

### Functions

#### `std::random::new`

Signature: `std::random::new(seed: UInt64) -> Rng`

Creates a new generator that is initialised with the given seed. Two generators created with the same seed produce the same sequence of values.

Parameters: `seed` is the initial seed.

Returns: a new generator.

Example: the following function creates a deterministic generator:

```
func deterministic_rng(): std::random::Rng {
    return std::random::new(12345);
}
```

#### `std::random::from_entropy`

Signature: `std::random::from_entropy() -> Rng`

Creates a new generator that is seeded from system entropy. The seed is drawn from a source that is unpredictable, so the sequence of values differs on each invocation. The function may block if insufficient entropy is available.

Parameters: none.

Returns: a new generator.

Example: the following function creates a generator for a game or simulation:

```
func game_rng(): std::random::Rng {
    return std::random::from_entropy();
}
```

#### `std::random::next_u64`

Signature: `std::random::next_u64(rng: &Rng) -> UInt64`

Returns the next 64-bit unsigned integer from the generator.

Parameters: `rng` is a pointer to the generator.

Returns: the next value.

Example: the following function draws a 64-bit value:

```
func draw_u64(rng: &std::random::Rng): UInt64 {
    return std::random::next_u64(rng);
}
```

#### `std::random::next_i64`

Signature: `std::random::next_i64(rng: &Rng, min: Int64, max: Int64) -> Int64`

Returns a random integer drawn uniformly from the inclusive range `[min, max]`. If `min` is greater than `max`, the call results in undefined behaviour. The caller must ensure that the precondition `min <= max` is met; the compiler may detect some cases at compile time and report them as errors.

Parameters: `rng` is a pointer to the generator; `min` is the smallest value that may be returned; `max` is the largest value that may be returned.

Returns: a value in `[min, max]`.

Example: the following function rolls a six-sided die:

```
func roll_die(rng: &std::random::Rng): Int64 {
    return std::random::next_i64(rng, 1, 6);
}
```

#### `std::random::next_real`

Signature: `std::random::next_real(rng: &Rng) -> Real64`

Returns a random floating-point value in the range `[0.0, 1.0)`.

Parameters: `rng` is a pointer to the generator.

Returns: a value in `[0.0, 1.0)`.

Example: the following function draws a probability:

```
func draw_probability(rng: &std::random::Rng): Real64 {
    return std::random::next_real(rng);
}
```

#### `std::random::next_real_range`

Signature: `std::random::next_real_range(rng: &Rng, min: Real64, max: Real64) -> Real64`

Returns a random floating-point value in the range `[min, max)`.

Parameters: `rng` is a pointer to the generator; `min` is the lower bound; `max` is the upper bound.

Returns: a value in `[min, max)`.

Example: the following function draws a value in a custom range:

```
func draw_temperature(rng: &std::random::Rng): Real64 {
    return std::random::next_real_range(rng, -10.0, 40.0);
}
```

#### `std::random::bytes`

Signature: `std::random::bytes(rng: &Rng, buffer: &Char, count: Int32) -> Void!`

Fills the first `count` bytes of `buffer` with random values.

Parameters: `rng` is a pointer to the generator; `buffer` is the pointer to the destination; `count` is the number of bytes to fill.

Returns: a `Void` value on success.

Errors: `std::random::ERR_INVALID_POINTER` is returned if `buffer` is zero.

Example: the following function fills a key with random bytes:

```
func make_key(rng: &std::random::Rng, key: &Char, n: Int32): Void! {
    return try std::random::bytes(rng, key, n);
}
```

## Regular Expressions

The `std::regex` module provides functions for compiling regular expressions and for applying them to strings. A regular expression is compiled into a `Regex` value, which may then be used in matching, searching, and replacement operations.

### Types

```
comptime Regex = Struct {
    // Opaque implementation details.
};
```

The `Regex` type is opaque. It is created by `std::regex::compile` and is passed by pointer to the functions that operate on it.

### Functions

#### `std::regex::compile`

Signature: `std::regex::compile(pattern: Char[]) -> Regex!`

Compiles the regular expression `pattern` into a `Regex` value.

Parameters: `pattern` is the regular expression to compile.

Returns: the compiled regular expression.

Errors: `std::regex::ERR_INVALID_PATTERN` is returned if the pattern is not a valid regular expression.

Example: the following function compiles a pattern that matches integers:

```
func integer_pattern(): std::regex::Regex! {
    return try std::regex::compile("[0-9]+");
}
```

#### `std::regex::match`

Signature: `std::regex::match(re: &Regex, text: Char[]) -> Bool`

Returns `true` if the entire string `text` matches the regular expression. The match is anchored: the pattern must describe the whole string, not merely a substring.

Parameters: `re` is the compiled regular expression; `text` is the string to test.

Returns: `true` if the string matches.

Example: the following function checks whether a string is entirely numeric:

```
func is_numeric(re: &std::regex::Regex, text: Char[]): Bool {
    return std::regex::match(re, text);
}
```

#### `std::regex::find`

Signature: `std::regex::find(re: &Regex, text: Char[]) -> Int32!`

Returns the index of the first substring of `text` that matches the regular expression, or `-1` if no match is found.

Parameters: `re` is the compiled regular expression; `text` is the string to search.

Returns: the index of the first match, or `-1`.

Errors: `std::regex::ERR_MATCH` is returned if the match operation encounters an error.

Example: the following function locates the first number in a string:

```
func first_number(re: &std::regex::Regex, text: Char[]): Int32! {
    return try std::regex::find(re, text);
}
```

#### `std::regex::find_all`

Signature: `std::regex::find_all(re: &Regex, text: Char[]) -> (Int32, Int32)[]!`

Returns an array of pairs that give the start and end indices of every non-overlapping substring of `text` that matches the regular expression.

Parameters: `re` is the compiled regular expression; `text` is the string to search.

Returns: an array of `(start, end)` pairs.

Errors: `std::regex::ERR_MATCH` is returned if the match operation encounters an error.

Example: the following function locates every number in a string:

```
func all_numbers(re: &std::regex::Regex, text: Char[]): (Int32, Int32)[]! {
    return try std::regex::find_all(re, text);
}
```

Ownership: the caller owns the returned array and must release it with `free`.

#### `std::regex::replace`

Signature: `std::regex::replace(re: &Regex, text: Char[], replacement: Char[]) -> Char[]!`

Returns a new string in which every match of the regular expression has been replaced by `replacement`. The replacement string may contain `$1`, `$2`, and so on, which refer to captured groups in the pattern.

Parameters: `re` is the compiled regular expression; `text` is the source string; `replacement` is the replacement pattern.

Returns: a newly allocated string containing the result.

Errors: `std::regex::ERR_MATCH` is returned if the match operation encounters an error.

Example: the following function replaces every integer with the placeholder `N`:

```
func anonymise(re: &std::regex::Regex, text: Char[]): Char[]! {
    return try std::regex::replace(re, text, "N");
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::regex::split`

Signature: `std::regex::split(re: &Regex, text: Char[]) -> Char[][]`

Splits `text` at every match of the regular expression and returns an array of substrings. The substrings do not include the matched portions.

Parameters: `re` is the compiled regular expression; `text` is the string to split.

Returns: an array of substrings.

Example: the following function splits a string on any run of whitespace:

```
func split_words(re: &std::regex::Regex, text: Char[]): Char[][] {
    return std::regex::split(re, text);
}
```

Ownership: the caller owns the returned array and its elements and must release them with `free`.

## Wall-Clock Time

The `std::time` module provides functions for reading the current wall-clock time and for suspending the current thread for a specified duration.

### Functions

#### `std::time::now`

Signature: `std::time::now() -> Int64!`

Returns the current time as the number of seconds since the Unix epoch, which is midnight on the first of January, 1970, Coordinated Universal Time.

Parameters: none.

Returns: the current time in seconds.

Errors: `std::time::ERR_UNAVAILABLE` is returned if the system does not provide a wall-clock time.

Example: the following function records the start of an operation:

```
func start_timer(): Int64! {
    return try std::time::now();
}
```

#### `std::time::sleep`

Signature: `std::time::sleep(seconds: UInt32) -> Void!`

Suspends the current thread for `seconds` seconds. Other threads in the same program continue to run.

Parameters: `seconds` is the duration of the suspension.

Returns: a `Void` value on success.

Errors: `std::time::ERR_INTERRUPTED` is returned if the suspension is interrupted.

Example: the following function pauses for one second:

```
func pause(): Void! {
    return try std::time::sleep(1);
}
```

#### `std::time::sleep_ms`

Signature: `std::time::sleep_ms(milliseconds: UInt32) -> Void!`

Suspends the current thread for `milliseconds` milliseconds.

Parameters: `milliseconds` is the duration of the suspension.

Returns: a `Void` value on success.

Errors: `std::time::ERR_INTERRUPTED` is returned if the suspension is interrupted.

Example: the following function pauses for half a second:

```
func short_pause(): Void! {
    return try std::time::sleep_ms(500);
}
```

## Monotonic Clocks

The `std::clock` module provides access to a high-resolution monotonic clock. Unlike the wall-clock functions, which can move backward if the system time is adjusted, the monotonic clock always advances. It is the appropriate source of timing information for measuring the duration of an operation.

### Functions

#### `std::clock::now`

Signature: `std::clock::now() -> UInt64!`

Returns the current value of the monotonic clock in nanoseconds. The zero point of the clock is unspecified; only differences between two readings are meaningful.

Parameters: none.

Returns: the current value in nanoseconds.

Errors: `std::clock::ERR_UNAVAILABLE` is returned if no monotonic clock is available.

Example: the following function records the start of a measurement:

```
func start_measurement(): UInt64! {
    return try std::clock::now();
}
```

#### `std::clock::resolution`

Signature: `std::clock::resolution() -> UInt64!`

Returns the resolution of the monotonic clock in nanoseconds. The resolution is the smallest interval that the clock can measure.

Parameters: none.

Returns: the resolution in nanoseconds.

Errors: `std::clock::ERR_UNAVAILABLE` is returned if no monotonic clock is available.

Example: the following function reports the clock's resolution:

```
func report_resolution(): Void! {
    let r = try std::clock::resolution();
    try std::inout::println("Clock resolution: {r} ns");
}
```

#### `std::clock::elapsed`

Signature: `std::clock::elapsed(start: UInt64, end: UInt64) -> UInt64`

Returns the difference between two clock readings, in nanoseconds. The function assumes that `end` is later than `start`.

Parameters: `start` is the earlier reading; `end` is the later reading.

Returns: the elapsed time in nanoseconds.

Example: the following function measures the duration of an operation:

```
func time_operation(): UInt64! {
    let start = try std::clock::now();
    // Perform the operation here.
    let end = try std::clock::now();
    return std::clock::elapsed(start, end);
}
```

## File Operations

The `std::file` module provides functions for opening, reading, writing, and otherwise manipulating files. A file is represented by an opaque value of type `File`, which is created by `open` or `create` and released by `close`.

### Types

```
comptime File = &FileDescriptor;
```

The `File` type is opaque. It is passed by value, and it must be released with `std::file::close` when it is no longer needed.

### Constants

| Constant | Value | Meaning |
| --- | --- | --- |
| `SEEK_SET` | 0 | Seek from the beginning of the file |
| `SEEK_CUR` | 1 | Seek from the current position |
| `SEEK_END` | 2 | Seek from the end of the file |

### Error Codes

The module defines the following error codes.

| Constant | Meaning |
| --- | --- |
| `ERR_NOT_FOUND` | The file does not exist |
| `ERR_ACCESS_DENIED` | The program lacks permission |
| `ERR_IO` | An I/O error occurred |
| `ERR_IS_DIRECTORY` | The path names a directory |

### Functions

#### `std::file::open`

Signature: `std::file::open(path: Char[]) -> File!`

Opens the file at the given path for reading and writing. The file must already exist.

Parameters: `path` is the path of the file to open.

Returns: a handle to the file.

Errors: `ERR_NOT_FOUND` is returned if the file does not exist. `ERR_ACCESS_DENIED` is returned if the program lacks permission. `ERR_IS_DIRECTORY` is returned if the path names a directory.

Example: the following function opens a file for reading:

```
func open_for_read(path: Char[]): std::file::File! {
    return try std::file::open(path);
}
```

Ownership: the caller owns the file handle and must release it with `std::file::close`.

#### `std::file::create`

Signature: `std::file::create(path: Char[]) -> File!`

Creates a new file at the given path for reading and writing. If the file already exists, it is truncated to zero length.

Parameters: `path` is the path of the file to create.

Returns: a handle to the file.

Errors: `ERR_ACCESS_DENIED` is returned if the program lacks permission. `ERR_IO` is returned if the file cannot be created.

Example: the following function creates a file for writing:

```
func create_output(path: Char[]): std::file::File! {
    return try std::file::create(path);
}
```

Ownership: the caller owns the file handle and must release it with `std::file::close`.

#### `std::file::close`

Signature: `std::file::close(file: File) -> Void!`

Closes the file handle and releases the resources associated with it. After this call, the handle must not be used.

Parameters: `file` is the handle to close.

Returns: a `Void` value on success.

Errors: `ERR_IO` is returned if the file cannot be closed.

Example: the following function closes a file:

```
func close_file(file: std::file::File): Void! {
    return try std::file::close(file);
}
```

#### `std::file::read`

Signature: `std::file::read(file: File, buffer: &Char, count: Int32) -> Int32!`

Reads up to `count` bytes from the file into `buffer`. The function returns the number of bytes actually read, which may be less than `count` if the end of the file is reached. A return value of zero indicates that the end of the file has been reached.

Parameters: `file` is the file handle; `buffer` is the destination pointer; `count` is the maximum number of bytes to read.

Returns: the number of bytes read.

Errors: `ERR_IO` is returned if the read operation fails.

Example: the following function reads the first block of a file:

```
func read_block(file: std::file::File, buf: &Char, n: Int32): Int32! {
    return try std::file::read(file, buf, n);
}
```

#### `std::file::write`

Signature: `std::file::write(file: File, buffer: &Char, count: Int32) -> Int32!`

Writes `count` bytes from `buffer` to the file. The function returns the number of bytes actually written, which may be less than `count`.

Parameters: `file` is the file handle; `buffer` is the source pointer; `count` is the number of bytes to write.

Returns: the number of bytes written.

Errors: `ERR_IO` is returned if the write operation fails.

Example: the following function writes a string to a file:

```
func write_string(file: std::file::File, s: Char[]): Int32! {
    let n = std::string::length(s);
    return try std::file::write(file, &s[0], n);
}
```

#### `std::file::seek`

Signature: `std::file::seek(file: File, offset: Int32, whence: Int32) -> Int32!`

Moves the file's read/write position by `offset` bytes relative to the location identified by `whence`. The value of `whence` is one of the constants `SEEK_SET`, `SEEK_CUR`, or `SEEK_END`. The function returns the new absolute position.

Parameters: `file` is the file handle; `offset` is the offset; `whence` is the reference point.

Returns: the new absolute position.

Errors: `ERR_IO` is returned if the seek operation fails.

Example: the following function rewinds a file to its beginning:

```
func rewind(file: std::file::File): Int32! {
    return try std::file::seek(file, 0, std::file::SEEK_SET);
}
```

#### `std::file::read_file`

Signature: `std::file::read_file(path: Char[]) -> Char[]!`

Reads the entire contents of the file at the given path into a newly allocated `Char[]`. The returned string is null-terminated.

Parameters: `path` is the path of the file to read.

Returns: the contents of the file.

Errors: `ERR_NOT_FOUND` is returned if the file does not exist. `ERR_ACCESS_DENIED` is returned if the program lacks permission. `ERR_IO` is returned if the read fails.

Example: the following function reads a configuration file:

```
func read_config(path: Char[]): Char[]! {
    return try std::file::read_file(path);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::file::write_file`

Signature: `std::file::write_file(path: Char[], content: Char[]) -> Void!`

Writes `content` to the file at the given path, overwriting any existing content.

Parameters: `path` is the path of the file to write; `content` is the data to write.

Returns: a `Void` value on success.

Errors: `ERR_ACCESS_DENIED` is returned if the program lacks permission. `ERR_IO` is returned if the write fails.

Example: the following function saves a string to a file:

```
func save(path: Char[], content: Char[]): Void! {
    return try std::file::write_file(path, content);
}
```

#### `std::file::size`

Signature: `std::file::size(file: File) -> Int64!`

Returns the size of the file in bytes.

Parameters: `file` is the file handle.

Returns: the size in bytes.

Errors: `ERR_IO` is returned if the size cannot be determined.

Example: the following function reports the size of a file:

```
func report_size(file: std::file::File): Void! {
    let n = try std::file::size(file);
    try std::inout::println("File size: {n} bytes");
}
```

#### `std::file::metadata`

Signature: `std::file::metadata(path: Char[]) -> FileMetadata!`

Returns metadata about the file at the given path. The returned structure has fields `size` of type `Int64`, `permissions` of type `UInt32`, and `modified` of type `Int64`.

Parameters: `path` is the path of the file.

Returns: the file's metadata.

Errors: `ERR_NOT_FOUND` is returned if the file does not exist. `ERR_ACCESS_DENIED` is returned if the program lacks permission.

Example: the following function prints the modification time of a file:

```
func report_modified(path: Char[]): Void! {
    let md = try std::file::metadata(path);
    try std::inout::println("Modified: {md.modified}");
}
```

#### `std::file::remove`

Signature: `std::file::remove(path: Char[]) -> Void!`

Deletes the file at the given path.

Parameters: `path` is the path of the file to delete.

Returns: a `Void` value on success.

Errors: `ERR_NOT_FOUND` is returned if the file does not exist. `ERR_ACCESS_DENIED` is returned if the program lacks permission.

Example: the following function deletes a temporary file:

```
func delete_temp(path: Char[]): Void! {
    return try std::file::remove(path);
}
```

#### `std::file::rename`

Signature: `std::file::rename(old_path: Char[], new_path: Char[]) -> Void!`

Renames or moves the file at `old_path` to `new_path`.

Parameters: `old_path` is the current path; `new_path` is the new path.

Returns: a `Void` value on success.

Errors: `ERR_NOT_FOUND` is returned if the file does not exist. `ERR_ACCESS_DENIED` is returned if the program lacks permission.

Example: the following function renames a log file:

```
func rotate_log(old_path: Char[], new_path: Char[]): Void! {
    return try std::file::rename(old_path, new_path);
}
```

#### `std::file::truncate`

Signature: `std::file::truncate(file: File, new_size: Int64) -> Void!`

Truncates the file to `new_size` bytes. If the file is larger, the excess data is discarded. If the file is smaller, the file is extended with zero bytes.

Parameters: `file` is the file handle; `new_size` is the new size.

Returns: a `Void` value on success.

Errors: `ERR_IO` is returned if the truncation fails.

Example: the following function reduces a file to one kilobyte:

```
func shrink(file: std::file::File): Void! {
    return try std::file::truncate(file, 1024);
}
```

#### `std::file::exists`

Signature: `std::file::exists(path: Char[]) -> Bool`

Returns `true` if the path names an existing regular file. A directory does not count as a file for this test.

Parameters: `path` is the path to test.

Returns: `true` if the path exists and names a regular file.

Example: the following function checks whether a configuration file exists before reading it:

```
func config_exists(path: Char[]): Bool {
    return std::file::exists(path);
}
```

## Path Manipulation

The `std::path` module provides functions for constructing and decomposing file paths. The functions are aware of the conventions of the underlying platform and insert the correct separator when joining components.

### Functions

#### `std::path::join`

Signature: `std::path::join(a: Char[], b: Char[]) -> Char[]`

Joins two path components using the platform's path separator. If `a` ends with a separator, the separator is not duplicated.

Parameters: `a` is the first component; `b` is the second component.

Returns: the joined path.

Example: the following function constructs a path to a file in a directory:

```
func file_in(dir: Char[], name: Char[]): Char[] {
    return std::path::join(dir, name);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::path::normalize`

Signature: `std::path::normalize(path: Char[]) -> Char[]`

Returns a normalised form of `path` in which `.` components are removed and `..` components are resolved where possible. Redundant separators are collapsed.

Parameters: `path` is the path to normalise.

Returns: the normalised path.

Example: the following function normalises a user-supplied path:

```
func canonical(path: Char[]): Char[] {
    return std::path::normalize(path);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::path::basename`

Signature: `std::path::basename(path: Char[]) -> Char[]`

Returns the final component of `path`, which is the name of the file or directory.

Parameters: `path` is the path.

Returns: the final component.

Example: the following function extracts the file name from a path:

```
func name_of(path: Char[]): Char[] {
    return std::path::basename(path);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::path::dirname`

Signature: `std::path::dirname(path: Char[]) -> Char[]`

Returns the directory component of `path`, which is everything before the final separator.

Parameters: `path` is the path.

Returns: the directory component.

Example: the following function extracts the directory from a path:

```
func dir_of(path: Char[]): Char[] {
    return std::path::dirname(path);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::path::extension`

Signature: `std::path::extension(path: Char[]) -> Char[]`

Returns the file extension of `path`, including the leading dot. If the path has no extension, an empty string is returned.

Parameters: `path` is the path.

Returns: the extension.

Example: the following function checks the extension of a path:

```
func ext_of(path: Char[]): Char[] {
    return std::path::extension(path);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::path::absolute`

Signature: `std::path::absolute(path: Char[]) -> Char[]!`

Returns the absolute path that corresponds to `path`, resolved relative to the current working directory.

Parameters: `path` is the path to resolve.

Returns: the absolute path.

Errors: `std::path::ERR_RESOLVE` is returned if the path cannot be resolved.

Example: the following function resolves a relative path:

```
func make_absolute(path: Char[]): Char[]! {
    return try std::path::absolute(path);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::path::relative`

Signature: `std::path::relative(base: Char[], path: Char[]) -> Char[]!`

Returns the path that, when joined with `base`, yields `path`.

Parameters: `base` is the base path; `path` is the target path.

Returns: the relative path.

Errors: `std::path::ERR_RESOLVE` is returned if the two paths have no common root.

Example: the following function computes a relative path:

```
func make_relative(base: Char[], path: Char[]): Char[]! {
    return try std::path::relative(base, path);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

## Directory Operations

The `std::dir` module provides functions for creating, removing, and listing directories. A directory that is being iterated is represented by an opaque value of type `Dir`.

### Types

```
comptime Dir = &Directory;
```

The `Dir` type is opaque. It is created by `std::dir::open` and released by `std::dir::close`.

### Functions

#### `std::dir::open`

Signature: `std::dir::open(path: Char[]) -> Dir!`

Opens the directory at the given path for iteration.

Parameters: `path` is the path of the directory.

Returns: a handle to the directory.

Errors: `std::dir::ERR_NOT_FOUND` is returned if the directory does not exist. `std::dir::ERR_NOT_DIRECTORY` is returned if the path names a file.

Example: the following function opens a directory for listing:

```
func open_dir(path: Char[]): std::dir::Dir! {
    return try std::dir::open(path);
}
```

Ownership: the caller owns the handle and must release it with `std::dir::close`.

#### `std::dir::close`

Signature: `std::dir::close(dir: Dir) -> Void!`

Closes the directory handle.

Parameters: `dir` is the handle to close.

Returns: a `Void` value on success.

Errors: `std::dir::ERR_IO` is returned if the directory cannot be closed.

Example: the following function closes a directory handle:

```
func close_dir(dir: std::dir::Dir): Void! {
    return try std::dir::close(dir);
}
```

#### `std::dir::create`

Signature: `std::dir::create(path: Char[]) -> Void!`

Creates a new directory at the given path. The parent directory must already exist.

Parameters: `path` is the path of the directory to create.

Returns: a `Void` value on success.

Errors: `std::dir::ERR_EXISTS` is returned if the directory already exists. `std::dir::ERR_NOT_FOUND` is returned if the parent does not exist. `std::dir::ERR_ACCESS_DENIED` is returned if the program lacks permission.

Example: the following function creates a directory:

```
func make_dir(path: Char[]): Void! {
    return try std::dir::create(path);
}
```

#### `std::dir::create_all`

Signature: `std::dir::create_all(path: Char[]) -> Void!`

Creates the directory at the given path and any parent directories that do not already exist.

Parameters: `path` is the path of the directory to create.

Returns: a `Void` value on success.

Errors: `std::dir::ERR_ACCESS_DENIED` is returned if the program lacks permission.

Example: the following function creates a nested directory structure:

```
func make_tree(path: Char[]): Void! {
    return try std::dir::create_all(path);
}
```

#### `std::dir::remove`

Signature: `std::dir::remove(path: Char[]) -> Void!`

Removes the empty directory at the given path. If the directory is not empty, an error is returned.

Parameters: `path` is the path of the directory to remove.

Returns: a `Void` value on success.

Errors: `std::dir::ERR_NOT_EMPTY` is returned if the directory is not empty. `std::dir::ERR_NOT_FOUND` is returned if the directory does not exist.

Example: the following function removes an empty directory:

```
func remove_empty(path: Char[]): Void! {
    return try std::dir::remove(path);
}
```

#### `std::dir::remove_all`

Signature: `std::dir::remove_all(path: Char[]) -> Void!`

Removes the directory at the given path and all of its contents, recursively. This function is destructive and should be used with care.

Parameters: `path` is the path of the directory to remove.

Returns: a `Void` value on success.

Errors: `std::dir::ERR_ACCESS_DENIED` is returned if the program lacks permission.

Example: the following function removes a temporary directory tree:

```
func clean_temp(path: Char[]): Void! {
    return try std::dir::remove_all(path);
}
```

#### `std::dir::list`

Signature: `std::dir::list(path: Char[]) -> Char[][]!`

Returns an array containing the names of all entries in the directory at the given path. The names do not include the directory path.

Parameters: `path` is the path of the directory to list.

Returns: an array of entry names.

Errors: `std::dir::ERR_NOT_FOUND` is returned if the directory does not exist. `std::dir::ERR_NOT_DIRECTORY` is returned if the path names a file.

Example: the following function prints the contents of a directory:

```
func print_dir(path: Char[]): Void! {
    let entries = try std::dir::list(path);
    for 0..std::array::length(Char[], entries) - 1 |i| {
        try std::inout::println(entries[i]);
    }
}
```

Ownership: the caller owns the returned array and its elements and must release them with `free`.

#### `std::dir::iterate`

Signature: `std::dir::iterate(dir: Dir) -> Char[]!`

Returns the name of the next entry in the directory, or an empty string when there are no more entries.

Parameters: `dir` is the directory handle.

Returns: the name of the next entry, or an empty string.

Errors: `std::dir::ERR_IO` is returned if the iteration fails.

Example: the following function iterates over a directory one entry at a time:

```
func iterate_dir(dir: std::dir::Dir): Void! {
    for 0.. |i| {
        let name = try std::dir::iterate(dir);
        if std::string::length(name) == 0 {
            break;
        }
        try std::inout::println(name);
    }
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::dir::exists`

Signature: `std::dir::exists(path: Char[]) -> Bool`

Returns `true` if the path names an existing directory.

Parameters: `path` is the path to test.

Returns: `true` if the path names a directory.

Example: the following function checks whether a directory exists before creating it:

```
func ensure_dir(path: Char[]): Void! {
    if not std::dir::exists(path) {
        try std::dir::create(path);
    }
}
```

## System Interface

The `std::sys` module provides a small set of functions that interact with the operating system at a low level.

### Functions

#### `std::sys::getpid`

Signature: `std::sys::getpid() -> Int32!`

Returns the process identifier of the current process.

Parameters: none.

Returns: the process identifier.

Errors: `std::sys::ERR_UNAVAILABLE` is returned if the operating system does not provide a process identifier.

Example: the following function prints the process identifier:

```
func report_pid(): Void! {
    let pid = try std::sys::getpid();
    try std::inout::println("Process ID: {pid}");
}
```

#### `std::sys::sleep`

Signature: `std::sys::sleep(seconds: UInt32) -> Void!`

Suspends the current thread for the given number of seconds. This function is a thin wrapper around `std::time::sleep`.

Parameters: `seconds` is the duration of the suspension.

Returns: a `Void` value on success.

Errors: `std::sys::ERR_INTERRUPTED` is returned if the suspension is interrupted.

Example: the following function pauses the program:

```
func pause(): Void! {
    return try std::sys::sleep(1);
}
```

## Environment and Arguments

The `std::env` module provides access to the program's command-line arguments and environment variables. The functions in this module return arrays of arrays: the outer array is a dynamic array created with `std::array::create`, and each inner array is a null-terminated string of `Char`. The return types `Char[][]!` and `(Char[], Char[])[]!` are therefore arrays whose elements are themselves arrays, each inner array being a string or a pair of strings.

### Functions

#### `std::env::args`

Signature: `std::env::args() -> Char[][]!`

Returns the command-line arguments that were passed to the program. The first element is the path by which the program was invoked.

Parameters: none.

Returns: an array of argument strings.

Errors: `std::env::ERR_UNAVAILABLE` is returned if the arguments cannot be retrieved.

Example: the following function prints every argument:

```
func print_args(): Void! {
    let args = try std::env::args();
    for 0..std::array::length(Char[], args) - 1 |i| {
        try std::inout::println(args[i]);
    }
}
```

Ownership: the caller owns the returned array and its elements and must release them with `free`.

#### `std::env::get_var`

Signature: `std::env::get_var(name: Char[]) -> Char[]!`

Returns the value of the environment variable with the given name.

Parameters: `name` is the name of the variable.

Returns: the value of the variable.

Errors: `std::env::ERR_NOT_FOUND` is returned if the variable is not set.

Example: the following function reads the `PATH` variable:

```
func read_path(): Char[]! {
    return try std::env::get_var("PATH");
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::env::set_var`

Signature: `std::env::set_var(name: Char[], value: Char[]) -> Void!`

Sets the environment variable with the given name to the given value. If the variable already exists, its value is replaced.

Parameters: `name` is the name of the variable; `value` is the value.

Returns: a `Void` value on success.

Errors: `std::env::ERR_INVALID_NAME` is returned if the name contains an invalid character.

Example: the following function sets a configuration variable:

```
func configure(): Void! {
    return try std::env::set_var("APP_MODE", "production");
}
```

#### `std::env::unset_var`

Signature: `std::env::unset_var(name: Char[]) -> Void!`

Removes the environment variable with the given name. If the variable does not exist, the function does nothing.

Parameters: `name` is the name of the variable.

Returns: a `Void` value on success.

Errors: `std::env::ERR_INVALID_NAME` is returned if the name contains an invalid character.

Example: the following function removes a temporary variable:

```
func cleanup(): Void! {
    return try std::env::unset_var("TEMP_VAR");
}
```

#### `std::env::vars`

Signature: `std::env::vars() -> (Char[], Char[])[]!`

Returns an array of pairs, each of which is the name and value of an environment variable.

Parameters: none.

Returns: an array of name-value pairs.

Errors: `std::env::ERR_UNAVAILABLE` is returned if the environment cannot be read.

Example: the following function prints the environment:

```
func dump_env(): Void! {
    let vars = try std::env::vars();
    for 0..std::array::length((Char[], Char[]), vars) - 1 |i| {
        let (name, value) = vars[i];
        try std::inout::println("{name}={value}");
    }
}
```

Ownership: the caller owns the returned array and its strings and must release them with `free`.

## Child Processes

The `std::process` module provides functions for creating and controlling child processes. A child process is represented by an opaque value of type `Child`.

### Types

```
comptime Child = &ChildHandle;
```

The `Child` type is opaque. It is created by `std::process::spawn` and its resources are released when the process terminates and the handle is no longer needed.

### Functions

#### `std::process::spawn`

Signature: `std::process::spawn(command: Char[], args: Char[][]) -> Child!`

Creates a new child process that runs the given command with the given arguments.

Parameters: `command` is the path or name of the program to run; `args` is the array of arguments.

Returns: a handle to the child.

Errors: `std::process::ERR_NOT_FOUND` is returned if the command cannot be found. `std::process::ERR_ACCESS_DENIED` is returned if the program cannot be executed.

Example: the following function runs the `ls` command:

```
func list_files(): std::process::Child! {
    return try std::process::spawn("ls", {"-l"});
}
```

#### `std::process::wait`

Signature: `std::process::wait(child: Child) -> Int32!`

Waits for the child process to terminate and returns its exit status.

Parameters: `child` is the handle to the child.

Returns: the exit status.

Errors: `std::process::ERR_IO` is returned if the wait fails.

Example: the following function waits for a child and prints its status:

```
func wait_for(child: std::process::Child): Void! {
    let code = try std::process::wait(child);
    try std::inout::println("Exit code: {code}");
}
```

#### `std::process::terminate`

Signature: `std::process::terminate(child: Child) -> Void!`

Sends a termination signal to the child process. On Unix-like systems, this is `SIGTERM`.

Parameters: `child` is the handle to the child.

Returns: a `Void` value on success.

Errors: `std::process::ERR_IO` is returned if the signal cannot be sent.

Example: the following function politely terminates a child:

```
func stop(child: std::process::Child): Void! {
    return try std::process::terminate(child);
}
```

#### `std::process::kill`

Signature: `std::process::kill(child: Child) -> Void!`

Forcefully terminates the child process. On Unix-like systems, this is `SIGKILL`.

Parameters: `child` is the handle to the child.

Returns: a `Void` value on success.

Errors: `std::process::ERR_IO` is returned if the signal cannot be sent.

Example: the following function forcefully terminates a child:

```
func force_stop(child: std::process::Child): Void! {
    return try std::process::kill(child);
}
```

#### `std::process::exit_code`

Signature: `std::process::exit_code(child: Child) -> Int32!`

Returns the exit status of a child process that has already terminated.

Parameters: `child` is the handle to the child.

Returns: the exit status.

Errors: `std::process::ERR_STILL_RUNNING` is returned if the child has not yet terminated.

Example: the following function reports the exit status of a child:

```
func report_status(child: std::process::Child): Void! {
    let code = try std::process::exit_code(child);
    try std::inout::println("Status: {code}");
}
```

#### `std::process::stdin`

Signature: `std::process::stdin(child: Child) -> File!`

Returns a `File` handle that is connected to the child's standard input. The handle may be used to write data to the child.

Parameters: `child` is the handle to the child.

Returns: a writable file handle.

Errors: `std::process::ERR_NO_PIPE` is returned if the child was not created with a pipe for its standard input.

Example: the following function writes to a child's input:

```
func feed(child: std::process::Child, data: Char[]): Void! {
    let input = try std::process::stdin(child);
    defer std::file::close(input);
    let n = std::string::length(data);
    return try std::file::write(input, &data[0], n);
}
```

Ownership: the caller owns the returned file handle and must release it with `std::file::close`.

#### `std::process::stdout`

Signature: `std::process::stdout(child: Child) -> File!`

Returns a `File` handle that is connected to the child's standard output. The handle may be used to read data produced by the child.

Parameters: `child` is the handle to the child.

Returns: a readable file handle.

Errors: `std::process::ERR_NO_PIPE` is returned if the child was not created with a pipe for its standard output.

Example: the following function reads from a child's output:

```
func capture(child: std::process::Child, buf: &Char, n: Int32): Int32! {
    let output = try std::process::stdout(child);
    defer std::file::close(output);
    return try std::file::read(output, buf, n);
}
```

Ownership: the caller owns the returned file handle and must release it with `std::file::close`.

#### `std::process::stderr`

Signature: `std::process::stderr(child: Child) -> File!`

Returns a `File` handle that is connected to the child's standard error.

Parameters: `child` is the handle to the child.

Returns: a readable file handle.

Errors: `std::process::ERR_NO_PIPE` is returned if the child was not created with a pipe for its standard error.

Example: the following function reads a child's error output:

```
func capture_errors(child: std::process::Child, buf: &Char, n: Int32): Int32! {
    let errors = try std::process::stderr(child);
    defer std::file::close(errors);
    return try std::file::read(errors, buf, n);
}
```

Ownership: the caller owns the returned file handle and must release it with `std::file::close`.

## Low-Level Networking

The `std::net` module provides functions for creating and using network sockets. A socket is represented by an opaque value of type `Socket`.

### Types

```
comptime Socket = &SocketHandle;
```

The `Socket` type is opaque. It is created by `std::net::socket` and released by `std::net::close`.

### Constants

The module defines the following constants.

| Constant | Meaning |
| --- | --- |
| `AF_INET` | IPv4 address family |
| `AF_INET6` | IPv6 address family |
| `SOCK_STREAM` | Stream socket, used for TCP |
| `SOCK_DGRAM` | Datagram socket, used for UDP |

Error codes include `ERR_CONN_REFUSED`, `ERR_TIMEOUT`, and `ERR_HOST_UNREACHABLE`.

### Functions

#### `std::net::socket`

Signature: `std::net::socket(domain: Int32, type: Int32) -> Socket!`

Creates a new socket in the given address family and of the given type.

Parameters: `domain` is the address family; `type` is the socket type.

Returns: a handle to the socket.

Errors: `std::net::ERR_SOCKET` is returned if the socket cannot be created.

Example: the following function creates a TCP socket:

```
func make_tcp_socket(): std::net::Socket! {
    return try std::net::socket(std::net::AF_INET, std::net::SOCK_STREAM);
}
```

#### `std::net::close`

Signature: `std::net::close(sock: Socket) -> Void!`

Closes the socket and releases its resources.

Parameters: `sock` is the socket handle.

Returns: a `Void` value on success.

Errors: `std::net::ERR_IO` is returned if the socket cannot be closed.

Example: the following function closes a socket:

```
func shutdown(sock: std::net::Socket): Void! {
    return try std::net::close(sock);
}
```

#### `std::net::bind`

Signature: `std::net::bind(sock: Socket, address: Char[], port: UInt16) -> Void!`

Binds the socket to a local address and port.

Parameters: `sock` is the socket handle; `address` is the local address; `port` is the local port.

Returns: a `Void` value on success.

Errors: `std::net::ERR_ADDRESS_IN_USE` is returned if the address and port are already in use. `std::net::ERR_ACCESS_DENIED` is returned if the program lacks permission.

Example: the following function binds a socket to a port:

```
func bind_local(sock: std::net::Socket, port: UInt16): Void! {
    return try std::net::bind(sock, "0.0.0.0", port);
}
```

#### `std::net::listen`

Signature: `std::net::listen(sock: Socket, backlog: Int32) -> Void!`

Marks the socket as ready to accept incoming connections. The `backlog` parameter specifies the maximum number of pending connections that the operating system should queue.

Parameters: `sock` is the socket handle; `backlog` is the queue depth.

Returns: a `Void` value on success.

Errors: `std::net::ERR_IO` is returned if the socket cannot be put into the listening state.

Example: the following function begins listening:

```
func start_listening(sock: std::net::Socket): Void! {
    return try std::net::listen(sock, 16);
}
```

#### `std::net::accept`

Signature: `std::net::accept(sock: Socket) -> (Socket, Char[], UInt16)!`

Accepts an incoming connection, returning a new socket for the connection, the client's address, and the client's port.

Parameters: `sock` is the listening socket.

Returns: a tuple containing the new socket, the client's address, and the client's port.

Errors: `std::net::ERR_IO` is returned if the accept operation fails.

Example: the following function accepts a connection and prints the client's address:

```
func accept_one(sock: std::net::Socket): Void! {
    let (client, address, port) = try std::net::accept(sock);
    defer std::net::close(client);
    try std::inout::println("Connection from {address}:{port}");
}
```

#### `std::net::connect`

Signature: `std::net::connect(sock: Socket, address: Char[], port: UInt16) -> Void!`

Connects the socket to a remote address and port.

Parameters: `sock` is the socket handle; `address` is the remote address; `port` is the remote port.

Returns: a `Void` value on success.

Errors: `std::net::ERR_CONN_REFUSED` is returned if the remote refuses the connection. `std::net::ERR_TIMEOUT` is returned if the connection attempt times out.

Example: the following function connects to a server:

```
func connect_local(sock: std::net::Socket): Void! {
    return try std::net::connect(sock, "127.0.0.1", 8080);
}
```

#### `std::net::send`

Signature: `std::net::send(sock: Socket, buffer: &Char, count: Int32) -> Int32!`

Sends `count` bytes from `buffer` on a connected socket.

Parameters: `sock` is the socket handle; `buffer` is the data to send; `count` is the number of bytes.

Returns: the number of bytes sent.

Errors: `std::net::ERR_IO` is returned if the send operation fails.

Example: the following function sends a message:

```
func send_message(sock: std::net::Socket, msg: Char[]): Int32! {
    let n = std::string::length(msg);
    return try std::net::send(sock, &msg[0], n);
}
```

#### `std::net::recv`

Signature: `std::net::recv(sock: Socket, buffer: &Char, count: Int32) -> Int32!`

Receives up to `count` bytes into `buffer` from a connected socket.

Parameters: `sock` is the socket handle; `buffer` is the destination; `count` is the maximum number of bytes.

Returns: the number of bytes received.

Errors: `std::net::ERR_IO` is returned if the receive operation fails.

Example: the following function receives a message:

```
func receive_message(sock: std::net::Socket, buf: &Char, n: Int32): Int32! {
    return try std::net::recv(sock, buf, n);
}
```

#### `std::net::sendto`

Signature: `std::net::sendto(sock: Socket, buffer: &Char, count: Int32, address: Char[], port: UInt16) -> Int32!`

Sends a datagram to a specific address and port. This function is used with `SOCK_DGRAM` sockets.

Parameters: `sock` is the socket handle; `buffer` is the data; `count` is the number of bytes; `address` is the destination address; `port` is the destination port.

Returns: the number of bytes sent.

Errors: `std::net::ERR_IO` is returned if the send operation fails.

Example: the following function sends a UDP datagram:

```
func send_datagram(sock: std::net::Socket, msg: Char[]): Int32! {
    let n = std::string::length(msg);
    return try std::net::sendto(sock, &msg[0], n, "127.0.0.1", 9090);
}
```

#### `std::net::recvfrom`

Signature: `std::net::recvfrom(sock: Socket, buffer: &Char, count: Int32) -> (Int32, Char[], UInt16)!`

Receives a datagram from any sender. The function returns the number of bytes received, the sender's address, and the sender's port.

Parameters: `sock` is the socket handle; `buffer` is the destination; `count` is the maximum number of bytes.

Returns: a tuple containing the number of bytes, the sender's address, and the sender's port.

Errors: `std::net::ERR_IO` is returned if the receive operation fails.

Example: the following function receives a datagram:

```
func receive_datagram(sock: std::net::Socket, buf: &Char, n: Int32): Void! {
    let (count, address, port) = try std::net::recvfrom(sock, buf, n);
    try std::inout::println("Received {count} bytes from {address}:{port}");
}
```

#### `std::net::resolve`

Signature: `std::net::resolve(hostname: Char[]) -> (Char[], UInt16)[]!`

Performs a DNS lookup of the given host name and returns the addresses that it resolves to. The port component of each pair is zero unless the host name included a port.

Parameters: `hostname` is the name to resolve.

Returns: an array of address and port pairs.

Errors: `std::net::ERR_NOT_FOUND` is returned if the name cannot be resolved.

Example: the following function resolves a host name:

```
func lookup(host: Char[]): (Char[], UInt16)[]! {
    return try std::net::resolve(host);
}
```

Ownership: the caller owns the returned array and its strings and must release them with `free`.

## HTTP Client and Server

The `std::http` module provides a client for making HTTP requests and a server for handling incoming HTTP connections. The `Request` and `Response` types describe the messages that are exchanged.

### Types

```
comptime Request = Struct {
    method: Char[],
    path: Char[],
    headers: Char[][],
    body: Char[],
};

comptime Response = Struct {
    status: Int32,
    headers: Char[][],
    body: Char[],
};
```

The `Request` type describes an HTTP request. Its fields are the method, the path, the headers, and the body. The `headers` field is an array of `Char[]`, that is, an array whose elements are themselves strings; each element is a header line such as `"Content-Type: text/plain"`. The `Response` type describes an HTTP response, with fields for the status code, the headers, and the body; the `headers` field is likewise an array of `Char[]`.

### Constants

The module defines constants for common HTTP status codes, including `HTTP_200_OK`, `HTTP_404_NOT_FOUND`, and `HTTP_500_INTERNAL_ERROR`.

### Functions

#### `std::http::get`

Signature: `std::http::get(url: Char[]) -> Response!`

Sends an HTTP GET request to the given URL and returns the response.

Parameters: `url` is the URL to request.

Returns: the response.

Errors: `std::http::ERR_CONNECTION` is returned if the connection fails. `std::http::ERR_INVALID_URL` is returned if the URL cannot be parsed.

Example: the following function fetches a page:

```
func fetch(url: Char[]): std::http::Response! {
    return try std::http::get(url);
}
```

#### `std::http::post`

Signature: `std::http::post(url: Char[], body: Char[]) -> Response!`

Sends an HTTP POST request to the given URL with the given body.

Parameters: `url` is the URL to request; `body` is the request body.

Returns: the response.

Errors: `std::http::ERR_CONNECTION` is returned if the connection fails. `std::http::ERR_INVALID_URL` is returned if the URL cannot be parsed.

Example: the following function submits data:

```
func submit(url: Char[], data: Char[]): std::http::Response! {
    return try std::http::post(url, data);
}
```

#### `std::http::request`

Signature: `std::http::request(req: Request) -> Response!`

Sends a custom HTTP request.

Parameters: `req` is the request to send.

Returns: the response.

Errors: `std::http::ERR_CONNECTION` is returned if the connection fails.

Example: the following function sends a custom request:

```
func custom(): std::http::Response! {
    let req = std::http::Request {
        method: "PUT",
        path: "/resource",
        headers: {"Content-Type: text/plain"},
        body: "updated",
    };
    return try std::http::request(req);
}
```

#### `std::http::serve`

Signature: `std::http::serve(port: UInt16, handler(Request): Response) -> Void!`

Starts an HTTP server on the given port. The handler is a function of type `func(Request): Response`, invoked for each incoming request; its return value is sent as the response. The server runs until an error occurs or the process is terminated.

Parameters: `port` is the port to listen on; `handler` is the function that processes requests, of type `func(Request): Response`.

Returns: a `Void` value if the server exits.

Errors: `std::http::ERR_ADDRESS_IN_USE` is returned if the port is already in use.

Example: the following function starts a simple server:

```
func hello_handler(req: std::http::Request): std::http::Response {
    return std::http::Response {
        status: std::http::HTTP_200_OK,
        headers: {"Content-Type: text/plain"},
        body: "Hello, World!",
    };
}

func start_server(): Void! {
    return try std::http::serve(8080, hello_handler);
}
```

## URL Parsing and Encoding

The `std::url` module provides functions for parsing URLs, reconstructing them, and encoding and decoding the percent-encoded components that URLs contain.

### Types

```
comptime Url = Struct {
    scheme: Char[],
    host: Char[],
    port: UInt16,
    path: Char[],
    query: Char[],
    fragment: Char[],
};
```

The `Url` type describes the components of a URL.

### Functions

#### `std::url::parse`

Signature: `std::url::parse(url: Char[]) -> Url!`

Parses the given URL into its components.

Parameters: `url` is the URL to parse.

Returns: the parsed URL.

Errors: `std::url::ERR_INVALID_URL` is returned if the URL cannot be parsed.

Example: the following function parses a URL and prints its host:

```
func show_host(url: Char[]): Void! {
    let u = try std::url::parse(url);
    try std::inout::println("Host: {u.host}");
}
```

#### `std::url::serialize`

Signature: `std::url::serialize(url: &Url) -> Char[]!`

Reconstructs a URL string from its components.

Parameters: `url` is the URL to serialise.

Returns: the reconstructed URL.

Errors: `std::url::ERR_ALLOC` is returned if the allocation fails.

Example: the following function round-trips a URL:

```
func roundtrip(url: Char[]): Char[]! {
    let u = try std::url::parse(url);
    return try std::url::serialize(&u);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::url::encode`

Signature: `std::url::encode(data: Char[]) -> Char[]!`

Percent-encodes a string so that it can be safely included in a URL.

Parameters: `data` is the string to encode.

Returns: the encoded string.

Errors: `std::url::ERR_ALLOC` is returned if the allocation fails.

Example: the following function encodes a query parameter:

```
func encode_param(s: Char[]): Char[]! {
    return try std::url::encode(s);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::url::decode`

Signature: `std::url::decode(data: Char[]) -> Char[]!`

Decodes a percent-encoded string.

Parameters: `data` is the string to decode.

Returns: the decoded string.

Errors: `std::url::ERR_INVALID_ENCODING` is returned if the input contains invalid escape sequences.

Example: the following function decodes a query parameter:

```
func decode_param(s: Char[]): Char[]! {
    return try std::url::decode(s);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

## JSON

The `std::json` module provides functions for parsing JSON text into a `JsonValue` and for serialising a `JsonValue` back to text.

### Types

```
comptime JsonValue = Enum {
    Null,
    Bool(Bool),
    Number(Real64),
    String(Char[]),
    Array(&JsonValue),
    Object(&(Char[], JsonValue)),
};
```

The `JsonValue` type is an enumeration whose variants correspond to the kinds of value that JSON recognises. A JSON value is either null, a boolean, a number, a string, an array, or an object. An array is represented by a pointer to the first element of a dynamic array created with `std::array::create`; the length of that dynamic array is retrieved with `std::array::length`. An object is represented by a pointer to the first element of a dynamic array of key-value pairs, where each pair is a `Char[]` key and a `JsonValue` value, and whose length is likewise retrieved with `std::array::length`.

### Functions

#### `std::json::parse`

Signature: `std::json::parse(text: Char[]) -> JsonValue!`

Parses the given JSON text into a `JsonValue`.

Parameters: `text` is the JSON text.

Returns: the parsed value.

Errors: `std::json::ERR_PARSE` is returned if the text is not valid JSON.

Example: the following function parses a JSON object:

```
func parse_object(text: Char[]): std::json::JsonValue! {
    return try std::json::parse(text);
}
```

#### `std::json::serialize`

Signature: `std::json::serialize(value: &JsonValue) -> Char[]!`

Serialises a `JsonValue` to compact JSON text.

Parameters: `value` is the value to serialise.

Returns: the serialised text.

Errors: `std::json::ERR_ALLOC` is returned if the allocation fails.

Example: the following function serialises a value:

```
func to_compact(value: &std::json::JsonValue): Char[]! {
    return try std::json::serialize(value);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::json::pretty`

Signature: `std::json::pretty(value: &JsonValue) -> Char[]!`

Serialises a `JsonValue` to JSON text with indentation, so that the structure is visible to a human reader.

Parameters: `value` is the value to serialise.

Returns: the formatted text.

Errors: `std::json::ERR_ALLOC` is returned if the allocation fails.

Example: the following function pretty-prints a value:

```
func to_pretty(value: &std::json::JsonValue): Char[]! {
    return try std::json::pretty(value);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

### Helper Functions

The module provides functions that extract a value of a specific kind from a `JsonValue`. Each function returns an error if the value is not of the expected kind.

- `std::json::as_bool(v: &JsonValue) -> Bool!` returns the boolean value.
- `std::json::as_number(v: &JsonValue) -> Real64!` returns the numeric value.
- `std::json::as_string(v: &JsonValue) -> Char[]!` returns the string value.
- `std::json::as_array(v: &JsonValue) -> &JsonValue!` returns the pointer to the first element of the array's dynamic array of values. The length of the array is retrieved with `std::array::length(JsonValue, arr)`.
- `std::json::as_object(v: &JsonValue) -> &(Char[], JsonValue)!` returns the pointer to the first element of the object's dynamic array of key-value pairs. The length of the array is retrieved with `std::array::length((Char[], JsonValue), obj)`.

Example: the following function extracts a string field from an object:

```
func get_name(value: &std::json::JsonValue): Char[]! {
    let obj = try std::json::as_object(value);
    let count = try std::array::length((Char[], JsonValue), obj);
    for 0..count - 1 |i| {
        let (key, val) = obj[i];
        if std::string::compare(key, "name") == 0 {
            return try std::json::as_string(&val);
        }
    }
    return error 1;
}
```

## Binary Serialisation

The `std::serialize` module provides functions for encoding values into a binary representation and decoding them back. The representation uses the host's native endianness.

Every function in this module takes the type of the value as its first argument. The argument is a compile-time constant — a type name such as `Point` — and the compiler substitutes it into the function body before generating code. Because the argument is known at compile time, the substitution has no runtime cost.

### Functions

#### `std::serialize::size`

Signature: `std::serialize::size(comptime T, value: &T) -> Int32!`

Returns the number of bytes that the binary representation of `value` occupies.

Parameters: `T` is the type of the value, passed as a compile-time argument; `value` is a pointer to the value to measure.

Returns: the size in bytes.

Errors: `std::serialize::ERR_UNSUPPORTED_TYPE` is returned if the type cannot be serialised.

Example: the following function measures the size of a structure:

```
func measure(point: &Point): Int32! {
    return try std::serialize::size(Point, point);
}
```

#### `std::serialize::encode`

Signature: `std::serialize::encode(comptime T, value: &T, buffer: &Char) -> Int32!`

Serialises `value` into `buffer` and returns the number of bytes written.

Parameters: `T` is the type of the value, passed as a compile-time argument; `value` is a pointer to the value to serialise; `buffer` is the destination.

Returns: the number of bytes written.

Errors: `std::serialize::ERR_BUFFER_TOO_SMALL` is returned if the buffer is not large enough.

Example: the following function encodes a structure:

```
func encode_point(p: &Point, buf: &Char): Int32! {
    return try std::serialize::encode(Point, p, buf);
}
```

#### `std::serialize::decode`

Signature: `std::serialize::decode(comptime T, buffer: &Char, count: Int32) -> T!`

Deserialises a value of type `T` from the first `count` bytes of `buffer`.

Parameters: `T` is the type of the value, passed as a compile-time argument; `buffer` is the source; `count` is the number of bytes to read.

Returns: the decoded value.

Errors: `std::serialize::ERR_INVALID_DATA` is returned if the bytes are not a valid encoding of `T`.

Example: the following function decodes a structure:

```
func decode_point(buf: &Char, n: Int32): Point! {
    return try std::serialize::decode(Point, buf, n);
}
```

## Non-Cryptographic Hashing

The `std::hash` module provides fast hash functions that are suitable for hash tables, checksums, and integrity checks. These functions are not suitable for cryptographic purposes.

### Functions

#### `std::hash::crc32`

Signature: `std::hash::crc32(data: Char[]) -> UInt32!`

Computes the CRC-32 checksum of the given string.

Parameters: `data` is the string to hash.

Returns: the checksum.

Errors: `std::hash::ERR_ALLOC` is returned if the internal buffer cannot be allocated.

Example: the following function computes a checksum:

```
func checksum(data: Char[]): UInt32! {
    return try std::hash::crc32(data);
}
```

#### `std::hash::adler32`

Signature: `std::hash::adler32(data: Char[]) -> UInt32!`

Computes the Adler-32 checksum of the given string.

Parameters: `data` is the string to hash.

Returns: the checksum.

Errors: `std::hash::ERR_ALLOC` is returned if the internal buffer cannot be allocated.

Example: the following function computes an Adler-32 checksum:

```
func adler(data: Char[]): UInt32! {
    return try std::hash::adler32(data);
}
```

## Cryptographic Primitives

The `std::crypto` module provides cryptographic hash functions, a keyed hash function, and a source of cryptographically secure random bytes.

### Functions

#### `std::crypto::sha256`

Signature: `std::crypto::sha256(data: Char[]) -> Char[32]!`

Computes the SHA-256 digest of the given string.

Parameters: `data` is the string to hash.

Returns: a 32-byte array containing the digest.

Errors: `std::crypto::ERR_ALLOC` is returned if the internal buffer cannot be allocated.

Example: the following function computes a SHA-256 digest:

```
func hash(data: Char[]): Char[32]! {
    return try std::crypto::sha256(data);
}
```

#### `std::crypto::sha512`

Signature: `std::crypto::sha512(data: Char[]) -> Char[64]!`

Computes the SHA-512 digest of the given string.

Parameters: `data` is the string to hash.

Returns: a 64-byte array containing the digest.

Errors: `std::crypto::ERR_ALLOC` is returned if the internal buffer cannot be allocated.

Example: the following function computes a SHA-512 digest:

```
func hash512(data: Char[]): Char[64]! {
    return try std::crypto::sha512(data);
}
```

#### `std::crypto::hmac_sha256`

Signature: `std::crypto::hmac_sha256(key: Char[], data: Char[]) -> Char[32]!`

Computes the HMAC-SHA-256 message authentication code of the given data under the given key.

Parameters: `key` is the secret key; `data` is the message.

Returns: a 32-byte array containing the code.

Errors: `std::crypto::ERR_ALLOC` is returned if the internal buffer cannot be allocated.

Example: the following function authenticates a message:

```
func authenticate(key: Char[], message: Char[]): Char[32]! {
    return try std::crypto::hmac_sha256(key, message);
}
```

#### `std::crypto::secure_random_bytes`

Signature: `std::crypto::secure_random_bytes(buffer: &Char, count: Int32) -> Void!`

Fills the first `count` bytes of `buffer` with cryptographically secure random values. The values are drawn from a source that is suitable for cryptographic use, such as a kernel random number generator.

Parameters: `buffer` is the destination; `count` is the number of bytes to fill.

Returns: a `Void` value on success.

Errors: `std::crypto::ERR_NO_ENTROPY` is returned if the system cannot supply random bytes.

Example: the following function generates a random key:

```
func make_key(key: &Char, n: Int32): Void! {
    return try std::crypto::secure_random_bytes(key, n);
}
```

## Database Connectivity

The `std::db` module provides an abstract interface for connecting to a database and executing statements. The module does not provide a driver for any specific database engine; drivers are provided by external packages that implement the same interface.

### Types

```
comptime Connection = &ConnHandle;
comptime Transaction = &TxHandle;
comptime Statement = &StmtHandle;
comptime ResultSet = &ResultSetHandle;
```

The types of this module are opaque handles that refer to resources managed by the underlying driver.

### Functions

#### `std::db::connect`

Signature: `std::db::connect(connection_string: Char[]) -> Connection!`

Establishes a connection to a database. The connection string describes the database and the credentials that are required to access it.

Parameters: `connection_string` is the connection string.

Returns: a handle to the connection.

Errors: `std::db::ERR_CONNECTION` is returned if the connection cannot be established.

Example: the following function connects to a database:

```
func open_db(): std::db::Connection! {
    return try std::db::connect("postgresql://localhost/mydb");
}
```

#### `std::db::disconnect`

Signature: `std::db::disconnect(conn: Connection) -> Void!`

Closes the connection.

Parameters: `conn` is the connection to close.

Returns: a `Void` value on success.

Errors: `std::db::ERR_IO` is returned if the connection cannot be closed.

Example: the following function closes a connection:

```
func close_db(conn: std::db::Connection): Void! {
    return try std::db::disconnect(conn);
}
```

#### `std::db::begin_transaction`

Signature: `std::db::begin_transaction(conn: Connection) -> Transaction!`

Begins a new transaction on the given connection.

Parameters: `conn` is the connection.

Returns: a handle to the transaction.

Errors: `std::db::ERR_TRANSACTION` is returned if the transaction cannot be started.

Example: the following function begins a transaction:

```
func start_tx(conn: std::db::Connection): std::db::Transaction! {
    return try std::db::begin_transaction(conn);
}
```

#### `std::db::commit`

Signature: `std::db::commit(tx: Transaction) -> Void!`

Commits the transaction, making its changes permanent.

Parameters: `tx` is the transaction.

Returns: a `Void` value on success.

Errors: `std::db::ERR_TRANSACTION` is returned if the commit fails.

Example: the following function commits a transaction:

```
func finish_tx(tx: std::db::Transaction): Void! {
    return try std::db::commit(tx);
}
```

#### `std::db::rollback`

Signature: `std::db::rollback(tx: Transaction) -> Void!`

Rolls back the transaction, discarding its changes.

Parameters: `tx` is the transaction.

Returns: a `Void` value on success.

Errors: `std::db::ERR_TRANSACTION` is returned if the rollback fails.

Example: the following function rolls back a transaction:

```
func abort_tx(tx: std::db::Transaction): Void! {
    return try std::db::rollback(tx);
}
```

#### `std::db::query`

Signature: `std::db::query(tx: Transaction, sql: Char[]) -> ResultSet!`

Executes a query that returns rows and returns the result set.

Parameters: `tx` is the transaction; `sql` is the query.

Returns: a handle to the result set.

Errors: `std::db::ERR_QUERY` is returned if the query is invalid or fails.

Example: the following function executes a query:

```
func select_all(tx: std::db::Transaction): std::db::ResultSet! {
    return try std::db::query(tx, "SELECT * FROM users");
}
```

#### `std::db::execute`

Signature: `std::db::execute(tx: Transaction, sql: Char[]) -> Int32!`

Executes a statement that modifies the database and returns the number of rows that were affected.

Parameters: `tx` is the transaction; `sql` is the statement.

Returns: the number of rows affected.

Errors: `std::db::ERR_QUERY` is returned if the statement is invalid or fails.

Example: the following function inserts a row:

```
func insert_user(tx: std::db::Transaction, name: Char[]): Int32! {
    let sql = "INSERT INTO users(name) VALUES('{name}')";
    return try std::db::execute(tx, sql);
}
```

#### `std::db::prepare`

Signature: `std::db::prepare(tx: Transaction, sql: Char[]) -> Statement!`

Prepares a statement for repeated execution.

Parameters: `tx` is the transaction; `sql` is the statement.

Returns: a handle to the prepared statement.

Errors: `std::db::ERR_QUERY` is returned if the statement is invalid.

Example: the following function prepares a statement:

```
func prepare_insert(tx: std::db::Transaction): std::db::Statement! {
    return try std::db::prepare(tx, "INSERT INTO users(name) VALUES(?)");
}
```

#### `std::db::bind`

Signature: `std::db::bind(statement: Statement, params: &Char[]) -> Void!`

Binds parameters to a prepared statement. The parameters are passed as a pointer to a null-terminated `Char[]` that holds the raw bytes of the values to bind; the layout of those bytes is defined by the underlying driver, which is responsible for interpreting them according to the types expected by the statement. This representation was chosen because the language does not have a universal runtime type that could carry arbitrary values, and because passing a raw byte buffer is the convention used by the drivers that implement this interface.

Parameters: `statement` is the prepared statement; `params` is a pointer to the raw bytes of the values to bind.

Returns: a `Void` value on success.

Errors: `std::db::ERR_BIND` is returned if the parameters cannot be bound.

Example: the following function binds a parameter:

```
func bind_name(stmt: std::db::Statement, name: Char[]): Void! {
    return try std::db::bind(stmt, &name[0]);
}
```

## Application Logging

The `std::log` module provides functions for emitting log messages at various levels of severity. The module maintains a global level threshold; messages below the threshold are discarded.

### Constants

| Constant | Value |
| --- | --- |
| `LEVEL_DEBUG` | 0 |
| `LEVEL_INFO` | 1 |
| `LEVEL_WARNING` | 2 |
| `LEVEL_ERROR` | 3 |
| `LEVEL_FATAL` | 4 |

### Functions

#### `std::log::set_level`

Signature: `std::log::set_level(level: Int32) -> Void!`

Sets the minimum level of messages that the logger will emit.

Parameters: `level` is the new threshold.

Returns: a `Void` value on success.

Errors: `std::log::ERR_INVALID_LEVEL` is returned if the level is not recognised.

Example: the following function sets the log level:

```
func configure_logging(): Void! {
    return try std::log::set_level(std::log::LEVEL_INFO);
}
```

#### `std::log::set_output`

Signature: `std::log::set_output(sink(level: Int32, message: Char[]): Void!) -> Void!`

Sets a custom function to which log messages are written. The function is of type `func(level: Int32, message: Char[]): Void!`.

Parameters: `sink` is the custom output function.

Returns: a `Void` value on success.

Errors: `std::log::ERR_INVALID_SINK` is returned if the function is not valid.

Example: the following function redirects log output:

```
func custom_sink(level: Int32, message: Char[]): Void! {
    return try std::inout::println("[{level}] {message}");
}

func redirect_logs(): Void! {
    return try std::log::set_output(custom_sink);
}
```

#### `std::log::debug`

Signature: `std::log::debug(message: Char[]) -> Void!`

Emits a message at the `DEBUG` level.

Parameters: `message` is the message.

Returns: a `Void` value on success.

Errors: `std::log::ERR_IO` is returned if the message cannot be written.

Example: the following function logs a debug message:

```
func trace(): Void! {
    return try std::log::debug("Entering function");
}
```

#### `std::log::info`

Signature: `std::log::info(message: Char[]) -> Void!`

Emits a message at the `INFO` level.

Parameters: `message` is the message.

Returns: a `Void` value on success.

Errors: `std::log::ERR_IO` is returned if the message cannot be written.

Example: the following function logs an information message:

```
func start(): Void! {
    return try std::log::info("Application started");
}
```

#### `std::log::warning`

Signature: `std::log::warning(message: Char[]) -> Void!`

Emits a message at the `WARNING` level.

Parameters: `message` is the message.

Returns: a `Void` value on success.

Errors: `std::log::ERR_IO` is returned if the message cannot be written.

Example: the following function logs a warning:

```
func warn(): Void! {
    return try std::log::warning("Configuration value missing");
}
```

#### `std::log::error`

Signature: `std::log::error(message: Char[]) -> Void!`

Emits a message at the `ERROR` level.

Parameters: `message` is the message.

Returns: a `Void` value on success.

Errors: `std::log::ERR_IO` is returned if the message cannot be written.

Example: the following function logs an error:

```
func fail(): Void! {
    return try std::log::error("Operation failed");
}
```

#### `std::log::fatal`

Signature: `std::log::fatal(message: Char[]) -> Void!`

Logs the message at the `FATAL` level and returns normally. The caller is responsible for propagating the error with `return error` if the failure is to be reported to `main`.

Parameters: `message` is the message.

Returns: a `Void` value on success.

Errors: `std::log::ERR_IO` is returned if the message cannot be written.

Example: the following function logs a fatal message and propagates an error:

```
func die(): Void! {
    try std::log::fatal("Unrecoverable error");
    return error 1;
}
```

## Desktop Windows

The `std::window` module provides functions for creating and managing desktop windows. A window is represented by an opaque value of type `Win`.

### Types

```
comptime Win = &WinHandle;
```

The `Win` type is opaque. It is created by `std::window::create` and released by `std::window::destroy`.

### Enumerations

The module defines enumerations for keyboard keys and mouse buttons. The `Key` enumeration contains values such as `Key_A`, `Key_1`, `Key_Enter`, `Key_Escape`, and `Key_F1`. The `MouseButton` enumeration contains `Left`, `Right`, `Middle`, `Button4`, and `Button5`.

The `Event` structure and the `EventKind` enumeration describe the events that a window may generate. An event has a `window` field of type `Win` and a `kind` field of type `EventKind`. The `EventKind` enumeration includes variants for close requests, resizes, key presses and releases, mouse movements, mouse button presses and releases, mouse wheel movements, and focus changes.

### Functions

#### `std::window::create`

Signature: `std::window::create(title: Char[], width: Int32, height: Int32) -> Win!`

Creates a new window with the given title and dimensions.

Parameters: `title` is the window title; `width` and `height` are the dimensions.

Returns: a handle to the window.

Errors: `std::window::ERR_NO_DISPLAY` is returned if no display is available.

Example: the following function creates a window:

```
func make_window(): std::window::Win! {
    return try std::window::create("My Application", 800, 600);
}
```

#### `std::window::destroy`

Signature: `std::window::destroy(window: Win) -> Void!`

Destroys the window and releases its resources.

Parameters: `window` is the window to destroy.

Returns: a `Void` value on success.

Errors: `std::window::ERR_INVALID_WINDOW` is returned if the handle is not valid.

Example: the following function destroys a window:

```
func close_window(window: std::window::Win): Void! {
    return try std::window::destroy(window);
}
```

#### `std::window::show`

Signature: `std::window::show(window: Win) -> Void!`

Makes the window visible.

Parameters: `window` is the window to show.

Returns: a `Void` value on success.

Errors: `std::window::ERR_INVALID_WINDOW` is returned if the handle is not valid.

Example: the following function shows a window:

```
func display(window: std::window::Win): Void! {
    return try std::window::show(window);
}
```

#### `std::window::hide`

Signature: `std::window::hide(window: Win) -> Void!`

Hides the window.

Parameters: `window` is the window to hide.

Returns: a `Void` value on success.

Errors: `std::window::ERR_INVALID_WINDOW` is returned if the handle is not valid.

Example: the following function hides a window:

```
func conceal(window: std::window::Win): Void! {
    return try std::window::hide(window);
}
```

#### `std::window::resize`

Signature: `std::window::resize(window: Win, width: Int32, height: Int32) -> Void!`

Changes the dimensions of the window.

Parameters: `window` is the window; `width` and `height` are the new dimensions.

Returns: a `Void` value on success.

Errors: `std::window::ERR_INVALID_WINDOW` is returned if the handle is not valid.

Example: the following function resizes a window:

```
func enlarge(window: std::window::Win): Void! {
    return try std::window::resize(window, 1024, 768);
}
```

#### `std::window::set_position`

Signature: `std::window::set_position(window: Win, x: Int32, y: Int32) -> Void!`

Moves the window to the given screen coordinates.

Parameters: `window` is the window; `x` and `y` are the new coordinates.

Returns: a `Void` value on success.

Errors: `std::window::ERR_INVALID_WINDOW` is returned if the handle is not valid.

Example: the following function moves a window to the top left of the screen:

```
func move_to_origin(window: std::window::Win): Void! {
    return try std::window::set_position(window, 0, 0);
}
```

#### `std::window::set_title`

Signature: `std::window::set_title(window: Win, title: Char[]) -> Void!`

Changes the title of the window.

Parameters: `window` is the window; `title` is the new title.

Returns: a `Void` value on success.

Errors: `std::window::ERR_INVALID_WINDOW` is returned if the handle is not valid.

Example: the following function changes the window title:

```
func retitle(window: std::window::Win, title: Char[]): Void! {
    return try std::window::set_title(window, title);
}
```

#### `std::window::focus`

Signature: `std::window::focus(window: Win) -> Void!`

Gives the window the keyboard focus.

Parameters: `window` is the window.

Returns: a `Void` value on success.

Errors: `std::window::ERR_INVALID_WINDOW` is returned if the handle is not valid.

Example: the following function focuses a window:

```
func bring_to_front(window: std::window::Win): Void! {
    return try std::window::focus(window);
}
```

#### `std::window::close`

Signature: `std::window::close(window: Win) -> Void!`

Requests that the window be closed. This operation generates a `Close` event, which the program may handle.

Parameters: `window` is the window.

Returns: a `Void` value on success.

Errors: `std::window::ERR_INVALID_WINDOW` is returned if the handle is not valid.

Example: the following function requests that a window be closed:

```
func request_close(window: std::window::Win): Void! {
    return try std::window::close(window);
}
```

#### `std::window::poll_events`

Signature: `std::window::poll_events() -> Event!`

Returns the next pending event. This function does not block.

Parameters: none.

Returns: the next event.

Errors: `std::window::ERR_NO_EVENT` is returned if no event is pending. The caller is expected to handle this error and continue polling.

Example: the following function polls for events in a loop:

```
func event_loop(window: std::window::Win): Void! {
    let running: Bool = true;
    while running {
        let pending: Bool = true;
        let ev: std::window::Event = std::window::poll_events() catch |e| {
            if e == std::window::ERR_NO_EVENT {
                pending = false;
            }
            // Placeholder value; discarded whenever `pending` is false.
            return std::window::Event {
                window: window,
                kind: std::window::EventKind.Close,
            };
        };
        if pending {
            match ev.kind {
                case std::window::EventKind.Close {
                    running = false;
                }
                else {
                    pass;
                }
            }
        }
    }
}
```

#### `std::window::wait_events`

Signature: `std::window::wait_events() -> Event!`

Blocks until an event is available and returns it.

Parameters: none.

Returns: the next event.

Errors: `std::window::ERR_NO_WINDOWS` is returned if no windows are open.

Example: the following function waits for an event:

```
func wait_for_event(): std::window::Event! {
    return try std::window::wait_events();
}
```

## User Input

The `std::input` module provides functions for querying the state of the keyboard and the mouse.

### Functions

#### `std::input::is_key_down`

Signature: `std::input::is_key_down(window: Win, key: Key) -> Bool`

Returns `true` if the given key is currently pressed while the window has focus.

Parameters: `window` is the window; `key` is the key to test.

Returns: `true` if the key is pressed.

Example: the following function checks whether the space bar is held:

```
func is_jumping(window: std::window::Win): Bool {
    return std::input::is_key_down(window, std::window::Key_Space);
}
```

#### `std::input::is_mouse_button_down`

Signature: `std::input::is_mouse_button_down(window: Win, button: MouseButton) -> Bool`

Returns `true` if the given mouse button is currently pressed.

Parameters: `window` is the window; `button` is the button to test.

Returns: `true` if the button is pressed.

Example: the following function checks whether the left mouse button is held:

```
func is_firing(window: std::window::Win): Bool {
    return std::input::is_mouse_button_down(window, std::window::Left);
}
```

#### `std::input::get_mouse_position`

Signature: `std::input::get_mouse_position(window: Win) -> (Int32, Int32)`

Returns the current position of the mouse relative to the window.

Parameters: `window` is the window.

Returns: a tuple containing the `x` and `y` coordinates.

Example: the following function retrieves the mouse position:

```
func mouse_xy(window: std::window::Win): Void! {
    let (x, y) = std::input::get_mouse_position(window);
    try std::inout::println("Mouse: ({x}, {y})");
}
```

#### `std::input::set_mouse_position`

Signature: `std::input::set_mouse_position(window: Win, x: Int32, y: Int32) -> Void!`

Moves the mouse cursor to the given position relative to the window.

Parameters: `window` is the window; `x` and `y` are the new coordinates.

Returns: a `Void` value on success.

Errors: `std::input::ERR_INVALID_WINDOW` is returned if the handle is not valid.

Example: the following function centres the cursor:

```
func centre_cursor(window: std::window::Win): Void! {
    return try std::input::set_mouse_position(window, 400, 300);
}
```

#### `std::input::set_cursor_visible`

Signature: `std::input::set_cursor_visible(window: Win, visible: Bool) -> Void!`

Shows or hides the mouse cursor when it is over the window.

Parameters: `window` is the window; `visible` indicates whether the cursor should be visible.

Returns: a `Void` value on success.

Errors: `std::input::ERR_INVALID_WINDOW` is returned if the handle is not valid.

Example: the following function hides the cursor:

```
func hide_cursor(window: std::window::Win): Void! {
    return try std::input::set_cursor_visible(window, false);
}
```

## Graphics

The `std::graphics` module provides an interface for rendering two- and three-dimensional graphics. The module abstracts over the underlying graphics API, so the same program can be compiled for different backends.

### Types

The module defines opaque types for the context and for the resources that the context manages.

```
comptime GraphicsContext = &ContextHandle;
comptime Buffer = &BufferHandle;
comptime Shader = &ShaderHandle;
comptime Pipeline = &PipelineHandle;
comptime Texture = &TextureHandle;
comptime Sampler = &SamplerHandle;
comptime Mesh = &MeshHandle;
```

### Enumerations

The module defines enumerations for buffer usage, index type, primitive topology, pixel format, and shader stage.

- `BufferUsage` contains `Static`, `Dynamic`, and `Stream`.
- `IndexType` contains `UInt16` and `UInt32`.
- `PrimitiveTopology` contains `Triangles`, `TriangleStrip`, `Lines`, and `Points`.
- `PixelFormat` contains `RGBA8`, `RGB8`, `Depth24Stencil8`, and others.
- `ShaderStage` contains `Vertex`, `Fragment`, and `Compute`.

### Vertex Layout Types

```
comptime VertexAttribute = Struct {
    location: UInt32,
    format: PixelFormat,
    offset: UInt32,
};

comptime VertexLayout = Struct {
    attributes: VertexAttribute[],
    stride: UInt32,
};
```

The `VertexAttribute` type describes a single attribute of a vertex, and the `VertexLayout` type describes the arrangement of all attributes.

### State Types

```
comptime RasterizerState = Struct {
    cull_mode: CullMode,
    front_face: FrontFace,
};

comptime DepthState = Struct {
    depth_test: Bool,
    depth_write: Bool,
    depth_func: CompareFunc,
};

comptime BlendState = Struct {
    enabled: Bool,
    src_factor: BlendFactor,
    dst_factor: BlendFactor,
};
```

The state types describe the configuration of the graphics pipeline.

### Functions

#### `std::graphics::create_context`

Signature: `std::graphics::create_context(window: Win) -> GraphicsContext!`

Creates a graphics context for the given window.

Parameters: `window` is the window.

Returns: the new context.

Errors: `std::graphics::ERR_NO_DEVICE` is returned if no graphics device is available.

Example: the following function creates a context:

```
func make_context(window: std::window::Win): std::graphics::GraphicsContext! {
    return try std::graphics::create_context(window);
}
```

#### `std::graphics::destroy_context`

Signature: `std::graphics::destroy_context(ctx: GraphicsContext) -> Void!`

Destroys the context and releases its resources.

Parameters: `ctx` is the context.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_CONTEXT` is returned if the handle is not valid.

Example: the following function destroys a context:

```
func free_context(ctx: std::graphics::GraphicsContext): Void! {
    return try std::graphics::destroy_context(ctx);
}
```

#### `std::graphics::create_buffer`

Signature: `std::graphics::create_buffer(ctx: GraphicsContext, size: Int32, usage: BufferUsage) -> Buffer!`

Creates a GPU buffer of the given size and usage.

Parameters: `ctx` is the context; `size` is the size in bytes; `usage` is the intended usage.

Returns: the new buffer.

Errors: `std::graphics::ERR_ALLOC` is returned if the buffer cannot be created.

Example: the following function creates a vertex buffer:

```
func make_vbuf(ctx: std::graphics::GraphicsContext, n: Int32): std::graphics::Buffer! {
    return try std::graphics::create_buffer(ctx, n, std::graphics::Static);
}
```

#### `std::graphics::write_buffer`

Signature: `std::graphics::write_buffer(ctx: GraphicsContext, buffer: Buffer, offset: Int32, data: &Char, size: Int32) -> Void!`

Uploads data to the buffer at the given offset.

Parameters: `ctx` is the context; `buffer` is the buffer; `offset` is the offset; `data` is the source; `size` is the number of bytes.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_BUFFER` is returned if the buffer is not valid.

Example: the following function uploads vertex data:

```
func upload(ctx: std::graphics::GraphicsContext, buf: std::graphics::Buffer, data: &Char, n: Int32): Void! {
    return try std::graphics::write_buffer(ctx, buf, 0, data, n);
}
```

#### `std::graphics::map_buffer`

Signature: `std::graphics::map_buffer(ctx: GraphicsContext, buffer: Buffer) -> &Char!`

Maps the buffer for CPU access and returns a pointer to the mapped memory.

Parameters: `ctx` is the context; `buffer` is the buffer.

Returns: a pointer to the mapped memory.

Errors: `std::graphics::ERR_INVALID_BUFFER` is returned if the buffer is not valid.

Example: the following function maps a buffer:

```
func map(ctx: std::graphics::GraphicsContext, buf: std::graphics::Buffer): &Char! {
    return try std::graphics::map_buffer(ctx, buf);
}
```

#### `std::graphics::unmap_buffer`

Signature: `std::graphics::unmap_buffer(ctx: GraphicsContext, buffer: Buffer) -> Void!`

Unmaps the buffer after it has been mapped.

Parameters: `ctx` is the context; `buffer` is the buffer.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_BUFFER` is returned if the buffer is not valid.

Example: the following function unmaps a buffer:

```
func unmap(ctx: std::graphics::GraphicsContext, buf: std::graphics::Buffer): Void! {
    return try std::graphics::unmap_buffer(ctx, buf);
}
```

#### `std::graphics::destroy_buffer`

Signature: `std::graphics::destroy_buffer(ctx: GraphicsContext, buffer: Buffer) -> Void!`

Destroys the buffer and releases its resources.

Parameters: `ctx` is the context; `buffer` is the buffer.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_BUFFER` is returned if the buffer is not valid.

Example: the following function destroys a buffer:

```
func free_buffer(ctx: std::graphics::GraphicsContext, buf: std::graphics::Buffer): Void! {
    return try std::graphics::destroy_buffer(ctx, buf);
}
```

#### `std::graphics::create_index_buffer`

Signature: `std::graphics::create_index_buffer(ctx: GraphicsContext, size: Int32, usage: BufferUsage, index_type: IndexType) -> Buffer!`

Creates an index buffer with the given index type.

Parameters: `ctx` is the context; `size` is the size in bytes; `usage` is the intended usage; `index_type` is the type of the indices.

Returns: the new buffer.

Errors: `std::graphics::ERR_ALLOC` is returned if the buffer cannot be created.

Example: the following function creates a 16-bit index buffer:

```
func make_ibuf(ctx: std::graphics::GraphicsContext, n: Int32): std::graphics::Buffer! {
    return try std::graphics::create_index_buffer(
        ctx, n, std::graphics::Static, std::graphics::UInt16
    );
}
```

#### `std::graphics::create_shader`

Signature: `std::graphics::create_shader(ctx: GraphicsContext, stage: ShaderStage, source: Char[]) -> Shader!`

Compiles a shader from the given source code.

Parameters: `ctx` is the context; `stage` is the shader stage; `source` is the source code.

Returns: the compiled shader.

Errors: `std::graphics::ERR_COMPILE` is returned if the source cannot be compiled.

Example: the following function compiles a vertex shader:

```
func make_vertex_shader(ctx: std::graphics::GraphicsContext, src: Char[]): std::graphics::Shader! {
    return try std::graphics::create_shader(ctx, std::graphics::Vertex, src);
}
```

#### `std::graphics::destroy_shader`

Signature: `std::graphics::destroy_shader(ctx: GraphicsContext, shader: Shader) -> Void!`

Destroys the shader.

Parameters: `ctx` is the context; `shader` is the shader.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_SHADER` is returned if the shader is not valid.

Example: the following function destroys a shader:

```
func free_shader(ctx: std::graphics::GraphicsContext, s: std::graphics::Shader): Void! {
    return try std::graphics::destroy_shader(ctx, s);
}
```

#### `std::graphics::create_pipeline`

Signature: `std::graphics::create_pipeline(ctx: GraphicsContext, vertex_shader: Shader, fragment_shader: Shader, vertex_layout: &VertexLayout, topology: PrimitiveTopology, rasterizer_state: RasterizerState, depth_state: DepthState, blend_state: BlendState) -> Pipeline!`

Creates a render pipeline from the given shaders and state.

Parameters: `ctx` is the context; `vertex_shader` and `fragment_shader` are the shaders; `vertex_layout` describes the vertex attributes; `topology` is the primitive topology; `rasterizer_state`, `depth_state`, and `blend_state` describe the state.

Returns: the new pipeline.

Errors: `std::graphics::ERR_PIPELINE` is returned if the pipeline cannot be created.

Example: the following function creates a pipeline:

```
func make_pipeline(
    ctx: std::graphics::GraphicsContext,
    vs: std::graphics::Shader,
    fs: std::graphics::Shader,
    layout: &std::graphics::VertexLayout
): std::graphics::Pipeline! {
    let rasterizer = std::graphics::RasterizerState {
        cull_mode: std::graphics::Back,
        front_face: std::graphics::CCW,
    };
    let depth = std::graphics::DepthState {
        depth_test: true,
        depth_write: true,
        depth_func: std::graphics::Less,
    };
    let blend = std::graphics::BlendState { enabled: false };
    return try std::graphics::create_pipeline(
        ctx, vs, fs, layout, std::graphics::Triangles, rasterizer, depth, blend
    );
}
```

#### `std::graphics::destroy_pipeline`

Signature: `std::graphics::destroy_pipeline(ctx: GraphicsContext, pipeline: Pipeline) -> Void!`

Destroys the pipeline.

Parameters: `ctx` is the context; `pipeline` is the pipeline.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_PIPELINE` is returned if the pipeline is not valid.

Example: the following function destroys a pipeline:

```
func free_pipeline(ctx: std::graphics::GraphicsContext, p: std::graphics::Pipeline): Void! {
    return try std::graphics::destroy_pipeline(ctx, p);
}
```

#### `std::graphics::create_texture`

Signature: `std::graphics::create_texture(ctx: GraphicsContext, width: Int32, height: Int32, format: PixelFormat, data: &Char) -> Texture!`

Creates a texture with the given dimensions and format from the given pixel data.

Parameters: `ctx` is the context; `width` and `height` are the dimensions; `format` is the pixel format; `data` is the pixel data.

Returns: the new texture.

Errors: `std::graphics::ERR_ALLOC` is returned if the texture cannot be created.

Example: the following function creates a texture:

```
func make_texture(
    ctx: std::graphics::GraphicsContext,
    w: Int32,
    h: Int32,
    data: &Char
): std::graphics::Texture! {
    return try std::graphics::create_texture(
        ctx, w, h, std::graphics::RGBA8, data
    );
}
```

#### `std::graphics::create_texture_from_image`

Signature: `std::graphics::create_texture_from_image(ctx: GraphicsContext, image: &Image) -> Texture!`

Creates a texture from an image.

Parameters: `ctx` is the context; `image` is the image.

Returns: the new texture.

Errors: `std::graphics::ERR_ALLOC` is returned if the texture cannot be created.

Example: the following function creates a texture from an image:

```
func texture_from(ctx: std::graphics::GraphicsContext, img: &std::image::Image): std::graphics::Texture! {
    return try std::graphics::create_texture_from_image(ctx, img);
}
```

#### `std::graphics::destroy_texture`

Signature: `std::graphics::destroy_texture(ctx: GraphicsContext, texture: Texture) -> Void!`

Destroys the texture.

Parameters: `ctx` is the context; `texture` is the texture.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_TEXTURE` is returned if the texture is not valid.

Example: the following function destroys a texture:

```
func free_texture(ctx: std::graphics::GraphicsContext, t: std::graphics::Texture): Void! {
    return try std::graphics::destroy_texture(ctx, t);
}
```

#### `std::graphics::create_sampler`

Signature: `std::graphics::create_sampler(ctx: GraphicsContext, min_filter: Filter, mag_filter: Filter, wrap_u: Wrap, wrap_v: Wrap) -> Sampler!`

Creates a sampler with the given filtering and wrapping modes.

Parameters: `ctx` is the context; `min_filter` and `mag_filter` are the filtering modes; `wrap_u` and `wrap_v` are the wrapping modes.

Returns: the new sampler.

Errors: `std::graphics::ERR_ALLOC` is returned if the sampler cannot be created.

Example: the following function creates a sampler:

```
func make_sampler(ctx: std::graphics::GraphicsContext): std::graphics::Sampler! {
    return try std::graphics::create_sampler(
        ctx,
        std::graphics::Linear,
        std::graphics::Linear,
        std::graphics::ClampToEdge,
        std::graphics::ClampToEdge
    );
}
```

#### `std::graphics::destroy_sampler`

Signature: `std::graphics::destroy_sampler(ctx: GraphicsContext, sampler: Sampler) -> Void!`

Destroys the sampler.

Parameters: `ctx` is the context; `sampler` is the sampler.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_SAMPLER` is returned if the sampler is not valid.

Example: the following function destroys a sampler:

```
func free_sampler(ctx: std::graphics::GraphicsContext, s: std::graphics::Sampler): Void! {
    return try std::graphics::destroy_sampler(ctx, s);
}
```

#### `std::graphics::set_uniform`

Signature: `std::graphics::set_uniform(ctx: GraphicsContext, pipeline: Pipeline, name: Char[], value: &Char) -> Void!`

Sets the value of a uniform variable in the pipeline. The `value` parameter is a pointer to the raw bytes of the value to upload; the size and layout of the value are determined by the uniform's declared type in the shader, which the caller must ensure matches the bytes supplied. The pointer representation is used because the language does not have a universal runtime type that could carry an arbitrary uniform value, and because graphics APIs traditionally receive uniforms as a pointer plus an implied size derived from the shader's declaration.

Parameters: `ctx` is the context; `pipeline` is the pipeline; `name` is the name of the uniform; `value` is a pointer to the raw bytes of the new value.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_UNIFORM` is returned if the uniform does not exist.

Example: the following function sets a matrix uniform:

```
func set_mvp(ctx: std::graphics::GraphicsContext, p: std::graphics::Pipeline, m: &std::math::Mat4): Void! {
    return try std::graphics::set_uniform(ctx, p, "modelViewProj", m as &Char);
}
```

#### `std::graphics::set_viewport`

Signature: `std::graphics::set_viewport(ctx: GraphicsContext, x: Int32, y: Int32, width: Int32, height: Int32) -> Void!`

Sets the viewport.

Parameters: `ctx` is the context; `x` and `y` are the position; `width` and `height` are the dimensions.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_CONTEXT` is returned if the context is not valid.

Example: the following function sets the viewport:

```
func full_viewport(ctx: std::graphics::GraphicsContext): Void! {
    return try std::graphics::set_viewport(ctx, 0, 0, 800, 600);
}
```

#### `std::graphics::clear_color`

Signature: `std::graphics::clear_color(ctx: GraphicsContext, r: Real32, g: Real32, b: Real32, a: Real32) -> Void!`

Clears the colour buffer to the given colour.

Parameters: `ctx` is the context; `r`, `g`, `b`, and `a` are the colour components.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_CONTEXT` is returned if the context is not valid.

Example: the following function clears the screen to a shade of blue:

```
func clear_blue(ctx: std::graphics::GraphicsContext): Void! {
    return try std::graphics::clear_color(ctx, 0.2, 0.3, 0.8, 1.0);
}
```

#### `std::graphics::clear_depth`

Signature: `std::graphics::clear_depth(ctx: GraphicsContext, depth: Real32) -> Void!`

Clears the depth buffer to the given value.

Parameters: `ctx` is the context; `depth` is the depth value.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_CONTEXT` is returned if the context is not valid.

Example: the following function clears the depth buffer:

```
func reset_depth(ctx: std::graphics::GraphicsContext): Void! {
    return try std::graphics::clear_depth(ctx, 1.0);
}
```

#### `std::graphics::create_mesh`

Signature: `std::graphics::create_mesh(ctx: GraphicsContext, vertex_buffer: Buffer, index_buffer: Buffer, index_count: Int32) -> Mesh!`

Creates a mesh from the given buffers.

Parameters: `ctx` is the context; `vertex_buffer` and `index_buffer` are the buffers; `index_count` is the number of indices.

Returns: the new mesh.

Errors: `std::graphics::ERR_ALLOC` is returned if the mesh cannot be created.

Example: the following function creates a mesh:

```
func make_mesh(
    ctx: std::graphics::GraphicsContext,
    vb: std::graphics::Buffer,
    ib: std::graphics::Buffer,
    n: Int32
): std::graphics::Mesh! {
    return try std::graphics::create_mesh(ctx, vb, ib, n);
}
```

#### `std::graphics::destroy_mesh`

Signature: `std::graphics::destroy_mesh(ctx: GraphicsContext, mesh: Mesh) -> Void!`

Destroys the mesh.

Parameters: `ctx` is the context; `mesh` is the mesh.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_MESH` is returned if the mesh is not valid.

Example: the following function destroys a mesh:

```
func free_mesh(ctx: std::graphics::GraphicsContext, m: std::graphics::Mesh): Void! {
    return try std::graphics::destroy_mesh(ctx, m);
}
```

#### `std::graphics::draw`

Signature: `std::graphics::draw(ctx: GraphicsContext, mesh: Mesh, pipeline: Pipeline) -> Void!`

Draws the mesh using the given pipeline.

Parameters: `ctx` is the context; `mesh` is the mesh; `pipeline` is the pipeline.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_MESH` is returned if the mesh is not valid.

Example: the following function draws a mesh:

```
func render(ctx: std::graphics::GraphicsContext, m: std::graphics::Mesh, p: std::graphics::Pipeline): Void! {
    return try std::graphics::draw(ctx, m, p);
}
```

#### `std::graphics::present`

Signature: `std::graphics::present(ctx: GraphicsContext) -> Void!`

Presents the rendered image on the screen by swapping the buffers.

Parameters: `ctx` is the context.

Returns: a `Void` value on success.

Errors: `std::graphics::ERR_INVALID_CONTEXT` is returned if the context is not valid.

Example: the following function presents the frame:

```
func flip(ctx: std::graphics::GraphicsContext): Void! {
    return try std::graphics::present(ctx);
}
```

## Images

The `std::image` module provides functions for loading, creating, manipulating, and saving images.

### Types

```
comptime Image = Struct {
    width: Int32,
    height: Int32,
    format: PixelFormat,
    data: &Char,
};
```

The `Image` type describes an image. The `format` field identifies the pixel format, and the `data` field points to the pixel data.

The module uses the `PixelFormat` enumeration, which contains values such as `RGBA8`, `RGB8`, and `Grayscale8`.

### Functions

#### `std::image::load`

Signature: `std::image::load(path: Char[]) -> Image!`

Loads an image from the file at the given path. The format is determined by the file's extension.

Parameters: `path` is the path to the image file.

Returns: the loaded image.

Errors: `std::image::ERR_NOT_FOUND` is returned if the file does not exist. `std::image::ERR_UNSUPPORTED_FORMAT` is returned if the format is not recognised.

Example: the following function loads an image:

```
func load_image(path: Char[]): std::image::Image! {
    return try std::image::load(path);
}
```

#### `std::image::save`

Signature: `std::image::save(image: &Image, path: Char[]) -> Void!`

Saves the image to the file at the given path. The format is determined by the file's extension.

Parameters: `image` is the image to save; `path` is the path.

Returns: a `Void` value on success.

Errors: `std::image::ERR_UNSUPPORTED_FORMAT` is returned if the format is not recognised.

Example: the following function saves an image:

```
func save_image(img: &std::image::Image, path: Char[]): Void! {
    return try std::image::save(img, path);
}
```

#### `std::image::create`

Signature: `std::image::create(width: Int32, height: Int32, format: PixelFormat) -> Image!`

Creates a blank image with uninitialised pixel data.

Parameters: `width` and `height` are the dimensions; `format` is the pixel format.

Returns: the new image.

Errors: `std::image::ERR_ALLOC` is returned if the image cannot be created.

Example: the following function creates a blank image:

```
func blank(w: Int32, h: Int32): std::image::Image! {
    return try std::image::create(w, h, std::image::RGBA8);
}
```

#### `std::image::create_from_data`

Signature: `std::image::create_from_data(width: Int32, height: Int32, format: PixelFormat, data: &Char) -> Image!`

Creates an image from existing pixel data. The data is copied into the image.

Parameters: `width` and `height` are the dimensions; `format` is the pixel format; `data` is the pixel data.

Returns: the new image.

Errors: `std::image::ERR_ALLOC` is returned if the image cannot be created.

Example: the following function creates an image from a buffer:

```
func from_buffer(w: Int32, h: Int32, data: &Char): std::image::Image! {
    return try std::image::create_from_data(w, h, std::image::RGBA8, data);
}
```

#### `std::image::get_pixel`

Signature: `std::image::get_pixel(image: &Image, x: Int32, y: Int32) -> (UInt8, UInt8, UInt8, UInt8)!`

Returns the colour of the pixel at the given coordinates as a tuple of red, green, blue, and alpha components. If the image's format does not include an alpha channel, the alpha component is 255.

Parameters: `image` is the image; `x` and `y` are the coordinates.

Returns: the RGBA tuple.

Errors: `std::image::ERR_OUT_OF_BOUNDS` is returned if the coordinates are outside the image.

Example: the following function reads a pixel:

```
func pixel_at(img: &std::image::Image, x: Int32, y: Int32): Void! {
    let (r, g, b, a) = try std::image::get_pixel(img, x, y);
    try std::inout::println("RGBA: ({r}, {g}, {b}, {a})");
}
```

#### `std::image::set_pixel`

Signature: `std::image::set_pixel(image: &Image, x: Int32, y: Int32, r: UInt8, g: UInt8, b: UInt8, a: UInt8) -> Void!`

Sets the colour of the pixel at the given coordinates.

Parameters: `image` is the image; `x` and `y` are the coordinates; `r`, `g`, `b`, and `a` are the colour components.

Returns: a `Void` value on success.

Errors: `std::image::ERR_OUT_OF_BOUNDS` is returned if the coordinates are outside the image. `std::image::ERR_UNSUPPORTED_FORMAT` is returned if the image's format does not support the operation.

Example: the following function sets a pixel to red:

```
func set_red(img: &std::image::Image, x: Int32, y: Int32): Void! {
    return try std::image::set_pixel(img, x, y, 255, 0, 0, 255);
}
```

#### `std::image::resize`

Signature: `std::image::resize(image: &Image, new_width: Int32, new_height: Int32) -> Image!`

Returns a resized copy of the image. The resampling method is chosen by the implementation.

Parameters: `image` is the image to resize; `new_width` and `new_height` are the new dimensions.

Returns: the resized image.

Errors: `std::image::ERR_ALLOC` is returned if the new image cannot be created.

Example: the following function resizes an image:

```
func shrink(img: &std::image::Image): std::image::Image! {
    return try std::image::resize(img, 320, 240);
}
```

#### `std::image::destroy`

Signature: `std::image::destroy(image: &Image) -> Void!`

Releases the pixel data of the image.

Parameters: `image` is the image.

Returns: a `Void` value on success.

Errors: `std::image::ERR_INVALID_IMAGE` is returned if the image is not valid.

Example: the following function destroys an image:

```
func free_image(img: &std::image::Image): Void! {
    return try std::image::destroy(img);
}
```

## Audio

The `std::audio` module provides functions for opening an audio output device and for playing back audio data.

### Types

```
comptime AudioDevice = &DeviceHandle;
comptime AudioStream = &StreamHandle;
```

The types of this module are opaque handles that refer to resources managed by the audio subsystem.

### Constants

| Constant | Meaning |
| --- | --- |
| `FORMAT_S16` | Signed 16-bit PCM |
| `FORMAT_F32` | 32-bit floating point |

### Functions

#### `std::audio::open_device`

Signature: `std::audio::open_device() -> AudioDevice!`

Opens the default audio output device.

Parameters: none.

Returns: a handle to the device.

Errors: `std::audio::ERR_NO_DEVICE` is returned if no audio device is available.

Example: the following function opens the audio device:

```
func init_audio(): std::audio::AudioDevice! {
    return try std::audio::open_device();
}
```

#### `std::audio::close_device`

Signature: `std::audio::close_device(dev: AudioDevice) -> Void!`

Closes the audio device.

Parameters: `dev` is the device handle.

Returns: a `Void` value on success.

Errors: `std::audio::ERR_INVALID_DEVICE` is returned if the handle is not valid.

Example: the following function closes the audio device:

```
func shutdown_audio(dev: std::audio::AudioDevice): Void! {
    return try std::audio::close_device(dev);
}
```

#### `std::audio::create_stream`

Signature: `std::audio::create_stream(dev: AudioDevice, sample_rate: Int32, channels: Int32, format: Int32) -> AudioStream!`

Creates a new audio stream with the given parameters.

Parameters: `dev` is the device; `sample_rate` is the number of samples per second; `channels` is the number of channels; `format` is the sample format.

Returns: a handle to the stream.

Errors: `std::audio::ERR_UNSUPPORTED_FORMAT` is returned if the format is not supported.

Example: the following function creates a stereo stream:

```
func make_stream(dev: std::audio::AudioDevice): std::audio::AudioStream! {
    return try std::audio::create_stream(dev, 44100, 2, std::audio::FORMAT_S16);
}
```

#### `std::audio::play`

Signature: `std::audio::play(stream: AudioStream, buffer: &Char, count: Int32) -> Void!`

Queues the given audio data for playback.

Parameters: `stream` is the stream; `buffer` is the audio data; `count` is the number of bytes.

Returns: a `Void` value on success.

Errors: `std::audio::ERR_INVALID_STREAM` is returned if the stream is not valid.

Example: the following function plays a buffer:

```
func play_buffer(stream: std::audio::AudioStream, buf: &Char, n: Int32): Void! {
    return try std::audio::play(stream, buf, n);
}
```

#### `std::audio::pause`

Signature: `std::audio::pause(stream: AudioStream) -> Void!`

Pauses playback on the stream.

Parameters: `stream` is the stream.

Returns: a `Void` value on success.

Errors: `std::audio::ERR_INVALID_STREAM` is returned if the stream is not valid.

Example: the following function pauses playback:

```
func pause_audio(stream: std::audio::AudioStream): Void! {
    return try std::audio::pause(stream);
}
```

#### `std::audio::resume`

Signature: `std::audio::resume(stream: AudioStream) -> Void!`

Resumes playback on the stream.

Parameters: `stream` is the stream.

Returns: a `Void` value on success.

Errors: `std::audio::ERR_INVALID_STREAM` is returned if the stream is not valid.

Example: the following function resumes playback:

```
func resume_audio(stream: std::audio::AudioStream): Void! {
    return try std::audio::resume(stream);
}
```

#### `std::audio::set_volume`

Signature: `std::audio::set_volume(stream: AudioStream, volume: Real32) -> Void!`

Sets the playback volume.

Parameters: `stream` is the stream; `volume` is the volume, between 0.0 and 1.0.

Returns: a `Void` value on success.

Errors: `std::audio::ERR_INVALID_VOLUME` is returned if the volume is outside the valid range.

Example: the following function halves the volume:

```
func halve(stream: std::audio::AudioStream): Void! {
    return try std::audio::set_volume(stream, 0.5);
}
```

#### `std::audio::destroy_stream`

Signature: `std::audio::destroy_stream(stream: AudioStream) -> Void!`

Destroys the stream and releases its resources.

Parameters: `stream` is the stream.

Returns: a `Void` value on success.

Errors: `std::audio::ERR_INVALID_STREAM` is returned if the stream is not valid.

Example: the following function destroys a stream:

```
func free_stream(stream: std::audio::AudioStream): Void! {
    return try std::audio::destroy_stream(stream);
}
```

## Low-Level Native Threads

The `std::thread` module provides direct access to the operating system's native threads. Most programs should use the language-level concurrency primitives — `routine`, `async`, and `chan` — which provide safe, structured concurrency. The functions in this module are provided for programs that must interoperate with native threads created outside the language runtime or that require capabilities not exposed by the higher-level primitives.

### Types

```
comptime ThreadHandle = &ThreadHandleData;
```

The `ThreadHandle` type is opaque. The `ThreadHandleData` type is likewise opaque and is not part of the public interface. A `ThreadHandle` is passed by value and does not require explicit release: the thread is reaped by the operating system when it terminates, and the last handle to a thread is released when it goes out of scope.

### Functions

#### `std::thread::spawn`

Signature: `std::thread::spawn(func()) -> ThreadHandle!`

Creates a new native thread that runs the given function.

Parameters: `func` is the function to run, of type `func(): Void`.

Returns: a handle to the new thread.

Errors: `std::thread::ERR_SPAWN` is returned if the thread cannot be created.

Example: the following function creates a native thread:

```
func launch_worker(): std::thread::ThreadHandle! {
    return try std::thread::spawn(worker);
}
```

#### `std::thread::join`

Signature: `std::thread::join(thread: ThreadHandle) -> Void!`

Waits for the given thread to finish.

Parameters: `thread` is the handle to the thread.

Returns: a `Void` value on success.

Errors: `std::thread::ERR_INVALID_THREAD` is returned if the handle is not valid.

Example: the following function waits for a thread:

```
func wait_for(thread: std::thread::ThreadHandle): Void! {
    return try std::thread::join(thread);
}
```

#### `std::thread::yield`

Signature: `std::thread::yield() -> Void!`

Yields the current thread's remaining time slice to the operating system, allowing other threads to run.

Parameters: none.

Returns: a `Void` value on success.

Errors: `std::thread::ERR_IO` is returned if the yield operation fails.

Example: the following function yields the CPU:

```
func give_up(): Void! {
    return try std::thread::yield();
}
```

#### `std::thread::current`

Signature: `std::thread::current() -> ThreadHandle!`

Returns a handle to the current thread.

Parameters: none.

Returns: a handle to the current thread.

Errors: `std::thread::ERR_IO` is returned if the handle cannot be obtained.

Example: the following function obtains the current thread:

```
func this_thread(): std::thread::ThreadHandle! {
    return try std::thread::current();
}
```

## Synchronisation Primitives

The `std::sync` module provides mutexes, read-write locks, semaphores, condition variables, and atomic operations. These primitives are intended for use with native threads created by `std::thread::spawn`; programs that use the language-level concurrency primitives communicate through channels instead.

### Types

```
comptime Mutex = &MutexHandle;
comptime RwLock = &RwLockHandle;
comptime Semaphore = &SemaphoreHandle;
comptime CondVar = &CondVarHandle;
comptime AtomicU32 = &AtomicU32Handle;
```

The types of this module are opaque handles that refer to synchronisation objects.

### Mutex Functions

#### `std::sync::mutex_create`

Signature: `std::sync::mutex_create() -> Mutex!`

Creates a new mutex.

Parameters: none.

Returns: a handle to the mutex.

Errors: `std::sync::ERR_ALLOC` is returned if the mutex cannot be created.

Example: the following function creates a mutex:

```
func make_mutex(): std::sync::Mutex! {
    return try std::sync::mutex_create();
}
```

#### `std::sync::mutex_lock`

Signature: `std::sync::mutex_lock(mutex: Mutex) -> Void!`

Acquires the mutex, blocking if it is held by another thread.

Parameters: `mutex` is the mutex.

Returns: a `Void` value on success.

Errors: `std::sync::ERR_INVALID_MUTEX` is returned if the handle is not valid.

Example: the following function acquires a mutex:

```
func enter(m: std::sync::Mutex): Void! {
    return try std::sync::mutex_lock(m);
}
```

#### `std::sync::mutex_try_lock`

Signature: `std::sync::mutex_try_lock(mutex: Mutex) -> Bool`

Attempts to acquire the mutex without blocking. Returns `true` if the mutex was acquired and `false` otherwise.

Parameters: `mutex` is the mutex.

Returns: `true` if the mutex was acquired.

Example: the following function tries to acquire a mutex:

```
func try_enter(m: std::sync::Mutex): Bool {
    return std::sync::mutex_try_lock(m);
}
```

#### `std::sync::mutex_unlock`

Signature: `std::sync::mutex_unlock(mutex: Mutex) -> Void!`

Releases the mutex.

Parameters: `mutex` is the mutex.

Returns: a `Void` value on success.

Errors: `std::sync::ERR_INVALID_MUTEX` is returned if the handle is not valid.

Example: the following function releases a mutex:

```
func leave(m: std::sync::Mutex): Void! {
    return try std::sync::mutex_unlock(m);
}
```

#### `std::sync::mutex_destroy`

Signature: `std::sync::mutex_destroy(mutex: Mutex) -> Void!`

Destroys the mutex.

Parameters: `mutex` is the mutex.

Returns: a `Void` value on success.

Errors: `std::sync::ERR_INVALID_MUTEX` is returned if the handle is not valid.

Example: the following function destroys a mutex:

```
func free_mutex(m: std::sync::Mutex): Void! {
    return try std::sync::mutex_destroy(m);
}
```

### Atomic Operations

The module provides atomic load, store, add, exchange, and compare-and-exchange operations for the integer types `UInt8`, `UInt16`, `UInt32`, `UInt64`, `Int8`, `Int16`, `Int32`, and `Int64`. The functions follow a naming pattern in which the type suffix is appended to the operation name: for the 32-bit unsigned integer, the operations are `atomic_load_u32`, `atomic_store_u32`, `atomic_add_u32`, `atomic_exchange_u32`, and `atomic_compare_exchange_u32`; for the 64-bit unsigned integer, they are `atomic_load_u64`, `atomic_store_u64`, `atomic_add_u64`, `atomic_exchange_u64`, and `atomic_compare_exchange_u64`; and so on for the remaining types, with `i8`, `i16`, `i32`, `i64` used as the suffixes for the signed types. The signatures for the 32-bit unsigned integer are given here; the other types follow the same pattern with the type name and suffix substituted.

- `std::sync::atomic_load_u32(ptr: &UInt32) -> UInt32` loads the value at `ptr` atomically.
- `std::sync::atomic_store_u32(ptr: &UInt32, value: UInt32) -> Void` stores `value` at `ptr` atomically.
- `std::sync::atomic_add_u32(ptr: &UInt32, delta: UInt32) -> UInt32` adds `delta` to the value at `ptr` and returns the previous value.
- `std::sync::atomic_exchange_u32(ptr: &UInt32, value: UInt32) -> UInt32` replaces the value at `ptr` with `value` and returns the previous value.
- `std::sync::atomic_compare_exchange_u32(ptr: &UInt32, expected: UInt32, desired: UInt32) -> Bool` replaces the value at `ptr` with `desired` if the current value equals `expected`, and returns whether the exchange succeeded.

Example: the following function increments an atomic counter:

```
func bump(counter: &UInt32): UInt32 {
    return std::sync::atomic_add_u32(counter, 1);
}
```

## Compression

The `std::compression` module provides functions for compressing and decompressing data using the zlib and gzip formats.

### Functions

#### `std::compression::deflate`

Signature: `std::compression::deflate(data: Char[], level: Int32) -> Char[]!`

Compresses the given data using the zlib format. The `level` parameter selects the compression level, from 0 (no compression) to 9 (maximum compression).

Parameters: `data` is the data to compress; `level` is the compression level.

Returns: the compressed data.

Errors: `std::compression::ERR_COMPRESS` is returned if the compression fails. `std::compression::ERR_INVALID_LEVEL` is returned if the level is outside the valid range.

Example: the following function compresses a buffer:

```
func compress(data: Char[]): Char[]! {
    return try std::compression::deflate(data, 6);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::compression::inflate`

Signature: `std::compression::inflate(data: Char[]) -> Char[]!`

Decompresses data that was compressed with the zlib format.

Parameters: `data` is the compressed data.

Returns: the decompressed data.

Errors: `std::compression::ERR_DECOMPRESS` is returned if the data is not valid zlib data.

Example: the following function decompresses a buffer:

```
func decompress(data: Char[]): Char[]! {
    return try std::compression::inflate(data);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::compression::gzip`

Signature: `std::compression::gzip(data: Char[]) -> Char[]!`

Compresses the given data using the gzip format.

Parameters: `data` is the data to compress.

Returns: the compressed data.

Errors: `std::compression::ERR_COMPRESS` is returned if the compression fails.

Example: the following function gzips a buffer:

```
func gzip_data(data: Char[]): Char[]! {
    return try std::compression::gzip(data);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

#### `std::compression::gunzip`

Signature: `std::compression::gunzip(data: Char[]) -> Char[]!`

Decompresses data that was compressed with the gzip format.

Parameters: `data` is the compressed data.

Returns: the decompressed data.

Errors: `std::compression::ERR_DECOMPRESS` is returned if the data is not valid gzip data.

Example: the following function gunzips a buffer:

```
func gunzip_data(data: Char[]): Char[]! {
    return try std::compression::gunzip(data);
}
```

Ownership: the caller owns the returned string and must release it with `free`.

## Terminal Control

The `std::terminal` module provides functions for controlling the terminal in which the program is running. These functions are available on Unix-like systems and are partially available on Windows.

### Functions

#### `std::terminal::set_color`

Signature: `std::terminal::set_color(foreground: Int32, background: Int32) -> Void!`

Sets the foreground and background colours of the terminal. Colour codes 0 through 7 select the standard colours, and codes 8 through 15 select the bright variants.

Parameters: `foreground` is the foreground colour; `background` is the background colour.

Returns: a `Void` value on success.

Errors: `std::terminal::ERR_NOT_A_TERMINAL` is returned if the output is not a terminal.

Example: the following function prints green text on a black background:

```
func print_green(): Void! {
    return try std::terminal::set_color(2, 0);
}
```

#### `std::terminal::reset_color`

Signature: `std::terminal::reset_color() -> Void!`

Resets the terminal's colours to their defaults.

Parameters: none.

Returns: a `Void` value on success.

Errors: `std::terminal::ERR_NOT_A_TERMINAL` is returned if the output is not a terminal.

Example: the following function resets the colours:

```
func normal(): Void! {
    return try std::terminal::reset_color();
}
```

#### `std::terminal::clear_screen`

Signature: `std::terminal::clear_screen() -> Void!`

Clears the entire terminal screen and moves the cursor to the top left corner.

Parameters: none.

Returns: a `Void` value on success.

Errors: `std::terminal::ERR_NOT_A_TERMINAL` is returned if the output is not a terminal.

Example: the following function clears the screen:

```
func wipe(): Void! {
    return try std::terminal::clear_screen();
}
```

#### `std::terminal::move_cursor`

Signature: `std::terminal::move_cursor(x: Int32, y: Int32) -> Void!`

Moves the cursor to the given position. The position is one-based: the top-left corner is (1, 1).

Parameters: `x` is the column; `y` is the row.

Returns: a `Void` value on success.

Errors: `std::terminal::ERR_NOT_A_TERMINAL` is returned if the output is not a terminal.

Example: the following function moves the cursor to the top left:

```
func home(): Void! {
    return try std::terminal::move_cursor(1, 1);
}
```

#### `std::terminal::get_size`

Signature: `std::terminal::get_size() -> (Int32, Int32)!`

Returns the size of the terminal in columns and lines.

Parameters: none.

Returns: a tuple containing the number of columns and the number of lines.

Errors: `std::terminal::ERR_NOT_A_TERMINAL` is returned if the output is not a terminal.

Example: the following function reports the terminal size:

```
func report_size(): Void! {
    let (cols, rows) = try std::terminal::get_size();
    try std::inout::println("Terminal: {cols}x{rows}");
}
```

#### `std::terminal::enable_raw_mode`

Signature: `std::terminal::enable_raw_mode() -> Void!`

Enables raw input mode, in which input is delivered character by character and is not echoed by the terminal.

Parameters: none.

Returns: a `Void` value on success.

Errors: `std::terminal::ERR_NOT_A_TERMINAL` is returned if the input is not a terminal. `std::terminal::ERR_UNSUPPORTED` is returned if the platform does not support raw mode.

Example: the following function enables raw mode:

```
func raw(): Void! {
    return try std::terminal::enable_raw_mode();
}
```

#### `std::terminal::disable_raw_mode`

Signature: `std::terminal::disable_raw_mode() -> Void!`

Disables raw input mode and restores the previous mode.

Parameters: none.

Returns: a `Void` value on success.

Errors: `std::terminal::ERR_NOT_A_TERMINAL` is returned if the input is not a terminal.

Example: the following function disables raw mode:

```
func cooked(): Void! {
    return try std::terminal::disable_raw_mode();
}
```

## Postscript

The standard library follows two conventions throughout. The first is the resource management convention: every function that acquires a resource returns a handle, and a corresponding function releases it. The `create` and `destroy` pairs, the `open` and `close` pairs, and the `load` and `destroy` pairs are all instances of this pattern. Programs are expected to schedule the release of a resource with a `defer` statement placed immediately after the acquisition, so that the resource is released regardless of how the surrounding function exits.

The second is the error handling convention: every function that can fail returns a type suffixed with `!`, and the error value is an integer. The library does not use exceptions, because exceptions introduce control-flow paths that are invisible in the source and that complicate the reasoning about resource lifetimes. An integer error code is visible in the type of the function, is easy to compare against the documented constants, and does not require a separate mechanism for unwinding the stack.

The `std::thread` module is deliberately low-level. It exposes the operating system's threads directly, and it expects the program to manage the synchronisation of shared state with the primitives in `std::sync`. Most programs should not use these modules directly; the language-level concurrency primitives, `routine`, `async`, and `chan`, provide a safer and more structured alternative in which state is not shared and communication is explicit. The low-level modules exist for the programs that need to interoperate with code that was not written in Paxsy, or that must use operating system facilities that the higher-level primitives do not expose.