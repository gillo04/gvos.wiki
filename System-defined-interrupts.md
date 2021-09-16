# System defined interrupts
Another great improvement from the previous versions of GVOS, is that now GVOS 3 offers a series of services to programs in the form of software interrupts. On the top of the file **interrupts.asm**, there is a table listing all the software interrupts implemented by GVOS. The main list indicates the number of the interrupt, while the sub list says what value to set the **ah** register to obtain the function. Between square brakets **[...]** are indicated the arguments to the function, between round parenthesis **(...)** are indicated the returned values. If the **ah** value of a function is preceded by an hashtag **#**, the interrupt has not yet been implemented. 

# Memory structures
## Strings
The type of string used by GVOS is called a _null terminated string_, meaning it ends with a null character (ascii: 0). Below is an example of how to define a string:<br>
`db "This is a string", 0`

## Vector images
To define a vector image, you need to specify it's points and it's connections (how the points connect with each other). Each point and each connection takes up a word of memory. Below is an example of how to define a vector image:<br>
`db 3    ; Number of points`<br>
`db 2, 0 ; Point 0`<br>
`db 0, 3 ; Point 1`<br>
`db 4, 3 ; Point 2`<br>
`db 3    ; Number of connections`<br>
`db 0, 1 ; Connection 0`<br>
`db 1, 2 ; Connection 1`<br>
`db 2, 3 ; Connection 2`<br>

# Examples
Printing a null terminated string
1. `mov esi, msg`
1. `mov ah, 0x00`
1. `int 0xa0`
1. `jmp $`
1. `msg db "Hello world", 0`