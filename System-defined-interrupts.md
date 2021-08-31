# System defined interrupts
Another great improvement from the previous versions of GVOS, is that now GVOS 3 offers a series of services to programs in the form of software interrupts. Below is shown a list of the interrupts supported by the system. The main list indicates the number of the interrupt, while the sub list says what value to set the **ah** register to obtain the function. Between square brakets **[...]** are indicated the arguments to the function, between round parenthesis **(...)** are indicated the returned values. If the **ah** value of a function is preceded by an hashtag, the interrupt has not yet been implemented. 

* **0xa0**: I/O interrupts
  * _0x00_: Print null terminated string [ESI: pointer to string, ES: data segment of string]
  * _0x01_: Get key press (AH: pressed key scan code, AL: pressed key ascii value)
  * _0x02_: Get input string [ESI: pointer to where to store the string, EDI: input length] - ([ESI]: inputted string)
  * _0x03_: New line
  * _0x04_: Backspace
  * _0x05_: Clear screen
  * _0x06_: Set cursor position [DH: row, DL: column]
* **0xa1**: Number operations
  * _0x00_: Convert decimal string to 8 bit number [ESI: pointer to null terminated string] - (BL: number, AL: set to 1 if error occurred)
  * _0x01_: Convert decimal string to 16 bit number [ESI: pointer to null terminated string] - (BX: number, AL: set to 1 if error occurred)
  * _0x02_: Convert decimal string to 32 bit number [ESI: pointer to null terminated string] - (EBX: number, AL: set to 1 if error occurred)
  * _0x03_: Convert 8 bit number to decimal string [BL: number, ESI: pointer to where to store the string] - ([ESI]: string)
  * _0x04_: Convert 16 bit number to decimal string [BX: number, ESI: pointer to where to store the string] - ([ESI]: string)
  * _0x05_: Convert 32 bit number to decimal string [EBX: number, ESI: pointer to where to store the string] - ([ESI]: string)
  * _#0x06_: Convert hex string to 8 bit number [ESI: pointer to string] - (BL: number, AL: set to 1 if error occurred)
  * _#0x07_: Convert 8 bit number to hex string [BL: number, ESI: pointer to where to store the string] - ([ESI]: string)
* **0xa2**: File system operations
  * _0x00_: Load sectors into memory [ES:BX: destination, CH: cylinder, CL: starting sector, AL: number of sectors]
  * #_0x01_: Save memory section on disk [ES:BX: destination, CH: cylinder, CL: starting sector, AL: number of sectors]
  * _0x02_: Get file info from file name [ESI: pointer to file name] - (CH: cylinder, CL: sector, AL: number of sectors)
* **0xa3**: Graphic interrupts            !NOT FINAL!
  * #_0x00_: Enter graphic mode
  * #_0x01_: Exit grapich mode
  * #_0x02_: Fill a rectangle
  * #_0x03_: Stroke a rectangle
  * #_0x04_: Fill a circle
  * #_0x05_: Stroke a circle
  * #_0x06_: Draw text

# Examples
Printing a null terminated string
1. `mov esi, msg`
1. `mov ah, 0x00`
1. `int 0xa0`
1. `jmp $`
1. `msg db "Hello world", 0`