# 8-bit processor in VLSI
### Contributor: Dumitrascu Filip-Teodor

## 0. Logic Gates
## 1. Combinational logic circuits
## 2. Sequential logic circuits
## 3. Scaling
## 4. RAM + ROM
## 5. Control Unit and PC
## 6. Final processor


## File structure
6_processor.dig
- 2_reg1bit_clk_en.dig
    - 0_and2.dig
    - 2_reg1bit.dig
- 2_reg8bit.dig
    - 2_reg1bit_clk_en.dig
- 3_alu_8bit.dig
    - 3_noter8.dig
        - 0_xor2.dig
    - 3_full_adder8.dig
        - 1_full_adder1.dig
            - 0_xor2.dig
            - 0_and2.dig
- 3_mux8to1_8bit.dig
    - 3_mux2to1_8bit.dig
        - 1_mux2to1_1bit.dig
- 5_control_unit.dig
    - 4_rom.dig
    - 5_counter_3bit.dig
        - 0_xor2.dig
        - 0_and2.dig
        - 0_not.dig
        - 2_flipflop.dig
            - 0_not.dig
            - 2_reg1bit_clk_en.dig
- 5_counter_8bit_load.dig (for Program Counter)
    - 0_xor2.dig
    - 0_and2.dig
    - 0_not.dig
    - 0_or2.dig
    - 1_mux2to1_1bit.dig
    - 2_flipflop.dig
- 4_ram.dig


Aditional files (for theory questions):
- 4_custom_ram.dig
    - 4_dec4x16.dig
        - 1_dec2x4.dig
        - 0_and2.dig
    - 4_mux16to1_8bit.dig
        - 4_mux4to1_8bit.dig
            - 3_mux2to1_8bit.dig
- 0_nand2.dig
- 0_nor2.dig
- 0_xnor2.dig
- 1_mux8to1_1bit.dig
