Driver includes 2 files:

* ***driver_at45dbxx.c***

* ***driver_at45dbxx.h***

## 1. Physical connection

Connect AT45DBXX DataFlash Board with microcontroller using next pins:

* ***SI***
* ***SO***
* ***SCK***
* ***CS***
* ***WP***
* ***RESET***

## 2. Implementation of function for driver

For the driver it is necessary to implement a number of functions for its operation with the following signatures (function names can be changed):

* `void FLASH_SetWP(void)` - Pull up WP line (Deactivate Write Protect).

* `void FLASH_ClearWP(void)` - Pull down WP line (Activate Write Protect).

* `void FLASH_SetRESET(void)` - Pull up RESET line (Deactivate Reset).

* `void FLASH_ClearRESET(void)` - Pull down RESET line (Activate Reset).

* `void FLASH_SetupSPI(void)` - Setup GPIO and SPIDRV.

* `void FLASH_Transfer(uint8_t *tx, uint8_t *rx, uint16_t num)` - Data transmission and reception function.

## 3. Initialization of driver

Before you start using the driver, you need to initialize it with the structure `at45dbxx_t`

```C
/* Create sctructure var for AT45DBXX DataFlash Board */

at45dbxx_t at45dbxx;

...

/* Assign functions */
AT45DBXX_Init(&at45dbxx);
```

Typically, the `at45dbxx` variable must be in the global scope for convenience with the driver.

## 4. AT45DBXX - avaliable functions

### 4.1 AT45DBXX - implementation of initialization 

Before starting to work with the driver, you need to initialize it using the function `AT45DBXX_Init(&at45dbxx);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

### 4.2 AT45DBXX - implementation of chip erase

To erase entire main memory, use the function `AT45DBXX_ChipErase(&at45dbxx);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

### 4.3 AT45DBXX - implementation of page erase

To erase single page in main memory, use the function `AT45DBXX_PageErase(&at45dbxx, address);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

* `address` - page number.

### 4.4 AT45DBXX - implementation of page read

To read single page in main memory, use the function `AT45DBXX_ReadMemory(&at45dbxx, address, result);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

* `address` - page number.

* `result` - the name of the array to which data from chip will be written.

### 4.5 AT45DBXX - implementation of page program through buffer

To program single page in main memory, use the function `AT45DBXX_WriteMemory(&at45dbxx, address, data_buffer, num_of_bytes);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

* `address` - page number.

* `data_buffer` - the name of the array whose data will be written to the chip.

* `num_of_bytes` - the number of bytes that will be written to the chip.

### 4.6 AT45DBXX - implementation of manufacturer and device ID read

To read the device ID and verify it, use the function `AT45DBXX_CheckID(&at45dbxx);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

### 4.7 AT45DBXX - implementation of status register read

To determine the device’s ready/busy status, page size, a Main Memory Page to Buffer Compare operation result, the Sector Protection status or the device density, use the function `AT45DBXX_ReadStatus(&at45dbxx);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

### 4.8 AT45DBXX - implementation of sector protection enable

To enable the sector protection using the software controlled method, use the function `AT45DBXX_EnableSectorProtection(&at45dbxx);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

### 4.9 AT45DBXX - implementation of sector protection disable

To disable the sector protection using the software controlled method, use the function `AT45DBXX_DisableSectorProtection(&at45dbxx);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

### 4.10 AT45DBXX - implementation of sector protection register erase

In order to modify and change the values of the Sector Protection Register, it must first be
erased using the function `AT45DBXX_EraseSectorProtection(&at45dbxx);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

### 4.11 AT45DBXX - implementation of sector protection register read

To read the Sector Protection Register, use the function `AT45DBXX_ReadSectorProtection(&at45dbxx);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

### 4.12 AT45DBXX - implementation of sector protection register program

Once the Sector Protection Register has been erased, it can be reprogrammed using the function `AT45DBXX_ProgramSectorProtection(&at45dbxx, sector);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

* `sector` - sector number.

### 4.13 AT45DBXX - implementation of buffer read

To read data directly from the buffers, use the function `AT45DBXX_BufferRead(&at45dbxx, number, result);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

* `number` - buffer number.

* `result` - the name of the array to which data from chip will be written.

### 4.14 AT45DBXX - implementation of buffer write

To write data directly in the buffers, use the function `AT45DBXX_BufferWrite(&at45dbxx, number, data_buffer, num_of_bytes);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

* `number` - buffer number.

* `data_buffer` - the name of the array whose data will be written to the chip.

* `num_of_bytes` - the number of bytes that will be written to the chip.

### 4.15 AT45DBXX - - implementation of buffer to page program with built-in erase

Data written into either buffer 1 or buffer 2 can be programmed into the main memory page with erase option. To do so, use the function `AT45DBXX_BufferToPageER(&at45dbxx, number, address);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

* `number` - buffer number.

* `address` - page number.

### 4.16 AT45DBXX - - implementation of buffer to page program without built-in erase

Data written into either buffer 1 or buffer 2 can be programmed into the main memory page without erase option. To do so, use the function `AT45DBXX_BufferToPageNER(&at45dbxx, number, address);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

* `number` - buffer number.

* `address` - page number.

### 4.17 AT45DBXX - - implementation of page to buffer transfer

A page of data can be transferred from the main memory to either buffer 1 or buffer 2. To do so, use the function `AT45DBXX_PageToBufferTransfer(&at45dbxx, number, address);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

* `number` - buffer number.

* `address` - page number.

### 4.18 AT45DBXX - - implementation of page to buffer compare

A page of data in main memory can be compared to the data in buffer 1 or buffer 2. To do so, use the function `AT45DBXX_PageToBufferCompare(&at45dbxx, number, address);`, where:

* `&at45dbxx` - address of an initialized variable of type `at45dbxx_t`.

* `number` - buffer number.

* `address` - page number.