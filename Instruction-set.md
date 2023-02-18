Instruction set of the CHIP-8
| Hexadecimal representation | Description                                                                             | Mnemonic representation |
|----------------------------|-----------------------------------------------------------------------------------------|-------------------------|
| 0xFX1E                     | Adds VX to I. VF is not affected                                                        | ADDI                    |
| 0x8XY4                     | Adds VY to VX. VF is set to 1 when there's a carry, and to 0 when there is not | ADDV                    |
| 0x2NNN                     | Calls subroutine at NNN | CAL                     |
| 0x00E0                     | Clears the screen | CLS                     |
| 0xFX65                     | Fills from V0 to VX (including VX) with values from memory, starting at address I. The offset from I is increased by 1 for each value read, but I itself is left unmodified | FMR                     |
| 0x1NNN                     | Jumps to address NNN | JMP                     |
| 0xBNNN                     | Jumps to the address NNN plus V0 | JRB                     |
| 0x6XNN / 0x8000 / 0xA000 / 0xf007 0xf015 / 0xF018   | Sets VX to NN | MOV                     |
| 0x8XY2                     | Sets VX to VX and VY. (bitwise AND operation) | MOVA                    |
| 0x8XY1                     | Sets VX to VX or VY. (bitwise OR operation)| MOVO                    |
| 0x8XY7                     | Sets VX to VY minus VX. VF is set to 0 when there's a borrow, and 1 when there is not | MOVS                    |
| 0x8XY3                     | Sets VX to VX xor VY | MOVX                    |
| 0x00EE                     | Returns from a subroutine | RET                     |
| 0xFX00                     | Prints the character stored in the register VX in the console | PRT                     |
| 0x3XNN / 0x5XY0            | Skips the next instruction if VX equals NN (usually the next instruction is a jump to skip a code block) or Skips the next instruction if VX equals VY (usually the next instruction is a jump to skip a code block) | SKE                     |
| 0x9XY0                     | Skips the next instruction if VX does not equal VY. (Usually the next instruction is a jump to skip a code block) | SKNE                    |
| 0x8XY4                     | Adds VY to VX. VF is set to 1 when there's a carry, and to 0 when there is not | SKNP                    |
| 0xEX9E                     | Skips the next instruction if the key stored in VX is pressed (usually the next instruction is a jump to skip a code block) | SKP                     |
| 0xFX33                     | Stores the representation of VX, with the hundreds digit in memory at location in I, the tens digit at location I+1, and the ones digit at location I+2 | STBC                    |
| 0xFX0A                     | A key press is awaited, and then stored in VX (blocking operation, all instruction halted until next key event) | STK                     |
| 0x8XY6                     | Stores the least significant bit of VX in VF and then shifts VX to the right by 1 | STLS                    |
| 0xFX55                     | Stores from V0 to VX (including VX) in memory, starting at address I. The offset from I is increased by 1 for each value written, but I itself is left unmodified | STMR                    |
| 0x8XYE                     | Stores the most significant bit of VX in VF and then shifts VX to the left by 1 | STMS                    |
| 0x8XY5                     | VY is subtracted from VX. VF is set to 0 when there's a borrow, and 1 when there is not | SUB                     |