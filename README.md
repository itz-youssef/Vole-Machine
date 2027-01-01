# Vole Machine | C++ Virtual CPU Simulator

An educational implementation of a Vole-style hexadecimal instruction machine, modeling registers, memory, the arithmetic logic unit and a control unit. It makes low-level data movement and instruction execution observable from a terminal.

## What it implements

- 16 registers and 256 addressable memory cells displayed in hexadecimal.
- Load instructions from a text file or type them interactively; C000 terminates the program.
- Execute register/memory loads, stores, register moves, integer and custom floating-point addition, bitwise operations, rotation and conditional jumps.
- Display the execution trace and final register/memory contents.

## Source layout

- [`Machine.h`](Machine.h) — Interfaces for the memory, registers, ALU, control unit, CPU and UI.
- [`Machine.cpp`](Machine.cpp) — Execution and conversion logic.
- [`Main_Machine.cpp`](Main_Machine.cpp) — Main entry point; directly includes Machine.cpp.
- [`UI_Class.cpp`](UI_Class.cpp) — Earlier standalone UI implementation; not part of the main build.

## Getting started

Requires a C++17-compatible compiler. From the repository root:

```bash
g++ -std=c++17 "Main_Machine.cpp" -o vole-machine
./vole-machine
```

Select manual entry or supply a text filename without its `.txt` extension.

## Scope and limitations

An instructional emulator, not a hardware-accurate or fully verified CPU. Compile only the entry point above, not every `.cpp` file together.
