# 4-Bit ALU with Control Unit — Proteus

A 4-bit Arithmetic Logic Unit (ALU) designed and simulated in **Proteus** using basic digital logic components.

The circuit accepts two 4-bit operands, `A` and `B`, and a 3-bit operation-control input. The control input selects one of eight arithmetic or logical operations, and the selected 4-bit result is routed to the output.

> **Design note:** This README describes the actual architecture implemented in the current Proteus project. The control input directly drives the select inputs of the 8:1 multiplexer bank; a separate 3-to-8 decoder is not part of the implemented ALU datapath.

---

## 1. Project Overview

The implemented ALU is organized into four main sections:

```text
                 ┌──────────────────────┐
 A[3:0] ────────►│                      │
                 │  ARITHMETIC UNIT     │
 B[3:0] ────────►│  • Addition          │
                 │  • Subtraction       │
                 │  • Multiplication    │
                 └──────────┬───────────┘
                            │
                            │
                 ┌──────────▼───────────┐
 A[3:0] ────────►│                      │
 B[3:0] ────────►│     LOGIC UNIT       │
                 │  • AND               │
                 │  • OR                │
                 │  • XOR               │
                 │  • NOT A             │
                 │  • NOT B             │
                 └──────────┬───────────┘
                            │
          8 operation results, 4 bits each
                            │
                            ▼
                 ┌──────────────────────┐
 OP[2:0] ───────►│   4 × 8:1 MUX BANK    │
                 │  Operation Selection │
                 └──────────┬───────────┘
                            │
                            ▼
                       RESULT[3:0]
```

The design therefore follows:

**Inputs → Arithmetic/Logic Blocks → Multiplexer Selection → 4-bit Result**

---

## 2. Supported Operations

The ALU supports eight operations selected using a 3-bit control input:

| Control | Operation | Result |
|:------:|-----------|--------|
| `000` | ADD | `A + B` |
| `001` | SUB | `A - B` |
| `010` | MUL | Lower 4 bits of `A × B` |
| `011` | AND | `A AND B` |
| `100` | OR | `A OR B` |
| `101` | XOR | `A XOR B` |
| `110` | NOT A | `NOT A` |
| `111` | NOT B | `NOT B` |

The output of the ALU is always **4 bits**.

---

## 3. Actual Circuit Architecture

### 3.1 Input Section

The circuit has:

- `A[3:0]` — first 4-bit operand
- `B[3:0]` — second 4-bit operand
- `OP[2:0]` — 3-bit operation control

The inputs are provided using `LOGICSTATE` components in Proteus.

---

### 3.2 Addition and Subtraction Unit

A 4-bit `74LS83` binary adder is used as the main arithmetic element.

#### Addition

For:

```text
OP = 000
```

the circuit performs:

```text
A + B
```

The B input reaches the adder unchanged and the carry-in is set appropriately for addition.

#### Subtraction

For:

```text
OP = 001
```

the circuit performs subtraction using two's-complement arithmetic:

```text
A - B = A + (~B) + 1
```

Four XOR gates are used to conditionally invert the four B bits.

The subtraction control determines whether:

```text
B XOR 0 = B
```

or:

```text
B XOR 1 = ~B
```

The adder carry-in is also set to `1` during subtraction, producing the required two's-complement operation.

This allows the same 4-bit adder hardware to perform both addition and subtraction.

---

### 3.3 Multiplication Unit

A `74284` multiplier is used for the multiplication operation.

For:

```text
OP = 010
```

the circuit calculates:

```text
A × B
```

Two 4-bit numbers can produce an 8-bit product. Since this ALU has a 4-bit output, only the **lower four product bits** are routed to the operation-selection stage.

For example:

```text
1111 × 0010 = 00011110
```

The ALU output is therefore:

```text
1110
```

---

### 3.4 Logic Unit

The logic section performs bitwise operations on the two operands.

#### AND

```text
A AND B
```

Each corresponding pair of bits is passed through an AND gate.

#### OR

```text
A OR B
```

Each corresponding pair of bits is passed through an OR gate.

#### XOR

```text
A XOR B
```

Each corresponding pair of bits is passed through an XOR gate.

#### NOT A

Four inverter stages produce:

```text
NOT A
```

#### NOT B

Four inverter stages produce:

```text
NOT B
```

Thus, five independent 4-bit logical results are generated.

---

## 4. Operation Selection — 4 × 8:1 MUX Bank

