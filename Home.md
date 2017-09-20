# driver_at45dbxx wiki


This wiki is dedicated to a project ***driver_at45dbxx*** - implementation of driver AT45DBXX DataFlash Board.

## Modules which were used in test project:

1. AT45DBXX DataFlash Board (AT45DB041D)
2. EFM32 Giant Gecko Starter Kit

## Links to a software:
1. [Simplicity Studio](https://www.silabs.com/products/development-tools/software/simplicity-studio)

## Documentation for AT45DBXX DataFlash Board and AT45DB041D particulary

* [AT45DB041D Datasheet](http://www.waveshare.com/w/upload/2/2f/AT45DB041D.pdf)

* [AT45DBXX DataFlash Board Schematic](http://www.waveshare.com/w/upload/c/cd/AT45DBXX-DataFlash-Board-Schematic.pdf)

## EFM32 Giant Gecko Starter Kit - STK3700 Documentation

* [STK3700 User Guide](https://www.silabs.com/documents/public/user-guides/efm32gg-stk3700-ug.pdf)

* [EFM32GG990 Datasheet](https://www.silabs.com/documents/public/data-sheets/EFM32GG990.pdf)

* [EFM32 Giant Gecko Reference Manual](https://www.silabs.com/documents/public/reference-manuals/EFM32GG-RM.pdf)

* [Giant Gecko SDK](https://siliconlabs.github.io/Gecko_SDK_Doc/efm32gg/html/index.html)

## Links to other sources and libraries

* [AT45DBXX DataFlash Board Code Examples](http://www.waveshare.com/w/upload/1/11/AT45DBXX-DataFlash-Board-Code.7z)

* [Example for AT45DBXX DataFlash Board](https://github.com/PX4/NuttX/blob/master/nuttx/drivers/mtd/at45db.c)

* [Example for AT45DB041D particulary](https://github.com/SodaqMoja/Sodaq_dataflash/blob/master/src/Sodaq_dataflash.cpp)

## Connecting to the AT45DBXX DataFlash Board

Format: [AT45DBXX DataFlash Board Pinout] <-> [Pin EFM32]

* SI <-> PD0
* SO <-> PD1
* SCK <-> PD2
* CS <-> PD3
* WP <-> PD4
* RESET <-> PD5
* VCC <-> 3V3
* GND <-> GND
