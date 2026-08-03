## Paxsy Standard Library Documentation

This document defines the modules, types, and functions provided by the Paxsy standard library. It is the authoritative reference for all library APIs. The library is designed to be modular, minimal, and self‑contained, providing essential building blocks for system and application programming while leaving specialised functionality to external packages.

All library entities are accessed via the `std::` namespace. For example, to print to the console, use `std::inout::println`. While you may use `use std::inout;` to shorten names, this documentation uses fully qualified names for clarity.

---

## Overview of Modules

| Module            | Responsibility                                              | Dependencies         | Platform         |
| ----------------- | ----------------------------------------------------------- | -------------------- | ---------------- |
| `std::inout`      | Console input/output (stdin, stdout, stderr)                | –                    | All              |
| `std::string`     | String manipulation (length, search, split, trim, etc.)     | `std::unicode` (opt) | All              |
| `std::unicode`    | Unicode and encoding (UTF‑8/‑16/‑32, normalization)         | –                    | All              |
| `std::array`      | Dynamic arrays (create, append, resize, slice)              | –                    | All              |
| `std::mem`        | Low‑level memory operations (copy, move, set, compare)      | –                    | All              |
| `std::math`       | Basic mathematical functions, constants, and vector/matrix  | –                    | All              |
| `std::random`     | Pseudo‑random number generators and distributions           | –                    | All              |
| `std::regex`      | Regular expression matching and replacement                 | `std::string`        | All              |
| `std::time`       | Wall‑clock time and sleeping                                | `std::sys`           | All              |
| `std::clock`      | High‑resolution monotonic timers for measurements           | –                    | All              |
| `std::file`       | File operations (open, read, write, metadata, remove)       | `std::path` (opt)    | All              |
| `std::path`       | Path manipulation (join, normalize, extension, etc.)        | –                    | All              |
| `std::dir`        | Directory operations (create, remove, list, iterate)        | `std::path`          | All              |
| `std::sys`        | System calls and process control (exit, getpid)             | –                    | All              |
| `std::env`        | Environment variables and command‑line arguments            | –                    | All              |
| `std::process`    | Spawning and controlling child processes                    | `std::sys`           | All (native)     |
| `std::net`        | Low‑level networking (sockets, TCP, UDP, DNS)               | –                    | All (native)     |
| `std::http`       | HTTP client and server                                      | `std::net`, `std::url`, `std::string` | All (native) |
| `std::url`        | URL parsing, serialisation, percent‑encoding                | `std::string`        | All              |
| `std::json`       | JSON parsing and serialisation                              | `std::string`, `std::array` | All          |
| `std::serialize`  | Binary serialisation (encode/decode)                        | `std::mem`           | All              |
| `std::hash`       | Fast non‑cryptographic hashing (CRC32, etc.)                | –                    | All              |
| `std::crypto`     | Cryptographic primitives (SHA‑256, HMAC, secure random)     | `std::hash` (opt)    | All              |
| `std::db`         | Database connectivity (connections, transactions)           | –                    | All (abstract)   |
| `std::log`        | Application logging (levels, sinks)                         | `std::inout` (opt)   | All              |
| `std::window`     | Desktop window creation and management                      | –                    | Native (GUI)     |
| `std::input`      | User input (keyboard, mouse, gamepad)                       | `std::window`        | Native (GUI)     |
| `std::graphics`   | 2D/3D rendering (buffers, shaders, pipelines)               | `std::window`, `std::image` | Native (GPU) |
| `std::image`      | Image loading, saving, pixel manipulation                   | –                    | All (native)     |
| `std::audio`      | Audio playback and streaming                                | –                    | Native (audio)   |
| `std::thread`     | Native OS threads (low‑level)                               | `std::sync`          | All (native)     |
| `std::sync`       | Synchronisation primitives (mutex, rwlock, atomics)         | –                    | All (native)     |
| `std::compression`| Data compression/decompression (zlib, etc.)                 | –                    | All              |
| `std::terminal`   | Advanced terminal control (colors, cursor, raw mode)        | `std::inout`         | Unix-like (partial Windows) |

**Status meanings:**
- **All** – platform-independent implementation.
- **Native** – relies on OS-specific services; implementation must be provided per platform, but API is consistent.
- **Abstract** – database drivers are external; API is consistent.

**Note**: Modules marked "Native" may not be available on all platforms; functions will return an appropriate error if the underlying feature is unsupported.

---

## Error Handling in the Standard Library

Functions that may fail return a type suffixed with `!` (e.g., `Int32!`). The error value is an integer code. The library does not define a global error enumeration but instead defines module-specific constants for common error codes. For example, `std::file::ERR_NOT_FOUND` and `std::file::ERR_ACCESS_DENIED`. When a function returns an error, you can use `try` to propagate it or `catch` to handle it. The error codes are documented per function where possible. If a function can fail for multiple reasons, the possible error codes are listed.

**Example**:
```paxsy
let file = try std::file::open("data.txt") catch |e| {
    if e == std::file::ERR_NOT_FOUND {
        // create file
    } else {
        return error e;
    }
};
```

---

## Core Modules

### Module: `std::inout`

Console I/O – reading from standard input and writing to standard output/error.

**Functions**

#### `std::inout::print(message: Char[]) -> Void!`

Writes a string to stdout without a trailing newline. Returns an error on write failure.

- **Parameters**: `message` – the string to write.
- **Returns**: `Void` on success, error otherwise.
- **Errors**: `std::inout::ERR_WRITE` – write failure.

#### `std::inout::println(message: Char[]) -> Void!`

Writes a string to stdout followed by a newline. Returns an error on failure.

#### `std::inout::readln() -> Char[]!`

Reads a line from stdin (up to newline) and returns it as a `Char[]` (without the newline). Returns an error on EOF or other failure.

- **Errors**: `std::inout::ERR_EOF` (end of file), `std::inout::ERR_READ` (read failure).

#### `std::inout::read() -> Char[]!`

Reads all available input until EOF and returns it as a `Char[]`. Returns an error on failure.

**Example**:
```paxsy
func main(): Void {
    try std::inout::println("Enter your name:");
    let name = try std::inout::readln();
    try std::inout::println("Hello, {name}");
}
```

---

### Module: `std::string`

String manipulation utilities. All functions operate on null‑terminated `Char[]` arrays (UTF‑8 code units). Unless noted, they are pure and do not modify the input.

**Functions**

#### `std::string::length(s: Char[]) -> Int32`

Returns the number of characters (code units) in the string, excluding the null terminator.

#### `std::string::compare(a: Char[], b: Char[]) -> Int32`

Lexicographically compares two strings. Returns 0 if equal, negative if `a < b`, positive if `a > b`.

#### `std::string::search(haystack: Char[], needle: Char[]) -> Int32!`

Returns the index of the first occurrence of `needle` in `haystack`, or `-1` if not found. Returns an error if either string is invalid (e.g., contains invalid UTF‑8 sequences).

#### `std::string::substring(s: Char[], start: Int32, end: Int32) -> Char[]!`

Returns a new string containing the characters from `start` (inclusive) to `end` (exclusive). Indices are 0‑based. Returns an error if indices are out of range or invalid.

#### `std::string::split(s: Char[], delimiter: Char) -> Char[][]`

Splits `s` into an array of substrings separated by `delimiter`. The delimiter is not included in the resulting strings. Returns an empty array if `s` is empty.

#### `std::string::trim(s: Char[]) -> Char[]`

Removes leading and trailing whitespace (space, tab, newline, carriage return) from `s`. Returns a new string.

#### `std::string::replace(s: Char[], old: Char[], new: Char[]) -> Char[]!`

Replaces all non-overlapping occurrences of `old` with `new` in `s`. Returns the new string. Returns an error if any argument is invalid.

#### `std::string::starts_with(s: Char[], prefix: Char[]) -> Bool`

Returns `true` if `s` begins with `prefix`.

#### `std::string::ends_with(s: Char[], suffix: Char[]) -> Bool`

Returns `true` if `s` ends with `suffix`.

#### `std::string::to_upper(s: Char[]) -> Char[]!`

Converts all characters in `s` to uppercase (using Unicode case mapping). Returns the new string, or error on invalid input.

#### `std::string::to_lower(s: Char[]) -> Char[]!`

Converts to lowercase.

#### `std::string::parse_int(s: Char[]) -> Int64!`

