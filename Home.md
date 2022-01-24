Welcome to the RC_iBus wiki!

# Debug/Programming

Use SWD Interface for debugging and/or programming.    
Programming it is also possible using ST integrated bootloader. STM32F103 integrated bootloader can be accessed only over UART1. Boot 0 pin must be tied high (VDD level). PC Software STM32CubeProgrammer. Binaries are in the repository in Debug folder.

[[https://github.com/s-ciprian/RC_iBus/blob/main/Appl/Doc/SWD_Pic.jpg|alt=Debugging]]

## Debugger connections for j-link and ST Link v2
UART1 can be used to write the binary using STM32F103 integrated bootloader.    
SWD interface: connect SWDIO, SWCLK, VDD (3.3V), GND. nRST pin was also connected but probably not necessary.    
[[https://github.com/s-ciprian/RC_iBus/blob/main/Appl/Doc/SWD_Pins.jpg|alt=DebugPins]]

