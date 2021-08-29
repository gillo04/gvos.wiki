# Memory map
One of the improvements of this version of GVOS, is the more organized memory map.

* **0x7c00 - 0x7dff [1 sector]**: Bootloader
* **0x7e00 - 0x81ff [2 sector]**: System defined interrupts
* **0x8200 - 0x83ff [1 sector]**: File list
* **0x8400 - 0x8dff [5 sector]**: Operating system
* **0x10000 - 0x1ffff**: Program reserved memory