# 🧮 Parameterized ALU (Verilog)

This repository contains a **parameterized Arithmetic Logic Unit (ALU)** designed in Verilog. The ALU supports a wide range of arithmetic, logic, comparison, and shift operations and includes a comprehensive testbench for simulation and validation.

---

## 📁 Files Included

- `Parameterized_ALU.v` – Main ALU module (parameterized by bit-width `N`)
- `Parameterized_ALU_tb.v` – Testbench module for simulation

---

## ⚙️ Features

The ALU is controlled via a 4-bit `ALU_Func` input and supports 16-bit operands by default.

### ✅ Supported Operations

| ALU_Func | Operation     | Description        |
|----------|---------------|--------------------|
| `0000`   | ADD           | A + B              |
| `0001`   | SUB           | A - B              |
| `0010`   | MUL           | A × B              |
| `0011`   | DIV           | A ÷ B              |
| `0100`   | AND           | A & B              |
| `0101`   | OR            | A \| B             |
| `0110`   | NAND          | ~(A & B)           |
| `0111`   | NOR           | ~(A \| B)          |
| `1000`   | XOR           | A ^ B              |
| `1001`   | XNOR          | ~(A ^ B)           |
| `1010`   | CMP_EQ        | A == B ? 1 : 0     |
| `1011`   | CMP_GT        | A > B ? 2 : 0      |
| `1100`   | CMP_LT        | A < B ? 3 : 0      |
| `1101`   | SHIFT_RIGHT   | A >> 1             |
| `1110`   | SHIFT_LEFT    | A << 1             |

---

## 🧪 Output Flags

| Flag     | Description                                  |
|----------|----------------------------------------------|
| `Carry`  | Set if carry occurs in ADD/SUB operations    |
| `Arith`  | High for arithmetic operations               |
| `Logic`  | High for logic operations                    |
| `CMP`    | High during comparison operations            |
| `Shift`  | High during shift operations                 |

---

## 🧪 Testbench Overview

The testbench file `Parameterized_ALU_tb.v` performs:

- Clock generation
- Sequential ALU operation tests
- Flag verification
- Waveform dump for GTKWave

### 🔧 Simulation (Icarus Verilog Example)

```bash
# Compile
iverilog -o alu_test Parameterized_ALU.v Parameterized_ALU_tb.v

# Run simulation
vvp alu_test

# Open waveform (optional)
gtkwave Parameterized_ALU_tb.vcd