Parses a signed integer from a decimal string. Returns the integer or an error if parsing fails.

- **Errors**: `std::string::ERR_INVALID_INT` – malformed number or overflow.

#### `std::string::parse_uint(s: Char[]) -> UInt64!`

Parses an unsigned integer.

#### `std::string::parse_real(s: Char[]) -> Real64!`

Parses a floating‑point number. Returns error on invalid format.

#### `std::string::format_int(value: Int64) -> Char[]!`

Converts an integer to its decimal string representation.

#### `std::string::format_real(value: Real64) -> Char[]!`

Converts a floating‑point number to a decimal string.

**Example**:
```paxsy
func main(): Void {
    let text = "  Hello, World!  ";
    let trimmed = std::string::trim(text);
    try std::inout::println(trimmed);          // "Hello, World!"
    let parts = std::string::split(trimmed, ',');
    try std::inout::println(parts[0]);         // "Hello"
    let upper = std::string::to_upper(trimmed);
    try std::inout::println(upper);            // "HELLO, WORLD!"
}
```

---

### Module: `std::unicode`

Unicode processing and codec operations. All functions return errors on invalid input.

**Types**

```paxsy
comptime CodePoint = UInt32;
```
Represents a Unicode code point.

**Functions**

#### `std::unicode::utf8_to_utf16(src: Char[]) -> UTF16[]!`

Converts a UTF‑8 string (`Char[]`) to a UTF‑16 code unit array. Returns an error if `src` contains invalid UTF‑8.

#### `std::unicode::utf8_to_utf32(src: Char[]) -> UTF32[]!`

Converts to UTF‑32.

#### `std::unicode::utf16_to_utf8(src: UTF16[]) -> Char[]!`

Converts a UTF‑16 array to UTF‑8.

#### `std::unicode::utf32_to_utf8(src: UTF32[]) -> Char[]!`

Converts UTF‑32 to UTF‑8.

#### `std::unicode::normalize_nfc(src: Char[]) -> Char[]!`

Normalizes a UTF‑8 string to Unicode Normalization Form C (canonical composition).

#### `std::unicode::normalize_nfd(src: Char[]) -> Char[]!`

Normalizes to Normalization Form D (canonical decomposition).

#### `std::unicode::char_class(cp: CodePoint) -> UInt8!`

Returns a bitmask of character categories (letter, digit, space, punctuation, etc.) for the given code point. Returns an error if `cp` is invalid.

- **Bit values** (defined constants in `std::unicode`):
  - `CLASS_LETTER = 0x01`
  - `CLASS_DIGIT = 0x02`
  - `CLASS_SPACE = 0x04`
  - `CLASS_PUNCT = 0x08`
  - etc.

#### `std::unicode::to_upper_cp(cp: CodePoint) -> CodePoint!`

Returns the uppercase mapping of a code point. Returns the same code point if no mapping exists.

#### `std::unicode::to_lower_cp(cp: CodePoint) -> CodePoint!`

Returns lowercase mapping.

**Example**:
```paxsy
func main(): Void {
    let utf8 = "é";
    let utf16 = try std::unicode::utf8_to_utf16(utf8);
    // utf16[0] == 0x00E9
    try std::inout::println("UTF‑16 code unit: {utf16[0]}");
}
```

---

### Module: `std::array`

Dynamic arrays (heap‑allocated, resizeable). A dynamic array is represented as a pointer `&T` to the first element. The metadata (size, capacity) is stored internally by the allocator. All functions that modify the array return a possibly new pointer (due to reallocation). The old pointer must not be used after reallocation.

**Functions**

#### `std::array::create<T>(size: Int32, type: T) -> &T!`

Allocates a heap array of `size` uninitialised elements of type `T`. Returns a pointer to the first element, or an error on allocation failure.

- **Ownership**: The caller owns the pointer and must free it with `free` when done.
- **Errors**: `std::array::ERR_ALLOC` – allocation failed.

#### `std::array::length<T>(arr: &T) -> Int32!`

Returns the number of elements in the dynamic array. Valid only for arrays created with `std::array::create`. Returns an error if `arr` is `null` or not a valid array pointer.

#### `std::array::append<T>(arr: &T, value: T) -> &T!`

Appends `value` to the array, reallocating if necessary. Returns the new pointer to the array. The old pointer must be discarded. Returns an error on allocation failure.

#### `std::array::resize<T>(arr: &T, new_size: Int32) -> &T!`

Changes the size to `new_size`. If larger, new elements are uninitialised. Returns the new pointer. On error, the original array remains unchanged.

#### `std::array::reserve<T>(arr: &T, capacity: Int32) -> &T!`

Ensures the capacity is at least `capacity`. Returns the new pointer; may reallocate.

#### `std::array::insert<T>(arr: &T, index: Int32, value: T) -> &T!`

Inserts `value` at position `index`, shifting elements to the right. Index must be between 0 and length (inclusive). Returns the new pointer.

#### `std::array::remove<T>(arr: &T, index: Int32) -> &T!`

Removes the element at `index`, shifting elements left. Returns the new pointer (reallocation may occur).

#### `std::array::slice<T>(arr: &T, start: Int32, end: Int32) -> &T!`

Returns a new heap array containing copies of elements from `start` (inclusive) to `end` (exclusive). Returns an error on invalid indices or allocation failure.

#### `std::array::clear<T>(arr: &T) -> &T!`

Removes all elements, setting size to 0. Does not free memory; returns the same pointer.

**Example**:
```paxsy
func main(): Void {
    let arr = try std::array::create(0, Int32);
    defer free arr;   // remember to free
    arr = try std::array::append(arr, 10);
    arr = try std::array::append(arr, 20);
    arr = try std::array::append(arr, 30);
    try std::inout::println("Length: {try std::array::length(arr)}");  // 3
    arr = try std::array::remove(arr, 1);                     // remove 20
    for 0..std::array::length(arr)-1 |i| {
        try std::inout::println("{arr[i]}");
    }
}
```

---

### Module: `std::mem`

Low‑level memory operations, complementing the built‑in `alloc`/`free`.

**Functions**

#### `std::mem::copy(dest: &Char, src: &Char, count: Int32) -> Void!`

Copies `count` bytes from `src` to `dest`. Regions must not overlap. Returns an error if pointers are invalid.

#### `std::mem::move(dest: &Char, src: &Char, count: Int32) -> Void!`

Copies `count` bytes, handling overlapping regions.

#### `std::mem::set(ptr: &Char, value: Char, count: Int32) -> Void!`

Fills `count` bytes with `value`.

#### `std::mem::compare(a: &Char, b: &Char, count: Int32) -> Int32!`

Compares two memory blocks. Returns 0 if equal, negative if `a < b`, positive if `a > b`. Returns error on invalid pointers.

**Example**:
```paxsy
let src[4]: Char = [65, 66, 67, 0];
let dest[8]: Char;
try std::mem::copy(&dest[0], &src[0], 4);
try std::inout::println(dest);  // "ABC"
```

---

### Module: `std::math`

Basic mathematical functions, constants, and vector/matrix types for 2D/3D.

**Constants**

```paxsy
comptime PI = 3.14159265358979323846;
comptime E = 2.71828182845904523536;
```

**Types**

#### `Vec2`, `Vec3`, `Vec4`

Structures representing 2D, 3D, and 4D vectors. Fields: `x, y, z, w` (with appropriate presence). They are defined as:

```paxsy
comptime Vec2 = Struct [ x: Real64, y: Real64 ];
comptime Vec3 = Struct [ x: Real64, y: Real64, z: Real64 ];
comptime Vec4 = Struct [ x: Real64, y: Real64, z: Real64, w: Real64 ];
```

#### `Mat3`, `Mat4`

Square matrices stored as array of rows (row-major). `Mat3` is an array of 3 `Vec3`, `Mat4` is array of 4 `Vec4`.

```paxsy
comptime Mat3 = Struct [ m0: Vec3, m1: Vec3, m2: Vec3 ];
comptime Mat4 = Struct [ m0: Vec4, m1: Vec4, m2: Vec4, m3: Vec4 ];
```

#### `Quat` (Quaternion)

```paxsy
comptime Quat = Struct [ x: Real64, y: Real64, z: Real64, w: Real64 ];
```

**Constructors and Operations**

All constructors return the respective type. Operations are pure.

