Welcome to the RC_iBus wiki!

# Debug/Programming

Use SWD Interface for debugging and/or programming.    
Programming it is also possible using ST integrated bootloader. STM32F103 integrated bootloader can be accessed only over UART1. Boot 0 pin must be tied high (VDD level). PC Software STM32CubeProgrammer. Binaries are in the repository in Debug folder.

<a href="url"><img src="https://github.com/s-ciprian/RC_iBus/blob/main/Appl/Doc/SWD_Pic.jpg" alt="Debug/Programming" height="700"></a>
<BR CLEAR=ALL>

## Debugger connections for j-link and ST Link v2
UART1 can be used to write the binary using STM32F103 integrated bootloader.    
SWD interface: connect SWDIO, SWCLK, VDD (3.3V), GND. nRST pin was also connected but probably not necessary.    
<a href="url"><img src="https://github.com/s-ciprian/RC_iBus/blob/main/Appl/Doc/SWD_Pins.jpg" alt="SDW Connector" height="600"></a>

# Building the project
STM32CubeIDE version 1.8.0 with support package for STM32F1 (v1.8.4) needs to be installed.    
See below screen-shots.
LL drivers are used now, initial commit was using the HAL drivers but this was changed in IOC/Project Manager/Advanced Settings

Package management in STM32Cube IDE (see below picture) :    

[[https://github.com/s-ciprian/RC_iBus/blob/main/Appl/Doc/IDE/IDE_ST_Packages.png|alt=IDE_Package_Management]]

For Blue Pill board (micro-controller STM32F103xx) STMF1 package needs to be installed (see below picture):    

[[https://github.com/s-ciprian/RC_iBus/blob/main/Appl/Doc/IDE/STM32CubeIDE-F1_SeriesPackage.png|alt=F1_Package_Vers]]

