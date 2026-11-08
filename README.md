NanoC
=====

A small C-style compiler with virtual machine for embedded systems.
NanoC is derived from [NanoBasic](https://github.com/joe7575/nanobasic). While much of the codebase has been rewritten in C, some features — such as string processing functions and the for-loop — retain BASIC-like characteristics. NanoC also uses a nearly identical virtual machine to NanoBasic.

## Language Features

```c
    // Comments (C-style)
    // Variable declarations
    int32 x = 42
    int32 arr[10]
    str8 name = "hello"
    const MAX = 0x100

    // Control flow (C-style blocks)
    if (condition) {
        statements...
    } else if (condition) {
        statements...
    } else {
        statements...
    }

    while (condition) {
        statements...
    }

    for i = 1 to 10 step 2 {
        statements...
        if (condition) {
            break    // leave the innermost for/while loop
        }
    }

    // Output
    printf("value = %d, unsigned = %u, hex = %h, str = %s\n", num, num, num, str)

    // Multiple statements on one line
    x = 1; y = 2; z = 3

    // Operators
    and, or, not, &&, ||, !, ==, !=, <, >, <=, >=
    +, -, *, /, mod, %
    &, |, ^, <<, >>  (bitwise)
    ++, --   (increment/decrement)

    // Built-in functions
    rnd, abs, len, val, mid, left, right, str, hex, instr, string, free
```

Byte/Word access functions (optional):

```c
    u8(arr, idx)         // Read byte at byte offset idx
    u8(arr, idx, val)    // Write byte at byte offset idx
    u16(arr, idx)        // Read 16-bit word at byte offset idx
    u16(arr, idx, val)   // Write 16-bit word at byte offset idx
    u32(arr, idx)        // Read 32-bit dword at byte offset idx
    u32(arr, idx, val)   // Write 32-bit dword at byte offset idx
    copy(dst, doff, src, soff, len)  // Copy len bytes (destination first)
    str2arr(arr, idx, s)             // Write string incl. terminating 0 at byte offset idx
    arr2str(arr, idx)                // Read 0-terminated string from byte offset idx
```

Supported data types are:

- int32: Signed Integer, 32 bit (-2,147,483,648 to 2,147,483,647)
- int32[]: Array (one dimension, up to 128 elements)
- int32[] (parameter): Array reference passed to functions
- str8: String variable (up to 120 characters)
- const: Constant (numeric only)

The BASIC-style `$` suffix of older scripts (`name$`, `left$()`, `hex$()`, ...) is still supported.

The compiler generates bytecode executed by the virtual machine.
NanoC is designed to be small and fast for embedded applications.

## User-Defined Functions

NanoC supports user-defined functions with parameters and return values:

```c
// Function with return value
func int32 add(int32 a, int32 b) {
    return a + b
}

// Array reference parameters (passed by reference)
func int32 sumArr(int32[] arr, int32 size) {
    int32 sum = 0
    for i = 0 to size - 1 {
        sum = sum + arr[i]
    }
    return sum
}

// Usage
int32 data[5]
data[0] = 1
data[1] = 2
int32 total = sumArr(data, 5)
```

## Event Handlers

NanoC supports event-driven programming via external functions:

```c
// Event handler function (called from C code via fire_on_can)
func on_can(int32 id, int32 d1, int32 d2) {
    printf("CAN msg: id=%d, d1=%d, d2=%d\n", id, d1, d2)
}

// Test the handler
fire_on_can(100, 1, 2)
```

## Dispatch

NanoC supports two forms of indexed dispatch:

### Function Dispatch

Calls a function based on a 0-based index (like GOSUB):

```c
func handler_a() {
    printf("A\n")
}

func handler_b() {
    printf("B\n")
}

dispatch(idx) {
    handler_a,
    handler_b
}
```

### Inline Dispatch

Executes code inline with access to local variables and parameters:

```c
func on_event(int32 id, int32 d1, int32 d2) {
    dispatch(id) {
        0: printf("idle\n")
        1: printf("run %d %d\n", d1, d2)
        2: {
            int32 sum = d1 + d2
            printf("error %d\n", sum)
        }
    }
}
```

Out-of-range values are silently skipped in both forms.

Inline dispatch case values can be numbers or `const` names (0..31), in any order and with gaps;
the compiler builds the jump table. Gaps are skipped like out-of-range values.

```c
const IDLE = 0
const RUN = 1
const ERROR = 3

dispatch(state) {
    ERROR: printf("error\n")
    IDLE: printf("idle\n")
    RUN: printf("running\n")
}
```

## Open Issues / Limitations

- No parameter type checking for user functions.
  Passing wrong types (e.g. string instead of int32) may cause runtime errors.

## License

Copyright (C) 2024-2026 Joachim Stolberg

The software is licensed under the MIT license.

## History

**2026-11-07 V2.3.19**
- Add C-style initializer lists for global arrays: `int32 a[4] = {0, 2, 3, 1}`

**2026-11-07 V2.3.18**
- Debug metadata: a function label is mapped to its source line, so `Step Over` on a call no longer jumps to the previous line
- nanoclib 0.2.10: step over a call stops after the call returns; TLS socket close no longer affects other connected clients

**2026-11-06 V2.3.17**
- `printf` supports width and zero padding (`%2d`, `%02d`, `%-3d`, `%4s`)
- Clearer compile error for local/parameter `str8` variables
- nanoclib: `millis()` restarts at 0 when a program is loaded

**2026-11-05 V2.3.16**
- Fix: `variable mod N` used the symbol of the `mod` keyword instead of the variable when an array was declared (the lookahead overwrote the variable index)
- Add `NB_REF_STR` external-function parameter type (array reference or string) and reject scalar payloads at compile time

**2026-11-03 V2.3.15**
- Fix: `for` loops with a global loop variable ended after the first pass when the range was negative (`for i = -3 to 1`): unsigned compare in `k_NEXT_N4`

**2026-11-03 V2.3.14**
- Fix: `str8` functions could not be used in expressions (`str8 s = f()` failed with "type mismatch"); a function without return value in an expression is now a compile error
- Fix: a function called before its definition shared its variable index with the next global variable

**2026-10-26 V2.3.13**
- Fix: a value-returning external function used as a statement inside a user function popped a local variable instead of the unused result, corrupting the function parameters

**2026-10-24 V2.3.12**
- Value-returning external functions can be called as a statement, the result is discarded

**2026-10-24 V2.3.11**
- Functions with return value can be used in expressions (`int32 x = add(1, 2) * 3`); the function must be defined before the call
- An empty `for` range skips the body (`start > end` with positive step, `start < end` with negative step)
- Fix: only real forward calls use the forward-declaration list
- Fix: `nc_reset()` also resets frame pointer, return value and loop counter
- Host build (`nc_cfg.h`): 8 nested `for` loops, stack size 128

**2026-10-13 V2.3.9**
- The `$` suffix is optional: `str8 name` and `left()`, `right()`, `mid()`, `str()`, `hex()`, `string()`, `arr2str()`; the `$` form remains supported
- Fix: `str8` parameters read the global variable with the same index instead of the parameter; they are now read-only
- Fix: string comparisons (`a == "x"`) had the result type string, so `if (a == "x")` failed with "type mismatch"

**2026-10-13 V2.3.8**
- Add `str2arr(arr, idx, s$)` and `arr2str$(arr, idx)` to copy strings into byte arrays and back

**2026-10-12 V2.3.7**
- `break` leaves the innermost `for`/`while` loop (C-style); the former `break` statement (source breakpoint, returns `NB_BREAK`) is now `breakpoint()`
- Fix: `return`/`reti` inside a `for` loop did not release the loop counter ("too many nested 'for' loops" after a few calls)
- Fix: an undeclared `for` variable inside a function was global and shared its index with the next global variable

**2026-10-12 V2.3.6**
- Inline `dispatch`: case values may be `const` names, any order, gaps allowed (range 0..31, duplicates are errors)

**2026-10-12 V2.3.5**
- Add `else if` (any number of branches, final `else` optional)

**2026-10-10 V2.3.4**
- Symbol names: 15 significant characters (was 9)
- `//#line N` directive resets the line counter for error messages
- `for` loops with a local loop variable (`k_NEXT_LOCAL_N4`)
- Optional source level debugger support (`cfg_DEBUG_SUPPORT`): line/locals tables, breakpoint trap returning `NB_HALTED`
- Fix: function parameters named like a global variable corrupted the symbol table
- Fix: stack pointer not read back after `realloc_string`, missing `break` in `k_FREE_N1`
- Fix: `nc_init()` resets the compiler state (second `nc_init()` without restart)
- Fix: error count read after `free()` in `nc_compile()`
- Docs: `copy()` takes the destination first

**2026-02-27 V2.3.3**
- Add `abs(n)` built-in function for int32 absolute value

**2026-02-26 V2.3.2**
- Add `%u` (unsigned decimal) format specifier to `printf`
- Add `\a` (BEL/end-of-output) escape sequence to `printf`
- Fix param stack size check (use `cfg_PARAMSTACK_SIZE` instead of `cfg_STACK_SIZE`)

**2026-02-12 V2.3.1**
- Reject function-local array declarations with error message

**2026-02-11 V2.3.0**
- Add `dispatch` for indexed function dispatch and inline dispatch
- Add parameter count checking for user functions

**2026-02-10 V2.2.0**
- Make compiler case-sensitive
- Support u8/u16/u32 byte access on function-local arrays

**2026-02-09 V2.1.0**
- Add array reference parameters for functions (int32[] syntax)

**2026-02-07 V2.0.0**
- Rename to NanoC with C-style syntax
- Add int32, str8 type keywords
- Add printf() with format specifiers
- Add C-style blocks { }
- Add C-style operators ==, !=
- Add C-style comments //
- Add array syntax arr[i]
- Add event handler mechanism
- Remove BASIC backward compatibility

**2025-09-26 V1.0.4**
- Add '|', '&', and '^' operators

**2025-03-11 V1.0.3**
- Add ELSEIF statement

**2025-01-24 V1.0.2**
- Add RETI command

**2025-01-11 V1.0.1**
- Rework data access API and functions

**2025-01-01 V1.0.0**
- First release
