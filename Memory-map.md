# Memory map
One of the improvements of this version of GVOS, is the more organized memory map.

* **0x7c00 - 0x7dff [1 sector]**: Bootloader
* **0x7e00 - 0x81ff [2 sectors]**: System defined interrupts
* **0x8200 - 0x83ff [1 sector]**: File list
* **0x8400 - 0x8dff [5 sectors]**: Operating system
* **0x10000 - 0x1ffff**: Memory reserved for programs

`0x7c00 - 0x7dff [1 sect]: Bootloader                `
`0x7e00 - 0x85ff [4 sect]: System software interrupts`
`0x8600 - 0x87ff [1 sect]: File list                 `
`0x8800 - 0x91ff [5 sect]: Operating system          `
`====================================================`
`0x10000 - 0x1ffff: Program memory                   `