
The CHIP-8 system has a hexadecimal keypad with a total of 16 keys. The keys are labeled with the digits 0 through 9 and letters A through F.The keyboard layout is typically displayed as follows:

1 | 2 | 3 | C
-- | -- | -- | --
4 | 5 | 6 | D
7 | 8 | 9 | E
A | 0 | B | F

When a key is pressed, the corresponding hexadecimal value can be stored in a register, which can then be accessed by the CHIP-8 program. 

It is important to note that the keyboard is a binary input device, meaning that a key is either pressed or not pressed. 

There is no concept of key press duration or key release events in the CHIP-8 system. 

Therefore, the program must continuously check the keyboard register to determine which keys are currently being pressed.