# 16-Bit Single-Cycle CPU (Logisim-evolution)

A custom 16-bit single-cycle processor designed and simulated using **Logisim-evolution (v3.6.1)**. This project implements a complete datapath, control unit, ALU, register file, and memory subsystem capable of executing arithmetic, logic, memory, and control-flow instructions.

---

## Architecture Overview

The CPU is organized into four main circuits within the Logisim project file:

1. **`main` (Top-Level Datapath)**
   - **Program Counter (`PC`)**: 16-bit register that tracks the current instruction address, incremented by $+1$ per cycle or updated by branches/jumps/calls.
   - **Instruction Memory (`ROM`)**: $2^{16} \times 16$-bit ROM holding the program instructions (loaded from `.txt` memory image files).
   - **Data Memory (`RAM`)**: $2^{16} \times 16$-bit RAM for load/store operations.
   - **Return Address Register (`ra`)**: 16-bit register used to store return addresses during subroutine calls (`Call`/`Rtn`).
   - **Sign Extender**: Extends 6-bit immediate values to 16 bits for ALU operations and branch offsets.
   - **Branch & Jump Logic**: Handles unconditional jumps, `Beq` (branch if equal), `Blt` (branch if less than), and subroutine calls/returns.

2. **`RegisterFile`**
   - Contains **8 general-purpose 16-bit registers** (`r1` through `r8`).
   - **Dual Read Ports**: `readReg1` and `readReg2` (3-bit addresses) outputting `readData1` and `readData2`.
   - **Single Write Port**: `writeReg` (3-bit address) and `writeData` (16-bit), gated by `writeEnabled` and inverted `halt` signals.

3. **`ALU` (Arithmetic Logic Unit)**
   - Operates on two 16-bit inputs (`operand1`, `operand2`) controlled by a 3-bit `operation` signal.
   - Supported hardware operations:
     - Addition (`Adder`)
     - Bitwise `AND`
     - Bitwise `XOR`
     - Logical Shift Left (`Shifter`)
     - Logical Shift Right (`Shifter`)
     - Comparators outputting 1-bit flags: `lt` (less than) and `eq` (equal).

4. **`ControlLogic`**
   - Decodes the 4-bit `opcode` (bits `[3:0]` of the instruction) into 13 control signals:
     - `ALUOp` (3-bit), `ALUSrc`, `RegWrite`, `MemRead`, `MemWrite`, `MemtoReg`
     - `Jump`, `Call`, `Rtn`, `BrFmt`, `Blt`, `Beq`, `halt`

---

## Instruction Format

Each instruction is 16 bits wide, split by the top-level splitter as follows:

| Bits | Width | Field | Description |
| :--- | :--- | :--- | :--- |
| `[3:0]` | 4 bits | `opcode` | Selects the instruction and drives `ControlLogic` |
| `[6:4]` | 3 bits | Field 1 | Register address / lower immediate bits |
| `[9:7]` | 3 bits | Field 2 | Register address / upper immediate bits |
| `[12:10]` | 3 bits | Field 3 | Register address / destination |
| `[15:13]` | 3 bits | Field 4 | Additional register / immediate bits |

> **Tip:** You can fill in your exact opcode mapping table below based on the `ControlLogic` decoder outputs (`0x0`–`0xF`).

| Opcode | Mnemonic | Description |
| :---: | :---: | :--- |
| `0x0`–`0xE` | *TBD* | Arithmetic, Logic, Memory, Branch, Call, or Return |
| `0xF` | `HALT` | Stops execution (last instruction in all test programs) |

---

## Test Programs Included

Four raw hexadecimal memory image files (`v2.0 raw`) are included to test the processor:

| File | Size | Description |
| :--- | :--- | :--- |
| `Mem-1.txt` | 6 instructions | Preloaded in the `InstructionMemory` ROM. Basic arithmetic/logic test ending with `000F` (Halt). |
| `Mem-2.txt` | 5 instructions | Short register and ALU operation test ending with `000F`. |
| `Mem-3.txt` | 12 instructions | Extended program testing branching/control flow and ALU operations. |
| `Mem-4.txt` | 12 instructions | Tests subroutine calls/returns (`000E`), jumps, and memory/register interactions. |

---

## How to Run

1. **Install Logisim-evolution**
   Download and install [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) (version `3.6.1` or newer recommended).

2. **Open the Project**
   Launch Logisim-evolution and open the `.circ` project file. Make sure you are viewing the `main` circuit.

3. **Load a Test Program**
   - `Mem-1.txt` is already loaded in the `InstructionMemory` ROM by default.
   - To run another program (`Mem-2.txt`, `Mem-3.txt`, or `Mem-4.txt`):
     1. Right-click on the **`InstructionMemory` (ROM)** component.
     2. Select **Load Image...**
     3. Choose the desired `Mem-*.txt` file.

4. **Reset & Simulate**
   - Reset the simulation (`Ctrl + R` or `Simulate` → `Reset Simulation`).
   - Enable clock ticks (`Ctrl + K` or `Simulate` → `Auto-Tick Enabled`), or step manually using the **Poke Tool** on the clock (`Ctrl + T`).
   - Inspect register values by double-clicking the **`RegisterFile`** subcircuit or viewing the **`DataMemory` (RAM)** component.

---

## License

This project is intended for educational use. Feel free to modify, extend, or adapt it for coursework or personal study.