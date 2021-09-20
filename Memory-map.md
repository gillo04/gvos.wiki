# Memory map
One of the improvements of this version of GVOS, is the more organized memory map.

|Sart|End|Total size|Description|
|--|--|--|--|
|0x7c00|0x7dff|1 sector|Bootloader
|0x7e00|0x8bff|7 sectors|System defined interrupts
|0x8c00|0x8dff|1 sector|File list
|0x8e00|0x97ff|5 sectors|Operating system
|0x10000|0x1ffff||Memory reserved for programs