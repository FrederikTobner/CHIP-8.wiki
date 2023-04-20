The display in a CHIP-8 system is a monochrome screen with a resolution of 64 by 32 pixels. Each pixel can only be either on or off, allowing for simple black and white graphics to be displayed.

The display is represented in memory as a two-dimensional array of 8-bit values, with each bit corresponding to a single pixel on the screen, which means that the graphics array has a size of 64x32 or 2048 pixels. The memory layout of the display is linear, meaning that the first row of pixels is stored first, followed by the second row, and so on.

When a program wants to update the display, it writes to this memory array, setting the appropriate bits to turn on or off each pixel.

Since the display is only 64 pixels wide and 32 pixels tall, the programs for te CHIP-8 must be designed with this limitation in mind.