- `std::math::vec2(x, y) -> Vec2`
- `std::math::vec3(x, y, z) -> Vec3`
- `std::math::vec4(x, y, z, w) -> Vec4`
- `std::math::mat3(m00, m01, m02, m10, m11, m12, m20, m21, m22) -> Mat3`
- `std::math::mat4(m00..m33) -> Mat4` (16 arguments)
- `std::math::quat(x, y, z, w) -> Quat`
- `std::math::identity_mat3() -> Mat3`
- `std::math::identity_mat4() -> Mat4`
- `std::math::dot(a: Vec3, b: Vec3) -> Real64` (also for Vec2, Vec4)
- `std::math::cross(a: Vec3, b: Vec3) -> Vec3`
- `std::math::normalize(v: Vec3) -> Vec3` (also Vec2, Vec4; returns zero vector if length is zero)
- `std::math::length(v: Vec3) -> Real64`
- `std::math::distance(a: Vec3, b: Vec3) -> Real64`

Matrix operations:
- `std::math::mul(a: Mat4, b: Mat4) -> Mat4`
- `std::math::mul_vec3(m: Mat4, v: Vec3) -> Vec3` (treats v as (x,y,z,1))
- `std::math::mul_vec4(m: Mat4, v: Vec4) -> Vec4`
- `std::math::transpose(m: Mat4) -> Mat4`
- `std::math::inverse(m: Mat4) -> Mat4!` (returns error if singular)

Transformation functions:
- `std::math::translate(offset: Vec3) -> Mat4`
- `std::math::rotate(angle: Real64, axis: Vec3) -> Mat4` (angle in radians)
- `std::math::scale(factor: Vec3) -> Mat4`

Camera/projection:
- `std::math::perspective(fov: Real64, aspect: Real64, near: Real64, far: Real64) -> Mat4` (fov in radians)
- `std::math::orthographic(left, right, bottom, top, near, far) -> Mat4`
- `std::math::look_at(eye: Vec3, center: Vec3, up: Vec3) -> Mat4`

Quaternion operations:
- `std::math::quat_from_axis_angle(axis: Vec3, angle: Real64) -> Quat`
- `std::math::quat_normalize(q: Quat) -> Quat`
- `std::math::quat_mul(a: Quat, b: Quat) -> Quat`
- `std::math::quat_to_mat4(q: Quat) -> Mat4`

**Scalar Functions**

All the original scalar functions remain (abs, fabs, min, max, sqrt, pow, sin, cos, tan, asin, acos, atan, atan2, floor, ceil, round, log, log10, exp). They now return `!` where appropriate (e.g., sqrt on negative).

**Example**:
```paxsy
func main(): Void {
    let m = std::math::identity_mat4();
    let t = std::math::translate(std::math::vec3(1, 2, 3));
    let model = std::math::mul(t, m);
    let view = std::math::look_at(
        std::math::vec3(0, 0, 5),
        std::math::vec3(0, 0, 0),
        std::math::vec3(0, 1, 0)
    );
    // ...
}
```

---

### Module: `std::random`

Pseudo‑random number generators.

**Types**

```paxsy
comptime Rng = Struct [ /* opaque */ ];
```

**Functions**

#### `std::random::new(seed: UInt64) -> Rng`

Creates a new generator with the given seed.

#### `std::random::from_entropy() -> Rng`

Seeds from system entropy (e.g., `/dev/urandom`). May block if insufficient entropy.

#### `std::random::next_u64(rng: &Rng) -> UInt64`

Returns a random 64‑bit unsigned integer.

#### `std::random::next_i64(rng: &Rng, min: Int64, max: Int64) -> Int64`

Returns a random integer in `[min, max]` inclusive. Panics if min > max (in debug mode; otherwise undefined).

#### `std::random::next_real(rng: &Rng) -> Real64`

Returns a random `Real64` in `[0.0, 1.0)`.

#### `std::random::next_real_range(rng: &Rng, min: Real64, max: Real64) -> Real64`

Returns a random `Real64` in `[min, max)`.

#### `std::random::bytes(rng: &Rng, buffer: &Char, count: Int32) -> Void!`

Fills `buffer` with `count` random bytes. Returns error if buffer pointer invalid.

**Example**:
```paxsy
func main(): Void {
    let rng = std::random::from_entropy();
    let n = std::random::next_i64(&rng, 1, 100);
    try std::inout::println("Random number: {n}");
}
```

---

### Module: `std::regex`

Regular expression matching and replacement.

**Types**

```paxsy
comptime Regex = Struct [ /* opaque */ ];
```

**Functions**

#### `std::regex::compile(pattern: Char[]) -> Regex!`

Compiles the pattern into a regex object. Returns an error if the pattern is invalid.

- **Errors**: `std::regex::ERR_INVALID_PATTERN` – syntax error.

#### `std::regex::match(re: &Regex, text: Char[]) -> Bool`

Returns `true` if `text` matches the regex entirely.

#### `std::regex::find(re: &Regex, text: Char[]) -> Int32!`

Returns the start index of the first match in `text`, or `-1` if none.

#### `std::regex::find_all(re: &Regex, text: Char[]) -> (Int32, Int32)[]!`

Returns an array of `(start, end)` pairs for all non‑overlapping matches.

#### `std::regex::replace(re: &Regex, text: Char[], replacement: Char[]) -> Char[]!`

Replaces all matches with `replacement` (which may contain `$1`, `$2`, etc. for capture groups). Returns the new string.

#### `std::regex::split(re: &Regex, text: Char[]) -> Char[][]`

Splits `text` at matches of the regex, returning an array of substrings.

**Example**:
```paxsy
func main(): Void {
    let re = try std::regex::compile("[0-9]+");
    let text = "abc123def456";
    let matches = try std::regex::find_all(&re, text);
    for 0..std::array::length(matches)-1 |i| {
        let (start, end) = matches[i];
        try std::inout::println("Match at {start}-{end}");
    }
}
```

---

## Time Modules

### Module: `std::time`

Wall‑clock time and sleeping.

**Functions**

#### `std::time::now() -> Int64!`

Returns the current timestamp in seconds since the Unix epoch. Returns an error if unavailable.

#### `std::time::sleep(seconds: UInt32) -> Void!`

Suspends the current thread for `seconds` seconds. Returns an error if interrupted.

#### `std::time::sleep_ms(milliseconds: UInt32) -> Void!`

Suspends for `milliseconds` milliseconds.

**Example**:
```paxsy
func main(): Void {
    let t = try std::time::now();
    try std::time::sleep(1);
    let t2 = try std::time::now();
    try std::inout::println("Elapsed: {t2 - t} seconds");
}
```

---

### Module: `std::clock`

High‑precision monotonic clocks for measurements.

**Functions**

#### `std::clock::now() -> UInt64!`

Returns a monotonically increasing timestamp in nanoseconds (or the best available resolution).

#### `std::clock::resolution() -> UInt64!`

Returns the resolution of the clock in nanoseconds.

#### `std::clock::elapsed(start: UInt64, end: UInt64) -> UInt64`

Returns `end - start` in nanoseconds.

**Example**:
```paxsy
func main(): Void {
    let start = try std::clock::now();
    // ... work ...
    let end = try std::clock::now();
    let ns = std::clock::elapsed(start, end);
    try std::inout::println("Work took {ns} ns");
}
```

---

## Filesystem Modules

### Module: `std::file`

File operations. The `File` type is opaque.

**Types**

```paxsy
type File = &FileDescriptor;   // opaque
```

**Constants**

```paxsy
comptime SEEK_SET = 0;
comptime SEEK_CUR = 1;
comptime SEEK_END = 2;
```

Error codes:
- `std::file::ERR_NOT_FOUND`
- `std::file::ERR_ACCESS_DENIED`
- `std::file::ERR_IO`
- `std::file::ERR_IS_DIRECTORY`
- etc.

**Functions**

#### `std::file::open(path: Char[]) -> File!`

Opens a file for reading and writing. Returns a file handle. Error if file does not exist or permission denied.

#### `std::file::create(path: Char[]) -> File!`

Creates a new file (truncating if existing) for reading/writing. Returns error if cannot create.

#### `std::file::close(file: File) -> Void!`

Closes the file handle. Returns error if file is already closed or invalid.

#### `std::file::read(file: File, buffer: &Char, count: Int32) -> Int32!`

Reads up to `count` bytes into `buffer`. Returns the number of bytes actually read (0 at EOF). Returns error on I/O error.

