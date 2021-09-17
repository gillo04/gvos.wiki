# Memory map
One of the improvements of this version of GVOS, is the more organized memory map.

|Sart|End|Total size|Description|
|--|--|--|--|
|0x7c00|0x7dff|1 sector|Bootloader
|0x7e00|0x85ff|4 sectors|System defined interrupts
|0x8600|0x87ff|1 sector|File list
|0x8800|0x91ff|5 sectors|Operating system
|0x10000|0x1ffff||Memory reserved for programs