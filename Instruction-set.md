Instruction set of the CHIP-8
| Mnemonic representation | Hexadecimal representation | Description                                                                             |
|-------------------------|----------------------------|-----------------------------------------------------------------------------------------|
| ADDI                    | 0xFX1E                     | Adds VX to I. VF is not affected |
| ADDV                    | 0x8XY4                     | Adds VY to VX. VF is set to 1 when there's a carry, and to 0 when there is not |
| CAL                     | 0x2NNN                     | Calls subroutine at NNN |
| CLS                     | 0x00E0                     | Clears the screen |
| FMR                     | 0xFX65                     | |
| JMP                     | 0x1NNN                     | Jumps to address NNN |
| JRB                     | 0xBNNN                     | |
| MOV                     | 0x6XNN                     | Sets VX to NN |
| MOVA                    | 0x8XY2                     | |
| MOVO                    | 0x8XY1                     | |
| MOVS                    | 0x8XY7                     | |
| MOVX                    | 0x8XY3                     | |
| RET                     | 0x00EE                     | Returns from a subroutine |
| PRT                     | 0xFX00                     | |
| SKE                     | 0x3XNN / 0x5XY0            | Skips the next instruction if VX equals NN (usually the next instruction is a jump to skip a code block) or Skips the next instruction if VX equals VY (usually the next instruction is a jump to skip a code block) |
| SKNE                    | 0x9XY0                     | Skips the next instruction if VX does not equal VY. (Usually the next instruction is a jump to skip a code block) |
| SKNP                    | 0x8XY4                     | |
| SKP                     | 0xEX9E                     | |
| STBC                    | 0xFX33                     | |
| STK                     | 0xFX0A                     | |
| STLS                    | 0x8XY6                     | Stores the least significant bit of VX in VF and then shifts VX to the right by 1 |
| STMR                    | 0xFX55                     | |
| STMS                    | 0x8XYE                     | Stores the most significant bit of VX in VF and then shifts VX to the left by 1 |
| SUB                     | 0x8XY5                     | VY is subtracted from VX. VF is set to 0 when there's a borrow, and 1 when there is not |