#### `std::file::write(file: File, buffer: &Char, count: Int32) -> Int32!`

Writes `count` bytes from `buffer`. Returns the number of bytes written (may be less than `count`). Returns error on I/O error.

#### `std::file::seek(file: File, offset: Int32, whence: Int32) -> Int32!`

Moves the file pointer. Returns the new absolute offset. Errors on invalid whence or seek beyond file size (implementation-defined).

#### `std::file::read_file(path: Char[]) -> Char[]!`

Reads the entire file content into a `Char[]` (null‑terminated). Returns error if file cannot be opened or read.

#### `std::file::write_file(path: Char[], content: Char[]) -> Void!`

Writes `content` to `path`, overwriting existing content. Returns error on failure.

#### `std::file::size(file: File) -> Int64!`

Returns the size of the file in bytes.

#### `std::file::metadata(path: Char[]) -> FileMetadata!`

Returns metadata (size, permissions, modification time, etc.) of the file. `FileMetadata` is a struct with fields: `size: Int64`, `permissions: UInt32`, `modified: Int64` (timestamp).

#### `std::file::remove(path: Char[]) -> Void!`

Deletes the file at `path`. Returns error on failure (e.g., file not found, permission).

#### `std::file::rename(old_path: Char[], new_path: Char[]) -> Void!`

Renames/moves a file. Returns error on failure.

#### `std::file::truncate(file: File, new_size: Int64) -> Void!`

Truncates the file to `new_size`. Returns error on failure.

#### `std::file::exists(path: Char[]) -> Bool`

Returns `true` if `path` exists and is a regular file (not directory).

**Example**:
```paxsy
func main(): Void {
    let f = try std::file::create("data.txt");
    defer std::file::close(f);
    try std::file::write(f, "Hello, World!", 13);
    try std::file::seek(f, 0, std::file::SEEK_SET);
    let buffer[20]: Char;
    let n = try std::file::read(f, &buffer[0], 20);
    try std::inout::println("Read {n} bytes: {buffer}");
}
```

---

### Module: `std::path`

Path manipulation.

**Functions**

#### `std::path::join(a: Char[], b: Char[]) -> Char[]`

Concatenates two path components using the OS‑specific separator. Returns a new string.

#### `std::path::normalize(path: Char[]) -> Char[]`

Removes `.` and `..` components and redundant separators.

#### `std::path::basename(path: Char[]) -> Char[]`

Returns the final component of the path.

#### `std::path::dirname(path: Char[]) -> Char[]`

Returns the directory part (everything before the final separator).

#### `std::path::extension(path: Char[]) -> Char[]`

Returns the file extension (including the dot), or an empty string if none.

#### `std::path::absolute(path: Char[]) -> Char[]!`

Returns the absolute path of `path` relative to the current working directory. Returns an error if resolution fails.

#### `std::path::relative(base: Char[], path: Char[]) -> Char[]!`

Returns the relative path from `base` to `path`. Returns an error if they are on different drives/roots.

**Example**:
```paxsy
func main(): Void {
    let full = "/home/user/docs/file.txt";
    let name = std::path::basename(full);   // "file.txt"
    let ext = std::path::extension(full);   // ".txt"
    try std::inout::println("Name: {name}, ext: {ext}");
}
```

---

### Module: `std::dir`

Directory operations.

**Types**

```paxsy
type Dir = &Directory;   // opaque
```

**Functions**

#### `std::dir::open(path: Char[]) -> Dir!`

Opens a directory for iteration. Returns error if not a directory or cannot open.

#### `std::dir::close(dir: Dir) -> Void!`

Closes the directory handle.

#### `std::dir::create(path: Char[]) -> Void!`

Creates a new directory. Returns error if path already exists or parent does not exist.

#### `std::dir::create_all(path: Char[]) -> Void!`

Creates the directory and all parent directories as needed. Returns error on failure.

#### `std::dir::remove(path: Char[]) -> Void!`

Removes an empty directory. Returns error if not empty or not a directory.

#### `std::dir::remove_all(path: Char[]) -> Void!`

Removes the directory and all contents recursively. Use with caution.

#### `std::dir::list(path: Char[]) -> Char[][]!`

Returns an array of names of all entries in the directory.

#### `std::dir::iterate(dir: Dir) -> Char[]!`

Returns the next entry name, or an empty string when no more entries. Returns error on failure.

#### `std::dir::exists(path: Char[]) -> Bool`

Returns `true` if `path` is an existing directory.

**Example**:
```paxsy
func main(): Void {
    let entries = try std::dir::list(".");
    for 0..std::array::length(entries)-1 |i| {
        try std::inout::println(entries[i]);
    }
}
```

---

## Operating System Modules

### Module: `std::sys`

System calls and process control.

**Functions**

#### `std::sys::exit(code: Int32) -> Void!`

Terminates the current process with exit code `code`. Does not return. Returns an error only if termination fails (unlikely).

#### `std::sys::getpid() -> Int32!`

Returns the process ID of the current process.

#### `std::sys::sleep(seconds: UInt32) -> Void!`

Wrapper around `std::time::sleep`.

**Example**:
```paxsy
func main(): Void {
    try std::inout::println("PID: {try std::sys::getpid()}");
    try std::sys::exit(0);
}
```

---

### Module: `std::env`

Environment and command‑line arguments.

**Functions**

#### `std::env::args() -> Char[][]!`

Returns the command‑line arguments (including executable path as first element). Returns error if unavailable.

#### `std::env::get_var(name: Char[]) -> Char[]!`

Returns the value of the environment variable `name`. Returns error if variable not set.

#### `std::env::set_var(name: Char[], value: Char[]) -> Void!`

Sets the environment variable. Returns error on failure (e.g., invalid name).

#### `std::env::unset_var(name: Char[]) -> Void!`

Removes the environment variable.

#### `std::env::vars() -> (Char[], Char[])[]!`

Returns an array of tuples `(name, value)` for all environment variables. Returns error if cannot retrieve.

**Example**:
```paxsy
func main(): Void {
    let args = try std::env::args();
    try std::inout::println("Program: {args[0]}");
    let path = try std::env::get_var("PATH");
    try std::inout::println("PATH = {path}");
}
```

---

### Module: `std::process`

Spawning and controlling child processes.

**Types**

```paxsy
type Child = &ChildHandle;   // opaque
```

**Functions**

#### `std::process::spawn(command: Char[], args: Char[][]) -> Child!`

Spawns a new process. Returns a handle to the child.

#### `std::process::wait(child: Child) -> Int32!`

Waits for the child process to terminate. Returns the exit code.

#### `std::process::terminate(child: Child) -> Void!`

Sends a termination signal (SIGTERM on Unix).

#### `std::process::kill(child: Child) -> Void!`

Forcefully kills the child (SIGKILL).

#### `std::process::exit_code(child: Child) -> Int32!`

Returns the exit code of a terminated child, or error if still running.

#### `std::process::stdin(child: Child) -> File!`

Returns a writable `File` for the child's standard input. Must be closed by caller.

#### `std::process::stdout(child: Child) -> File!`

Returns a readable `File` for the child's standard output.

#### `std::process::stderr(child: Child) -> File!`

Returns a readable `File` for the child's standard error.

**Example**:
```paxsy
func main(): Void {
    let child = try std::process::spawn("ls", ["-l"]);
    let out = std::process::stdout(child);
    let buffer[128]: Char;
    let n = try std::file::read(out, &buffer[0], 128);
    try std::inout::println("Output: {buffer}");
    let code = try std::process::wait(child);
    try std::inout::println("Exit code: {code}");
}
```

---

## Networking Modules

### Module: `std::net`

Low‑level networking (sockets, TCP, UDP).

**Types**

```paxsy
type Socket = &SocketHandle;   // opaque
```

**Constants**

- Address families: `AF_INET`, `AF_INET6`.
- Socket types: `SOCK_STREAM`, `SOCK_DGRAM`.
- Error codes: `std::net::ERR_CONN_REFUSED`, `ERR_TIMEOUT`, `ERR_HOST_UNREACHABLE`, etc.

**Functions**

#### `std::net::socket(domain: Int32, type: Int32) -> Socket!`

Creates a new socket.

#### `std::net::close(sock: Socket) -> Void!`

Closes the socket.

#### `std::net::bind(sock: Socket, address: Char[], port: UInt16) -> Void!`

