The instruction set of CHIP-8 consists of 35 instructions, each represented by a 2-byte hexadecimal number. 

Below is a list of these instructions, along with their hexadecimal representation, description, and mnemonic representation:
| Hexadecimal representation | Description                                                                             | Mnemonic representation |
|----------------------------|-----------------------------------------------------------------------------------------|-------------------------|
| 0x0001                     | No operation | NOP |
| 0x0002                     | Exits the program | EXT                     |
| 0x00E0                     | Clears the screen | CLS                     |
| 0x00E1                     | Toggles the graphics system | TGS                     |
| 0x1NNN                     | Jumps to address NNN and executes the programm starting at this address | JMP 0x0NNN                    |
| 0x2NNN                     | Calls subroutine at NNN | CAL 0x0NNN                    |
| 0x3XNN                     | Skips the next instruction if VX equals NN (usually the next instruction is a jump to skip a code block) | SKE VX 0xNN      |
| 0x4XNN                     | Skips the next instruction if VX equals not NN |SKNE VX 0xNN |
| 0x5XY0                     | Skip the following instruction if the value of register VX is equal to the value of register VY | SKE  VX VY |
| 0x6XNN                     | Sets VX to NN | MOV VX 0xNN                     |
| 0x7XNN                     | Adds NN to VX | ADD VX 0xNN |
| 0x8XY1                     | Sets VX to VX or VY. (bitwise OR operation)| MOVO VX VY                   |
| 0x8XY2                     | Sets VX to VX and VY. (bitwise AND operation) | MOVA VX VY                   |
| 0x8XY3                     | Sets VX to VX xor VY (bitwise XOR operation)| MOVX VX VY                   |
| 0x8XY4                     | Adds VY to VX. VF is set to 1 when there's a carry, and to 0 when there is not | ADD VX VY                   |
| 0x8XY5                     | VY is subtracted from VX. VF is set to 0 when there's a borrow, and 1 when there is not | SUB VX VY           |
| 0x8XY6                     | Stores the least significant bit of VX in VY and then shifts VX to the right by 1 | STLS VX VY                  |
| 0x8XY7                     | Sets VX to VY minus VX. VY is set to 0 when there's a borrow, and 1 when there is not | MOVS VX VY                |
| 0x8XYE                     | Stores the most significant bit of VX in VY and then shifts VX to the left by 1 | STMS VX VY                   |
| 0x9XY0                     | Skips the next instruction if VX does not equal VY | SKNE VX VY                   |
| 0xANNN                     | Sets I to the address NNN | MOV I 0xNNN                     |
| 0xBNNN                     | Jumps to the address NNN plus V0 | JRB 0xNNN                    |
| 0xCXNN                     | Sets VX to the result of a bitwise and operation on a random number (Typically: 0 to 255) and NN | RND V0 0xNN |
| 0xDXYN                     | Draws a sprite at coordinate (VX, VY) that has a width of 8 pixels and a height of N pixels. Each row of 8 pixels is read as bit-coded starting from memory location I. I value does not change after the execution of this instruction. As described above, VF is set to 1 if any screen pixels are flipped from set to unset when the sprite is drawn, and to 0 if that does not happen | DSP V0 V1 0xNN                    |
| 0xEX9E                     | Skips the next instruction if the key stored in VX is pressed | SKP VX                    |
| 0xFX00                     | Prints the character stored in the register VX in the console | PRT VX                    |
| 0xFX07                     | Sets VX to the value of the delay timer | MOV VX DT                   |
| 0xFX0A                     | A key press is awaited, and then stored in VX (This is a blocking operation, meaning all instruction are halted until the next key event) | STK VX                    |
| 0xFX15                     | Sets the delay timer to VX | MOV DT VX                    |
| 0xFX18                     | Sets the sound timer to VX | MOV ST VX                    |
| 0xFX1E                     | Adds VX to I. VF is not affected                                                        | ADD I VX               |
| 0xFX33                     | Stores the representation of VX, with the hundreds digit in memory at location in I, the tens digit at location I+1, and the ones digit at location I+2 | STBC VX                   |
| 0xFX55                     | Stores from V0 to VX (including VX) in memory, starting at address I. The offset from I is increased by 1 for each value written, but I itself is left unmodified | STMR VX                   |
| 0xFX65                     | Fills the registers from V0 to VX (including VX) with values from memory, starting at address I. The offset from I is increased by 1 for each value read, but I itself is left unmodified | FMR VX                    |