This is the main selection stage of the ALU.

There are **four 8-to-1 multiplexers**, one for each output bit:

```text
             ┌───────────────┐
Operation 0 ─►│               │
Operation 1 ─►│               │
Operation 2 ─►│    8 : 1      │──► Result bit 0
Operation 3 ─►│     MUX       │
Operation 4 ─►│               │
Operation 5 ─►│               │
Operation 6 ─►│               │
Operation 7 ─►│               │
             └───────▲───────┘
                     │
                   OP[2:0]
```

The same operation-control signals are connected to all four multiplexers.

For every output bit, the MUX inputs are arranged as:

| MUX input | Selected operation |
|:---------:|--------------------|
| `X0` | ADD |
| `X1` | SUB |
| `X2` | MUL |
| `X3` | AND |
| `X4` | OR |
| `X5` | XOR |
| `X6` | NOT A |
| `X7` | NOT B |

Therefore:

```text
OP = 000 → select ADD
OP = 001 → select SUB
OP = 010 → select MUL
OP = 011 → select AND
OP = 100 → select OR
OP = 101 → select XOR
OP = 110 → select NOT A
OP = 111 → select NOT B
```

The four selected bits together form:

```text
RESULT[3:0]
```

---

## 5. Components Used

Major components in the implemented Proteus design include:

- `74LS83` — 4-bit binary adder
- `74HC151` — 8-to-1 multiplexer
- `74284` — multiplier
- XOR gates
- AND gates
- OR gates
- NOT gates / inverters
- `LOGICSTATE` inputs
- Logic probes / output indicators
- Operation-control inputs

### Multiplexer Model Note

The original design used `74AS151` symbols, but the installed Proteus environment did not provide a simulation model for those components.

They were therefore replaced with **`74HC151`**, which uses the available:

```text
74XX151.MDF
```

simulation model.

The functionality required by the ALU remains an 8-to-1 multiplexer.

---

## 6. Example Verification

A complete first-pass verification can use:

```text
A = 1011
B = 0011
```

Expected outputs:

| Control | Operation | Expected Result |
|:------:|-----------|:---------------:|
| `000` | ADD | `1110` |
| `001` | SUB | `1000` |
| `010` | MUL | `0001` |
| `011` | AND | `0011` |
| `100` | OR | `1011` |
| `101` | XOR | `1000` |
| `110` | NOT A | `0100` |
| `111` | NOT B | `1100` |

Additional input combinations should be tested to verify the design across different operands.

---

## 7. Digital Logic Concepts Demonstrated

This project combines several digital-electronics concepts into one functional system:

- Binary arithmetic
- 4-bit addition
- Two's-complement subtraction
- Binary multiplication
- AND gates
- OR gates
- XOR gates
- NOT gates
- Multiplexers
- Boolean logic
- Combinational circuit design
- Modular hardware design
- Functional verification
- Proteus digital simulation

---

## 8. Limitations

This is a small educational 4-bit ALU and therefore has some intentional limitations:

- The ALU output is only 4 bits wide.
- Multiplication exposes only the lower 4 bits of the product.
- Carry-out is not currently exposed as a dedicated status flag.
- Borrow/overflow detection is not implemented as dedicated outputs.
- There are no registers or clocked stages.
- The current design is a combinational datapath rather than a complete processor datapath.

---

## 9. Future Improvements

Possible future versions of the project can include:

- Carry flag
- Borrow flag
- Zero flag
- Overflow flag
- Dedicated status register
- Clocked input/output registers
- More arithmetic operations
- Wider 8-bit or 16-bit ALU
- Verilog/SystemVerilog implementation
- RTL simulation
- FPGA implementation
- Comparison between the Proteus gate-level design and RTL implementation

The most natural next step is to implement the same ALU in **Verilog/SystemVerilog** and eventually test it on an FPGA.

---

## 10. Learning Objective

The purpose of this project is to move from individual digital-electronics circuits toward **system-level digital hardware design**.

Instead of using a pre-built ALU IC, the design combines adders, XOR gates, multiplier logic, Boolean gates, inverters, and multiplexers to construct a complete 4-bit ALU.

This project provides a practical bridge from:

```text
Digital Logic Fundamentals
        ↓
Combinational Circuits
        ↓
ALU Architecture
```

---

## Author

**Rutvik**

B.Tech — Electronics Engineering  
IIT (BHU)

---

## License

This project is intended primarily for educational and learning purposes.