Binds to local address and port.

#### `std::net::listen(sock: Socket, backlog: Int32) -> Void!`

Marks socket as listening.

#### `std::net::accept(sock: Socket) -> (Socket, Char[], UInt16)!`

Accepts an incoming connection, returning new socket, client address, and port.

#### `std::net::connect(sock: Socket, address: Char[], port: UInt16) -> Void!`

Connects to remote.

#### `std::net::send(sock: Socket, buffer: &Char, count: Int32) -> Int32!`

Sends data on connected socket.

#### `std::net::recv(sock: Socket, buffer: &Char, count: Int32) -> Int32!`

Receives data.

#### `std::net::sendto(sock: Socket, buffer: &Char, count: Int32, address: Char[], port: UInt16) -> Int32!`

Sends datagram to specific address (UDP).

#### `std::net::recvfrom(sock: Socket, buffer: &Char, count: Int32) -> (Int32, Char[], UInt16)!`

Receives datagram, returns bytes, sender address, port.

#### `std::net::resolve(hostname: Char[]) -> (Char[], UInt16)[]!`

Performs DNS lookup, returns list of (address, port) pairs (port 0 if not specified).

**Example** (TCP client):
```paxsy
func main(): Void {
    let sock = try std::net::socket(std::net::AF_INET, std::net::SOCK_STREAM);
    defer std::net::close(sock);
    try std::net::connect(sock, "127.0.0.1", 80);
    let msg = "GET / HTTP/1.0\r\n\r\n";
    try std::net::send(sock, &msg[0], std::string::length(msg));
    let buffer[256]: Char;
    let n = try std::net::recv(sock, &buffer[0], 256);
    try std::inout::println("Received {n} bytes");
}
```

---

### Module: `std::http`

HTTP client and server.

**Types**

```paxsy
comptime Request = Struct [
    method: Char[],
    path: Char[],
    headers: Char[][],   // array of "key: value" strings
    body: Char[]
];
comptime Response = Struct [
    status: Int32,
    headers: Char[][],
    body: Char[]
];
```

**Constants**

- `HTTP_200_OK`, `HTTP_404_NOT_FOUND`, `HTTP_500_INTERNAL_ERROR`, etc.

**Functions (client)**

#### `std::http::get(url: Char[]) -> Response!`

Sends GET request.

#### `std::http::post(url: Char[], body: Char[]) -> Response!`

Sends POST.

#### `std::http::request(req: Request) -> Response!`

Sends custom request.

**Functions (server)**

#### `std::http::serve(port: UInt16, handler: Func) -> Void!`

Starts an HTTP server. `handler` is a function of type `func(Request): Response`. The server runs until an error occurs or the process is terminated.

**Example** (client):
```paxsy
func main(): Void {
    let resp = try std::http::get("http://example.com/");
    try std::inout::println("Status: {resp.status}");
    try std::inout::println("Body: {resp.body}");
}
```

---

### Module: `std::url`

URL parsing, serialization, and percent‑encoding.

**Types**

```paxsy
comptime Url = Struct [
    scheme: Char[],
    host: Char[],
    port: UInt16,
    path: Char[],
    query: Char[],
    fragment: Char[]
];
```

**Functions**

#### `std::url::parse(url: Char[]) -> Url!`

Parses a URL.

#### `std::url::serialize(url: &Url) -> Char[]!`

Reconstructs URL.

#### `std::url::encode(data: Char[]) -> Char[]!`

Percent‑encodes a string.

#### `std::url::decode(data: Char[]) -> Char[]!`

Decodes percent‑encoded.

**Example**:
```paxsy
func main(): Void {
    let u = try std::url::parse("https://example.com/path?q=hello%20world#frag");
    try std::inout::println("Host: {u.host}, path: {u.path}");
    let encoded = try std::url::encode("hello world");
    try std::inout::println(encoded);  // "hello%20world"
}
```

---

## Data Formats

### Module: `std::json`

JSON parsing and serialization.

**Types**

```paxsy
comptime JsonValue = Enum [
    Null,
    Bool(Bool),
    Number(Real64),
    String(Char[]),
    Array(&JsonValue[]),
    Object(&(Char[], JsonValue)[])
];
```

**Functions**

#### `std::json::parse(text: Char[]) -> JsonValue!`

Parses JSON into a `JsonValue`.

#### `std::json::serialize(value: &JsonValue) -> Char[]!`

Serializes to compact JSON.

#### `std::json::pretty(value: &JsonValue) -> Char[]!`

Serializes with indentation.

**Helpers** (convenience functions to extract values):
- `std::json::as_bool(v: &JsonValue) -> Bool!`
- `std::json::as_number(v: &JsonValue) -> Real64!`
- `std::json::as_string(v: &JsonValue) -> Char[]!`
- `std::json::as_array(v: &JsonValue) -> &JsonValue[]!`
- `std::json::as_object(v: &JsonValue) -> &(Char[], JsonValue)[]!`

These return errors if the type does not match.

**Example**:
```paxsy
func main(): Void {
    let text = "{\"name\":\"Alice\",\"age\":30}";
    let value = try std::json::parse(text);
    let obj = try std::json::as_object(&value);
    // Find "name" in obj...
    let output = try std::json::pretty(&value);
    try std::inout::println(output);
}
```

---

### Module: `std::serialize`

Binary serialization (platform‑independent, but endianness is host‑native).

**Functions**

#### `std::serialize::size<T>(value: &T) -> Int32!`

Returns bytes needed to serialize `value`. Error if type not serializable.

#### `std::serialize::encode<T>(value: &T, buffer: &Char) -> Int32!`

Serializes into buffer, returns bytes written.

#### `std::serialize::decode<T>(buffer: &Char, count: Int32) -> T!`

Deserializes from buffer.

**Example**:
```paxsy
comptime Point = Struct [ x: Real32, y: Real32 ];

func main(): Void {
    let p: Point = [3.5, 2.1];
    let sz = try std::serialize::size(&p);
    let buf: &Char = alloc none as Char[sz];   // allocate buffer
    defer free buf;
    let written = try std::serialize::encode(&p, buf);
    let p2 = try std::serialize::decode(buf, written);
    try std::inout::println("p2.x = {p2.x}, p2.y = {p2.y}");
}
```

---

## Security Modules

### Module: `std::hash`

Fast non‑cryptographic hashing.

**Functions**

#### `std::hash::crc32(data: Char[]) -> UInt32!`

Computes CRC‑32.

#### `std::hash::adler32(data: Char[]) -> UInt32!`

Computes Adler‑32.

**Example**:
```paxsy
func main(): Void {
    let c = try std::hash::crc32("hello");
    try std::inout::println("CRC32: {c}");
}
```

---

### Module: `std::crypto`

Cryptographic primitives.

**Functions**

#### `std::crypto::sha256(data: Char[]) -> Char[32]!`

Computes SHA‑256 digest.

#### `std::crypto::sha512(data: Char[]) -> Char[64]!`

Computes SHA‑512.

#### `std::crypto::hmac_sha256(key: Char[], data: Char[]) -> Char[32]!`

Computes HMAC‑SHA‑256.

#### `std::crypto::secure_random_bytes(buffer: &Char, count: Int32) -> Void!`

Fills buffer with cryptographically strong random bytes.

**Example**:
```paxsy
func main(): Void {
    let digest = try std::crypto::sha256("Hello");
    try std::inout::println("SHA-256: {digest}");
}
```

---

## Database Module

### Module: `std::db`

Database connectivity (abstract). Actual drivers are external.

**Types**

```paxsy
type Connection = &ConnHandle;
type Transaction = &TxHandle;
type Statement = &StmtHandle;
type ResultSet = &ResultSetHandle;
```

**Functions**

#### `std::db::connect(connection_string: Char[]) -> Connection!`

Establishes connection.

#### `std::db::disconnect(conn: Connection) -> Void!`

Closes connection.

#### `std::db::begin_transaction(conn: Connection) -> Transaction!`

Starts transaction.

#### `std::db::commit(tx: Transaction) -> Void!`

Commits.

#### `std::db::rollback(tx: Transaction) -> Void!`

Rolls back.

#### `std::db::query(tx: Transaction, sql: Char[]) -> ResultSet!`

Executes query and returns result set.

#### `std::db::execute(tx: Transaction, sql: Char[]) -> Int32!`

