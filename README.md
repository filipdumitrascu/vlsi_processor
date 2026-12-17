# vlsi_processor

An **8-bit microprogrammed processor** designed from logic gates up in
[Digital](https://github.com/hneemann/Digital): every block, from a 1-bit full adder to the
control unit, is its own circuit built only from the blocks below it.

## Design levels

The file names are numbered by level: each level uses only the circuits of the levels before it.

| Level | Circuits | Role |
|---|---|---|
| 0. Logic gates | `and2`, `or2`, `not`, `xor2`, `nand2`, `nor2`, `xnor2` | the base of everything else |
| 1. Combinational | 1-bit full adder, 2-to-1 and 8-to-1 multiplexers, 2-to-4 decoder | arithmetic and selection on single bits |
| 2. Sequential | flip-flop, 1-bit register with clock enable, 8-bit register | storage |
| 3. Scaling to 8 bits | 8-bit adder, 8-bit inverter, **8-bit ALU** (add, subtract, carry out), 8-bit multiplexers | the datapath |
| 4. Memory | **RAM**, **ROM**, 4-to-16 decoder, 16-to-1 multiplexer | program and microcode storage |
| 5. Control | 3-bit counter for micro-steps, **control unit** (counter + microcode ROM), 8-bit loadable counter used as the **program counter** | sequencing |
| 6. Processor | `6_processor.dig` | everything wired together |

## How it executes an instruction

An instruction is one byte: a **4-bit opcode** and a **4-bit operand**. The control unit is
**microprogrammed**: a 3-bit counter steps through the micro-instructions of the current opcode,
and the control ROM (`mem/control_rom.hex`, documented in `mem/rom_microinstructions.xlsx`) gives
the control signals for each step: which register loads, what the ALU does, whether the program
counter advances or jumps.

| Opcode | Instruction | Effect |
|---|---|---|
| `0000` | `NOP` | nothing |
| `0010` | `LDA value` | A = value |
| `0011` | `MOV B, A` | B = A |
| `0110` | `MOV A, C` | A = C |
| `0111` | `MOV OUT, A` | show A on the output |
| `1010` | `ADD` | C = A + B |
| `1011` | `SUB` | C = A − B |
| `1101` | `JC addr` | jump if the carry flag is set |

## Example program

`program.txt` holds a program, with its pseudocode, assembly and hex encoding, which compares two
results and prints one value or another depending on the carry flag:

```
a = 6; b = a; a = 3; c = a + b;     // c = 9
a = c; b = a; a = 7; c = a - b;     // c = 7 - 9
if (carry) goto result_smaller;     // JC: jump on the carry flag of the subtraction
print(4) or print(3)                // MOV OUT, A
```

## Run

Open `lib/6_processor.dig` in Digital (Java), load the microcode `mem/control_rom.hex` into the
control ROM and a program, such as `mem/control_ram.hex`, into the RAM, then start the clock.
