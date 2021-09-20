# System defined interrupts
Another great improvement from the previous versions of GVOS, is that now GVOS 3 offers a series of services to programs in the form of software interrupts. On the top of the file **interrupts.asm**, there is a table listing all the software interrupts implemented by GVOS. The main list indicates the number of the interrupt, while the sub list says what value to set the **ah** register to obtain the function. Between square brakets **[...]** are indicated the arguments to the function, between round parenthesis **(...)** are indicated the returned values. If the **ah** value of a function is preceded by an hashtag **#**, the interrupt has not yet been implemented. 

## int 0xa0
This interrupt deals with I/O functions

|AH|Description|Arguments|Returns|
|--|--|--|--|
|0x00|Print [null terminated string](#strings)|**ESI**: pointer to string
|0x01|Get key press||**AH**: pressed key scan code, **AL**: pressed key ascii value
|0x02|Get input string|**ESI**: pointer to where to store the string, **EDI**: input length|**[ESI]**: inputted string
|0x03|New line
|0x04|Backspace
|0x05|Clear screen
|0x06|Set cursor position|**DH**: row, **DL**: column

## int 0xa1
This interrupt deals with number operations

|AH|Description|Arguments|Returns|
|--|--|--|--|
|0x00|Convert decimal string to 8 bit number|**ESI**: pointer to null terminated string|**BL**: number, **AL**: set to 1 if error occurred
|0x01|Convert decimal string to 16 bit number|**ESI**: pointer to null terminated string|**BX**: number, **AL**: set to 1 if error occurred
|0x02|Convert decimal string to 32 bit number|**ESI**: pointer to null terminated string|**EBX**: number, **AL**: set to 1 if error occurred
|0x03|Convert 8 bit number to decimal string|**BL**: number, **ESI**: pointer to where to store the string|**[ESI]**: string
|0x04|Convert 16 bit number to decimal string|**BX**: number, **ESI**: pointer to where to store the string|**[ESI]**: string
|0x05|Convert 32 bit number to decimal string|**EBX**: number, **ESI**: pointer to where to store the string|**[ESI]**: string
|_#0x06_|_Convert hex string to 8 bit number_|_ESI: pointer to string_|_BL: number, AL: set to 1 if error occurred_
|0x07|Convert 8 bit number to hex string|**BL**: number, **ESI**: pointer to where to store the string|**[ESI]**: string

## int 0xa2
This interrupt deals with the file system and with mass storage devices

|AH|Description|Arguments|Returns|
|--|--|--|--|
|0x00|Load sectors into memory|**ES:BX**: destination, **CH**: cylinder, **CL**: starting sector, **DH**: head, **DL**: drive, **AL**: number of sectors
|_#0x01_|_Save memory section on disk_|_ES:BX: destination, CH: cylinder, CL: starting sector, AL: number of sectors_
|0x02|Get file info from file name|**ESI**: pointer to file name|**CH**: cylinder, **CL**: sector, **AL**: number of sectors

## int 0xb0
This interrupt deals with the VGA graphic mode, and offers many graphic related functions

|AH|Description|Arguments|Returns|
|--|--|--|--|
|0x00|Enter graphic mode
|0x01|Return to previous grapich mode
|0x02|Fill a rectangle|**EBX**: y:x, **ECX**: h:w, **AL**: color
|0x03|Stroke a rectangle|**EBX**: y:x, **ECX**: h:w, **DX**: stroke width, **AL**: color
|0x04|Fill a circle|**EBX**: y:x, **CX**: radius, **AL**: color
|0x05|Stroke a circle|**EBX**: y:x, **CX**: radius, **DX**: stroke width, **AL**: color
|0x06|Draw [vector image](#vector-images)|**EBX**: y:x, **ESI**: pointer to vector image definition, **CX**: unit size, **AL**: color
|0x07|Draw character|**EBX**: x:y, ESI: pointer to font, **DL**: char to draw, **CX**: font unit size, **AL**: color
|0x08|Draw text|**EBX**: y:x, **ESI**: pointer to null rerminated string, **EDI**: pointer to font, **CX**: font unit size, **DX**: letter spacing, **AL**: color
|0x09|Draw line|**EBX**: y0:x0, **ECX**: y1:x1, **AL**: color
|0x0a|Render [graphic definition](#graphic-definition)|**ESI**: pointer to graphic definition

# Memory structures
## Strings
The type of string used by GVOS is called a _null terminated string_, meaning it ends with a null character (ascii: 0). Below is an example of how to define a string:

    db "This is a string", 0

## Vector images
To define a vector image, you need to specify it's points and it's connections (how the points connect with each other). Each point and each connection takes up a word of memory. Below is an example of how to define a vector image:

    db 3    ; Number of points
    db 2, 0 ; Point 0
    db 0, 3 ; Point 1
    db 4, 3 ; Point 2
    db 3    ; Number of connections
    db 0, 1 ; Connection 0
    db 1, 2 ; Connection 1
    db 2, 3 ; Connection 2

## Positions and dimensions
In the interrupt tables adbove, in the 0xb0 interrupt we can often see something like `EBX: y:x`, this should be interpreted as this: the upper 16 bits of EBX contain y, and the lower 16 bits of EBX contain x.

## Graphic definition
A graphic definition(GD) is a block of data that describes the arrangement of several graphic elements. To render the elements described within the GD, you must call **int 0xb0 ah 0x0a**, putting in **esi** a pointer to the beginning of the GD. Each element has a type, some attributes and a tail. The type describes what to draw, the attributes imply how to draw it (position, color, ...) and the tail specifies the relation between the element and what comes after it. In the following table, all possible types are described.

**NOTE:** _[b] means byte, [w] means word, [str] means null terminated string, referring to the size of each attribute._

|Type|Shape|Attributes|
|--|--|--|
|0|Rectangle|**[w]** X, **[w]** Y, **[w]** Width, **[w]** Height, **[b]** Color
|1|Rectangle border|**[w]** X, **[w]** Y, **[w]** Width, **[w]** Height, **[w]** Stroke witdth, **[b]** Color
|2|Rectangle with border|**[w]** X, **[w]** Y, **[w]** Width, **[w]** Height, **[w]** Stroke witdth, **[b]** Inner color, **[b]** Border color
|3|Circle|**[w]** X, **[w]** Y, **[w]** Radius, **[b]** Color
|4|Circle border|**[w]** X, **[w]** Y, **[w]** Radius, **[w]** Stroke witdth, **[b]** Color
|5|Circle with border|**[w]** X, **[w]** Y, **[w]** Radius, **[w]** Stroke witdth, **[b]** Inner color, **[b]** Border color
|6|Text|**[w]** X, **[w]** Y, **[w]** Font size, **[w]** Letter spacing, **[str]** String, **[w]** Font pointer, **[b]** Color
|7|Vector image|**[w]** X, **[w]** Y, **[w]** Unit size, **[w]** Image pointer, **[b]** Color
|8|Empty item|**[w]** X, **[w]** Y

Here is a table showing all the tails and how they affect the relation of an element with the following one. (Being child of an element means to have a position relative to the one of the parent)

|Tail|Effect|
|--|--|
|0|The element has no special relation with the following one
|1|The following elements are children of this element
|2|This element is the last child of the parent
|0xff|This is the last element of the GD (The last element of every GD should have this tail)

Here is an example of a correct GD:

    db 0
        dw 10, 20, 100, 100
        db 0x0f
        db 1
    db 1
        dw 0, 0, 20, 20
        dw 5
        db 0x28
        db 0
    db 3
        dw 50, 40, 10
        db 0x38
        db 2
    db 0
        dw 0, 0, 5, 5
        db 0x0f
        db 0xff


# Examples
Printing a null terminated string

    mov esi, msg
    mov ah, 0x00
    int 0xa0
    
    jmp $
    msg db "Hello world", 0

***
Draw the outline of a circle

    ; Enter graphic mode
    mov ah, 0x00
    int 0xb0
    
    ; Draw the outline of the circle
    mov ebx, (50 << 16) | 50    ; X and Y
    mov cx, 15                  ; Radius
    mov dx, 5                   ; Border size
    mov al, 0x28                ; Color red
    mov ah, 0x05
    int 0xb0
    
    jmp $

***
Draw some text

    %include "constants.asm"
    
    ; Get info about the font from the file system
    mov esi, fontStr
    mov ah, 0x02
    int 0xa2
    
    ; Load the font at address 0x800
    mov bx, PROGRAM_SEGMENT
    mov es, bx
    mov bx, 0x800
    mov dl, 0
    mov dh, ch
    mov ch, 0
    mov ah, 0x00
    int 0xa2        
    
    ; Enter graphic mode
    mov ah, 0x00
    int 0xb0
    
    ; Draw text
    mov ebx, (5 << 16) | 5      ; X and Y
    mov esi, testStr            ; String to print
    mov edi, 0x800              ; Font location
    mov al, 0x0f                ; Color white
    mov cx, 2                   ; Font unit size
    mov dx, 11                  ; Letter spacing
    mov ah, 0x08
    int 0xb0
    
    jmp $
    fontStr db "font", 0
    testStr db "HELLO WORLD", 0