Executes modification, returns affected rows.

#### `std::db::prepare(tx: Transaction, sql: Char[]) -> Statement!`

Creates prepared statement.

#### `std::db::bind(statement: Statement, params: &Any[]) -> Void!`

Binds parameters (types determined at runtime).

**Example**:
```paxsy
func main(): Void {
    let conn = try std::db::connect("postgresql://localhost/mydb");
    defer std::db::disconnect(conn);
    let tx = try std::db::begin_transaction(conn);
    defer std::db::rollback(tx);
    let rows = try std::db::execute(tx, "INSERT INTO users(name) VALUES('Alice')");
    try std::db::commit(tx);
    try std::inout::println("Inserted {rows} row");
}
```

---

## Logging Module

### Module: `std::log`

Application logging.

**Constants**

```paxsy
comptime LEVEL_DEBUG = 0;
comptime LEVEL_INFO = 1;
comptime LEVEL_WARNING = 2;
comptime LEVEL_ERROR = 3;
comptime LEVEL_FATAL = 4;
```

**Functions**

#### `std::log::set_level(level: Int32) -> Void!`

Sets minimum log level.

#### `std::log::set_output(sink: Func) -> Void!`

Sets custom output function of type `func(level: Int32, message: Char[]): Void!`. Default writes to stderr.

#### `std::log::debug(message: Char[]) -> Void!`

Logs at DEBUG level.

#### `std::log::info(message: Char[]) -> Void!`

#### `std::log::warning(message: Char[]) -> Void!`

#### `std::log::error(message: Char[]) -> Void!`

#### `std::log::fatal(message: Char[]) -> Void!`

Logs at FATAL and calls `std::sys::exit(1)`.

**Example**:
```paxsy
func main(): Void {
    std::log::set_level(std::log::LEVEL_INFO);
    std::log::info("Application started");
}
```

---

## Desktop Graphics Modules

### Module: `std::window`

Desktop window creation and event management.

**Types**

```paxsy
type Win = &WinHandle;   // opaque
```

**Enums**

- `Key`: Enum with values for keyboard keys (e.g., `Key_A`, `Key_1`, `Key_Enter`, `Key_Escape`, `Key_F1`, ...).
- `MouseButton`: `Left`, `Right`, `Middle`, `Button4`, `Button5`.

**Event**

```paxsy
comptime Event = Struct [
    window: Win,
    kind: EventKind
];
```

`EventKind` is an enum (with associated data):
- `Close` – window requested to close.
- `Resize(width: Int32, height: Int32)`
- `KeyDown(key: Key, mods: Modifiers)` (mods: bitmask of Shift, Ctrl, Alt, Super)
- `KeyUp(key: Key, mods: Modifiers)`
- `MouseMove(x: Int32, y: Int32)`
- `MouseButtonDown(button: MouseButton, x: Int32, y: Int32)`
- `MouseButtonUp(button: MouseButton, x: Int32, y: Int32)`
- `MouseWheel(delta: Int32)` (positive = scroll up)
- `FocusGained`
- `FocusLost`

**Functions**

#### `std::window::create(title: Char[], width: Int32, height: Int32) -> Win!`

Creates a new window. Returns handle or error.

#### `std::window::destroy(window: Win) -> Void!`

Destroys the window and releases resources.

#### `std::window::show(window: Win) -> Void!`

Makes window visible.

#### `std::window::hide(window: Win) -> Void!`

Hides window.

#### `std::window::resize(window: Win, width: Int32, height: Int32) -> Void!`

Resizes.

#### `std::window::set_position(window: Win, x: Int32, y: Int32) -> Void!`

Moves window.

#### `std::window::set_title(window: Win, title: Char[]) -> Void!`

Changes title.

#### `std::window::focus(window: Win) -> Void!`

Gives keyboard focus.

#### `std::window::close(window: Win) -> Void!`

Requests window close (generates `Close` event).

#### `std::window::poll_events() -> Event?`

Polls the next pending event for any window. Returns `none` if no event is available. Non‑blocking.

#### `std::window::wait_events() -> Event!`

Blocks until an event is available. Returns error if no windows are open or system error.

**Event Loop Pattern**:
```paxsy
func main(): Void {
    let win = try std::window::create("My App", 800, 600);
    defer std::window::destroy(win);
    std::window::show(win);
    let running: Bool = true;
    while running {
        let ev = std::window::poll_events();
        if ev != none {
            match ev.kind {
                case EventKind::Close { running = false; }
                case EventKind::Resize(w, h) { /* handle resize */ }
                // ...
                else { pass; }
            }
        } else {
            // optionally sleep or yield
            std::thread::yield();
        }
    }
}
```

---

### Module: `std::input`

User input querying.

**Functions**

#### `std::input::is_key_down(window: Win, key: Key) -> Bool`

Returns `true` if key is currently pressed.

#### `std::input::is_mouse_button_down(window: Win, button: MouseButton) -> Bool`

Returns `true` if button is pressed.

#### `std::input::get_mouse_position(window: Win) -> (Int32, Int32)`

Returns current mouse position relative to window.

#### `std::input::set_mouse_position(window: Win, x: Int32, y: Int32) -> Void!`

Moves cursor.

#### `std::input::set_cursor_visible(window: Win, visible: Bool) -> Void!`

Shows/hides cursor.

---

### Module: `std::graphics`

2D/3D rendering API.

**Types**

```paxsy
type GraphicsContext = &ContextHandle;
type Buffer = &BufferHandle;
type Shader = &ShaderHandle;
type Pipeline = &PipelineHandle;
type Texture = &TextureHandle;
type Sampler = &SamplerHandle;
type Mesh = &MeshHandle;
```

**Enums**

- `BufferUsage`: `Static`, `Dynamic`, `Stream`.
- `IndexType`: `UInt16`, `UInt32`.
- `PrimitiveTopology`: `Triangles`, `TriangleStrip`, `Lines`, `Points`.
- `PixelFormat`: `RGBA8`, `RGB8`, `Depth24Stencil8`, etc.
- `ShaderStage`: `Vertex`, `Fragment`, `Compute`.

**Vertex Layout**

```paxsy
comptime VertexAttribute = Struct [
    location: UInt32,
    format: PixelFormat,  // e.g., RGBA8, R32F, R32G32F, R32G32B32F, ...
    offset: UInt32,
];
comptime VertexLayout = Struct [
    attributes: VertexAttribute[],
    stride: UInt32,
];
```

**Functions**

#### `std::graphics::create_context(window: Win) -> GraphicsContext!`

Creates a graphics context for the window.

#### `std::graphics::destroy_context(ctx: GraphicsContext) -> Void!`

Destroys context.

#### `std::graphics::create_buffer(ctx: GraphicsContext, size: Int32, usage: BufferUsage) -> Buffer!`

Creates a GPU buffer (for vertex or index data). Returns handle.

#### `std::graphics::write_buffer(ctx: GraphicsContext, buffer: Buffer, offset: Int32, data: &Char, size: Int32) -> Void!`

Uploads data to buffer at given offset.

#### `std::graphics::map_buffer(ctx: GraphicsContext, buffer: Buffer) -> &Char!`

Maps buffer for CPU write access. Returns pointer to mapped memory. Must call `unmap_buffer` when done.

#### `std::graphics::unmap_buffer(ctx: GraphicsContext, buffer: Buffer) -> Void!`

Unmaps buffer.

#### `std::graphics::destroy_buffer(ctx: GraphicsContext, buffer: Buffer) -> Void!`

Frees buffer.

#### `std::graphics::create_index_buffer(ctx: GraphicsContext, size: Int32, usage: BufferUsage, index_type: IndexType) -> Buffer!`

Creates an index buffer with specified index type.

#### `std::graphics::create_shader(ctx: GraphicsContext, stage: ShaderStage, source: Char[]) -> Shader!`

Compiles a shader. Returns error on compilation failure. The source language is GLSL (or SPIR‑V? Paxsy uses GLSL for simplicity). The actual language may be backend‑specific.

#### `std::graphics::destroy_shader(ctx: GraphicsContext, shader: Shader) -> Void!`

Destroys shader.

