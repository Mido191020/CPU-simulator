# CPU Simulator

A compact C++ model of a fetch-decode-execute loop. It runs a four-instruction program from a fixed instruction array and prints the program counter, one register, and the execution mode after each step.

## Implemented instructions

| Instruction | Behavior |
| --- | --- |
| `OP_MOV_IMM` | Store an immediate value in a register. |
| `OP_ADD_REG` | Add one register to another. |
| `OP_ADD_IMM` | Add an immediate value to a register. |
| `OP_TRAP` | Change the simulated mode to kernel mode. |
| `OP_HALT` | Stop execution. |

Instruction memory has 1,024 entries and the CPU has eight general-purpose registers. The simulator checks the program counter and register indices before accessing these arrays.

## Build and run

Requires CMake 3.27 or newer and a C++17 compiler.

```sh
cmake -S . -B build
cmake --build build
./build/CPU_simulator
```

## Scope

This is an instructional simulator, not a complete CPU or operating-system emulator. It has no data memory, load/store instructions, branching, assembler, interrupt handler, or automated test suite. `OP_TRAP` only changes the mode flag.
