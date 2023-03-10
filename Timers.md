The CHIP-8 VM provides a sound timer and a regular timer that is used to time the program execution. 
Both timers are decreased by one with a frequenz of 60 Hz until the value reaches zero.
If the content of the sound timer is not zero a sound is displayed every time the counter is decreased.