# Unit 04: Persistence With File Systems

## I/O Devices

### Memory-Mapped I/O

I/O device has some communication connection to OS across normal memory channels.

The device likely has some registers (__status__, __command__, __data__) as well as some hardware chips, some SRAM/DRAM, and a microcontroller

### Protocols

| Method | Description | Pros | Cons |
|-|-|-|-|
| Programmed I/O (PIO) | OS is directly involved with data movement | Simple and works | Wastes CPU time polling I/O device |
| Interrupts | OS issues commands and later handles interrupts based on completion | Allows for overlapping | Might context switch too much causing an *interrupt storm* |
| Direct Memroy Access (DMA) | OS programs a DMA engine to handle data transfers | Allows for overlapping | Needs more hardware and synchronization |

Interfacing with devices typically needs subsystems on top of hardware-specific __device drivers__ \
These can be directly built into the kernel or created as Loadable Kernel Modules (loaded/unloaded at runtime)

### The Hard Disk