#### `std::graphics::create_pipeline(
    ctx: GraphicsContext,
    vertex_shader: Shader,
    fragment_shader: Shader,
    vertex_layout: &VertexLayout,
    topology: PrimitiveTopology,
    rasterizer_state: RasterizerState,
    depth_state: DepthState,
    blend_state: BlendState
) -> Pipeline!`

Creates a render pipeline.

- `RasterizerState`: struct with fields `cull_mode: CullMode` (None, Back, Front), `front_face: FrontFace` (CW, CCW).
- `DepthState`: struct with `depth_test: Bool`, `depth_write: Bool`, `depth_func: CompareFunc` (Less, Equal, LessEqual, etc.).
- `BlendState`: struct with `enabled: Bool`, `src_factor: BlendFactor`, `dst_factor: BlendFactor`.

#### `std::graphics::destroy_pipeline(ctx: GraphicsContext, pipeline: Pipeline) -> Void!`

Destroys pipeline.

#### `std::graphics::create_texture(ctx: GraphicsContext, width: Int32, height: Int32, format: PixelFormat, data: &Char) -> Texture!`

Creates a texture from pixel data. Data must be in the specified format.

#### `std::graphics::create_texture_from_image(ctx: GraphicsContext, image: &Image) -> Texture!`

Converts a `std::image::Image` to a GPU texture.

#### `std::graphics::destroy_texture(ctx: GraphicsContext, texture: Texture) -> Void!`

Destroys texture.

#### `std::graphics::create_sampler(ctx: GraphicsContext, min_filter: Filter, mag_filter: Filter, wrap_u: Wrap, wrap_v: Wrap) -> Sampler!`

Creates a sampler.

- `Filter`: `Nearest`, `Linear`.
- `Wrap`: `Repeat`, `ClampToEdge`, `MirroredRepeat`.

#### `std::graphics::destroy_sampler(ctx: GraphicsContext, sampler: Sampler) -> Void!`

Destroys sampler.

#### `std::graphics::set_uniform(ctx: GraphicsContext, pipeline: Pipeline, name: Char[], value: &Any) -> Void!`

Sets a uniform value. The `value` can be a pointer to a scalar, Vec*, Mat*, Texture, or Sampler. The type must match the shader uniform declaration.

#### `std::graphics::set_viewport(ctx: GraphicsContext, x: Int32, y: Int32, width: Int32, height: Int32) -> Void!`

Sets the viewport.

#### `std::graphics::clear_color(ctx: GraphicsContext, r: Real32, g: Real32, b: Real32, a: Real32) -> Void!`

Clears color buffer.

#### `std::graphics::clear_depth(ctx: GraphicsContext, depth: Real32) -> Void!`

Clears depth buffer (must have depth attachment).

#### `std::graphics::create_mesh(ctx: GraphicsContext, vertex_buffer: Buffer, index_buffer: Buffer, index_count: Int32) -> Mesh!`

Creates a mesh from buffers. `index_buffer` may be `null` for non‑indexed draw; then `index_count` is ignored.

#### `std::graphics::destroy_mesh(ctx: GraphicsContext, mesh: Mesh) -> Void!`

Destroys mesh.

#### `std::graphics::draw(ctx: GraphicsContext, mesh: Mesh, pipeline: Pipeline) -> Void!`

Draws the mesh using the pipeline. The primitive topology is taken from the pipeline.

#### `std::graphics::present(ctx: GraphicsContext) -> Void!`

Swaps buffers and presents the rendered image on screen.

**Complete Example: Rotating Cube**

```paxsy
use std;

comptime Vertex = Struct [
    pos: Vec3,
    color: Vec3,
];

// Define vertex layout
comptime layout = std::graphics::VertexLayout {
    attributes: [
        std::graphics::VertexAttribute { location: 0, format: std::graphics::R32G32B32F, offset: 0 },
        std::graphics::VertexAttribute { location: 1, format: std::graphics::R32G32B32F, offset: 3*4 },
    ],
    stride: 6*4,
};

func main(): Void {
    let win = try std::window::create("Cube", 800, 600);
    defer std::window::destroy(win);
    std::window::show(win);

    let ctx = try std::graphics::create_context(win);
    defer std::graphics::destroy_context(ctx);

    // Compile shaders
    let vs = try std::graphics::create_shader(ctx, std::graphics::Vertex,
        "#version 330\nlayout(location=0) in vec3 pos; layout(location=1) in vec3 color; uniform mat4 modelViewProj; out vec3 vColor; void main() { gl_Position = modelViewProj * vec4(pos,1); vColor = color; }");
    let fs = try std::graphics::create_shader(ctx, std::graphics::Fragment,
        "#version 330\nin vec3 vColor; out vec4 fragColor; void main() { fragColor = vec4(vColor,1); }");
    defer { std::graphics::destroy_shader(ctx, vs); std::graphics::destroy_shader(ctx, fs); }

    // Pipeline with depth test
    let depth_state = std::graphics::DepthState { depth_test: true, depth_write: true, depth_func: std::graphics::Less };
    let rasterizer = std::graphics::RasterizerState { cull_mode: std::graphics::Back, front_face: std::graphics::CCW };
    let blend = std::graphics::BlendState { enabled: false };
    let pipeline = try std::graphics::create_pipeline(ctx, vs, fs, &layout, std::graphics::Triangles, rasterizer, depth_state, blend);
    defer std::graphics::destroy_pipeline(ctx, pipeline);

    // Vertex data for cube (simplified, 8 vertices)
    let vertices: Vertex[8] = [
        [-1,-1,-1, 1,0,0], [ 1,-1,-1, 0,1,0], [ 1, 1,-1, 0,0,1], [-1, 1,-1, 1,1,0],
        [-1,-1, 1, 0,1,1], [ 1,-1, 1, 1,0,1], [ 1, 1, 1, 0,0,0], [-1, 1, 1, 1,1,1]
    ];
    let indices: UInt16[36] = [
        0,1,2, 2,3,0,
        1,5,6, 6,2,1,
        5,4,7, 7,6,5,
        4,0,3, 3,7,4,
        3,2,6, 6,7,3,
        4,5,1, 1,0,4
    ];

    // Create buffers
    let vbuf = try std::graphics::create_buffer(ctx, sizeof(vertices), std::graphics::Static);
    defer std::graphics::destroy_buffer(ctx, vbuf);
    try std::graphics::write_buffer(ctx, vbuf, 0, &vertices[0], sizeof(vertices));

    let ibuf = try std::graphics::create_index_buffer(ctx, sizeof(indices), std::graphics::Static, std::graphics::UInt16);
    defer std::graphics::destroy_buffer(ctx, ibuf);
    try std::graphics::write_buffer(ctx, ibuf, 0, &indices[0], sizeof(indices));

    let mesh = try std::graphics::create_mesh(ctx, vbuf, ibuf, 36);
    defer std::graphics::destroy_mesh(ctx, mesh);

    // Matrices
    let model = std::math::identity_mat4();
    let view = std::math::look_at(std::math::vec3(0,0,5), std::math::vec3(0,0,0), std::math::vec3(0,1,0));
    let proj = std::math::perspective(3.14159/4, 800.0/600.0, 0.1, 100.0);
    let mvp = std::math::mul(proj, std::math::mul(view, model));

    // Main loop
    let angle: Real64 = 0.0;
    while true {
        let ev = std::window::poll_events();
        if ev != none and ev.kind == std::window::EventKind::Close {
            break;
        }
        // Update rotation
        angle += 0.01;
        let rot = std::math::rotate(angle, std::math::vec3(0,1,0));
        let new_model = std::math::mul(rot, model);
        let new_mvp = std::math::mul(proj, std::math::mul(view, new_model));
        std::graphics::set_uniform(ctx, pipeline, "modelViewProj", &new_mvp);

        std::graphics::clear_color(ctx, 0.2, 0.3, 0.3, 1.0);
        std::graphics::clear_depth(ctx, 1.0);
        std::graphics::draw(ctx, mesh, pipeline);
        std::graphics::present(ctx);
        std::thread::yield();
    }
}
```

---

### Module: `std::image`

Image loading, saving, and manipulation.

**Types**

```paxsy
comptime Image = Struct [
    width: Int32,
    height: Int32,
    format: PixelFormat,
    data: &Char   // pointer to pixel data
];
```

`PixelFormat` is an enum with values: `RGBA8`, `RGB8`, `Grayscale8`, etc.

**Functions**

#### `std::image::load(path: Char[]) -> Image!`

Loads image from file (format detected by extension). Returns image object.

#### `std::image::save(image: &Image, path: Char[]) -> Void!`

Saves image to file (format by extension).

#### `std::image::create(width: Int32, height: Int32, format: PixelFormat) -> Image!`

Creates a blank image with uninitialised data.

#### `std::image::create_from_data(width: Int32, height: Int32, format: PixelFormat, data: &Char) -> Image!`

Creates image from existing pixel data (copies the data).

#### `std::image::get_pixel(image: &Image, x: Int32, y: Int32) -> (UInt8, UInt8, UInt8, UInt8)!`

Returns RGBA values (alpha=255 if format lacks alpha). Error if out of bounds.

#### `std::image::set_pixel(image: &Image, x: Int32, y: Int32, r: UInt8, g: UInt8, b: UInt8, a: UInt8) -> Void!`

Sets pixel. Error if out of bounds or format not supported.

#### `std::image::resize(image: &Image, new_width: Int32, new_height: Int32) -> Image!`

Returns resized copy (nearest neighbour or bilinear? The implementation may choose; documented as high‑level).

#### `std::image::destroy(image: &Image) -> Void!`

Frees the pixel data. If the image was created from a buffer, the caller must manage.

**Example**:
```paxsy
func main(): Void {
    let img = try std::image::load("photo.png");
    defer std::image::destroy(&img);
    try std::inout::println("Loaded {img.width}x{img.height}");
    let texture = try std::graphics::create_texture_from_image(ctx, &img);
    // ...
}
```

---

## Audio Module

### Module: `std::audio`

Audio playback and streaming.

**Types**

```paxsy
type AudioDevice = &DeviceHandle;
type AudioStream = &StreamHandle;
```

**Constants**

- `FORMAT_S16` – signed 16‑bit PCM.
- `FORMAT_F32` – 32‑bit float.

**Functions**

#### `std::audio::open_device() -> AudioDevice!`

Opens the default audio output device.

#### `std::audio::close_device(dev: AudioDevice) -> Void!`

Closes device.

#### `std::audio::create_stream(dev: AudioDevice, sample_rate: Int32, channels: Int32, format: Int32) -> AudioStream!`

Creates a stream.

#### `std::audio::play(stream: AudioStream, buffer: &Char, count: Int32) -> Void!`

Queues audio data for playback. Blocks if buffer is full (non‑blocking version may be added later).

#### `std::audio::pause(stream: AudioStream) -> Void!`

Pauses playback.

#### `std::audio::resume(stream: AudioStream) -> Void!`

Resumes.

#### `std::audio::set_volume(stream: AudioStream, volume: Real32) -> Void!`

Sets volume (0.0 to 1.0).

#### `std::audio::destroy_stream(stream: AudioStream) -> Void!`

Destroys stream.

**Example**:
```paxsy
func main(): Void {
    let dev = try std::audio::open_device();
    defer std::audio::close_device(dev);
    let stream = try std::audio::create_stream(dev, 44100, 2, std::audio::FORMAT_S16);
    defer std::audio::destroy_stream(stream);
    // fill buffer...
    try std::audio::play(stream, buffer, buffer_size);
}
```

---

## Concurrency Modules

### Module: `std::thread`

Native OS threads (low‑level). For lightweight processes, use built‑in `proc`/`spawn`.

**Functions**

#### `std::thread::spawn(func: Func) -> Thread!`

Creates a new native thread that executes `func` (a function of type `func(): Void`). Returns a thread handle.

#### `std::thread::join(thread: Thread) -> Void!`

Waits for the thread to finish.

#### `std::thread::yield() -> Void!`

Yields CPU.

#### `std::thread::current() -> Thread!`

Returns handle of current thread.

**Example**:
```paxsy
func worker(): Void {
    try std::inout::println("Hello from thread");
}
func main(): Void {
    let t = try std::thread::spawn(worker);
    try std::thread::join(t);
}
```

---

### Module: `std::sync`

Synchronization primitives for native threads.

**Types**

```paxsy
type Mutex = &MutexHandle;
type RwLock = &RwLockHandle;
type Semaphore = &SemaphoreHandle;
type CondVar = &CondVarHandle;
type AtomicU32 = &AtomicU32Handle;   // etc.
```

**Functions for Mutex**

#### `std::sync::mutex_create() -> Mutex!`

Creates a mutex.

#### `std::sync::mutex_lock(mutex: Mutex) -> Void!`

Locks; blocks.

#### `std::sync::mutex_try_lock(mutex: Mutex) -> Bool`

Attempts lock, returns `true` if acquired.

#### `std::sync::mutex_unlock(mutex: Mutex) -> Void!`

Unlocks.

#### `std::sync::mutex_destroy(mutex: Mutex) -> Void!`

Destroys mutex.

Similar APIs for RwLock, Semaphore, CondVar.

**Atomics**

- `std::sync::atomic_load_u32(ptr: &UInt32) -> UInt32`
- `std::sync::atomic_store_u32(ptr: &UInt32, value: UInt32) -> Void`
- `std::sync::atomic_add_u32(ptr: &UInt32, delta: UInt32) -> UInt32` (returns old value)
- etc. for other sizes and operations (exchange, compare_exchange, etc.).

**Example**:
```paxsy
func main(): Void {
    let mutex = try std::sync::mutex_create();
    defer std::sync::mutex_destroy(mutex);
    let counter = alloc 0 as Int32;
    let t = std::thread::spawn(func(): Void {
        std::sync::mutex_lock(mutex);
        @counter += 1;
        std::sync::mutex_unlock(mutex);
    });
    std::sync::mutex_lock(mutex);
    @counter += 1;
    std::sync::mutex_unlock(mutex);
    try std::thread::join(t);
    try std::inout::println("Counter: {@counter}");
}
```

---

## Additional Modules

### Module: `std::compression`

Data compression/decompression (zlib, gzip).

**Functions**

#### `std::compression::deflate(data: Char[], level: Int32) -> Char[]!`

Compresses with zlib. `level` 0-9.

#### `std::compression::inflate(data: Char[]) -> Char[]!`

Decompresses zlib data.

#### `std::compression::gzip(data: Char[]) -> Char[]!`

Compresses to gzip.

#### `std::compression::gunzip(data: Char[]) -> Char[]!`

Decompresses gzip.

**Example**:
```paxsy
func main(): Void {
    let original = "Hello, world!";
    let compressed = try std::compression::deflate(original, 6);
    let decompressed = try std::compression::inflate(compressed);
    try std::inout::println(decompressed);
}
```

---

### Module: `std::terminal`

Advanced terminal control (colors, cursor, raw mode). Works on Unix‑like systems; limited on Windows.

**Functions**

#### `std::terminal::set_color(foreground: Int32, background: Int32) -> Void!`

Sets foreground and background color (color codes: 0-7 for standard, 8-15 for bright). Returns error if not a terminal.

#### `std::terminal::reset_color() -> Void!`

Resets to default.

#### `std::terminal::clear_screen() -> Void!`

Clears entire terminal screen.

#### `std::terminal::move_cursor(x: Int32, y: Int32) -> Void!`

Moves cursor to (1‑based) column `x`, row `y`.

#### `std::terminal::get_size() -> (Int32, Int32)!`

Returns terminal width and height in columns and lines.

#### `std::terminal::enable_raw_mode() -> Void!`

Enables raw input mode (disables line buffering and echoing). Returns error if unsupported.

#### `std::terminal::disable_raw_mode() -> Void!`

Disables raw mode.

**Example**:
```paxsy
func main(): Void {
    try std::terminal::set_color(2, 0); // green on black
    try std::inout::println("This is green");
    std::terminal::reset_color();
}
```

---

## Standard Library Architecture Summary

The Paxsy standard library is partitioned into modules with clear responsibilities. Dependencies are acyclic. The library provides:

- **Foundation**: I/O, string, array, memory, math, time, randomness.
- **System**: file, directory, path, environment, process, system calls.
- **Network**: sockets, HTTP, URL.
- **Data**: JSON, serialization, compression, regex.
- **Security**: hash, crypto.
- **Concurrency**: threads, sync (lightweight processes are language built‑in).
- **Desktop**: window, input, graphics, image, audio.
- **Database**: abstract API.
- **Logging**: structured logging.
- **Terminal**: advanced terminal control.

All functions are documented with parameters, return values, errors, and examples. Wherever a resource is created, a corresponding destruction function is provided, and the recommended pattern is `defer destroy()`.
